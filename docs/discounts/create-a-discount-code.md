---
title: "Create a discount code"
---
Make a code that shoppers type in the cart or at checkout to get money off.

Meera wants to post one code on her shop's Instagram: "NEWYEAR10" for 10% off any order over ₹1,999. To protect her profit, the discount stops at ₹500.

## Before you start

Read [Discounts overview](discounts-overview.md).

## Steps

1. Go to **Discounts** and click **Create discount**. Pick **Amount off order**.

2. On the **Setup** tab, keep **Discount code** selected. In **Code**, type "NEWYEAR10". Or click **Random** to make a random code.

   Shoppers can type the code in any case. "newyear10" works too.

3. Under **Value**, keep **Percentage**. Set **Discount (%)** to 10 and **Maximum discount** to 500.

   The hint reads "“10% off, up to 200”. 0 means no cap."

4. Check your discount in **Test a cart** on the right. Pick a product in **Search items**. Click **Add item** to add more. Then type the code in **Discount code** and click **Apply**.

   Meera adds a shirt (₹2,599) and a pair of jeans (₹4,399). 10% of ₹6,998 is ₹699.80, so the limit holds the discount at ₹500.

   <picture>
     <source srcset="../images/discounts-code-setup-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/discounts-code-setup.png" alt="The NEWYEAR10 code with 10 percent off up to 500, and a test cart showing 500 off 6,998">
   </picture>

5. Open the **Conditions** tab. Click **Minimum purchase**, select **Minimum subtotal**, and type 1999 in **Subtotal**.

   <picture>
     <source srcset="../images/discounts-code-minimum-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/discounts-code-minimum.png" alt="The Conditions tab with Minimum subtotal set to 1,999">
   </picture>

6. Click **Save** at the top right.

## Check it worked

The discount now shows **Active** at the top, and it appears in the **Discounts** list.

Try it as a shopper. Put products worth more than ₹1,999 in your cart. Type "NEWYEAR10" in the **Discount code** box and click **Apply**. A "Discount (NEWYEAR10)" line appears and the **Order total** goes down.

:::note[Where shoppers type the code]
In the Commera Standard theme, the **Discount code** box is under **Order summary**, in the cart and on the checkout page. Other themes may show it in only one of the two.
:::

<picture>
  <source srcset="../images/discounts-cart-code-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/discounts-cart-code.png" alt="The cart with NEWYEAR10 applied: 500 off a 6,998 subtotal, order total 6,498">
</picture>

A code applied in the cart stays on through checkout. For a full run, see [Place a test order](../set-up-your-store/test-order.md).

## Good to know

:::note[More than one code]
A cart can hold up to 5 codes. Each code shows as a small tag under the box. Click the **×** on a tag to remove it.
:::

:::note[Codes that do not apply]
If the cart does not meet a rule, such as the minimum subtotal, the code does not take money off. In **Test a cart** you see the reason, for example "Add ₹ 500.00 more to use NEWYEAR10."
:::

:::caution[Codes and other discounts]
By default a discount combines only with shipping discounts. To let NEWYEAR10 stack with an automatic sale, see [Limits and rules](limits-and-rules.md).
:::

## Next

[Automatic discounts](automatic-discounts.md)
