# Configuration — tunnel topology

<!-- story -->
> ☕ **Chapter 11 of 30: Your shape**
>
> *Addresses next. His tunnel, the far end, the far end's name.*
>
> <img src="images/story/ch11-1.svg" width="640" alt="sam_after_dark: Tell me exactly where things are. I can&#x27;t help you if you&#x27;re vague. uplink_guy: Remote LAN gateway. Remote public address. The DDNS name. sam_after_dark: Good. If that name drifts to the wrong address, everything looks broken and you&#x27;ll blame the wrong thing. uplink_guy: I&#x27;ve done that. sam_after_dark: With the router? uplink_guy: With people.">
>
> *She looked at the lens for a while. Then she gave him the next field, gently.*
>
> [← Previous](Tunnel-Monitor-App-Setup) · **[Next chapter →](Tunnel-Monitor-App-Configuration-Tuning)**
<!-- /story -->

[← Hub](Tunnel-Monitor-App) · Configuration window

![Tunnel topology](https://raw.githubusercontent.com/roto31/UniFi-Tunnel-Monitor/main/docs/tunnel-monitor/images/setup-topology.png)

These values drive **ping** and **DNS** checks in `monitor.sh` (not the GUI).

---

## Fields

| Key | Label | Notes |
|-----|-------|-------|
| `REMOTE_LAN_IP` | Remote LAN gateway | Pinged **over the VPN tunnel** |
| `REMOTE_WAN_IP` | Remote public IP (expected) | Pinged on the public internet; fallback when the optional IP file is unused |
| `REMOTE_DDNS` | DDNS hostname | Should resolve to `REMOTE_WAN_IP` when healthy |

Optional: point `REMOTE_WAN_IP_FILE` at a one-line public IPv4 from [[No-IP-Far-End-Updater]] (or your own updater). See [repo setup](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/main/docs/tunnel-monitor/03-setup-installation.md#optional-remote-wan-ip-file).

---

## Example

```bash
REMOTE_LAN_IP="192.168.0.1"
REMOTE_WAN_IP="203.0.113.50"
REMOTE_DDNS="remote.example.ddns.net"
# REMOTE_WAN_IP_FILE="/Users/REPLACE_WITH_MAC_USERNAME/Library/Application Support/noip-farend/current-ip"
```

Use [[Placeholders-Reference]] for generic naming.

---

## After No-IP or WAN IP change

1. Update here or via **Edit Config** (or keep `REMOTE_WAN_IP_FILE` fresh via [[No-IP-Far-End-Updater]]).
2. **Force Check** in [[Tunnel-Monitor-App-Menu-Bar]].
3. Confirm DNS row is green in popover.

---

## Related

- [[No-IP-Far-End-Updater]]
- [[Tunnel-Monitor-App-Configuration-SMTP]]
- [[Tunnel-Monitor-App-Configuration-Gateway-SSH]]
- [[Tunnel-Monitor-App-Configuration-Tuning]]
