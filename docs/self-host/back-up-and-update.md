---
title: "Back up and update"
---
When you host your own store, backups and updates are your job. Pilot does most of the work.

## Set your daily backups

Pilot backs up a new store every day. Choose the time, and how many backups to keep.

1. In Pilot, go to **Sites** and open your store. Open the **Backups** tab.

2. Click **Configure**. If backups are off, the button says **Enable**.

3. Keep **Enable automated backups** ticked and pick a quiet **Time**. Click **Save**.

   <img src="../images/commera-self-host-backup-schedule.png" alt="Automated backups set to run daily at 2:00 AM" width="506">

To make a backup straight away, click **Back up now**. It appears in the list when it's done.

<img src="../images/commera-self-host-backups.png" alt="The Backups tab with one backup in the list" width="944">

## Keep a copy off the server

**Backups stay on this server** means you would lose them if you lost the server. Connect storage before you open your store.

1. Create a bucket with Amazon S3, or any provider that works like S3. Copy its access key and secret key.

2. On the **Backups** tab, click **Connect storage**.

3. Fill in the **Provider**, **Region**, **Bucket**, **Access Key** and **Secret Key**. Click **Connect**.

New backups are now copied to your bucket too.

## Restore a backup

:::caution[A restore replaces your store]
Orders and changes made after the backup are lost. Click **Back up now** first, so you can go back.
:::

1. On the **Backups** tab, click **⋯** next to the backup, then **Restore…**.

2. Check the date and the site under **Restore into**.

   <img src="../images/commera-self-host-restore.png" alt="The Restore backup box" width="442">

3. Click **Restore**. Your store goes back to that backup, including its photos and files.

## Update Commera

1. On the **Backups** tab, click **Back up now**, so you have your own copy from before the update.

2. When there is a new version, **Update available** shows at the top of the **Sites** page. Click it.

   <img src="../images/commera-self-host-update-available.png" alt="The Sites page with the Update available button" width="944">

3. Check the list of apps. Keep **Backup sites** ticked. If the update fails, you can go back to that backup. If the box is gray, the update doesn't change your data.

   <img src="../images/commera-self-host-update-apps.png" alt="The Update apps box with a new version of Commera" width="442">

4. Click **Update all**.

Pilot shows the progress. Your store can be unavailable for a minute or two. When it says **Completed**, open your store and check that a product page and the cart work. Update at a quiet time of day.

Pilot updates itself automatically.

## Add another address

You can open the same store from a second address, such as `www.example.com`.

1. Open your store in Pilot and go to **Settings**. Next to **Domains**, click **Add domain**.

2. Type the address and click **Continue**.

   <img src="../images/commera-self-host-add-domain.png" alt="The Add domain box with www.example.com" width="570">

3. Pilot shows the DNS record to add. Add it where you bought your domain, then click **Verify DNS**.

## Next

[Before you launch](../set-up-your-store/before-launch.md)
