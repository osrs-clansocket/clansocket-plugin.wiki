# Dashboard tour

> for clan leaders + curious members. a short visual tour of what your dashboard at clansocket.com shows once your clan is claimed.

this page covers what leaders see + why. it does not document how the dashboard works internally — that lives on the dashboard side.

prerequisite: youve claimed your clan. if not, start at [Claim your clan](Claim-Your-Clan).

## clan roster view

![clansocket-clan-roster-view](screenshots/clansocket-clan-roster-view.png)

three columns:

- **left** — your clans (if you manage multiple)
- **center** — members. avatar + RSN + clan rank + recent activity
- **right** — selected member detail. profile fields, recent state, identity attributes

this is the surface for "whos online, what are they doing right now". updates push live as member plugins stream telemetry.

## live clan map

![clansocket-live-clan-map](screenshots/clansocket-live-clan-map.png)

a real OSRS world map with **member movement trails** in gold. each trail is one members recent path. right sidebar lists **Live Players** with current region.

requires members to have **Location** stream enabled in their plugin panel. Location defaults to ON, so most members appear on the map automatically. members can disable Location any time from their panel to stop appearing; if they later re-enable it, an explicit YES/NO dialog fires before coords resume streaming.

what this is good for:

- coordinating events ("whos near Vorkath right now")
- spotting events without asking ("members lit up at the GE — drop party?")
- a passive ambient view of clan activity

## what shows up where

quick map from plugin stream → dashboard surface:

| plugin stream | shows up as |
|---|---|
| Identity (always on) | member appears in roster |
| XP gains, Level-ups, Combat | per-member activity feed |
| Location | live map trail |
| Loot, Pet drops | drop log per member |
| Quests, Diaries, Clues, Combat achievements | progression log |
| Bank (open/close) | wealth + bank value over time |
| Clan chat | passthrough chat history (if enabled) |

members control their own toggles via the side panel. if a member disables Location, their map trail stops; if they disable Loot, no drops show for them. leaders cannot override member toggles unless the clan switches to **Clan** mode and the leader pushes preset config from the dashboard.

## what doesnt show up

ClanSocket does NOT show:

- members' wider OSRS profile, played hours, total xp (only what their plugin emits)
- non-members of your registered clan (server filters by tenancy)
- members of OTHER clans (each clan is isolated)
- anything from members not running the plugin

see [Privacy overview](Privacy-Overview) for the full data boundary.

## related

- [Data rights](Data-Rights) — every member can browse / export / delete their own data
- [Claim your clan](Claim-Your-Clan) — the registration flow
- [Privacy overview](Privacy-Overview) — what gets sent, what doesnt
