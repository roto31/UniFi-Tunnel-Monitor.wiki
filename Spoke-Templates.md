# Spoke-side monitoring (sanitized templates)

<!-- story -->
> ☕ **Chapter 26 of 30: Fill in the blanks**
>
> *The templates were mostly blanks waiting for somebody's real values.*
>
> <img src="images/story/ch26-1.svg" width="640" alt="uplink_guy: You&#x27;ve got a blank label in your closet. sam_after_dark: You really do notice things. uplink_guy: What goes there? sam_after_dark: It&#x27;s for a mood I haven&#x27;t had yet. uplink_guy: How will you know when you have? sam_after_dark: I&#x27;ll want to write something down.">
>
> *The marker was on her desk. It had been on her desk since Tuesday.*
>
> [← Previous](Spoke-Monitoring) · **[Next chapter →](WAN-Guard-Install)**
<!-- /story -->

Optional **remote-site** monitors that complement hub-side [[UniFi-Gateway-Monitor]] and [[macOS-Monitor]].

**WAN Guard stays on the hub only** — do not install [wan-guard](https://github.com/roto31/UniFi-Tunnel-Monitor/tree/main/unifi/wan-guard) on the spoke.

See [[Spoke-Monitoring]] for topology and dedup notes.

---

## Layout

```
spoke/
├── udm/                    # Remote UniFi gateway (spoke router)
│   ├── config.env.template
│   └── deploy-from-hub.sh
└── remote-mac/             # Optional LAN Mac at remote site
    ├── config.env.template
    └── deploy-from-remote.sh
```

Every value uses `REPLACE_WITH_*` placeholders. See [[Placeholders-Reference]].

---

## Remote gateway

From a host that can SSH to the spoke over the VPN (or out-of-band):

```bash
export PUBLIC_UNIFI_SRC="/path/to/UniFi-Tunnel-Monitor/unifi"
export SPOKE_GATEWAY_LAN_IP="REPLACE_WITH_SPOKE_GATEWAY_LAN_IP"
bash spoke/udm/deploy-from-hub.sh
```

Then on the spoke gateway:

```bash
nano /data/tunnel-monitor/config.env   # SMTP + inverted REMOTE_* (hub targets)
tunnel-check --test-email
tunnel-check
```

---

## Optional remote LAN Mac

On the remote Mac:

```bash
export PUBLIC_MAC_SRC="/path/to/UniFi-Tunnel-Monitor/mac"
sudo bash spoke/remote-mac/deploy-from-remote.sh
sudo nano /opt/tunnel-monitor/config.env
tunnel-check --test-email
tunnel-check --ssh-test
```

---

## Inverted `REMOTE_*` values (spoke)

| Variable | Spoke meaning |
|----------|----------------|
| `REMOTE_LAN_IP` | Hub LAN gateway (reachable over tunnel) |
| `REMOTE_WAN_IP` | Hub public IP |
| `REMOTE_DDNS` | Hub DDNS hostname (what spoke VPN dials) |

Use a distinct `SUBJECT_PREFIX` (e.g. `[SPOKE-ROUTER]`, `[SPOKE-MAC]`).
