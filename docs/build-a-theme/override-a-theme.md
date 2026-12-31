---
title: "Step 5: Override a theme"
---
In this step, you make **Acme Catalog**, a child of Commera Standard that hides every price. Use this pattern for a catalogue store, a trade showroom, or a store that shows prices only on request. Acme Catalog changes three templates, adds one controller, and gets all other files from Commera Standard.

## What you'll build

- The **Acme Catalog** theme record, with Commera Standard as its parent
- Three override files that remove the price from product cards, the product page and search results
- A product page controller that removes the price from the page head

## The override rule

A file in the child theme at the same path as a file in the parent replaces the parent's file. This works for `components/...`, `pages/...`, `sections/...` and `layouts/...`. Every file that the child does not have comes from the parent.

- You copy the whole file. There is no partial override of one block or one macro in a file.
- Commera's core files, under `templates/...`, cannot be overridden.

## Why a template override, not CSS

You could hide the prices with one CSS rule. Do not do this:

- The prices stay in the HTML. Search engines, scrapers, reader views and screen readers still get them.
- The rule depends on class names. A Commera update can rename them, and the prices come back.

A template override removes the price from the HTML.

## 1. Create the theme record

1. In Desk, open the **Shop Theme** list and click **+ Add Shop Theme**.
2. Fill in the form:

    | Field | Value |
    | --- | --- |
    | Theme Name | `Acme Catalog` |
    | Theme Type | `Sections`, the same type as Commera Standard |
    | Module | `Acme Theme` |
    | Is Standard | Ticked |
    | Parent Theme | `Commera Standard` |
    | Theme Settings | Leave it empty. The theme then uses Commera Standard's settings: the store's logo, colours and fonts. |

3. Click **Save**.

Commera makes the folders in `acme_theme/themes/acme_catalog/` and `acme_theme/public/themes/acme_catalog/`.

:::caution[Delete the sample home page]

Commera adds a small sample home page to a new theme. In a child theme, those files replace the parent's home page. Delete these five files, so that Acme Catalog shows Commera Standard's home page:

```bash
cd apps/acme_theme/acme_theme/themes/acme_catalog
rm pages/index.html pages/index.py layouts/index.json
rm sections/rich_text.html sections/rich_text.json
```

:::

## 2. Find the files that print a price

Commera Standard's files are in the Commera app, in `apps/commera/commera/themes/commera_standard/`. Before checkout, three files print a price:

| File | What it prints |
| --- | --- |
| `components/macros/price.html` | The `price` macro. Every product card calls it: the home page, the product list and similar products. |
| `sections/main_product.html` | The price on the product page, and in the bar at the bottom of a phone screen |
| `components/search_results.html` | The price on each search result |

## 3. Override the product card price

1. Copy Commera Standard's `components/macros/price.html` to `acme_theme/themes/acme_catalog/components/macros/price.html`.
2. Make the `price` macro print nothing:

```diff
-{% macro price(product) %}
-{%- if product.price is none -%}
-<span class="text-ink-gray-6">{{ _("Unavailable") }}</span>
-{%- else -%}
-{%- set amount = commera.format.money_html(product.price, product.currency) -%}
-{%- set on_sale = product.compare_at_price and product.compare_at_price > product.price -%}
-<span class="tabular inline-flex flex-wrap items-baseline gap-x-2">
-	<span class="{{ 'font-semibold' if on_sale else 'font-medium' }} text-ink-gray-9">{% if on_sale %}<span class="sr-only">{{ _("Sale price") }}</span>{% endif %}{{ _("From {0}").format(amount) if product.price_varies else amount }}</span>
-	{%- if product.unit %}
-	<span class="text-base text-ink-gray-6">{{ _("per {0}").format(_(product.unit)) }}</span>
-	{%- endif %}
-	{%- if on_sale %}
-	<span class="text-base text-ink-gray-6 line-through"><span class="sr-only">{{ _("Regular price") }}</span>{{ commera.format.money_html(product.compare_at_price, product.currency) }}</span>
-	{%- endif %}
-</span>
-{%- endif -%}
-{%- endmacro %}
+{# Acme Catalog is a catalogue without prices: every card that calls price() prints nothing. #}
+{% macro price(product) -%}{%- endmacro %}
```

Keep the macro and its argument, and keep the `discount_percent` macro above it. Other files import both, and a missing macro breaks them.

## 4. Override the product page

1. Copy Commera Standard's `sections/main_product.html` to `acme_theme/themes/acme_catalog/sections/main_product.html`.
2. Remove the price block and the tax line under the product title. Keep the lines for gift cards, because the rest of the file needs `gc_context`. Then remove the price in the bar at the bottom of the file:

```diff
-			{% if not product.is_gift_card or b2b.wholesale_available or product.variants | selectattr("compare_at_price") | list %}
-			<p class="tabular mt-4 flex flex-wrap items-center gap-x-3 gap-y-1">
-				<span class="text-4xl font-semibold text-ink-gray-9"><span x-show="compare_at_price" class="sr-only">{{ _("Sale price") }}</span><span x-show="!compare_at_price" class="sr-only">{{ _("Price") }}</span><span x-html="money(price)">{{ commera.format.money_html(shown_price, product.currency) if shown_price is not none }}</span></span>
-				{% if b2b.wholesale_available %}<span x-show="price !== null">{{ wholesale_pill(_("Wholesale price")) }}</span>{% endif %}
-				{% if product.unit %}<span class="text-lg text-ink-gray-6">{{ _("per {0}").format(_(product.unit)) }}</span>{% endif %}
-				<span x-cloak x-show="compare_at_price" class="text-lg text-ink-gray-6 line-through"><span class="sr-only">{{ _("Regular price") }}</span><span x-html="money(compare_at_price)"></span></span>
-				<span x-cloak x-show="compare_at_price" x-text="'−' + discount + '%'" dir="ltr" class="inline-flex h-6 items-center rounded-full bg-surface-red-2 px-2 text-xs font-semibold text-ink-red-7"></span>
-			</p>
-			{% endif %}
-			{% set store_tax = get_store_tax_context() %}
 			{% if product.is_gift_card %}
 			{% set gc_context = get_gift_card_context() if get_gift_card_context is defined else {"recipient_email_enabled": True} %}
 			<p class="mt-1.5 text-base text-ink-gray-6">{{ _("Delivered by email") if gc_context.recipient_email_enabled else _("Digital gift card. No shipping required.") }}</p>
-			{% else %}
-			<p class="mt-1.5 text-base text-ink-gray-6">{% if store_tax.prices_include_tax %}{{ _("Inclusive of all taxes. Shipping calculated at checkout.") }}{% elif store_tax.taxes_enabled %}{{ _("Shipping and taxes calculated at checkout.") }}{% else %}{{ _("Shipping calculated at checkout.") }}{% endif %}</p>
 			{% endif %}
…
-			<p class="tabular text-md font-semibold text-ink-gray-9" x-html="{{ 'format_denomination(variant)' if product.is_gift_card else 'money(price)' }}">{{ commera.format.money_html(shown_price, product.currency) if shown_price is not none }}</p>
```

Keep `price` in the `payload` line at the top of the file. The page's script needs it.

## 5. Override the search results

1. Copy Commera Standard's `components/search_results.html` to `acme_theme/themes/acme_catalog/components/search_results.html`.
2. Remove the two lines that print the price. One is for phones and one is for wider screens:

```diff
-					<span class="tabular block text-base font-medium text-ink-gray-9 sm:hidden" x-html='money(product, {{ _("From {0}") | tojson }})'></span>
…
-				<span class="tabular hidden whitespace-nowrap text-md font-medium text-ink-gray-9 sm:block" x-html='money(product, {{ _("From {0}") | tojson }})'></span>
```

## 6. Remove the price from the page head

Commera Standard's product controller also adds the price to the page head: to the `og:price:amount` tag, to the picture that shows when someone shares the link, and to the JSON-LD for search engines. Remove them in a controller.

Create `acme_theme/themes/acme_catalog/pages/products/details.py`:

```python
from commera.themes.commera_standard.pages.products import details

cacheable_ssr = details.cacheable_ssr
ssr_query_params = details.ssr_query_params


def get_context(context):
	details.get_context(context)
	context.seo["price"] = None
	context.seo["currency"] = None
	if "/og-image/" in context.seo["image"]:
		context.seo["image"] = context.seo["image"].split("?")[0] + "?price=none"
	for json_ld in context.json_ld:
		for product in (json_ld, *json_ld.get("hasVariant", [])):
			product.pop("offers", None)
	return context
```

The controller calls Commera Standard's controller first, then removes the price. A product with more than one size has an `offers` entry for each size, in `hasVariant`, so the loop removes those too. The two lines at the top keep the page as fast as Commera Standard's, because Commera can store the finished page.

Acme Catalog has no `details.html`, so Commera Standard's template renders the page with the context from this controller.

Your theme now has these files:

```
acme_theme/themes/acme_catalog/
├── README.md
├── components/
│   ├── macros/price.html
│   └── search_results.html
├── pages/
│   └── products/details.py
└── sections/
    └── main_product.html
```

## Check it works

Open `/products?preview_theme=Acme%20Catalog`. The cards keep their names and discount badges, and have no prices.

Before, with Commera Standard:

<picture>
  <source srcset="../images/theme-standard-list-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/theme-standard-list.png" alt="Commera Standard product list with a price on each card">
</picture>

After, with Acme Catalog:

<picture>
  <source srcset="../images/theme-catalog-list-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/theme-catalog-list.png" alt="The same product list under Acme Catalog, with no card prices">
</picture>

Open a product with `?preview_theme=Acme%20Catalog&size=M`. The price is gone. **Add to cart** still works. The page source has no `og:price:amount` tag, and its JSON-LD has no `offers`.

Before, with Commera Standard:

<picture>
  <source srcset="../images/theme-standard-product-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/theme-standard-product.png" alt="Commera Standard product page with the price, the old price and a discount badge">
</picture>

After, with Acme Catalog:

<picture>
  <source srcset="../images/theme-catalog-product-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/theme-catalog-product.png" alt="The same product page under Acme Catalog, without a price">
</picture>

:::caution[What this does not hide]

These overrides remove every price that a shopper sees on product cards, on the product page and in search. They do not remove:

- **The price in the product page's script and analytics events.** The page still sends the price in the `view_item` and `ViewContent` events.
- **Gift card amounts.** A gift card's product page still shows its amounts, because the shopper picks one.
- **The Price filter in the product list.** It shows the lowest and highest price in the store. To remove it, override `components/product_grid.html`.
- **The pages for AI tools and shopping feeds.** Add `.md` to a product address, or open `/llms-full.txt` or `/feeds/google-merchant.xml`, and the price is there.
- **The cart, checkout and order pages.** These still show prices, because a shopper must see what they pay.

:::

When Commera Standard changes one of the three templates in a Commera update, your copy does not get the change. After each update, compare your copies with the new parent files.

## Next steps

- [Step 6: Preview and ship](preview-and-ship.md)
- [Architecture](../theme-reference/architecture.md): the full fallback order
- [Gotchas](../theme-reference/gotchas.md): problems that theme authors hit
