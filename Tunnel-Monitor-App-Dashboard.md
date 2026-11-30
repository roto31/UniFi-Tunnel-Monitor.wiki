# Dashboard window

<!-- story -->
> ☕ **Chapter 15 of 30: Watching**
>
> *The dashboard was a whole window of it. Same status as the dot, with room to breathe. He opened it and sat back, and the camera, which never went any higher, took in a long relaxed line of gray cotton.*
>
> <img src="images/story/ch15-1.svg" width="640" alt="uplink_guy: I could just sit here and watch it stay up.">
>
> *The smile she used for work went out.*
>
> <img src="images/story/ch15-2.svg" width="640" alt="sam_after_dark: Don&#x27;t say it like that. sam_after_dark: I knew someone who liked to watch. He was never kind about it.">
>
> *Thirty-one people had heard her say she'd never met him. One had now heard this.*
>
> *He did not ask who. He did not ask when. He sat very still and let the quiet be hers.*
>
> <img src="images/story/ch15-3.svg" width="640" alt="uplink_guy: Then tell me how you want to be looked at.">
>
> *She got asked for a lot of things, most evenings. Nobody had ever asked her that.*
>
> <img src="images/story/ch15-4.svg" width="640" alt="sam_after_dark: Like you&#x27;re glad. uplink_guy: That one&#x27;s easy. I&#x27;ve been doing it for months.">
>
> *For quite a long while she forgot to find her best angle.*
>
> [← Previous](Menu-Bar-App) · **[Next chapter →](Tunnel-Monitor-App-Settings)**
<!-- /story -->

[← Hub](Tunnel-Monitor-App)

Optional **resizable window** with the same status presentation as the menu bar popover, plus more room for checks and issues.

---

## Open

- **Open Dashboard** from [[Tunnel-Monitor-App-Menu-Bar]]
- Or enable **Show dashboard on launch** in [[Tunnel-Monitor-App-Settings]]

Window id: `dashboard` in SwiftUI `WindowGroup`.

---

## Contents

| Area | Source |
|------|--------|
| Traffic-light summary | `MonitorState` + `StatusPresentation` |
| Checks grid | `state.json` → `checks` |
| Issues list | Derived diagnosis / failure count |
| Last updated | Timestamp from JSON |

Polling interval follows **Settings** (5 / 15 / 30 s) — does not change daemon schedule (5 min).

---

## When to use

- Longer monitoring session on a large display
- Screenshots / screen sharing without opening the popover each time

Daily quick glance: menu bar dot + popover is enough.

---

## Related

- [[Tunnel-Monitor-App-Menu-Bar]]
- [[Tunnel-Monitor-App-Settings]]
- [[Tunnel-Monitor-App-Architecture]]
