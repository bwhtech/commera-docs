---
title: "Test it and check on it"
---
Try an automation safely, turn it on, and see what it has done.

## Test it

A test uses one of your real orders, but it does not send any email or change anything.

1. Go to **Automations** and click the automation.

2. If you see **Unsaved** at the top, click **Save**.

3. Click **Test Run**.

4. In **Select a record**, pick an order. For some automations this is a review or a quote instead.

5. Click **Start test run**.

   <picture>
     <source srcset="../images/automations-test-run-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-test-run.png" alt="A finished test: the wait and email boxes say Done">
   </picture>

You see **Success** at the top when it worked. Every box after the first shows **Done** and what it would do. Here it says it would email Rahul.

A 2-day wait takes about 5 seconds in a test. Click **Skip** to jump ahead.

Some steps say "Emailed" during a test. No email was sent.

**A test can ignore your amount filter.** If you set a minimum order amount, a smaller order may still pass the test. Real orders do follow the filter.

## Turn it on

Use the switch in the **Automations** list. It works straight away.

You can also use **Enabled** inside the automation, but then you must click **Save** too.

## See what it has done

1. In the **Automations** list, look at the **Runs** column. It shows how many times the automation has run, and how the last one went.

2. Click it to see each run. Click an order number to open that order.

   <picture>
     <source srcset="../images/automations-runs-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-runs.png" alt="Two runs that succeeded">
   </picture>

| Status | What it means |
| --- | --- |
| **Succeeded** | It finished |
| **Waiting** | It is in a wait, for example the 2 days before the email |
| **Skipped** | It no longer applied, for example the quote is already closed |
| **Failed** | It stopped at a problem. The reason is shown in red. Earlier steps may already have run |

Tests do not show up here.

**Succeeded, but no email?** The email can be skipped without the run failing. This happens when:

- your store is not set up to send email. Ask the person who manages your site.
- the order has no email address
- the email is only for subscribers, and the shopper has not signed up

## If it says Paused

After 10 failures in a row, your store turns the automation off by itself and marks it **Paused**. Point at the word to see why.

<picture>
  <source srcset="../images/automations-paused-dark.png" media="(prefers-color-scheme: dark)">
  <img src="../images/automations-paused.png" alt="An automation marked Paused after 10 failed runs">
</picture>

1. Click its **Runs** and read the reason in red.

2. Open the automation and fix that box.

3. Test it, then turn it back on with the switch in the **Automations** list.

Orders that were waiting when it paused will not get their email.

## Turn it off or delete it

Use the switch in the list to turn it off. New orders will not start it.

**Emails already waiting are still sent.** If an order was in its 2-day wait when you turned the automation off, that shopper still gets the email. Abandoned checkout reminders are different: they stop straight away.

To delete one, click **⋯** at the end of its row and pick **Delete**. You only see **Delete** if it has never run. Otherwise, just leave it switched off.
