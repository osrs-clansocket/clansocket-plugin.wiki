# Dashboard tour

> For clan leaders and curious members. A short visual tour of what your dashboard at clansocket.com shows once your clan is claimed.

This page covers what leaders see and why. It does not document how the dashboard works internally — that lives on the dashboard side.

Prerequisite: you've claimed your clan. If not, start at [Claim your clan](Claim-Your-Clan).

## Per-clan page (roster)

![clansocket-clan-roster-view](screenshots/clansocket-clan-roster-view.png)

Select a clan from your account's **Your clans** list and you land on that clan's page. The layout is single-column:

- H1 clan name and a status badge.
- A **Roster** toolbar with the current member count.
- Controls: a Map button (opens the live clan map), a Manage button (only visible if you're a manager), a Sort toggle, and a View toggle (Grid or List).
- The roster itself, rendered in grid or list view per your View toggle. Each member shows their RSN, rank, and recent activity.

The grid/list preference and sort order are persisted per-account, so you get the same view next visit.

## Live clan map

![clansocket-live-clan-map](screenshots/clansocket-live-clan-map.png)

Reached via the Map button on a per-clan page, or directly at `/clans/{slug}/live`.

A real OSRS world map with live member position blips. Members with recent location data render as live blips that update as they move; older positions render as last-known traces.

The right side panel has **two sections**:

- **Live Clannies** (or "Live Clannie" singular if 1) — members currently online with active live positions.
- **Last Known** — members whose plugin sessions have gone inactive but whose last known position is still tracked.

Each row in either section shows:

- The member's RSN.
- Current region name.
- HP / max HP.
- Prayer points / max prayer.
- World (for example, `W326`).
- Activity name (from the world list).
- Active prayer sprites.
- Combat target and damage taken, if currently in combat.
- A **Follow** button (crosshair icon) — locks the map viewport on that member.
- An **Alert** button (bell icon) — flashes a notification when that member's state changes.

Clicking a row focuses the map on that member.

Empty states: "Awaiting positions…" while the page is loading, and "No live positions yet for {clan}. Have a clan member open the plugin in-game." if no member is currently streaming.

### Map controls

A control bar on the map gives you:

- Zoom in / out / reset view.
- Plane selector (which plane to display).
- Grid visibility toggle.
- Names visibility toggle (member RSNs overlaid on the map).
- Last-known visibility toggle (whether inactive members still show as dim blips).
- Merged-layers toggle (combined map tiles vs base tiles).

A minimap in the corner shows where your current viewport sits in the world.

## What shows up where

Where each plugin stream renders on the dashboard, today:

| Plugin stream | Where it renders |
|---|---|
| Identity (always on) | Roster row on the per-clan page |
| Location | Live map blip + row in Live Clannies / Last Known sidebar |
| Vitals (HP, Prayer) | Per-member row on the live map sidebar |
| Combat (target + damage taken) | Per-member row on the live map sidebar (live, not historical) |
| Prayer (active prayers) | Sprite icons on the per-member row on the live map sidebar |
| World + Activity | Per-member row on the live map sidebar |
| Everything else (XP gains, Level-ups, Slayer, Boosts, Status effects, Inventory, Bank, Rune pouch, Loot, Pet drops, Quests, Diaries, Clues, Collection log, Combat achievements, Clan chat, Menu actions, Farming patches) | Stored server-side and visible via **Browse my data** in the per-account [Data rights](Data-Rights) panel. No per-clan aggregated rendering today. |

Members control their own toggles via the side panel. If a member disables Location, their map blip stops; if they disable a stream entirely, no data is stored for it. Leaders cannot override member toggles unless the clan switches to **Clan** mode and the leader pushes preset config from the dashboard.

## What doesn't show up

ClanSocket does NOT show:

- Members' wider OSRS profile, played hours, or total XP (only what their plugin emits).
- Non-members of your registered clan (the server filters by tenancy).
- Members of OTHER clans (each clan is isolated).
- Anything from members not running the plugin.

See [Privacy overview](Privacy-Overview) for the full data boundary.

## Related

- [Data rights](Data-Rights) — every member can browse, export, or delete their own data.
- [Claim your clan](Claim-Your-Clan) — the registration flow.
- [Privacy overview](Privacy-Overview) — what gets sent, what doesn't.
