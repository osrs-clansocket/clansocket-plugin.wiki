# Install

> For clan members and anyone curious. Three steps plus a sanity check.

## 1. Install via the RuneLite plugin hub

Open RuneLite → configuration wrench (top right) → **Plugin Hub** tab → search **ClanSocket** → install.

Once installed, ClanSocket appears in your plugin list and the ClanSocket icon shows up in the right-hand side panel rail.

## 2. Log in to RuneScape

The plugin only does anything once you're logged in to OSRS through RuneLite. On login it figures out which clan you're in (the in-game clan, not the chat-only channel) and reports identity to clansocket.com.

→ If your clan IS registered on clansocket.com: the panel header shows **clan: YourClan** in green and your telemetry starts streaming.
→ If your clan is NOT registered: the panel header shows **clan: YourClan (unclaimed)**, an in-game chat reminder fires once every 24 hours, and no leader can see your data until someone claims it. See [Claim your clan](Claim-Your-Clan).

## 3. Open the side panel

Click the **ClanSocket** icon in the RuneLite side rail. You'll see:

- The **header** with connection state, clan status, and reset button.
- The **Presets** section (7 slots, Manual or Clan mode).
- 24 **telemetry cards**, one per data stream.
- The **footer** with site and repo links.

Full anatomy on the [Side panel](Side-Panel) page.

## Sanity check

Once the panel is open and you're logged in, the header should show **Online** (green dot) and your clan name. The FREQUENT cards (XP gains, Combat, Vitals, etc.) start showing sparkline activity within a few ticks of doing anything in-game.

If it doesn't: see [Privacy overview](Privacy-Overview) for the toggles, or open an issue at the repo.

## What's next

- Members → [Privacy overview](Privacy-Overview) so you know what's being sent.
- Leaders → [Claim your clan](Claim-Your-Clan) to register on clansocket.com.
