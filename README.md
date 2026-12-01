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
