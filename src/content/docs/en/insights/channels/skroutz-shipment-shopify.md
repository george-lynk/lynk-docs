---
title: "Skroutz tracking number and voucher in Shopify"
description: "How the courier, tracking number and voucher link of a Skroutz order reach the order Flows created in Shopify, and what never changes."
sidebar:
  order: 6
---

*This describes the new version of the app, coming soon.*

<span id="overview"></span>

When Skroutz assigns a courier to an order, it gives three details for the parcel: the courier, the tracking number (or numbers) and a link to the voucher (PDF). Flows uses them in two places:

- **In Flows**, in the order's **Shipment** section. This always applies. See [The order](/en/insights/orders/order-detail/#shipment).
- **On the Shopify order**, when Flows has created the Skroutz order in your store through [order relay](/en/insights/channels/order-relay/). The tracking number goes on the order's fulfilment and the voucher link on its note. This page describes that.

None of the three is sent to Softone. The document is the same, with or without a tracking number.

:::note[Switched on by Flows]
Updating the tracking number and adding the voucher line in Shopify are switched on by Flows, for all stores together. There is no switch in the app and nothing for you to set up. Until they are switched on, only the section [When the parcel leaves](#dispatch) applies.
:::

On this page:

- [Which orders it covers](#which)
- [When the parcel leaves](#dispatch)
- [The tracking number on the fulfilment](#tracking)
- [The voucher link on the note](#voucher-note)
- [What Flows never does](#never)
- [Shopflix](#shopflix)
- [If something goes wrong](#troubleshooting)

<span id="which"></span>

## Which orders it covers

- **Only Skroutz orders that Flows itself created in Shopify.** An order that you or another app created in Shopify is not changed.
- **Shopify only.** No tracking number or voucher is written to OpenCart.
- **Not cancelled orders.**
- **Not Shopflix orders.** See [Shopflix](#shopflix).

For your own e-shop's orders, which you send with ACS or BOX NOW, see [Courier automations in Shopify](/en/insights/connections/couriers-shopify/). That is a different feature, with its own switches.

<span id="dispatch"></span>

## When the parcel leaves

When Skroutz marks the order as dispatched, Flows fulfils the order in Shopify and puts the courier and the tracking number Skroutz gave on the fulfilment.

- If the order is already fulfilled in Shopify, Flows doesn't create a second fulfilment.
- Flows doesn't ask Shopify to send the customer a shipping notification.

<span id="tracking"></span>

## The tracking number on the fulfilment

The tracking number often arrives or changes after the order has already been fulfilled in Shopify. For example, you fulfilled it before Skroutz gave a number, or Skroutz changed the courier. Flows then sets or corrects the courier and the number on the fulfilment that already exists.

This happens when Skroutz reports that the order was dispatched or delivered, with these rules:

- **What Skroutz gave last applies.** An older update that arrives late doesn't bring an old number back.
- **Every number.** If the parcel has more than one tracking number, all of them are written.
- **Your own number is never replaced.** Flows changes a fulfilment only when it has no number, or only numbers Flows itself wrote. If the fulfilment has a number that you or another app added, it stays as it is. The same goes for a number added before the feature was switched on.
- **One fulfilment.** If the order has two or more active fulfilments, Flows doesn't guess which is the right one and changes none. Cancelled fulfilments don't count.
- **It doesn't create a fulfilment.** If the order has no fulfilment, nothing is written here. The fulfilment is created only [when the parcel leaves](#dispatch).
- **The same details aren't written twice.** If the fulfilment already has the same number and the same courier, nothing changes. "ACS" and "ACS Courier" count as the same courier.
- **Returns change nothing.** A return's updates don't touch the number of the parcel that went out to the customer.
- **No notification to the customer.** Flows doesn't ask Shopify to send a notification when the number changes.

<span id="voucher-note"></span>

## The voucher link on the note

Flows adds one line with the voucher link to the Shopify order's note:

```text
Voucher: https://www.skroutz.gr/…
```

This way, whoever prepares the orders from Shopify opens the voucher from there.

:::caution[Opening the voucher marks the order ready]
When you open the voucher, Skroutz marks the order as **ready for dispatch**. This is true wherever you open it from: the note in Shopify, Flows or Skroutz. Open it only when the order really is ready to go. Flows never opens the voucher on its own.
:::

The rules for the line:

- **Your own text isn't changed.** The line is added at the end of the note.
- **Once for each link.** If you delete the line, Flows doesn't write it again.
- **If the link is already in the note**, for example because you pasted it yourself, it isn't written a second time.
- **If Skroutz gives a new link**, Flows replaces only its own line. If you had deleted it, Flows adds it again with the new link.
- **A line of your own stays as it is**, even if it starts with the word "Voucher:". Flows treats as its own only the line that has a Skroutz voucher link.
- **Skroutz links only.** Only a link that leads to a Skroutz address is written.
- **When the voucher arrives before the order is created in Shopify**, the line is written right after the order is created.
- **Shopify's limit.** An order's note holds up to 5,000 characters. If the line would take it over the limit, the line isn't written.

<span id="never"></span>

## What Flows never does

- It doesn't open or download the voucher.
- It doesn't remove a tracking number or a voucher line that has already been written to Shopify.
- It doesn't change a tracking number it didn't write.
- It doesn't follow these parcels' delivery with the courier. For the parcel's progress, use the tracking number or Skroutz.
- It doesn't send the courier, the tracking number or the voucher to Softone.

<span id="shopflix"></span>

## Shopflix

Shopflix doesn't give Flows a tracking number or a voucher today, only the courier's name. So:

- a Shopflix order shows no tracking number or voucher in the **Shipment** section;
- Flows writes no tracking number or voucher link to its order in Shopify.

<span id="troubleshooting"></span>

## If something goes wrong

Start in Flows: open the order and look at the **Shipment** section. If the section isn't there, Skroutz hasn't given a tracking number or a voucher yet, so there is nothing to write to Shopify.

**The fulfilment in Shopify has no tracking number**

| Likely cause | What to do |
|---|---|
| Skroutz hasn't reported yet that the order was dispatched | Wait. The number is written with the dispatch update |
| The order has no fulfilment in Shopify | Flows fulfils it when Skroutz marks it as dispatched. If you want the number earlier, copy it from **Tracking number** with **Copy** |
| The order has two or more fulfilments | Add the number yourself to the right fulfilment, in Shopify |
| Flows didn't create the order in Shopify | Flows doesn't change it. Add the number yourself |

**The tracking number in Shopify differs from the one at Skroutz**

The fulfilment has a number Flows didn't write, and Flows doesn't replace it. If the Skroutz one is right, copy it from the **Shipment** section and correct the fulfilment in Shopify.

**The order's note has no "Voucher:" line**

| Likely cause | What to do |
|---|---|
| You deleted the line | It isn't written again for the same link. Open the voucher from Flows, with **Open voucher (PDF)** |
| The order was cancelled | Nothing; no line is written on a cancelled order |
| The note is almost full (5,000 characters) | Delete text you don't need. You can always open the voucher from Flows |
| The **Shipment** section shows no **Voucher** | Skroutz hasn't given a link yet, or the link doesn't lead to a Skroutz address. Open the voucher from Skroutz |

**Shopify didn't answer**

For the voucher line, Flows tries again on its own, and reads the note first so that it never writes the line twice. The tracking number is written with the order's next update from Skroutz. If the Shopify connection needs a new approval, connect Shopify again.

## See also

- [The order](/en/insights/orders/order-detail/#shipment): the **Shipment** section in Flows.
- [Order relay](/en/insights/channels/order-relay/): how marketplace orders are created in Shopify.
- [Courier automations in Shopify](/en/insights/connections/couriers-shopify/): ACS and BOX NOW on your own e-shop's orders.
