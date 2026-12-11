---
title: "Courier troubleshooting"
description: "Every alert and every reason Flows can show for ACS, BOX NOW and their automations in Shopify: what it means and what to do."
sidebar:
  order: 7
---

*This describes the new version of the app, coming soon.*

<span id="overview"></span>

Here is every message Flows can show for the [couriers](/en/insights/connections/couriers/) and [their automations in Shopify](/en/insights/connections/couriers-shopify/), in the app's exact words, with the cause and the fix.

- [Alerts in "Needs you"](#attention)
- [The connection test failed](#test)
- [The order shows no shipment](#no-shipment)
- [In Shopify: "Paid" and the tag](#shopify-paid)
- [In Shopify: shipment status](#shopify-status)
- [Messages when you switch something on](#switch-messages)

<span id="attention"></span>

## Alerts in "Needs you"

All of them cover e-shop orders only and carry counts and order numbers only. They go away on their own once the cause is fixed.

| What it says | What it means | What to do |
|---|---|---|
| "1 parcel wasn't delivered" | In the last 30 days a parcel was refused, not delivered, is being returned, was returned, was lost or wasn't collected by the courier. If it was cash on delivery, it is a lost sale plus shipping both ways | Press **See the orders**. The order shows the courier's reason (for example "Not at home"). Contact the customer or the courier |
| "1 cash-on-delivery amount wasn't paid out to you" | It was collected from the customer more business days ago than [you set](/en/insights/connections/couriers/#alerts), and the courier hasn't paid it out to you | Check the order and ask the courier. If the payout was made and Flows doesn't see it, check that the shipment is linked to the right order |
| "ACS doesn't accept the connection details" (or BOX NOW) | The courier refused the details and tracking stopped. For ACS, after three refusals an hour apart | In **Connections**, enter the details again, press **Save** and **Test connection**. See [The connection test failed](#test) |
| "1 shipment is waiting for its order" | Flows found a possible order for a shipment but isn't sure | Press **Confirm the shipments** and, under [Shipments without an order](/en/insights/connections/couriers/#unlinked), **Confirm** or **Not this one** |
| "1 order wasn’t updated in Shopify from the courier" | An automation left the order: the cash-on-delivery amount differs, isn't known or isn't in euro; or the action failed for good; or the shipment status is waiting for Shopify's permission | Press **See the orders** and open the order. **Shipment** > **In Shopify** gives the reason; find it in the tables for ["Paid" and the tag](#shopify-paid) or the [shipment status](#shopify-status) |
| "ACS doesn't know 1 tracking number" | Flows asked ACS for two weeks and the shipment was never found, so it stopped asking. Usually the tracking number on the order is wrong, or belongs to another courier | Check the tracking number on the Shopify order and correct it. If ACS later lists the number in a pickup list, Flows starts again on its own |
| "ACS doesn't know 1 tracking number that has no order" | The same, for a shipment that was never linked to an order. Its order gets no courier updates and isn't marked paid | Check the tracking numbers on your recent orders |

The counts change accordingly ("3 parcels weren't delivered"). Where each one reaches you (app, email, device) is set in **Settings** > **Notifications**, in the **Delivery and cash on delivery** group.

<span id="test"></span>

## The connection test failed

The card reads **The test failed**, the reason and a **Reference**.

| What it says | Cause | Fix |
|---|---|---|
| BOX NOW didn't accept the Client ID or the Client secret | Wrong keys, or keys of another account than the **API address** | Check the keys, and that testing keys go with **Testing (stage)** and live keys with **Live (production)** |
| BOX NOW has disabled the account | The partner account is inactive at BOX NOW | Contact BOX NOW |
| ACS didn't accept the API key, or the account has IP locking and Flows isn't on the list | ACS answers the same for both | Check the **API key**. If it is right, ask ACS whether there is IP locking and ask Lynk support for the Flows addresses |
| ACS answered with an error | Wrong company or user details, or the key has no rights on the read calls | Check **Company ID**, **Company password**, **User ID**, **User password** and ask ACS for [the read rights](/en/insights/connections/couriers/#acs) |
| The courier didn't answer in time | A temporary problem at the courier or on the network | Try again in a few minutes |
| Fill in and save every detail first | A required field is missing | Fill in every field and press **Save** |
| Something went wrong with the test | Unknown error | Try again. If it persists, send support the reference |
| Too many tests in a short time | Up to ten saves and tests per ten minutes | Wait a few minutes |
| Only one of BOX NOW's two addresses | **API address** takes only the two choices in the list | Choose **Testing (stage)** or **Live (production)** |

<span id="no-shipment"></span>

## The order shows no shipment

| What you see | Cause | Fix |
|---|---|---|
| "No shipment found for this order yet" | Flows hasn't linked a shipment to the order. For ACS, new shipments are read in the evening | Wait until the next day. If it continues, enter the tracking number on the order's fulfilment in Shopify, or see [Shipments without an order](/en/insights/connections/couriers/#unlinked) |
| The status is old | Flows asks the courier [every few hours](/en/insights/connections/couriers/#reads) | Wait. If it doesn't change for more than a day, see whether there is an alert about the connection details |
| "No update for 60 days: Flows stopped asking about it" | The shipment didn't reach a final status within 60 days | Ask the courier about the parcel |
| A Skroutz or Shopflix order with no shipment | Marketplace orders aren't tracked | See the delivery in the marketplace |
| The shipment was linked to the wrong order | Two orders with the same reference number, or a wrong confirmation | Contact Lynk support with the order number |

<span id="shopify-paid"></span>

## In Shopify: "Paid" and the tag

Open the order and look at **Shipment** > **In Shopify**. Each line gives the action (**Paid** or **Tag lynk-delivered**), the result and the reason.

| Result | What it means |
|---|---|
| done | The order was marked paid, or got the tag |
| not done | Flows left it as it was, for the reason given. It is final: it won't try again |
| failed | Shopify didn't answer or didn't accept it. Flows retries after 15 minutes, 1 hour and 6 hours; then it stops |
| in progress | It is happening now |

| Reason | What it means | What to do |
|---|---|---|
| it was already paid | The order had no balance when Flows looked | Nothing |
| the courier’s amount differs from the balance | The courier collected or paid out another amount than what is owed in Shopify, even by one cent. For ACS, also when the payout differs from the order's total | Compare the payout amount with the order. See whether the order changed after shipping (a refund, changed items, a part payment) or the voucher carried another amount. Once they agree, mark it paid yourself in Shopify |
| the courier gave no cash-on-delivery amount | Flows has no amount to compare: the courier gave none, the payout doesn't state what was paid, or the order's total isn't known | Look up the amount on the courier's payout statement and, if it matches, mark it paid yourself |
| the order’s balance isn’t in euro | Shopify gave the balance in another currency or with none | Check the order and mark it yourself |
| not cash on delivery | The order's payment method in Shopify isn't cash on delivery | Nothing. If it was cash on delivery under another payment method, mark it yourself |
| it already had the tag | The order already had `lynk-delivered` | Nothing |
| the Shopify order wasn’t found | Flows doesn't hold this order's link to Shopify | Contact Lynk support with the order number |
| not found in Shopify | Shopify didn't return the order: it was deleted, or doesn't belong to the connected store | Check that the order exists in Shopify |
| Shopify refused it | Shopify answered the change with an error | Flows retries. If it stays "failed", make the change yourself in Shopify and tell support |
| Shopify didn’t answer | A temporary problem or a call limit at Shopify | Flows retries on its own |

If an ACS cash-on-delivery order was delivered and **has no "Paid" line at all**, it isn't an error: by default, ACS orders are marked [when the payout arrives](/en/insights/connections/couriers-shopify/#mark-paid-acs), not at delivery. The same holds if the delivery or the payout happened before you switched the automation on.

<span id="shopify-status"></span>

## In Shopify: shipment status

You see the result and the reason in the [preview](/en/insights/connections/couriers-shopify/#preview) on the courier's page and on the order, under **Shipment** > **In Shopify** > "Shipment status:".

### No action needed

| Reason | What it means |
|---|---|
| another app had already written it | The same status was already on the fulfilment. Flows doesn't repeat it |
| Shopify already has a later status | The status would go backwards, so it isn't written |
| waiting for the order's other parcels | "Delivered" or "Failure" is written when every parcel of the fulfilment is there |
| the fulfilment changed in Shopify | The fulfilment was cancelled or replaced at the moment of writing. Flows finds it again on its own |
| paused; it will be tried again | The feature was paused at the moment of writing. It is written when it resumes, if it hasn't aged |
| Shopify didn't answer | Temporary. Flows retries after 15 minutes, 1 hour and 6 hours |
| the fulfilment's history couldn't be read | Flows couldn't read every status the fulfilment already has. Without them it doesn't write, so as not to repeat one. It retries |

### Action needed from you

| Reason | What it means | What to do |
|---|---|---|
| the order has no fulfilment in Shopify | Flows doesn't create a fulfilment. It waits up to 14 days | Fulfil the order in Shopify **with the tracking number** |
| no fulfilment carries this tracking number | The fulfilment has no tracking number, or another one | Enter the tracking number on the fulfilment exactly as it is on the voucher |
| the tracking number is on two fulfilments | Flows doesn't guess which one is right | Leave the number only on the right fulfilment |
| the store hasn't given the permission in Shopify | The **Shipment status** permission is missing | Press **Grant permission** on the courier's page. See [The permission Shopify asks for](/en/insights/connections/couriers-shopify/#permission) |
| you haven't confirmed writing to Shopify | Flows can now write, but you confirmed the recording only. It keeps recording | If you want it to write, press **Confirm writing**. See ["Records only" and "Writes to Shopify"](/en/insights/connections/couriers-shopify/#modes) |
| the order is older than the ones Flows reads in Shopify | Shopify returns orders older than about 60 days only with the **Older orders** permission | Grant the permission in **Connections** > **Shopify**, if you want the status on orders that old too |
| Shopify didn't accept it | Shopify answered with an error. Flows finds the fulfilment again and retries | If it stays "failed", check that the fulfilment exists and isn't cancelled, and contact support |

### It won't be written

These are final for that one status. The same parcel's next status is written as usual.

| Reason | What it means |
|---|---|
| older than 72 hours | More than 72 hours passed since the courier's time before it could be written: the permission or the fulfilment was missing, there was a pause, or you only just confirmed the writing. Flows never writes old statuses |
| the status time can't be read | The courier gave the status with no readable time, or with a time in the future |
| not found in Shopify | Shopify didn't return the order |
| the Shopify order wasn't found | Flows doesn't hold this order's link to Shopify. Contact support |

**A status was written and shouldn't have been.** It can't be removed from Shopify, neither by Flows nor by you. To stop further ones, switch the automation off: it applies at once. Then tell Lynk support, with the order number.

**Nothing is written, though the switch is on.** Look at the label next to it: **Records only** means Flows doesn't write yet (this is expected); **Missing** that it is waiting for the permission; **Paused** that the feature is paused by Flows for now.

<span id="switch-messages"></span>

## Messages when you switch something on

| What it says | Cause | Fix |
|---|---|---|
| The word you typed wasn’t accepted and nothing changed. Type ENABLE in Latin letters | Another word, or a Greek keyboard (the Greek "Ε" isn't the Latin "E") | Switch your keyboard to Latin letters and type `ENABLE` |
| The settings changed in the meantime and the confirmation no longer holds. Nothing changed; try again | The confirmation expired, or something changed on the connection while the dialog was open (for example from another tab) | Switch it on again and confirm |
| Confirmation isn’t available right now. Nothing changed | A temporary problem in Flows | Try later. If it persists, contact support |
| Couldn't open the approval in Shopify | Flows couldn't start the permission's approval | Try again, or grant the permission from **Connections** > **Shopify** |
| Not saved | The change didn't reach Flows | Check your connection and try again |

## If the problem continues

Contact Lynk support. Give the courier, the order number, the reason exactly as the app words it and, for the connection test, the reference. Never send the courier's keys or passwords.
