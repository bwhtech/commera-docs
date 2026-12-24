---
title: "Ship it"
---
Move the theme to another site, and learn why a page your client has published does not change when you edit its layout file.

## Move the theme to another site

Everything you wrote is in the app: the section files, the layouts, the photos, the built CSS and the Diwali Settings doctype. So you move the app.

1. Commit the app. Add `package.json` and the built stylesheet, `public/themes/diwali/tailwind.output.css`. Do not add `node_modules`, because the app's `.gitignore` already leaves it out. Push the app to your Git host.

2. On the other bench, get the app and install it on the site:

   ```bash
   bench get-app <your-repo-url>
   bench --site shop.example.com install-app acme_themes
   ```

   `install-app` makes the Diwali theme and the Diwali Settings doctype on the new site. The new site has no saved pages, so it shows your layout files. It still runs its old theme.

3. Open `/commera` on the new site and finish its setup.

4. Open **Storefront**, then **Themes**, and click **Switch Theme** next to Diwali. Click **Switch Theme** again to confirm.

5. On the **Home** page, click **Publish store**. Until then, visitors see "We're getting the store ready."

   When you change the app later, run `bench --site shop.example.com migrate` on each site to bring it up to date.

The new site shows your theme as you wrote it, with your defaults. **Festive picks** stays hidden until the site has products on sale. The new site does not have the client's work, because that is not in the app. See the next part.

## Where the client's work lives

| What | Where it is saved |
| --- | --- |
| Your section files, layouts, photos, CSS and setting defaults | In your app, in Git |
| A page the client saved or published in the editor | In the site, as a **Theme Layout** record. The home page is called `Diwali-index`. |
| Brand Colour, fonts and the other Theme settings the client saved | In the site, in the Diwali Settings record |
| Photos the client uploaded | In the site's files |

## A published page hides your layout file

The layout file, `layouts/index.json`, is only the starting point. When your client publishes a page, their version is used from then on.

Try it. The client has published the home page, with the heading "Wear the lights this Diwali." Open `layouts/index.json` and change the hero's settings:

```json
"settings": { "heading": "Edited in the file.", "background": "warm" },
```

Load the store:

```bash
curl -sL http://127.0.0.1:8000/ | grep -o 'Wear the lights this Diwali\.\|Edited in the file\.\|Light up the festival in something new\.' | head -1
```

```
Wear the lights this Diwali.
```

Your change is not there. The client's published page wins.

To see your file again, delete the saved page:

```bash
bench --site dev.localhost execute frappe.delete_doc --args "['Theme Layout', 'Diwali-index']"
```

Load the store again:

```
Edited in the file.
```

The store now follows your file. This deletes the client's edits to that page, so ask first.

:::caution[Edit the file only before the client starts]
After a client publishes a page, changes to its layout file do not reach them. Changes to a section's `.html` and to its settings list still do, because the client's saved page only holds values. A new setting shows its `default`. A new section is in **Add section**, and the client adds it themselves.
:::

The same is true of `header_group.json` and `footer_group.json`.

## What you did

You started from Commera Standard and made it your Diwali theme. You changed the hero, added three sections, and set the colours and fonts. Your client opened the editor and made it theirs: their words, their photos and their colour.

<picture>
  <source srcset="../images/section-theme-client-result-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/section-theme-client-result.png" alt="The store as the client left it: a pink hero with the heading Wear the lights this Diwali and a plum sale banner with two offers and photos">
</picture>

## Next steps

- [Section reference](section-reference.md)
- [What you will build](what-you-will-build.md)
