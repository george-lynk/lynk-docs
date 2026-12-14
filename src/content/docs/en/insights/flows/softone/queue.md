---
title: "The queue to Softone"
description: "See which orders are waiting, sending or failed on their way to Softone, retry or remove one, send every pending order after a preview, and read Softone's request and response."
sidebar:
  order: 1
---

*This describes the new version of the app, coming soon.*

<span id="queue"></span>

Every order that has to become an order document in Softone goes into a **queue** first. Flows sends them one at a time, in the order they arrived, so your Softone is not overloaded. The queue is shared by all your channels.

- What was sent leaves the queue and shows on the **Activity** tab.
- What failed stays in the queue, with its cause and its fix, until you send it again or remove it.

On this page:

- [Where the queue is](#where-the-queue-is)
- [The states of an order](#the-states-of-an-order)
- [When an order fails](#when-an-order-fails)
- [Trying again](#trying-again) and [removing from the queue](#removing-from-the-queue)
- [Send pending](#send-pending)
- [Softone request and response](#softone-request-and-response)
- [Checking for the final document](#checking-for-the-final-document)
- [If something goes wrong](#if-something-goes-wrong)

## Where the queue is

The queue is the **Queue** tab on every flow to Softone: Shopify → Softone, Skroutz → Softone and Shopflix → Softone. It sits between the **Activity** and **Rules** tabs. The number next to the tab's name shows how many of the channel's orders are waiting.

Each **Queue** tab shows only its own channel's orders. The list updates by itself, with no page refresh.

### Who can see and who can change the queue

| Action | Who |
|---|---|
| See the queue, the **Send pending** preview and the Softone request and response (with buyer details hidden) | The account owner and team members with the **Orders** permission |
| Show the buyer details in the request | The owner and members with the **Orders** permission. Every reveal is recorded |
| Run the final document check on an order | The owner and members with the **Orders** permission |
| Try again, remove, or send every pending order | **The account owner only**, signed in to the app |

A member with the **Orders** permission sees the queue, but the send, try again and remove buttons are disabled. The note reads "You can see the queue. Sending, retrying and removing are for the account owner only, because they create or stop Softone documents."

Without the **Orders** permission the tab shows **You cannot see the Softone queue**. Ask the account owner for the permission.

## The states of an order

The list shows the order being sent first, then the ones waiting, then the ones that failed. The **Status filter** (**All**, **Waiting**, **Sending**, **Failed**) shows one state at a time. Each option also shows its count.

| State | What it means | What you can do |
|---|---|---|
| **Sending now** | Flows is sending the order to Softone right now | Wait. It cannot be removed while sending |
| **Waiting · position 2** | The order is waiting for its turn. The position counts all channels | **Remove**, if you don't want it sent |
| **Failed · retrying** | The last attempt failed. Flows tries again by itself, at the time the row shows ("next automatically at …") | **Try now**, if you don't want to wait, or remove it |
| **Failed** | The automatic attempts are over ("no more automatic tries") | Fix the cause and press **Try again**, or remove it |

Each row also shows:

- the order code and its kind: **Consumer · receipt** or **Business · invoice**;
- when it was queued ("queued 3 min ago"). If a person queued or retried it from the new version, the row also says who. Automatic sends show no name;
- for failed orders, the attempt ("attempt 2 of 3").

The **Failed** filter shows both the orders being retried and the ones that have stopped. Failed orders also show on the **Exceptions** tab, grouped by cause.

<span id="sending-now"></span>

### Sending now

The order marked **Sending now** is at Softone at this moment. It usually takes a few seconds. When it finishes, it either leaves the list (it was sent, and shows in **Activity**) or shows what failed.

While it is sending, it cannot be removed or sent again: the row says **Cannot be removed while sending**. That way a send is never interrupted halfway and a second document is never created.

<span id="all-channels"></span>

### Across all channels

Above the list, the **Across all channels:** line shows how many orders are waiting in total and roughly how long until they have all been sent, for example "Across all channels: 6 waiting · about 30 s".

There is one sending order for the whole account. So:

- an order's position counts every order that is waiting, not only those of the channel you are looking at;
- a Skroutz order can be at position 4 while the Skroutz **Queue** tab shows only that one order, because three orders from other channels are ahead of it.

The time is an estimate. If sending is paused, the line says "paused" instead of a time.

### When Softone is not answering or sending is paused

| What you see | What it means | What to do |
|---|---|---|
| **Softone is not answering.** | Flows gets no answer from your Softone. The waiting orders are sent as soon as it answers again, in order | Nothing in Flows. No order is lost. If it lasts, check with your Softone partner that Softone is running |
| **Sending is paused.** (unpaid subscription) | Sending to Softone stopped because the subscription is unpaid. Orders keep arriving and wait in the queue | Pay the subscription. The orders go out automatically, in order. Nothing is deleted |
| **Sending is paused.** (by the Flows team) | The Flows team paused sending to Softone for now, for example for maintenance | Nothing. The orders go out automatically once sending starts again |

## When an order fails

Every failed order shows a line that says **where** the send stopped, and below it what you need to fix. There are three kinds of line. Read which one you have first, because it changes what you should do.

| The line says | What happened | Is there a document in Softone? | What to do |
|---|---|---|---|
| **Softone’s answer** · code … | The order reached Softone and Softone refused it. You see Softone's code and message | No. Softone created no document | Fix what the message says and press **Try again** |
| **Stopped in Flows** · Never reached Softone | Flows stopped the send before it reached Softone, for example because a setting is missing or an item was not found | No. Nothing was sent | Fix the cause and press **Try again** |
| **Connection error** · It is not certain whether it reached Softone | The connection dropped or Softone did not answer in time. Flows does not know whether Softone managed to create the document | **Maybe.** You have to check | **Check in Softone first** whether the order has a document. Try again only if it has none |

:::caution[Connection error: check in Softone before you try again]
After a connection error, the document may already exist in Softone without Flows knowing. Open Softone and look the order up. **If it has a document, do not send it again.** The try-again confirmation reminds you.
:::

### Common causes and their fix

Below the line, Flows says in plain words what to do. When the fix is made inside Flows, the row's main button takes you there (for example to the payment mapping).

| Cause | Fix |
|---|---|
| Softone did not accept the VAT number (ΑΦΜ) | Fix the VAT number on the Softone customer or on the order |
| No customer is set | Set the customer in the **Rules** |
| An item was not found in Softone | Add the SKU to the Softone item, or pick the item by hand |
| No series is set | Set the series in the **Rules** |
| The VAT has no mapping | Map the VAT in the **Rules** |
| No warehouse is set | Set the warehouse in the **Rules** |
| The payment method has no mapping | Map the payment method to a Softone payment method |
| The shipping method has no mapping | Map the shipping method in the **Rules** |
| Softone does not accept the sign-in | Connect Softone again |
| The Softone licence does not allow Flows to connect | Ask your Softone partner to add the Web Service Connector |
| Softone did not answer in time | Before you try again, check in Softone whether the document was created |

After the fix, press **Try again** on the order's row. Fixing a setting does not by itself resend the orders that have already stopped.

### How many times Flows tries

- **Up to 3 attempts** for each order.
- **Up to 6 attempts** when the failure is a connection error, because those errors usually clear by themselves.

The row shows where you are ("attempt 2 of 3") and when the next automatic try is. When the attempts run out, the order becomes **Failed** and says "no more automatic tries". From then on it stays in the queue until you send it again or remove it.

## Trying again

**Only the account owner** can try again.

1. On the **Queue** tab, find the failed order. The **Failed** filter helps.
2. Read the failure line and fix the cause first. If you don't, the order fails again with the same message.
3. :::caution[Creates a document in Softone]
   This step creates one order document in Softone, in the company and the series the confirmation names. Flows cannot delete it. If the line says **Connection error**, check in Softone first that the order does not already have a document.
   :::

   Press **Try again**. When the row's main button is the fix (for example **Map the payment**), **Try again** is in the **⋯** menu. On an order that is being retried automatically, the button says **Try now**.
4. Read the **Try again for …** dialog. It says:
   - which Softone company the order goes to (**Real company** or **Test company**);
   - that **one** order document will be created, and in which series (consumers or businesses); or, if the order already has a document in Softone, that the same document will be updated and no second one is created;
   - if the last try had a connection error, the reminder to check in Softone first.
5. Press **Try again**.

The order goes back into the queue. The message says "… is back in the queue" with its position. It is sent in its turn and the attempts start counting again. If it fails again, you will see it in the queue again.

Flows refuses to try again, and changes nothing, in these cases:

| Message | What to do |
|---|---|
| "It is being sent right now. Wait for it to finish and see the result here." | Wait for the send to finish |
| "It has already been sent to Softone. It needs no new try." | Nothing. The order has a document |
| "You excluded it from sending. Bring it back from its page first." | Open the order, bring it back and try again |
| "It already has a final document in Softone, so its document no longer changes." | If it needs a correction, make it in Softone |
| "Its document is in another Softone environment (Demo or Live) than the active one." | The document cannot be changed from the active environment |
| "It is no longer in the queue. The list was refreshed." | Nothing. Someone else sent or removed it meanwhile |

If you press the button twice, the order is queued once.

## Removing from the queue

Remove an order when you **don't want it sent** to Softone, for example because you already entered it by hand. **Only the account owner** can remove.

1. On the row of a waiting order, press **Remove**. On a failed order, open the **⋯** menu and choose **Remove from the queue**.
2. Read the **Remove … from the queue?** dialog and press **Remove**.

What removing means:

- The order **will not be sent**. The message says "… removed from the queue".
- **It never comes back into the queue automatically, not even with "Send pending".** In the bulk send preview it counts under **Removed from the queue**.
- No document is created or deleted in Softone. Removing only changes what Flows will send.
- The order being sent at that moment cannot be removed.

If you change your mind, send the order whenever you want **from its page**. Only a send that a person asks for, for that one order, brings it back.

:::note[Remove or exclude?]
Removing takes the order out of the queue and out of every automatic or bulk send, but you can still send it freely from its page. An order you have **excluded** is not sent at all until you bring it back.
:::

## Send pending

The **Send pending (12)** button, at the top right of the **Queue to Softone** section, queues every order of the channel that has no document in Softone and is not already waiting. The number on the button is how many there are. The tab also says, for example, "12 orders from Shopify since the Live start have no document and are not in the queue."

The button **sends nothing straight away**. It first opens a preview that shows which orders would be sent and what will happen. **Only the account owner** can send in bulk. Members with the **Orders** permission see the preview, without the confirmation field.

The button is disabled when there is no pending order since the Live start.

### What the preview shows

The **Send pending to Softone** sheet shows, from top to bottom:

- **The count.** How many orders go into the queue and up to how many new order documents will be created, in which Softone company and in which environment. You issue the final documents yourself, as always.
- **The split.** How many are consumers and how many are businesses, with the series for each, and how many had failed before and will be retried.
- **The first orders.** The codes of the five oldest, and how many more follow.
- **From when.** The channel's Live start date.
- **Checks before sending.** The safety checks.
- **Will not be sent.** The orders that stay out, by reason.

The preview only reads. However many times you open it, nothing changes and nothing is sent.

### Only from the Live start

**Send pending** sends only orders **from the channel's Live start date (and time)** onwards. Older orders are never sent from here, however many there are. The preview says how many those are.

This keeps the orders you entered by hand before you started with Flows from going to Softone a second time. If you need an older order, send it on its own from its page.

### Checks before sending

Each check has one of four results: **OK**, **Warning** (sending is allowed, but read the note), **Blocks sending** (nothing is sent until it is fixed) or **Info**.

| Check | OK | Warning | Blocks sending |
|---|---|---|---|
| Start date | The channel has a Live start | | No Live start is set, or it cannot be read |
| Softone connection | Softone is connected, with the company and the environment shown | Softone is not answering now. The orders go into the queue and are sent once it answers | Softone is not connected, or the connection details cannot be read |
| Rules | There is a series for consumers, a series for businesses and a warehouse | | Something required is missing from the **Rules**. The check names the first missing thing |
| Payment mappings | | A payment method has no mapping. The check lists the orders that fail again unless you fix it first | |
| Items | | Orders that failed because an item was not found in Softone. They fail again unless you fix the item | |
| AADE | | | Info only: how many invoices will be checked at AADE before they are sent |
| No duplicate documents | Always. Before each send Flows checks again whether the order got a document meanwhile. If so, it is skipped | | |
| The flow | The channel's flow is on | Sending is paused. The orders go into the queue and leave when the pause ends | The channel's flow is off |

Where there is a fix inside Flows, the check has a button that takes you there, for example **Map** or **Fix**.

**When a check blocks sending**, the sheet says "Nothing can be sent. Fix the check that blocks sending first." and shows no confirmation field. Fix the problem and open **Send pending** again.

### When Softone is down or sending is paused

**Send pending** stays available in both cases. The matching check shows a **Warning**, not a block:

- **Softone is not answering:** the orders go into the queue and are sent, in order, as soon as Softone answers again.
- **Sending is paused** (an unpaid subscription, or a pause by the Flows team): the orders go into the queue and wait. They go out automatically when sending starts again.

In both cases no document is created until the orders are actually sent. If you don't want orders left waiting, close the sheet and send them later.

### Will not be sent

The **Will not be sent** section counts the channel's orders that have no document but stay out of the bulk send. Each order counts under one reason only. Reasons with zero orders are shown together on one line.

| Reason | Why it stays out | How to send it, if you need it |
|---|---|---|
| **Before the Live start** | Never sent in bulk | One by one, from the order's page |
| **Excluded by you** | Stay out until you bring them back | Bring the order back from its page |
| **Removed from the queue** | You removed them from the queue. A bulk send does not bring them back | One by one, from the order's page |
| **Waiting for a manual send** | You chose to send them yourself | One by one, from the order's page |
| **Waiting for an AADE decision** | The invoice details were not verified and the order is waiting for your decision | Open the order and decide |
| **Without a verified Shopify signature** | The order came from Shopify without a verified signature and is waiting for a check | Check the order in Shopify and send it from its page |
| **Already in the queue** | Already waiting or sending. They are not added twice | Nothing |
| **Another reason** | Orders Flows does not send to Softone: cancelled or returned, test, duplicate, orders from the history imported at connection, or a customer type the channel's **Rules** leave out | Open the order to see the reason |

**View** next to each reason opens its orders.

The count to be sent plus the orders that **will not be sent** is every order of the channel without a document. If an order you expected is missing, you will find it under one of these reasons.

### Sending

1. On the **Queue** tab, press **Send pending (…)**.
2. Check the count, the Softone company and environment, the series and the date under **From when**.
3. Read the **Checks before sending**. Fix anything marked **Warning** if you don't want those orders to fail again.
4. Look at **Will not be sent**, so you know which orders stay out.
5. :::caution[Creates documents in bulk]
   This step creates one order document in Softone for every order in the preview, in the company and the environment the sheet names. Flows cannot delete them. If anything is not right, press **Cancel**.
   :::

   In the **To confirm, type …** field, type the number the sheet shows. The number is how many documents will be created.
6. Press **Send … to Live**. The button is enabled only when the number you typed is right.

The orders go into the queue, after the ones already waiting, and are sent in order. The message says how many were queued. Any that fail show on the **Queue** tab, with their cause.

If some orders changed at the moment of sending (for example you excluded them in another window), the message has a second line saying how many were not queued and why.

### If the count changed

While the sheet is open, a new order can arrive or one of the waiting ones can be sent. When you press the button, Flows counts again. If the count differs from the number you typed:

- **nothing is sent**;
- the sheet stays open and says "The count changed to … while this was open. Nothing was sent. Check again and type …";
- you check the preview again, type the new number and press the button again.

That way you always confirm exactly how many documents will be created.

### Limit of 2,000 orders per send

One send queues up to **2,000** orders. If there are more pending, nothing is sent and Flows asks you to send them in parts. Send them in smaller groups from the **Orders** page, by selecting orders, and open **Send pending** again once fewer than 2,000 are left.

## Softone request and response

For each order, Flows keeps the last request it sent to Softone and the response it got. You look at them to understand why a send failed, or to show them to your Softone partner.

You open it from two places:

- on the **Queue** tab, from the **⋯** menu of a failed order, with **Softone request and response**;
- on the order's page, in the **Technical details** section, with **View**.

The sheet has these tabs:

| Tab | What it shows |
|---|---|
| **Request** | What Flows sent to Softone for the order |
| **Response** | What Softone answered: the document it created, or the error. When Softone answers with an error it creates no document, so there is no half-made document to clean up |
| **Customer (VAT lookup)** | Business orders only: looking the customer up, or creating it, in Softone by VAT number (ΑΦΜ) |

If the send **stopped in Flows**, the sheet says **Nothing was sent to Softone**, with the cause. There is no request or response to see, because nothing left for Softone.

### Buyer details are hidden

The request to Softone holds the buyer's name, address, phone and email, because the document needs them. In the sheet they are **hidden from the start**:

| Detail | How it looks |
|---|---|
| Name | `M*** P.` |
| Address | `•••• 12` |
| Postcode | `10•••` |
| Phone | `69•• ••• •78` |
| Email | `m***@example.gr` |
| The buyer's notes and any other field with buyer data | `•••` |

Item codes, series, quantities, prices, VAT and amounts show as they are, because those are what you need to find a mistake.

**A business's VAT number (ΑΦΜ) is shown.** You need it to check the customer lookup in Softone. A consumer's VAT number is hidden.

**Connection keys are never shown.** In their place the sheet says "•••• not stored". Flows does not keep them with the request, and they do not appear even when you show the buyer details.

### Showing the buyer details

If you need the real details to solve a problem, press **Show buyer details**.

- You need the **Orders** permission and to be signed in to the app.
- **Every reveal is written to the account's activity history**: who saw the details, when and for which order. The account owner can review it.
- If the reveal cannot be recorded, the details are not shown. Try again shortly.
- **Hide buyer details**, or closing the sheet, hides them again.
- **Copy** always copies the text with the details hidden, even after you have shown them. So you can send it to support or to your Softone partner without personal data.

### What Flows keeps and for how long

- **The last attempt only.** Each new send of the order replaces the previous request and response. There is no history of earlier attempts.
- **For 90 days, by design.** The sheet says "We keep each order’s last request and response for 90 days."

:::note[The clean-up after 90 days is not active yet]
The automatic clean-up of requests and responses older than 90 days **has not been switched on yet**. Until it is, stored requests and responses stay beyond 90 days. This page will be updated when it is switched on. From then on, for an order older than 90 days the sheet will have no request or response to show. The document in Softone and the order in Flows are not affected.
:::

## Checking for the final document

When an order has an order document in Softone and is waiting for its final document (receipt or invoice), Flows looks for it by itself at regular intervals. With **Check for the final document now**, on the order's page, you look for it at once, without waiting for the next automatic check.

The check only reads from Softone. **It issues no document and changes none.** That is why a team member with the **Orders** permission can run it too.

1. Open the order from the **Orders** page.
2. Press **Check for the final document now**. The button says "Checking Softone…" while the check runs, usually a few seconds.
3. Read the result below the button.

| Result | What it means | What to do |
|---|---|---|
| **Final document found** | The final document was found in Softone and linked to the order. You see its number and its ΜΑΡΚ, when it has one. The document card, the timeline and the order's stage update. What follows (for example delivering the PDF) happens as in the automatic check | Nothing |
| **There is no final document yet** | Softone was read completely and has no final document for the order. The message gives the time of the **next automatic check** | Issue the final document in Softone. Flows finds it by itself at the next check, or press the button again |
| **The check did not run** | Softone did not answer or the search was not completed, so Flows cannot tell whether a final document exists. **Nothing changed** on the order | Press again shortly. The automatic check carries on as usual |

If you press the button twice, one check runs.

### When the check does not run

Flows refuses the check, without asking Softone, in these cases:

| Case | Why | What to do |
|---|---|---|
| **Document delivery is paused** | The Flows team has paused looking for and delivering final documents for now, for example for maintenance. While the pause lasts, the automatic check does not run either | Try again when the pause is over. The automatic checks start again by themselves |
| **The order is not verified** | The order came from Shopify without a verified signature and is held for a check. Flows delivers no documents for such orders | Check the order in Shopify first |
| The order has no document in Softone yet | There is no order document whose final document could be looked for | Send the order to Softone first |
| The order already has a final document | There is nothing to look for. Flows shows you the final document it has | Nothing |
| Document delivery is off for the channel, or its settings cannot be read | The check follows the channel's settings | Check the channel's final document settings |

## If something goes wrong

**"The queue did not load"**: only the list cannot be shown. Sending to Softone carries on in the background and the page retries by itself. If the message stays, refresh the page.

**"You cannot see the Softone queue"**: the queue shows orders with buyer details and needs the **Orders** permission. Ask the account owner for it.

**The Remove, Try again and Send pending buttons are disabled**: you are a team member. Only the account owner can do these, because they create or stop Softone documents.

**The Send pending button is disabled for the owner**: there is no pending order since the Live start. If you expected some, check the channel's Live start date.

**An order is not in the Send pending count**: look at the **Will not be sent** section of the preview. The order is under one of the reasons: before the Live start, excluded, removed from the queue, waiting for a manual send, waiting for an AADE decision, without a verified signature, already in the queue, or another reason.

**The same order fails again with the same message**: the cause was not fixed. Trying again sends the order as it is now; it does not change the settings. Fix what the line says first.

**The payment method has no mapping** (usually **Softone’s answer** about the payment field): the order has a payment method you have not mapped to a Softone payment method. Press the mapping button on the row, map it, then press **Try again**. The **Payment mappings** check in **Send pending** warns you about these orders before you send them.

**An item was not found in Softone** (**Stopped in Flows**): the order's SKU is not on any Softone item. Add the SKU to the Softone item, or pick the item by hand, then press **Try again**. Nothing was sent to Softone, so there is nothing to clean up.

**The VAT number check at AADE failed** (**Stopped in Flows**): the AADE service did not answer when Flows was checking an invoice's details. Nothing was sent to Softone and Flows tries again by itself. If the order is waiting for your own AADE decision, open it and decide. Such orders count under **Waiting for an AADE decision** and are not sent in bulk.

**A connection error, and you don't know whether a document was created**: look the order up in Softone. If it has a document, **do not send it again**, and remove it from the queue. If it has none, press **Try again**.

**"Not confirmed for …"**: Flows got no answer for your action (remove or try again), so it does not know whether it went through. Look at the list before you try again: if the order changed state, the action went through.

**Orders stay Waiting and do not move**: see whether the tab says **Softone is not answering.** or **Sending is paused.** In both cases the orders are sent by themselves once the cause is resolved. Also look at the **Across all channels** line: there may simply be many orders from other channels ahead of them.

**You removed an order by mistake**: open the order and send it from its page. It will not come back by itself.

**"The count changed to … while this was open."**: nothing was sent. Check the preview again and type the new number. See [If the count changed](#if-the-count-changed).

**The request shows "•••" where you need a value**: it is a buyer detail. Press **Show buyer details**. The reveal is written to the activity history.

**The final document check says "There is no final document yet", but you issued it**: check that the final document was issued in a series you have set as a final document series for the channel. Then press the button again.

For Softone's error messages, see also [Softone sending errors](/en/insights/troubleshooting/softone-document-errors/).
