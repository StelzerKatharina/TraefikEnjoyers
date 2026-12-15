# Podman workers on Proxmox (Ansible)

These playbooks create **new** Ubuntu 22.04 worker VMs **from scratch** on the Proxmox host `nuc`
(10.23.25.50) and run both wild cam apps on each of them with **rootless Podman**. There is no
container daemon: systemd starts `podman run` directly. The existing infrastructure is not
touched. That covers the Docker workers, the Traefik VM and the PostgreSQL VM; the new workers
only connect to the existing database.

```
Proxmox host nuc (10.23.25.50)
├── podman-worker-1   VMID 106  10.23.25.26 ─┐  Ubuntu 22.04 cloud image, 2 cores, 3 GB RAM, 128 GB on
├── podman-worker-2   VMID 107  10.23.25.27  ├─ local-lvm, vmbr0 (created with DHCP, then static
└── podman-worker-3   VMID 108  10.23.25.28 ─┘  addresses), tag "podman", pool "podman"
      user "wildcam" (rootless Podman, systemd user units, lingering)
        wildcam-land-air.service → container :8081  (BASE_PATH=/land-air)
        wildcam-sea.service      → container :8082  (BASE_PATH=/sea)
                │
                └──► existing PostgreSQL VM 10.23.25.21 (DATABASE_URL from the vault)
```

## What runs where

| Play (tags)                          | Runs on                   | Does |
|--------------------------------------|---------------------------|------|
| Proxmox host (`provision`, `configure`) | Proxmox host, SSH as root | Checks the VMIDs, creates pool `podman`, writes the cloud-init vendor snippet (installs `qemu-guest-agent`), downloads the Ubuntu 22.04 cloud image (checksum verified), creates each VM with `qm create … import-from=<image>`, grows the disk, starts it, reads its DHCP address from the guest agent |
| Workers (`configure`)                | the new VMs, SSH          | Installs Podman 3.4 and the rootless prerequisites, disables the root Podman API socket, creates user `wildcam`, deploys one systemd user unit per app, pulls the images, checks both apps answer |

### Why SSH and not the Proxmox API

Creating a VM from a cloud image means importing a disk from a file path. Proxmox allows that only
for `root@pam` itself, and an API token (`root@pam!…`) counts as a different user. So everything
on the Proxmox side runs over SSH as root with `qm`/`pvesh`, and no API token is needed.

### Why there's no Quadlet

Ubuntu 22.04 ships Podman **3.4**, and Quadlet needs Podman 4.4 or newer. So each container gets a
systemd user unit in the same format as `podman generate systemd --new`
(`roles/podman_wildcam/templates/wildcam-app.service.j2`).

## Safety: existing VMs stay unchanged

- Before anything is changed, all configured VMIDs are checked against the cluster. Each one must
  be free, or hold a VM with the expected name **and** the `podman` tag. Otherwise the run stops
  without having changed anything.
- The same check runs again for each VM, and once more after it is created.
- Nothing in these playbooks deletes, stops or reconfigures any other VM.

The only changes on the Proxmox host outside the new VMs:
- the resource pool `podman`
- the snippet file and the downloaded image (both under `/var/lib/vz`)
- if storage `local` doesn't allow the `snippets` content type yet, the play adds it and keeps the
  existing content types

## One-time setup

1. **SSH as root** to `10.23.25.50` must work from your machine (`ssh root@10.23.25.50`).
   Recommended: let root log in with the same 1Password key. In the Proxmox shell, append the
   public key from `vm_ssh_public_keys` to `/root/.ssh/authorized_keys`; then no password is
   needed. If root logs in with a password instead, put it **only** in the Proxmox host's own
   vault file, not in `group_vars/all`:
   ```sh
   mkdir -p inventory/host_vars/pve
   ansible-vault create inventory/host_vars/pve/vault.yml   # ansible_password: "<root password>"
   ```
   (The workers are protected either way: they are always contacted without a password.)
2. **SSH keys for the workers:** `vm_ssh_public_keys` in `inventory/group_vars/all/proxmox.yml`.
   It holds the public half of the ED25519 key stored in 1Password; add teammates' public keys to
   the list. ssh uses the private key through the 1Password SSH agent (`IdentityAgent` in
   `~/.ssh/config`). Approve the request when 1Password asks. The list is enforced on every run:
   new VMs get it through cloud-init, existing VMs through the QEMU guest agent, and keys not in
   the list are removed.
3. **Network:** the VPN in front of `10.23.25.0/24` drops SSH to a host after a few new connections
   in a short time. Other ports stay reachable. So Ansible uses **one** SSH connection to the
   Proxmox host, kept open for 30 minutes, for its own work there and as the hop to the workers on
   the LAN side (`worker_ssh_proxy_jump`, `proxmox_ssh_control_path`). This needs key-based root
   login on the Proxmox host, because the hop can't answer a password prompt. Workers are checked
   against their real host keys, read from Proxmox on every run
   (`~/.ansible/podman_workers_known_hosts`), so reused DHCP addresses can't cause host-key
   warnings.
4. **Secrets.** This repository is public, so the vault file is git-ignored:
   ```sh
   cp vault.example.yml inventory/group_vars/all/vault.yml   # if it doesn't exist yet
   $EDITOR inventory/group_vars/all/vault.yml                # DATABASE_URL of the DB VM
   ansible-vault encrypt inventory/group_vars/all/vault.yml
   ```
5. **Database VM** (VMID 101). PostgreSQL must accept connections from the workers
   (`10.23.25.26–.28`, `pg_hba.conf`). If it already allows the subnet the Docker workers use,
   there's nothing to do.

No extra Ansible collections or Python packages are needed; everything uses `ansible.builtin`.

## Run

```sh
cd ansible
ansible-playbook site.yml --ask-vault-pass                    # VMs → Podman + apps
ansible-playbook site.yml --ask-vault-pass --tags provision   # only create/start the VMs
ansible-playbook site.yml --ask-vault-pass --tags configure   # redeploy apps / pick up new images
```

The first run takes a while: each VM runs a package upgrade and installs the guest agent on first
boot before Ansible can find it. All plays can be run again safely. A rerun pulls the image tag
again and restarts an app only if its image, unit or environment changed. To pin a build, set
`wildcam_image_tag` to a commit SHA in `inventory/group_vars/all/wildcam.yml`.

Changing `worker_cores` or `worker_memory` later updates existing VMs. The change takes effect
the next time the VM reboots.

The last play prints the backend address of every app on every worker, for the Traefik
configuration:

```
/land-air -> http://<worker-ip>:8081   (podman-worker-1)
/sea      -> http://<worker-ip>:8082   (podman-worker-1)
...
```

It also writes the matching Traefik route file, `traefik/dynamic/wildcam-podman.yml`: Land & Air on
`:8001` and Sea on `:8002`, with health checks on `/health`. The paths are not stripped, because
each app serves under its own base path. See [`../traefik/README.md`](../traefik/README.md) for
deploying it on the Traefik VM.

## Kubernetes cluster (Task 3)

The control plane (`10.23.25.31`) was installed by hand; the workers come from these playbooks.

```sh
ansible-playbook k8s.yml            # create, prepare and join the workers (tags: provision, configure, join)
ansible-playbook k8s-monitor.yml    # daily health check, read-only; logs to ~/k8s-monitor
```

Settings are in `inventory/group_vars/all/k8s.yml`. `k8s-monitor.yml` ends as failed if it finds a problem.

## Looking at a worker

```sh
# through the Proxmox host, with the verified host keys
ssh -J root@10.23.25.50 -o UserKnownHostsFile=~/.ansible/podman_workers_known_hosts ansible@<worker-ip>
sudo systemctl --user -M wildcam@ status wildcam-land-air wildcam-sea
cd /tmp && sudo -u wildcam XDG_RUNTIME_DIR=/run/user/$(id -u wildcam) podman ps   # containers run as "wildcam", not root
sudo journalctl _UID=$(id -u wildcam) --user-unit wildcam-sea -n 50
```

## Removing a worker (manual)

```sh
ssh root@10.23.25.50 'qm stop 108 && qm destroy 108 --purge'
```

## Troubleshooting

- **Waiting for the DHCP address times out.** The guest agent is installed by cloud-init on first
  boot, after the package upgrade. Check the VM console in Proxmox, and check that there's a DHCP
  server on `vmbr0`. `worker_ip_wait_retries` controls how long the play waits.
- **`REMOTE HOST IDENTIFICATION HAS CHANGED`** in your own `ssh` to a worker: the address belonged
  to another machine before (DHCP). Ansible isn't affected, because it uses its own verified file.
  For manual logins, use the command under "Looking at a worker", or `ssh-keygen -R <worker-ip>`.
- **Stuck at "Wait until the worker accepts SSH"**: check for a 1Password approval prompt
  ("Allow … to use SSH key"). If ssh falls back to another key, the worker doesn't have the
  1Password key yet. Run the playbook again: it installs the keys from `vm_ssh_public_keys`
  through the guest agent before it connects.
- **SSH to a host over the VPN suddenly times out** while ping and other ports still work: that's
  the VPN's limit on new SSH connections. Wait a few minutes; avoid repeated manual `ssh`
  attempts. An exception for your VPN address in that limit is the permanent fix.
- **App doesn't answer** (the `configure` play fails on the last check): the app gives up after a
  minute without a database connection. See
  `journalctl _UID=$(id -u wildcam) --user-unit wildcam-<app>` on the worker. It's usually
  `pg_hba.conf` on the DB VM. One more cause: rootless containers use slirp4netns, which
  uses `10.0.2.0/24` internally. A database address inside that range isn't reachable from
  the containers.
