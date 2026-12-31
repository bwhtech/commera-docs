---
title: "Build your own automation"
---
Make an automation from an empty page, one box at a time.

Meera wants to thank buyers two days after delivery. No template does that, so she builds it.

## Before you start

Read [What automations do](what-automations-do.md). If a template is close to what you want, [start from it](start-from-a-template.md) instead. It is quicker.

## Steps

### Choose what starts it

1. Go to **Automations**, click **New automation**, then **Start from scratch**.

2. Click **Untitled automation** at the top and type a name. Meera types "Thank-you after delivery".

3. In the **Start from scratch** box, click **Trigger**. In **Search triggers**, type "custom" and pick **Custom event**.

   <picture>
     <source srcset="../images/automations-pick-trigger-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-pick-trigger.png" alt="Typing &quot;custom&quot; in Search triggers shows Custom event">
   </picture>

4. On the right, click **DocType** and pick **Sales Order**. That is the name used here for an order.

5. Under **Custom Event**, pick **Order delivered**. If you click the **Custom event** row under **Event** instead, the same events are in the list under **Activity**, as in this picture.

   <picture>
     <source srcset="../images/automations-pick-event-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-pick-event.png" alt="The order events you can pick">
   </picture>

   The box now says **Ready**.

   This starts when an order is marked as delivered. If you deliver orders yourself, open the order and click **Mark as delivered**.

### Add a wait

6. Click the **+** next to the box and pick **Wait**.

   <picture>
     <source srcset="../images/automations-add-block-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-add-block.png" alt="The list of blocks you can add">
   </picture>

7. Type 2 in **Wait** and pick **Days** in **Unit**.

### Add the email

8. Click the **+** after the last box and type "store email" in **Search blocks**. Pick **Send store email**.

9. Fill in the email:

   - **Subject**: Thank you for your order
   - **Heading**: We hope you love it
   - **Message**: what you want to say
   - **Button label**: Shop new arrivals
   - **Button URL**: `/products`

   To add the shopper's name, type "Hi ", click **Insert field** under that box, and pick **Customer Name**. It goes at the end of what you have typed, so add it before you carry on. It looks like `{{ doc.customer_name }}`, but shoppers see their real name.

   <picture>
     <source srcset="../images/automations-write-email-dark.png" media="(prefers-color-scheme: dark)">
     <img src="../images/automations-write-email.png" alt="The email settings on the right">
   </picture>

10. Click **Save**. It is still switched off.

## Check it worked

All three boxes say **Ready**. If one says **Needs setup**, click it and fill in what is missing.

Now [test it](test-and-check.md) before you turn it on.

## Other things you can add

| Block | What it does |
| --- | --- |
| **If / Else** | Do one thing or another, depending on the order |
| **Wait for event** | Pause until something happens, like another order |
| **Send Notification** | Email you or your team |
| **Send email template** | Send an email you have already saved |
| **Generate discount code** | Make a single-use code from one of your discounts |
| **Set customer group** | Move the shopper to a group, like VIP |

You can leave **Call Webhook** and **Run Script** to a developer.

## Good to know

**Sending offers or news?** Set **Audience** to **Email Subscribers**. Only shoppers who signed up get it, and an unsubscribe link is added for you.

**Only for some orders.** Click the first box. Under **Filters**, click **Add Condition**, then **Field**, and pick **Grand Total**. It is listed twice. If you sell in one currency, either works. Change **Equals** to **>=** and type 3000.

**Made a mistake?** Use the undo arrow at the bottom of the canvas.

## Next

[Test it and check on it](test-and-check.md)
