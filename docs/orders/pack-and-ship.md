---
title: "Pack and ship an order"
---
Pack the items, print the label, hand the package to your courier and send the tracking number to your customer.

Meera is packing Rahul's two shirts and jeans. They all fit in one bag, and Delhivery will deliver it.

## Before you start

[Confirm the order](your-orders.md) first. You cannot pack it until you do.

## Pack the order

1. Open the order and click **Start packing**.

   <picture>
     <source srcset="../images/orders-start-packing-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-start-packing.png" alt="Rahul's confirmed order, with the Start packing button">
   </picture>

   All the items go into **Package 1**, and the status changes to **Packing**.

2. Put the items in a bag or box.

   <picture>
     <source srcset="../images/orders-packing-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-packing.png" alt="Package 1, ready to ship">
   </picture>

## Print the shipping label

1. On the package, click **Print shipping label**.

2. Choose the paper: **4 × 6 in** for a label printer, or **A4** for a normal printer. A4 prints one label on each page.

3. Click **Print label** and stick it on the package.

The label shows your store name, Rahul's address, and the cash to collect. It also shows your address, if your company has one in ERPNext.

**If your courier needs a barcode:** the barcode only appears after you add the tracking number. Do the steps in **Ship it** first. Then click **⋯** on the package, click **Print shipping label** (or **Reprint shipping label** if you printed one before), and stick the label on before you hand over the package.

<picture>
  <source srcset="../images/orders-shipping-label-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/orders-shipping-label.png" alt="The shipping label for Rahul's package, after the tracking number was added">
</picture>

## Ship it

1. When the package is ready for the courier, click **Ship package 1**. The status changes to **Shipped**.

2. Click **Add tracking**.

3. Choose the **Courier** and type the **Tracking ID** the courier gave you.

4. Keep **Email Rahul the tracking link** ticked, then click **Add tracking**. You will see your own customer's name here.

   <picture>
     <source srcset="../images/orders-add-tracking-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-add-tracking.png" alt="The tracking details for Rahul's package">
   </picture>

## Check it worked

The order shows **Shipped**, with the courier and tracking number on the package.

<picture>
  <source srcset="../images/orders-shipped-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/orders-shipped.png" alt="Rahul's order after shipping">
</picture>

Rahul gets an email with the tracking number.

![The email Rahul gets when the order ships](../images/orders-email-shipped.png)

## Send an order in two packages

Do this when the items do not fit together, or when one item is ready before the others.

1. Before you start packing, click **Split into packages**.

2. Tick the items for the first package.

   <picture>
     <source srcset="../images/orders-split-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/orders-split.png" alt="Choosing only the jeans for the first package">
   </picture>

3. Click **Pack selected**. The other items stay in **To ship**, and you can pack them later.

If you have already packed everything together, click **Split package**, tick the items to move, then click **Move to new package**.

## If you do not have enough stock

Rahul ordered two pairs of jeans, but Meera has only one. When she clicks **Start packing**, Commera tells her which item is short, how many the order needs, and how many she has.

<picture>
  <source srcset="../images/orders-short-stock-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/orders-short-stock.png" alt="The message that two pairs of jeans are needed and one is available">
</picture>

If you have more in your shop, [add the stock](../products/stock.md) and click **Start packing** again. If not, send what you have now:

1. Click **Split into packages**.

2. Tick the items you can send. If you have only some of an item, use **−** and **+** to set how many.

3. Click **Pack selected**.

<picture>
  <source srcset="../images/orders-short-split-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/orders-short-split.png" alt="Packing one of the two pairs of jeans with the shirt">
</picture>

The rest stays in **To ship**. Pack it when the stock arrives.

## Good to know

**Not ready to send it?** Click **⋯** on the package. **Put on hold** pauses the package. **Unpack package** moves its items back to **To ship**. To unpack a package that is on hold, click **Release hold** first.

**Typed the wrong tracking number?** Click **⋯** on the package, then **Edit tracking**. Tick **Email Rahul the tracking link** to send the new number.

**Shipped by mistake?** Click **⋯** on the package, then **Cancel shipment**.

## Next

[Deliver an order and collect cash](deliver-and-collect-cash.md)
