# Privacy overview

> what ClanSocket sends, what it never sends, and what controls you have.

three layers of control: **stream toggles** (24 per-feature switches, click-to-disable), **mode-level consent** (clan mode switch, location re-enable after disable), **data rights** (browse / export / delete from clansocket.com).

---

## what gets sent

every payload is one of ~34 event types, batched once per game tick and sent over a single WebSocket to `wss://ws.clansocket.com/data`. each payload carries:

- your RuneScape Name (RSN)
- your account hash (RuneLite-derived stable id)
- your in-game clan name + your rank in it
- the event itself (skill xp delta, loot drop, hitsplat, etc.)

the server uses your in-game clan name to figure out which clan dashboard the event belongs to. if your clan isnt claimed on clansocket.com, NOTHING is stored — server drops the events silently.

---

## what NEVER gets sent

ClanSocket payloads must respect [RuneLite Plugin Hub guidelines](https://github.com/runelite/plugin-hub/blob/master/CONVENTIONS.md). that means:

- **no observed third parties** — never the RSN of a PvP killer, never the names of other players you see. exception: clan chat sender names + text (allowed by precedent for clan-chat plugins).
- **no public endpoints** — your data only goes to clansocket.com. no third-party telemetry, no analytics, no advertising.
- **no game-unfairness signals** — no prayer indicators, no attack-timing, no click-zone manipulation, no detached-camera abuse. ClanSocket is observation only.
- **no game client modification** — the plugin reads game state, never writes back.

---

## the 24 stream toggles

every data stream has a per-stream toggle in the side panel. all 24 default to ON. each toggle is a single click. once turned off, that stream stops emitting immediately — no buffered drain.

the 24 streams, grouped:

- **skills + xp** — Skills snapshot · XP gains · Level-ups
- **combat** — Combat · Death · Slayer
- **state** — Vitals · Prayer · Stat boosts · Status effects
- **movement** — Location
- **inventory** — Inventory · Bank · Rune pouch
- **loot** — Loot · Pet drops
- **progression** — Quests · Diaries · Clues · Collection log · Combat achievements
- **social** — Clan chat · Menu actions
- **other** — Farming patches

full per-stream specs (config key, what gets sent, when, scope) coming on a Stream gates reference page.

---

## explicit consent

two situations fire a YES/NO dialog (not just a silent toggle):

### Location consent

**Location** streams real-time coords (x, y, plane, region, area) to your clan dashboard while logged in — visible to clan members only.

Location defaults to ON. the explicit-consent dialog fires when you toggle Location from OFF back to ON — so youll see it any time you re-enable the stream after disabling it. on a fresh install no dialog appears; Location streams from the moment you log in.

if you want to gate this before any coords leave your client, toggle Location off from the panel right after install and re-enable when youre ready. once youve disabled + re-enabled once, the dialog has fired and your YES is the answer of record.

### Clan mode consent

switching from Manual to Clan mode prompts a YES/NO dialog explaining that clan managers will be able to push config to your plugin from clansocket.com. your local presets stay saved but become read-only while Clan mode is active. saying NO reverts to Manual.

---

## data rights

once anything has streamed to clansocket.com, you can see + control it from your account page. covered in detail on [Data rights](Data-Rights):

![clansocket-data-rights-card](screenshots/clansocket-data-rights-card.png)

- **Browse my data** — every row, every db, every field
- **Export zip** — full GDPR-style export
- **Remove all data** — delete everything tied to your account

this is enforced server-side, available to every account, no leader approval required.

---

## the trust shape, in one paragraph

your plugin emits events derived from your own in-game state. those events ride a single WebSocket to clansocket.com. the server stores them only if your clan is claimed by someone whos proven Owner or Deputy Owner ownership. you can disable any of the 24 streams from the panel with one click. you can browse, export, or delete everything from your account. nothing is shared with third parties, nothing is observed about other players (with one clan-chat exception). all streams default to ON; switching to Clan mode and re-enabling Location after disabling each fire an explicit YES/NO dialog. thats the model.

---

## related

- [Consent banners](Consent-Banners) — the pulsing prompts
- [Data rights](Data-Rights) — full data-control surface
- [Side panel](Side-Panel) — where the toggles live
