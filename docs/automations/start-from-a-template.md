---
title: "Start from a template"
---
Pick a ready-made automation, change one or two things, and turn it on.

Meera wants an email whenever someone places a big order, so she can pack it herself. For her, "big" means ₹5,000 or more.

## Before you start

Read [What automations do](what-automations-do.md).

## Steps

1. Go to **Automations** and click **New automation**.

2. Pick a template. Meera picks **High-value order alert**.

   <picture>
     <source srcset="../images/automations-templates-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-templates.png" alt="The six templates">
   </picture>

   The automation opens. It is switched off, so nothing happens yet.

3. Click the first box, **Order paid**. Its settings open on the right.

4. Under **Filters**, change the amount next to **Grand Total** to 5000. The template starts at 500, which is low for a shop selling in rupees.

   <picture>
     <source srcset="../images/automations-change-amount-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-change-amount.png" alt="The amount filter set to 5,000">
   </picture>

5. Click the second box, **Send Notification**. Check that your name is in **Recipients**. Add anyone else on your team who should get the email.

6. Turn on **Enabled**, then click **Save**.

## Check it worked

Go back to **Automations**. The switch next to **High-value order alert** is on.

After the next paid order of ₹5,000 or more, the **Runs** column shows **Succeeded** and you get an email. Smaller orders do not start it.

To try it before a real order comes in, see [Test it and check on it](test-and-check.md).

## Which template should I pick?

| Template | What it does | Who gets the email |
| --- | --- | --- |
| **Post-delivery review request** | Asks for a review 5 days after delivery | The shopper |
| **60-day customer win-back** | Sends a "we miss you" email if they have not ordered again in 60 days | The shopper, if they signed up for your emails |
| **High-value order alert** | Tells you about a large paid order | You |
| **Low-rating review alert** | Tells you about a 1 or 2-star review | You |
| **Auto-publish 5-star verified reviews** | Publishes 5-star reviews from real buyers | No one |
| **B2B quote follow-up** | Reminds a business buyer about a quote that is still open after 3 days | The buyer |

## Good to know

**Read the email before you turn it on.** Click the email box and change the words to sound like you.

**Leave the parts in curly brackets alone.** Text like `{{ doc.customer_name }}` is replaced with the real name when the email is sent.

**You can use a template more than once.** The second copy gets a number, like "High-value order alert (2)".

## Next

[Win back abandoned checkouts](abandoned-checkouts.md)
