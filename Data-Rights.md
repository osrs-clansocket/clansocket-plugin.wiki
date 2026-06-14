# Data rights

> every account has full control over its data on clansocket.com. browse, export, delete. no leader gate, no support ticket needed.

## the summary card

your account page shows a Data rights summary at a glance:

![clansocket-data-rights-card](screenshots/clansocket-data-rights-card.png)

four numbers:

- **ROWS** — total rows stored across all tables for your account
- **SIZE** — on-disk size of your data
- **DBS** — number of databases involved (the server is sharded by domain)
- **SINCE** — how long ago your accounts oldest stored row is from

three actions:

- **Browse my data** — open the full row inspector
- **Export zip** — generate a downloadable archive of everything
- **Remove all data** — wipe everything tied to your account (irreversible)

## browse my data

clicking Browse opens the full inspector:

![clansocket-data-rights-management](screenshots/clansocket-data-rights-management.png)

a grid of every row currently stored, organized into cards. each card is one logical record — a stat snapshot, a loot drop, a quest completion, a chat message, a location ping. you can scan the whole surface in one pass.

this is not a curated view. it is the actual data the server holds, rendered directly. nothing is hidden.

## export zip

generates a zip containing your full account data in machine-readable form. handy for:

- migrating off ClanSocket
- archiving before deletion
- giving to a regulator if you need a GDPR data portability artefact

## remove all data

red button at the bottom of the card. clicking prompts a hard confirmation. on confirm:

- every row tied to your account is deleted
- your dashboard membership is dissolved (you re-claim if you want back in)
- the plugin keeps running locally but the server forgets you

irreversible.

## whats in scope

"all data tied to your account" means everything the server stored that originated from your plugin streams. thats roughly:

- identity records (RSN, account hash, clan + rank, session starts)
- skill snapshots + xp deltas
- combat events (hitsplats, deaths, slayer state)
- state events (vitals, prayer, boosts, status effects)
- location pings (if you enabled Location)
- inventory / bank / rune pouch snapshots
- loot drops + pet drops
- progression (quests, diaries, clues, collection log, combat achievements)
- clan chat (if enabled, with sanitization applied)
- menu actions (if enabled)
- farming patch state

it does NOT touch:

- data tied to other members of your clan
- data the dashboard derives but doesnt store (real-time projection caches)

## related

- [Privacy overview](Privacy-Overview) — what gets sent + why
- [Side panel](Side-Panel) — where the per-stream toggles live to limit what gets sent in the first place
