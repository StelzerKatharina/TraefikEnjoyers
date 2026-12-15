# PIaaS Task 3 Notes / Group TraefikEnjoyers

Scaling the wild cam apps with Kubernetes: four Debian 13 VMs (one control plane, three workers) plus a second control plane, built with `kubeadm`, Flannel as pod network, MetalLB as load balancer, Traefik as ingress controller, and command line monitoring with `kubectl top`.

The infrastructure from Tasks 1 and 2 stays as it is. The Kubernetes apps use the same PostgreSQL VM. 
| VM | Proxmox VMID | Address | Role |  
|---|---|---|---|
| Proxmox host `nuc` | – | `10.23.25.50` | runs all VMs, Ansible creates the workers here | 
| DB server (Task 1) | `101` | `10.23.25.21` | PostgreSQL, also used by the Kubernetes apps | 
| `control-plane` | `109` | `10.23.25.31` | Kubernetes control plane | 
| `control-plane-secondary` | `110` | `10.23.25.32` | Second Kubernetes control plane | 
| `k8s-worker-1` | `111` | `10.23.25.41` | Kubernetes worker | 
| `k8s-worker-2` | `112` | `10.23.25.42` | Kubernetes worker | 
| `k8s-worker-3` | `113` | `10.23.25.43` | Kubernetes worker | 
| MetalLB pool | – | `10.23.25.44–.48` | `.44` = ingress controller (the apps) | 

The VM network is `10.23.25.0/26`, so only `10.23.25.1–.62` is local. The DHCP server hands out addresses from at least `.9` to `.37`; the worker and MetalLB addresses are outside that range. The DB server (`.21`) and the two control planes (`.31` and `.32`) are inside it, so the router reserves these three addresses for the MAC addresses of their VMs. Otherwise another machine could get the address of an API server.

| Component | Version | Source |
|---|---|---|
| Debian | 13 (trixie) | netinst ISO (control plane), cloud image (workers) |
| Kubernetes (`kubeadm`, `kubelet`, `kubectl`) | `1.37.4` | `pkgs.k8s.io/core:/stable:/v1.37/deb/` |
| containerd | `containerd.io` `2.4.3` | Docker apt repository for Debian trixie |
| Flannel | `v0.28.11` | `kube-flannel.yml` from the GitHub release |
| MetalLB | `v0.16.2` | `metallb-native.yaml` from the GitHub release |
| Traefik (ingress controller) | `v3.8.2` | image `traefik:v3.8.2`, own manifest |
| metrics-server | `v0.9.1` | `components.yaml` from the GitHub release |

Request flow:

```text
Client --> 10.23.25.44:80   (MetalLB, layer 2: one node answers ARP for this address)
       --> Service traefik  --> Traefik pod (ingress controller, 2 replicas)
       --> Ingress rule /land-air or /sea --> Service land-air / sea
       --> one of 3 app pods (one per worker) --> PostgreSQL VM 10.23.25.21
```

Everything we wrote is in our repository (`https://github.com/StelzerKatharina/TraefikEnjoyers`):

| Path | Purpose |
|---|---|
| `ansible/k8s.yml` | Playbook: create the worker VMs, prepare them, join them, show the cluster |
| `ansible/inventory/group_vars/all/k8s.yml` | Versions, worker list, image, login keys |
| `ansible/inventory/hosts.yml` | Groups `k8s_control_plane` and `k8s_workers` |
| `ansible/roles/k8s_vms` | Creates the VMs on Proxmox from the Debian 13 cloud image |
| `ansible/roles/k8s_node` | Prepares a node: swap, kernel, containerd, kubeadm/kubelet/kubectl |
| `ansible/k8s-monitor.yml`, `ansible/templates/k8s-monitor.txt.j2` | Daily health check of the cluster and the layout of its log file |
| `k8s/metallb/pool.yaml` | MetalLB address pool and layer-2 announcement |
| `k8s/traefik/traefik.yaml` | Traefik as ingress controller |
| `k8s/wildcam/apps.yaml`, `ingress.yaml` | Both apps and their Ingress |

## Subtask 3.1: VMs with Kubernetes installed

### Control plane VM

We created the control plane VM by hand in Proxmox from the Debian 13 netinst ISO (`local > ISO Images`), with SSH server enabled, user control-plane, and Start at boot switched on.

The VM has 4 CPU cores, 4 GB RAM and a 128 GB disk.

```bash
ssh control-plane@10.23.25.31
```

Because we set a root password in the installer, Debian did not give our user sudo rights (`control-plane may not run sudo`). Fix as root, then log in again:

```bash
su - -c 'usermod -aG sudo control-plane'
```

### Prepare a node for Kubernetes

These steps are the same on every node. On the control plane we ran them by hand and on the workers Ansible runs exactly the same steps in role k8s_node

**1. Turn swap off**, now and after a reboot. kubelet does not start while swap is active, and the Debian installer creates a swap partition.

```bash
sudo swapoff -a
sudo sed -i '/\sswap\s/ s/^\([^#]\)/#\1/' /etc/fstab   # comment out the swap line
```

**2. Kernel modules and network settings.** `overlay` is needed by containerd. `br_netfilter` and the sysctl settings let pod traffic on Linux bridges pass through iptables and let the node forward packets.

```bash
printf 'overlay\nbr_netfilter\n' | sudo tee /etc/modules-load.d/k8s.conf
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<'EOF' | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

**3. containerd 2.x** from the Docker repository. Debian 13 only ships containerd `1.7`, which recent Kubernetes releases no longer support. kubelet uses systemd cgroups, so containerd must use them too (`SystemdCgroup = true`). The packaged `config.toml` also disables the CRI plugin, so we replaced it with the full default configuration.

```bash
sudo apt update
sudo apt install -y ca-certificates curl gpg apt-transport-https
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian trixie stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y containerd.io

containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

**4. kubeadm, kubelet, kubectl**, held at their version so `apt upgrade` cannot change the cluster version by accident.

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet
```

**5. Check.**

```bash
swapon --show                      # empty
lsmod | grep -E "overlay|br_netfilter"
sysctl net.ipv4.ip_forward         # 1
systemctl is-active containerd     # active
grep SystemdCgroup /etc/containerd/config.toml
kubeadm version -o short           # v1.37.4
```

```text
swap: []
module: br_netfilter
module: overlay
net.ipv4.ip_forward = 1
containerd: active v2.4.3
            SystemdCgroup = true
kubeadm: v1.37.4
kubelet: Kubernetes v1.37.4
held packages: kubeadm kubectl kubelet
```

kubelet is enabled but keeps restarting until `kubeadm init` (or `kubeadm join`) gives it a configuration. 

### Static address for the control plane

The VM got `10.23.25.31` by DHCP. Kubernetes writes the node address into its certificates and the etcd configuration, so it can not change. We made the same address static in `/etc/network/interfaces`:

```text
allow-hotplug ens18
iface ens18 inet static
    address 10.23.25.31/26
    gateway 10.23.25.1
```

`/etc/resolv.conf` was generated by the DHCP client, so it is now written by hand. From the Proxmox console

```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.dhcp.bak
sudo ifdown ens18
sudo nano /etc/network/interfaces          
sudo ifup ens18
printf 'domain hwang.server\nnameserver 10.23.25.1\n' | sudo tee /etc/resolv.conf
```

```bash
ip -4 -brief addr show ens18     # 10.23.25.31/26
ip route                         # default via 10.23.25.1, 
getent hosts pkgs.k8s.io         # DNS still works
```

## Subtask 3.2: the cluster

### Initialise the control plane

We created the cluster with the endpoint name `k8s-api` instead of the bare IP. The second control plane joins through this name, and later the name can point to a shared address without rebuilding the cluster. Every node needs the name in `/etc/hosts`:

```bash
echo "10.23.25.31 k8s-api" | sudo tee -a /etc/hosts
```

`10.244.0.0/16` is the pod network Flannel expects by default.

```bash
sudo kubeadm init \
  --control-plane-endpoint k8s-api:6443 \
  --apiserver-advertise-address 10.23.25.31 \
  --pod-network-cidr 10.244.0.0/16 \
  --upload-certs
```

kubectl for the normal user:

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
chmod 600 $HOME/.kube/config
```

### Flannel (pod network)

Without a network plugin the node stays `NotReady` and CoreDNS stays `Pending`.

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
kubectl -n kube-flannel rollout status ds/kube-flannel-ds
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

```text
NAME            STATUS   ROLES           VERSION   INTERNAL-IP   OS-IMAGE                       CONTAINER-RUNTIME
control-plane   Ready    control-plane   v1.37.4   10.23.25.31   Debian GNU/Linux 13 (trixie)   containerd://2.4.3

kube-flannel   kube-flannel-ds-72n4s                   1/1   Running   10.23.25.31
kube-system    coredns-559f6c778d-jh25d                1/1   Running   10.244.0.2
kube-system    coredns-559f6c778d-tg9sg                1/1   Running   10.244.0.3
kube-system    etcd-control-plane                      1/1   Running   10.23.25.31
kube-system    kube-apiserver-control-plane            1/1   Running   10.23.25.31
kube-system    kube-controller-manager-control-plane   1/1   Running   10.23.25.31
kube-system    kube-proxy-fbbfc                        1/1   Running   10.23.25.31
kube-system    kube-scheduler-control-plane            1/1   Running   10.23.25.31
```

`latest` was `v0.28.11` when we installed it. To build the same cluster again, use the fixed link `https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml`.

Flannel uses the `vxlan` backend on `10.244.0.0/16`. The CoreDNS pods have addresses from that network, which shows the pod network works.

### Workers with Ansible

The three workers are created, prepared and joined by Ansible, with the same method as the Podman workers in Task 2: over SSH as `root` on the Proxmox host with `qm`, directly from a cloud image (no template VM). The differences are the Debian 13 image and static addresses from the start.

The Debian netinst ISO cannot be used for this, because it is an installer that has to be clicked through. The cloud image (`debian-13-generic-amd64.qcow2`) is a ready-made disk that cloud-init configures on the first boot (user, SSH keys, address). 

#### Preparation

Ansible on the Mac:

```bash
pipx install --include-deps ansible
ansible --version        # core 2.22.1
```

Ansible cannot type passwords, so the Mac's public key must be allowed for `root` on the Proxmox host and for `control-plane` on the control plane:

```bash
ssh-copy-id root@10.23.25.50
ssh-copy-id control-plane@10.23.25.31
ssh -o BatchMode=yes root@10.23.25.50 hostname      
```

#### Important settings

`ansible/inventory/group_vars/all/k8s.yml` 

```yaml
k8s_version: "1.37.4"          # kubeadm, kubelet, kubectl (same as the control plane)
k8s_repo_minor: "v1.37"        # pkgs.k8s.io repository
k8s_api_name: k8s-api          # control-plane endpoint name used by kubeadm init
k8s_api_address: 10.23.25.31   # where that name points (control plane)

k8s_worker_vms:
  - name: k8s-worker-1
    vmid: 111
    ip: 10.23.25.41
  - name: k8s-worker-2
    vmid: 112
    ip: 10.23.25.42
  - name: k8s-worker-3
    vmid: 113
    ip: 10.23.25.43
k8s_network_prefix: 26
k8s_network_gateway: 10.23.25.1
k8s_network_dns: 10.23.25.1
k8s_worker_cores: 4
k8s_worker_memory: 3072 # MiB
k8s_worker_disk_size: 128G

k8s_vm_tag: k8s                
k8s_pool: k8s

k8s_cloud_image_url: https://cloud.debian.org/images/cloud/trixie/latest/debian-13-generic-amd64.qcow2
k8s_cloud_image_checksum: sha512:https://cloud.debian.org/images/cloud/trixie/latest/SHA512SUMS
```

Node, storage (`local-lvm`), bridge (`vmbr0`), CPU type and the login user `ansible` come from the Task 2 file `proxmox.yml`.

`ansible/inventory/hosts.yml`, new groups:

```yaml
    k8s_control_plane:
      hosts:
        control-plane:
          ansible_host: 10.23.25.31
          ansible_user: control-plane
        control-plane-secondary:
          ansible_host: 10.23.25.32
          ansible_user: control-plane
    k8s_workers:
      hosts:
        k8s-worker-1:
        k8s-worker-2:
        k8s-worker-3:
      vars:
        ansible_host: "{{ (k8s_worker_vms | selectattr('name', 'equalto', inventory_hostname) | first).ip }}"
        ansible_user: "{{ vm_admin_user }}"
```

The worker addresses are taken from `k8s_worker_vms`, so they are written down only once. As in Task 2, all SSH connections to the nodes hop over one shared connection to the Proxmox host (`ProxyCommand` in `ansible_ssh_common_args`), because the VPN blocks repeated new SSH logins.

`ansible/k8s.yml` has four parts:

| Play | Hosts | Tag | What it does |
|---|---|---|---|
| 1 | `proxmox` | `provision` | Role `k8s_vms`: create and start the VMs |
| 2 | `k8s_workers` | `configure` | Wait for SSH and cloud-init, check for Debian 13, role `k8s_node` |
| 3 | `k8s_workers` | `join` | Get a join command from the control plane and run `kubeadm join` |
| 4 | `k8s_control_plane[0]` (the first one) | `join` | Label the workers, wait until all nodes are `Ready`, print the node list |

#### What the playbook does

**Play 1, on the Proxmox host** (role `k8s_vms`):

- Checks first that VMIDs `111–113` are free, or already hold our own workers (same name and tag `k8s`). Otherwise it stops before changing anything
- Creates the resource pool `k8s` and writes the cloud-init vendor snippet `local:snippets/k8s-worker-vendor.yaml`. It installs the QEMU guest agent, through which Proxmox and Ansible can talk to the VM without SSH:

```yaml
#cloud-config
package_update: true
packages:
  - qemu-guest-agent
runcmd:
  - [systemctl, enable, --now, qemu-guest-agent]
```

- Downloads the Debian 13 cloud image to `/var/lib/vz/cloud-images/` 
- Creates each worker directly from the image with its static address, grows the disk and starts it:

```bash
qm create 111 --name k8s-worker-1 --tags k8s --pool k8s --ostype l26 \
  --cpu x86-64-v2-AES --cores 4 --memory 3072 --net0 virtio,bridge=vmbr0 \
  --scsihw virtio-scsi-single --scsi0 local-lvm:0,import-from=/var/lib/vz/cloud-images/debian-13-generic-amd64.qcow2,discard=on \
  --ide2 local-lvm:cloudinit --boot order=scsi0 --serial0 socket --vga serial0 \
  --agent enabled=1 --onboot 1 \
  --ipconfig0 ip=10.23.25.41/26,gw=10.23.25.1 --nameserver 10.23.25.1 \
  --cicustom vendor=local:snippets/k8s-worker-vendor.yaml \
  --ciuser ansible --sshkeys /var/lib/vz/cloud-images/k8s-workers-authorized_keys
qm resize 111 scsi0 128G
qm start 111
```

- Waits until the guest agent answers and reads the worker's real SSH host key through it:

```bash
qm guest cmd 111 ping
qm guest exec 111 -- cat /etc/ssh/ssh_host_ed25519_key.pub
```

  The host keys are written to `~/.ansible/k8s_known_hosts` on the Mac, and Ansible connects to the workers with strict host-key checking against that file.

**Play 2, on every worker** (role `k8s_node`): the same steps as in "Prepare a node for Kubernetes" above, as Ansible tasks. The most important ones:

```yaml
- name: Turn swap off
  ansible.builtin.command: swapoff -a

- name: Load overlay and br_netfilter now
  community.general.modprobe:
    name: "{{ item }}"
  loop: [overlay, br_netfilter]

- name: Let bridged pod traffic pass iptables and let the node forward packets
  ansible.posix.sysctl:
    name: "{{ item }}"
    value: "1"
    sysctl_file: /etc/sysctl.d/k8s.conf
  loop:
    - net.bridge.bridge-nf-call-iptables
    - net.bridge.bridge-nf-call-ip6tables
    - net.ipv4.ip_forward

- name: Write the default containerd configuration with the systemd cgroup driver
  ansible.builtin.shell:
    cmd: |
      set -o pipefail
      containerd config default | sed 's/SystemdCgroup = false/SystemdCgroup = true/' > /etc/containerd/config.toml
    executable: /bin/bash
  when: k8s_node_cgroup.rc != 0
  notify: Restart containerd

- name: Install kubelet, kubeadm and kubectl {{ k8s_version }}
  ansible.builtin.apt:
    name:
      - kubelet={{ k8s_version }}-*
      - kubeadm={{ k8s_version }}-*
      - kubectl={{ k8s_version }}-*

- name: Hold the Kubernetes packages at this version
  ansible.builtin.dpkg_selections:
    name: "{{ item }}"
    selection: hold
  loop: [kubelet, kubeadm, kubectl]

- name: Make the API server name resolve
  ansible.builtin.lineinfile:
    path: "{{ item }}"
    regexp: '\s{{ k8s_api_name }}$'
    line: "{{ k8s_api_address }} {{ k8s_api_name }}"
  loop:
    - /etc/hosts
    - /etc/cloud/templates/hosts.debian.tmpl
```

The `k8s-api` line goes into two files, because cloud-init rewrites `/etc/hosts` from its template at every boot. The cloud image has no swap, so the swap task does nothing there only kept so the role also works on a VM installed from the ISO.

**Play 3, join.** The join command is created on the control plane as the normal user (its kubeconfig has admin rights, so no sudo is needed) and run on every worker that has not joined yet:

```yaml
- name: Get a join command from the control plane
  ansible.builtin.command: kubeadm token create --print-join-command --kubeconfig /home/control-plane/.kube/config
  register: k8s_join_command
  delegate_to: control-plane
  become: false
  run_once: true
  no_log: true

- name: Join the cluster
  ansible.builtin.command: "{{ k8s_join_command.stdout | trim }}"
  args:
    creates: /etc/kubernetes/kubelet.conf
  no_log: true
```


**Play 4, on the control plane:**

```bash
kubectl label node k8s-worker-1 node-role.kubernetes.io/worker=
kubectl wait --for=condition=Ready node --all --timeout=300s
kubectl get nodes -o wide
```

#### Run

```bash
cd TraefikEnjoyers/ansible
ansible-playbook k8s.yml                    # everything
ansible-playbook k8s.yml --tags provision   # only create/start the VMs
ansible-playbook k8s.yml --tags configure   # prepare the workers
ansible-playbook k8s.yml --tags join        # join the workers and show the cluster
```

All steps can be run again: existing VMs are kept and nodes that already joined are skipped. We ran `provision` first and `configure,join` after checking the VMs. 

```text
NAME            STATUS   ROLES           VERSION   INTERNAL-IP   OS-IMAGE                       CONTAINER-RUNTIME
control-plane   Ready    control-plane   v1.37.4   10.23.25.31   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
k8s-worker-1    Ready    worker          v1.37.4   10.23.25.41   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
k8s-worker-2    Ready    worker          v1.37.4   10.23.25.42   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
k8s-worker-3    Ready    worker          v1.37.4   10.23.25.43   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
```

Every node runs its own `kube-flannel-ds` and `kube-proxy` pod and got its own pod subnet out of `10.244.0.0/16`.

Log in to a worker from the Mac:

```bash
ssh -J root@10.23.25.50 -o UserKnownHostsFile=~/.ansible/k8s_known_hosts ansible@10.23.25.41
```

### MetalLB (load balancer)

MetalLB gives Services of type `LoadBalancer` a real address on the VM network. All manifests are in the repository folder `k8s/` we copied them to the control plane and applied them there:

```bash     
ssh control-plane@10.23.25.31
cd ~/k8s
```

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml
kubectl -n metallb-system rollout status deploy/controller
kubectl -n metallb-system rollout status ds/speaker
kubectl apply -f metallb/pool.yaml
```

The pool can only be applied once the controller runs

`k8s/metallb/pool.yaml`:

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: lan-pool
  namespace: metallb-system
spec:
  addresses:
    - 10.23.25.44-10.23.25.48
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: lan-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - lan-pool
```

- **`IPAddressPool`:** the addresses MetalLB may hand out. They are on the VM network and outside the DHCP range.
- **`L2Advertisement`:** layer-2 mode. One node answers ARP requests for each address; if that node fails, another one takes the address over.

### Traefik as ingress controller

The ingress controller watches `Ingress` objects and routes HTTP requests to the matching Service. We use Traefik because we know it from Tasks 1 and 2

```bash
kubectl apply -f traefik/traefik.yaml
kubectl -n traefik rollout status deploy/traefik
kubectl -n traefik get svc traefik
```

```text
NAME      TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
traefik   LoadBalancer   10.106.11.193   10.23.25.44   80:30792/TCP
```

`k8s/traefik/traefik.yaml` contains a Namespace, a ServiceAccount with a ClusterRole, an IngressClass, a Deployment and a Service. The parts that matter:

```yaml
# What Traefik may read from the cluster to build its routes.
rules:
  - apiGroups: [""]
    resources: [services, secrets, nodes]
    verbs: [get, list, watch]
  - apiGroups: [discovery.k8s.io]
    resources: [endpointslices]
    verbs: [list, watch]
  - apiGroups: [networking.k8s.io]
    resources: [ingresses, ingressclasses]
    verbs: [get, list, watch]
  - apiGroups: [networking.k8s.io]
    resources: [ingresses/status]
    verbs: [update]
---
# Ingress objects choose this controller with "ingressClassName: traefik".
kind: IngressClass
metadata:
  name: traefik
spec:
  controller: traefik.io/ingress-controller
---
kind: Deployment
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: traefik
          image: traefik:v3.8.2
          args:
            - --entrypoints.web.address=:8000
            - --providers.kubernetesingress=true
            - --providers.kubernetesingress.ingressendpoint.publishedservice=traefik/traefik
            - --ping=true                  # GET :8080/ping, used by the probes
            - --accesslog=true             # one line per request
---
kind: Service
metadata:
  name: traefik
  annotations:
    metallb.io/loadBalancerIPs: 10.23.25.44     # always the same address from the pool
spec:
  type: LoadBalancer
  ports:
    - name: web
      port: 80
      targetPort: web
```

- **Two replicas** on different workers (`topologySpreadConstraints`), so one worker can fail.
- **`type: LoadBalancer`** is what makes MetalLB assign an address; the annotation fixes it to `10.23.25.44`.
- **`--accesslog=true`** is what we use for access monitoring.
- **Where it runs:** Flannel and the MetalLB speaker run on every node, including the control planes. Traefik runs on the workers, because kubeadm keeps normal pods off the control planes with a taint. This way requests do not take CPU and memory from the API server, and the two replicas can be on different machines.
- Not needed for the function, only hardening: the container runs as non-root with a read-only filesystem, and has resource requests and a memory limit.

### The apps

Both apps from Task 2 run unchanged from their GHCR images. The database URL contains the password, so it is a Secret that is created by hand and not stored in the repository

```bash
kubectl create namespace wildcam
kubectl -n wildcam create secret generic wildcam-db \
  --from-literal=DATABASE_URL='postgresql://admin:<password>@10.23.25.21:5432/db'
kubectl apply -f wildcam/apps.yaml
kubectl apply -f wildcam/ingress.yaml
kubectl -n wildcam rollout status deploy/land-air
kubectl -n wildcam rollout status deploy/sea
```

`k8s/wildcam/apps.yaml`, shown for Sea Cam (Land & Air Cam is the same with `land-air`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sea
  namespace: wildcam
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sea
  template:
    metadata:
      labels:
        app: sea
    spec:
      topologySpreadConstraints:          # one replica per worker
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: sea
          matchLabelKeys: [pod-template-hash]
      containers:
        - name: sea
          image: ghcr.io/stelzerkatharina/wildcam-sea:latest
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: wildcam-db
                  key: DATABASE_URL
            - name: BASE_PATH             # the app serves under this prefix itself
              value: /sea
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
          livenessProbe:
            httpGet:
              path: /health
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: sea
  namespace: wildcam
spec:
  selector:
    app: sea
  ports:
    - name: http
      port: 80
      targetPort: http
```

- **`replicas: 3` with `topologySpreadConstraints`:** one pod per worker, so the load is spread and one worker can fail. `matchLabelKeys: [pod-template-hash]` only counts pods of the same rollout, so the pods are also spread evenly after an update.
- **Probes on `/health`:** only pods that answer get traffic, a hanging pod is restarted.
- **Service:** one stable name and address inside the cluster for the three pods; it balances between them.

`k8s/wildcam/ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: wildcam
  namespace: wildcam
spec:
  ingressClassName: traefik
  rules:
    - http:
        paths:
          - path: /land-air
            pathType: Prefix
            backend:
              service:
                name: land-air
                port:
                  name: http
          - path: /sea
            pathType: Prefix
            backend:
              service:
                name: sea
                port:
                  name: http
```

The prefix is not stripped: each app serves under its own `BASE_PATH`, as in Task 2.

From the Mac the apps open at:

- `http://10.23.25.44/land-air/`: Land & Air Cam
- `http://10.23.25.44/sea/`: Sea Cam

### Second control plane

With one control plane, nobody can manage the cluster while that VM is down, and its disk holds the only copy of the cluster data. The second control plane is a first step towards a fail-safe. It is called `control-plane-secondary` and has the same size as the first one.

#### Same steps as for the first control plane

It needs the same base: a Debian 13 VM with the user `control-plane` ("Control plane VM"), all steps of "Prepare a node for Kubernetes", and a static address ("Static address for the control plane"). Only these values are different:

| | First control plane | Second control plane |
|---|---|---|
| Host name | `control-plane` | `control-plane-secondary` |
| Address in `/etc/network/interfaces` | `10.23.25.31/26` | `10.23.25.32/26` |
| Command | `kubeadm init` | `kubeadm join --control-plane` |

The line `10.23.25.31 k8s-api` in `/etc/hosts` is the same at first, because the new node joins through the first control plane.

#### Join instead of init

Both control planes must use the same certificates. kubeadm can store them encrypted in the cluster, but deletes them after two hours, so the ones from `kubeadm init --upload-certs` were gone. On the **first** control plane, upload them again and create the join command:

```bash
sudo kubeadm init phase upload-certs --upload-certs       # the last line is the certificate key
sudo kubeadm token create --print-join-command --certificate-key <certificate key>
```

On the **second** control plane, run the printed command with its own address added:

```bash
sudo kubeadm join k8s-api:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane --certificate-key <certificate key> \
  --apiserver-advertise-address 10.23.25.32
```

- **`--control-plane`:** starts an API server, controller manager, scheduler and etcd member on this node. Without it, the node would become a worker.
- **`--certificate-key`:** decrypts the certificates from the cluster. The key is a secret, just like the token.
- The pod network is already known to the cluster. Flannel, kube-proxy and the MetalLB speaker start on the new node by themselves.

kubectl for the normal user is set up with the same commands as on the first control plane.

#### After the join

`k8s-api` still points to the first control plane. On the second one it should point to its own API server:

```bash
sudo sed -i 's/^10\.23\.25\.31 k8s-api$/10.23.25.32 k8s-api/' /etc/hosts
sudo systemctl restart kubelet
```

Both CoreDNS pods were created when the first control plane was the only node, so both ran there. After a restart they run on two different workers, and DNS in the cluster no longer depends on one control plane:

```bash
kubectl -n kube-system rollout restart deployment coredns
```

Check the nodes and the etcd members:

```bash
kubectl get nodes -o wide
kubectl -n kube-system get pods -l tier=control-plane -o wide
kubectl -n kube-system exec etcd-control-plane-secondary -- etcdctl \
  --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
  member list -w table
```

```text
NAME                      STATUS   ROLES           VERSION   INTERNAL-IP   OS-IMAGE                       CONTAINER-RUNTIME
control-plane             Ready    control-plane   v1.37.4   10.23.25.31   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
control-plane-secondary   Ready    control-plane   v1.37.4   10.23.25.32   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
k8s-worker-1              Ready    worker          v1.37.4   10.23.25.41   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
k8s-worker-2              Ready    worker          v1.37.4   10.23.25.42   Debian GNU/Linux 13 (trixie)   containerd://2.4.3
k8s-worker-3              Ready    worker          v1.37.4   10.23.25.43   Debian GNU/Linux 13 (trixie)   containerd://2.4.3

etcd-control-plane                                1/1   Running   10.23.25.31   control-plane
etcd-control-plane-secondary                      1/1   Running   10.23.25.32   control-plane-secondary
kube-apiserver-control-plane                      1/1   Running   10.23.25.31   control-plane
kube-apiserver-control-plane-secondary            1/1   Running   10.23.25.32   control-plane-secondary
kube-controller-manager-control-plane             1/1   Running   10.23.25.31   control-plane
kube-controller-manager-control-plane-secondary   1/1   Running   10.23.25.32   control-plane-secondary
kube-scheduler-control-plane                      1/1   Running   10.23.25.31   control-plane
kube-scheduler-control-plane-secondary            1/1   Running   10.23.25.32   control-plane-secondary

ID                 STATUS    NAME                      PEER ADDRS                 CLIENT ADDRS               IS LEARNER
17a6970c64c9d535   started   control-plane-secondary   https://10.23.25.32:2380   https://10.23.25.32:2379   false
fc29843272447c77   started   control-plane             https://10.23.25.31:2380   https://10.23.25.31:2379   false
```

`IS LEARNER false` means that both are full etcd members.

#### Test: switch off the first control plane

1. On the Mac, request both apps all the time:

```bash
bash -c 'end=$((SECONDS+540)); while [ $SECONDS -lt $end ]; do
  for p in land-air sea; do
    c=$(curl -s -o /dev/null -w "%{http_code}" --max-time 3 http://10.23.25.44/$p/)
    echo "$(date +%T) $p $c"
  done; sleep 0.5; done' > ~/failtest-cp.log
```

2. On the Proxmox host, switch the first control plane off:

```bash
qm shutdown 109 --timeout 180
qm status 109                       # must say "stopped"
```

3. On the second control plane, see what still works:

```bash
kubectl get nodes --request-timeout=20s
ps -eo lstart,comm | grep -E 'etcd|kube-apiserver'      # running, and since when
```

4. Switch the first control plane on again, wait a minute and check:

```bash
qm start 109                        # on the Proxmox host
kubectl get nodes                   # on the second control plane
awk '{print $2,$3}' ~/failtest-cp.log | sort | uniq -c        # on the Mac
```

**Result:**

| Time | Observation |
|---|---|
| 22:58:50 | Request loop started, all five nodes `Ready` |
| 22:59:01 | `qm shutdown 109` |
| 22:59:56 | The VM is still shutting down, but its etcd is already gone: `kubectl` on the second control plane fails |
| 23:00:32 | VM `109` is `stopped` |
| 23:00:55 | `qm start 109` |
| 23:03:02 | All five nodes are `Ready` again, without any manual repair |

Step 3, on the second control plane. Its etcd and API server are running, but etcd has no majority and does not answer:

```text
Error from server: etcdserver: request timed out

Tue Dec 15 22:37:06 2026 etcd
Tue Dec 15 22:54:33 2026 kube-apiserver
```

Step 4, after the first control plane was back:

```text
NAME                      STATUS   ROLES           VERSION
control-plane             Ready    control-plane   v1.37.4
control-plane-secondary   Ready    control-plane   v1.37.4
k8s-worker-1              Ready    worker          v1.37.4
k8s-worker-2              Ready    worker          v1.37.4
k8s-worker-3              Ready    worker          v1.37.4

    445 land-air 200
    445 sea 200
```

All 890 requests between 22:58:50 and 23:03:20 were answered with `200`. The apps did not notice that the first control plane was off.

#### What this protects against, and what not

- **The apps** do not need the control plane to answer requests. The workers keep their running pods and network rules.
- **The cluster data and certificates** now exist on two machines.
- **`kubectl` does not work while one of the two control planes is off.** etcd only answers when more than half of its members are reachable, and with two members that means both. Until then nothing can be changed, and pods of a failed worker are not replaced.

The next step would be a third control plane, because two out of three are a majority. Then `k8s-api` also needs a shared address (for example with kube-vip), since the workers still use `10.23.25.31`.

## Subtask 3.3: monitoring with command line tools 

All commands run on the control plane as the user `control-plane`. 

### metrics-server (needed for kubectl top)

`kubectl top` reads CPU and memory use from the metrics-server, which is not part of a kubeadm cluster. The flag `--kubelet-insecure-tls` is needed because the kubelets of a kubeadm cluster use self-signed certificates that the metrics-server cannot verify.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deploy/metrics-server
```

`latest` was `v0.9.1` when we installed it; the fixed link is `https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml`.

### 1. Cluster startup (after a reboot, and first thing every day)

Is the node software running, does the API server answer, are all nodes and workloads back?

```bash
systemctl is-active containerd kubelet      # on any node
kubectl get --raw '/readyz?verbose' | tail -1
kubectl get nodes
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get deploy,ds -A
```

```text
active
active
readyz check passed

NAME            STATUS   ROLES           AGE   VERSION
control-plane   Ready    control-plane   45m   v1.37.4
k8s-worker-1    Ready    worker          19m   v1.37.4
k8s-worker-2    Ready    worker          19m   v1.37.4
k8s-worker-3    Ready    worker          19m   v1.37.4

No resources found            <- no pod that is not Running

kube-system     deployment.apps/coredns         2/2
kube-system     deployment.apps/metrics-server  1/1
metallb-system  deployment.apps/controller      1/1
traefik         deployment.apps/traefik         2/2
wildcam         deployment.apps/land-air        3/3
wildcam         deployment.apps/sea             3/3
kube-flannel    daemonset.apps/kube-flannel-ds  4
kube-system     daemonset.apps/kube-proxy       4
metallb-system  daemonset.apps/speaker          4
```

A pod that keeps crashing can still be in the phase `Running`, so `--field-selector=status.phase!=Running` alone is not enough. The last command shows whether all replicas are really ready.

If a node stays `NotReady`:

```bash
kubectl describe node <node>             # conditions and events
sudo journalctl -u kubelet -n 50         # on the node: kubelet log
sudo ctr -n k8s.io containers ls         # on the node: containers as containerd sees them
```

The cluster comes back without manual steps: all VMs have Start at boot in Proxmox, kubelet and containerd are enabled in systemd, and the control-plane components are static pods that kubelet starts by itself.

### 2. Resource monitoring

```bash
kubectl top nodes
kubectl top pods -n wildcam
kubectl top pods -A --sort-by=memory | head
kubectl top pods -n traefik --containers
```

```text
NAME                      CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
control-plane             90m          2%       822Mi           21%
control-plane-secondary   74m          1%       775Mi           20%
k8s-worker-1              38m          0%       1000Mi          34%
k8s-worker-2              29m          0%       691Mi           24%
k8s-worker-3              34m          0%       632Mi           21%

NAME                        CPU(cores)   MEMORY(bytes)
land-air-57b9f5957f-bv94l   1m           34Mi
land-air-57b9f5957f-qgwff   1m           51Mi
land-air-57b9f5957f-vkx7p   1m           25Mi
sea-6779545648-fgmvd        1m           51Mi
sea-6779545648-th6jd        1m           33Mi
sea-6779545648-z4w66        1m           25Mi

NAMESPACE        NAME                                              CPU(cores)   MEMORY(bytes)
kube-system      kube-apiserver-control-plane                      22m          315Mi
kube-system      kube-apiserver-control-plane-secondary            18m          217Mi
traefik          traefik-9fff94b5f-zlbnm                           1m           144Mi
traefik          traefik-9fff94b5f-2944z                           1m           140Mi
kube-system      kube-controller-manager-control-plane             8m           82Mi
```

`100m` is a tenth of one CPU core. `kubectl top` shows what is used right now. What the pods have reserved on a node, and whether the node reports pressure, is shown by:

```bash
kubectl describe node k8s-worker-1 | sed -n '/Allocated resources/,/Events/p'
kubectl get nodes -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,MEM_PRESSURE:.status.conditions[?(@.type=="MemoryPressure")].status,DISK_PRESSURE:.status.conditions[?(@.type=="DiskPressure")].status'
```

```text
  Resource           Requests     Limits
  cpu                450m (11%)   0 (0%)
  memory             570Mi (19%)  1280Mi (44%)

NAME                      READY   MEM_PRESSURE   DISK_PRESSURE
control-plane             True    False          False
control-plane-secondary   True    False          False
k8s-worker-1              True    False          False
k8s-worker-2              True    False          False
k8s-worker-3              True    False          False
```

Problems usually show up first as restarts or warning events:

```bash
kubectl get pods -A                                   # column RESTARTS
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail
```


### 3. Access monitoring

Every request through the ingress controller is one line in Traefik's access log. It shows the client, the request, the status code, the Ingress rule and the pod that answered.

```bash
kubectl -n traefik logs -l app=traefik --tail=20 --prefix     # last requests of both Traefik pods
kubectl -n traefik logs -l app=traefik -f                     # follow live
```

```text
10.244.1.0 - - [14/Dec/2026:01:01:23 +0000] "POST /land-air/observations HTTP/1.1" 303 0 "-" "-" 16 "wildcam-wildcam-land-air@kubernetes" "http://10.244.3.9:8080" 18ms
10.244.1.0 - - [14/Dec/2026:01:01:23 +0000] "GET /land-air/ HTTP/1.1" 200 1809 "-" "-" 17 "wildcam-wildcam-land-air@kubernetes" "http://10.244.1.5:8080" 10ms
```

Requests per pod and per status code:

```bash
kubectl -n traefik logs -l app=traefik --tail=-1 | grep -oE '"wildcam-[a-z-]+@kubernetes" "http://[0-9.:]+"' | sort | uniq -c
kubectl -n traefik logs -l app=traefik --tail=-1 | grep 'HTTP/1.1"' | awk '{print $9}' | sort | uniq -c
```

```text
      5 "wildcam-wildcam-land-air@kubernetes" "http://10.244.1.5:8080"
      5 "wildcam-wildcam-land-air@kubernetes" "http://10.244.2.8:8080"
      5 "wildcam-wildcam-land-air@kubernetes" "http://10.244.3.9:8080"
      3 "wildcam-wildcam-sea@kubernetes" "http://10.244.1.6:8080"
      4 "wildcam-wildcam-sea@kubernetes" "http://10.244.2.9:8080"
      5 "wildcam-wildcam-sea@kubernetes" "http://10.244.3.8:8080"

     25 200
      1 301
      1 303
      3 404
```

The client address in the log is a cluster-internal one (`10.244.x.0`), not the real client: kube-proxy replaces the source address when it forwards a request from the node that holds `10.23.25.44` to a Traefik pod. externalTrafficPolicy: Local on the Traefik Service would keep the real address; we left the default.

**What is reachable from outside, and through which node:**

```bash
kubectl get ingress,svc -A
kubectl -n metallb-system get ipaddresspool,l2advertisement
kubectl get events -A --field-selector reason=nodeAssigned
```

```text
wildcam   ingress/wildcam   traefik   *   10.23.25.44   80
traefik   service/traefik   LoadBalancer   10.106.11.193   10.23.25.44   80:30792/TCP
ipaddresspool.metallb.io/lan-pool   ["10.23.25.44-10.23.25.48"]
service/traefik   announcing from node "k8s-worker-3" with protocol "layer2"
```

Only the Traefik Service has an external address. Everything else is `ClusterIP`, reachable only inside the cluster.

**Who may do what in the cluster:**

```bash
kubectl auth whoami
kubectl auth can-i --list --as=system:serviceaccount:traefik:traefik
```

```text
Username   kubernetes-admin
Groups     [kubeadm:cluster-admins system:authenticated]
```

The second command shows that Traefik's service account may only read Services, Secrets, Nodes, Ingresses, IngressClasses and EndpointSlices, and update the Ingress status.

**Application logs:**

```bash
kubectl -n wildcam logs deploy/sea --tail=20
kubectl -n wildcam logs -l app=land-air --prefix --tail=20    # all three replicas
```

The apps do not log single requests; those are only in Traefik's access log. Here we see the start message and errors, for example `Database not reachable`.

### 4. Extension by further worker nodes

1. Add the worker to `k8s_worker_vms` in `ansible/inventory/group_vars/all/k8s.yml` (name, free VMID, free address):

```yaml
  - name: k8s-worker-4
    vmid: 114
    ip: 10.23.25.40
```

2. Add the same name to the group `k8s_workers` in `ansible/inventory/hosts.yml`.
3. Run the playbook again. Existing VMs and joined nodes are skipped:

```bash
ansible-playbook k8s.yml
```

4. Check the new node and use it for the apps:

```bash
kubectl get nodes
kubectl top nodes
kubectl -n wildcam scale deploy/land-air deploy/sea --replicas=4
```

`kubectl scale` only lasts until `apps.yaml` is applied again, so `replicas` has to be set to `4` in that file too.

### 5. Worker failure test

Goal: show that the apps keep answering when one worker goes away. We shut down `k8s-worker-3` (VM `113`), which at that moment ran one pod of each app and held the load balancer address `10.23.25.44`.

Request loop on the control plane, about two requests per second to each app, every status code logged:

```bash
nohup bash -c 'end=$((SECONDS+540)); while [ $SECONDS -lt $end ]; do
  for p in land-air sea; do
    c=$(curl -s -o /dev/null -w %{http_code} --max-time 3 http://10.23.25.44/$p/)
    echo "$(date +%T) $p $c"
  done; sleep 0.5; done' > ~/failtest.log 2>&1 &
```

Shut the worker down on the Proxmox host, watch from the control plane, start it again after about seven minutes:

```bash
qm shutdown 113 --timeout 90        # on nuc
kubectl get nodes                   # on the control plane
kubectl -n wildcam get pods -o wide
kubectl get events -A --field-selector reason=nodeAssigned
qm start 113                        # on nuc
kubectl wait --for=condition=Ready node/k8s-worker-3 --timeout=240s
```

| Time | Observation |
|---|---|
| 02:05:49 | Baseline: 4 nodes `Ready`, one pod of each app per worker, `10.23.25.44` announced from `k8s-worker-3` |
| 02:06:04 | `qm shutdown 113`. The command gave up after its 90 s timeout ("VM quit/powerdown failed"); the VM finished shutting down later by itself |
| 02:08:06 | `k8s-worker-3` is `NotReady`. MetalLB announces `10.23.25.44` from `k8s-worker-1` instead |
| 02:13:22 | More than five minutes after the node was lost: its two app pods are `Terminating`, and replacement pods run on `k8s-worker-1`. Three replicas of each app are running again |
| 02:13:22 | `qm start 113` |
| 02:14:21 | `k8s-worker-3` is `Ready` again, the old pods are gone, `10.23.25.44` is announced from `k8s-worker-3` again |

```bash
awk '{print $2,$3}' ~/failtest.log | sort | uniq -c
```

```text
    954 land-air 200
    954 sea 200
```

All 1908 requests between 02:05:49 and 02:14:21 were answered with `200`; not a single one failed.

This shows that the apps and Traefik survive the loss of a worker. It does not show how fast MetalLB moves the address: the loop ran on a cluster node, and there kube-proxy handles `10.23.25.44` itself, so the requests never depended on the node that announces the address. The shutdown was also a slow, clean one.

**Second run from outside the cluster.** The same test from the Mac, with a hard stop that works like a power failure:

1. On the control plane, find the node that announces `10.23.25.44`. This is the worker to stop (here `k8s-worker-3`, VM `113`):

```bash
kubectl get events -A --field-selector reason=nodeAssigned
```

2. On the Mac, start the loop in a second terminal:

```bash
bash -c 'end=$((SECONDS+540)); while [ $SECONDS -lt $end ]; do
  for p in land-air sea; do
    c=$(curl -s -o /dev/null -w "%{http_code}" --max-time 3 http://10.23.25.44/$p/)
    echo "$(date +%T) $p $c"
  done; sleep 0.5; done' > ~/failtest-mac.log
```

3. On the Proxmox host, cut the power, wait about seven minutes and start the VM again:

```bash
qm stop 113
qm start 113
```

4. On the Mac, count the answers and look at the failed ones (`000` = no answer within three seconds). The first and last failed line show how long the disturbance lasted:

```bash
awk '{print $2,$3}' ~/failtest-mac.log | sort | uniq -c
grep -v ' 200$' ~/failtest-mac.log
```

**Result** (15 Dec 2026):

| Time | Observation |
|---|---|
| 23:06:40 | Request loop started |
| 23:07:29 | `qm stop 113` |
| 23:07:36 | First successful answers after the power cut |
| 23:08:18 | Last failed request |
| 23:16:29 | `k8s-worker-3` is `NotReady`, its pods are `Terminating`, and the replacement pods are running on the other workers |
| 23:16:41 | `qm start 113` |
| 23:17:34 | `10.23.25.44` is announced from `k8s-worker-3` again |

```text
    828 land-air 200
    829 sea 200
      7 land-air 000
      6 sea 000
```

13 of 1670 requests failed, all of them in the first 49 seconds. There are two phases:

- **The first seven seconds:** no request was answered. In this time another node has to notice the failure and take over `10.23.25.44`.
- **Until 23:08:18:** about one request in three failed. One of the three pods of each app was on the dead worker, and Kubernetes keeps sending requests to it until the node counts as `NotReady`. That takes about 50 seconds.

With the clean shutdown in the first run, nothing failed, because the pods kept answering until the node was already `NotReady`. A sudden power failure is the harder case.

The events, read at 23:20:10, show the takeover: `k8s-worker-1` announced the address while `k8s-worker-3` was off, and `k8s-worker-3` got it back after its restart:

```text
12m     service/traefik   announcing from node "k8s-worker-1" with protocol "layer2"
2m36s   service/traefik   announcing from node "k8s-worker-3" with protocol "layer2"
```

After the worker came back, the pods were not moved back: `k8s-worker-3` ran no app pod and `k8s-worker-1` ran two of each app. Kubernetes only places pods when they are created. A rolling restart creates them anew, one at a time, so the apps stay reachable:

```bash
kubectl -n wildcam rollout restart deploy/land-air deploy/sea
kubectl -n wildcam rollout status deploy/land-air
kubectl -n wildcam rollout status deploy/sea
kubectl -n wildcam get pods -o wide
```

```text
land-air-57b9f5957f-9rdmx  1/1  Running  k8s-worker-2
land-air-57b9f5957f-bv94l  1/1  Running  k8s-worker-3
land-air-57b9f5957f-qgwff  1/1  Running  k8s-worker-1
sea-6779545648-fgmvd       1/1  Running  k8s-worker-3
sea-6779545648-t5nqc       1/1  Running  k8s-worker-2
sea-6779545648-th6jd       1/1  Running  k8s-worker-1
```

### 6. Daily check with Ansible

The checks from sections 1 to 3 are always the same, so we put them into a playbook. It asks all nodes, compares the answers with what we expect, and saves the result as a dated file.

#### Step 1: do it by hand and write down what "healthy" means

A playbook can only judge an answer if we know what a good one looks like. All of these commands can be typed by hand first:

| Question | Command by hand | Where | Healthy if |
|---|---|---|---|
| Is the node software running? | `systemctl is-active containerd kubelet` | every node | two times `active` |
| Is there space on the disk? | `df -h /` | every node | below 80 % |
| Does the API server answer? | `kubectl get --raw /readyz` | control plane | `ok` |
| Are all nodes there? | `kubectl get nodes` | control plane | `STATUS` is exactly `Ready` |
| Are all pods healthy? | `kubectl get pods -A` | control plane | `Running` and all containers ready (`1/1`), or `Completed` |
| Is a node overloaded? | `kubectl top nodes` | control plane | CPU and memory below 80 % |
| What do the apps use? | `kubectl top pods -n wildcam` | control plane | only logged |
| Were there warnings? | `kubectl get events -A --field-selector type=Warning` | control plane | only logged |
| Do users reach the apps? | `curl -s -o /dev/null -w "%{http_code}" http://10.23.25.44/sea/` | Mac | `200` |

The last one is the most important: it comes from outside the cluster and needs MetalLB, Traefik, the app and the database at the same time.

#### Step 2: turn every command into a task

`ansible/k8s-monitor.yml` uses the inventory from Subtask 3.2 and has three parts:

| Play | Hosts | What it does |
|---|---|---|
| 1 | all nodes | `systemctl` and `df` |
| 2 | `k8s_control_plane[0]` (the first one) | all `kubectl` commands |
| 3 | `localhost` (the Mac) | requests both apps, evaluates the answers, writes the log file |

Every task runs one command from the table and keeps its output in a variable:

```yaml
- name: Read the cluster state on the control plane
  hosts: k8s_control_plane[0]
  gather_facts: false
  ignore_unreachable: true
  ignore_errors: true
  tasks:
    - name: CPU and memory of the nodes
      ansible.builtin.command: kubectl top nodes --no-headers
      register: mon_top_nodes
      changed_when: false
      failed_when: false
      timeout: 20
```

- **`changed_when: false`:** the playbook only reads, so Ansible should not report a change.
- **`failed_when: false`, `ignore_errors: true` and `ignore_unreachable: true`:** normally Ansible stops at the first error. Here a broken node is exactly what we want to find, so it continues and the evaluation comes at the end.
- **`timeout: 20`:** Ansible keeps its SSH connections open. If a node loses power in the meantime, a command over the old connection would hang for many minutes. That happened in our first try during the failure test.

#### Step 3: compare the answers

The template `ansible/templates/k8s-monitor.txt.j2` writes one line per check, `OK` or `PROBLEM`, and below a problem the lines that caused it. It removes the healthy lines from the output; what is left is a problem. For the nodes:

```jinja
{{ check('All nodes Ready', cp.mon_nodes.stdout_lines | default(no_answer, true)
   | reject('search', '^\\S+\\s+Ready\\s') | list) }}
```

- If a command gives no answer (control plane off, metrics-server missing), this counts as a problem too. Otherwise an empty list would look healthy.
- Backslashes have to be doubled inside the template. With a single one, the check that compares both numbers in `1/1` reported healthy pods as problems.

The last task ends the run as `failed` if there is a `PROBLEM` line, so the exit code can be used by other tools.

#### Step 4: run it

```bash
cd TraefikEnjoyers/ansible
ansible-playbook k8s-monitor.yml
ls ~/k8s-monitor/                  # one file per run: summary and full command output
```

On a Mac that did not create the workers, first do the `ssh-copy-id` steps from "Preparation" and run `ansible-playbook k8s.yml --tags provision` once. It keeps the existing VMs and writes the host keys that Ansible needs to connect.

```text
OK       control-plane: containerd and kubelet active
OK       control-plane: disk below 80 %
OK       control-plane-secondary: containerd and kubelet active
OK       control-plane-secondary: disk below 80 %
OK       k8s-worker-1: containerd and kubelet active
OK       k8s-worker-1: disk below 80 %
OK       k8s-worker-2: containerd and kubelet active
OK       k8s-worker-2: disk below 80 %
OK       k8s-worker-3: containerd and kubelet active
OK       k8s-worker-3: disk below 80 %
OK       API server ready
OK       All nodes Ready
OK       All pods Running and ready
OK       CPU and memory of all nodes below 80 %
OK       http://10.23.25.44/land-air/ answers
OK       http://10.23.25.44/sea/ answers
Warning events: 100 (listed below, not counted as a problem)
```

The 100 warnings are the reason why events are only logged: Kubernetes keeps them for one hour, so they also show what is already over. Here they come from restarting the workers less than an hour before (`Rebooted`, `NodeNotReady`, failed probes while the pods started) and from adding the second control plane. All pods were healthy again.

To see that it really finds problems, we ran it again during the second failure test (section 5), while `k8s-worker-3` was off. The run ended as failed, with these problems:

```text
PROBLEM  k8s-worker-3: containerd and kubelet active
           no answer
PROBLEM  k8s-worker-3: disk below 80 %
           no answer
PROBLEM  All nodes Ready
           k8s-worker-3              NotReady   worker          45h   v1.37.4
PROBLEM  All pods Running and ready
           kube-system      coredns-fdf6f5b89-s59fq      1/1   Terminating   0   38m
           wildcam          land-air-77587b6f6-4xhq4     1/1   Terminating   0   27m
           wildcam          sea-66cf884c75-gwws9         1/1   Terminating   0   27m
PROBLEM  CPU and memory of all nodes below 80 %
           k8s-worker-3              <unknown>   <unknown>   <unknown>   <unknown>
```

The API server, the other nodes and both apps were `OK` in the same run.

New workers need no change: the playbook checks every host in the groups `k8s_control_plane` and `k8s_workers`.

### 7. Activity log

| Date | What we checked | Result | Action |
|---|---|---|---|
| 14 Dec 2026 | Cluster startup after the installation (section 1) | All 4 nodes `Ready`, all pods running | none |
| 14 Dec 2026 | Access log (section 3) | 30 requests, spread over all six app pods; 3 of them `404` | none |
| 14 Dec 2026 | Worker failure test (section 5) | Apps stayed reachable, replacement pods after about five minutes | Rolling restart to spread the pods again |
| 15 Dec 2026 | Nodes and etcd after the second control plane joined (Subtask 3.2) | 5 nodes `Ready`, 2 etcd members `started` | none |
| 15 Dec 2026 | `k8s-monitor.yml` (section 6) | No problems. 100 warning events, from restarting the workers and adding the second control plane | none |
| 15 Dec 2026 | First control plane switched off (Subtask 3.2) | Apps answered all 890 requests; `kubectl` did not work until the VM was back | Started the VM again, the cluster recovered by itself |
| 15 Dec 2026 | Power cut of `k8s-worker-3` (section 5) | 13 of 1670 requests failed in the first 49 seconds, then none | Started the worker again |
| 15 Dec 2026 | `k8s-monitor.yml` while `k8s-worker-3` was off (section 6) | Found the missing node and its pods | Added a timeout to the playbook, because it hung at first |
