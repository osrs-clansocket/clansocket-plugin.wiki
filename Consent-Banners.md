# Consent banners

> the gold-pulsing prompts that sometimes appear above your telemetry cards. two kinds, same shape, one job: confirm a thing that affects your account.

![ingame-panel-notif-clan-claim](screenshots/ingame-panel-notif-clan-claim.png)

both banners share this layout:

- **title row** — what kind of request (e.g. "clan claim request") + countdown ("4m 31s left")
- **subtitle** — who is asking + what theyre asking for
- **CONFIRM** + **REJECT** buttons

border pulses gold while the request is live. if you do nothing, the request auto-cancels at countdown zero (typically ~5 minutes).

## the two kinds

### clan claim request

triggered when someone on clansocket.com submits an RSN claim that resolves to you. (you are logged in as the RSN they entered.) the subtitle reads:

> *Bane's Lab wants to claim clan 'Varietyz' as rsn 'Smoked today' on clansocket.com*

- **CONFIRM** — you proved ownership, the claimant gets leader controls on the dashboard. ClanSocket sends approval + your clan roster + titles as proof.
- **REJECT** — nothing happens, the claimant is denied, you can try again later.

full flow context: [Claim your clan](Claim-Your-Clan).

### RSN verify request

triggered when someone on clansocket.com submits an RSN verify (not a clan claim — just proving they control an RSN, e.g. for linking a secondary account). the subtitle reads who wants to verify which RSN.

- **CONFIRM** — the verifier gets that RSN attached to their account.
- **REJECT** — denied, no link.

## who can trigger one

only people on clansocket.com initiate these. they never originate from your plugin. when the server sends one to your panel, ClanSocket displays the banner — you decide.

## what if i miss it

countdown runs to zero, banner disappears, request is dropped server-side. the asker has to re-submit on the dashboard. nothing is approved by inaction.

## what if i REJECT by accident

re-submit from the dashboard. there is no penalty for rejection.

## what if the chat notif fires but no banner appears

possible causes:

- the side panel isnt open — click the ClanSocket icon in the side rail
- youre logged in as a different RSN than the one the claim is for
- ClanSocket plugin is disabled
- youre logged out of OSRS

## related

- [Claim your clan](Claim-Your-Clan) — the full claim walkthrough
- [Privacy overview](Privacy-Overview) — the broader consent model (also includes Location + Clan-mode prompts)
- [Side panel](Side-Panel) — where the banner appears
