# Secure Small-Business Network Lab

A hands-on lab that builds and defends a small-business network: a pfSense firewall with segmented zones, a DMZ web server, a WireGuard VPN, and Wazuh monitoring. I then attack it from Kali Linux to see what the defenses catch.

## Goals
- Design a segmented network (staff, servers, guest, management, DMZ)
- Enforce a default-deny firewall policy
- Provide secure remote access with a VPN
- Detect attacks with a SIEM and harden based on the findings

## Architecture
![Topology](docs/topology.png)

See the full [IP plan](docs/ip-plan.md).

## Tools
pfSense, Ubuntu Server (nginx), WireGuard, Wazuh, Kali Linux, VirtualBox/VMware, Python

## Plan
| Week | Focus |
|------|-------|
| 1 | Base network: topology, pfSense, DMZ web server |
| 2 | Firewall rules and WireGuard VPN |
| 3 | Monitoring with Wazuh |
| 4 | Attack and detect (isolated lab only) |
| 5 | Harden and automate |
| 6 | Polish, write-up, demo video |

## Setup
*Coming soon.*

## Findings
*Coming soon.*

## Lessons Learned
*Coming soon.*

## Disclaimer
All attacks were performed only against my own isolated lab environment.

## Author
Hani Jemal, Network and Security student at INTI International University
