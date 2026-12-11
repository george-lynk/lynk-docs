---
title: "Courier automations in Shopify"
description: "Exactly what Flows does on the Shopify order when ACS or BOX NOW confirms a collection or a delivery: paid, the delivered tag and the shipment status."
sidebar:
  order: 6
---

*This describes the new version of the app, coming soon.*

<span id="overview"></span>

Once you have [connected ACS or BOX NOW](/en/insights/connections/couriers/), Flows can update the order in Shopify for you. There are three automations, in the **Automations in Shopify** card on each courier's page:

1. [**Mark paid in Shopify when the COD is collected**](#mark-paid)
2. [**Tag “lynk-delivered” when delivered**](#delivered-tag)
3. [**Shipment status on the Shopify order**](#shipment-status)

All are off until you switch them on, and you set them separately for each courier.

<span id="common"></span>

## What all three share

- **E-shop orders only.** Never Skroutz or Shopflix orders, not even when they were also created in Shopify.
- **Only from the moment you switch one on.** Whatever was delivered or collected before doesn't change. Under every switch that is on you see "On since" and the date.
- **Only shipments linked to an order.** See [how a shipment is linked](/en/insights/connections/couriers/#linking).
- **Once.** Each mark, tag or status is written at most once, however many times Flows asks the courier.
- **At the courier's pace.** Flows learns of changes [every few hours](/en/insights/connections/couriers/#reads), so the Shopify order is updated with the same delay.
- **Flows reads first.** Before every change it reads the order in Shopify. If what it would write is already there, it writes nothing.
- **When in doubt, it doesn't write.** It shows you on the order and, where action is needed, in **Needs you**.
- **If Shopify doesn't answer**, Flows retries on its own after 15 minutes, 1 hour and 6 hours. If the fourth attempt fails too, it stops and alerts you.

You see what happened on each order by opening it: in the **Shipment** section, the **In Shopify** line lists each action with its result ("done", "not done", "failed", "in progress") and, when it wasn't done, the reason.

<span id="mark-paid"></span>

## Mark paid in Shopify when the COD is collected

When the courier confirms the cash on delivery, Flows marks the order **Paid** in Shopify.

:::caution[A "Paid" mark can't be undone]
Shopify doesn't let an order that was marked paid become unpaid again. So Flows marks it only when everything matches, to the cent. In every other case it leaves the order as it is and tells you.
:::

### When it is marked

The order must:

- have cash on delivery as its payment method in Shopify;
- still be unpaid;
- have a balance in euro, **exactly** equal to the courier's amount.

When the courier "confirms" differs:

| Courier | When | Which amount is compared with the order's balance |
|---|---|---|
| BOX NOW | When BOX NOW reports that the customer paid for the parcel | The cash-on-delivery amount BOX NOW holds for the parcel |
| ACS (default) | When the shipment appears in an ACS cash-on-delivery payout to you | The amount ACS paid out for the shipment (cash and card together). It must also equal the order's total |
| ACS, with **Paid already at delivery** on | When ACS delivers the parcel | The order's total |

<span id="mark-paid-acs"></span>

### ACS: why it waits for the payout

ACS doesn't report separately that it collected from the customer. The only sure sign that the money exists, and how much it is, is the ACS payout to you. So, by default:

- a delivery alone marks nothing; the order stays "payment pending" in Shopify until the payout, that is for some days;
- the payout must carry a payment date on or after the day you switched the automation on;
- if the payout never comes, the order isn't marked, and you see it as [cash on delivery that wasn't paid out](/en/insights/connections/couriers/#alerts).

<span id="paid-at-delivery"></span>

### ACS: "Paid already at delivery"

This switch exists only for ACS, under the previous one. It isn't another automation: it only changes **when** the order is marked, and applies while **Mark paid in Shopify when the COD is collected** is on too.

- **Off (default):** the order is marked when ACS pays the cash on delivery out to you.
- **On:** it is marked at delivery, before the money reaches you. It applies to deliveries from the moment of the choice onwards.

:::danger[The risk of this choice]
With the switch on, the order becomes "Paid" without you having seen the money. If ACS pays out another amount, or nothing at all, **the order stays paid in Shopify** and the difference shows only in Flows (**Short paid** or **Not paid out yet**). Switch it on only if your accounts reconcile the payouts another way.
:::

To switch it on, Flows asks for a typed confirmation: in the **Paid before the payout?** dialog type `ENABLE` in Latin letters and press **Switch on**. To go back to the payout, just switch it off; no confirmation is asked.

<span id="amounts"></span>

### The amount rules

- **Exactly equal.** Amounts are compared to the cent, with no tolerance. A difference of one cent means the order isn't marked.
- **Euro only.** The couriers' amounts are in euro. If the order's balance in Shopify isn't in euro, it isn't marked.
- **No amount, no mark.** If the courier gives no amount, or the payout doesn't state what was paid, Flows doesn't guess.
- **A "not done" is final.** Flows doesn't retry an order it left for an amount reason, even if a further payout arrives later. You check it and, if it is right, mark it paid yourself in Shopify.

<span id="mark-paid-results"></span>

### What "unknown amount" and "mismatch" mean

| What the order shows under **In Shopify** | What it means | What to do |
|---|---|---|
| Paid · not done: the courier gave no cash-on-delivery amount | **Unknown amount.** Flows has no amount to compare: the courier gave none, the ACS payout doesn't state what was paid, or the order's total isn't known | Look up the amount on the courier's payout statement. If it matches the order, mark it paid in Shopify |
| Paid · not done: the courier’s amount differs from the balance | **Mismatch.** The courier collected or paid out another amount than what is owed in Shopify | Compare the two amounts. Usual causes: the order changed after shipping (a refund, changed items, a part payment), the voucher was written with another amount, or the payout was partial. Correct the order or claim the difference from the courier, and mark it paid yourself once they agree |
| Paid · not done: the order’s balance isn’t in euro | Shopify gave the balance in another currency, or with none | Check the order and mark it yourself |
| Paid · not done: it was already paid | Someone, or another app, had already marked it | Nothing |
| Paid · not done: not cash on delivery | The order's payment method in Shopify isn't cash on delivery | Nothing; if it really was cash on delivery, mark it yourself |

The first three also show in **Needs you**. Every reason is in [Courier troubleshooting](/en/insights/connections/couriers-troubleshooting/#shopify-paid).

<span id="delivered-tag"></span>

## Tag “lynk-delivered” when delivered

When the courier delivers the parcel to the customer (for BOX NOW, when the customer collects it from the locker), Flows adds the `lynk-delivered` tag to the Shopify order.

- It is a **tag**, not Shopify's "Delivered" status. For the status there is the [third automation](#shipment-status).
- If the order already has the tag, nothing changes.
- Flows never removes the tag and never touches the order's other tags or notes.
- Switching it on takes a simple confirmation (**Tag delivered orders?**); no new Shopify permission is needed.

The tag is useful for filters and saved views on your Shopify orders, or as a trigger for your own workflows in Shopify. You can have it together with the shipment status, or on its own.

<span id="shipment-status"></span>

## Shipment status on the Shopify order

Flows writes each shipment's **current** status on the order's fulfilment in Shopify. You see it on the order, and the customer on their order status page.

:::caution[Whatever is written can't be removed]
Shopify doesn't let a written shipment status be deleted, neither by Flows nor by you. So this automation starts in **Records only**, asks for a typed confirmation and follows the strict rules below.
:::

<span id="statuses"></span>

### Which statuses the customer sees

| Status in Flows | What is written in Shopify |
|---|---|
| **On its way** | In transit |
| **Delayed** | Delayed |
| **Not delivered**, **Refused by recipient** | Attempted delivery |
| **In the locker** | Ready for pickup |
| **Delivered to customer** | Delivered |
| **Being returned**, **Returned**, **Lost** | Failure (delivery failed) |
| **Registered**, **Pickup problem**, **Cancelled**, **No update** | Nothing |

- Only the status and the time the courier gave are written. **Never** a message, an address or the recipient's details, nor the reason it wasn't delivered.
- Shopify shows each status in its own words and in your store's language.
- Flows doesn't write "Out for delivery", nor the label and carrier-pickup statuses.
- Bear in mind that the customer sees the unwelcome statuses too: "Attempted delivery" when they refused or weren't in, "Failure" when the parcel is on its way back.

:::note[Shopify's notifications to the customer]
Whether Shopify emails or texts the customer when such a status is written is **still being verified** and will be added here. Until then, see which shipping notifications are on in your store, in Shopify under **Settings** > **Notifications**.
:::

<span id="rules"></span>

### The writing rules

- **Never older than 72 hours.** If more than 72 hours have passed since the time the courier gave the status, it isn't written, whatever caused the delay (the permission was missing, the fulfilment was missing, there was a pause). The parcel's next status is written as usual.
- **Never anything from before you switched it on**, or before you confirmed the writing.
- **Never twice.** Before writing, Flows reads what the fulfilment already has, from any app. If the same status is there, it doesn't write ("already there"). It does the same when it retries after an error.
- **Never backwards.** If Shopify already has a later status, the earlier one isn't written ("not needed"). After "Delivered" or "Failure" nothing more is written for that fulfilment.
- **The current status only.** Flows doesn't write the whole route history, only where the parcel is now.
- **Several parcels on one fulfilment.** "Delivered" or "Failure" is written when every parcel of the fulfilment is there ("waiting for the order's other parcels").
- **If the status time can't be read**, or is in the future, it isn't written.

:::note[If another app already writes the status]
If you have a courier app in Shopify that updates the status itself, Flows sees it and doesn't repeat it. The preview then says "Another app already writes the status on some orders". If it does so for all of them, leave the switch off: if two apps write the same status at the very same moment, Flows can't prevent it.
:::

<span id="no-fulfilment"></span>

### When the order has no fulfilment yet

The status is written on the order's fulfilment in Shopify, and only on the one that **carries the parcel's tracking number**. **Flows never creates a fulfilment**: that changes the order and is your step, or the step of the app you create vouchers with.

| What Flows finds | What it does |
|---|---|
| No fulfilment ("the order has no fulfilment in Shopify") | Waits and looks again |
| A fulfilment with no tracking number, or with another one ("no fulfilment carries this tracking number") | Waits and looks again. It never writes on a fulfilment that doesn't carry the number |
| The same number on two fulfilments ("the tracking number is on two fulfilments") | Waits; it doesn't guess which one is right |
| A cancelled fulfilment | Ignores it |

It looks again after 1 hour, 3 hours and 12 hours, and then once a day, for up to 14 days from the courier's status. Then it stops and the status stays "not written". In the preview these count as "waiting for a fulfilment in Shopify".

Mind the combination with the 72 hours: if the tracking number reaches the fulfilment late, the status that was waiting may have aged by then and won't be written. **For the automation to work well, fulfil the order in Shopify with the tracking number on the day the parcel leaves.**

If you cancel a fulfilment and create a new one with the same tracking number, Flows notices and writes the current status on the new one, as long as it isn't older than 72 hours.

<span id="modes"></span>

### "Records only" and "Writes to Shopify"

Next to the switch, a label says what the automation does right now:

| Label | What it means |
|---|---|
| **Records only** | Flows records what it would write and **writes nothing** to Shopify. It asks for no new permission |
| **Writes to Shopify** | Flows writes the status on the order |
| **Paused** | The feature is paused by Flows: for now it records nothing and writes nothing |
| **Missing** | The automation writes, but the store hasn't given the [permission](#permission) yet. Nothing is written until you grant it |

The automation starts for everyone in **Records only**. When writing becomes available is set by Flows, not by your switch. Recording is useful on its own: in the [preview](#preview) you see, with your real orders, exactly what would be written, how many are waiting for a fulfilment and whether another app already writes the status.

**A confirmation given for recording doesn't cover writing.** When Flows makes writing available, your switch keeps only recording. The courier's page then shows the line "Flows can now write the status to Shopify" with the **Confirm writing** button. Writing starts only when you press it and type the word again, and only for whatever happens from that moment: nothing from the recording period is written afterwards.

<span id="confirm"></span>

### The typed confirmation

1. On the courier's page, in the **Automations in Shopify** card, switch on **Shipment status on the Shopify order**.
2. Read the **Shipment status in Shopify?** dialog. It lists which statuses the customer will see, that whatever is written can't be removed, the 72-hour rule and, in bold, what happens now: recording only, or writing that starts at once.
3. Type `ENABLE` in Latin letters and press **Switch on**.

You should see "Saved" and, under the switch, "On since" with today's date.

- The word is checked by the Flows server. With another word, or with a Greek keyboard, nothing changes.
- The confirmation holds for a short time and for the settings as they were when you opened the dialog. If something changes in the meantime, you see "The settings changed in the meantime…"; try again.
- **Switching off asks for no confirmation** and applies at once. Whatever was already written to Shopify stays. If you switch it on again, you confirm from the start.

<span id="permission"></span>

### The permission Shopify asks for

To write a shipment status, Flows needs one more Shopify permission from your store, writing fulfilments (`write_fulfillments`). In Flows it shows as **Shipment status**: "Needed to show the shipment status on the Shopify order".

- **It is asked only when writing.** While the automation is off or in **Records only**, Flows doesn't ask for it and doesn't show it as missing. The other two automations don't need it.
- **How to grant it.** When it is missing, the line under the switch reads "The store hasn’t given Shopify’s permission for the shipment status" with the **Grant permission** button. It takes you to Shopify's approval screen and, once you approve, back to Flows. The same button is in **Connections** > **Shopify**, in the connection's permissions.
- **If the store is connected with your own Shopify app**, first add the `write_fulfillments` permission to the app, in the Shopify admin, and then press **Grant permission**.
- **Until you grant it** nothing is written. The statuses wait ("waiting for the permission") and **Needs you** shows an alert. The ones that age past 72 hours in the meantime won't be written.
- If you cancel the approval in Shopify, nothing changes and the Shopify connection keeps working.

<span id="preview"></span>

### The preview

Under the switches, while the automation is on or already has entries, a table shows the 10 most recent entries: **Order**, **Status**, **Result** and **When**. Its title changes: **What it would write to Shopify** when recording, **What it wrote to Shopify** when writing. Above it, a line of counts, for example "12 would be written · 3 were already there · 2 waiting for a fulfilment in Shopify".

| Result | What it means |
|---|---|
| would be written | When recording: this status would be written to Shopify |
| written | It was written on the Shopify order |
| already there | Another app had already written it |
| not needed | Shopify already has a later status |
| not written | It wasn't written and won't be, with the reason next to it |
| permission missing | It is waiting for the [permission](#permission) |
| failed | Shopify didn't answer or didn't accept it; Flows tries up to four times in all |

The table never shows tracking numbers or customer details. Every reason is explained in [Courier troubleshooting](/en/insights/connections/couriers-troubleshooting/#shopify-status).

You see the same history, for one order, by opening it: **Shipment** > **In Shopify** > "Shipment status:" with the status and the result.

<span id="reset"></span>

## What happens if you disconnect the courier

Disconnecting switches all three automations off, puts **Paid already at delivery** back to the default and clears every confirmation. If you connect the courier again, you start with everything off: you switch them on and confirm them from the start, and they apply to whatever happens from then. Whatever was already written to Shopify stays. See [Disconnecting and connecting again](/en/insights/connections/couriers/#disconnect).

The **Shipment status** permission itself belongs to the Shopify connection, not the courier's, so it doesn't change when a courier is disconnected.

## See also

- [Couriers: ACS and BOX NOW](/en/insights/connections/couriers/)
- [Courier troubleshooting](/en/insights/connections/couriers-troubleshooting/)
