# tms-gateway

Nginx reverse proxy and API/WebSocket gateway for **VNH-TMS**, built on **`nginx:1.27-alpine`**.

## Responsibilities

- **Unified Entry Point:** Routes incoming traffic from Cloudflare Tunnel to internal Docker services without exposing service ports directly.
- **HTTP & WebSocket Routing:**
  - `/` → `tms-client:3000`
  - `/socket.io` → `tms-chat:3050` (WebSocket upgrade, `3600s` timeout)
  - `/notification-ws/...` → `tms-notification:3040` (WebSocket upgrade)
- **Resilient Upstream Resolution:** Uses Docker's embedded DNS resolver (`127.0.0.11`) so container restarts update upstream IPs automatically.
- **Large Upload Support:** Configured with `client_max_body_size 50M` to support chat attachments and voice clips up to `25 MB` plus multipart overhead.

## Repository Structure

- `config/` — Nginx virtual host configs (`default.conf`, reference host templates, deployment notes).
- `Dockerfile` — Production `nginx:1.27-alpine` image definition.

## Local Validation

```bash
docker build -t tms-gateway:local .
docker run --rm -p 3001:3001 tms-gateway:local
```

> Replace placeholder values (`<SSH_USER>@<VM_HOST>`) with your own server credentials when deploying manually.

## CI/CD

GitHub Actions validates Docker Hub credentials and pushes the image on `develop` and `main` (`concurrency` enabled).
