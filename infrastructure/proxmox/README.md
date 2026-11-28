# Proxmox VE

Single-node Proxmox VE 9.1 install running all lab workloads.
Acts as the hypervisor for both VMs (full Debian) and LXC containers (lightweight services).

---

## Hardware

| Component   | Spec                                  |
|-------------|---------------------------------------|
| CPU         | AMD Ryzen 5 3400G (4C / 8T, Zen+, APU)|
| RAM         | 16 GB DDR4                            |
| Storage     | Local SSD (LVM-thin) for VMs and LXC  |
| Network     | 1× Gigabit Ethernet to managed L2 switch |
| Form factor | Mini desktop, always-on               |

The Ryzen 5 3400G is a deliberate choice: the integrated GPU keeps the system bootable
without a discrete card, and the 4C/8T budget is plenty for the current workload mix.

---

## Software

- Proxmox VE **9.1**
- Debian 12 (Bookworm) as the base for both VMs and LXC templates
- Backups: scheduled vzdump to a local directory (off-site backup planned, see [roadmap](../../docs/roadmap.md))

---

## Access

| Endpoint     | Address                          | Notes                         |
|--------------|----------------------------------|-------------------------------|
| Web UI       | `https://192.168.167.252:8006`     | Admin only, root via PAM      |
| SSH          | `ssh root@192.168.167.252`         | Key-based auth (no passwords) |

Web UI access is restricted to the LAN. No port is exposed to the internet.
Remote access goes through the NetBird mesh (Pi bastion), not by exposing the Proxmox UI.

---

## VMs and LXC

| ID  | Hostname    | Type | IP             | vCPU | RAM    | Role                                         |
|-----|-------------|------|----------------|------|--------|----------------------------------------------|
| 100 | Debian-01      | VM   | 192.168.167.24   | 4    | 4 GB   | k3s node (Traefik, Grafana, Prometheus, n8n) |
| 102 | Disk-Nextcloud | LXC  | 192.168.167.102  | 2    | 2 GB   | Nextcloud + MariaDB (Docker)                 |
| 103 | Proxy-Nginx    | LXC  | 192.168.167.103  | 1    | 512 MB | Nginx reverse proxy + wildcard TLS           |
| 105 | Monitor-Zabbix | LXC  | 192.168.167.105  | 2    | 4 GB   | Zabbix server                                |
| 106 | Secrets-Vault  | LXC  | 192.168.167.106  | 2    | 1 GB   | HashiCorp Vault (PKI for `*.home`)           |
| 107 | Cloud-Floci    | LXC  | 192.168.167.107  | 2    | 2 GB   | Cloud-Floci (LocalStack replacement)         |
| 108 | Dash-Homepage  | LXC  | 192.168.167.108  | 1    | 1 GB   | Homepage dashboard (Docker)                  |

LXC VMIDs match the last octet of their IP. Retired: 101 `dns` (→ AdGuard on the Pi), 104 `wireguard` (→ NetBird).

LXC is preferred for single-purpose services with a small footprint (DNS, web apps).
VMs are used where a full kernel is required (Docker host, future k3s nodes).

---

## Conventions

- LAN is `192.168.167.0/24` (renumbered from `192.168.1.0/24` on 2026-11-28, see [runbook](../../docs/network-renumber-192.168.167.md)).
- LXC containers have static IPs set in Proxmox (`pct` / Terraform), VMID = last octet.
- Physical hosts and the k3s VM get their address from DHCP reservations (MAC → IP) on the router; the Proxmox host is additionally static in `/etc/network/interfaces`.
- Hostnames are short and match the role (`dns`, `nextcloud`, `debian-01`).
- All hosts resolve `*.home` via the AdGuard Home instance.

---

## Maintenance notes

- Snapshots before any non-trivial upgrade.
- `apt update && apt upgrade` weekly on guests, monthly on the host.
- Subscription nag is suppressed; no enterprise repos are configured.
