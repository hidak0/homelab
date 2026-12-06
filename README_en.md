# Homelab

This README is in English. [README_ru](README.md) Версия на русском.

Short description: a hands-on DevOps lab running in a local VM (libvirt/KVM on Linux).

Goal: learn the basics of DevOps in practice: Linux, Docker, CI/CD.

## What's inside

- `hello-app`: a small Flask API packaged in Docker.
- `compose.yaml`: a Compose file that starts the app and PostgreSQL together.
- CI: GitHub Actions runs the tests and builds the Docker image on every push.

## Environment

- Host: CachyOS, libvirt/KVM, virt-manager
- VM: Debian 13, SSH key authentication only, ufw firewall

## Requirements (to run inside the VM)

- Docker
- Docker Compose
- Git

## How to run

1. Copy `.env.example` to `.env` with `cp .env.example .env` and set your own password.
2. Inside the VM, run `docker compose up -d --build`.
3. Also inside the VM, run `curl localhost:5000` to check that the app is reachable. The output should be `{"status":"ok"}`.

## What went wrong and what I learned

- The VM did not get an IP address. The DHCP request was visible with `tcpdump` on the `virbr0` bridge, but it was not in the dnsmasq log. The reason: the host ran two firewalls (ufw and a separate table in `/etc/nftables.conf`), and a packet has to pass both. Allowing it in ufw was not enough.
- Docker and ufw. Ports published by Docker are opened bypassing ufw.
- Compose. `healthcheck` and `depends_on`: the app starts only when the database is ready; the database data lives in a volume and survives `docker compose down`.

## Next steps

- Publish the image to GitHub Container Registry
- Practice Ansible to configure the VM
- Monitoring with Prometheus and Grafana