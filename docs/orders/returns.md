---
title: "Take back returned items"
---
Choose how long customers can return items, and put returned items back in stock.

The shirts and jeans are the wrong size for Rahul. He asks for a return from his order page, and sends everything back to Meera.

A return has two parts. First you take the items back, which is this page. Then you [give the money back](refunds-and-cancellations.md).

## Choose how long customers have

1. Click your store name at the top left, click **Settings**, then **Checkout**.

2. In **Return window (days)**, type the number of days. Meera uses **7**.

<picture>
  <source srcset="../images/orders-checkout-settings-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/orders-checkout-settings.png" alt="The checkout settings, with the return window">
</picture>

The days are counted from the delivery date, and the last day is included. Rahul's order was delivered on 23 December, so he can return it until 30 December. Type **0** to turn off online returns.

## How a customer asks for a return

1. Rahul signs in to your store and opens his order.

2. He clicks **Return items**.

3. He ticks the items and clicks **Request return**. He can also pick a reason and add a note.

<picture>
  <source srcset="../images/orders-return-request-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/orders-return-request.png" alt="Rahul asking to return his order">
</picture>

Rahul's page tells him that his request has been sent to you for review. Commera does not send him pickup or drop-off details. To send them, open the order, click **⋯** at the top right, then **Email customer**.

## Take the items back

1. Open the order. The return shows under the package as **Review return draft**.

   <picture>
     <source srcset="../images/orders-return-draft-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-return-draft.png" alt="Rahul's order with the return waiting for review">
   </picture>

2. Wait until the items reach you, and check them.

3. Click **Review return draft**. It opens in ERPNext, the system that keeps your stock and accounts.

4. Check the items and quantities. They show with a minus sign because they are coming back.

5. Click **Submit**, then **Yes**.

   <picture>
     <source srcset="../images/orders-submit-return-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-submit-return.png" alt="The return in ERPNext, with the Submit button">
   </picture>

ERPNext may show a message about a credit note. This is normal, and you can close it.

## Check it worked

The order shows **Returned**, the items are back in stock, and Rahul gets an email saying you have received them.

## Start a return yourself

Use this when a customer calls you or brings the items to your shop.

1. Open the order, click **⋯** at the top right, then **Return items**.

   <picture>
     <source srcset="../images/orders-order-menu-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-order-menu.png" alt="The order menu with Return items and Refund">
   </picture>

2. Type how many of each item came back, and the reason.

3. Click **Create return draft**.

4. Follow the steps in **Take the items back** above.

**Return items** only shows while the return window is open. After that, or if the window is **0**, ask the person who looks after your ERPNext to record the return.

## Good to know

**A return does not send money.** You do that yourself in the next step.

**A customer who checked out as a guest can still ask for a return.** They sign in with the same email they used for the order. No password is needed, because they get a code by email.

## Next

[Refund or cancel an order](refunds-and-cancellations.md)
