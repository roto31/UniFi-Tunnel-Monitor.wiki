# Tunnel Monitor.app — setup & installation

<!-- story -->
> ☕ **Chapter 10 of 30: Setting up**
>
> <img src="images/story/ch10-1.svg" width="640" alt="sam_after_dark: Two ways in. The package, or the install script. uplink_guy: Which is easier? sam_after_dark: The package. Double-click and let it happen. uplink_guy: Which would you do? sam_after_dark: The script. I like to see every line go by.">
>
> *He chose the script. The man was trying to impress her, and the maddening part was that it was working.*
>
> [← Previous](Tunnel-Monitor-App-Overview) · **[Next chapter →](Tunnel-Monitor-App-Configuration-Topology)**
<!-- /story -->

[← Hub](Tunnel-Monitor-App)

## Prerequisites

- macOS **14+** for the GUI; **12+** for LaunchDaemon scripts.
- Homebrew `jq` (installer can install).
- SMTP on port **587**.
- Optional gateway monitor for dedup — [[Architecture]].

Configure placeholders per [[Placeholders-Reference]].

---

## Path A — `.pkg` (recommended)

1. Download [GitHub Releases](https://github.com/roto31/UniFi-Tunnel-Monitor/releases) `Tunnel-Monitor-*.pkg` (**1.9.0+** for guided setup).
2. Install (admin password).
3. Open `/Applications/Tunnel Monitor.app`.
4. First run: **Configuration** (info popovers + GitHub/wiki links) → optional **No-IP** pane (**Skip** OK). Later: **Setup…** / **No-IP…**.
5. Popover smoke test: **Copy SSH Auth Cmd**, **SSH Test**, **Test Email**, **Test Notify**, **Force Check**.

| Path | Purpose |
|------|---------|
| `/Applications/Tunnel Monitor.app` | GUI |
| `/opt/tunnel-monitor/` | Daemon + config |
| `/opt/tunnel-monitor/noip-updater/` | Optional No-IP companion (1.8.0+) |
| `/opt/tunnel-monitor/lib/walkthrough.sh` | TTY install prompts (1.9.0+) |
| `/Library/LaunchDaemons/com.example.tunnel-monitor.plist` | 5 min interval |
| `/usr/local/bin/tunnel-check` | CLI |

---

## Path B — `install.sh`

```bash
git clone https://github.com/roto31/UniFi-Tunnel-Monitor.git
cd UniFi-Tunnel-Monitor/mac
sudo bash install.sh          # TTY walkthrough for REPLACE_WITH_* (use --no-prompt to skip)
tunnel-check --test-email
```

Build GUI from clone: see [[Build-and-Release]].

---

## Configuration window (next steps)

**1.9.0+:** each field has an info popover (where to obtain the value) and section links to GitHub/wiki. Optional [[No-IP-Far-End-Updater]] pane follows on first run.

After install, configure each section:

1. [[Tunnel-Monitor-App-Configuration-SMTP]]
2. [[Tunnel-Monitor-App-Configuration-Topology]]
3. [[Tunnel-Monitor-App-Configuration-Gateway-SSH]]
4. [[Tunnel-Monitor-App-Configuration-Tuning]]

Open via **Setup…** or first launch. **Save** requires admin password.

---

## Notifications

Grant **System Settings → Notifications** for Script Editor / osascript after **Test Notify**.

---

## Daily use

[[Tunnel-Monitor-App-Menu-Bar]]
