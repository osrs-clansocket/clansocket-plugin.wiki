# Claim your clan

> For clan owners and deputy owners. Registers your clan on clansocket.com so your dashboard shows live data and you can manage member streams.

A fresh install shows your clan as **(unclaimed)** in the panel header:

![unclaimed-clan-header](screenshots/unclaimed-clan-header.png)

Unclaimed means: the plugin knows your in-game clan name, but no one on clansocket.com has proven ownership yet. Nothing streams to a dashboard until that proof exists.

Claiming is a one-time flow. It proves you control the in-game Owner or Deputy Owner role by having you confirm a dashboard request from inside RuneLite.

---

## The flow at a glance

Seven steps. Start on the dashboard, jump in-game for the confirm, end on the dashboard.

1. Sign in to clansocket.com.
2. Open your account → Your clans → Claim a clan.
3. Enter the RSN that holds Owner or Deputy Owner in your in-game clan.
4. The dashboard goes into "awaiting confirmation".
5. ClanSocket fires an in-game chat reminder.
6. Open the ClanSocket panel and press CONFIRM.
7. The dashboard flips to confirmed.

The countdown is about 5 minutes from RSN submit. Miss it and you redo from step 3.

---

## Step 1 — Sign in to clansocket.com

Go to [clansocket.com](https://clansocket.com) and pick a sign-in method.

![clansocket-login-with](screenshots/clansocket-login-with.png)

Three options: **GitHub** OAuth, **Discord** OAuth, or **Device** (passkey-style sign-in tied to a single device).

## Step 2 — Open your account and hit Claim a clan

Navigate to [clansocket.com/account](https://clansocket.com/account). If you haven't claimed anything yet, **Your clans** shows **No clans**.

![clansocket-claim-a-clan](screenshots/clansocket-claim-a-clan.png)

Two paths from here:

- **Claim a clan** — you're Owner or Deputy Owner. Proves ownership and gives you leader controls.
- **Join clan as manager** — you're NOT Owner or Deputy, but the existing claimant wants you on the dashboard. Different flow, covered separately.

For first-time registration, you want **Claim a clan**.

## Step 3 — Enter your RSN

![clansocket-rsn-entry-clan-claim](screenshots/clansocket-rsn-entry-clan-claim.png)

Enter the **RuneScape Name** of the account that holds Owner or Deputy Owner in your in-game clan, then submit.

The prompt copy on the dashboard tells you exactly this: log into RuneLite as that RSN, the plugin reports your active clan automatically, and a confirm prompt appears in the side panel within seconds.

## Step 4 — Dashboard goes pending

Right after submit, **Your clans** shows your pending claim:

![clansocket-awaiting-confirmation-clan-claim](screenshots/clansocket-awaiting-confirmation-clan-claim.png)

> Smoked today → Varietyz · awaiting confirmation · 4m 4s left

Leave the dashboard tab open, or come back to it after step 6.

## Step 5 — In-game chat reminder fires

If you're already logged in as the RSN you entered, ClanSocket sends a chat message:

![ingame-chat-notif-clan-claim](screenshots/ingame-chat-notif-clan-claim.png)

> `[ClanSocket REQUEST] Bane's Lab wants to claim clan 'Varietyz' as rsn 'Smoked today' on clansocket.com — open the ClanSocket panel from the side to respond.`

This is just a nudge. The actual confirm lives in the side panel.

## Step 6 — Confirm or reject in the panel

Open the ClanSocket side panel. Above your telemetry cards, a green-pulsing banner appears:

![ingame-panel-notif-clan-claim](screenshots/ingame-panel-notif-clan-claim.png)

**clan claim request · 4m 31s left** with a subtitle naming who wants to claim, the RSN they're claiming as, and the clan they're claiming. Two buttons: **CONFIRM** and **REJECT**.

The banner pulses for as long as the request is live. If you do nothing, it auto-cancels at countdown zero.

- **CONFIRM** — sends approval back to clansocket.com along with your clan roster and titles as proof. The dashboard flips to confirmed.
- **REJECT** — sends rejection. The dashboard goes back to empty.

## Step 7 — Dashboard confirms

After CONFIRM, your account page now shows the confirmed state:

![clansocket-confirmed-clan-claim](screenshots/clansocket-confirmed-clan-claim.png)

The account page has two layers: outer page sections, and an inner **Your ClanSocket account** card with eight panels.

Outer page sections:

- **Signed in as {display name}** — greeting bar with an edit icon to change your display name.
- **Active plugin sessions** — shows the number of RuneLite plugin sessions currently streaming to your account.
- **Your clans** — the list of clans you own or manage, plus workflows to add another clan and manage incoming requests.
- **Your ClanSocket account** — the eight-panel card grid (see below).
- **AI settings** — controls for AI features tied to your account.

Inside the Your ClanSocket account card:

- **Identity** — your verified RSNs with claim dates.
- **Linked Accounts** — GitHub and Discord OAuth linking.
- **Devices** — per-device sign-in list.
- **Backup Codes** — generatable in case you lose access.
- **Vault** — encrypted store for AI provider keys (out of scope here).
- **Unresolved clan RSNs** — clan RSNs awaiting your claim. Each row shows an RSN and a Claim button. Empty state is "No RSNs to claim."
- **Data Rights** — row count, size, db count, since timestamp, plus Browse my data, Export zip, and Remove all data buttons.
- **Consent** — log of every consent request (RSN verify and clan claim) with its current state.

Your panel header should now show your clan name in **green** (no more `(unclaimed)`) and your telemetry begins streaming to the dashboard.

![plugin-active](../screenshots/plugin-active.png)

---

## Next steps

- Explore what the dashboard now shows you → [Dashboard tour](Dashboard-Tour).
- Understand what data is flowing → [Privacy overview](Privacy-Overview).
- Show members the data rights story → [Data rights](Data-Rights).

## Troubleshooting

- **I submitted the RSN but no banner appears** — make sure you're logged into RuneLite as the exact RSN you entered. If you switched characters, log in as the right one.
- **Banner timed out** — restart from step 3 on the dashboard. The same RSN works.
- **I rejected by accident** — restart from step 3.
