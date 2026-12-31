---
title: "Routes and pages"
---
The **Themed Routes** table in **Shop Theme Settings** decides which page file renders a URL. This page lists the default routes and explains how to add a page.

## The Themed Routes table

Open **Shop Theme Settings** at `/desk/shop-theme-settings`. The **Routes** section has the **Themed Routes** table:

| Column | What it holds |
| --- | --- |
| URL Pattern | A Python regular expression. Commera matches it against the path without the first `/` and without the language, for example `products` for both `/products` and `/ar/products`. |
| Template Path | The page file, relative to the theme folder, for example `pages/products/list.html` |
| Requires Auth | When ticked, a guest goes to the theme's login page, `pages/account/login.html`, and comes back after signing in. If no theme in the chain has that page, the guest gets a "not permitted" error |

Commera tries the rows in order and uses the first match. It checks each pattern when you save, and refuses an invalid regular expression.

Commera matches from the start of the path only. End each pattern with `$`. Without it, `^lookbook` also matches `lookbook/anything`.

A named group in a pattern, such as `(?P<route>.+)`, becomes a context variable and a request parameter with that name. The product controller reads `route` to find the product.

Website route rules from other apps do not change the path that Commera matches.

## Default routes

Commera adds these rows when you install it, and adds any missing row on each `bench migrate`. An old row that starts with `^(?P<lang>en|ar)/` still works.

| URL Pattern | Template Path | Requires Auth |
| --- | --- | --- |
| `^$` | `pages/index.html` | No |
| `^products$` | `pages/products/list.html` | No |
| `^products/(?P<route>.+)$` | `pages/products/details.html` | No |
| `^cart$` | `pages/cart/cart.html` | No |
| `^cart/checkout$` | `pages/cart/checkout.html` | No |
| `^cart/recover$` | `pages/cart/recover.html` | No |
| `^cart/(?!checkout$\|recover$)(?P<codes>.+)$` | `pages/cart/permalink.html` | No |
| `^account/dashboard$` | `pages/account/dashboard.html` | Yes |
| `^account/profile$` | `pages/account/profile.html` | Yes |
| `^account/orders$` | `pages/account/orders/index.html` | Yes |
| `^account/orders/detail$` | `pages/account/orders/detail.html` | No |
| `^track-order$` | `pages/track_order.html` | No |
| `^gift-cards/balance$` | `pages/gift_card_balance.html` | No |
| `^gift-cards/(?P<token>[A-Za-z0-9_-]+)$` | `pages/gift_card.html` | No |
| `^account/gift-cards$` | `pages/account/gift_cards.html` | Yes |
| `^abandoned-checkout-unsubscribe$` | `pages/abandoned_checkout_unsubscribe.html` | No |
| `^account/orders/confirmation$` | `pages/account/orders/confirmation.html` | No |
| `^account/wishlist$` | `pages/account/wishlist.html` | Yes |
| `^account/address$` | `pages/account/address.html` | Yes |
| `^b2b/apply$` | `pages/b2b/apply.html` | Yes |
| `^account/quotes$` | `pages/account/quotes/index.html` | Yes |
| `^account/quotes/detail$` | `pages/account/quotes/detail.html` | Yes |
| `^account/login$` | `pages/account/login.html` | No |
| `^account/signup$` | `pages/account/signup.html` | No |
| `^page/(?P<route>.+)$` | `pages/shop_web_page.html` | No |

Some pages are open to guests on purpose. Their controllers check access themselves:

- **Checkout** sends a guest to the cart.
- **Order detail** opens for a guest who has the private order link.
- **Order confirmation** is the page that the payment gateway returns to. It asks the shopper to sign in.
- **Content pages** under `/page/` are public. An editor can preview an unpublished page.

Do not tick **Requires Auth** on these rows. The check runs before the controller, so the controller cannot send the guest to the right place.

## Add a page with a new route

1. Create the page in your theme, for example `pages/lookbook.html`.
2. In **Themed Routes**, add a row: **URL Pattern** `^lookbook$`, **Template Path** `pages/lookbook.html`.
3. Save **Shop Theme Settings**.

The route table belongs to the site, not to a theme. A row that you add applies to every theme. Themes without the file fall back to Commera's core page, or return "not found".

## Dynamic pages

When **Enable Dynamic Pages** is ticked, a URL that no route matches maps straight to a file. The file path does not include the language:

| URL | File |
| --- | --- |
| `/about` | `pages/about.html` |
| `/ar/about` | `pages/about.html` |
| `/help/returns` | `pages/help/returns.html` |

:::caution[Do not make a folder for each language]

One file answers every language. Wrap its text in `_()`, and use `frappe.lang` when a page must differ by language.

:::

A new Commera site has **Enable Dynamic Pages** ticked. The route table is the main way to add pages. Use dynamic pages for simple content pages.

Dynamic pages never answer a path that contains `..`, or one that starts with a name Frappe uses, such as `api`, `app`, `assets`, `desk`, `files`, `login`, or `private`.

## When Commera's core page answers

Commera's core page serves the URL when:

- No row in **Themed Routes** matches, and dynamic pages are off or no dynamic page file exists.
- A row matches, but no theme in the chain has the file in **Template Path**.
- **Active Theme** in **Shop Theme Settings** is empty.

## Languages

Routes and dynamic pages work in every language that the store publishes. The default language has no prefix: `/products`. Another language has one: `/ar/products`. If a shopper opens the default language with a prefix, such as `/en/products`, Commera redirects to `/products`. For a right-to-left language such as Arabic, the context variable `is_rtl` is true, and `base.html` sets `dir="rtl"` on the page.

## Next steps

- [Templates](templates.md): the context that a page gets
- [Step 3: Add pages](../build-a-theme/add-pages.md)
