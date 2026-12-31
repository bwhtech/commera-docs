---
title: "Events"
---
An event tells your plugin that something happened in the store. Commera records the event, commits, and then calls your handler in a background job. A handler cannot stop or change the action that caused the event. To stop an action, use a [hook](hooks.md).

## Register a handler

Add a `commera_events` dict to `hooks.py`. Each key is an event name, and each value is a list of handlers.

```python
commera_events = {
	"order_paid": ["my_app.orders.on_order_paid"],
	"order_refunded": ["my_app.orders.on_order_refunded"],
}
```

`bench migrate` prints a warning and writes an Error Log for a key that is not an event name, for example `order_payed`.

The handler gets one argument, a `CommeraEvent`. Commera ignores its return value.

```python
import frappe
from commera.sdk.events import CommeraEvent


def on_order_paid(event: CommeraEvent):
	if frappe.db.exists("My Job", {"event_id": event.id}):
		return
	frappe.get_doc({"doctype": "My Job", "event_id": event.id, "sales_order": event.reference_name}).insert()
```

The first part of the dotted path must be your app's name. Commera uses it to find the plugin that owns the handler.

## The CommeraEvent object

`commera.sdk.events.CommeraEvent` is a frozen dataclass.

| Field | Type | Value |
| --- | --- | --- |
| `id` | `str` | A stable ID. It is the same on each retry and on each repeat delivery |
| `name` | `str` | The event name, for example `order_paid` |
| `reference_doctype` | `str` | `Sales Order` for order events, `Item` for product and stock events, `Commera Gift Card` for gift card events. See the tables below for the others |
| `reference_name` | `str` | The name of the reference document |
| `data` | `dict` | The event data, see below. `{}` when there is no data |
| `created_at` | `datetime` | When Commera recorded the event |

The `id` of an order event is `<order>-<event>`, for example `ORD-01010-order_placed`. An order event that can occur more than one time adds a key: `<order>-<event>-<key>`. A product or stock event is `<event>-<key>`. The item code is not in the `id`, so use `event.reference_name`. A gift card event is `<card>-<event>` when it can occur only once, and `<event>-<key>` when it can occur again.

## Order events

Commera fires order events only for store orders. A store order is a Sales Order with **Order Type** set to `Shopping Cart` (`commera.sdk.STORE_ORDER_TYPE`). An order that staff make in Desk is not a store order.

| Event | When it fires | How often |
| --- | --- | --- |
| `order_placed` | The shopper places the order. A cash on delivery (COD) order is still a draft Sales Order | Once |
| `order_paid` | Online and free orders: right after `order_placed`. COD orders: when the order is fully billed and every invoice is paid | Once |
| `order_cancelled` | The Sales Order is cancelled, from the storefront, the dashboard or Desk | Once |
| `order_fulfilled` | The order status changes to Shipped, Delivered, Fulfilled, Partially Returned, or Returned, whichever comes first. Fulfilled is for an order that holds only gift cards | Once |
| `order_shipment_dispatched` | A shipment of the order leaves the store | Once per Shipment |
| `order_delivered` | The order status changes to Delivered | Once |
| `order_returned` | A return Delivery Note for the order is submitted, or the carrier returns the parcel (RTO) | Once per return Delivery Note, or once for an RTO |
| `order_refunded` | A refund Payment Entry for the order is submitted | Once per Payment Entry |
| `order_updated` | A submitted order is saved, or its order status changes | Each time |
| `discount_used` | The order is placed with a discount | Once per discount and code |

:::note[A free order is paid too]

An order with a grand total of 0, for example after a 100% discount, gets `order_placed` and then `order_paid`. A COD order gets `order_paid` only when the cash is recorded. If your plugin must act on every order at placement, handle `order_placed`.

:::

### Order data

Every order event carries a snapshot of the order, taken when the event fires.

| Key | Value |
| --- | --- |
| `customer` | The Customer name |
| `currency` | The order currency |
| `grand_total` | The order grand total |
| `payment_mode` | The checkout payment mode, for example `COD` |
| `docstatus` | `0` draft, `1` submitted, `2` cancelled, when the event fired |
| `shipping_address` | The address the order ships to: its shipping address, else its billing address. `None` when it has neither |
| `discounts` | A list of `{ discount, code, title, discount_class, amount, line }`, one for each discount on the order |

`shipping_address` is a dict with the Address `name` and `address_title`, `address_line1`, `address_line2`, `city`, `state`, `pincode`, `country` and `phone`. [`get_order`](sdk.md#get_order) returns the same dict.

`order_refunded` adds `payment_entry` (the refund Payment Entry, also the key in `event.id`) and `amount` (the part of this refund that goes to this order, in the order currency, with tax and shipping).

`order_returned` adds `status` (`Partially Returned` or `Returned`) and `partial` (`True` for Partially Returned). When a return Delivery Note fired it, it also adds `delivery_note`, which is the key in `event.id`.

`order_shipment_dispatched` adds `shipment` (the Shipment name), `carrier`, `awb`, `tracking_url` and, when the shipment lists them, `line_items`.

`order_updated` adds `status`, the order status. `discount_used` adds `discount` (the Commera Discount name), `code` (empty for an automatic discount) and `amount`.

The snapshot can be old when your handler runs. For current values, call `get_order`.

### When fulfilment events fire

Commera sets the order status from the order's Delivery Notes and Shipments.

- A shipment status of Pickup Scheduled, In Transit, Out For Delivery, Undelivered or Lost sets Shipped. Commera fires `order_fulfilled`.
- A shipment status of Delivered sets Delivered. Commera fires `order_fulfilled`, then `order_delivered`.
- With no Shipment, a submitted Delivery Note sets Delivered, or Shipped when staff marked the package as shipped in `/commera`. If the store still has lines to deliver, the order is Partially Shipped, and no fulfilment event fires.
- A drop-ship line (**Supplier delivers to Customer**) counts as delivered when its Purchase Order is received. An order with both kinds of lines moves only as far as its slower part.
- A return Delivery Note for part of the delivered quantity sets Partially Returned. For all of it, Returned. Commera fires `order_returned`.
- A shipment status of RTO sets Returned, and `order_returned` has `partial` set to `False`.

To move an order to Shipped from your plugin, call [`record_shipment`](sdk.md#record_shipment).

### When order_refunded fires

Commera fires `order_refunded` for each submitted Payment Entry of type Pay that it can link to a store order: a refund from the dashboard, the refund that a cancel pays out, or a Payment Entry that references the order, one of its invoices or its credit note. When one Payment Entry refunds more than one order, each order gets its own event.

## Product and stock events

These events fire only for items that are on the storefront.

| Event | When it fires | `event.data` |
| --- | --- | --- |
| `product_updated` | A product changes. One event per product for each transaction | `item_code` (the template Item), `changed` (a sorted list) |
| `inventory_changed` | Stock changes in the store warehouse (**Commera Settings > Ecommerce Warehouse**) | `warehouse`, `actual_qty`, `available_qty` |

`changed` holds one or more of these values:

| Value | What changed |
| --- | --- |
| `details` | The product Item or one of its size Items was saved |
| `options` | An option was saved without a publish change, or sizes were added or removed |
| `price` | A selling Item Price of the product or a size was added, changed or deleted |
| `published` | An option was published or unpublished |

A new product fires nothing until you publish it. `changed` tells you what to read again, not the new values.

Commera records these events only when at least one plugin handles them.

## Gift card events

The reference document is the `Commera Gift Card`.

| Event | When it fires | How often | Added to `event.data` |
| --- | --- | --- | --- |
| `gift_card_issued` | The card becomes active: when it is issued, or on its send date | Once | `note`, and `transaction` when the card is active at once |
| `gift_card_updated` | The card is edited, frozen, or unfrozen | Each time | `note`, and `reason` for a freeze or an unfreeze |
| `gift_card_redeemed` | The card pays for an order | Once per transaction | `amount`, `balance_after`, `transaction`, `sales_order`, `note` |
| `gift_card_credited` | Balance is added to the card | Once per transaction | `amount`, `balance_after`, `transaction`, `reason`, `sales_order`, `note` |
| `gift_card_debited` | Balance is taken off the card by hand | Once per transaction | `amount`, `balance_after`, `transaction`, `sales_order`, `note` |
| `gift_card_disabled` | The card is disabled | Once | `remaining_balance`, `reason`, `transaction`, `note` |
| `gift_card_expired` | The card passes its expiry date | Once | `remaining_balance`, `transaction`, `reason`, `note` |

Every gift card event also carries `gift_card` (the record name), `masked_code`, `last_characters`, `status`, `source`, `initial_value`, `balance`, `currency`, `customer`, `sales_order`, `expires_on`, and `recipient_email`. The full code is never in the data.

Commera records `gift_card_issued`, `gift_card_redeemed`, and `gift_card_expired` every time, because automations use them. It records the other four only when an app handles them.

## Cart and storefront events

| Event | When it fires | Reference document | `event.data` |
| --- | --- | --- | --- |
| `cart_created` | A shopper's cart is created. Most guest carts never reach checkout | The `Commera Cart` | `user` |
| `collection_updated` | A collection is added, edited or removed | The collection | `{}` |
| `page_updated` | An info page is added, edited or removed | The `Shop Web Page` | `route` |
| `menu_updated` | The menu, the footer or the store settings change | `Commera Settings` | `{}` |

The storefront events fire one time per record for each transaction. Commera records these events, and `order_updated`, only when an app handles them.

## Delivery rules

- **After commit.** Commera queues the delivery after the transaction commits. If the action rolls back, the event does not exist.
- **Background job.** Each delivery runs on the `default` queue. Do not use `frappe.local.request`, a shopper session or a cart cookie.
- **User.** The handler runs as `commera-plugins@commera.local`. This user has every desk role except Administrator, Employee, and Employee Self Service, so permission checks on store records pass. Documents that your handler makes show this user as the owner.
- **Lanes.** Deliveries in one lane run one at a time, oldest first. For order events, each plugin has one lane per order: your `order_placed` handler finishes before your `order_paid` handler starts. For item events, each plugin has one lane per item and event. Plugins never share a lane.
- **At least once.** Commera never fires the same `event.id` twice, but it can deliver it twice. A worker can stop after your handler commits and before Commera marks the delivery done.
- **Commits.** Commera commits after each handler that succeeds. Writes that you commit stay, even if the handler raises later. Commera rolls back the rest.

:::caution[Make every handler idempotent]

Store `event.id` on the record that you make, and check it first. For a call to a remote API, send a stable ID, such as the order name or the Sales Order Item name.

:::

## Retries

When a handler raises, Commera rolls back the uncommitted writes, writes an Error Log with the title `commera_events["<event>"] hook failed: <handler>`, and tries again later. The delays are 1 minute, 5 minutes, 30 minutes, 2 hours and 6 hours. After the sixth failed attempt, the delivery is Failed.

A scheduled job starts the deliveries that are due, on each scheduler tick. The tick is 4 minutes by default, so a retry runs up to one tick after its delay. Make sure that the scheduler is enabled on the site, or retries do not run. A delivery that stays Running for more than 30 minutes counts as a failed attempt.

While a delivery waits for a retry, the later deliveries in its lane wait too. When it is Failed, they run.

## See deliveries

- **Settings > Plugins**, then your plugin: the **Recent deliveries** list shows each delivery with its event, order, status and time. The statuses are Queued, Sending, Retrying, Sent and Failed. Only a System Manager sees this list.
- On the order page in `/commera`, a red alert says that your plugin couldn't process the order when one of its deliveries for that order is Failed.
- In Desk, the **Commera Event** record of the event lists its deliveries with the status Queued, Running, Done or Failed.

A System Manager sees a **Retry** button on a Failed delivery, in the list and on the order page alert.

## Retention

Commera keeps order and gift card events, because their rows stop an event from firing twice. **Log Settings** deletes `product_updated` and `inventory_changed` events after 14 days, unless a delivery of the event is still waiting.

## Next steps

- [Hooks](hooks.md)
- [SDK](sdk.md)
- [Testing](testing.md)
