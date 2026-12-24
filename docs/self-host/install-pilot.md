---
title: "Install Pilot"
---
Install Pilot on your server, then create a bench. A bench is the folder that holds your store and its apps.

## Before you start

Finish [What you need](what-you-need.md).

## Connect to your server

On your computer, open a terminal and run this with your server's IP address:

```bash
ssh -L 7000:localhost:7000 root@203.0.113.10
```

The `-L` part lets your own browser open Pilot's setup page privately. Keep this terminal open until you finish the setup.

## Install Pilot

You run the installer twice: first as `root` to prepare the server, then as the `frappe` user.

1. Run the installer:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/frappe/pilot/develop/install.sh | bash
   ```

   It ends with "User 'frappe' is ready".

2. Switch to the `frappe` user:

   ```bash
   su - frappe
   ```

3. Run the same installer again:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/frappe/pilot/develop/install.sh | bash
   ```

   It ends with "Pilot installed to".

4. Load the `pilot` command:

   ```bash
   . ~/.bashrc
   ```

## Create a bench

1. Create a bench called `commera`:

   ```bash
   pilot new commera
   ```

   Pilot asks for an Admin password. It needs at least 8 characters, with upper and lower case letters, a number and a symbol. Save it. You sign in to Pilot with it later.

2. Start the setup:

   ```bash
   pilot -b commera start
   ```

3. Pilot prints a link that starts with `http://localhost:7000`. Open it in your browser. The link works for one hour.

## Answer the setup questions

1. Choose your **Country** and click **Next**.

2. Keep **MariaDB** and **Create new database**. Click **Next**.

   <img src="../images/commera-self-host-wizard-database.png" alt="The Database step with MariaDB and Create new database selected" width="464">

3. Keep **version-16** as the **Frappe branch**. Wait for **Found frappe**, then click **Set up bench**.

   <img src="../images/commera-self-host-wizard-branch.png" alt="The Customize your bench step with the version-16 branch and Found frappe in green" width="464">

Pilot now downloads and installs everything. Leave the page open.

## Check it worked

The page says **Your bench is ready**.

<img src="../images/commera-self-host-bench-ready.png" alt="Your bench is ready, with the command to deploy to production" width="392">

Don't run the first command. The next page uses the second one, **Deploy to production**.

## Next

[Go live on your domain](go-live.md)
