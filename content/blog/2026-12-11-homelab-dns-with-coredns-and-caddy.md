+++
title = "How I Gave My Homelab Apps Local Names with CoreDNS and Caddy"
slug = "homelab-dns-with-coredns-and-caddy"
description = "How I use CoreDNS, Caddy and Docker Compose to give my homelab apps easy-to-remember names on my Mac and iPhone."
author = "Suraj Narwade"
date = "2026-12-11"
category = "Blog"
+++

Earlier this year, I bought a mini PC to play with local LLMs and run a few personal projects. A few projects turned into almost ten, all running with Docker Compose. I spend enough time with Kubernetes YAML at work!

At first, I opened each app on my laptop or phone by typing the mini PC’s IP address and the port. By the time my wife wanted to use one, even I had to look up which port it was on. [Homepage](https://gethomepage.dev/) gave us one page with links to all the apps. Now I just wanted an address we could both remember, like `http://home.homelab`.

Adding an entry to `/etc/hosts` worked on my Mac, but our iPhones still needed a way to look up the name. I wanted to leave my EE router alone and keep Pi-hole or AdGuard Home for another day. After some searching and a bit of help from ChatGPT, I settled on CoreDNS, which I already knew from Kubernetes, and Caddy.

## How a request reaches Homepage

When I open `http://home.homelab` on my home Wi-Fi, CoreDNS gives my phone the IP address of the mini PC. My phone then connects to Caddy on port 80. Caddy reads the hostname and forwards the request to Homepage on port 3000. The Caddy Docker Proxy plugin gets that hostname and port from labels in my Compose file. I use plain HTTP for this setup on my home network.

```mermaid
flowchart TD
    Client[Mac / iPhone] -->|DNS query| DNS[CoreDNS :53]
    DNS -->|Public names only| Upstream[Upstream DNS]
    DNS -.->|Homelab IP| Client
    Client -->|HTTP request| Caddy[Caddy :80]
    Caddy -->|homelab-proxy network| Homepage[Homepage :3000]
    Caddy -->|homelab-proxy network| Apps[Bridge-networked apps]
    Caddy -->|host.docker.internal| HostApps[Host-networked or native apps]
    Caddy -.->|docker-api network| Socket[Docker Socket Proxy]
    Homepage -.->|docker-api network| Socket
    Socket --> Docker[Docker Engine]
```

## Set up the network and DNS

On the mini PC, create a Docker network for Caddy and the apps it will serve.

```bash
docker network inspect homelab-proxy >/dev/null 2>&1 || \
  docker network create --driver bridge homelab-proxy
```

In your Compose project directory, create a file called `.env`. Replace `192.168.1.100` with your mini PC’s LAN address here and in the commands below. Give the mini PC a fixed LAN address or reserve its current address in your router. Your Mac and iPhones will use that address to reach CoreDNS.

```dotenv
HOMELAB_IP=192.168.1.100
TZ=Europe/London
```

Create a directory called `coredns` and save the following as `coredns/Corefile`. The first block answers IPv4 queries for any name under `.homelab` with the mini PC’s address. The second forwards queries for other domains to public DNS servers.

```text
homelab {
    template IN A {
        answer "{{ .Name }} 60 IN A {$HOMELAB_IP}"
    }
    template IN ANY {
        rcode NOERROR
    }
    cache 60
    errors
    reload
}

. {
    forward . 1.1.1.1 9.9.9.9
    cache 300
    errors
    reload
}
```

## Start CoreDNS, Caddy and Homepage

Here’s my `compose.yaml`. Caddy and Homepage share the `homelab-proxy` network. A separate Docker socket proxy gives them access to the Docker API over an internal network.

```yaml
name: homelab-infrastructure

services:
  coredns:
    image: coredns/coredns:1.15.0
    container_name: coredns
    restart: unless-stopped
    environment:
      HOMELAB_IP: ${HOMELAB_IP}
    command: ["-conf", "/Corefile"]
    ports:
      - "${HOMELAB_IP}:53:53/tcp"
      - "${HOMELAB_IP}:53:53/udp"
    volumes:
      - ./coredns/Corefile:/Corefile:ro

  caddy:
    image: lucaslorentz/caddy-docker-proxy:2.13-alpine
    container_name: caddy
    restart: unless-stopped
    depends_on:
      - docker-socket-proxy
    environment:
      CADDY_INGRESS_NETWORKS: homelab-proxy
      DOCKER_HOST: tcp://docker-socket-proxy:2375
      TZ: ${TZ}
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "${HOMELAB_IP}:80:80/tcp"
    volumes:
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - proxy
      - docker-api

  docker-socket-proxy:
    image: ghcr.io/tecnativa/docker-socket-proxy:latest
    container_name: docker-socket-proxy
    restart: unless-stopped
    environment:
      CONTAINERS: "1"
      NETWORKS: "1"
      EVENTS: "1"
      INFO: "1"
      PING: "1"
      VERSION: "1"
      SERVICES: "1"
      TASKS: "1"
      POST: "0"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - docker-api

  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    depends_on:
      - docker-socket-proxy
    environment:
      HOMEPAGE_ALLOWED_HOSTS: home.homelab
      TZ: ${TZ}
    volumes:
      - ./homepage/config:/app/config
    networks:
      - proxy
      - docker-api
    labels:
      caddy: http://home.homelab
      caddy.reverse_proxy: "{{upstreams 3000}}"

networks:
  proxy:
    external: true
    name: homelab-proxy
  docker-api:
    internal: true

volumes:
  caddy_data:
  caddy_config:
```

Homepage stores its configuration in `./homepage/config`. Its two Caddy labels are what make `http://home.homelab` point to port 3000 inside the container.

To have Homepage pick up apps with `homepage.*` labels, create `./homepage/config/docker.yaml` with the following settings. This tells Homepage how to reach the socket proxy on the shared Docker API network.

```yaml
homelab:
  host: docker-socket-proxy
  port: 2375
```

Start the services and check that all four are running.

```bash
docker compose up -d
```

```bash
docker compose ps
```

## Test from your Mac

Before changing any settings on the Mac, ask CoreDNS directly.

```bash
dig @192.168.1.100 home.homelab A +short
dig @192.168.1.100 home.homelab AAAA
dig @192.168.1.100 google.com A +short
dig +tcp @192.168.1.100 home.homelab A +short

curl -I --resolve home.homelab:80:192.168.1.100 http://home.homelab
```

The first and fourth queries should return the mini PC’s IP address. The AAAA query should finish without an IPv6 address, and the Google query should return a public address. The last command sends a request straight to Caddy using the Homepage hostname. You should see an HTTP success response or a redirect.

## Tell macOS where to find homelab apps

Create a resolver file for `.homelab` so the Mac sends just those queries to CoreDNS. The last two commands check that macOS can look up the name and reach Homepage.

```bash
sudo mkdir -p /etc/resolver
printf 'nameserver 192.168.1.100\n' | sudo tee /etc/resolver/homelab
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder

scutil --dns
dscacheutil -q host -a name home.homelab
curl -I http://home.homelab
```

You can now open `http://home.homelab` in your browser. If you run into trouble with a browser or VPN and want to undo the change, remove the resolver file and flush the cache.

```bash
sudo rm /etc/resolver/homelab
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

## Set up an iPhone

1. Open **Settings → Wi-Fi** and tap the info icon next to your home network.
2. Tap **Configure DNS → Manual**. Remove the existing servers, add your mini PC’s IP address and tap **Save**.
3. Open `http://home.homelab` in Safari. I like **Share → Add to Home Screen** for a shortcut to the dashboard.

This setting applies only to your home Wi-Fi. On that network, the iPhone sends ordinary DNS queries through CoreDNS too. Adding a public DNS server as a backup can make your homelab names fail intermittently because the phone can choose either server.

The catch for us is that if the mini PC goes offline, even ordinary websites can stop loading on our phones. Switching **Configure DNS** back to **Automatic** gets us online again. A second local resolver that also knows about `.homelab` would give us a backup.

## Give an existing app its own name

For an app that listens on port 8080, join it to the shared network and add the two Caddy labels below. Caddy connects to the container directly, so you can remove the old host port mapping if you only use it to reach the app through your browser. The optional `homepage.*` labels describe the dashboard entry if you use Homepage’s Docker discovery.

```yaml
services:
  myapp:
    # Keep the existing image and other settings.
    networks:
      - default
      - proxy
    labels:
      caddy: http://myapp.homelab
      caddy.reverse_proxy: "{{upstreams 8080}}"
      homepage.group: Utilities
      homepage.name: My App
      homepage.href: http://myapp.homelab
      homepage.description: My application
      # Optional: homepage.icon: myapp.png

networks:
  proxy:
    external: true
    name: homelab-proxy
```

From the app’s Compose directory, validate the file and redeploy the app.

```bash
docker compose config --quiet
docker compose up -d
```

From the Mac, run `curl -I http://myapp.homelab` to check the new address.

### What if the app uses host networking?

Take Open WebUI running in host mode so it can reach Ollama on `localhost`. In this case, Caddy needs to connect to the port on the mini PC itself. The `extra_hosts` entry in Caddy’s Compose service gives it the name `host.docker.internal` for that address.

Add these labels to your existing Open WebUI service. Replace 8080 with the port your app listens on and make sure it accepts connections from Caddy.

```yaml
services:
  open-webui:
    # Keep the existing image, environment and volumes.
    network_mode: host
    labels:
      caddy: http://openwebui.homelab
      caddy.reverse_proxy: "host.docker.internal:8080"
      homepage.group: AI
      homepage.name: OpenWebUI
      homepage.icon: open-webui.png
      homepage.href: http://openwebui.homelab
      homepage.description: Local AI Chat
```

Now my wife and I just open `http://home.homelab` to see all our projects in one place. Each app has a simple name too. I can go straight to `rss.homelab` to catch up on my feeds, or open `trivy.homelab` or `openwebui.homelab` without looking up a port.

![My dashboard at home.homelab showing Open WebUI, RSS Reader, Trivy and VS Code Server](/images/homelab-dashboard.png)

If you handle DNS differently in your homelab, I’d love to hear how. Leave a comment or reach out by email or on social media. Thanks for reading!
