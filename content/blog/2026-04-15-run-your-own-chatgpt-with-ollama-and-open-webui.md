+++
title = "Run Your Own ChatGPT with Ollama and Open WebUI on Linux"
slug = "run-your-own-chatgpt-with-ollama-and-open-webui"
description = "Set up a self-hosted ChatGPT-like interface on Linux using Ollama and Open WebUI with Docker Compose."
author = "Suraj Narwade"
date = "2026-04-15"
category = "Blog"
tags = ["linux", "ollama", "llm", "ai", "docker", "self-hosted"]
series = ["local AI"]
+++

In the [previous post](/blog/setting-up-ollama-on-linux/), we got Ollama installed and running models from the terminal. That works great for quick prompts, but if you want a proper chat interface like ChatGPT, you need a frontend. Open WebUI gives you exactly that. It is an open-source web interface that connects to Ollama and provides a clean, familiar chat experience right in your browser.

By the end of this post, you will have your own self-hosted ChatGPT running entirely on your machine.

## Prerequisites

Before we start, make sure you have:

- Ollama installed and running ([see the previous post](/blog/setting-up-ollama-on-linux/))
- At least one model pulled (e.g., `ollama pull llama3.2`)
- Docker and Docker Compose installed

## Configure Ollama to Listen on All Interfaces

By default, Ollama only listens on `127.0.0.1`. Since Open WebUI will connect to it over the network, we need Ollama to listen on `0.0.0.0`.

Edit the Ollama systemd service:

```bash
sudo systemctl edit ollama
```

This opens an override file. Add the following:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

Save and close the file. Then reload and restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Verify it is listening on all interfaces:

```bash
ss -tlnp | grep 11434
```

You should see `0.0.0.0:11434` instead of `127.0.0.1:11434`.

## Set Up Open WebUI with Docker Compose

Create a directory for your setup:

```bash
mkdir ~/open-webui && cd ~/open-webui
```

Create a `docker-compose.yml` file with the following content:

```yaml
services:
  openwebui:
    network_mode: host
    environment:
      - OLLAMA_BASE_URL=http://localhost:11434
    image: ghcr.io/open-webui/open-webui:main
    volumes:
      - open-webui:/app/backend/data
volumes:
  open-webui:
```

We are using `network_mode: host` here so the container shares the host network stack directly. This means Open WebUI can reach Ollama on `localhost:11434` without any port mapping.

**Note:** If you run into authentication issues pulling from `ghcr.io`, you can use the Docker Hub image instead. Just replace the image line with:

```yaml
    image: openwebui/open-webui
```

Start it up:

```bash
docker compose up -d
```

The first run will pull the Open WebUI image, which might take a minute or two.

## Access the Web Interface

Once the container is running, open your browser and go to:

```
http://localhost:8080
```

On your first visit, Open WebUI will ask you to create an admin account. Fill in a username and password. This account is local to your instance and stored in the Docker volume.

After signing in, you will see a chat interface that looks very similar to ChatGPT. Select a model from the dropdown at the top and start chatting.

## Verifying the Connection

If Open WebUI cannot reach Ollama, you will see an error in the chat window. A few things to check:

- Make sure Ollama is running: `sudo systemctl status ollama`
- Confirm it is listening on `0.0.0.0`: `ss -tlnp | grep 11434`
- Check the Open WebUI logs: `docker compose logs openwebui`

## Updating Open WebUI

Since we are using the `main` tag, updating is straightforward:

```bash
docker compose pull
docker compose up -d
```

Your chat history and settings are stored in the `open-webui` Docker volume, so they persist across updates.

## Wrapping Up

With Ollama handling the model inference and Open WebUI providing the frontend, you now have a fully self-hosted ChatGPT alternative running on your Linux machine. Your data stays on your hardware, there are no API costs, and you can swap models anytime with a simple `ollama pull`. It is a solid setup for personal use or for sharing with others on your local network.
