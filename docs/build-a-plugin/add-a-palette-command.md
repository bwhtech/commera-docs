---
title: "Step 12: Add a palette command"
---
In this step, you add a **Sync Qikink orders** command to the search palette in `/commera`. Staff press Cmd+K (Ctrl+K on Windows and Linux), type "qikink", and run the status sync from any page. You also look at the **Settings** row in the Qikink sidebar group, which takes staff to the Qikink tab in one click.

Code for this step: [feat: add a sync qikink orders command to the palette](https://github.com/Rl0007/commera_qikink/commit/6dc8443)

## What you'll build

- `commera/commands/sync-orders/index.vue`, a row in the palette's **Plugins** group.
- Nothing new for the sidebar: `commera/plugin.config.ts`, the **Settings** row in the Qikink sidebar group, is explained here.

The command calls `sync_open_orders` in `api.py`, the same method as the **Sync now** button from [Add a Qikink orders page](qikink-orders-page.md). You write no Python in this step.

## 1. Add the command

In `apps/commera_qikink`, run `bench commera add command sync-orders`. Replace the `commera/commands/sync-orders/index.vue` it writes with this, and delete the `sync_orders` stub it adds to `api.py`: this command calls `sync_open_orders`.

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

`keywords` lists extra words that match the command. The plugin's title always matches, so "qikink" is there only for clarity.

## 2. Return the toast text

Commera calls `method()` with no arguments, because a command runs outside a record. When the method returns a string, Commera shows it in the success toast. For the other fields and rules, see [Commands](../plugin-reference/dashboard-entries.md) in the reference.

`sync_open_orders` returns "Updated {0} orders from Qikink", so the toast shows the count:

```python
@frappe.whitelist(methods=["POST"])
def sync_open_orders() -> str:
	frappe.has_permission("Sales Order", "write", throw=True)
	return _("Updated {0} orders from Qikink").format(len(order_status.sync_open_orders()))
```

:::tip[Your pages are in the palette already]

Commera lists every plugin page in the palette's **Go to** group. Your **Qikink orders** page shows there with no command. Add a command only for something that a page link cannot do.

:::

:::note[Check the method's permission]

A command shows to every user who opens the palette. The `condition` only hides it. Keep the `frappe.has_permission` call in the method, because any user can call a whitelisted method directly.

:::

## 3. The Settings row in the sidebar

The sidebar shows one row per page. A row that only runs a function on click, with nothing of its own to draw, does not get a folder. It goes in `commera/plugin.config.ts`. You have this file already: `bench commera add settings` wrote it in [Add settings](add-settings.md), with the **Settings** row. Open it:

```ts
import { definePlugin } from '@commera/plugin-kit';

export default definePlugin({
	sidebar: [
		{
			name: 'settings',
			label: 'Settings',
			icon: 'settings',
			order: 9,
			run: ({ openSettings }) => openSettings(),
		},
	],
});
```

`run` gets `openSettings`, `navigate`, `openUrl` and `toast`. `openSettings()` with no argument opens the Qikink tab from [Add settings](add-settings.md). `order: 9` keeps the row after the pages. The build reads `name`, `label`, `icon` and `order` into the manifest and ships the file as `plugin.config.js`, so keep it to plain data: it may import only `definePlugin` from `@commera/plugin-kit`. For `requires`, `condition` and the other `run` helpers, see [Sidebar actions](../plugin-reference/dashboard-entries.md) in the reference.

With two rows, the **Qikink orders** row becomes a **Qikink** group that holds **Qikink orders** and **Settings**.

## Check it works

1. Run `bench build --app commera_qikink`.
2. Reload `/commera`. Under **Plugins**, the sidebar shows a **Qikink** group with **Qikink orders** and **Settings**. Click **Settings**: the Qikink tab in **Settings** opens.
3. Press Cmd+K.
4. Type `qikink`. The **Go to** group shows **Qikink orders**, and the **Plugins** group shows **Sync Qikink orders** with the suffix **Qikink**.
5. Click **Sync Qikink orders**. The palette closes, and a toast shows "Updated … orders from Qikink".

<picture>
  <source srcset="../images/plugin-palette-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/plugin-palette.png" alt="The search palette with qikink typed, showing Qikink orders under Go to and Sync Qikink orders under Plugins">
</picture>

## Next steps

- [Step 13: Test and ship](test-and-ship.md)
- [Dashboard entries](../plugin-reference/dashboard-entries.md)
- [Compatibility](../plugin-reference/compatibility.md)
