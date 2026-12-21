# Architecture

## Overview

A single pfSense firewall VM connects three networks: a WAN on VirtualBox NAT, a Staff network (LAN) for client machines, and a DMZ for public-facing servers. Segmentation uses separate virtual adapters. VLANs are not configured.

## Addressing

| Host / interface | Network | Address | Notes |
|---|---|---|---|
| pfSense WAN (em0) | VirtualBox NAT | 10.0.2.15/24 | DHCP from VirtualBox |
| pfSense LAN (em1) | `staff` internal network | 10.0.10.1/24 | DHCP for clients, 10.0.10.100 to .200 |
| pfSense OPT1 (em2) | `dmz` internal network | 10.0.50.1/24 | No DHCP, static addressing for servers |
| Client-Ubuntu | `staff` | 10.0.10.100/24 | DHCP from pfSense |
| DMZ web server | `dmz` | 10.0.50.10/24 | Static, gateway 10.0.50.1 |

The wider plan (Staff, Servers, Guest, Mgmt, DMZ and VPN zones) is in [ip-plan.md](ip-plan.md). Only WAN, Staff and DMZ are built in stage 1.

## Virtual machines

### pfSense

| Setting | Value |
|---|---|
| Type / Version | BSD / FreeBSD (64-bit) |
| RAM | 2 GB |
| Disk | 16 GB |
| I/O APIC | Enabled |
| Adapter 1 | NAT (WAN) |
| Adapter 2 | Internal Network `staff` (LAN) |
| Adapter 3 | Internal Network `dmz` (OPT1) |

Software: pfSense CE 2.7.2 (legacy DVD ISO installer). ISO integrity was checked by comparing the SHA256 hash of the download with the published `.sha256` file for the same version.

### Client-Ubuntu

2 CPUs, 4 GB RAM, I/O APIC enabled. One adapter on the `staff` internal network. Xubuntu with Firefox. The client uses the local `systemd-resolved` stub at `127.0.0.53`, and `resolvectl status` confirms the upstream server is 10.0.10.1.

### DMZ web server

Ubuntu Server with nginx. One adapter on the `dmz` internal network, static address 10.0.50.10/24, gateway and DNS 10.0.50.1.

## Design decisions

**Default deny.** pfSense denies anything that no rule allows. Each interface has only the rules its zone needs.

**One-way trust between zones.** The Staff network can open connections to specific DMZ services. The DMZ cannot open connections into Staff, so a compromised DMZ host cannot be used to pivot into the client network. The block rule sits at the top of the DMZ ruleset so no later allow can override it.

**DNS Resolver in forwarding mode.** Services > DNS Resolver is set to Forwarding Mode, and the separate DNS Forwarder service stays disabled because both services bind port 53 and conflict. Clients in both zones use the firewall as their only resolver.

**WAN wizard settings.** *Block RFC1918 private networks* is disabled because the lab WAN sits on a private NAT address (10.0.2.0/24). *Block bogon networks* stays enabled.

**Anti-lockout rule.** pfSense keeps a hidden rule on LAN that always allows GUI access, so custom rules cannot lock out the staff client. Moving management to a dedicated zone means disabling it and writing explicit rules, which is where a real lockout becomes possible. Recovery is through the VM console.

**Static addressing for servers.** The DMZ has no DHCP. Servers get fixed addresses so firewall rules can name them directly.
