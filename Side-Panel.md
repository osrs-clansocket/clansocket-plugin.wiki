# Side panel

> the in-RuneLite UI surface. one panel, four regions, 24 togglable cards.

![plugin-active](screenshots/plugin-active.png)

the panel docks to the RuneLite side rail. click the ClanSocket icon to open.

## the four regions

### 1. header (top)

- **ClanSocket** title + version (e.g. `v1.0.0`)
- WebSocket host line (`ws.clansocket.com`)
- **clan: YourClan** in green if registered, **(unclaimed)** in orange if not
- **status dot** (green = Online, gray = Offline, orange = Reconnect)
- **reset** link to zero out stream counters for the current account

### 2. presets section

- **Manual** / **Clan** mode toggle
- **Save** button + 7 slot buttons (1–7)
- active slot is gold; saved slots are gray; empty slots are dim
- shift-click a slot to delete it
- in **Clan** mode the slot row hides — config is pushed from clansocket.com instead

### 3. telemetry cards (the body)

24 cards, one per data stream. two render modes:

**FREQUENT** cards show a 60-second sparkline + per-second rate:

XP gains · Combat · Slayer · Vitals · Prayer · Stat boosts · Status effects · Location · Inventory · Rune pouch · Loot · Clan chat · Menu actions

**INFREQUENT** cards show a `Last: Nm ago` indicator + dot color:

Level-ups · Death · Bank · Pet drops · Quests · Diaries · Clues · Collection log · Combat achievements · Farming patches

click any card to **toggle** that stream off. card grays out and the sparkline / last-event indicator turns to `✗`. click again to re-enable. tooltip on hover shows total sent count for the current account.

cards are **locked** (non-clickable) while youre in Clan mode — your clan leader controls the toggles.

### 4. footer

- **clansocket.com** link
- **github.com/osrs-clansocket/clansocket-plugin** link

## consent banners

when clansocket.com sends a consent request, a gold-pulsing banner appears above the telemetry cards. there are two kinds:

- **RSN verify request** — someone is verifying that you control an RSN
- **clan claim request** — someone is claiming your in-game clan

both render with the same shape: title + countdown + subtitle + CONFIRM + REJECT. full identification + behavior: [Consent banners](Consent-Banners).

## related

- [Install](Install) — how to get the panel running
- [Privacy overview](Privacy-Overview) — what each card actually controls
- [Consent banners](Consent-Banners) — the pulsing prompts above the cards
