# Privacy overview

What the plugin sends, who receives it and what you control. The relay's privacy policy is on the [Privacy](https://clansocket.com/#privacy) tab of clansocket.com.

## What the plugin sends

Every event goes over one WebSocket to `wss://ws.clansocket.com/data`. Each connection carries:

- your RuneScape name and your account hash;
- your in-game clan's name, your rank, and the clan's roster and rank titles;
- the events of the streams you leave on, such as experience, loot, quests and clan chat.

The full list of streams and their events is on the [Plugin](https://clansocket.com/#plugin) tab of clansocket.com.

## Who receives it

The relay passes your clan's events, live, to the sites and services your clan's Owner or Deputy Owner approved. It stores no events, keeps no log of them and has no retry queue. A clan with no approved service sends its events nowhere.

An approved service stores and uses what it receives under its own privacy policy.

## What the plugin never sends

- The names of other players you see, except the senders of clan chat messages.
- Anything that gives a game advantage. The plugin reads game state and never changes it.
- Anything to a destination other than the relay you set.

## Your controls

### Stream switches

Every stream has a switch in the side panel, and every switch starts on. A stream you turn off stops at once.

### Location

Turning Location back on after turning it off asks for your confirmation before your position is sent again.

### Clan mode

Switching to Clan mode asks for your confirmation. In Clan mode your clan's approved service sets your switches. Switch back to Manual at any time.

### Clan chat

With Clan chat on, the plugin sends each clan chat message with its sender's name. Turning it off stops your client from sending them. The same message can still reach a service through another member who has it on.

## Related

- [Data rights](Data-Rights)
- [Consent banners](Consent-Banners)
- [Side panel](Side-Panel)
