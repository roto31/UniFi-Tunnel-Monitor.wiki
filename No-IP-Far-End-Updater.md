# No-IP far-end updater (optional, macOS)

<!-- story -->
> ☕ **Bonus chapter: Your input, her end**
>
> *Adults-only fiction. Everyone in it is a grown-up and there by choice.*
>
> *Some time after The End, the address changed. It happened without asking, the way those things do. Sam was a long way from him, stretched across the bed with the laptop warm against her hip, and the name he'd been using for her pointed somewhere she no longer was.*
>
> <img src="images/story/noip-1.svg" width="640" alt="uplink_guy: You moved. sam_after_dark: My ISP moved me. New address. I just lay here and took it. uplink_guy: I can&#x27;t get to you. sam_after_dark: You don&#x27;t have to get to me. I&#x27;m the far end. You work me from yours. uplink_guy: No hands? sam_after_dark: No hands. No SSH. Just your input.">
>
> *She nudged the screen back until the camera had her from the shoulder down to where the red robe gave up. On his side: collar, gray T-shirt, forearms. A whole lot of distance, and one of him who knew what to do with it.*
>
> "Talk me through it," she said. "Don't skip anything."
>
> <img src="images/story/noip-2.svg" width="640" alt="uplink_guy: First I ask where you are. Politely. With a key. sam_after_dark: And the key stays where? uplink_guy: On my end. Always. sam_after_dark: Mm. Then what? uplink_guy: Every five minutes I check on you. sam_after_dark: Every five. Ambitious. uplink_guy: If nothing&#x27;s changed, I leave you alone. If something has, you get exactly one update.">
>
> *He sent it. One update, no more. Then he sat back, which she considered extremely rude, and watched the clock while she shifted on the sheets and watched him watch it.*
>
> <img src="images/story/noip-3.svg" width="640" alt="sam_after_dark: Again. uplink_guy: No. I already sent it. sam_after_dark: I haven&#x27;t felt it yet. uplink_guy: It takes a while to reach everywhere. I wait for you to catch up. sam_after_dark: How long are you going to make me wait? uplink_guy: Up to thirty minutes. sam_after_dark: You have been reading my documentation. uplink_guy: Slowly. Twice.">
>
> *Five minutes. He looked again. Not yet. She let the robe slide and asked if that counted as a change. He said, very steadily, that he only acted on drift. She drifted.*
>
> *Five more. His voice had gone low and careful, the voice of a man reading one line at a time. She did everything he said at her end, in her own order, at her own speed, and told him about it, because he couldn't reach and they both liked that he had to ask.*
>
> <img src="images/story/noip-4.svg" width="640" alt="sam_after_dark: And if the answer&#x27;s no? uplink_guy: Then I write down hold, and I hold. I don&#x27;t push. sam_after_dark: ...That might be the hottest thing you&#x27;ve said. uplink_guy: There. You resolve. sam_after_dark: All the way? uplink_guy: All the way. One clean line. sam_after_dark: Say it. uplink_guy: The far end is up. sam_after_dark: It certainly is. Stay on me.">
>
> *His Mac chimed.* 🟢 *Far end updated. Neither of them read the rest of the notification.*
>
> "The monitor only watches," he reminded her, a little hoarse.
>
> Sam reached for the lamp. "Then watch."
>
> [← Back to The End](Build-and-Release) · **[Afterword: Under the covers →](Tunnel-Monitor-App-Configuration-Gateway-SSH)**
<!-- /story -->

Optional companion for Tunnel Monitor: keep the **far site’s** No-IP A record current from a Mac at **your** site, without SSH into the far gateway. Every 5 minutes it reads the far console’s public IPv4 from the UniFi Site Manager API, updates No-IP only when DNS differs, and writes a one-line `current-ip` file for the Mac monitor.

**In the repo:** [mac/noip-updater](https://github.com/roto31/UniFi-Tunnel-Monitor/tree/main/mac/noip-updater) · [setup: optional remote WAN IP file](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/main/docs/tunnel-monitor/03-setup-installation.md#optional-remote-wan-ip-file)

Keys stay on your Mac only (`~/Library/Application Support/noip-farend/`). Never commit them or real hostnames.

---

## You need

- A UniFi Site Manager API key that can see the far console
- A No-IP DDNS Key covering the far hostname
- `curl`, `dig`, `launchctl`, and `python3` on the Mac

## Install / status / remove

**Tunnel Monitor.pkg 1.8.0+** places the script at `/opt/tunnel-monitor/noip-updater/` but does **not** enable it or store keys.

**App (1.9.0+):** first-run optional No-IP pane, or **No-IP…** in the menu / Settings. The app runs `install --non-interactive` with secrets on **stdin** only (never argv). **Skip** is always OK.

From Terminal (checkout or after the pkg):

```zsh
# After .pkg install (1.8.0+)
zsh /opt/tunnel-monitor/noip-updater/noip-mac.zsh install
zsh /opt/tunnel-monitor/noip-updater/noip-mac.zsh status
zsh /opt/tunnel-monitor/noip-updater/noip-mac.zsh remove

# Or from a git checkout
zsh mac/noip-updater/noip-mac.zsh install

# Non-interactive (KEY=VALUE on stdin — HOST CONSOLE API_KEY USER PASS EMAIL)
zsh /opt/tunnel-monitor/noip-updater/noip-mac.zsh install --non-interactive
```

`install` runs gated steps (tools → save keys → install updater → first forced update → LaunchAgent every 300s). Run interactive install in Terminal on the Mac itself (not over SSH) so the agent can bootstrap.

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
