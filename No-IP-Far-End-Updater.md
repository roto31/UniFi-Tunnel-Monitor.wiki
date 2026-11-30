# No-IP far-end updater (optional, macOS)

Optional companion for Tunnel Monitor: keep the **far site’s** No-IP A record current from a Mac at **your** site, without SSH into the far gateway. Every 5 minutes it reads the far console’s public IPv4 from the UniFi Site Manager API, updates No-IP only when DNS differs, and writes a one-line `current-ip` file for the Mac monitor.

**In the repo:** [mac/noip-updater](https://github.com/roto31/UniFi-Tunnel-Monitor/tree/main/mac/noip-updater) · [setup: optional remote WAN IP file](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/main/docs/tunnel-monitor/03-setup-installation.md#optional-remote-wan-ip-file)

Keys stay on your Mac only (`~/Library/Application Support/noip-farend/`). Never commit them or real hostnames.

---

## You need

- A UniFi Site Manager API key that can see the far console
- A No-IP DDNS Key covering the far hostname
- `curl`, `dig`, `launchctl`, and `python3` on the Mac

## Install / status / remove

From a checkout (or a copy of the script):

```zsh
zsh mac/noip-updater/noip-mac.zsh install   # prompts for hostname, console name and keys
zsh mac/noip-updater/noip-mac.zsh status
zsh mac/noip-updater/noip-mac.zsh remove
```

`install` runs gated steps (tools → save keys → install updater → first forced update → LaunchAgent every 300s). Run install in Terminal on the Mac itself (not over SSH) so the agent can bootstrap.

## Connect to Tunnel Monitor

The LaunchDaemon runs as **root**, so use an absolute path in `config.env`:

```bash
REMOTE_WAN_IP_FILE="/Users/REPLACE_WITH_MAC_USERNAME/Library/Application Support/noip-farend/current-ip"
# REMOTE_WAN_IP_MAX_MIN=15
```

Keep static `REMOTE_WAN_IP` as fallback. See [[Tunnel-Monitor-App-Configuration-Topology]] and the repo setup anchor above. If a VPN app on the Mac captures the route to the far LAN, Tunnel Monitor may show the advisory `TARGET_ROUTED_VIA_VPN` (UI only).

---

## Signal flow

```mermaid
flowchart TD
  LA[LaunchAgent com.ruter.noip-farend<br/>every 300s / RunAtLoad] --> U[update.zsh]
  U --> H{hold file?}
  H -->|911 older than 30m| C[clear hold]
  H -->|other hold| X[exit FAILED]
  H -->|no| C
  C --> API[GET api.ui.com/v1/hosts<br/>X-API-KEY from ui.curl]
  API --> IP[Pick far console public IPv4]
  IP --> W[Atomic write current-ip<br/>for Tunnel Monitor]
  W --> DNS[dig A hostname @1.1.1.1]
  DNS --> CMP{DNS == API IP?}
  CMP -->|yes| OK[log OK unchanged / exit]
  CMP -->|no, recently sent| WAIT[wait for DNS / exit]
  CMP -->|no| NOIP[No-IP dynupdate<br/>hostname + myip]
  NOIP --> R{reply}
  R -->|good / nochg| SENT[write sent + notify if changed]
  R -->|badauth / nohost / 911 / …| HOLD[write hold + notify + fail]
  R -->|other| FAIL[unexpected reply]

  TM[Tunnel Monitor monitor.sh] --> RF[REMOTE_WAN_IP_FILE<br/>reads current-ip]
  W -.-> RF
```

### Processes involved

| Piece | Role |
|-------|------|
| `noip-mac.zsh` | Installer / status / remove (gated, colored PASS/FAIL) |
| `~/Library/.../noip-farend/update.zsh` | Runtime loop body |
| LaunchAgent `com.ruter.noip-farend` | Schedule every 5 minutes |
| UniFi Site Manager API | Source of far public IPv4 |
| `dig` @ 1.1.1.1 | Compare published DNS |
| No-IP `nic/update` | Update only on drift |
| `current-ip` | Data file for `REMOTE_WAN_IP_FILE` (never sourced) |
| Tunnel Monitor | Consumes the file; does not run the updater |

---

## Related

- [[macOS-Monitor]] — Mac LaunchDaemon monitor
- [[Tunnel-Monitor-App-Configuration-Topology]] — `REMOTE_WAN_IP` / DDNS fields
- [[WAN-Guard-Install]] — hub-side DDNS protection (different problem)
- [[Placeholders-Reference]] — sanitized config names
