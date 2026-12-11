---
title: "Couriers: ACS and BOX NOW"
description: "Connect your ACS or BOX NOW account to see delivery and cash on delivery on every e-shop order, and to have the Shopify order update itself."
sidebar:
  order: 5
---

*This describes the new version of the app, coming soon.*

<span id="overview"></span>

Connect your business's ACS or BOX NOW account to Flows. Once connected, Flows shows on every order of your e-shop:

- whether the parcel is on its way, in the locker, delivered to the customer or returned, and when;
- whether the recipient refused the parcel or it wasn't delivered, with the reason the courier gives;
- for cash on delivery: whether it was collected from the customer and paid out to you.

If you want, Flows also updates the order in Shopify: it marks it paid, tags it when delivered and writes the shipment's status. These are off until you switch them on. See [Courier automations in Shopify](/en/insights/connections/couriers-shopify/).

:::note[Your e-shop's orders only]
Tracking covers the orders of your e-shop (Shopify). Skroutz and Shopflix orders aren't tracked, even when they are also created in Shopify: the marketplace itself shows their delivery, and the marketplace pays your cash on delivery out to you.
:::

On this page:

- [What you need from ACS](#acs) and [from BOX NOW](#boxnow)
- [Connecting](#connect) and the [connection test](#test)
- [What Flows reads, and how often](#reads)
- [How a shipment is linked to its order](#linking) and [shipments without an order](#unlinked)
- [Notifications](#notifications) and the [alert for a late payout](#alerts)
- [Automations in Shopify](#shopify)
- [Disconnecting and connecting again](#disconnect)

## What you need from the courier

The courier gives these details to your business. Flows can't ask for them on your behalf.

<span id="acs"></span>

### ACS Courier

Ask ACS (your sales contact or the store that serves you) for access to its web services. It gives you five details:

| Field in Flows | What it is |
|---|---|
| **API key** | The key of the ACS web services (also called ACSApiKey) |
| **Company ID** and **Company password** | Your company's code at ACS, and its password |
| **User ID** and **User password** | The web services user ACS gave you, and its password |

Ask for the key to have rights on the read calls: shipment tracking (summary and details), cash-on-delivery payouts, pickup lists with their vouchers, and voucher lookup by reference key. Flows needs no call that creates or changes anything.

:::tip[If your ACS account has IP locking]
ACS then accepts calls only from specific addresses. Ask Lynk support for the Flows addresses and give them to ACS to add. Without that, the test fails with the same message as for a wrong API key.
:::

<span id="boxnow"></span>

### BOX NOW

Ask BOX NOW partner support for Partner API keys. It gives you:

| Field in Flows | What it is |
|---|---|
| **Client ID** and **Client secret** | The Partner API's sign-in details |
| **API address** | Which account the keys belong to: **Testing (stage)** or **Live (production)**. The keys of one don't work on the other |
| **Partner ID (optional)** | Only if your account manages more than one partner |

For your real shipments you need the keys of the live account. The testing account shows test parcels only.

### So that Flows finds the orders on its own

Two habits make the link between shipment and order automatic:

- **The order number on the voucher.** When you create the shipment, put the Shopify order number (for example `1042` or `#1042`) in BOX NOW's order number or in the ACS reference field. Most voucher apps already do.
- **The tracking number on the Shopify order.** When you fulfil the order in Shopify, enter the tracking number and the courier. The [shipment status on the Shopify order](/en/insights/connections/couriers-shopify/#shipment-status) needs this too.

<span id="connect"></span>

## Connecting

1. From the menu, open **Connections**. In the **Couriers** group choose **ACS** or **BOX NOW**.
2. Fill in the details the courier gave you. For BOX NOW, in **API address** choose **Testing (stage)** or **Live (production)**, as BOX NOW told you.
3. Press **Save**. You should see "saved", and that the keys are stored encrypted.
4. Press **Test connection**.

Good to know:

- **Only the account owner** sees and changes the connection details.
- Passwords and keys are stored encrypted and are never shown again. In the form each field only reads "saved".
- To change a detail, type the new one. Fields you leave empty keep the saved value.
- Each field takes up to 200 characters.
- You can have both couriers connected at the same time.

<span id="test"></span>

## Connection test

**Test connection** makes one read from the courier with your details, in the background, writing nothing. The result shows in a few seconds:

- **The connection works**: for ACS it says how many pickup lists it found on the last business day (zero is a success too); for BOX NOW that it accepted the details, and for which account.
- **The test failed**: the reason is underneath, with a **Reference** for support.

If you change details and press **Test connection** before saving, the test uses what you typed, without saving it.

| What it says | What to do |
|---|---|
| BOX NOW didn't accept the Client ID or the Client secret | Check them, and that they match the **API address**: testing keys with **Testing (stage)**, live keys with **Live (production)** |
| BOX NOW has disabled the account | Contact BOX NOW |
| ACS didn't accept the API key, or the account has IP locking and Flows isn't on the list | Check the **API key**. If it is right, ask ACS whether the account has IP locking (see [ACS](#acs)). ACS answers the same in both cases |
| ACS answered with an error | Check the company and user details, and ask ACS for the read rights in the [list above](#acs) |
| The courier didn't answer in time | Try again in a few minutes |
| Fill in and save every detail first | A required field is missing. Fill it in and press **Save** |
| Too many tests in a short time | Wait a few minutes: saves and tests are limited to ten per ten minutes |
| Secure storage isn't available right now | Nothing was saved. Try again later; if it persists, contact Lynk support |

**If the courier refuses the details later** (for example the password or the key changed), tracking stops and **Needs you** shows "ACS doesn't accept the connection details" (or BOX NOW). Enter the details again, press **Save** and then **Test connection**. Tracking carries on from where it stopped.

<span id="reads"></span>

## What Flows reads, and how often

Flows **only reads** from the courier. It never creates, prints or cancels vouchers or parcels, and never issues pickup lists. It writes to Shopify only if you switch on the [automations](#shopify).

From each shipment it keeps the tracking number, the status with its times, the checkpoints on the way, and the cash-on-delivery amounts. It **never keeps** the recipient's name, phone, email or address.

The couriers don't tell Flows when something changes, so Flows asks on its own, in the background:

| What | How often |
|---|---|
| BOX NOW: the open parcels and their cash on delivery | About every 2 hours |
| ACS: the status of each open shipment | About every 3 hours per shipment |
| ACS: new shipments from the pickup lists | Once a day, in the evening (after 21:00) |
| ACS: cash-on-delivery payouts | Once a day, in the morning (after 10:00), for the previous business day and today |
| The tracking numbers on Shopify orders | All the time, a few minutes after the change in Shopify |

So a change at the courier shows in Flows up to a few hours later, not at once.

- **The first time.** As soon as you connect, Flows reads the shipments of the last 60 days. For ACS this happens gradually, a few days at a time, so the full history can take some hours.
- **When it stops asking about a shipment.** When it reaches a final status (for example delivered or returned). If 60 days pass without a final status, it stops and the order reads "No update for 60 days: Flows stopped asking about it".
- **If the courier doesn't answer.** Flows retries on its own, less and less often. Nothing is lost.

<span id="orders"></span>

## On your orders

On every e-shop order with a shipment you see:

- the parcel's status: **Registered**, **On its way**, **In the locker**, **Delivered to customer**, **Delayed**, **Refused by recipient**, **Not delivered**, **Being returned**, **Returned**, **Lost**, **Pickup problem** or **Cancelled**. When the courier gives a reason, it shows next to it, for example "Not delivered: Not at home".
- for cash on delivery: **COD pending**, **Collected**, **Paid out**, **Not paid out yet** when the payout is late, or **Short paid** when the amount paid out differs from the expected one.

In the list's filters, **Shipment** and **Cash on delivery** show only the orders in one status, for example the ones returned or the ones not paid out to you yet.

When you open an order, the **Shipment** section shows the courier, the tracking number, the cash on delivery with its amount and when it was paid out, and every checkpoint with its time. If you have automations on, the **In Shopify** line shows what Flows did on the Shopify order.

:::note["Collected" at ACS]
BOX NOW itself reports when the customer paid. ACS doesn't report the collection separately: Flows shows **Collected** when the parcel of a cash-on-delivery order is delivered, and **Paid out** when the order appears in an ACS payout.
:::

<span id="linking"></span>

## How a shipment is linked to its order

Flows tries in this order:

1. **The order number the courier holds.** If the courier has your order number on the parcel (with or without `#`) and it matches exactly one e-shop order, they are linked.
2. **The tracking number on the Shopify order.** If the order's fulfilment in Shopify carries the tracking number, they are linked. Flows looks at the orders of the last 60 days.
3. **A suggestion you confirm.** For a cash-on-delivery shipment left without an order, Flows suggests up to three cash-on-delivery orders with exactly the same amount, placed up to 10 days before the shipment. It never links by amount on its own.

Only your e-shop's orders are linked, never Skroutz or Shopflix ones.

<span id="unlinked"></span>

### Shipments without an order

On the courier's page, the **Shipments without an order** section shows the ones waiting for you: the tracking number, its status, the cash on delivery and the **Possible order**, with the reason for the suggestion ("same order number", "same amount", "close date").

- Press **Confirm** for the right order. The shipment is linked and its other suggestions go away.
- Press **Not this one** to remove a suggestion.

When none is waiting, the section reads "No shipment is waiting". Anyone with the **Orders** permission sees the section.

A shipment without an order updates no order and marks none paid. If there is no suggestion, check that the Shopify order carries the right tracking number.

<span id="notifications"></span>

## Notifications

In **Settings** > **Notifications**, in the **Delivery and cash on delivery** group, you choose where you hear about:

- **Parcel not delivered**: refused, not delivered or being returned. It is urgent, so it arrives at once.
- **Cash on delivery not paid out**: collected but not paid out to you within the business days you set.
- **Shipments without an order**: waiting for you to confirm their order.

In the device notifications you can also hear, once a day, how many cash-on-delivery amounts were collected and how many were paid out to you.

Notifications carry order numbers and counts only, never amounts or a recipient's details. Everything that needs action also shows in **Needs you**; see [Courier troubleshooting](/en/insights/connections/couriers-troubleshooting/#attention).

<span id="alerts"></span>

## Alert for a late cash-on-delivery payout

On the courier's page, in the **Alert for a late payout** card, set in **Business days after collection** after how many business days you want an alert if a cash-on-delivery amount hasn't been paid out to you: from 1 to 30, 7 by default. Monday to Friday count. You set it separately for each courier.

When they pass, the order reads **Not paid out yet** and **Needs you** shows "1 cash-on-delivery amount wasn't paid out to you". Check the order and ask the courier. The alert goes away on its own when Flows reads the payout.

Choose a number a little above the payout cycle you agreed with the courier, so you aren't alerted about payouts whose turn simply hasn't come yet.

<span id="shopify"></span>

## Automations in Shopify

On the page of each connected courier, the **Automations in Shopify** card has three switches. All are **off until you switch them on**, and you set them separately for ACS and for BOX NOW:

| Switch | What it does on the Shopify order |
|---|---|
| **Mark paid in Shopify when the COD is collected** | Marks the order **Paid** when the courier confirms the cash on delivery: BOX NOW when the customer pays, ACS when it pays the money out to you. Only when the amount matches exactly |
| **Tag “lynk-delivered” when delivered** | Adds the `lynk-delivered` tag when the courier delivers |
| **Shipment status on the Shopify order** | Writes the shipment's current status on the order's fulfilment. Whatever is written can't be removed from Shopify, so it asks for a typed confirmation. At first it works in **Records only**: it shows what it would write, without writing |

ACS also has the switch **Paid already at delivery**, which changes when an order is marked paid.

All three share these rules:

- E-shop orders only, never Skroutz or Shopflix.
- Only what happens from the moment you switch one on, not older shipments. Under every switch that is on you see "On since" and the date.
- Only shipments [linked to an order](#linking).
- Only the account owner switches them on and off.

What exactly each one does, with the rules, the confirmations and the permission Shopify asks for: [Courier automations in Shopify](/en/insights/connections/couriers-shopify/).

<span id="disconnect"></span>

## Disconnecting and connecting again

On the courier's page, choose **Disconnect**. The page first shows what stops: delivery updates on your e-shop orders, and alerts for cash on delivery that wasn't paid out. To confirm, type `DISCONNECT` and press **Disconnect**.

On disconnect:

- the connection details are deleted at once and tracking stops;
- **all three Shopify automations switch off**, together with the **Paid already at delivery** choice and every confirmation you had given;
- the shipment history Flows already has stays on your orders, and whatever was already written to Shopify stays there;
- the **Business days after collection** you set stays.

**If you connect again**, even with the same details, the connection starts with every automation off and nothing confirmed. Switch on the ones you want again: they apply to whatever happens from that moment. This is on purpose, because the new details may belong to another courier account.

## See also

- [Courier automations in Shopify](/en/insights/connections/couriers-shopify/)
- [Courier troubleshooting](/en/insights/connections/couriers-troubleshooting/)
