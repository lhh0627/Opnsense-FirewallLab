# OPNsense Firewall Lab

A segmented virtual lab where an OPNsense firewall controls traffic from an attacker machine to a server.

## Network

```mermaid
flowchart LR
    K["Kali (attacker)<br>192.168.2.10"] -->|ATTACK| F["OPNsense<br>192.168.2.1 / 192.168.1.1"]
    F -->|LAN| U["Ubuntu (server)<br>192.168.1.143"]
    F -->|WAN, NAT| I((Internet))
```

## Firewall rules (ATTACK interface)

| Action | Protocol | Source | Destination | Port |
|---|---|---|---|---|
| Pass | TCP | Attack network | 192.168.1.143 | 8000 |
| Block | TCP | Attack network | 192.168.1.143 | 22 (SSH) |

Other new connections from the attack network are dropped by default.

## Test results

| Test from Kali | Result |
|---|---|
| `curl -m 5 http://192.168.1.143:8000` | Test page returned (allowed) |
| `nc -zv -w 5 192.168.1.143 22` | Timed out (blocked) |

## Troubleshooting

- **Names did not resolve on Ubuntu:** pinging `8.8.8.8` worked but `ubuntu.com` hung. I temporarily set the DNS server with `resolvectl`.
- **Web traffic timed out:** Live View showed the "Default deny" rule, so the allow rule was not matching at that time. I checked the rules, then retested successfully.
- **Web server not listening:** a local `curl` on Ubuntu failed until the Python web server was started.

## Screenshots

See the `screenshots` folder.
