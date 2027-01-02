---
title: "Sell gift cards"
---
Let customers buy a gift card in your store, and pay with it later.

Meera wants to sell gift cards before Diwali. Rahul can buy one for himself or send it to a friend by email.

## Before you start

Customers need a way to pay online, because a gift card cannot be bought with cash on delivery. [Connect a payment gateway](../set-up-your-store/payments.md) first.

## Turn on gift cards

1. In the sidebar, click **Gift cards**, then **Open settings**.

2. Turn on **Enable gift cards**. It saves by itself.

   <picture>
     <source srcset="../images/gift-cards-settings-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/gift-cards-settings.png" alt="The gift card settings, with the switch to turn them on">
   </picture>

3. To make cards run out after some time, change **Default expiration policy** from **Never expires** to **Expire after duration**. Then choose how long.

You can leave the other settings as they are. Commera sets up the accounts under **ERPNext accounting** for you.

## Create the gift card

1. On the **Gift cards** page, click **Create gift card product**.

2. Type a **Title**, such as "Meera Store Gift Card".

3. Under **Denominations**, type the amounts customers can choose. Meera uses ₹500, ₹1,000, ₹2,000, and ₹5,000. Click **Add denomination** for one more.

4. Turn on **Publish on storefront**, then click **Create product**.

   <picture>
     <source srcset="../images/gift-cards-create-product-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/gift-cards-create-product.png" alt="The new gift card, with four amounts">
   </picture>

To help customers find it, add the **Gift Cards** collection to your menu. See [Group products in collections](../products/collections.md).

## How a customer buys one

1. Rahul opens the gift card in your store and chooses an amount.

2. Under **Who is it for?**, he chooses **Me** or **Someone else**. For someone else, he types their email. He can also add a message and choose the day to send it.

3. He adds it to the cart and pays online. The code arrives by email.

<picture>
  <source srcset="../images/gift-cards-store-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/gift-cards-store.png" alt="The gift card in Meera's store">
</picture>

## How a customer pays with one

1. Rahul types the code in **Code or gift card**, in the cart or at checkout.

2. He clicks **Apply**. The amount comes off what he has to pay.

<picture>
  <source srcset="../images/gift-cards-cart-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/gift-cards-cart.png" alt="A ₹1,000 gift card used on a ₹2,599 shirt">
</picture>

If the card does not cover the whole order, he pays the rest online. He cannot pay the rest with cash on delivery. Any money left on the card stays there for next time.

## Check it worked

Open your store's product page, for example `yourstore.com/products`, in a private browser window. The gift card is there. Open it to see the amounts you chose.

## What you see in Orders

An order with only gift cards has nothing to pack. It does not wait in **To ship**. The **Shipping** column shows one of these instead:

| Status | What it means |
|---|---|
| **Issued** | The gift card is ready, and its email is on the way. |
| **Sent** | The email with the code has gone out. |
| **Scheduled** | The email goes out on the day the customer chose. |
| **Not sent** | The email did not go out. Open the gift card, check the email address, and send it again. |

If the order also has a shirt, you pack and ship the shirt as usual.

## Good to know

**Gift cards have no tax.** The tax is charged when the customer spends the card. You do not need to set this up.

**Customers can check their balance.** Tell them to open **/gift-cards/balance** on your store and type their code.

**Turning gift cards off stops the cards you already sold.** Customers cannot use them until you turn gift cards on again.

## Next

[Give and manage gift cards](give-and-manage-gift-cards.md)
