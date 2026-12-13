# Spoke-side monitoring (optional)

<!-- story -->
> ☕ **Chapter 25 of 30: The other end**
>
> <img src="images/story/ch25-1.svg" width="640" alt="sam_after_dark: You&#x27;ve been watching from one side. You can put a monitor at the far end too. uplink_guy: So it watches back. sam_after_dark: Every setting that pointed there now points here. Each end looks at the other. uplink_guy: Both watching. Both being watched. sam_after_dark: They don&#x27;t compare notes across sites, though. Each one speaks for itself.">
>
> *So she spoke for herself. She told him she'd been looking forward to nine o'clock since about seven that morning.*
>
> <img src="images/story/readme-191-full.svg" width="640" alt="sam_after_dark: One card. Four things. I like a full room. maya_ships_it: Of course you do. uplink_guy: What's on it? sam_after_dark: Hub monitor. Home WAN ping. Spoke monitor. Policy route. Nothing twice. alex.freelance: Full as in complete. sam_after_dark: That too.">
>
> *She kept going. Same room. Better title.*
>
> <img src="images/story/readme-191-headline.svg" width="640" alt="sam_after_dark: Title used to say Tunnel DOWN for everything red. uplink_guy: Even when the far site went dark? sam_after_dark: Especially then. Wrong blame. Fixed. maya_ships_it: So what's the title now? sam_after_dark: Home. Remote. VPN. In that order. alex.freelance: Remote site offline — power or internet. sam_after_dark: Only if DNS still matches. Else unknown.">
>
> [← Previous](Workflow-Diagrams) · **[Next chapter →](Spoke-Templates)**
<!-- /story -->

**Optional** symmetric monitors at the **remote UniFi gateway** (and optionally a LAN Mac at the remote site). Complements hub-side monitoring without replacing it.

Uses the same packages as the hub:

- [[UniFi-Gateway-Monitor]] on the **remote gateway**
- [[macOS-Monitor]] on an optional **remote LAN Mac**

**WAN Guard stays on the hub only** — do not install it on the spoke.

---

## When to add spoke monitors

| Scenario | Spoke monitor helps |
|----------|---------------------|
| Remote site should receive its own alerts | UDM gateway monitor emails independently |
| Hub shows tunnel up but remote clients cannot reach hub LAN | Remote Mac LAN client monitor |
| Hub DDNS wrong (`REMOTE_DDNS` on spoke) | Spoke checks the hostname the remote tunnel dials |
| Operator at remote site during outages | Local email + optional Tailscale for SSH recovery |

Hub-only monitoring is sufficient for many deployments. Add spoke monitors when you need **independent vantage points** at the remote site.

---

## Inverted configuration

On the **hub**, monitors ping the **remote LAN gateway** and check the **remote site's public DDNS**.

On the **spoke**, invert every `REMOTE_*` value:

| Variable | Hub example | Spoke example |
|----------|-------------|---------------|
| `REMOTE_LAN_IP` | Remote LAN gateway (e.g. `198.51.100.1`) | **Local hub LAN gateway** (e.g. `192.0.2.1`) |
| `REMOTE_WAN_IP` | Remote public IP | **Hub public IP** |
| `REMOTE_DDNS` | Remote DDNS hostname | **Hub DDNS hostname** (what spoke VPN dials) |

Use distinct **`SUBJECT_PREFIX`** values (e.g. `[HUB-ROUTER]`, `[SPOKE-ROUTER]`, `[SPOKE-MAC]`) so alert sources are obvious.

---

## Install (generic)

Templates: [[Spoke-Templates]] (`config.env.template` + deploy scripts).

### Remote gateway

```bash
export PUBLIC_UNIFI_SRC="/path/to/UniFi-Tunnel-Monitor/unifi"
export SPOKE_GATEWAY_LAN_IP="REPLACE_WITH_SPOKE_GATEWAY_LAN_IP"
bash spoke/udm/deploy-from-hub.sh
```

Or manually:

```bash
scp -r unifi/ root@REPLACE_WITH_SPOKE_GATEWAY_LAN_IP:/root/tunnel-monitor-src
ssh root@REPLACE_WITH_SPOKE_GATEWAY_LAN_IP
cd /root/tunnel-monitor-src
bash install.sh
nano /data/tunnel-monitor/config.env   # inverted REMOTE_* + SMTP
tunnel-check --test-email
tunnel-check
```

Reach the remote gateway over the VPN from the hub, or via out-of-band access (Tailscale, UniFi remote) when the tunnel is down.

### Optional remote LAN Mac

```bash
export PUBLIC_MAC_SRC="/path/to/UniFi-Tunnel-Monitor/mac"
sudo bash spoke/remote-mac/deploy-from-remote.sh
```

Or same as [[macOS-Monitor]], with:

- `REMOTE_LAN_IP` = hub LAN gateway (over tunnel)
- `REMOTE_WAN_IP` / `REMOTE_DDNS` = hub public IP / hub DDNS
- `ROUTER_HOST` = remote gateway LAN IP (for SSH dedup to spoke gateway state file)

---

## Dedup

- **Hub Mac** dedups against **hub gateway** state (`/data/tunnel-monitor/state`).
- **Spoke Mac** dedups against **spoke gateway** state on the same path.
- **Cross-site dedup** (hub suppressing when spoke already alerted) is not built in — expect independent emails during outages.

---

## Tailscale

Use Tailscale (or similar) for **operator SSH** when site-to-site VPN is down. Health checks should still use LAN/VPN paths to gateway and tunnel targets, not Tailscale IPs.

---

## Gateway add-ons (1.9.1)

The hub Mac menu shows one **Gateway add-ons** card: hub tunnel monitor, home WAN ping (spoke pings the hub WAN already in spoke config), spoke tunnel monitor (`SPOKE_MONITOR_ENABLED`), and the policy-route check. Set `SPOKE_GATEWAY_LABEL` to name the spoke. Unreadable rows are **unknown**. They never change diagnosis or email. Allow IPv4 echo request External → Gateway on the hub so the spoke can tell tunnel down from hub internet down.

## Site summary (1.9.1)

The popover headline is **Home / Remote / VPN** from raw checks — not a blunt Tunnel DOWN when the remote site is offline. Display only. When the tunnel is down, hub add-on rows keep reporting; spoke rows show **unknown**.

---

## See also

- [[Architecture]] — hub dual-monitor design
- [[Implementation-Guide]] — full install phases
- [[Spoke-Templates]] — sanitized spoke config templates
