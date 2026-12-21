# Segmented Network Security Lab (pfSense)

A virtual enterprise-style network built in VirtualBox, with a pfSense firewall separating a staff network from a DMZ. The project is built in stages: segmentation and firewall rules first, then hardening and additional zones.

![Topology](docs/topology.png)

## What it demonstrates

- Network segmentation with separate interfaces for WAN, Staff (LAN) and DMZ
- Per-interface firewall rule design with a default-deny policy
- One-way trust: the Staff network can reach the DMZ, and the DMZ cannot initiate connections into Staff
- Stateful firewall behavior, verified with rule counters
- DNS design behind a firewall (pfSense DNS Resolver in forwarding mode) and troubleshooting plain-DNS blocking on a restrictive network
- Linux administration: Ubuntu client and server, static addressing with netplan, nginx
- Documented testing with expected and actual results

## Architecture

| Zone | Network | Gateway | Hosts |
|---|---|---|---|
| WAN | VirtualBox NAT, 10.0.2.0/24 | n/a | pfSense WAN |
| Staff (LAN) | `staff`, 10.0.10.0/24 | 10.0.10.1 | Client-Ubuntu (DHCP, 10.0.10.100+) |
| DMZ (OPT1) | `dmz`, 10.0.50.0/24 | 10.0.50.1 | nginx web server, 10.0.50.10 (static) |

The full address plan is in [docs/ip-plan.md](docs/ip-plan.md). Design reasoning is in [docs/architecture.md](docs/architecture.md).

## Traffic policy (summary)

| Direction | Policy |
|---|---|
| Staff to DMZ | HTTP and HTTPS to the web server only, plus ICMP for testing |
| DMZ to Staff | Blocked, all protocols |
| DMZ to internet | HTTP and HTTPS from the web server only (package updates) |
| DNS | Both zones use the pfSense resolver |

The complete rule tables are in [docs/firewall-rules.md](docs/firewall-rules.md).

## Tools and versions

| Component | Version / detail |
|---|---|
| Hypervisor | VirtualBox |
| Firewall | pfSense CE 2.7.2 |
| Client | Xubuntu (Ubuntu), Firefox |
| Web server | Ubuntu Server, nginx |

## Status

Stage 1 (base network, DMZ, firewall rules, testing) is complete. See [docs/limitations-and-roadmap.md](docs/limitations-and-roadmap.md) for known limitations and planned work.

## Documentation

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Zones, addressing, VM settings, design decisions |
| [docs/build-guide.md](docs/build-guide.md) | Steps to reproduce the lab |
| [docs/firewall-rules.md](docs/firewall-rules.md) | Rule sets and the stateful-firewall explanation |
| [docs/testing.md](docs/testing.md) | Test plan with expected and actual results |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Problems encountered, causes and fixes |
| [docs/limitations-and-roadmap.md](docs/limitations-and-roadmap.md) | Known limitations and next steps |
| [journal/](journal/) | Chronological build notes |

## Repository hygiene

- No VM images, `.vbox` files or raw `config.xml` exports are committed (see `.gitignore`).
- Firewall configuration exports are sanitized before publishing: values near `password`, `bcrypt-hash`, `key`, `prv`, `crt`, `secret` and `community` are replaced with `REDACTED`.
- Screenshots have credentials, public IPs and MAC addresses removed.
