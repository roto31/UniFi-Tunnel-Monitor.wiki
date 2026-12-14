# Apple TV failover with Tailscale

<!-- story -->
> ☕ **Sam's build notes: Not a backup line**
>
> *Adults-only fiction. Everyone in it is a grown-up and there by choice. The real docs follow.*
>
> *Weeks after the house. The sticky notes were gone. The living-room rule lived in muscle memory. Cameras were on again — and his face was not. Collar down. Gray shirt. Forearms. The house had gotten the rest of him; the room never would.*
>
> *Sam sat in the red robe, closet labeled behind her, tip meter dark. Maya had a checklist open like a product owner who still remembered every line of a packing note. Maga leaned on Jordan's chair. Alex was already typing something he would delete.*
>
> <img src="images/story/tvfo-1.svg" width="640" alt="maya_ships_it: Back on cam. House rules still stand? sam_after_dark: Living room was the house. This is the room. Maga_girl: His face stays off. We already had that. jordan.thesis: New friend weekend. Cam never got the revision. alex.freelance: Still processing the face. (quietly) uplink_guy: Next surprise had to be smaller. sam_after_dark: This one&#x27;s a path. Not a party.">
>
> *She walked them through the new path the way she walked everything: gates, not guesses. When the home line went quiet, the TVs did not have to. Four failures and a dead WAN before she moved anyone. Twice on a bad exit before the next. Ten oks before she brought them back.*
>
> <img src="images/story/tvfo-2.svg" width="640" alt="uplink_guy: Home line goes quiet. What happens to me? sam_after_dark: I don&#x27;t make a scene over one. Four, and the WAN&#x27;s gone — then I move you. maya_ships_it: Exit dies once? sam_after_dark: Once could be nothing. Twice and I hand you to the next. jordan.thesis: And back? sam_after_dark: Ten oks. Then I bring you back. Maga_girl: She waits. Hot. alex.freelance: Dry-run first? sam_after_dark: Watch first. Nothing moves until you say.">
>
> *The wizard asked. Step by step. Keep if you were already signed in. Cancel meant cancel — she did not pretend Yes out of a dialog error. He cancelled on the write once, on purpose, and she marked it CANCELLED, not a failure of nerve.*
>
> <img src="images/story/tvfo-3.svg" width="640" alt="maya_ships_it: Wizard gates. Checklist energy. I approve. sam_after_dark: Already signed in? I keep you. I don&#x27;t make you start over. uplink_guy: And if I hit Cancel on the write? sam_after_dark: Cancel means cancel. I don&#x27;t pretend you said yes. jordan.thesis: That was intentional? uplink_guy: Steps one through nine. Write stopped. On purpose. Maga_girl: Knock. Wait. Same as bedrooms. sam_after_dark: You&#x27;re not a backup line. You&#x27;re a revision. This path knows that.">
>
> *Before anything public left her desk, she scrubbed. Names of the house ISP. Old keys. Room labels that were too much like home. What stayed private stayed private — same rule as the face.*
>
> *Speed test settings she left for later. He had said the next surprise had to be smaller. She was not shipping half of one.*
>
> <img src="images/story/tvfo-4.svg" width="640" alt="alex.freelance: Speed test in this one? sam_after_dark: Not yet. I&#x27;m not showing you half of it. maya_ships_it: Ships when it&#x27;s ready. 1.10. Product owner agrees. uplink_guy: And the public tree? sam_after_dark: Scrubbed. What&#x27;s private stays private. Maga_girl: Like the face. jordan.thesis: Thesis: path works. House stays off the README. uplink_guy: Ten oks? sam_after_dark: Ten oks. Then watch.">
>
> 📝 **Sam, in the margin:** Dry-run first. Nothing moves until you say. Auth keys never go in the file I write for you. And if you cancel on the write — that still counts as knowing what you want.
>
> [← Bonus: Your input, her end](No-IP-Far-End-Updater) · **[Home](Home)**
<!-- /story -->

Optional companion for Tunnel Monitor: during a **home ISP** outage (when backup internet is CGNAT), the far-end UniFi gateway can send **only** the Apple TV VLAN through a **Tailscale** exit node at home, then return to the site-to-site VPN when the tunnel is healthy again. This does not change Tunnel Monitor itself.

**In the repo:** [mac/tv-failover](https://github.com/roto31/UniFi-Tunnel-Monitor/tree/main/mac/tv-failover) · [how it works](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/main/mac/tv-failover/docs/how-it-works.md)

Config lives in `config/site.env` (chmod 600, gitignored). Site-specific names and addresses are never published. **IPv4 only** — IPv6 on the TV network can bypass both the VPN and failover.

---

## Requirements

- Far-end UniFi OS gateway that supports **TUN** mode (see [tailscale-unifi](https://github.com/SierraSoftworks/tailscale-unifi) for unsupported devices). Installs community **tailscale-unifi v3.3.13** (UniFi OS 2.x+). Not affiliated with Tailscale or Ubiquiti.
- OpenVPN site-to-site tunnel to home; SSH as root from the Mac that runs the scripts.
- Tailscale account and one or two **exit nodes at home** that stay powered (and awake).
- Optional: Tunnel Monitor on the gateway for email alerts.

## What it solves

When the home ISP path that carries the site-to-site OpenVPN tunnel is down and home backup is CGNAT, remote Apple TVs on that tunnel lose a usable path. This companion moves **only** the TV VLAN onto Tailscale for the outage, then returns traffic to the VPN.

- VPN stays primary; Tailscale is the outage path only.
- Fails safe: if Tailscale is unhealthy, routing stays as it is today.

## Flow

```
Apple TV → TV VLAN → gateway ─┬─ VPN (normal)
                              └─ Tailscale (home ISP outage) → exit node → internet
```

1. Poll (~30 s): VPN checks + fixed home WAN IPv4 (`HOME_WAN_IP`, not DDNS alone).
2. After VPN failed **4×** and home WAN is down → `apply` whole TV CIDR via Tailscale exit node.
3. Current exit must fail health (**Online + ExitNodeOption + pong**) **twice** before the next exit in `EXIT_NODES`.
4. After **10** good VPN checks → return to normal (`force-normal` clears exit).
5. Guard ip rules keep the gateway itself, SSH-over-tailnet, and non-TV traffic off the exit node.

**Normal:** TV VLAN → OpenVPN → home → internet (streaming apps see the home address).

**Outage:** TV VLAN → Tailscale exit node at home → backup internet (apps see the backup address).

## Setup wizard (recommended)

Public entrypoint: macOS dialogs (or `TVFO_NO_GUI=1` for terminal prompts). Writes `config/site.env` (chmod 600). **Auth keys are never written** to disk or the report — memory only, discarded after use. Cancel (−128) stops cleanly and marks that gate **CANCELLED**; other dialog failures **FAIL** the gate (they are not treated as Cancel).

Clone the public tree, then from `mac/tv-failover`:

```zsh
# New install / review dialogs
zsh mac/tv-failover-setup.zsh

# Merge into an existing site.env (edit fields; unchanged keys kept)
zsh mac/tv-failover-setup.zsh --reconfigure
```

Report: `~/Downloads/tv-failover-setup-<stamp>.txt` with a color PASS / FAIL / CANCELLED / NOT RUN summary.

| # | Gate | What it does |
|---|------|----------------|
| 1 | Welcome | Scope: Apple TV VLAN failover over Tailscale on home ISP outage; installs community [tailscale-unifi](https://github.com/SierraSoftworks/tailscale-unifi) **v3.3.13** |
| 2 | Remote gateway SSH | Far-end UniFi LAN IPv4; SSH as root (BatchMode) |
| 3 | Compatibility | TUN-capable UniFi OS check; unsupported devices stop with a notice |
| 4 | TV network survey | VLAN id → bridge / CIDR / VPN if / peer; warns if the TV network has IPv6 |
| 5 | Home WAN / DDNS | Optional DDNS; **`HOME_WAN_IP`** (fixed public IPv4 for outage detection — not DDNS alone) |
| 6 | Exit nodes | Primary first (multi-select from local Tailscale status when available, or typed names/IPs) → `EXIT_NODES` |
| 7 | **Tailscale sign-in** | See below — records intent only; does **not** run `tailscale up` |
| 8 | Speed test settings | Skipped until Tunnel Monitor **1.10.0+** |
| 9 | Test host + advanced | Test Apple TV + another TV-VLAN host; optional poll interval (≥30 s) / fail / recover thresholds |
| 10 | Write config | Confirm and write `config/site.env`; proves no `tskey-auth-` leak into config/log/report |
| 11 | Install (optional) | Soft yes: **install Tailscale → route test → install failover** (stops on first failure); optional home-wan drill |

### Step 7 — Tailscale sign-in

Read-only check over SSH: `tailscale status --json` on the gateway.

- If `BackendState=Running` with a Self host, default choice is **Already signed in as \<host\> (keep)** — no `tailscale up` / login. You can still pick **Sign in again**.
- If not signed in (or you chose sign-in again): **Open login URL in browser** or **One-time auth key** (secret dialog; sent once over SSH later; never saved).
- Always sets `TAILSCALE_HOSTNAME` for the gateway on the tailnet.

Actual join / package install runs only if you accept **Step 11**, which calls:

1. `mac/udm-install-tailscale.zsh` — guard + tailscale-unifi; does **not** set an exit node yet; you confirm exit-node prerequisites and (after login) disable key expiry  
2. `mac/udm-route-test.zsh` — one-TV `/32` proof with dead-man undo (you play video on the test TV)  
3. `mac/udm-install-failover.zsh` — whole TV VLAN daemon for home ISP outage  

You can cancel at write (Step 10) and keep a partial PASS/CANCELLED report — install stays NOT RUN until you re-run with `--reconfigure` or the one-liners below.

## Manual one-liners (optional)

Same scripts the wizard’s Step 11 chains, for already-deployed configs:

| Script | Notes |
|--------|-------|
| `mac/udm-survey.zsh` | Read-only; merges discovered keys without overwriting yours |
| `mac/udm-install-tailscale.zsh` | Guard + Tailscale; no exit node yet |
| `mac/udm-route-test.zsh` | Dead-man undo; you play video on TV 1 |
| `mac/udm-install-failover.zsh` | Whole TV VLAN on home ISP outage |
| `mac/udm-drill.zsh home-wan\|exit-node\|vpn-only\|reboot` | Simulates outage; never stops `tun1` |

Dry-run on the gateway (no route changes): `/data/tv-failover/failover.sh --dry-run once`

Uninstall (keeps guard + Tailscale): `zsh mac/udm-uninstall.zsh`  
Also remove Tailscale + guard: add `--with-tailscale`.

## Limits

- Streaming apps see whichever path is active (home ISP vs backup).
- Gateway firmware updates can drop this companion’s units; re-run the installer while `mode=normal`.
- IPv6 on the TV network can bypass IPv4 VPN/Tailscale; turn IPv6 off for that network if you want apps on the tunnel path.
- VPN speed-test settings are reserved for Tunnel Monitor **1.10.0+** (not in this companion yet).

## Tests

```bash
bash tests/run.sh
```

Uses Homebrew bash 5 when `/opt/homebrew/bin/bash` exists.
