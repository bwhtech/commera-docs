---
title: "What you need"
---
Commera is open source, so you can run it on your own server. This guide uses Pilot, a free tool from Frappe that installs your store and then helps you back it up and update it.

You type a few commands to set up the server. After that, you do everything in the browser.

If you don't want to look after a server, choose [managed hosting](https://commera.app/#pricing) instead.

## A server

Rent a Linux server from any cloud provider. Choose:

- **System**: Ubuntu 24.04 or newer. Debian 12 or newer also works.
- **Memory**: 4 GB or more.
- **Disk**: 40 GB or more, so there is room for product photos and backups.
- **Access**: you can sign in as `root` over SSH.

Use a new, empty server. Pilot sets up its own web server and database.

If your provider has a firewall, open ports 22, 80 and 443.

## A domain

You need two addresses on a domain you own. This guide uses these two:

| Address | What it opens |
|---|---|
| `shop.example.com` | Your store |
| `pilot.example.com` | Pilot, where you manage the server |

Your store can also use the main domain, such as `example.com`.

## Point the domain at your server

Do this first, because the change can take a while to reach everyone.

1. Copy your server's IP address from your cloud provider. This guide uses `203.0.113.10`.

2. Open the DNS settings where you bought your domain.

3. Add two records:

   | Type | Name | Value |
   |---|---|---|
   | A | `shop` | `203.0.113.10` |
   | A | `pilot` | `203.0.113.10` |

## Check it worked

On your computer, open a terminal and run this with your own address:

```bash
ping shop.example.com
```

The first line shows your server's IP address. If it doesn't, wait a few minutes and try again.

## Next

[Install Pilot](install-pilot.md)
