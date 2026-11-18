# Security & Networking Notes

## Design Principles
- **No Public Port Forwarding:** Services are kept off the public internet rather than exposed directly through router port forwards.
- **Encrypted Remote Access:** Tailscale runs in a dedicated LXC container to provide authenticated, encrypted access to the homelab remotely.
- **Local DNS Filtering:** Pi-hole handles DNS resolution and ad/tracker blocking across the network.
- **Least-Privilege Containerization:** Workloads are isolated across separate Proxmox LXCs, and Docker TCP sockets are not exposed insecurely.

## Audit Checklist
1. **Router Perimeter:** Confirm no inbound ports forward directly to internal homelab services.
2. **DNS Listener:** Ensure Pi-hole is not open as an unauthenticated resolver to the public WAN.
3. **Tailscale Access:** Review device authorization, subnet routes, and ACL policies regularly.
4. **Container Exposure:** Verify only required ports are bound and no sensitive credentials or tokens are stored in plaintext config files.
