---
title: "Tell other apps about your orders"
---
A webhook sends a message to another app as soon as something happens in your store, such as a new order.

Meera uses an app for her accounts. Each time someone places an order, Commera tells that app about it.

## Before you start

The other app must be able to receive webhooks. Look in its settings or ask its support team for a **webhook URL**. This is a web address that starts with https://.

If no app has asked you for this, you do not need it.

## Add a webhook

1. In the sidebar, click your store name at the top, then **Settings**. Click **Webhooks**, then **Add webhook**.

2. Paste the address from the other app into **Endpoint URL**.

3. Under **Events**, tick what the app needs to know, such as **Order placed** and **Order shipped**.

   <picture>
     <source srcset="../images/settings-add-webhook-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/settings-add-webhook.png" alt="A webhook for new and shipped orders">
   </picture>

4. Click **Add webhook**.

5. Click the copy button next to **Signing secret**. Paste it into the other app, if it asks for one. The app uses it to make sure that the messages really come from your store.

:::caution[Keep the signing secret private]
Treat it like a password. If someone else sees it, click **⋯**, then **Rotate secret**, and paste the new one into the other app.
:::

## Check it worked

Click **Send test**. You see "Test event sent".

<picture>
  <source srcset="../images/settings-webhook-test-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/settings-webhook-test.png" alt="The Send test button for the new webhook">
</picture>

Then open the other app and check that the test arrived. To see every message that Commera sent, click **Logs**.

## Good to know

**If the other app does not answer, Commera tries again.** It tries five more times, over about 9 hours.

**Commera can turn a webhook off.** This happens after 10 failed tries in 24 hours. Fix the problem with the other app first, then click **Turn back on**.

**To send a message again**, click **Logs**, choose it, and click **Replay**.

**Order messages contain your customers' details**, such as names, addresses, and phone numbers. Send them only to apps you trust.

## Next

[What automations do](../automations/what-automations-do.md)
