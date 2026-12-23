+++
title = "Add Internet Browsing to Your Local ChatGPT (Ollama + Open WebUI + SearXNG)"
slug = "add-internet-browsing-to-your-local-chatgpt"
description = "Give your self-hosted ChatGPT access to live web results by adding SearXNG to your Ollama and Open WebUI setup."
author = "Suraj Narwade"
date = "2026-04-16"
category = "Blog"
tags = ["linux", "ollama", "llm", "ai", "docker", "self-hosted", "searxng"]
series = ["local AI"]
+++

In the [first post](/blog/setting-up-ollama-on-linux/) of this series, we installed Ollama and started running models locally. In the [second post](/blog/run-your-own-chatgpt-with-ollama-and-open-webui/), we added Open WebUI to get a proper ChatGPT-like chat interface. At this point you have a fully working local ChatGPT. But there is one big limitation: it cannot look anything up on the internet.

Ask your local model about today's news, a recent software release, or current stock prices and it will either make something up or tell you it does not have that information. That is because LLMs have a knowledge cutoff. They only know what was in their training data, and that data has a fixed end date. Anything after that is a blind spot.

The fix? Give it access to a search engine. In this post, we will add SearXNG to our setup so that Open WebUI can search the web and feed real-time results into the conversation.

## What is SearXNG?

SearXNG is a free, open-source metasearch engine. It aggregates results from Google, Bing, DuckDuckGo, and dozens of other sources without tracking you. You self-host it, so your search queries stay on your machine.

For our use case, SearXNG acts as the bridge between your local LLM and the live internet. When you enable web search in Open WebUI, it sends a query to SearXNG, gets back search results, and passes those results to the model as context. The model then uses that context to give you an up-to-date answer.

## Adding SearXNG to Docker Compose

We already have a `docker-compose.yml` from the previous post with Open WebUI in it. We are going to add SearXNG to the same file.

Open your existing `docker-compose.yml` in `~/open-webui` and update it to look like this:

```yaml
services:
  openwebui:
    network_mode: host
    environment:
      - OLLAMA_BASE_URL=http://localhost:11434
      - ENABLE_RAG_WEB_SEARCH=true
      - RAG_WEB_SEARCH_ENGINE=searxng
      - SEARXNG_QUERY_URL=http://localhost:8888/search?q=<query>&format=json
    image: ghcr.io/open-webui/open-webui:main
    volumes:
      - open-webui:/app/backend/data

  searxng:
    image: searxng/searxng:latest
    network_mode: host
    volumes:
      - ./searxng:/etc/searxng
    environment:
      - SEARXNG_BASE_URL=http://localhost:8888/
      - BIND_ADDRESS=0.0.0.0:8888

volumes:
  open-webui:
```

A few things to note here:

- SearXNG runs on port `8888` to avoid conflicts with Open WebUI on `8080`.
- We are using `network_mode: host` for SearXNG as well, keeping things consistent with our existing setup.
- The `SEARXNG_QUERY_URL` tells Open WebUI where to send search queries. The `<query>` placeholder gets replaced with the actual search term and `format=json` ensures we get structured results back.

## Configuring SearXNG

Before starting the containers, we need a basic SearXNG configuration. Create the config directory and settings file:

```bash
mkdir -p ~/open-webui/searxng
```

Create `~/open-webui/searxng/settings.yml` with this content:

```yaml
use_default_settings: true

server:
  secret_key: "your-secret-key-change-this"
  bind_address: "0.0.0.0:8888"

search:
  formats:
    - html
    - json
```

The important part here is enabling the `json` format. By default, SearXNG only serves HTML results. Open WebUI needs JSON responses to parse the search results and pass them to the model.

Replace `your-secret-key-change-this` with any random string. You can generate one with:

```bash
openssl rand -hex 32
```

You can also create a `~/open-webui/searxng/limiter.toml` file to disable rate limiting for local use:

```toml
[botdetection.ip_limit]
link_token = false
```

This prevents SearXNG from blocking requests from Open WebUI, which can happen since the requests come in quick bursts.

## Starting Everything Up

Now bring up the updated stack:

```bash
cd ~/open-webui
docker compose up -d
```

Docker will pull the SearXNG image on the first run. Once both containers are up, verify SearXNG is working by hitting it directly:

```bash
curl "http://localhost:8888/search?q=hello&format=json" | head -c 200
```

You should see JSON output with search results. If you get an error about the format not being allowed, double check that your `settings.yml` includes `json` in the formats list.

## Configuring Open WebUI to Use Web Search

Now open Open WebUI in your browser at `http://localhost:8080`.

If you set the environment variables in `docker-compose.yml` as shown above, Open WebUI should already know about SearXNG. But you can also configure it through the UI:

1. Go to **Admin Panel** (gear icon) then **Settings** then **Web Search**
2. Toggle **Enable Web Search** on
3. Set the **Web Search Engine** to `searxng`
4. Set the **SearXNG Query URL** to `http://localhost:8888/search?q=<query>&format=json`
5. Click **Save**

## Testing It Out

Start a new chat and click the **"+"** button next to the message input. You should see a **Web Search** toggle. Enable it, then ask something that requires current information:

- "What is the latest version of Go?"
- "What happened in tech news today?"
- "What is the current weather in Pune?"

You will notice that Open WebUI first runs a search query, shows the sources it found, and then the model generates a response using those search results as context. The answer will include references to the actual web pages it pulled information from.

If web search is not showing up, restart the Open WebUI container to make sure it picks up the new environment variables:

```bash
docker compose restart openwebui
```

## How It Works Under the Hood

The flow looks like this:

1. You type a question with web search enabled
2. Open WebUI sends a search query to SearXNG at `localhost:8888`
3. SearXNG aggregates results from multiple search engines and returns them as JSON
4. Open WebUI takes the top results, extracts relevant text, and adds it to the prompt as context
5. The model reads that context and generates an answer grounded in real, current information

This is essentially Retrieval-Augmented Generation (RAG) with live web data. The model still runs entirely on your machine through Ollama. SearXNG handles the searching. Open WebUI ties it all together.

## Wrapping Up

With SearXNG added to the stack, your local ChatGPT is no longer stuck in the past. It can look things up, cite sources, and give you answers based on what is actually happening right now. And the whole thing runs on your hardware with no data leaving your network.

The setup is now three pieces working together: Ollama for model inference, Open WebUI for the chat interface, and SearXNG for web search. All self-hosted, all open source.
