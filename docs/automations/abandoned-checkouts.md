---
title: "Win back abandoned checkouts"
---
Send a reminder to shoppers who started to check out but did not finish.

Rahul adds a pair of jeans to his cart, types his email at checkout, and then gets a phone call. He never comes back. With this turned on, he gets one email with a button that takes him back to his cart.

## Steps

1. Click your store name at the top left, click **Settings**, then **Checkout**.

2. Scroll to **Abandoned checkout emails** and turn on **Send abandoned checkout emails**.

   <picture>
     <source srcset="../images/automations-abandoned-settings-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-abandoned-settings.png" alt="Abandoned checkout emails turned on">
   </picture>

3. In **Send to**, choose who gets the reminder:

   - **Email subscribers**: only shoppers who signed up for your emails.
   - **Anyone at checkout**: everyone who typed an email at checkout.

   Some countries only let you email people who agreed to it. If you are not sure, keep **Email subscribers**.

4. In **Send after**, choose how long to wait: 1, 6, 10 or 24 hours. Meera keeps **10 hours (recommended)**.

Your choices are saved as you make them. There is no Save button.

## See the email first

1. On the same page, click **Customize email**.

2. Read the email shown on the page.

3. Click **Send test email** to send it to yourself.

<picture>
  <source srcset="../images/automations-abandoned-email-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/automations-abandoned-email.png" alt="The abandoned checkout email, with the Send test email button">
</picture>

## Check it worked

Go to **Automations**. **Abandoned checkout recovery** is switched on. About 10 to 15 minutes after a shopper leaves checkout, a new line appears in its **Runs**, marked **Waiting**. It shows a code such as ABCH-00001, not the shopper's name.

## Who does not get a reminder

The email is skipped when:

- the shopper has already placed the order
- they unsubscribed
- they already got a reminder recently
- everything in their cart is out of stock

## Good to know

**When a checkout counts as abandoned.** The shopper must have typed their email and then done nothing for 10 minutes. Your **Send after** time starts from there.

**Changing the steps.** Click **Edit workflow** to open it in the editor. If you change the steps there, **Send to** and **Send after** disappear from this page, and you change them in the editor instead.

## Next

[Build your own automation](build-your-own.md)
