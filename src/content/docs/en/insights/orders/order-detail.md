---
title: "The order"
description: "What an order shows when you open it: the Shipment section with the Skroutz courier, tracking number and voucher."
sidebar:
  order: 2
---

*This describes the new version of the app, coming soon.*

In the new version, when you click an order on the **Orders** page, it opens beside the list. You can also open it as a full page. In both, the order's details are grouped into sections.

<span id="shipment"></span>

## Shipment

The **Shipment** section shows how the order is on its way to the customer.

<span id="shipment-skroutz"></span>

### Skroutz orders

On a Skroutz order, the **Shipment** section shows what Skroutz gives for the parcel:

| Field | What it shows |
|---|---|
| **Courier** | The courier company that will collect the parcel |
| **Tracking number** | The parcel's tracking number (or numbers). **Copy** copies it. When the courier is ACS, the number opens ACS's tracking page in a new tab |
| **Voucher** | The **Open voucher (PDF)** link, which opens the shipment's voucher from Skroutz in a new tab |

:::caution[Opening the voucher marks the order ready]
When you open the voucher, Skroutz marks the order as **ready for dispatch**. The app also says so under the link. Open the voucher only when the order really is ready to go. Flows never opens the voucher on its own.
:::

Good to know:

- **The section appears once Skroutz gives a tracking number or a voucher**, usually shortly after the order arrives. Until then the order has no **Shipment** section.
- **Display only.** Flows shows what Skroutz gave. It doesn't follow these parcels' delivery with the courier. For the parcel's progress, use the tracking number or Skroutz.
- **Skroutz links only.** The voucher link is shown only when it leads to a Skroutz address. Otherwise it isn't shown, but the tracking number still is.
- **Shopflix.** Shopflix orders don't show a tracking number or voucher yet.
