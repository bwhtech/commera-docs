---
title: "Go live on your domain"
---
Give Pilot its own address with HTTPS, and keep it running after you close the terminal.

## Before you start

- Finish [Install Pilot](install-pilot.md).
- Your `pilot` address must already point at your server. See [What you need](what-you-need.md).

## Steps

1. In the same terminal, still as the `frappe` user, run this with your own address and email:

   ```bash
   pilot -b commera setup production --admin-domain pilot.example.com --tls --letsencrypt-email you@example.com
   ```

   Pilot gets a free HTTPS certificate from Let's Encrypt and renews it for you.

2. Open `https://pilot.example.com` in your browser.

3. Type the Admin password you chose and click **Continue**.

   <img src="../images/commera-self-host-sign-in.png" alt="The Pilot sign in page" width="404">

4. Pilot offers to connect GitHub and storage. Click **Finish later**. You don't need GitHub for Commera, and you set up storage in [Back up and update](back-up-and-update.md).

## Check it worked

You see the **Sites** page, and the address starts with `https`. You can now close the terminal.

## If it doesn't work

:::note[The certificate fails]
Check that `pilot.example.com` points at your server and that ports 80 and 443 are open. Then run the command again.
:::

:::note[You see "pilot: command not found"]
Run `su - frappe` first. Pilot is installed for the `frappe` user, not for `root`.
:::

:::caution[Protect Pilot]
Anyone who signs in to Pilot controls your whole server. Don't share the password.
:::

## Next

[Create your store](create-your-store.md)
