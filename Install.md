# Install

> for clan members + anyone curious. three steps + a sanity check.

## 1. install via RuneLite plugin hub

open RuneLite → configuration wrench (top right) → **Plugin Hub** tab → search **ClanSocket** → install.

once installed, ClanSocket appears in your plugin list and the ClanSocket icon shows up in the right-hand side panel rail.

## 2. log in to RuneScape

the plugin only does anything once youre logged in to OSRS through RuneLite. on login it figures out which clan youre in (the in-game clan, not the chat-only channel) and reports identity to clansocket.com.

→ if your clan IS registered on clansocket.com: the panel header shows **clan: YourClan** in green, your telemetry starts streaming
→ if your clan is NOT registered: the panel header shows **clan: YourClan (unclaimed)**, an in-game chat reminder fires once per 24h, and no leader can see your data until someone claims it. see [Claim your clan](Claim-Your-Clan).

## 3. open the side panel

click the **ClanSocket** icon in the RuneLite side rail. youll see:

- the **header** with connection state + clan status + reset button
- the **Presets** section (7 slots, Manual or Clan mode)
- 24 **telemetry cards**, one per data stream
- the **footer** with site + repo links

full anatomy on [Side panel](Side-Panel).

## sanity check

once the panel is open and youre logged in, the header should show **Online** (green dot) and your clan name. the FREQUENT cards (XP gains, Combat, Vitals, etc.) start showing sparkline activity within a few ticks of doing anything in-game.

if it doesnt: see [Privacy overview](Privacy-Overview) for the toggles, or open an issue at the repo.

## what next

- members → [Privacy overview](Privacy-Overview) so you know whats being sent
- leaders → [Claim your clan](Claim-Your-Clan) to register on clansocket.com
