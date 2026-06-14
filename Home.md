# ClanSocket

Streams real-time OSRS clan and gameplay telemetry from your RuneLite plugin to your clan dashboard at [clansocket.com](https://clansocket.com). Live world map, member roster, per-stream privacy gates, GDPR-grade data rights.

---

## What brought you here

### I'm a clan member

You just installed the plugin and want to know what it does and how to turn things off.

→ **[Install](Install)** — three-step setup
→ **[Side panel](Side-Panel)** — the panel anatomy
→ **[Privacy overview](Privacy-Overview)** — what gets sent, what doesn't
→ **[Consent banners](Consent-Banners)** — the green-pulsing prompts

### I'm a clan leader

You want your clan registered on clansocket.com so the dashboard shows live data.

→ **[Claim your clan](Claim-Your-Clan)** — the full claim walkthrough
→ **[Dashboard tour](Dashboard-Tour)** — roster, live map, member view
→ **[Privacy overview](Privacy-Overview)** — the trust story for your members
→ **[Data rights](Data-Rights)** — browse / export / delete

### I'm a developer

You want to read the source, contribute, or build against the protocol.

→ Source: [github.com/osrs-clansocket/clansocket-plugin](https://github.com/osrs-clansocket/clansocket-plugin)
→ Wiki dev docs: coming soon — architecture, protocol, contributing

---

## Quick facts

|  |  |
|---|---|
| Transport | Single WebSocket → `wss://ws.clansocket.com/data` |
| Auth | Account-bound: in-game clan name + RuneScape Name (RSN) |
| Privacy | 24 per-stream toggles, default on, all can be disabled from the panel |
| Data rights | Browse / export zip / delete-all from clansocket.com |
| Tenancy | Clan-derived: the server figures out which clan you belong to |
