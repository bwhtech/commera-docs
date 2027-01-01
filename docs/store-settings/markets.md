---
title: "Sell to other countries"
---
Show customers in another country their own prices, currency, and language.

Meera wants to sell in the United Arab Emirates with prices in dirhams, not rupees.

## Before you start

You need a list of prices for that country. Price lists are made in ERPNext, the system that keeps your stock and accounts. Ask the person who looks after ERPNext, or your accountant, to do this:

1. Add a **Price List** for selling, in the new currency. Meera's is called "UAE Prices" and uses AED.

2. Add a price to it for every product you want to sell there. Each color and size needs its own price.

3. If the currency is not the one you use for your accounts, open **Accounts Settings**. Tick **Allow multi-currency invoices against single party account** and save.

If you want to sell in another language too, [add the language](languages.md) first and turn it on.

## Add the market

1. In the sidebar, click your store name at the top, then **Settings**. Click **Markets**, then **Add market**.

2. Type a **Name**, such as "United Arab Emirates". Leave **Handle** empty.

3. Under **Countries**, choose the country. You can add more than one.

4. Under **Languages**, tick the languages for this market. Then choose the **Default language**.

5. In **Selling prices**, choose the price list for this market. To show an old price crossed out, choose a list in **Compare-at prices** too.

   <picture>
     <source srcset="../images/settings-market-new-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/settings-market-new.png" alt="The new market with its country, languages, and prices">
   </picture>

6. Click **Create market**. Customers can use it right away.

   <picture>
     <source srcset="../images/settings-markets-list-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/settings-markets-list.png" alt="India and the United Arab Emirates in the list of markets">
   </picture>

## Check it worked

Open your store. Click the globe at the top and choose the new country. The prices change to its currency.

<picture>
  <source srcset="../images/settings-market-store-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/settings-market-store.png" alt="Meera's store for the United Arab Emirates, with prices in dirhams">
</picture>

Then place a test order with an address in that country. Check that you can choose a shipping option and a way to pay. If not, see [Set up shipping](../set-up-your-store/shipping.md) and [Connect a payment gateway](../set-up-your-store/payments.md).

## Good to know

**A product without a price in the list is not sold there.** If something is missing from the store, check its price first.

**Commera does not change the money for you.** The prices are exactly the ones in your price list.

**To stop selling in a country for now**, turn off the switch next to its market. Your settings are kept.

**Your first market is your own country.** It is marked **Primary**. It also covers every country that has no market of its own.

## Next

[Add people to your team](users.md)
