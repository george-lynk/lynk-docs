---
title: "Shopify: connection settings"
description: "Pausing new orders from Shopify, and filling in the payment methods missing from older orders."
sidebar:
  order: 1
---

*This describes the new version of the app, coming soon.*

<span id="overview"></span>

In the new version, the Shopify settings are under **Connections** > **Shopify**, on the **Settings** tab. This page describes two of its cards:

- [Orders from Shopify](#inbound-orders): pausing and resuming new orders.
- [Missing payment methods](#payment-methods): filling in the payment method on older orders.

For connecting the store and the webhooks, see [Shopify](/en/insights/channels/shopify/).

:::note[Account owner only]
Only the account owner can change these two cards. Team members can see them, but their controls are disabled and the line "Only the account owner can change this." is shown.
:::

<span id="inbound-orders"></span>

## Orders from Shopify

The **Receive new orders** switch sets whether Flows stores the new orders Shopify sends it.

- **On (default):** every order Shopify sends is stored in Flows and follows your flows, for example sending to Softone.
- **Paused:** orders Shopify sends while paused are **not stored** in Flows and **not sent** to Softone. The card shows the **Paused** label.

:::caution[Orders from the pause don't arrive later]
Shopify sends each order once. When you turn the switch back on, the orders that arrived while it was paused are **not** sent again. From then on only new orders are stored.
:::

### Pausing orders

1. Under **Connections** > **Shopify**, open the **Settings** tab.
2. In the **Orders from Shopify** card, turn off **Receive new orders**.
3. In the **Pause orders from Shopify?** dialog, read what pausing means and press **Pause**.

You should see the message "Orders from Shopify are paused" and the **Paused** label on the card.

Orders already in Flows stay as they are. Pausing changes nothing in your Shopify store.

### Resuming

Turn **Receive new orders** back on. The change is saved at once, with no confirmation, and you see the message "Orders from Shopify are coming in again". Every new order is stored from that moment on.

<span id="payment-methods"></span>

## Missing payment methods

Some older Shopify orders may have been stored in Flows without a payment method. The **Missing payment methods** card looks up the payment method of those orders in Shopify and fills it in in Flows.

- **It only reads from Shopify.** Nothing in your store changes.
- **It only changes the payment method** of orders that don't have one. Other orders don't change.
- **You can run it again** safely, as often as you like. Orders already filled in don't change.

### Filling in payment methods

1. Under **Connections** > **Shopify**, open the **Settings** tab.
2. In the **Missing payment methods** card, press **Fill in payment methods**.

It runs in the background. You can carry on working and come back later. The card shows the progress:

| What the card shows | What it means |
|---|---|
| No recent run | It hasn't run recently |
| In progress: 12 of 40 | It is running; 12 of the 40 orders have been checked |
| Done: 38 of 40 filled in | It has finished; 38 orders now have a payment method |
| The run did not finish | Something interrupted it. Check that Shopify is connected and try again |

If you press the button while a run is already going, you see "Already running" and no second run starts.

### Orders still without a payment method

At the end, the card may say that some orders are still without one. This happens when Shopify has no payment method for the order, or when it didn't answer at that moment. Run it again later. If an order is still without one, most likely Shopify has no payment method for it.
