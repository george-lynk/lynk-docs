---
title: "Shopify: connection settings"
description: "Pausing new orders from Shopify, what happens to orders placed during the pause, and filling in the payment methods missing from older orders."
sidebar:
  order: 1
---

*This describes the new version of the app, coming soon.*

<span id="overview"></span>

In the new version, the Shopify settings are under **Connections** > **Shopify**, on the **Settings** tab. This page describes two of its cards:

- [Orders from Shopify](#inbound-orders): pausing and resuming new orders.
- [Missing payment methods](#payment-methods): filling in the payment method on older orders.

At the end of the page: [If something goes wrong](#if-something-goes-wrong).

For connecting the store and the webhooks, see [Shopify](/en/insights/channels/shopify/).

:::note[Account owner only]
Only the account owner can change these two cards. Team members can see them, but their controls are disabled and the line "Only the account owner can change this." is shown.
:::

<span id="inbound-orders"></span>

## Orders from Shopify

The **Receive new orders** switch sets whether Flows stores the new orders Shopify sends it.

- **On (default):** every order Shopify sends is stored in Flows and follows your flows, for example sending to Softone. Under the switch it says "Every order Shopify sends is stored in Flows and follows your flows."
- **Paused:** orders Shopify sends while paused are **not stored** in Flows and **not sent** to Softone. The card shows the **Paused** label and says "Paused: orders Shopify sends now are not stored."

If you have never changed the switch, it is on.

:::caution[Orders from the pause don't arrive later]
Shopify sends each new order once. When you turn the switch back on, Shopify does **not** send again the orders that arrived while it was paused. From then on only new orders are stored. See [What happens to orders placed during the pause](#paused-orders).
:::

### When to pause

Pausing stops **all** orders from Shopify, and the ones that arrive in that time do not come back by themselves. Pause only when you don't want Shopify orders stored in Flows at all for a while.

If you only want no documents created in Softone, **don't pause here**. Turn off the Shopify → Softone flow: orders are still stored in Flows and are not sent to Softone while the flow is off.

### Pausing orders

1. Under **Connections** > **Shopify**, open the **Settings** tab.
2. In the **Orders from Shopify** card, turn off **Receive new orders**.
3. Read the **Pause orders from Shopify?** dialog. It says:
   - "While paused, orders Shopify sends are not stored in Flows and not sent to Softone. Shopify does not send them again when you turn it back on."
   - "Orders already stored stay as they are. You can turn it back on at any time."
4. Press **Pause**. If you close the dialog without pressing **Pause**, the switch stays on.

You should see the message "Orders from Shopify are paused", with the line "Orders that arrive are not stored until you turn it back on.", and the **Paused** label on the card.

Pausing changes nothing in your Shopify store. Your customers order as usual and their orders show in Shopify.

### Resuming

Turn **Receive new orders** back on. The change is saved at once, with no confirmation, and you see the message "Orders from Shopify are coming in again", with the line "Every new order is stored from now on."

<span id="paused-orders"></span>

### What happens to orders placed during the pause

While the switch is paused:

- **New orders are not stored** in Flows and are not sent to Softone. They exist only in Shopify.
- **Changes to orders already in Flows are not recorded either.** If, for example, an order Flows had already stored is cancelled in Shopify, Flows does not learn about it while the pause lasts.
- Orders already in Flows stay as they were before the pause.

After you turn the switch back on:

- Shopify does not send the orders from the pause again. They do not appear in Flows by themselves.
- If Shopify later sends a **change** for an order from the pause (for example when you fulfil or edit it), Flows stores it at that moment and the order follows your flows, like a new order. If you reconnected the store in the meantime, it is stored as history and is not sent to Softone.

To bring the orders from the pause into your analytics, press **Import history (60 days)** in the **Order history** card on the same tab. The import reads the orders created in Shopify in the last 60 days and adds the ones that are missing, as history. The card says so: "History counts in the analytics only. It is never sent to Softone, sends no email and reserves no stock."

<span id="payment-methods"></span>

## Missing payment methods

Some Shopify orders, usually older ones, may have been stored in Flows without a payment method. The **Missing payment methods** card looks up the payment method of those orders in Shopify and fills it in in Flows.

- **It only reads from Shopify.** The card says so: "It only reads from Shopify: nothing in your store changes."
- **It only changes the payment method** of orders that don't have one. Their other details, and other orders, don't change.
- **You can run it again** safely, as often as you like. Orders already filled in don't change.

### Filling in payment methods

1. Under **Connections** > **Shopify**, open the **Settings** tab.
2. In the **Missing payment methods** card, press **Fill in payment methods**.

You should see the message "Filling in payment methods", with the line "It runs in the background. You'll see the progress here." You can carry on working and come back later. While it runs, the button is disabled and the card updates by itself.

### Reading the progress and the result

| What the card shows | What it means |
|---|---|
| No recent run | It hasn't run recently |
| Starting… | It has just started. Flows is counting the orders without a payment method |
| In progress: 12 of 40 | It is running. 40 orders without a payment method were found and 12 have been checked |
| Done: 38 of 40 filled in | It has finished. Of the 40 orders that had no payment method, 38 now have one |
| The run did not finish | Something interrupted it. Underneath it says "Check that Shopify is connected and try again." |

The second number is the orders that had no payment method when the run started. In **In progress**, the first number is how many have been checked so far. In **Done**, the first number is how many were filled in.

If no order is missing a payment method, the card says "Done: 0 of 0 filled in". There is nothing for you to do.

One run at a time goes for your account. If you ask for it while one is already going, for example from another window, you see "Already running" and no second run starts.

### Orders still without a payment method

When the run finishes and some orders were not filled in, the card says how many, for example "2 orders are still without one: Shopify has no payment method for them or did not answer. You can run it again."

Run it again later. If an order is still without one, most likely Shopify has no payment method for it.

## If something goes wrong

**The switch or the button is disabled and it says "Only the account owner can change this."**: you are a team member. Only the account owner can change these two cards.

**"Not saved"** when you change the switch: the change was not made. The message says "Try again in a moment. The setting stayed as it was." Look at what the switch shows and try again.

**Shopify orders are missing from Flows**: check whether the **Orders from Shopify** card shows **Paused**, and turn the switch on. Orders that arrived while it was paused do not come by themselves. See [What happens to orders placed during the pause](#paused-orders). If the switch is on, see [Orders aren't arriving](/en/insights/troubleshooting/orders-not-arriving/).

**An order was cancelled in Shopify during the pause and still shows as active in Flows**: changes from the pause are not recorded. Check the order in Shopify.

**"Could not start"**: the message says "Try again in a moment." Press **Fill in payment methods** again shortly.

**"The run did not finish"**: the run stopped before the end, for example because Shopify is not connected or needs to be connected again. Check the Shopify connection and press the button again. Orders already filled in stay filled in.

**The card says "No recent run" although you had started one**: the card does not keep the last run for ever, and a run that was interrupted does not carry on by itself. Press **Fill in payment methods** again. It is safe: orders already filled in don't change.

**Some orders are still without a payment method**: see [Orders still without a payment method](#orders-still-without-a-payment-method).
