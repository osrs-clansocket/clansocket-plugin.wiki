# Claim your clan

> for clan owners + deputy owners. registers your clan on clansocket.com so your dashboard shows live data + you can manage member streams.

a fresh install shows your clan as **(unclaimed)** in the panel header:

![unclaimed-clan-header](screenshots/unclaimed-clan-header.png)

unclaimed means: the plugin knows your in-game clan name but no one on clansocket.com has proven ownership yet. nothing streams to a dashboard until that proof exists.

claiming is a one-time flow that proves you control the in-game Owner or Deputy Owner role, by having you confirm a dashboard request from inside RuneLite.

---

## the flow at a glance

7 steps. start on the dashboard, jump in-game for the confirm, end on the dashboard.

1. sign in to clansocket.com
2. open your account → Your clans → Claim a clan
3. enter the RSN that holds Owner or Deputy Owner in your in-game clan
4. dashboard goes into "awaiting confirmation"
5. ClanSocket fires an in-game chat reminder
6. open the ClanSocket panel → CONFIRM
7. dashboard flips to confirmed

countdown is about 5 minutes from RSN submit. miss it and you redo from step 3.

---

## step 1 — sign in to clansocket.com

go to [clansocket.com](https://clansocket.com), pick a sign-in method.

![clansocket-login-with](screenshots/clansocket-login-with.png)

three options: **GitHub** OAuth, **Discord** OAuth, or **Device** (passkey-style sign-in tied to a single device).

## step 2 — open your account, hit Claim a clan

navigate to [clansocket.com/account](https://clansocket.com/account). if you havent claimed anything yet, **Your clans** shows **No clans**.

![clansocket-claim-a-clan](screenshots/clansocket-claim-a-clan.png)

two paths from here:

- **Claim a clan** — youre Owner or Deputy Owner. proves ownership, gives you leader controls.
- **Join clan as manager** — youre NOT Owner/Deputy, but the existing claimant wants you on the dashboard. different flow, covered separately.

for first-time registration, you want **Claim a clan**.

## step 3 — enter your RSN

![clansocket-rsn-entry-clan-claim](screenshots/clansocket-rsn-entry-clan-claim.png)

enter the **RuneScape Name** of the account that holds Owner or Deputy Owner in your in-game clan. submit.

the prompt copy on the dashboard tells you exactly this: log into RuneLite as that RSN, the plugin reports ur active clan automatically, a confirm prompt appears in the side panel within seconds.

## step 4 — dashboard goes pending

right after submit, **Your clans** shows your pending claim:

![clansocket-awaiting-confirmation-clan-claim](screenshots/clansocket-awaiting-confirmation-clan-claim.png)

> Smoked today → Varietyz · awaiting confirmation · 4m 4s left

leave the dashboard tab open or come back to it after step 6.

## step 5 — in-game chat reminder fires

if youre already logged in as the RSN you entered, ClanSocket sends a chat msg:

![ingame-chat-notif-clan-claim](screenshots/ingame-chat-notif-clan-claim.png)

> `[ClanSocket REQUEST] Bane's Lab wants to claim clan 'Varietyz' as rsn 'Smoked today' on clansocket.com — open the ClanSocket panel from the side to respond.`

this is just a nudge. the actual confirm lives in the side panel.

## step 6 — confirm or reject in the panel

open the ClanSocket side panel. above your telemetry cards a gold-pulsing banner appears:

![ingame-panel-notif-clan-claim](screenshots/ingame-panel-notif-clan-claim.png)

**clan claim request · 4m 31s left** + subtitle naming who wants to claim, the RSN theyre claiming as, and the clan theyre claiming. two buttons: **CONFIRM** + **REJECT**.

the banner pulses for as long as the request is live. if you do nothing it auto-cancels at countdown zero.

- **CONFIRM** — sends approval back to clansocket.com along with your clan roster + titles as proof. dashboard flips to confirmed.
- **REJECT** — sends rejection. dashboard goes back to empty.

## step 7 — dashboard confirms

after CONFIRM, your account page now shows the confirmed state:

![clansocket-confirmed-clan-claim](screenshots/clansocket-confirmed-clan-claim.png)

things now visible:

- **RSNs** — your verified RSN with claim date
- **Linked accounts** — GitHub + Discord linking
- **Sign-in devices** — per-device session list
- **Backup codes** — generatable in case you lose access
- **Vault** — encrypted store for AI provider keys (out of scope here)
- **Unresolved clan RSNs** — empty if everything claimed cleanly
- **Data rights** — row count, size, db count, since timestamp, browse / export / remove buttons
- **Requests** — log of every consent request, with current state

your panel header should now show your clan name in **green** (no more `(unclaimed)`) and your telemetry begins streaming to the dashboard.

---

## next steps

- explore what the dashboard now shows you → [Dashboard tour](Dashboard-Tour)
- understand what data is flowing → [Privacy overview](Privacy-Overview)
- show members the data rights story → [Data rights](Data-Rights)

## troubleshooting

- **i submitted the RSN but no banner appears** — make sure youre logged into RuneLite as the exact RSN you entered. if you switched characters, log in as the right one.
- **banner timed out** — restart from step 3 on the dashboard, same RSN works.
- **i rejected by accident** — restart from step 3.
- **my RSN isnt actually Owner / Deputy** — the in-game clan settings determine this. fix in-game, then claim.
