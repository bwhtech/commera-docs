---
title: "Create your store"
---
Create a site with Commera on it, then answer a few questions about your shop.

## Before you start

- Finish [Go live on your domain](go-live.md).
- Your store's address, such as `shop.example.com`, must already point at your server.

## Create the site

1. In Pilot, go to **Sites** and click **New site**.

2. In **Site name**, type your store's full address, such as `shop.example.com`.

3. In **Search apps to add**, type "Commera" and click it. You don't need to pick ERPNext or Builder. Pilot adds them for you.

   <img src="../images/commera-self-host-new-site.png" alt="The New site box with shop.example.com and the Commera app added" width="666">

4. Click **Create shop.example.com**.

Pilot shows each step as it works. This takes several minutes.

<img src="../images/commera-self-host-creating-store.png" alt="Pilot creating the site and installing the apps" width="944">

When it finishes, your site's page opens.

## Open Commera

1. Click **Setup site** at the top right.

   <img src="../images/commera-self-host-store-page.png" alt="The site page with the Setup site button" width="944">

2. Your empty storefront opens, and you are signed in. Add `/commera` to the address, such as `https://shop.example.com/commera`.

3. Type your name and click **Continue**.

4. Fill in **Your store**. **Store name** and **Country** are required. The country also sets your currency and time zone.

   <img src="../images/commera-self-host-store-details.png" alt="Your store, with the name Meera Store, Fashion and India chosen" width="440">

5. Click **Create store**.

:::caution[Check the country and currency]
Your accounts are created from these answers. Check them before you click **Create store**.
:::

## Set up email

Your store needs an email account to send order confirmations.

1. In Pilot, click **Pilot** at the top left, then **Settings**. Open **Mail**.

2. Fill in the **Email address**, **Outgoing server** and **Password**. Your email provider gives you these. They are often called SMTP details.

   <img src="../images/commera-self-host-mail.png" alt="The Mail settings with an orders address and an outgoing server" width="766">

3. Click **Save changes**. Pilot tests the account first and tells you if something is wrong.

## Check it worked

Commera opens on **Home** with the **Set up your store** list. Your store is private until you publish it.

:::note[Your store opens without HTTPS]
The address was probably not pointing at your server yet. Once it is, open the site in Pilot, go to **Settings**, and use **Enable SSL**.
:::

## Next

Add products, payments and shipping: [Welcome to Commera](../set-up-your-store/welcome.md)

Before you open your store, set up backups: [Back up and update](back-up-and-update.md)
