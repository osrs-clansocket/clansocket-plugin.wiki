# ClanSocket

The ClanSocket plugin sends your own Old School RuneScape game events from RuneLite to the ClanSocket relay at [clansocket.com](https://clansocket.com). The relay passes them on, live, to the sites and services your clan's Owner or Deputy Owner has approved. The relay stores no events.

Each stream has its own switch in the side panel, and every switch starts on.

## What brought you here

### I'm a clan member

- [Install](Install): set up the plugin.
- [Side panel](Side-Panel): the panel and its switches.
- [Consent banners](Consent-Banners): the prompts that ask for your confirmation.
- [Privacy overview](Privacy-Overview): what the plugin sends and who receives it.

### I'm a clan leader

- [Claim your clan](Claim-Your-Clan): approve a site or service for your clan.
- [Data rights](Data-Rights): where your members' data is held and how they control it.

### I'm a developer

- [Become a consumer](https://clansocket.com/#consumers): the step-by-step guide to building on the relay.
- [API reference](https://clansocket.com/#api): every route, frame and event field.
- [Local development](Local-Development): run the plugin against a relay on your own machine.
- Source: [github.com/osrs-clansocket/clansocket-plugin](https://github.com/osrs-clansocket/clansocket-plugin)

## Quick facts

| | |
|---|---|
| Connection | One WebSocket to `wss://ws.clansocket.com/data` |
| Identity | Your RuneScape name, account hash, clan and rank |
| Streams | 24 switches in the side panel, all on at install |
| Storage | The relay stores no events. Approved services store what they receive. |
| Relay status | [clansocket.com](https://clansocket.com) |
