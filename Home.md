# ClanSocket

streams realtime OSRS clan + gameplay telemetry from your RuneLite plugin to your clan dashboard at [clansocket.com](https://clansocket.com). live world map, member roster, per-stream privacy gates, GDPR-grade data rights.

---

## what brought you here

### im a clan member

just installed the plugin, want to know what it does + how to turn things off.

→ **[Install](Install)** — three-step setup
→ **[Side panel](Side-Panel)** — the panel anatomy
→ **[Privacy overview](Privacy-Overview)** — what gets sent, what doesnt
→ **[Consent banners](Consent-Banners)** — the gold-pulsing prompts

### im a clan leader

want my clan registered on clansocket.com so the dashboard shows live data.

→ **[Claim your clan](Claim-Your-Clan)** — the full claim walkthrough
→ **[Dashboard tour](Dashboard-Tour)** — roster, live map, member view
→ **[Privacy overview](Privacy-Overview)** — the trust story for your members
→ **[Data rights](Data-Rights)** — browse / export / delete

### im a developer

want to read the source, contribute, or build against the protocol.

→ source: [github.com/osrs-clansocket/clansocket-plugin](https://github.com/osrs-clansocket/clansocket-plugin)
→ wiki dev docs: coming soon — architecture, protocol, contributing

---

## quick facts

|  |  |
|---|---|
| transport | single WebSocket → `wss://ws.clansocket.com/data` |
| auth | account-bound: in-game clan name + RuneScape Name (RSN) |
| privacy | 24 per-stream toggles, default on, all disable-able from the panel |
| data rights | browse / export zip / delete-all from clansocket.com |
| tenancy | clan-derived: server figures out which clan you belong to |
