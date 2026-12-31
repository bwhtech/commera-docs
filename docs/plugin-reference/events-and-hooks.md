---
title: "Events and hooks"
---
A plugin declares three entries in `hooks.py`. A plugin can also set `commera_plugin_title`, the name Commera shows for it, and `commera_storefront_include_js`, `commera_storefront_include_css` and `commera_storefront_blocks`, which add scripts, styles and blocks to the storefront; none of these is a handler.

```python
commera_api_version = [1]

commera_events = {"order_paid": ["my_app.orders.on_order_paid"]}

commera_hooks = {"validate_cart": ["my_app.cart.get_cart_refusal"]}
```

| Hook | What it does | When a handler fails |
| --- | --- | --- |
| `commera_api_version` | Names the Commera API versions that your plugin supports. See [Compatibility](compatibility.md) | Not a handler |
| `commera_events` | Tells your plugin that something happened. Handlers run later, in a background job | Commera retries the delivery |
| `commera_hooks` | Asks your plugin while an action runs. The answer changes the action. Most hooks run at checkout | The checkout is blocked |

`bench migrate` prints a warning and writes an Error Log for a key that Commera does not know, for example `order_payed`.

## Events

Register them in `commera_events`. Each handler gets a `CommeraEvent`. See [Events](events.md).

| Key | When it fires |
| --- | --- |
| `order_placed` | The shopper places a store order |
| `order_paid` | A store order is paid |
| `order_cancelled` | A store order is cancelled |
| `order_fulfilled` | A store order is shipped, delivered or returned, whichever comes first |
| `order_shipment_dispatched` | A parcel of a store order leaves the store |
| `order_delivered` | A store order is delivered |
| `order_returned` | A store order is partially or fully returned |
| `order_refunded` | A refund for a store order is submitted |
| `order_updated` | A submitted store order or its status changes |
| `discount_used` | A store order uses a discount |
| `gift_card_issued` | A gift card becomes active |
| `gift_card_updated` | A gift card is edited, frozen, or unfrozen |
| `gift_card_redeemed` | A gift card pays for an order |
| `gift_card_credited` | Balance is added to a gift card |
| `gift_card_debited` | Balance is taken off a gift card by hand |
| `gift_card_disabled` | A gift card is disabled |
| `gift_card_expired` | A gift card expires |
| `cart_created` | A shopper's cart is created |
| `product_updated` | A product on the storefront changes |
| `inventory_changed` | Stock of a product on the storefront changes in the store warehouse |
| `collection_updated` | A collection changes |
| `page_updated` | An info page changes |
| `menu_updated` | The menu, the footer or the store settings change |

## Hooks

Register them in `commera_hooks`. Each checkout handler gets the cart `Quotation`. See [Hooks](hooks.md).

| Key | What it can do |
| --- | --- |
| `validate_cart` | Refuse the checkout, with a message for the shopper |
| `validate_discount_code` | Refuse a discount code, with a message for the shopper |
| `cart_fees` | Add a charge row to the cart, which adds to the total |
| `delivery_options` | Hide, reprice or rename delivery options |
| `payment_methods` | Hide payment methods |
| `shipping_providers` | Add a shipping company to Commera |
| `payment_connectors` | Add a payment company to Commera |
| `translatable_resources` | Add your own records to the **Translations** page |

No hook changes an item price, gives a discount or sets the cart total directly.

## Other places to extend Commera

These are not Commera hooks:

- **Dashboard pages, cards, actions and settings.** The folder of a file under `commera/` sets where it shows. See [Dashboard entries](dashboard-entries.md).
- **Refuse a cancel.** Use a Sales Order `before_cancel` doc event. See [Hooks](hooks.md#refuse-a-cancel).

## Next steps

- [Events](events.md)
- [Hooks](hooks.md)
- [SDK](sdk.md)
