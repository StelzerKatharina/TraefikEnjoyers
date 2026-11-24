# Traefik (existing Traefik VM)

Traefik separates the services **by port**. The Podman workers get two new entrypoints; the
existing Docker route stays exactly as it is.

| Entrypoint | Port   | Routes to                                              | Defined in                    |
|------------|--------|--------------------------------------------------------|-------------------------------|
| `app`      | `8000` | Docker workers `10.23.25.22–24:8080` (unchanged)        | your existing dynamic file    |
| `land-air` | `8001` | Podman workers `:8081`, Land & Air Cam (`/land-air/`)   | `dynamic/wildcam-podman.yml`  |
| `sea`      | `8002` | Podman workers `:8082`, Sea Cam (`/sea/`)               | `dynamic/wildcam-podman.yml`  |
| `traefik`  | `8080` | dashboard, API, ping                                   | `traefik.yml`                 |

`/` on 8001 and 8002 redirects to the app's path. Every worker is health-checked on `/health`
and leaves the rotation while its app is down. Connection failures are retried on another worker.

`dynamic/wildcam-podman.yml` is **generated** by `ansible/site.yml` from the workers' current
addresses (static: `10.23.25.26–.28`). If an address changes, run the playbook; it rewrites the
file, which you then copy again.

## Deploy on the Traefik VM

This folder has the same layout as Traefik's directory on the VM (`compose.yaml`, `traefik.yml`,
`dynamic/`). `compose.yaml` and `traefik.yml` are the existing files plus the ports and entrypoints
for `land-air` (`:8001`) and `sea` (`:8002`). Nothing else changed in them.

1. Replace `compose.yaml` and `traefik.yml` on the VM with the ones from this folder.
2. Copy `dynamic/wildcam-podman.yml` into the VM's `dynamic/` directory, next to the existing file
   with the Docker route. Leave that file unchanged.
3. Recreate the container, because ports and entrypoints are static configuration:
   `docker compose up -d`.
4. Check:
   ```sh
   curl -I http://<traefik-vm>:8001/          # 302 -> /land-air/
   curl http://<traefik-vm>:8001/health       # ok
   curl http://<traefik-vm>:8002/sea/         # Sea Cam page; "Served by" changes per request
   ```
   The dashboard (`http://<traefik-vm>:8080`) shows the `land-air` and `sea` services with three
   servers each.
