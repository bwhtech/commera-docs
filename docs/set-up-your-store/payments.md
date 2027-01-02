---
title: "Connect a payment gateway"
---
Choose how customers pay you: online, with cash on delivery, or both.

Meera starts with cash on delivery, because many of her customers in Jagdalpur like it. She will add Razorpay when her account is ready.

## Turn on cash on delivery

1. Click your store name at the top left, click **Settings**, then **Payments**.

2. Check that **Offer cash on delivery** is on. It is already on in a new store. If you do not want it, turn it off.

3. To add a small charge on small orders, fill in **COD charge** and **Apply COD charge up to**. Meera charges ₹49 on orders up to ₹999. Leave the second box at **0** to never charge it.

<picture>
  <source srcset="../images/setup-payments-payments-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/setup-payments-payments.png" alt="The Payments settings, with cash on delivery turned on">
</picture>

Leave **Charge account** as it is. Commera fills it in for you, so the charge is recorded in the right place in your accounts.

## Take online payments

You need an account with a payment company first, such as Razorpay or Stripe.

1. On the same page, turn on the company you use. Its own page opens.

   <picture>
     <source srcset="../images/setup-payments-razorpay-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/setup-payments-razorpay.png" alt="The Razorpay page, waiting for its keys">
   </picture>

2. Copy the keys from your account with that company, and paste them here. Razorpay asks for a **Key ID** and a **Key Secret**. You can leave **Webhook Secret** empty. Without it, your store asks Razorpay about unfinished payments every hour. With it, Razorpay tells your store right away.

3. Keep **Test Mode** on while you try it. No real money moves.

4. Click **Save and turn on**.

When you are ready to take real payments, turn off **Test Mode** and use your live keys.

## Check it worked

Add a product to your cart and go to checkout. The ways to pay that you turned on show under **Payment**.

<picture>
  <source srcset="../images/setup-test-order-checkout-payment-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/setup-test-order-checkout-payment.png" alt="Cash on Delivery at checkout">
</picture>

## Good to know

**Never share your Key Secret.** Anyone who has it can use your payment account.

**The keys are different for each company.** See the [BWH Payments docs](https://docs.bwh.tech/bwh-payments) to find yours.

## Next

[Set up shipping](shipping.md)
