---
title: "Step 6: Preview and ship"
---
In this step, you preview your theme, make it live, and ship it to another site.

## What you'll build

- A preview of Acme without a change for shoppers
- Acme as the live theme
- The `acme_theme` app, installed on a second site

## 1. Preview a theme

Add `?preview_theme=<Theme Name>` to any storefront URL. Use the theme name, not the folder name. Letter case does not matter. Encode the spaces as `%20`:

```
/?preview_theme=Acme
/products?preview_theme=Acme%20Catalog
```

Only your request gets the preview theme. Shoppers still get the live theme.

:::caution[preview_theme works only in developer mode]

Commera ignores `preview_theme` when developer mode is off. On a production site, open a **Sections** theme in the theme editor and click **Preview on store**. For a **Classic** theme, test on a copy of the site, or make it live at a quiet time.

:::

A preview lasts for one request. When a link drops the query string, the next page shows the live theme. See the size picker in [Step 3: Add pages](add-pages.md).

## 2. Make a theme live

Use one of these two ways. Both save the same setting.

### In the /commera dashboard

1. Open `/commera`.
2. Under **Storefront**, click **Themes**.
3. In **Theme library**, click **Switch** next to your theme, then click **Switch theme** to confirm. The theme moves to **Current theme** and shows **Live**.

<picture>
  <source srcset="../images/theme-themes-library-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/theme-themes-library.png" alt="The Themes page: Commera Standard is live, and Acme and Acme Catalog are in the Theme library with Switch buttons">
</picture>

### In Desk

1. Open **Shop Theme Settings** at `/desk/shop-theme-settings`.
2. In **Active Theme**, select `Acme`.
3. Click **Save**.

<picture>
  <source srcset="../images/theme-active-theme-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/theme-active-theme.png" alt="Shop Theme Settings with Active Theme set to Acme">
</picture>

Shoppers get the new theme on their next page load. To go back, select the old theme, such as `Commera Standard`. If **Active Theme** is empty, the storefront has no theme, and Commera's core pages serve every URL.

:::caution[Save the setting from Desk or the dashboard]

Change **Active Theme** and the **Themed Routes** table only through the form or the dashboard. A save clears Commera's cached routes and theme data. A direct database change, for example with `frappe.db.set_value`, does not, and the site keeps the old theme. If you changed it directly, run `bench --site your.site clear-cache`.

:::

## 3. Ship the theme

Your theme is a normal Frappe app. Its files and its theme records are in the app:

- `acme_theme/themes/acme/` and `acme_theme/themes/acme_catalog/`: the templates and controllers
- `acme_theme/public/themes/acme/`: the CSS and other assets
- `acme_theme/acme_theme/shop_theme/acme/acme.json` and `acme_theme/acme_theme/shop_theme/acme_catalog/acme_catalog.json`: the theme records, written because **Is Standard** is ticked

1. Commit the app and push it to your Git host.
2. On the target bench, get the app, install it, and migrate the site:

    ```bash
    bench get-app https://github.com/<owner>/acme_theme
    bench --site your.site install-app acme_theme
    bench --site your.site migrate
    ```

3. On the target site, make the theme live, as in section 2.

Commera registers Shop Theme as an importable DocType. So `bench install-app` and `bench migrate` import each `shop_theme/<folder>/<folder>.json` file in your app, and the bench serves the files from the app. Check that the theme shows in **Theme Library**.

If a theme uses its own **Theme Settings** DocType, made with the **Scaffold Theme Settings** button in developer mode, that DocType is in your app's module too, and ships the same way.

## 4. Test before release

Test every theme before you give it to a merchant:

- **Shoppers**: test as a guest, and as a signed-in customer.
- **Languages**: test every language that the store publishes. The default language has no prefix, and the others do, such as `/ar`. Arabic pages are right-to-left. Check that the layout, icons and prices read correctly.
- **Screen widths**: test at 1440 px and at 390 px. On a phone, every button and link must be easy to tap.
- **Data**: test with products that have many sizes, a sold-out size, a discount and no image. Test a category with more than one page of products.
- **Every flow**: browse, search, add to cart, check out, and open the order in the account pages.
- **Console**: the browser console must show no errors and no failed requests.
- **Accessibility**: the Lighthouse accessibility score must be 90 or more on each page.

Your theme's pages replace Commera's core pages for the same URLs. When you copy a page from another theme, copy its fixes too, and check every server call for a failure message that the shopper can see.

## Next steps

- [Architecture](../theme-reference/architecture.md): the folder layout and the fallback order
- [Gotchas](../theme-reference/gotchas.md): symptoms, causes and fixes
