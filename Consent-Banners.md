# Consent banners

> The green-pulsing prompts that sometimes appear above your telemetry cards. Two kinds, same shape, one job: confirm a thing that affects your account.

![ingame-panel-notif-clan-claim](screenshots/ingame-panel-notif-clan-claim.png)

Both banners share this layout:

- **Title row** — what kind of request (for example, "clan claim request") plus the countdown ("4m 31s left").
- **Subtitle** — who is asking and what they're asking for.
- **CONFIRM** and **REJECT** buttons.

The border pulses green while the request is live. If you do nothing, the request auto-cancels at countdown zero (typically around 5 minutes).

## The two kinds

### Clan claim request

Triggered when someone on clansocket.com submits an RSN claim that resolves to you (you are logged in as the RSN they entered). The subtitle reads:

> *Bane's Lab wants to claim clan 'Varietyz' as rsn 'Smoked today' on clansocket.com*

- **CONFIRM** — you proved ownership. The claimant gets leader controls on the dashboard. ClanSocket sends approval plus your clan roster and titles as proof.
- **REJECT** — nothing happens. The claimant is denied and can try again later.

Full flow context: [Claim your clan](Claim-Your-Clan).

### RSN verify request

Triggered when someone on clansocket.com submits an RSN verify (not a clan claim — just proving they control an RSN, for example to link a secondary account). The subtitle reads who wants to verify which RSN.

- **CONFIRM** — the verifier gets that RSN attached to their account.
- **REJECT** — denied, no link.

## Who can trigger one

Only people on clansocket.com initiate these. They never originate from your plugin. When the server sends one to your panel, ClanSocket displays the banner — you decide.

## What if I miss it

The countdown runs to zero, the banner disappears, and the request is dropped server-side. The asker has to re-submit on the dashboard. Nothing is approved by inaction.

## What if I REJECT by accident

Re-submit from the dashboard. There is no penalty for rejection.

## What if the chat notification fires but no banner appears

Possible causes:

- The side panel isn't open — click the ClanSocket icon in the side rail.
- You're logged in as a different RSN than the one the claim is for.
- The ClanSocket plugin is disabled.
- You're logged out of OSRS.

## Related

- [Claim your clan](Claim-Your-Clan) — the full claim walkthrough.
- [Privacy overview](Privacy-Overview) — the broader consent model (also includes Location and Clan-mode prompts).
- [Side panel](Side-Panel) — where the banner appears.
