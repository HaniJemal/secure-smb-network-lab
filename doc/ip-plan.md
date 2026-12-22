# IP plan

| Zone | Subnet | Gateway | DHCP range | Static / assigned | Stage |
|---|---|---|---|---|---|
| Staff | 10.0.10.0/24 | 10.0.10.1 | 10.0.10.100 - 10.0.10.200 | .10 - .99 | Week 1 |
| Servers | 10.0.20.0/24 | 10.0.20.1 | None | 10.0.20.10 - 10.0.20.99 | Later |
| Guest | 10.0.30.0/24 | 10.0.30.1 | 10.0.30.100 - 10.0.30.200 | None | Week 2 |
| Mgmt | 10.0.40.0/24 | 10.0.40.1 | None | 10.0.40.10 - 10.0.40.99 | Week 3 |
| DMZ | 10.0.50.0/24 | 10.0.50.1 | None | 10.0.50.10 - 10.0.50.99 | Week 1 |
| VPN | 10.0.60.0/24 | 10.0.60.1 | None | Peers 10.0.60.10 - 10.0.60.50 | Week 2 |

WAN receives its address by DHCP from hypervisor NAT.

## Fixed hosts

| Host | Address |
|---|---|
| nginx web server | 10.0.50.10 |
| Wazuh server | 10.0.40.10 |

WireGuard peers are assigned one /32 address each in the tunnel configuration.
