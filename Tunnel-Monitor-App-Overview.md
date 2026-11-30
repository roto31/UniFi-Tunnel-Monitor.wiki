# Tunnel Monitor.app — overview

<!-- story -->
> ☕ **Chapter 9 of 30: What it does and doesn't**
>
> *She had a list of what the app didn't do. She read it out firmly, partly for him.*
>
> <img src="images/story/ch09-1.svg" width="640" alt="sam_after_dark: It does not replace the monitor. It does not run the pings. It shows you what&#x27;s happening and gives you buttons. uplink_guy: Honest about its limits. sam_after_dark: I like it when everyone says up front what&#x27;s on offer. uplink_guy: What&#x27;s on offer tonight? sam_after_dark: Documentation.">
>
> *Neither of them believed it was only that.*
>
> [← Previous](Tunnel-Monitor-App) · **[Next chapter →](Tunnel-Monitor-App-Setup)**
<!-- /story -->

[← Hub](Tunnel-Monitor-App)

## Why it exists

Site-to-site VPNs (**OpenVPN** or **IPsec** on UniFi gateways) can fail silently from the LAN: the router may show “connected” while remote traffic does not flow. Operators used **bash + SwiftBar**; **Tunnel Monitor.app** adds a native GUI for status, configuration, and actions.

The app **does not replace** `monitor.sh`. Pings, DNS, SSH dedup, email, and banners remain in the LaunchDaemon.

---

## What the stack does

| Capability | Performed by |
|------------|--------------|
| Ping tunnel / WAN / internet / DNS | `monitor.sh` |
| Write `state.json` | `monitor.sh` |
| Email + banner alerts | `send-email.sh` / `notify.sh` |
| Traffic-light UI, issues list | Tunnel Monitor.app |
| Edit `config.env` via GUI | Configuration window |
| Force check now | App → `launchctl kickstart` |

Transport is **agnostic** — no OpenVPN process inspection. See [[OpenVPN-Site-to-Site-Migration]] if you moved from IPsec.

---

## What the GUI does not do

- Arbitrary VPNs (one site pair per `config.env`).
- In-app ping or polling of the network (only reads JSON).
- Store SMTP password outside `config.env`.
- Replace the gateway-side monitor.

---

## GUI features

- **Menu bar dot** — green / yellow / red.
- **Menu bar popover** — checks, dedup, actions → [[Tunnel-Monitor-App-Menu-Bar]].
- **Configuration window** — four sections → [[Tunnel-Monitor-App-Configuration-SMTP]] and siblings.
- **Dashboard** — optional resizable window → [[Tunnel-Monitor-App-Dashboard]].
- **Settings** — display toggles, poll interval → [[Tunnel-Monitor-App-Settings]].
- **Launch at login** — footer toggle (`SMAppService`).

---

## Quick paths

**Beginner:** Install pkg → open app → complete Configuration → SSH Test → Test Email/Notify.

**Operator:** Watch menu bar dot; **Setup…** for config changes; **Force Check** after No-IP updates.

**Advanced:** `install.sh`, `tunnel-check`, [[macOS-Monitor]], [[Tunnel-Monitor-App-Architecture]].
