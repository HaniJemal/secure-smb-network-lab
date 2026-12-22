# Testing

## Baseline checks (DMZ web server)

| Check | Expected | Result |
|---|---|---|
| `ip a` | 10.0.50.10/24 on `enp0s3` | Pass |
| `ip route` | `default via 10.0.50.1` | Pass |
| `ping 10.0.50.1` | Replies | Pass |
| `ping 8.8.8.8` (with temporary rule) | Replies | Pass |
| `ping google.com` | Resolves via pfSense | Pass |
| `systemctl status nginx` | active (running) | Pass |
| `curl localhost` | Returns the custom page | Pass |
| Snapshot "nginx installed" | Taken | Done |

## Segmentation tests

| Test | Expected | Result |
|---|---|---|
| Client: `ping 10.0.50.10` | Replies | Pass |
| Client: open `http://10.0.50.10` in Firefox | Custom page loads | [Pass: "DMZ web server, 10.0.50.10 - behind pfSense"](screenshots/01-dmz-web-page.png) |
| Client: connect to 10.0.50.10 on port 22 | Blocked (no rule) | Pass |
| DMZ server: `ping 10.0.10.100` | Blocked | [Pass: 9 packets sent, 0 received, 100% loss](screenshots/04-dmz-to-lan-blocked.png) |

## Evidence from rule counters

After the tests, the firewall rule counters showed matching traffic on the LAN HTTP rule and the ICMP rule for the inbound tests, and on the OPT1 block rule (732 B) for the failed pings from the server. The counters confirm that the block rule, not a default deny further down, stopped the DMZ-initiated traffic.

## Result

The DMZ web server is reachable from the Staff network through pfSense, and connections from the DMZ into the Staff network are blocked.
