+++
title = "Setting Up AdGuard Home on a Raspberry Pi for Ad-Free, Private Browsing on Every Device"
slug = "setting-up-adguard-home-on-raspberry-pi"
description = "Install AdGuard Home on a Raspberry Pi, pick upstream DNS and blocklists, and point your router at it for network-wide ad blocking and better privacy."
author = "Suraj Narwade"
date = "2026-12-24"
category = "Blog"
series = ["homelab"]
tags = ["adguard-home", "raspberry-pi", "dns", "privacy", "homelab"]
+++

In my [CoreDNS post](/blog/homelab-dns-with-coredns-and-caddy/), I ended with a note that I'd like a second local resolver one day, and that Pi-hole or AdGuard Home was a project for another day. This is that day.

Browser extensions only help the browser they are installed in. They do nothing for the smart TV, the games console, iPad or the apps on our phones. A DNS-level blocker works differently. Every device on the network asks it for the address of a domain, and it simply refuses to answer for known ad and tracking domains. Install it once on a Raspberry Pi, point the router at it, and every device gets a cleaner and more private connection.

This post covers installing [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) on a Raspberry Pi and pointing the whole home network at it. In the next post, I'll use it as my homelab DNS server and retire CoreDNS.

## How it works

When a device wants to open a site, it first asks DNS for the IP address. With AdGuard Home in place, that question goes to the Pi. If the domain is on one of your blocklists, the Pi answers with nothing useful, so the ad never loads. Otherwise, it forwards the question to an upstream resolver over encrypted DNS and caches the answer.

```mermaid
flowchart TD
    Device[Phone / TV / Laptop] -->|DHCP: use the Pi for DNS| Router[Home router]
    Device -->|DNS query :53| AGH[AdGuard Home on Raspberry Pi]
    AGH -->|Blocklist match| Blocked[Blocked: no useful answer]
    AGH -->|Allowed, DNS over HTTPS| Upstream[Quad9 / Cloudflare]
    AGH -.->|Secondary for HA| AGH2[AdGuard Home on mini PC]
```

DNS blocking has limits. It can't remove ads served from the same domain as the content, such as ads inside the YouTube app. It also can't block anything on a device that ignores your DNS settings. It does, however, cut a lot of trackers, telemetry and banner ads on devices where you can't install anything.

## What you need

- A Raspberry Pi. Any model works, but use Ethernet if you can. DNS is the first thing every device needs, so you want this one to be reliable.
- Raspberry Pi OS Lite (64-bit) with SSH enabled. The Raspberry Pi Imager can set the hostname, user and SSH access when you write the card.
- A fixed IP address for the Pi. I reserved one in my router's DHCP settings. In this post, I use `192.168.1.162`. Replace it with your own.

## Prepare the Pi

SSH into the Pi, then update the system.

```bash
ssh your-user@192.168.1.162
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

AdGuard Home needs port 53 for DNS. Reconnect after the reboot and check that nothing else is using it. On Raspberry Pi OS Lite, nothing normally is, so this should print nothing.

```bash
sudo ss -lntup | grep ':53 '
```

If another service shows up, such as `systemd-resolved`, stop it from listening on port 53 before you continue.

## Install AdGuard Home

I followed AdGuard's [Raspberry Pi guide](https://adguard-dns.io/kb/adguard-home/raspberry-pi/). You download the release binary for your Pi's architecture, unpack it and install it as a service. No script is piped into a shell.

First, pick the build that matches your Pi. The guide uses `armv6` as its example and says to choose the ARM version your Pi supports best. On a 64-bit Raspberry Pi OS, that is `arm64`. Check with `uname -m`: `aarch64` means `arm64`, and `armv7l` means `armv7`.

```bash
uname -m
```

Download and unpack it in your home directory. The archive creates an `AdGuardHome` directory.

```bash
cd
wget 'https://static.adguard.com/adguardhome/release/AdGuardHome_linux_arm64.tar.gz'
tar -f AdGuardHome_linux_arm64.tar.gz -x -v
```

Then install it as a service from inside that directory.

```bash
cd AdGuardHome
sudo ./AdGuardHome -s install
```

Check that the service is running. The same `-s` flag also accepts `start`, `stop`, `restart` and `uninstall`.

```bash
sudo ./AdGuardHome -s status
```

The guide's own check is to ask the Pi about a known ad domain. It should answer `NXDOMAIN`. Do this after the setup wizard in the next step, because DNS only starts answering once the wizard is done.

```bash
host doubleclick.net 127.0.0.1
```

Make sure your Pi's firewall, if you run one, allows 3000/TCP for the first setup, 80/TCP for the web interface and 53/UDP (and TCP) for DNS.

## Run the setup wizard

From your laptop, open `http://192.168.1.162:3000`. The wizard walks you through these steps:

1. The network interface and port for the admin web interface. Port 80 is fine on a Pi that does nothing else.
2. The DNS server. Leave it listening on all interfaces, port 53.
3. An admin username and a strong password.


After the wizard, the dashboard moves to `http://192.168.1.162`. Bookmark it.


## Choose upstream DNS

Go to **Settings → DNS settings**. Replace the default upstream with encrypted DNS over HTTPS, so your ISP can't read your queries on the wire. These are the ones I use:

```text
https://dns10.quad9.net/dns-query
https://cloudflare-dns.com/dns-query
```

Then adjust these options:

- Set **Upstream mode** to **Parallel requests**. AdGuard Home asks both servers and uses the fastest answer.
- Add plain **Bootstrap DNS servers**, such as `9.9.9.10` and `1.1.1.1`. AdGuard Home needs them to find the IP address of the DoH hostnames themselves.
- Increase the **cache size** from the default and enable **Optimistic caching** so that repeat lookups are almost instant.

Apply the changes with **Test upstreams** first, then **Apply**.


## Pick your blocklists

Go to **Filters → DNS blocklists**. The default **AdGuard DNS filter** is already enabled and is a sensible start. Use **Add blocklist → Choose from the list** to add more, for example **OISD** or a **HaGeZi** list.

I'd recommend starting small. Every extra list means more chances to break a site, and the lists overlap a lot. Add one list, use the network for a few days, then add another if you still see ads.


If a site or app breaks, open **Query Log**, find the blocked domain and click **Unblock**. You can also add your own rules under **Filters → Custom filtering rules**. For example:

```text
@@||example-shop.com^
||annoying-tracker.example.net^
```

The first line allows a domain, and the second blocks one.

![AdGuard Home query log showing DNS requests from my MacBook](/images/adguard-home-query-log.png)

## Keep your own logs private

AdGuard Home's job is to improve your privacy, so look at what it records about you. In **Settings → General settings**, set the **Query log retention** to something short, like 7 days. You can also turn on **Anonymize client IP** for the logs and statistics if you don't need to know which device asked for what. Keeping client IPs is handy at home, because it helps you find the chattiest device on your network.

## Test it from your Mac

Before you change anything on the router, ask the Pi directly.

```bash
dig @192.168.1.162 doubleclick.net +short
dig @192.168.1.162 google.com +short
```

The first query should return `0.0.0.0` or no address (an `NXDOMAIN` answer is also fine), because it is a well-known ad domain. The second should return a real address. Both requests will also show up in the **Query Log**.

## Point every device at the Pi

The easiest way to cover the whole house is to change the DNS servers that your router hands out over DHCP. Then each phone, TV and laptop picks up the new DNS the next time it renews its lease.

In your router's DHCP or LAN settings, set:

- **Primary DNS** to the Pi, `192.168.1.162`
- **Secondary DNS** to a second AdGuard Home instance

I run a second AdGuard Home on my mini PC for high availability, so that DNS keeps working when the Pi is rebooting or down. That is the one thing I'd really suggest if more than one person depends on your network. Don't put a public resolver like `1.1.1.1` as the secondary, because devices might use it and bypass your blocking.


My router has fields for a primary and a secondary DNS server, so this was a two-field change. Not every router allows it. If yours doesn't:

- Turn off the router's DHCP server and let AdGuard Home do DHCP instead (**Settings → DHCP settings**). Only do this on a Pi with a fixed IP, and do it when nobody is in the middle of a video call.
- Or set the DNS manually on each device, as I did for my iPhone in the CoreDNS post.

After the change, force devices to renew their lease or reconnect to Wi-Fi. On the Mac, confirm that it uses the Pi.

```bash
scutil --dns | grep nameserver
```

Then check the dashboard. Within a few minutes, you should see your devices show up in the client list, along with a surprising number of blocked requests.

![AdGuard Home dashboard showing 2,067 DNS queries and 276 blocked ads in 24 hours](/images/adguard-home-dashboard.png)

## Things that can still bypass it

If a device still shows ads, it may not be using your DNS. These are the usual reasons:

- A browser with its own DNS over HTTPS setting, such as Chrome's Secure DNS or Firefox's DoH.
- iCloud Private Relay on an iPhone or Mac, which skips local DNS. You can turn it off for your home Wi-Fi network.
- Smart TVs and streaming boxes with hard-coded DNS servers. Some routers let you redirect port 53 traffic to the Pi.
- A VPN that brings its own DNS.

## Keep it healthy

Update AdGuard Home from the dashboard with the **Update now** button when a new version is out. It backs up the current binary and config first. You can also run `sudo ./AdGuardHome --update` from the `AdGuardHome` directory. Back up the configuration file, because it holds your settings, filters and users.

```bash
cp ~/AdGuardHome/AdGuardHome.yaml ~/AdGuardHome.yaml.bak
```

Keep the Pi's operating system updated with `sudo apt update && sudo apt full-upgrade`.

## What's next

The best part is that nobody at home had to install anything. Devices just get a cleaner network, and the dashboard shows exactly how much was blocked.

In my first 24 hours, with only my MacBook using it, AdGuard Home handled 2,067 DNS queries and blocked 276 of them, about 13%.

AdGuard Home can also answer for local names, which is the job I gave to CoreDNS earlier this month. In the next post, I'll show how to use it as a DNS server for my homelab and retire CoreDNS.

If you run Pi-hole, AdGuard Home or something else at home, I'd love to hear what blocklists and settings work for you. Leave a comment or reach out by email or on social media. Thanks for reading!
