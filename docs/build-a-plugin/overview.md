---
title: "Build a Commera plugin"
---
A Commera plugin is a Frappe app that adds behaviour to a Commera store. Your plugin can react to orders, change checkout, and add screens to the Commera dashboard at `/commera`. You do not change Commera's code, and Commera upgrades do not overwrite your work.

## What your plugin can do

| Part | What it does | Reference |
| --- | --- | --- |
| Events | Run your code in a background job after something happens: an order is placed, paid, shipped, refunded, or a product or its stock changes | [Events](../plugin-reference/events.md) |
| Hooks | Refuse a cart, add a fee, hide or reprice a delivery option, or hide a payment method, while the shopper waits | [Hooks](../plugin-reference/hooks.md) |
| Dashboard entries | Add pages, cards, actions, palette commands, sidebar actions (`commera/plugin.config.ts`) and a Settings tab to `/commera` | [Dashboard entries](../plugin-reference/dashboard-entries.md) |
| Storefront | Add scripts, styles and blocks to the store's pages with `commera_storefront_include_js`, `commera_storefront_include_css` and `commera_storefront_blocks`. Staff turn them on with the **Run on the storefront** switch in **Settings > Plugins** | [Dashboard entries](../plugin-reference/dashboard-entries.md) |
| SDK | Read orders, catalog items and the cart, and record a shipment, through a stable Python API | [SDK](../plugin-reference/sdk.md) |

## How it works

```mermaid
flowchart TD
    A[Shopper checks out] --> B[Hooks run]
    B -->|cart refused| A
    B --> C[Commera places the order and commits]
    C --> D[Commera records order_placed and order_paid]
    D --> E[Your event handler runs in a background job]
    E --> F[Your plugin calls the SDK, for example record_shipment]
    F --> G[Order status changes]
    G --> D
    H[Staff open /commera] --> I[Your pages, cards and actions]
    I --> J[Your whitelisted methods]
```

1. The hooks run inside the shopper's request. They can stop or change the checkout.
2. After the order commits, Commera records an event and queues one delivery for each plugin that handles it.
3. Your handler runs in a background job. It cannot stop the action that caused the event.
4. Your dashboard entries call whitelisted methods in your plugin. Commera draws the frame around them.

Handlers go in two dicts in `hooks.py`:

```python
commera_api_version = [1]

commera_events = {"order_paid": ["my_app.orders.on_order_paid"]}
commera_hooks = {"validate_cart": ["my_app.cart.get_cart_refusal"]}
```

## Where dashboard entries show

The folder of an `index.vue` under your plugin's `commera/` folder decides where it shows: a page, a card or an action on an order, product or customer, a palette command, or a Settings tab. A sidebar action, a row that only runs a function, goes in `commera/plugin.config.ts`. All other folders under `commera/` are your own code, for example `commera/shared/`. [Where your plugin shows up](../plugin-reference/dashboard-entries.md) has a screenshot and the folder for each place.

## Install a plugin

Install a Commera plugin like any Frappe app. The plugin must list `commera` in `required_apps`.

```bash
bench get-app https://github.com/<owner>/<app>
bench --site <site> install-app <app>
bench build --app <app>
bench --site <site> migrate
```

After `migrate`, Commera checks every plugin that has a `commera_` hook. It prints a warning, and writes an Error Log, when a plugin does not support this Commera API version or adds Custom Fields without its app name as the prefix. See [Compatibility](../plugin-reference/compatibility.md).

## See a finished plugin

[Buy Links](https://github.com/bwhtech/commera_buy_links) is a complete plugin that uses most of the parts on this page. Staff make a link that opens checkout with the products, the discount and the shopper's address already filled in. The plugin adds two pages, an order card, a product action, a settings tab, a popup on the storefront and an `order_placed` handler.

<picture>
  <source srcset="../images/plugin-place-detail-page-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-detail-page.png" alt="A Buy Links page in the Commera dashboard, with the link's products, discount, QR code and sales">
</picture>

<picture>
  <source srcset="../images/plugin-buylink-popup-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-buylink-popup.png" alt="The popup that Rahul sees on the store when he opens his buy link">
</picture>

Other public examples are [commera_gift_wrap](https://github.com/Rl0007/commera_gift_wrap) and [commera_loyalty](https://github.com/Rl0007/commera_loyalty).

## Build your own

The tutorial builds a complete plugin step by step: a settings tab, a hook, an order handler, drop-ship Purchase Orders, an order card and actions, a status sync, a dashboard page and a palette command.

[Start the tutorial](what-you-will-build.md)

## Next steps

- [What you will build](what-you-will-build.md)
- [Events and hooks](../plugin-reference/events-and-hooks.md)
- [Events](../plugin-reference/events.md)
- [Dashboard entries](../plugin-reference/dashboard-entries.md)
