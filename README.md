# Proxmox Homelab Infrastructure

A self-hosted homelab running on **Proxmox VE** using isolated Linux containers (LXCs) and **Docker Compose** for network-wide DNS filtering, encrypted remote access, and automated media management.

## Architecture Overview

```text
                        [ Remote Device (Tailscale) ]
                                      |
                               (Encrypted Mesh)
                                      v
+-------------------------------------------------------------------+
|                        Proxmox VE Host                            |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  |   Pi-hole LXC    |  |  Tailscale LXC   |  |    Docker LXC    | |
|  | - Network DNS    |  | - Remote Access  |  | - qBittorrent    | |
|  | - Ad/Tracker     |  | - /dev/net/tun   |  | - Prowlarr       | |
|  |   Filtering      |  |   Routing        |  | - Sonarr         | |
|  +------------------+  +------------------+  | - Radarr         | |
|                                              | - Jellyfin       | |
|                                              | - Jellyseerr     | |
|                                              +------------------+ |
|                                                       |           |
|                                               Unified Storage     |
|                                               Mount Point         |
+-------------------------------------------------------------------+

```

## How I Use My Homelab

Rather than running everything on a single machine or exposing services directly to the public internet, I split responsibilities across isolated Linux containers (LXCs) on **Proxmox VE** and connect them into cohesive workflows:

### 1. Network-Wide DNS Filtering & Ad Blocking (Pi-hole LXC)
* **What it does:** Acts as a local DNS sinkhole across the network to block ads, trackers, and unwanted domains before devices ever load them.
* **Operational focus:** Monitored container resource usage and 15-minute load averages alongside Proxmox CPU allocation to keep DNS resolution responsive without bottlenecks.
![Pi-hole DNS Dashboard](assets/pihole-dashboard.png)

### 2. Zero-Port-Forwarding Remote Access (Tailscale LXC)
* **What it does:** Runs in its own LXC with `/dev/net/tun` passthrough and IP forwarding enabled to act as a **Subnet Router** over an encrypted WireGuard-based mesh network (`tailnet`).
* **Why it matters:** Lets me reach internal Proxmox services, dashboards, and media apps remotely from phones or laptops without opening inbound ports on my home router—and allows mobile DNS/ad-blocking when away from home.

### 3. Automated Media & Streaming Pipeline (Docker LXC)
* **What it does:** Hosts a multi-container **Docker Compose** stack—**Seerr**, **Prowlarr**, **Sonarr**, **Radarr**, **qBittorrent**, and **Jellyfin**—inside a dedicated Docker LXC with the Docker TCP socket kept disabled.
* **End-to-end workflow:**
  1. **Request:** Browse and request movies or shows in **Seerr**.
  2. **Index & Search:** **Radarr** and **Sonarr** query **Prowlarr** to find matching releases.
  3. **Download & Hardlink:** **qBittorrent** downloads to a unified `/mnt/storage` (`/data`) volume mount so files can be organized/hardlinked cleanly without duplicating storage.
  4. **Stream:** **Jellyfin** indexes the library for local or Tailscale-connected streaming.
![Media Library](assets/jellyfin-dashboard.png)![Media Library](assets/jellyfin-browsing.png)

### 4. Storage Layout & Safe Experimentation (Proxmox VE)
* **Storage separation:** Separates Proxmox host OS/system space from thin-provisioned container storage (`local-lvm`) and templates/ISOs/backups (`local`).
* **Safe changes:** Uses snapshots, container templates, and pre-push security checks across the router perimeter, Pi-hole listener, Tailscale routes, and Docker exposure before rolling out changes.
![Proxmox LXC Containers](assets/proxmox-lxc-overview.png)

![Homelab Architecture](assets/homelab-architecture.png)



