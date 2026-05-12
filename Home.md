Welcome to the **UniFi Tunnel Monitor** wiki.

This project provides two complementary monitors for a **site-to-site IPsec VPN** between UniFi sites: one on a **UniFi gateway** (Linux + systemd) and one on a **Mac** on the local LAN (launchd + SwiftBar + email dedup). Source code lives in the [main repository](https://github.com/roto31/UniFi-Tunnel-Monitor).

---

## Wiki pages

| Page | Description |
|------|---------------|
| [[Repository-Overview]] | Project goals, layout, quick Mermaid diagram, prerequisites |
| [[Architecture]] | Full architecture, data flow, dedup tree, state machine, topology (Mermaid) |
| [[Placeholders-Reference]] | Every `REPLACE_WITH_*` placeholder and what to fill in |
| [[macOS-Monitor]] | Install, config, CLI, runbook, testing (Mac / launchd / SwiftBar) |
| [[UniFi-Gateway-Monitor]] | Install, config, CLI, runbook (UniFi / systemd) |

---

## Quick links

- **Clone:** `git clone https://github.com/roto31/UniFi-Tunnel-Monitor.git`
- **Issues / discussions:** use the [GitHub repo](https://github.com/roto31/UniFi-Tunnel-Monitor) tabs

Start with [[Repository-Overview]], then [[Placeholders-Reference]] before editing any `config.env`.
