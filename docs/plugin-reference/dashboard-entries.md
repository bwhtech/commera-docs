---
title: "Dashboard entries"
---
Your plugin adds pages, cards, actions, palette commands and a Settings tab to the Commera dashboard at `/commera`. You write each one as a Vue file. The build kit, `@commera/plugin-kit`, checks it and builds it. Commera draws the frame: the page header, the card title, the dialog and its buttons.

## Where your plugin shows up

Each folder under `commera/` fills one place in the dashboard. Most images show [Buy Links](https://github.com/bwhtech/commera_buy_links), a finished plugin that makes checkout links. For the places that Buy Links does not use, the images show Qikink, the plugin that the [tutorial](../build-a-plugin/what-you-will-build.md) builds, and [Gift Wrap](https://github.com/Rl0007/commera_gift_wrap).

### Sidebar

<picture>
  <source srcset="../images/plugin-place-sidebar-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-sidebar.png" alt="The Plugins group in the sidebar, with Links, Analytics and Settings under Buy Links">
</picture>

Your plugin gets one row under **Plugins**. With one page or one sidebar action, the row is that entry. With two or more, the row is a group named after your plugin that lists the pages first and then the sidebar actions. The group shows your logo. If your plugin has only one page and that page has its own `icon`, the group shows that icon. Folders: `commera/pages/<name>/index.vue`, `commera/plugin.config.ts` and `commera/plugin-icon.svg`. A sidebar action in `commera/plugin.config.ts` runs a function instead of opening a page, for example **Settings**.

### Plugin page

<picture>
  <source srcset="../images/plugin-place-page-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-page.png" alt="The Buy Links list page, with its title and the Create link button in the header">
</picture>

Commera draws the header. Your page sets the title, breadcrumbs and buttons with `usePage()`, and fills the rest. Folder: `commera/pages/<name>/index.vue`.

<picture>
  <source srcset="../images/plugin-place-detail-page-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-detail-page.png" alt="The page of one link, Rahul's New Year picks, with its tabs, products, discount and QR code">
</picture>

A page can also have a page for each record. This is `commera/pages/links/[...id].vue`.

<picture>
  <source srcset="../images/plugin-place-analytics-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-analytics.png" alt="The Buy Links analytics page, with clicks, orders, conversion and sales for the last 7 days">
</picture>

A plugin can have more than one page. This is `commera/pages/analytics/index.vue`.

### Order cards

<picture>
  <source srcset="../images/plugin-place-order-card-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-order-card.png" alt="The Buy link card in the right column of Rahul Agrawal's order">
</picture>

Your card goes in the right column of the order page, below Commera's cards. Folder: `commera/order/cards/<name>/index.vue`.

### Order actions

<picture>
  <source srcset="../images/plugin-send-action-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-send-action.png" alt="The More actions menu on an order, with Send to Qikink in the Plugins group">
</picture>

Your action is a row in the **Plugins** group of the **More actions** menu. Folder: `commera/order/actions/<name>/index.vue`.

### Action dialog

<picture>
  <source srcset="../images/plugin-place-dialog-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-dialog.png" alt="The Create buy link dialog, with the product filled in">
</picture>

An action with a template opens in a dialog. Commera draws the title, Cancel and the primary button, and your `index.vue` is the body. This one is a product action. Folder: `commera/product/actions/<name>/index.vue`.

### Failed delivery notice

<picture>
  <source srcset="../images/plugin-failed-delivery-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-failed-delivery.png" alt="An order page with the notice that Qikink couldn't process the order, and a Retry button">
</picture>

You do not write this one. When an event handler from `hooks.py` fails on every attempt, Commera shows this notice on the order with **Retry**.

### Product cards

<picture>
  <source srcset="../images/plugin-product-card-mapped-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-product-card-mapped.png" alt="The Qikink card on a product page, with a SKU for each size">
</picture>

Your card goes in the right column of the product page. Folder: `commera/product/cards/<name>/index.vue`.

### Product actions

<picture>
  <source srcset="../images/plugin-place-product-action-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-product-action.png" alt="The More actions menu on a product, with Create buy link in the Plugins group">
</picture>

Your action is a row in the **Plugins** group of the **More actions** menu, above **Open in ERPNext**. Folder: `commera/product/actions/<name>/index.vue`.

### Customer cards

<picture>
  <source srcset="../images/plugin-place-customer-card-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-customer-card.png" alt="The Gift wrap card in the right column of Rahul Agrawal's customer page">
</picture>

Your card goes in the right column of the customer page, below the address and note. This image shows the Gift Wrap plugin. Folder: `commera/customer/cards/<name>/index.vue`.

### Customer actions

<picture>
  <source srcset="../images/plugin-place-customer-action-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-customer-action.png" alt="The More actions menu on a customer, with Set default gift message in the Plugins group">
</picture>

Your action is a row in the **Plugins** group of the **More actions** menu. This image also shows the Gift Wrap plugin. Folder: `commera/customer/actions/<name>/index.vue`.

### Settings tab

<picture>
  <source srcset="../images/plugin-place-settings-tab-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-place-settings-tab.png" alt="Commera settings with the Buy links tab open under App plugins">
</picture>

Your tab is listed under **App plugins** in Settings. Folder: `commera/settings/index.vue`.

### Settings > Plugins

<picture>
  <source srcset="../images/plugin-plugins-list-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-plugins-list.png" alt="The Plugins list in Settings, with Qikink, Gift Wrap and Buy Links">
</picture>

**Settings > Plugins** lists each installed plugin, the number of things it adds and the number of failed deliveries. You do not write this page.

<picture>
  <source srcset="../images/plugin-plugin-detail-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-plugin-detail.png" alt="Buy Links in Settings > Plugins, with the storefront switch, what it adds and its recent deliveries">
</picture>

Click a plugin to see each thing the plugin adds and its recent deliveries. A failed delivery has **Retry**. Commera builds this from your folders.

A plugin with a storefront hook in `hooks.py`, `commera_storefront_include_js`, `commera_storefront_include_css` or `commera_storefront_blocks`, also gets a **Run on the storefront** switch here. Its scripts, styles and blocks load on store pages only while the switch is on. It starts off. Buy Links uses it for its popup:

<picture>
  <source srcset="../images/plugin-buylink-popup-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-buylink-popup.png" alt="The Buy Links popup over the store's home page">
</picture>

### Search palette

<picture>
  <source srcset="../images/plugin-palette-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-palette.png" alt="The search palette with qikink typed, showing Qikink orders under Go to and Sync Qikink orders under Plugins">
</picture>

Your pages show under **Go to**, your settings tab under **Settings**, and your commands under **Plugins**. Folder for a command: `commera/commands/<name>/index.vue`.

### Sidebar actions

A row after your pages in the plugin's sidebar group. It runs a function on click: open the plugin's settings tab, a dashboard route or a URL. File: `commera/plugin.config.ts`.

## Set up the plugin

Create a Frappe app, go into its folder and run `bench commera init`. It makes the app whose folder you are in a Commera plugin.

```bash
bench new-app my_app
cd apps/my_app
bench commera init
bench --site <site> install-app my_app
```

:::caution[Run it inside the app's folder]
From the bench folder itself, bench reads `init` as its own `bench init` and stops with `No such command 'commera'`.
:::

The command adds `required_apps = ["commera"]`, `commera_api_version = [1]` and `commera_plugin_title` to `hooks.py`. `commera_plugin_title` is the name Commera shows for your plugin: the sidebar group of a plugin with two or more pages or sidebar actions, **Settings → Plugins** and the search palette. A plugin with one page or one sidebar action shows that entry's `label` in the sidebar instead. It starts as your `app_title`. Without it, Commera uses `app_title`. It writes `package.json` and `my_app/api.py`, runs `yarn install`, and then writes `commera/vite.config.js`, `commera/plugin-icon.svg`, a starter page, and `commera/README.md`.

```
my_app/
├── package.json
├── yarn.lock                        # commit it
├── commera/
│   ├── vite.config.js
│   ├── pages/jobs/index.vue
│   ├── order/cards/status/index.vue
│   ├── order/actions/resend/index.vue
│   ├── settings/index.vue
│   ├── plugin-icon.svg
│   └── shared/                      # your own code
└── my_app/public/commera/           # build output, gitignored
```

The starter page calls `my_app.api.get_summary`. Delete both when you write your own page.

## Add a placement

Run `bench commera add <kind> <name>` inside your plugin's folder to add one placement with a starter that builds. A running dev server builds it and reloads the page.

| Kind | Writes |
| --- | --- |
| `page` | `commera/pages/<name>/index.vue`; with `--detail`, also `[...id].vue`, one record's view, which the list opens with `navigate('<name>/<id>')` |
| `order-card`, `product-card`, `customer-card` | `commera/<record>/cards/<name>/index.vue` |
| `order-action`, `product-action`, `customer-action` | `commera/<record>/actions/<name>/index.vue` and a whitelisted `<name>_<record>(name)` in your `api.py` |
| `settings` | `commera/settings/index.vue` (no name: one per plugin), and `commera/plugin.config.ts` with a **Settings** sidebar row, unless that file exists |
| `command` | `commera/commands/<name>/index.vue` and a whitelisted `<name>()` in your `api.py` |

The command never overwrites: it stops when the placement or the method already exists.

## Placements

`<name>` is 1 to 40 lowercase letters, digits and hyphens, and starts with a letter or a digit. It is also the URL slug.

| Folder under `commera/` | Where it shows | Required fields | Optional fields |
| --- | --- | --- | --- |
| `pages/<name>/index.vue` | `/commera/plugins/<app>/<name>`, plus a sidebar row | `label` | `icon`, `requires`, `condition`, `sidebar`, `order`, `fullscreen`, `collapseSidebar` |
| `{order,product,customer}/cards/<name>/index.vue` | A card on that record's page | `label` | `requires`, `condition`, `order` |
| `{order,product,customer}/actions/<name>/index.vue` | A row in that page's **More actions** menu | `label` | `icon`, `requires`, `condition`, `method`, `confirm`, `order` |
| `commands/<name>/index.vue` | A row in the search palette's **Plugins** group | `label`, `method` | `icon`, `keywords`, `requires`, `condition`, `confirm`, `order` |
| `settings/index.vue` | Your plugin's tab in **Settings** | `label` | `icon`, `requires`, `condition`, `doctype` |
| `plugin.config.ts` (one file, not a folder) | Sidebar actions: rows after your pages in the sidebar group | `name`, `label`, `run` | `icon`, `requires`, `condition`, `order` |

Order cards and actions get a Sales Order, product ones an Item, and customer ones a Customer.

## The plugin block

Each placement's `index.vue` starts with a plain `<script>` that holds one literal object:

```vue
<script>
export const plugin = {
	label: 'Print status',
	condition: 'my_app.conditions.order_has_jobs',
};
</script>

<script setup>
// the card's own code
</script>
```

| Field | Value |
| --- | --- |
| `label` | The text on the sidebar row, card title, menu row or tab |
| `icon` | Optional; without it the entry uses the plugin's icon (`commera/plugin-icon.svg`). A name from Commera's icon list, `commera/sdk/plugin_icons.json` in the Commera repo, for example `gift` or `printer`. Any other name fails the build |
| `requires` | A DocType name. Only users who can read it see the entry |
| `condition` | A dotted path to a function in your plugin that returns a bool. A page, command or settings condition takes no arguments. A card or action condition gets `(doctype, name)` |
| `sidebar` | Pages only. `false` hides the sidebar row |
| `fullscreen` | Pages only. `true` hides the dashboard's top bar and navigation. `'mobile'` does that only on a phone |
| `collapseSidebar` | Pages only. `true` opens the page with the dashboard sidebar collapsed |
| `order` | A number that sorts entries of the same kind |
| `method` | Actions and commands. A dotted path to a whitelisted method that Commera runs |
| `confirm` | Actions and commands. A question that Commera asks before it runs `method` |
| `keywords` | Commands only. Extra words that match the command in the palette |
| `doctype` | Settings only. A Single DocType that Commera draws as a form |

A condition that raises counts as `false`, and Commera writes an Error Log.

## Actions

An action has a template, which Commera opens in a dialog, or a `method`. Never both.

```vue
<script>
export const plugin = {
	label: 'Send to printer',
	icon: 'printer',
	method: 'my_app.api.send_order',
	confirm: 'Send this order to the printer?',
};
</script>
```

```python
import frappe
from frappe import _


@frappe.whitelist()
def send_order(name):
	frappe.has_permission("Sales Order", "write", doc=name, throw=True)
	...
	return _("Order {0} sent").format(name)
```

:::caution[The parameter is always called name]

Commera calls the method as `method(name=<record name>)`, whatever the record is. Write `def send_order(name)`, not `def send_order(sales_order)`. A returned string shows in the success toast. Any other return value shows "<label> done". Call `frappe.throw` to show an error.

:::

## Commands

A command is a row in the search palette that runs one method. Staff open the palette with Cmd+K (Ctrl+K on Windows and Linux). The plain `<script>` is the whole file. The build refuses a command with a `<template>` or a `<script setup>`.

```vue
<script>
export const plugin = {
	label: "Sync Qikink orders",
	icon: "refresh-cw",
	keywords: ["qikink", "print"],
	method: "commera_qikink.api.sync_open_orders",
};
</script>
```

- Commera calls `method()` with no arguments, after the `confirm` dialog if you set `confirm`.
- A returned string shows in the success toast. Any other return value shows "<label> done". Call `frappe.throw` to show an error.
- `condition` takes no arguments, like a page condition. When it returns `False`, the command does not show.
- The palette lists your plugin's pages under **Go to** without a command. Add a command only for work that a page link cannot do.

`condition` only hides the row. Any user can still call the whitelisted method, so check permissions in the method. The tutorial step [Add a palette command](../build-a-plugin/add-a-palette-command.md) builds this command.

## Sidebar actions

Folders hold everything that draws UI. A sidebar row that draws nothing of its own, and only runs a function on click, goes in one file, `commera/plugin.config.ts` (or `.js`). The rows show after your pages in the plugin's sidebar group.

```ts
import { definePlugin } from '@commera/plugin-kit'

export default definePlugin({
	sidebar: [
		{ name: 'settings', label: 'Settings', icon: 'settings', order: 9, run: ({ openSettings }) => openSettings() },
		{ name: 'help', label: 'Help', icon: 'book-open', run: ({ openUrl }) => openUrl('https://example.com/help') },
	],
})
```

- `name` is the entry's stable key: 1 to 40 lowercase letters, digits and hyphens. `label` and `run` are required. `icon`, `order`, `requires` and `condition` work as they do in a `plugin` block, and `condition` takes no arguments, like a page condition.
- `run` gets one argument with `openSettings(tab)`, `navigate(to)`, `openUrl(url)` and `toast`. `openSettings()` opens your plugin's own tab in **Settings** (General if you have none); `openSettings('payments')` opens a Commera tab. `navigate(to)` resolves like a link against `/commera/plugins/<app>/`. `openUrl(url)` opens a new tab.
- The build reads the fields into the manifest and ships the file as one module, `plugin.config.js`. It runs the file in Node to read them, so keep it to plain data: the file, and anything it imports, may import only `definePlugin` from `@commera/plugin-kit`, and its top-level code runs at build time.
- Put work that takes time in a whitelisted method and reach it from a page. A sidebar action is for a click that opens something.

A `sidebar/<name>/index.vue` folder fails the build: sidebar actions live only in `plugin.config.ts`. The tutorial step [Add a palette command](../build-a-plugin/add-a-palette-command.md) adds the **Settings** row.

## Settings tab

A settings tab has a template, or a `doctype`. Never both.

```vue
<script>
export const plugin = { label: 'Printer', icon: 'settings', doctype: 'My App Settings' };
</script>
```

With `doctype`, Commera draws each field of the Single as a row that saves itself. A mandatory field shows a `*`, and a row cannot clear it. Each row saves alone, so other mandatory rows can still be blank. Your `validate` must allow blanks, and your code must check the values before it uses them. A blank Password row keeps the stored secret.

## Composables

Import these from `@commera/admin`.

| In | Use | To |
| --- | --- | --- |
| a page | `usePage()` | `setTitle(text)`, `setBreadcrumbs([{ label, to }])`, `setActions([{ label, icon, variant, onClick, loading, disabled }])`. Each takes a value, a ref or a getter. Past two actions, the rest fold into a menu |
| a card | `useCard()` | `hide()`, `show()`, `setHidden(bool)`. Hiding during setup never shows an empty card |
| an action | `useAction()` | `setPrimary({ label, disabled, loading })`, `onSubmit(async () => …)`, `close(result)`. Return to close. Return `{ reload: true }` to reload the record. Throw to keep the dialog open with the error under the form |
| all | `usePlugin()` | `plugin`, `path`, `query`, `record` (`{ doctype, name }` on cards and actions), `reload()`, `navigate(to)`, `openSettings(tab)`, `toast`, `__`. `openSettings()` opens your plugin's own Settings tab; `openSettings('payments')` opens a Commera tab |

`navigate(to)` and a breadcrumb's `to` resolve against `/commera/plugins/<app>/`. `'jobs/JOB-1'`, `'../'` and `'/orders/SO-1'` all work.

`@commera/admin` also exports `EmptyState`, `ListPagination`, `ListSkeleton`, `ResponsiveButton`, `StatusBadge`, `money`, `shortDate` and `usePolling`.

### Call your methods

Use `useMethodRead` for reads and `useMethodAction` for writes. Point them at a whitelisted method by its full dotted path.

```js
import { usePlugin, useMethodAction, useMethodRead } from '@commera/admin';

const { record, toast } = usePlugin();
const jobs = useMethodRead('my_app.api.get_jobs', {
	params: () => ({ sales_order: record.value.name }),
});
const send = useMethodAction('my_app.api.send_order');

async function sendOrder() {
	try {
		toast.success(await send.submit({ name: record.value.name }));
		jobs.reload();
	} catch {
		// Commera has already shown the error as a toast.
	}
}
```

- `useMethodRead` sends a GET request and loads on mount. Frappe does not commit a GET request, so never write data in a read method.
- `useMethodAction` sends a POST request when you call `submit(params)`. `submit` resolves to the method's return value, and throws on an error. Catch it, or the code after it does not run and the browser logs an unhandled error.
- Both show a toast for an error. Inside an action dialog, `useMethodAction` does not. Do not catch the error in `onSubmit`: the dialog stays open and shows it under the form.

## Plugin logo

Put an optional `commera/plugin-icon.svg` next to `pages/`. `bench commera init` writes a placeholder there: the Commera logo in violet, orange, blue or green. The colour is picked at random when the file is written, and running `bench commera init` again never changes it. Replace it with your own logo. It is the icon of everything your plugin adds: the sidebar, **Settings**, the search palette and **More actions** rows. An entry with its own `icon` shows that one instead, and a plugin with only one page shows that page's `icon` in the sidebar when it has one. Without `plugin-icon.svg`, the sidebar row uses the first page's `icon`.

Commera shows the logo as it is, in its own colours, in light and dark mode. Pick colours that read on both. A `currentColor` in the file draws black.

## Styling

Use any frappe-ui or Tailwind class, including arbitrary values such as `min-w-[60rem]`. Your plugin ships no CSS of its own: Commera compiles your classes into the dashboard's one stylesheet, so they always sort the way Tailwind expects next to the dashboard's own classes.

- While you work, the dashboard's `yarn dev` adds a new class as soon as you save.
- In production, a new class is styled after `bench build --app commera` or `bench build`. Your plugin's own `bench build --app my_app` still builds, and warns which classes are waiting for the Commera build.

## Build checks

The build reports all folder and `plugin` problems together.

| Check | Example that fails |
| --- | --- |
| An `index.vue` with `plugin` outside a placement | `ordr/cards/status/index.vue` |
| A placement `index.vue` without a `plugin` block | `pages/jobs/index.vue` with only a template |
| A `<name>` that is not a slug | `pages/Print_Jobs/` |
| A value that is not a literal | `label: t('Jobs')`, `...base` |
| Another statement in the plain `<script>` | `import x from './x'` |
| An unknown, missing or wrong field | `sidebr: false`, no `label`, `sidebar` on a card |
| An action or settings tab with both or neither of a template and `method`/`doctype` | |
| A sidebar action in a folder instead of `plugin.config.ts` | `sidebar/settings/index.vue` |
| A `plugin.config.ts` item without `name`, `label` or `run`, or a file that imports anything but `@commera/plugin-kit` | `import { toast } from 'frappe-ui'` |
| An icon that is not in the list | `icon: 'printr'` |
| A dotted path outside your plugin | `condition: 'frappe.client.get_list'` |
| A frame that the dashboard draws | importing `AppPageHeader`, `PageBody` or `PluginCard` |
| A frappe-ui resource that calls Frappe's v1 API | `createResource`, `createListResource`, `createDocumentResource`, `useCall`, `useList`, `useDoc`, `useDoctype`, `useNewDoc`, `frappeRequest`, `call` |
| An `plugin-icon.svg` that is not a plain SVG | over 20 kB, a `<script>`, an `on*` attribute |
| A `<style>` block or a stylesheet import | `<style>.x { color: red }</style>` |
| A name that the shared modules do not export | `import { Foo } from 'frappe-ui'` |
| A subpath that is not shared | `import { TextEditor } from 'frappe-ui/editor'` |


The class, export and icon checks read the files that the Commera dashboard build writes. Build Commera before you build your plugin.

## Develop

1. Build Commera one time.
2. Turn on developer mode on your site.
3. Run `yarn dev` in `apps/commera/dashboard`. `yarn dev` in `apps/commera` starts the same server.
4. Open `/commera` on port 8080 with your site's host name, for example `http://my.site:8080/commera`, and log in there.

The dev server loads your plugin's `.vue` files from source. When you save a file, the page changes in place, without a reload. Your plugin has no `yarn dev` of its own.

Each save also runs `yarn build` in your plugin's folder, so the checks above run while you work. A failed check shows in the browser's error overlay. A new placement folder, or a changed `plugin` field, reloads the page. The build reads the folders on disk: a placement folder that you rename or move stays a live entry until you delete it.

For production, run `bench build --app my_app`. `bench build --app commera` also builds every installed plugin, after the dashboard. If one plugin fails, the others still build, and the command ends with an error that names it.

:::note[When bench build fails]

`bench build --app my_app` hides the kit's message under a Python traceback that ends in `CalledProcessError`. Run `yarn build` in your plugin's folder to see the check that failed.

:::

## Next steps

- [SDK](sdk.md)
- [Compatibility](compatibility.md)
- [Testing](testing.md)
