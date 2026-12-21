# IP Plan

| Zone | Subnet | Gateway (pfSense) | Hosts |
|------|--------|-------------------|-------|
| WAN | Hypervisor NAT (DHCP) | n/a | pfSense WAN, Kali (Week 4) |
| Staff | 10.0.10.0/24 | 10.0.10.1 | Linux client (DHCP .100-.200) |
| Servers | 10.0.20.0/24 | 10.0.20.1 | Future internal servers |
| Guest | 10.0.30.0/24 | 10.0.30.1 | Guest test client |
| Mgmt | 10.0.40.0/24 | 10.0.40.1 | Wazuh server (10.0.40.10) |
| DMZ | 10.0.50.0/24 | 10.0.50.1 | nginx web server (10.0.50.10) |
| VPN | 10.0.60.0/24 | 10.0.60.1 | WireGuard clients (Week 2) |

**Conventions:** third octet = zone, gateway is always .1, servers use static addresses below .100, clients use DHCP.
