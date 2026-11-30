# Settings

<!-- story -->
> ☕ **Chapter 16 of 30: Preferences**
>
> <img src="images/story/ch16-1.svg" width="640" alt="sam_after_dark: Poll interval. How often the app takes another look. Five, fifteen or thirty seconds. uplink_guy: It doesn&#x27;t change how often the checks run? sam_after_dark: No. Only how often you peek. uplink_guy: Five. sam_after_dark: Eager. uplink_guy: You asked for my preference. I also prefer when you&#x27;re bossy, and when you explain things, and that knee.">
>
> *She wrote nothing down. She did not need to.*
>
> [← Previous](Tunnel-Monitor-App-Dashboard) · **[Next chapter →](Tunnel-Monitor-App-Architecture)**
<!-- /story -->

[← Hub](Tunnel-Monitor-App)

**Settings** opens from the menu bar popover ([[Tunnel-Monitor-App-Menu-Bar]]). Preferences are stored in **UserDefaults** (not `config.env`).

---

## Options

| Setting | Effect |
|---------|--------|
| **Poll interval** | How often the app re-reads `state.json` (5 / 15 / 30 s) |
| **Show menu bar icon** | Hides `MenuBarExtra` when off (access via Dock if visible) |
| **Show dashboard on launch** | Opens dashboard window at startup |
| **Compact menu bar label** | Shorter menu bar text |

---

## Does not change

- LaunchDaemon interval (always 5 minutes unless you edit the plist)
- SMTP, tunnel IPs, thresholds — use **Configuration** ([[Tunnel-Monitor-App-Configuration-SMTP]] …) or **Edit Config**

---

## Related

- [[Tunnel-Monitor-App-Menu-Bar]]
- [[Tunnel-Monitor-App-Dashboard]]
- [[Tunnel-Monitor-App-Troubleshooting]]
