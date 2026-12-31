---
title: "SDK"
---
`commera.sdk` is the stable Python API for plugins. Use it instead of Commera's internal modules, which can change in any release. Every read checks the session user's permissions.

| Name | What it does |
| --- | --- |
| `commera.sdk.API_VERSION` | The API version this Commera supports, `1` |
| `commera.sdk.STORE_ORDER_TYPE` | `"Shopping Cart"`, the **Order Type** of a store order |
| `commera.sdk.as_plugin_user(app)` | Runs a block as Commera's plugin user |
| `commera.sdk.orders.get_order` | Reads one order |
| `commera.sdk.orders.get_orders` | Reads many orders |
| `commera.sdk.orders.record_shipment` | Records a shipment for an order |
| `commera.sdk.catalog.get_items` | Reads items with their store price and stock |
| `commera.sdk.cart.get_cart` | Reads the session shopper's cart |
| `commera.sdk.cart.set_cart_fields` | Saves your fields on the cart |
| `commera.sdk.events.CommeraEvent` | The argument of an event handler. See [Events](events.md) |

Themes and plugins can also call these modules. Read the code in `apps/commera/commera/sdk/` for their parameters.

| Module | Functions |
| --- | --- |
| `commera.sdk.account` | `get_profile`, `update_profile`, `list_addresses`, `save_address`, `delete_address`, `list_orders`, `get_order`, `cancel_order`, `get_return_options`, `request_return`, `get_invoice_url`, `get_order_tracking`, `send_order_link` |
| `commera.sdk.auth` | `send_login_code`, `log_in`, `send_signup_code`, `sign_up`, `send_checkout_code`, `sign_in_at_checkout`, `log_out` |
| `commera.sdk.back_in_stock` | `notify_when_in_stock` |
| `commera.sdk.cart` | `get_priced_cart`, `add_lines`, `update_lines`, `set_lines`, `remove_lines`, `set_cart_attributes`, `apply_code`, `add_discount_code`, `remove_discount_code`, `remove_gift_card` |
| `commera.sdk.catalog` | `list_products`, `search`, `get_typeahead`, `get_product`, `get_product_cards_for`, `get_recommendations`, `list_brands`, `list_collections`, `get_collection`, `get_subcollection`, `get_listing_collection` |
| `commera.sdk.checkout` | `get`, `refresh`, `set_addresses`, `set_store_pickup`, `list_pickup_locations`, `list_shipping_options`, `set_shipping_option`, `list_payment_methods`, `start_payment`, `complete` |
| `commera.sdk.discounts` | `get_discount`, `list_discounts`, `create_discount`, `update_discount`, `add_code`, `generate_codes`, `preview_cart`, `get_order_discounts` |
| `commera.sdk.format` | `money`, `money_html`, `signed_money_html`, `number`, `date`, `product_url`, `image_url`, `url`, `switch_url` |
| `commera.sdk.gift_cards` | `check_balance`, `list_my_gift_cards`, `get_card_view` |
| `commera.sdk.shop` | `get_shop`, `get_localization`, `get_menu`, `list_countries`, `get_address_format`, `list_other_market_countries`, `subscribe_to_newsletter`, `get_page`, `list_pages`, `get_sitemap` |
| `commera.sdk.wishlist` | `get_wishlist`, `add_to_wishlist`, `remove_from_wishlist` |

The return shapes are `TypedDict`s in `commera.sdk.types`.

## get_order

```python
from commera.sdk import orders

order = orders.get_order("ORD-01062", extra_fields=["my_app_status"])
```

| Parameter | Type | Value |
| --- | --- | --- |
| `sales_order` | `str \| int` | The Sales Order name |
| `extra_fields` | `list[str]` | Your own Sales Order fields to read into `plugin_fields`. Each must start with your app name |

Returns an `Order` dict:

| Key | Value |
| --- | --- |
| `name`, `customer`, `customer_name`, `email`, `phone` | The order and its customer |
| `shipping_address` | An `Address` dict: `name`, `address_title`, `address_line1`, `address_line2`, `city`, `state`, `pincode`, `country`, `phone`. The shipping address, else the billing address. `None` when there is neither |
| `placed_on` | The transaction date |
| `order_type` | The **Order Type** |
| `currency`, `total`, `net_total`, `grand_total`, `rounded_total`, `rounding_adjustment` | Totals in the order currency |
| `base_grand_total`, `base_rounded_total` | Totals in the company currency |
| `payment_mode`, `payment_state` | The checkout payment mode, for example `COD`, and how far the payment is |
| `payment_receipt`, `payment_receipt_label` | The gateway's receipt, or `None` |
| `is_paid`, `is_cancelled` | Booleans |
| `status` | The order status that events fire on, for example `Shipped` |
| `stage` | `{ key, label }`, the badge that the dashboard shows |
| `plugin_fees` | A list of `{ description, amount }`, the fees that plugins added |
| `shipping`, `cod_charge`, `taxes`, `tax_summary` | The other charges on the order |
| `discounts` | A list of `{ discount, code, title, discount_class, amount, line }` |
| `gift_card_amount`, `applied_gift_cards` | What gift cards paid |
| `attributes` | The cart attributes of the order |
| `items` | A list of lines: `line_id` (the Sales Order Item name), `item_code`, `title`, `size`, `qty`, `delivered_qty`, `rate`, `amount`, `image`, `is_gift_card`, `discount`, `attributes` |
| `tags` | The order's tags |
| `plugin_fields` | The values of `extra_fields` |

**Throws** `frappe.PermissionError` when the user cannot read the order, `frappe.DoesNotExistError` when it does not exist, and `frappe.ValidationError` for a field that your plugin does not own.

## get_orders

```python
found = orders.get_orders(["ORD-01062", "ORD-01063"])
```

Returns a dict of `Order` keyed by the order name as a string. An order that the user cannot read, or that does not exist, is left out.

## record_shipment

Records a shipment for an order: Commera creates or updates a **Shipment** for the order and the AWB. It makes no Delivery Note. The order status, the `order_fulfilled` and `order_delivered` events, and the shopper's order page follow from it. The order must be submitted.

```python
from commera.sdk import orders

orders.record_shipment(
	"ORD-01062",
	awb="1234567890",
	carrier="Delhivery",
	tracking_url="https://example.com/track/1234567890",
	status="In Transit",
)
```

| Parameter | Type | Default | Value |
| --- | --- | --- | --- |
| `sales_order` | `str \| int` | | The Sales Order name |
| `awb` | `str` | | Required, keyword only. The tracking number. Commera finds the Shipment by order and AWB |
| `provider` | `str \| None` | `None` | A **Shipping Provider Profile** name. Leave it empty when a fulfilment partner made the shipment |
| `carrier` | `str \| None` | `None` | The carrier name the shopper sees |
| `status` | `str` | `"In Transit"` | One of Draft, Ready To Ship, Pickup Scheduled, In Transit, Out For Delivery, Undelivered, On Hold, RTO, Delivered, Cancelled, Lost |
| `events` | `list[dict] \| None` | `None` | Tracking events to add to the shipment |
| `tracking_url` | `str \| None` | `None` | A link the shopper can open to track the parcel |

Returns the Shipment name.

- A status moves forward, and Commera ignores a step back. There are two exceptions: Undelivered can go back to In Transit or Out For Delivery, and On Hold can go back to Ready To Ship or any later status. Delivered, Cancelled and Lost are final.
- Call it again with the same AWB to update the status, the tracking events, the `tracking_url` and the `carrier`. Commera does not make a second shipment. A `carrier` or `tracking_url` that you leave empty keeps the stored value.
- With a `provider`, the shipment's pickup address is the one on its **Shipping Provider Profile**. Without one, it is the order's company address, or else the company's own address. Add an Address to the company if it has none.

**Throws** `frappe.ValidationError` for an order that is not submitted, an empty AWB, an unknown status, an unknown provider or a company with no address to ship from, and `frappe.PermissionError` when the user cannot read the order.

## get_items

```python
from commera.sdk import catalog

items = catalog.get_items(["TSHIRT-RED-M", "TSHIRT-RED-L"])
```

Returns a dict of `CatalogItem` keyed by item code. A code that is not an Item is left out.

| Key | Value |
| --- | --- |
| `item_code`, `title`, `unit`, `is_gift_card` | The Item |
| `product` | The template Item, or the item itself when it has no template |
| `is_listed` | `True` when a published option on the storefront sells the item |
| `price` | What a shopper pays. `None` until the store's price lists are set in **Commera Settings** |
| `list_price` | The struck-through price, or `None` |
| `currency` | The store currency |
| `available_qty` | The quantity the store warehouse can sell. For an item that sells without stock, it can be 0 or less. See [Gotchas](gotchas.md) |
| `unlimited` | `True` for an item that sells whatever `available_qty` says: it is drop-shipped, or it does not maintain stock |

**Throws** `frappe.PermissionError` when the user cannot read Item.

## get_cart and set_cart_fields

`get_cart()` returns the session shopper's cart, a guest's included, or `None` when they have no cart. The `Cart` dict has `name`, `customer`, `currency`, `items` (`item_code`, `title`, `qty`, `rate`, `amount`, `discount`, `attributes`), `discounts`, `attributes`, `total`, `grand_total`, and `plugin_fields` (every Quotation field that an installed Commera plugin owns).

`set_cart_fields(values)` saves your own Quotation fields on the cart, prices your fees again, and returns the checkout summary: `subtotal`, `shipping`, `cod_charge`, `plugin_fees`, `taxes`, `discount_amount`, `rounding_adjustment`, `total`, and the same figures for cash on delivery under `cash_on_delivery`.

```python
import frappe
from commera.sdk import cart


@frappe.whitelist()
def set_gift_wrap(enabled: bool):
	return cart.set_cart_fields({"my_app_gift_wrap": int(enabled)})
```

Before checkout, `set_cart_fields` keeps the values on the shopper's cart, and makes a cart when they have none. It throws `frappe.ValidationError` for a field that your plugin does not own, or when the cart is already paid or a payment for it is in progress.

## as_plugin_user

A webhook from a partner arrives as Guest, with no permission to read orders. Run the SDK calls inside `as_plugin_user`:

```python
import frappe
from commera.sdk import as_plugin_user, orders


@frappe.whitelist(allow_guest=True, methods=["POST"])
def shipment_webhook():
	payload = frappe.parse_json(frappe.request.get_data(as_text=True))
	# verify the partner's signature here before you trust the payload
	with as_plugin_user("my_app"):
		orders.record_shipment(payload["order"], awb=payload["awb"], tracking_url=payload.get("tracking_url"))
```

The plugin user holds every desk role except Administrator, Employee, and Employee Self Service. Verify the request before you enter the block. `as_plugin_user` throws when the plugin is not installed.

## Next steps

- [Events](events.md)
- [Compatibility](compatibility.md)
- [Testing](testing.md)
