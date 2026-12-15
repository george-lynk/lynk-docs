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
| See the queue and the Softone request and response (with buyer details hidden) | The account owner and team members with the **Orders** permission |
| Show the buyer details in the request | The owner and members with the **Orders** permission. Every reveal is recorded |
| Run **Check for final now** on an order | The owner and members with the **Orders** permission |
| Try again, remove, or send every pending order | **The account owner only**, signed in to the app |

A member with the **Orders** permission sees the queue, but the send, try again and remove buttons are disabled. Above the list, the note reads "You can see the queue. Sending, retrying and removing are for the account owner only, because they create or stop Softone documents."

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
| **Softone’s answer** · code … | The order reached Softone and Softone refused it. You see Softone's message and code, when there are any | No. Softone created no document | Fix what the message says and press **Try again** |
| **Stopped in Flows** · Never reached Softone | Flows stopped the send before it reached Softone, for example because a setting is missing or an item was not found | No. Nothing was sent | Fix the cause and press **Try again** |
| **Connection error** · It is not certain whether it reached Softone | The connection dropped or Softone did not answer in time. Flows does not know whether Softone managed to create the document | **Maybe.** You have to check | **Check in Softone first** whether the order has a document. Try again only if it has none |

:::caution[Connection error: check in Softone before you try again]
After a connection error, the document may already exist in Softone without Flows knowing. Open Softone and look the order up. **If it has a document, do not send it again.** The row itself says so ("Softone did not answer in time. Before you try again, check in Softone whether the document was created."), and so does the try-again confirmation ("Check in Softone first whether the order has a document. If it has, do not send it again.").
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

   Press **Try again**. When the row's main button is the fix, **Try again** is in the **⋯** menu. On an order that is being retried automatically, the button says **Try now**.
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

The **Send pending (12)** button, at the top right of the **Queue to Softone** section, queues every order of the channel that has no document in Softone and is not already waiting. The number on the button is how many there are. The tab also says, for example, "12 orders from Shopify since the Live start have no document and are not in the queue. “Send pending” first shows which and what will happen."

The button **sends nothing straight away**. It first opens a preview that shows which orders would be sent and what will happen.

**Only the account owner** can send in bulk. For a team member the button does not open the preview. The same goes when there is nothing to send. See [Why the button is unavailable](#send-unavailable).

<span id="send-unavailable"></span>

### Why the button is unavailable

When there are orders to send, the owner's button always opens the preview, even if the flow is off or Softone is not answering. In those cases the [Checks before sending](#checks-before-sending) say what is in the way.

The button is unavailable when you are a team member, or when there is nothing to send. Press it: one line with the reason appears under the list.

If Flows cannot count the pending orders, the button says **Send pending (—)** instead of a number. When the count is not known it never says "(0)".

The line gives one reason, the first one in the table's order that applies:

| The line says | When | What to do |
|---|---|---|
| "Only the account owner sends, retries or removes from the Softone queue." | You are a team member. You see it even when there are orders to send | Ask the account owner to send them |
| "You haven’t connected Softone" | Softone is not connected | Connect Softone and open the **Queue** tab again |
| "The flow is not switched on yet, so no order counts as pending. Switch it on first." | The channel's flow has never been switched on. Its switch says **Not switched on yet** | Switch the flow on with its switch. Orders count as pending from the Live start onwards |
| "We cannot tell right now how many orders are pending: the flow’s Live start is missing or cannot be read, or the count failed. Try again shortly." | The count is not known. The button says **Send pending (—)** | Try again shortly. If the line stays, check the channel's Live start |
| "There is no pending order since the Live start." | The count is known and it is zero. The button says **Send pending (0)** | Nothing. If you expected some, check the channel's Live start |

### What the preview shows

The **Send pending to Softone** sheet shows the channel and the time of the check under its title ("Shopify → Softone · checked at 10:42"). From top to bottom it shows:

- **The count.** "12 orders go into the queue" and, below, "Up to 12 new order documents will be created in company …. You issue the final documents yourself."
- **The split.** How many are consumers and how many are businesses, with the series for each, and how many had failed and are retried, for example "9 consumers (series 7020) · 3 businesses (series 7023) · 3 had failed and are retried".
- **The first orders.** The codes of the oldest ones, and how many more follow ("and 7 more").
- **From when.** The channel's Live start.
- **Checks before sending.** The safety checks.
- **Will not be sent.** The orders that stay out, by reason.

While it is being prepared, the sheet says "Checking which orders would be sent, the exclusions and the rules…". The preview only reads. However many times you open it, nothing changes and nothing is sent.

If the preview does not load, the sheet says **The check did not finish** and "Nothing was sent. Try again shortly." Close it and open it again.

### Only from the Live start

Under **From when**, the sheet says "Only from the Live start:" with its date and time. **Send pending** sends only orders from the channel's Live start onwards. Older orders are never sent from here, however many there are. The sheet says how many those are, for example "The 186 older ones are never sent from here. If you need one, send it on its own from its page."

This keeps the orders you entered by hand before you started with Flows from going to Softone a second time. If you need an older order, send it on its own from its page.

### Checks before sending

Each check has one of four results: **OK**, **Warning** (sending is allowed, but read the note), **Blocks sending** (nothing is sent until it is fixed) or **Info**.

| Check | What it says | Result |
|---|---|---|
| Live start | **No Live start is set** or **The Live start cannot be read**: "Without a start nothing is sent in bulk. Set it first." When the start exists, no row is shown | Blocks sending |
| Softone connection | **Softone Live connected**, with the company and when it last answered | OK |
| | **Softone Live is not answering**: "They go into the queue and are sent once it answers again, in order." | Warning |
| | **Softone is not connected** or **The Softone sign-in details cannot be read**: connect Softone (again). "Nothing is sent until then." | Blocks sending |
| Rules | **Rules complete**, with the series for consumers and businesses and the warehouse | OK |
| | **Rules incomplete**: "One setting in the Rules is missing or not valid. Nothing is sent until you fix it." When there are more, it says how many | Blocks sending |
| Payments | **Payment mappings**: which payment methods have no mapping and which orders had failed because of it. "They fail again unless you fix it first." | Warning |
| Items | **Items**: "None had failed for an item not found in Softone." | OK |
| | **Items**: which orders have an item not found in Softone. "They fail again unless you fix it first." | Warning |
| AADE | **AADE**: how many invoices are checked at AADE before sending. "If the details do not match, they wait for you." | Info |
| Duplicates | **No duplicate documents**: "Before each send Flows checks again whether the order got a document meanwhile. If so, it is skipped." | OK, always |
| The flow | **The Shopify → Softone flow is on**: "They go out at once, in order, after the ones already waiting." | OK |
| | **Sending is paused**: an unpaid subscription, or a pause by the Flows team. The orders go into the queue and leave when the pause ends | Warning |
| | **The Shopify → Softone flow is off**: "Switch it on first. Nothing is sent while it is off." | Blocks sending |

Where there is a fix inside Flows, the check has a button that takes you there: **Map** on payments, **See the items** on items and **Fix** on the others.

**When a check blocks sending**, the count says "orders are waiting, but cannot be sent yet" and the bottom of the sheet says "Nothing can be sent. Fix the check that blocks sending first." No confirmation field is shown. Fix the problem and open **Send pending** again.

### When Softone is down or sending is paused

**Send pending** stays available in both cases. The matching check shows a **Warning**, not a block:

- **Softone Live is not answering:** the orders go into the queue and are sent, in order, as soon as Softone answers again.
- **Sending is paused:** with an unpaid subscription it says "The subscription is unpaid. They go into the queue and leave once it is paid." With a pause by the Flows team it says "The Flows team paused it for now. They go into the queue and leave once sending starts again."

In both cases no document is created until the orders are actually sent. If you don't want orders left waiting, close the sheet and send them later.

### Will not be sent

The **Will not be sent** section counts the channel's orders that have no document but stay out of the bulk send. Each order counts under one reason only. Reasons with zero orders are not listed one by one; at the end it says, for example, "And 2 reasons with no orders."

| Reason | What it says next to it | How to send it, if you need it |
|---|---|---|
| **Before the Live start** | never sent in bulk | One by one, from the order's page |
| **Excluded by you** | stay out until you bring them back | Bring the order back from its page |
| **Removed from the queue** | you send them one by one, when you choose | One by one, from the order's page |
| **Waiting for a manual send** | you chose to send them by hand | One by one, from the order's page |
| **Waiting for an AADE decision** | the invoice details were not verified | Open the order and decide |
| **Without a verified Shopify signature** | waiting for a check | Check the order in Shopify and send it from its page |
| **Already in the queue** | not added twice | Nothing |
| **Another reason** | history, test orders, cancelled ones or buyers the channel does not send | Open the order to see the reason |

**See** next to a reason opens its orders.

The count to be sent plus the orders that **will not be sent** is every order of the channel without a document. If an order you expected is missing, you will find it under one of these reasons.

### Sending

1. On the **Queue** tab, press **Send pending (…)**.
2. Check the count, the Softone company, the series and the date under **From when**.
3. Read the **Checks before sending**. Fix anything marked **Warning** if you don't want those orders to fail again.
4. Look at **Will not be sent**, so you know which orders stay out.
5. :::caution[Creates documents in bulk]
   This step creates one order document in Softone for every order in the preview, in the company the sheet names and in the environment the button names (Live or Demo). Flows cannot delete them. If anything is not right, press **Cancel**.
   :::

   In the **To confirm, type 12** field, type the number the sheet shows. Below it says "The number is how many documents will be created." If you type another number, it says "The number does not match. Type 12."
6. Press **Send 12 to Live**. The button is enabled only when the number you typed is right. When the active environment is Demo, the button says **Send 12 to Demo**.

The orders go into the queue, after the ones already waiting. The message says "12 queued" and "They go out in order. Any that fail show here."

If some orders changed at the moment of sending (for example you excluded them in another window), the message says how many were not queued and why, for example "2 changed meanwhile and were not queued: 1 already with a document, 1 excluded." If none was queued, it says "None was queued".

### If the count changed

While the sheet is open, a new order can arrive or one of the waiting ones can be sent. When you press the button, Flows counts again. If the count differs from the number you typed:

- **nothing is sent**;
- the sheet stays open and says "The count changed to 13 while this was open. Nothing was sent. Check again and type 13.";
- you check the preview again, type the new number and press the button again.

That way you always confirm exactly how many documents will be created.

### Limit of 2,000 orders per send

One send queues up to **2,000** orders. If there are more pending, the sheet has no confirmation field and says, for example:

"There are 2,431, more than 2,000 per send. Nothing was sent. Send them in parts from Orders."

Next to it is the link **Open the orders**, which opens the channel's orders without a document on the **Orders** page. Send them in parts from there. Once 2,000 or fewer are left, **Send pending** works again.

### When there is nothing to send

If no order is left to send, the sheet has no confirmation field and says "There is no pending order since the Live start." The **Will not be sent** section shows why the orders without a document stay out.

<span id="viewer"></span>

## Softone request and response

For each order, Flows keeps the last request it sent to Softone and the response it got. You look at them to understand why a send failed, or to show them to your Softone partner.

You open it from two places:

- on the **Queue** tab, from the **⋯** menu of a failed order, with **Softone request and response**;
- on the order's page, under **Technical details**, on the **Softone request and response** row, with **View**. The row says "last send: …" or "last attempt: error".

It needs the **Orders** permission. Without it the sheet says **You have no access here**.

The sheet has these tabs:

| Tab | What it shows |
|---|---|
| **Request** | What Flows sent to Softone for the order, and when ("What Flows sent, …") |
| **Response** | What Softone answered. **Created** or **Updated**, with the document id; or **Error**: "Softone created no document. There is no half-made document to clean up." If no response was kept, it says **No response** |
| **Customer (VAT lookup)** | Business orders only: looking the customer up in Softone by VAT number (ΑΦΜ), with the result **Found** or **Not found** |
| **Customer (created)** | Only when Flows created a new customer in Softone for the order |

Two cases with no request:

- **Nothing was sent to Softone**: "The last send stopped in Flows before it reached Softone. There is no request or response."
- **No stored request**: "No Softone request or response was kept for this order."

### Buyer details are hidden

The request to Softone holds the buyer's name, address, phone and email, because the document needs them. In the sheet they are **hidden from the start**. The sheet says "Buyer details are hidden. Every reveal is written to the activity history. Connection keys are never stored."

| Detail | How it looks |
|---|---|
| Name | `M*** P.` |
| Address | `•••• 12` |
| Postcode | `10•••` |
| Phone | `69•• ••• •78` |
| Email | `m***@example.gr` |
| The buyer's notes and any other field with buyer data | `•••` |
| Softone's error text | `•••`, because Softone may repeat buyer details in it |

Item codes, series, quantities, prices, VAT and amounts show as they are, because those are what you need to find a mistake.

**Softone's error text is hidden until you show the details.** The **Response** tab shows that there was an error, but you read the exact text with **Show buyer details**. The cause in plain words is always on the order's row in the **Queue**.

**A business's VAT number (ΑΦΜ) is shown.** You need it to check the customer lookup in Softone. A consumer's VAT number is hidden.

**Connection keys are never shown.** In their place the sheet says "•••• not stored". Flows does not keep them with the request, and they do not appear even when you show the buyer details.

### Showing the buyer details

If you need the real details to solve a problem, press **Show buyer details**.

- The button exists only for people with the **Orders** permission. Without it no button is shown and the sheet says "Buyer details are hidden. Connection keys are never stored."
- You have to be signed in to the app. If your account needs two-step sign-in and you have not set it up, it says "Set up two-step sign-in on your account first. The details stay hidden."
- **Every reveal is written to the account's activity history**, with your name and the order. The sheet confirms it: "Buyer details are shown. The activity history now says you viewed them for …".
- If the reveal cannot be recorded, the details are not shown: "They were not shown. The reveal could not be written to the activity history, so the details stay hidden. Try again shortly."
- **Hide buyer details**, or closing the sheet, hides them again.
- **Copy** always copies the text with the details hidden, even after you have shown them: "Buyer details stay hidden in the copy too." So you can send it to support or to your Softone partner without personal data.

### What Flows keeps and for how long

- **The last attempt only.** The sheet says "We keep only the last request and response of each order." Each new send of the order replaces the previous request and response. There is no history of earlier attempts.
- **The plan is to keep them for 90 days.** The sheet gives no time limit, because the clean-up is not active yet.

:::note[The clean-up after 90 days is not active yet]
The automatic clean-up of requests and responses older than 90 days **has not been switched on yet**. Until it is, stored requests and responses stay beyond 90 days. This page will be updated when it is switched on. From then on, for an order older than 90 days the sheet will say **No stored request**. The document in Softone and the order in Flows are not affected.
:::

## Checking for the final document

When an order has an order document in Softone and is waiting for its final document (receipt or invoice), Flows looks for it by itself at regular intervals. With **Check for final now**, on the order's page, you look for it at once, without waiting for the next automatic check.

The check only reads from Softone. **It issues no document and changes none.** That is why a team member with the **Orders** permission can run it too.

1. Open the order from the **Orders** page.
2. Press **Check for final now**. The button says "Checking Softone…" while the check runs, usually a few seconds.
3. Read the result on the line below the actions.

| Result | What it says | What to do |
|---|---|---|
| Found | "Final document … found. MARK …. Flows saved it." If no ΜΑΡΚ has been given yet: "Flows saved it. It has no MARK yet." The document card, the timeline and the order's stage update. What follows (for example delivering the PDF) happens as in the automatic check. You see the same if the order already had a final document | Nothing |
| Not yet | "There is no final document yet for …. Once you issue it in Softone, Flows finds it by itself; next check at …." Softone was read completely and has no final document for the order. The time is the **next automatic check**; if the automatic check does not follow the order, no time is given | Issue the final document in Softone. Flows finds it by itself at the next check, or press the button again |
| Error | "The check did not run." and the cause, usually "Softone did not answer, or its answer could not be read whole." or "A setting for this channel’s final documents is missing or no longer holds." Then "Nothing changed. Press again shortly." | Press again shortly. If it names a setting, check the channel's final document settings. The automatic check carries on as usual |

If you press the button twice, one check runs.

Two rarer error messages do not say "Nothing changed":

- "The check did not run. Softone says the order document … no longer exists. The final document’s delivery was marked as failed." The order document was deleted in Softone. Check it in Softone before you send the order again.
- "The check was cut short. It stopped before it finished. See the order’s status below and press again if needed." See first whether the order got a final document and, if not, press again.

### When the check does not run

Flows refuses the check, without asking Softone, and says "The check did not start." with the cause:

| The message says | Why | What to do |
|---|---|---|
| "Document delivery is paused for maintenance. Try again when it is over." | The Flows team has paused looking for and delivering final documents for now. While the pause lasts, the automatic check does not run either | Try again when the pause is over. The automatic checks start again by themselves |
| "The order is on hold because the signature it arrived with was not verified. Until it is checked, no final document is looked up for it." | The order arrived without a verified signature and is held for a check. Flows delivers no documents for such orders | Check the order in its channel first |
| "The order has no Softone document yet." | There is no order document whose final document could be looked for | Send the order to Softone first |
| "A setting for this channel’s final documents is missing or no longer holds." | Document delivery is off for the channel, or its settings cannot be read | Check the channel's final document settings |
| "It needs the “Orders” permission." | You do not have the permission | Ask the account owner for it |

## If something goes wrong

**"The queue did not load"**: only the list cannot be shown. Sending to Softone carries on in the background and the page retries by itself. If the message stays, refresh the page.

**"You cannot see the Softone queue"**: the queue shows orders with buyer details and needs the **Orders** permission. Ask the account owner for it.

**The Remove, Try again and Send pending buttons do not work**: you are a team member. Only the account owner can do these, because they create or stop Softone documents.

**The Send pending button does not open the preview, or says "(—)"**: press it and read the line that appears under the list. Every reason and its fix is in [Why the button is unavailable](#send-unavailable).

**An order is not in the Send pending count**: look at the **Will not be sent** section of the preview. The order is under one of the reasons: before the Live start, excluded, removed from the queue, waiting for a manual send, waiting for an AADE decision, without a verified signature, already in the queue, or another reason.

**The same order fails again with the same message**: the cause was not fixed. Trying again sends the order as it is now; it does not change the settings. Fix what the line says first.

**The payment method has no mapping** (usually **Softone’s answer** about the payment field): the order has a payment method you have not mapped to a Softone payment method. Press the mapping button on the row, map it, then press **Try again**. The **Payment mappings** check in **Send pending** warns you about these orders before you send them.

**An item was not found in Softone** (**Stopped in Flows**): the order's SKU is not on any Softone item. Add the SKU to the Softone item, or pick the item by hand, then press **Try again**. Nothing was sent to Softone, so there is nothing to clean up.

**The VAT number check at AADE failed** (**Stopped in Flows**): the AADE service did not answer when Flows was checking an invoice's details. Nothing was sent to Softone and Flows tries again by itself. If the order is waiting for your own AADE decision, open it and decide. Such orders count under **Waiting for an AADE decision** and are not sent in bulk.

**A connection error, and you don't know whether a document was created**: look the order up in Softone. If it has a document, **do not send it again**, and remove it from the queue. If it has none, press **Try again**.

**"Not confirmed for …"**: Flows got no answer for your action (remove or try again), so it does not know whether it went through. Look at the list before you try again: if the order changed state, the action went through.

**Orders stay Waiting and do not move**: see whether the tab says **Softone is not answering.** or **Sending is paused.** In both cases the orders are sent by themselves once the cause is resolved. Also look at the **Across all channels** line: there may simply be many orders from other channels ahead of them.

**You removed an order by mistake**: open the order and send it from its page. It will not come back by itself.

**"Set up two-step sign-in on your account first. Nothing was sent."**: your account needs two-step sign-in for the bulk send. Set it up and open **Send pending** again.

**"Sending the pending orders was not confirmed"**: Flows got no answer, so it does not know whether the orders were queued. Look at the list before you try again. No order is queued twice.

**"There are …, more than 2,000 per send."**: nothing was sent. See [Limit of 2,000 orders per send](#limit-of-2000-orders-per-send).

**"The count changed to … while this was open."**: nothing was sent. Check the preview again and type the new number. See [If the count changed](#if-the-count-changed).

**The request or the response shows "•••" where you need a value**: it is a buyer detail, or Softone's error text. Press **Show buyer details**. The reveal is written to the activity history.

**Check for final now says "There is no final document yet for …", but you issued it**: check that the final document was issued in a series you have set as a final document series for the channel. Then press the button again.

For Softone's error messages, see also [Softone sending errors](/en/insights/troubleshooting/softone-document-errors/).
