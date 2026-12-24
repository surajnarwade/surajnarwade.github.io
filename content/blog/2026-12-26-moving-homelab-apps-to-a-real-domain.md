+++
title = "Moving My Homelab Apps from .homelab to a Real Domain"
slug = "moving-homelab-apps-to-a-real-domain"
description = "Replace a private Caddy CA with a Let's Encrypt wildcard cert via Cloudflare DNS-01, so every family device trusts homelab apps with no setup."
author = "Suraj Narwade"
date = "2026-12-26"
category = "Blog"
series = ["homelab"]
tags = ["caddy", "lets-encrypt", "cloudflare", "dns", "homelab", "adguard-home"]
+++

In the [CoreDNS and Caddy post](/blog/homelab-dns-with-coredns-and-caddy/), I gave my homelab apps names like `home.homelab` and turned on HTTPS with Caddy's own certificate authority. Then [AdGuard Home took over DNS](/blog/adguard-home-as-homelab-dns-replacing-coredns/), so every device on the network could find those names.

Finding the names was solved. Trusting the certificates was not. Every device needed Caddy's root certificate, and on an iPhone that means AirDrop, installing a profile, then finding a hidden toggle to enable full trust. I can do that on my own phone. Walking my wife through it, then doing it again for every new device and guest, is not great. Until a device is set up, it shows a scary certificate warning.

So I moved everything to a domain I already own, `suraj.pro`. The apps now use a normal Let's Encrypt certificate, which every phone, tablet and laptop already trusts. Nobody has to install anything.

It's a homelab, so I didn't keep the old names running alongside the new ones. I switched everything in one evening.

## How it fits together

Nothing about my apps is published on the internet. There are no public A records for them and no open ports. AdGuard Home answers `*.suraj.pro` with the mini PC's IP address, but only on my home network. Caddy serves one wildcard certificate for `*.suraj.pro` and renews it on its own.

```mermaid
flowchart TD
    Client[Mac / iPhone / any device] -->|DNS query| AGH[AdGuard Home]
    AGH -->|*.suraj.pro rewrite| IP[Mini PC 192.168.1.178]
    Client -->|HTTPS| Caddy[Caddy on the mini PC]
    Caddy -->|Wildcard cert for *.suraj.pro| Apps[Apps]
    Caddy -.->|DNS-01 via API| CF[Cloudflare DNS]
```

Outside my home, these names don't resolve at all, which is exactly what I want for private apps.

## Why DNS-01 and not HTTP-01

Before Let's Encrypt issues a certificate, you have to prove you control the domain. The protocol behind this is called ACME, and the proof is called a challenge.

The most common one is **HTTP-01**. Let's Encrypt connects to your server on port 80 over the internet and checks for a file. That can't work for a private homelab. My apps live on a private address, `192.168.1.178`, which only exists inside my home network. Let's Encrypt has no way to reach it. The only workaround would be to forward port 80 on my router and publish a public DNS record, exposing the homelab to the internet. That's exactly what I don't want.

The **DNS-01 challenge** suits a private homelab. Instead of reaching my server, Let's Encrypt asks for a specific TXT record at `_acme-challenge.suraj.pro`. If the record appears in public DNS, I've proved I control the domain. Let's Encrypt only checks public DNS. It never connects to the mini PC, so the apps can stay private.

DNS-01 has two more things going for it:

- It's the only challenge that can issue a **wildcard certificate**. One `*.suraj.pro` certificate covers `home.suraj.pro`, `rss.suraj.pro` and any app I add later.
- Every certificate is published in public Certificate Transparency logs. A wildcard shows up there as `*.suraj.pro`, so it doesn't list my app names.

Caddy can do all of this automatically, but it needs permission to create that TXT record through my DNS provider's API. [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/)

```mermaid
sequenceDiagram
    participant Caddy as Caddy on mini PC
    participant CF as Cloudflare DNS API
    participant LE as Let's Encrypt
    Caddy->>LE: Request cert for *.suraj.pro
    LE-->>Caddy: Publish this TXT value
    Caddy->>CF: Create _acme-challenge TXT record
    LE->>CF: Look up _acme-challenge.suraj.pro
    LE-->>Caddy: Certificate issued
    Caddy->>CF: Delete the TXT record
```

Caddy repeats this before the certificate expires, so I never have to think about renewals.

## Move the domain's DNS to Cloudflare

`suraj.pro` is registered with Namecheap. Namecheap has an API, but access depends on your account meeting its requirements, and every request has to come from an allowlisted IP address. A home connection with a changing IP turns that into renewals that quietly fail.

So I moved only the DNS hosting to Cloudflare's free plan. The domain stays registered at Namecheap. I just changed the nameservers.

1. In Cloudflare, click **Add a domain**, enter `suraj.pro` and choose the **Free** plan.
2. Cloudflare scans and imports your existing records. Check them against Namecheap's **Advanced DNS** page, especially any email (MX, SPF, DKIM) records, and add anything it missed.
3. Cloudflare shows two nameservers, like `xxx.ns.cloudflare.com`. If DNSSEC is on at Namecheap, turn it off first.
4. In Namecheap, go to **Domain List → Manage → Nameservers**, choose **Custom DNS** and enter the two Cloudflare nameservers.
5. Wait for Cloudflare to show the domain as **Active**. This is usually quick but can take a few hours.

Check the change from your Mac:

```bash
dig NS suraj.pro +short
```

Both answers should end in `ns.cloudflare.com`.

## Create a Cloudflare API token

Caddy needs a token that can edit DNS for this one domain and nothing else.

1. Go to **My Profile → API Tokens → Create Token** and use the **Edit zone DNS** template.
2. Make sure the permissions are **Zone → DNS → Edit** and **Zone → Zone → Read**.
3. Under **Zone Resources**, choose **Include → Specific zone → suraj.pro**.
4. Create the token and copy it. Cloudflare only shows it once.

Add it to the `.env` file in the infrastructure Compose directory, next to `HOMELAB_IP` and `TZ`:

```dotenv
CLOUDFLARE_API_TOKEN=your-token-here
```

This token can change your DNS records, so keep `.env` out of Git.

## Build Caddy with the Cloudflare plugin

The stock Caddy image doesn't know how to talk to Cloudflare. DNS providers are plugins, so I build my own image with the Docker proxy plugin I already use plus the Cloudflare DNS plugin. Save this as `caddy/Dockerfile` in the infrastructure directory:

```dockerfile
ARG CADDY_VERSION=2
FROM caddy:${CADDY_VERSION}-builder AS builder

RUN xcaddy build \
    --with github.com/lucaslorentz/caddy-docker-proxy/v2 \
    --with github.com/caddy-dns/cloudflare

FROM caddy:${CADDY_VERSION}-alpine

COPY --from=builder /usr/bin/caddy /usr/bin/caddy

CMD ["caddy", "docker-proxy"]
```

The `CMD` line matters. Without it, the container runs plain Caddy and ignores the Docker labels.

Caddy 2.10 or newer is required. From 2.10 onward, when a wildcard certificate exists, Caddy uses it for matching subdomains instead of requesting a certificate for each one. The `2` tag gives you the latest 2.x release.

## Tell Caddy to use DNS-01 and the wildcard

In the infrastructure `compose.yaml`, replace Caddy's `image:` line with `build:`, pass the token in and add three groups of labels:

- `caddy.email` and `caddy.acme_dns` are global options, because they have no site address. They tell Caddy to solve every ACME challenge through Cloudflare.
- `caddy_0` defines the `*.suraj.pro` site. Caddy gets the wildcard certificate for this site, and every app site reuses it. Unknown names get a 404.
- Port 443 is already published from the HTTPS section of the first post. Port 80 stays published for HTTP-to-HTTPS redirects.

```yaml
services:
  caddy:
    build: ./caddy
    container_name: caddy
    restart: unless-stopped
    depends_on:
      - docker-socket-proxy
    environment:
      CADDY_INGRESS_NETWORKS: homelab-proxy
      DOCKER_HOST: tcp://docker-socket-proxy:2375
      CLOUDFLARE_API_TOKEN: ${CLOUDFLARE_API_TOKEN}
      TZ: ${TZ}
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "${HOMELAB_IP}:80:80/tcp"
      - "${HOMELAB_IP}:443:443/tcp"
      - "${HOMELAB_IP}:443:443/udp"
    volumes:
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - proxy
      - docker-api
    labels:
      caddy.email: you@example.com
      caddy.acme_dns: cloudflare {env.CLOUDFLARE_API_TOKEN}
      caddy_0: "*.suraj.pro"
      caddy_0.respond: 404
```

`{env.CLOUDFLARE_API_TOKEN}` is a Caddy placeholder, so the token is read from the container's environment and never written into a label.

The sites for Cockpit and the other host services go in this same `labels` block. I'll show the full block in the next section.

Build and start the new Caddy:

```bash
docker compose build caddy
docker compose up -d caddy
docker compose logs -f caddy
```

Watch the logs for the wildcard certificate being obtained. You should see `*.suraj.pro` and a message that the certificate was obtained successfully. If you see `Invalid request headers`, the token didn't reach the container, so check `.env` and the `environment` block.

## Switch each app to the new name

caddy-docker-proxy reads the labels on every container it can see, including the Caddy container itself, and turns each set into a site. In my setup, labels go in one of two places:

- **On the Caddy service**, for apps that Docker can't route to, like Cockpit and other services that run directly on the host.
- **On the app's own container**, for anything that runs in Docker, like Homepage.

In both places, `tls internal` goes away. Every site under `suraj.pro` now uses the wildcard certificate.

### Labels on the Caddy service: apps running on the host

Cockpit runs outside Docker, and so do two other services I run on ports 8504 and 9120. Caddy can't find them through a Docker network, so their sites live on the Caddy container and point at `host.docker.internal`. The `extra_hosts` entry makes that name resolve to the host.

One container can only have one label called `caddy`, so each site gets a number suffix: `caddy_0`, `caddy_1` and so on. The number only keeps the label names unique, and it has no effect on routing. The labels without a number, `caddy.email` and `caddy.acme_dns`, are global options.

Here's my full Caddy service:

```yaml
services:
  caddy:
    build: ./caddy
    container_name: caddy
    restart: unless-stopped
    depends_on:
      - docker-socket-proxy
    environment:
      CADDY_INGRESS_NETWORKS: homelab-proxy
      DOCKER_HOST: tcp://docker-socket-proxy:2375
      CLOUDFLARE_API_TOKEN: ${CLOUDFLARE_API_TOKEN}
      TZ: ${TZ}
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "${HOMELAB_IP}:80:80/tcp"
      - "${HOMELAB_IP}:443:443/tcp"
      - "${HOMELAB_IP}:443:443/udp"
    volumes:
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - proxy
      - docker-api
    labels:
      # Global options
      caddy.email: you@example.com
      caddy.acme_dns: cloudflare {env.CLOUDFLARE_API_TOKEN}
      # Wildcard site: gets the certificate, unknown names get a 404
      caddy_0: "*.suraj.pro"
      caddy_0.respond: 404
      # Services running on the host
      caddy_1: cockpit.suraj.pro
      caddy_1.reverse_proxy: "host.docker.internal:9090"
      caddy_2: pi.suraj.pro
      caddy_2.reverse_proxy: "host.docker.internal:8504"
      caddy_3: hermes.suraj.pro
      caddy_3.reverse_proxy: "host.docker.internal:9120"
```

Compared with the `.homelab` version, each site has a new name, the `caddy_N.tls: internal` lines are gone, and the numbers shifted up by one to make room for the wildcard at `caddy_0`.

Apply the changes:

```bash
docker compose up -d caddy
```

Cockpit checks the browser's origin, so update `/etc/cockpit/cockpit.conf` to the new name and restart it:

```ini
[WebService]
Origins = https://cockpit.suraj.pro
ProtocolHeader = X-Forwarded-Proto
AllowUnencrypted = true
```

```bash
sudo systemctl restart cockpit.service
```

Check the other host services for the same kind of setting. Many apps keep a list of allowed hostnames, or a base URL they use to build links.

### Labels on each app's container: Homepage

Apps that run in Docker carry their own labels, so the Caddy service doesn't change when you add one. Each container serves one site, so the plain `caddy` label without a number is enough.

Here's Homepage before the move:

```yaml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    environment:
      HOMEPAGE_ALLOWED_HOSTS: home.homelab
      TZ: ${TZ}
    volumes:
      - ./homepage/config:/app/config
    networks:
      - proxy
      - docker-api
    labels:
      caddy: home.homelab
      caddy.tls: internal
      caddy.reverse_proxy: "{{upstreams 3000}}"
```

And after:

```yaml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    environment:
      HOMEPAGE_ALLOWED_HOSTS: home.suraj.pro
      TZ: ${TZ}
    volumes:
      - ./homepage/config:/app/config
    networks:
      - proxy
      - docker-api
    labels:
      caddy: home.suraj.pro
      caddy.reverse_proxy: "{{upstreams 3000}}"
```

Three things changed:

- **`caddy`** is the new site name.
- **`caddy.tls: internal` is removed.** If you leave it in, Caddy issues a certificate from its private CA for that one name instead of using the wildcard, and you're back to certificate warnings.
- **`HOMEPAGE_ALLOWED_HOSTS`** must match the new name. Homepage rejects requests for any host not on this list.

`{{upstreams 3000}}` doesn't change. It becomes the container's IP address on the `homelab-proxy` network, which is the network `CADDY_INGRESS_NETWORKS` points at. That's why every proxied container needs to join the `proxy` network.

Any other container app follows the same pattern. Here's the generic app from the first post, with its Homepage link updated too:

```yaml
services:
  myapp:
    networks:
      - proxy
    labels:
      caddy: myapp.suraj.pro
      caddy.reverse_proxy: "{{upstreams 8080}}"
      homepage.group: Utilities
      homepage.name: My App
      homepage.href: https://myapp.suraj.pro
      homepage.description: My application
```

For host-networked apps like Open WebUI, `{{upstreams}}` can't find the container on `homelab-proxy`. Keep the upstream as `host.docker.internal:8080` and change only the site name and `homepage.href`.

Redeploy each app from its Compose directory:

```bash
docker compose up -d
```

Also update `homepage/config/services.yaml` so the Cockpit link and any other hand-written links use the new names. Do the same for any app that stores its own public URL in an environment variable or settings page, such as a base URL for links in emails or feeds.

> **Want a gentler move?** You can keep an old name working by adding a second site to the same container that redirects to the new one, for example `caddy_1: home.homelab`, `caddy_1.tls: internal` and `caddy_1.redir: "https://home.suraj.pro{uri}"`. I didn't bother, because re-adding a few Home Screen shortcuts was quicker.

## Point *.suraj.pro at the mini PC

In AdGuard Home, go to **Filters → DNS rewrites**. Edit the old `*.homelab` rewrite, or add a new one, so that `*.suraj.pro` answers with `192.168.1.178`. Then delete `*.homelab`. If you run a second AdGuard Home instance, make the same change there.

The wildcard doesn't match the bare `suraj.pro`, which is fine because no app uses it. It will match any future public subdomain, though. If I ever publish something like `blog.suraj.pro`, I'll add a more specific rewrite or move the homelab apps under a subdomain such as `*.home.suraj.pro`.

## Check it end to end

From the Mac on home Wi-Fi:

```bash
dig @192.168.1.162 home.suraj.pro +short
curl -I https://home.suraj.pro
```

The first command should return `192.168.1.178`. The second should return a success or a normal app redirect, with no certificate error.

To confirm which certificate Caddy is serving:

```bash
openssl s_client -connect home.suraj.pro:443 -servername home.suraj.pro </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -enddate
```

The subject should be `CN=*.suraj.pro` and the issuer should be Let's Encrypt. Try a second app too. It should show the same wildcard certificate, which confirms Caddy isn't requesting one per app.

The real test is a phone that never had the homelab CA installed. My wife opened `https://home.suraj.pro` and it just worked, with no warning and no settings to change. That was the whole point.

## Clean up the old setup

With `.homelab` gone, the old root certificate on each device isn't needed. Leaving a trusted root on a device you don't use any more is untidy at best, so remove it:

- **Mac:** open **Keychain Access → System**, find the Caddy local authority root and delete it.
- **iPhone:** go to **Settings → General → VPN & Device Management** and remove the Caddy profile.

Delete any old `.homelab` bookmarks and Home Screen shortcuts and add the new ones.

## A few gotchas

- **Protect the token.** It can change DNS records for `suraj.pro`. Keep it in `.env`, keep that file out of Git, and scope the token to the single zone.
- **Don't keep restarting Caddy when issuance fails.** Let's Encrypt has rate limits. Read the logs and fix the cause first. Caddy retries on its own and backs off.
- **Browser or device using its own DNS.** Secure DNS in a browser, or iCloud Private Relay, can skip AdGuard Home. Public DNS has no records for these names, so they won't resolve. Check the browser's secure DNS setting if one device can't find the apps.
- **A manual DNS server left on a device.** Like in the last post, a device with a hand-set DNS server won't see the rewrite.
- **Email records when moving DNS.** If you use the domain for email, double-check MX and TXT records in Cloudflare before switching nameservers.

## Wrapping up

The apps, AdGuard Home and Caddy work the way they did before. What changed is the certificate, and Caddy now handles it end to end. The family doesn't have to deal with any of it, and new devices and guests just work.

If you've solved certificates for your homelab differently, I'd like to hear about it. Leave a comment or reach out by email or on social media. Thanks for reading!
