# Data rights

> Every account has controls over its data on clansocket.com. Browse, export, leave-the-site wipe. No leader gate, no support ticket needed.

## The summary card

Your account page shows a Data rights summary at a glance:

![clansocket-data-rights-card](screenshots/clansocket-data-rights-card.png)

Four stats:

- **rows** — total rows stored across all tables for your account.
- **size** — on-disk size of your data.
- **dbs** — number of databases involved (the server is sharded by domain).
- **since** — how long ago your account's oldest stored row is from.

Three actions:

- **Browse my data** — open the full row inspector.
- **Export zip** — generate a downloadable archive of everything.
- **Remove all data** — leave the site. Irreversible. See below.

## Browse my data

Clicking Browse opens the full inspector:

![clansocket-data-rights-management](screenshots/clansocket-data-rights-management.png)

A grid of every row currently stored, organized into cards. Each card is one logical record — a stat snapshot, a loot drop, a quest completion, a chat message, a location ping. You can scan the whole surface in one pass.

This is not a curated view. It is the actual data the server holds, rendered directly. Nothing is hidden.

## Export zip

Generates a zip containing your full account data in machine-readable form. Handy for:

- Migrating off ClanSocket.
- Archiving before deletion.
- Giving to a regulator if you need a GDPR data portability artefact.

There is a cooldown between exports. If you've recently generated one, the button shows "Cooldown · {time remaining}" until you're allowed to export again.

## Remove all data

The red button at the bottom of the Data rights card. Clicking opens a hard confirmation modal that spells out the exact scope.

This is a **leave-the-site wipe**, not a "delete just my game data" action. On confirm:

- Your site profile and login are deleted.
- **Every clan you own is destroyed** — including all its members' data, tokens, and the clan itself. Members of clans you own lose access to ClanSocket for that clan.
- Your telemetry, clan chats, and sessions across every clan you've ever been in are wiped.
- For every clan you manage but don't own, you are dropped as manager.
- You are logged out.
- Cannot be undone.

If you only want to stop streaming or pause your data, disable individual streams from the [Side panel](Side-Panel) instead. Remove all data is for permanently leaving the site.

## What this account holds

When you read the Data rights stat card, the rows represented include everything your plugin has streamed to clansocket.com under your account hash. Roughly:

- Identity records (RSN, account hash, clan and rank, session starts).
- Skill snapshots and XP deltas.
- Combat events (hitsplats, deaths, slayer state).
- State events (vitals, prayer, boosts, status effects).
- Location pings (if you enabled Location).
- Inventory, bank, and rune pouch snapshots.
- Loot drops and pet drops.
- Progression (quests, diaries, clues, collection log, combat achievements).
- Clan chat (if enabled, with sanitization applied).
- Menu actions (if enabled).
- Farming patch state.

## Related

- [Privacy overview](Privacy-Overview) — what gets sent and why.
- [Side panel](Side-Panel) — where the per-stream toggles live to limit what gets sent in the first place.
