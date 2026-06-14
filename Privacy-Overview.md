# Privacy overview

> What ClanSocket sends, what it never sends, and what controls you have.

Three layers of control: **stream toggles** (24 per-feature switches, click-to-disable), **mode-level consent** (Clan mode switch, Location re-enable after disable), and **data rights** (browse / export / delete from clansocket.com).

---

## What gets sent

Every payload is one of around 34 event types, batched once per game tick and sent over a single WebSocket to `wss://ws.clansocket.com/data`. Each payload carries:

- Your RuneScape Name (RSN).
- Your account hash (a RuneLite-derived stable identifier).
- Your in-game clan name and your rank in it.
- The event itself (skill XP delta, loot drop, hitsplat, etc.).

The server uses your in-game clan name to figure out which clan dashboard the event belongs to. If your clan isn't claimed on clansocket.com, NOTHING is stored — the server drops the events silently.

---

## What NEVER gets sent

ClanSocket payloads must respect [RuneLite Plugin Hub guidelines](https://github.com/runelite/plugin-hub/blob/master/CONVENTIONS.md). That means:

- **No observed third parties** — never the RSN of a PvP killer, never the names of other players you see. Exception: clan chat sender names and text.
- **No public endpoints** — your data only goes to clansocket.com. No third-party telemetry, no analytics, no advertising.
- **No game-unfairness signals** — no prayer indicators, no attack timing, no click-zone manipulation, no detached-camera abuse. ClanSocket is observation only.
- **No game client modification** — the plugin reads game state, never writes back.

---

## The 24 stream toggles

Every data stream has a per-stream toggle in the side panel. All 24 default to ON. Each toggle is a single click. Once turned off, that stream stops emitting immediately — no buffered drain.

The 24 streams, grouped:

- **Skills + XP** — Skills snapshot · XP gains · Level-ups
- **Combat** — Combat · Death · Slayer
- **State** — Vitals · Prayer · Stat boosts · Status effects
- **Movement** — Location
- **Inventory** — Inventory · Bank · Rune pouch
- **Loot** — Loot · Pet drops
- **Progression** — Quests · Diaries · Clues · Collection log · Combat achievements
- **Social** — Clan chat · Menu actions
- **Other** — Farming patches

Full per-stream specs (config key, what gets sent, when, scope) coming on a Stream gates reference page.

---

## Explicit consent

Two situations fire a YES/NO dialog (not just a silent toggle):

### Location consent

**Location** streams real-time coords (x, y, plane, region, area) to your clan dashboard while logged in — visible to clan members only.

Location defaults to ON. The explicit-consent dialog fires when you toggle Location from OFF back to ON — so you'll see it any time you re-enable the stream after disabling it. On a fresh install no dialog appears; Location streams from the moment you log in.

If you want to gate this before any coords leave your client, toggle Location off from the panel right after install and re-enable when you're ready. Once you've disabled and re-enabled once, the dialog has fired and your YES is the answer of record.

### Clan mode consent

Switching from Manual to Clan mode prompts a YES/NO dialog explaining that clan managers will be able to push config to your plugin from clansocket.com. Your local presets stay saved but become read-only while Clan mode is active. Saying NO reverts to Manual.

---

## Data rights

Once anything has streamed to clansocket.com, you can see and control it from your account page. Covered in detail on [Data rights](Data-Rights):

![clansocket-data-rights-card](screenshots/clansocket-data-rights-card.png)

- **Browse my data** — every row, every db, every field.
- **Export zip** — full GDPR-style export.
- **Remove all data** — leave-the-site wipe (deletes your profile, destroys every clan you own with all member data, drops manager status on clans you manage, logs you out). Irreversible.

This is enforced server-side, available to every account, with no leader approval required.

---

## The trust shape, in one paragraph

Your plugin emits events derived from your own in-game state. Those events ride a single WebSocket to clansocket.com. The server stores them only if your clan is claimed by someone who has proven Owner or Deputy Owner ownership. You can disable any of the 24 streams from the panel with one click. You can browse, export, or delete everything from your account. Nothing is shared with third parties, and nothing is observed about other players (with one clan-chat exception). All streams default to ON; switching to Clan mode and re-enabling Location after disabling each fire an explicit YES/NO dialog. That's the model.

---

## Related

- [Consent banners](Consent-Banners) — the pulsing prompts.
- [Data rights](Data-Rights) — full data-control surface.
- [Side panel](Side-Panel) — where the toggles live.
