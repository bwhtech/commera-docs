---
title: "Hand it to your client"
---
Every setting in your `.json` files is a field in the theme editor. This page shows what your client sees, so you know what to tell them.

<picture>
  <source srcset="../images/section-theme-json-to-form-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/section-theme-json-to-form.png" alt="The Offer block of the sale banner: each setting in the JSON file on the left is joined by a line to the field it makes in the editor on the right">
</picture>

On the left is the `offer` block from `sale_banner.json`. On the right is the form the editor makes from it.

- `name` is the heading of the form.
- Each setting is one field. `label` is the name above it, and `type` says what kind of field it is: `image` makes an **Upload** button, `textarea` makes a box for a few lines, and `text` and `url` make one line.
- The `default` (not shown in the picture) is what the field holds until the merchant types something else.

You wrote no form code. Add a setting to the file and the field is there when you reload the editor.

## What your client does

Your client needs a login to `/commera`. Then:

1. Open **Storefront**, then **Themes**, and click **Customize** next to **Diwali**.

   <picture>
     <source srcset="../images/section-theme-themes-list-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/section-theme-themes-list.png" alt="The Themes page with Diwali as the live theme">
   </picture>

2. Add a section. Click **+** next to **Home page**. Your sections are in the list, in the groups you gave them with `category`.

   <picture>
     <source srcset="../images/section-theme-add-section-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/section-theme-add-section.png" alt="The Add section list, with Offer tiles and Sale banner under Banners and Festive picks under Products">
   </picture>

3. Change the words. Click **Hero** in the list on the left. The form on the right has the fields from `hero.json`. The preview changes as they type. The **Background** drop-down is the `select` you made.

   <picture>
     <source srcset="../images/section-theme-hero-edit-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/section-theme-hero-edit.png" alt="The Hero form with the heading changed and the Background set to Blush; the preview shows a pink hero">
   </picture>

4. Swap a photo. Click the arrow next to **Sale banner**, then click **Offer 2**. Under **Image**, click **Upload** and choose a photo from the computer. After the upload, the button says **Replace**.

   <picture>
     <source srcset="../images/section-theme-offer-2-photo-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/section-theme-offer-2-photo.png" alt="The second Offer with a dress photo uploaded; the preview shows the photo in the offer">
   </picture>

5. Compare desktop and mobile. In the bar under the preview, click the third icon, **Desktop and mobile**.

   <picture>
     <source srcset="../images/section-theme-desktop-and-mobile-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/section-theme-desktop-and-mobile.png" alt="The editor showing the desktop preview and the phone preview side by side">
   </picture>

6. Click **Save draft**. The badge at the top says **Draft saved**, and shoppers do not see the changes yet. Then click **Publish**, and **Publish page** to confirm. With unsaved changes, that button says **Save and publish**. The changes are on the store.

   <picture>
     <source srcset="../images/section-theme-after-publish-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/section-theme-after-publish.png" alt="The editor after Publish: the badge says Published and a message says Published to your store">
   </picture>

## Colours and fonts are separate

Colours and fonts are not in a section. The client opens **Theme settings**, at the bottom left, and changes **Brand colour** or a font. This panel has its own **Save theme settings** button at the bottom, apart from **Save draft** and **Publish** at the top.

<picture>
  <source srcset="../images/section-theme-theme-settings-saved-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/section-theme-theme-settings-saved.png" alt="Theme settings with Brand colour changed to a plum colour; the preview buttons and sale banner are plum">
</picture>

The change reaches the store as soon as you click **Save theme settings**. **Publish** is not needed.

:::note[Theme settings need the live theme]
The panel is for the live theme. If the theme is not live, the panel says "Switch to Diwali to edit its theme settings."
:::

## What to tell your client

- **Save draft** keeps a draft. **Publish** makes it live.
- Colours and fonts have their own **Save theme settings** button, and need no **Publish**.
- Photos they upload are kept on the site. They are not in your app.
- Their changes stay on their site. If you change a section file later, a page they have published does not pick it up. [Ship it](ship-it.md) explains why.

## Next steps

- [Ship it](ship-it.md)
- [Section reference](section-reference.md)
