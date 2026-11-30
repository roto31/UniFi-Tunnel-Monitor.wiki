# Configuration — tuning & notifications

<!-- story -->
> ☕ **Chapter 12 of 30: Thresholds**
>
> <img src="images/story/ch12-1.svg" width="640" alt="sam_after_dark: Failure threshold. Default is three. uplink_guy: Meaning three misses before it tells me. sam_after_dark: About fifteen minutes. One miss is a hiccup. uplink_guy: Can I raise it? sam_after_dark: You can. I wouldn&#x27;t. Some of us have put up with a very high threshold and regretted it. uplink_guy: What&#x27;s your threshold? sam_after_dark: For what? uplink_guy: For being asked things. sam_after_dark: Higher than you&#x27;d think. You got past it.">
>
> *She picked the banner sound for him, slowly, playing each one twice.*
>
> [← Previous](Tunnel-Monitor-App-Configuration-Topology) · **[Next chapter →](Tunnel-Monitor-App-Menu-Bar)**
<!-- /story -->

[← Hub](Tunnel-Monitor-App) · Configuration window

![Tuning and notifications](https://raw.githubusercontent.com/roto31/UniFi-Tunnel-Monitor/main/docs/tunnel-monitor/images/setup-tuning.png)

---

## Fields

| Key | Label | Default | Notes |
|-----|-------|---------|-------|
| `SUBJECT_PREFIX` | Email subject prefix | `[MAC]` | |
| `FAILURE_THRESHOLD` | Consecutive failures before alert | `3` | × 5 min ≈ **15 minutes** |
| `PING_COUNT` | Pings per check | `3` | |
| `PING_TIMEOUT` | Ping timeout (seconds) | `2` | |
| `NOTIFY_SOUND_DOWN` | Banner sound (down) | `Glass` | `/System/Library/Sounds/` |
| `NOTIFY_SOUND_RECOVERY` | Banner sound (recovery) | `Hero` | |

---

## Banner sounds

Use exact sound names from `/System/Library/Sounds/` (without `.aiff`).

Test with **Test Notify** in [[Tunnel-Monitor-App-Menu-Bar]].

---

## Related

- [[Tunnel-Monitor-App-Configuration-SMTP]]
- [[Tunnel-Monitor-App-Configuration-Topology]]
- [[Tunnel-Monitor-App-Configuration-Gateway-SSH]]
