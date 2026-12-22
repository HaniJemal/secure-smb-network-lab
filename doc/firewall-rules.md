# Firewall Rules

Rules are evaluated top to bottom on the interface where traffic enters, and the first match wins. pfSense denies anything that no rule allows.

## LAN (`staff`, 10.0.10.0/24)

| # | Action | Protocol | Source | Destination | Port | Purpose |
|---|--------|----------|--------|-------------|------|---------|
| 1 | Pass | any | any | LAN address | 443, 80 | Anti-lockout rule (default) |
| 2 | Pass | TCP/UDP | LAN subnets | LAN address | 53 | Client DNS via the pfSense resolver |
| 3 | Pass | ICMP (any) | LAN subnets | 10.0.50.10 | any | Ping into the DMZ for testing |
| 4 | Pass | TCP | LAN subnets | 10.0.50.10 | 443 | HTTPS to the DMZ web server |
| 5 | Pass | TCP | LAN subnets | 10.0.50.10 | 80 | HTTP to the DMZ web server |

[Firewall configuration screenshot](screenshots/02-lan-rules.png)

## OPT1 (`dmz`, 10.0.50.0/24)

| # | Action | Protocol | Source | Destination | Port | Purpose |
|---|--------|----------|--------|-------------|------|---------|
| 1 | Block | any | any | LAN subnets | any | DMZ can never initiate traffic into the LAN |
| 2 | Pass | TCP | 10.0.50.10 | any | 443 | Outbound HTTPS from the web server (updates) |
| 3 | Pass | TCP | 10.0.50.10 | any | 80 | Outbound HTTP from the web server (updates) |
| 4 | Pass | TCP/UDP | 10.0.50.10 | OPT1 address | 53 | DNS via the pfSense resolver |

The block rule sits above every pass rule so that no later allow can override it.

[Firewall configuration screenshot](screenshots/03-dmz-rules.png)

## Rule design notes

- **DNS uses TCP and UDP.** Most queries use UDP, so both DNS rules allow TCP/UDP.
- **The DMZ block matches any protocol.** ICMP and UDP are blocked explicitly rather than only by the default deny, and the rule counter records every blocked attempt.
- **Rules name the web server, not the whole DMZ.** Staff can reach 10.0.50.10 on ports 80 and 443 only. Other ports, such as SSH on 22, have no rule and are denied.

## Why the client can ping the server but not the other way round

pfSense is a stateful firewall. When the client sends an ICMP echo request, the LAN rule allows it and pfSense records a state entry for the exchange. The server's reply enters pfSense on the OPT1 interface and is matched against that existing state as the return half of an allowed connection, so the OPT1 rules are never consulted for it. The OPT1 block rule only applies to new connections that the DMZ starts. The same holds for HTTP: the page loads because the response travels back on the state created by the client's request.

The result is that connections can only be initiated in one direction. The LAN can reach the DMZ services it needs, and a compromised DMZ host cannot open connections into the LAN.
