+++
title = "Retiring CoreDNS: Using AdGuard Home as My Homelab DNS Server"
slug = "adguard-home-as-homelab-dns-replacing-coredns"
description = "Replace CoreDNS with AdGuard Home DNS rewrites so *.homelab names resolve on every device, then remove CoreDNS and the per-device DNS overrides."
author = "Suraj Narwade"
date = "2026-12-25"
category = "Blog"
series = ["homelab"]
tags = ["adguard-home", "coredns", "dns", "homelab", "caddy"]
+++

A couple of weeks ago, I used [CoreDNS and Caddy](/blog/homelab-dns-with-coredns-and-caddy/) to give my homelab apps names like `home.homelab`. It worked well, but it needed some care. CoreDNS only handled `.homelab`, so my Mac needed a resolver file and my iPhone needed a manual DNS setting. Now that [AdGuard Home runs on my Raspberry Pi](/blog/setting-up-adguard-home-on-raspberry-pi/) and my router hands it out as the network's DNS, one service can do both jobs, blocking ads and resolving my own names.

This post covers how I replaced CoreDNS with a single AdGuard Home setting, and what I removed afterwards.

## What changes

Before, `.homelab` names went to CoreDNS, and everything else went somewhere else. Now every device asks AdGuard Home. It answers `.homelab` names from a local rule and sends everything else through its normal filtering and upstream DNS.

```mermaid
flowchart TD
    Client[Mac / iPhone / any device] -->|DNS query| AGH[AdGuard Home]
    AGH -->|*.homelab rewrite| Answer[Mini PC IP]
    AGH -->|Everything else: filter, then DoH| Upstream[Upstream DNS]
    Client -->|HTTPS request| Caddy[Caddy on the mini PC]
```

Caddy and the apps don't change. Only the DNS answer moves from CoreDNS to AdGuard Home.

## Add a DNS rewrite

AdGuard Home calls this feature DNS rewrites. It lets you answer a domain with an IP address you choose, and it supports wildcards.

1. Open the AdGuard Home dashboard.
2. Go to **Filters → DNS rewrites** and click **Add DNS rewrite**.
3. Enter `*.homelab` as the domain and the mini PC's IP address, `192.168.1.178`, as the answer.
4. Save it.

![AdGuard Home DNS rewrites page with *.homelab pointing to 192.168.1.178](/images/adguard-home-dns-rewrites.png)

This one rule does what the `template` block in my Corefile did. Every name under `.homelab` now resolves to the mini PC, where Caddy chooses the app by hostname.

Replace `192.168.1.178` with the address your Caddy host uses. It is the same value as `HOMELAB_IP` in the Compose `.env` file.

## Test before you remove anything

CoreDNS is still running at this point, so nothing is broken yet. Ask AdGuard Home directly from your Mac.

```bash
dig @192.168.1.162 home.homelab A +short
dig @192.168.1.162 rss.homelab A +short
dig @192.168.1.162 google.com A +short
```

The first two should return the mini PC's address. The third should return a normal public address.

If you also run a second AdGuard Home that your router hands out, add the same rewrite there. Otherwise some lookups can land on a server that doesn't know `.homelab`.

Next, remove the old per-device overrides and check again from the Mac and iPhone.

## Remove the per-device overrides

CoreDNS needed settings on each device. These now point at a service that is about to disappear, so remove them first.

**On the Mac**, delete the resolver file and flush the cache:

```bash
sudo rm /etc/resolver/homelab
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

Then check that the name still resolves, now through the network's DNS. The `nameserver` lines should show your AdGuard Home address.

```bash
scutil --dns | grep nameserver
dscacheutil -q host -a name home.homelab
curl -I https://home.homelab
```

**On the iPhone**, open **Settings → Wi-Fi**, tap the info icon next to your home network and go to **Configure DNS**. Switch **Manual** back to **Automatic**. A manual DNS setting overrides the router, so leaving it would keep the phone on CoreDNS and also skip the ad blocking.


Open `https://home.homelab` in Safari on the home Wi-Fi to confirm. If it fails, turn Wi-Fi off and on so the phone picks up the router's DNS settings.

Do the same for any other device where you set DNS by hand.

## Bye bye, CoreDNS 👋

Once every device resolves `.homelab` through AdGuard Home, CoreDNS has nothing left to do. You served me well, little resolver, but your one job now fits in a single text box. On the mini PC, stop it from the infrastructure Compose directory.

```bash
docker compose stop coredns
```

Wait a day and use the apps as normal. If nothing breaks, it's time for the final goodbye.

```bash
docker compose rm -f coredns
```

Then edit `compose.yaml` and delete the whole `coredns` service block.

```yaml
services:
  coredns:                       # delete this entire block
    image: coredns/coredns:1.15.0
    ...
```

Remove the file it used and the container image.

```bash
rm -r coredns
docker image rm coredns/coredns:1.15.0
```

Keep `HOMELAB_IP` in `.env`, because Caddy still uses it for its ports. Finally, check that the remaining services are healthy.

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

Removing CoreDNS also frees port 53 on the mini PC, which CoreDNS used to claim on `${HOMELAB_IP}`.

## Check it end to end

From a device that has been on the network a while, run through the list once:

- `https://home.homelab` opens Homepage without a certificate warning.
- An app on its own name, like `https://rss.homelab`, opens too.
- A public site loads, and a known ad domain is blocked. `dig doubleclick.net +short` should return `0.0.0.0` or nothing.
- In AdGuard Home's **Query Log**, you can see the `.homelab` lookups from your devices.


If a `.homelab` name fails, these are the usual causes:

- The device still has a manual DNS server or an old `/etc/resolver` file.
- The device has not renewed its DHCP lease since you changed the router, so reconnect it to Wi-Fi.
- A browser or iCloud Private Relay is using its own DNS, as I mentioned in the [last post](/blog/setting-up-adguard-home-on-raspberry-pi/).
- The rewrite is missing or has a typo. A `*.homelab` wildcard is meant for names under `.homelab`, so don't rely on it for a bare `homelab`.

## Why I'm happy with this

I now have one DNS service to look after instead of two. A new app needs only its Caddy labels, because the wildcard already covers its name. Phones, laptops and guests get the right answer without touching a setting. Most of the "it works on my Mac but not on that phone" problems went away with the overrides.

If you've moved your homelab DNS around too, I'd like to hear what you ended up with. Leave a comment or reach out by email or on social media. Thanks for reading!
