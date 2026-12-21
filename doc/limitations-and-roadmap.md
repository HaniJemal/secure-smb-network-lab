# Limitations and Roadmap

## Known limitations

- The outbound HTTP and HTTPS rules on OPT1 allow any destination. They exist so the web server can fetch package updates and are to be restricted during the Week 5 hardening.
- The LAN has no general internet rule. Only DNS, ICMP to the DMZ, and HTTP/HTTPS to the web server are allowed.
- DNS resolution does not work on the original Wi-Fi network because plain DNS to outside resolvers is blocked there. The lab was built over a phone hotspot. A fix (forwarding to the Wi-Fi's own resolver, or DNS over TLS on port 853) is still to be found.
- Segmentation uses separate virtual adapters instead of VLANs.
- The pfSense GUI is reachable through the default anti-lockout rule on the Staff network. Management is not yet in its own zone.

## Planned work

- Restrict outbound rules on the DMZ interface to the destinations the web server needs
- Add a general internet rule set for the Staff network
- Build the remaining zones from the IP plan: Servers, Guest, Mgmt and VPN
- Move firewall management into a dedicated management zone and replace the anti-lockout rule with explicit rules
- Resolve DNS on restrictive networks
