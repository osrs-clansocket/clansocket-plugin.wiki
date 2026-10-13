# Install

## 1. Install from the Plugin Hub

Open RuneLite, select the configuration wrench, open the **Plugin Hub** tab, search for **ClanSocket** and install it.

The ClanSocket icon then appears in the side panel rail.

## 2. Log in

The plugin starts when you log in to Old School RuneScape through RuneLite. It connects to `wss://ws.clansocket.com/data` and reports your account and your in-game clan to the relay.

Your events reach a site only after your clan's Owner or Deputy Owner has approved that site with an in-game prompt. Until then the relay drops them. See [Claim your clan](Claim-Your-Clan).

## 3. Open the side panel

Select the ClanSocket icon in the side rail. The panel shows the connection, your clan and one switch for each stream. See [Side panel](Side-Panel).

## Check that it works

The panel header shows **Online** and your clan's name. The relay's own page at [clansocket.com](https://clansocket.com) shows the number of plugins online.

If the panel stays disconnected:

- Check that the **WebSocket URL** setting under **Network customization** is blank. A blank value uses the relay at `wss://ws.clansocket.com/data`.
- Check the relay's state at [clansocket.com](https://clansocket.com).
- Update the plugin from the Plugin Hub. The relay refuses an outdated plugin.

## Next

- Members: [Privacy overview](Privacy-Overview).
- Leaders: [Claim your clan](Claim-Your-Clan).
