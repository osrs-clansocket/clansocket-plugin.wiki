# Side panel

> The in-RuneLite UI surface. One panel, four regions, 24 togglable cards.

![plugin-active](screenshots/plugin-active.png)

The panel docks to the RuneLite side rail. Click the ClanSocket icon to open.

## The four regions

### 1. Header (top)

- **ClanSocket** title and version (for example, `v1.0.0`).
- WebSocket host line (`ws.clansocket.com`).
- **clan: YourClan** in green if registered, **(unclaimed)** in orange if not.
- **Status dot** (green = Online, gray = Offline, orange = Reconnect).
- **Reset** link to zero out stream counters for the current account.

### 2. Presets section

- **Manual** / **Clan** mode toggle.
- **Save** button plus 7 slot buttons (1–7).
- The active slot is gold; saved slots are gray; empty slots are dim.
- Shift-click a slot to delete it.
- In **Clan** mode the slot row hides — config is pushed from clansocket.com instead.

### 3. Telemetry cards (the body)

24 cards, one per data stream. Two render modes:

**FREQUENT** cards show a 60-second sparkline plus a per-second rate:

XP gains · Combat · Slayer · Vitals · Prayer · Stat boosts · Status effects · Location · Inventory · Rune pouch · Loot · Clan chat · Menu actions

**INFREQUENT** cards show a `Last: Nm ago` indicator plus a dot color:

Level-ups · Death · Bank · Pet drops · Quests · Diaries · Clues · Collection log · Combat achievements · Farming patches

Click any card to **toggle** that stream off. The card grays out and the sparkline or last-event indicator turns to `✗`. Click again to re-enable. The tooltip on hover shows the total sent count for the current account.

Cards are **locked** (non-clickable) while you're in Clan mode — your clan leader controls the toggles.

### 4. Footer

- **clansocket.com** link.
- **github.com/osrs-clansocket/clansocket-plugin** link.

## Consent banners

When clansocket.com sends a consent request, a green-pulsing banner appears above the telemetry cards. There are two kinds:

- **RSN verify request** — someone is verifying that you control an RSN.
- **Clan claim request** — someone is claiming your in-game clan.

Both render with the same shape: title, countdown, subtitle, CONFIRM, REJECT. Full identification and behavior on the [Consent banners](Consent-Banners) page.

## Related

- [Install](Install) — how to get the panel running.
- [Privacy overview](Privacy-Overview) — what each card actually controls.
- [Consent banners](Consent-Banners) — the pulsing prompts above the cards.
