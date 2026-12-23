+++
title = "Claude Code, But Free and Local (Ollama + Qwen)"
slug = "claude-code-but-free-and-local-ollama-qwen"
description = "Use Claude Code with a locally running Qwen coder model through Ollama for a completely free, private coding assistant."
author = "Suraj Narwade"
date = "2026-04-17"
category = "Blog"
tags = ["linux", "ollama", "llm", "ai", "claude-code", "qwen"]
series = ["local AI"]
+++

In the previous posts, we set up [Ollama](/blog/setting-up-ollama-on-linux/), added a [ChatGPT-like interface](/blog/run-your-own-chatgpt-with-ollama-and-open-webui/) with Open WebUI, and even gave it [internet browsing](/blog/add-internet-browsing-to-your-local-chatgpt/) with SearXNG. That covers the chat side of things. But what about coding?

Claude Code is Anthropic's CLI tool for using Claude as a coding assistant right in your terminal. It can read your codebase, edit files, run commands, and help you build things fast. The catch? It needs a paid Anthropic API key to work with Claude models.

But here is the thing. Ollama now supports the Anthropic Messages API, which means Claude Code can talk to local models running on your machine. No API key, no cloud, no cost. In this post, we will set it up with the Qwen 2.5 Coder model.

## Prerequisites

- Ollama installed and running ([see the first post in this series](/blog/setting-up-ollama-on-linux/))
- Claude Code installed (`curl -fsSL https://claude.ai/install.sh | bash`)
- A machine with at least 16 GB of RAM (8 GB minimum for smaller model variants)

## Pull the Qwen 2.5 Coder Model

Qwen 2.5 Coder is a code-focused model from Alibaba's Qwen team. It handles code generation, completion, and explanation quite well for a local model.

Pull it with Ollama:

```bash
ollama pull qwen2.5-coder
```

This downloads the default (7B parameter) variant. If you have more RAM and want better results, you can pull a larger variant:

```bash
ollama pull qwen2.5-coder:14b
```

Verify it is available:

```bash
ollama list
```

You should see `qwen2.5-coder` in the output.

## Quick Test

Before connecting Claude Code, make sure the model works:

```bash
ollama run qwen2.5-coder
```

Ask it something like "write a Python function to reverse a string" and confirm you get a reasonable response. Type `/bye` to exit.

## Configure Claude Code to Use Ollama

Claude Code normally connects to Anthropic's cloud API. To point it at your local Ollama instance instead, you need to set a few environment variables.

The simplest way is to pass them inline when launching Claude Code:

```bash
ANTHROPIC_AUTH_TOKEN=ollama ANTHROPIC_BASE_URL=http://localhost:11434 ANTHROPIC_API_KEY="" claude --model qwen2.5-coder
```

That is it. Claude Code will now send all requests to your local Ollama server instead of Anthropic's API.

If you don't want to type that every time, add these to your shell profile (`~/.bashrc` or `~/.zshrc`):

```bash
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_BASE_URL=http://localhost:11434
export ANTHROPIC_API_KEY=""
```

Then reload your shell and launch Claude Code with just:

```bash
claude --model qwen2.5-coder
```

## What Each Variable Does

- `ANTHROPIC_BASE_URL`: Tells Claude Code where to send API requests. We point it to Ollama's local server on port 11434.
- `ANTHROPIC_AUTH_TOKEN`: Ollama does not need authentication, but Claude Code expects a token. Setting it to `ollama` satisfies that requirement.
- `ANTHROPIC_API_KEY`: Set to an empty string so Claude Code does not complain about a missing API key.

## Taking It for a Spin

Navigate to a project directory and start Claude Code:

```bash
cd ~/my-project
ANTHROPIC_AUTH_TOKEN=ollama ANTHROPIC_BASE_URL=http://localhost:11434 ANTHROPIC_API_KEY="" claude --model qwen2.5-coder
```

Try a few things:

- Ask it to explain a file: "What does main.go do?"
- Ask it to write code: "Add a health check endpoint to this server"
- Ask it to fix a bug: "The tests in auth_test.go are failing, can you take a look?"

The model runs entirely on your machine. Your code never leaves your network. Responses will be slower than the cloud API, especially on CPU-only machines, but for many tasks it works well enough.

## A Note on Context Window

Claude Code works best with models that have large context windows (at least 32K tokens). The Qwen 2.5 Coder 7B model supports up to 32K tokens by default, which covers most use cases. If you find Claude Code struggling with larger codebases, the 14B variant handles more context and gives better results overall.

## Other Models Worth Trying

Qwen 2.5 Coder is not your only option. Any model available in Ollama that has a decent context window will work. Some alternatives:

```bash
ollama pull qwen3-coder
ollama pull deepseek-coder-v2
```

Then just swap the model name when launching:

```bash
ANTHROPIC_AUTH_TOKEN=ollama ANTHROPIC_BASE_URL=http://localhost:11434 ANTHROPIC_API_KEY="" claude --model qwen3-coder
```

## Switching Back to Cloud Claude

If you want to go back to using the real Claude API, just unset the environment variables:

```bash
unset ANTHROPIC_AUTH_TOKEN
unset ANTHROPIC_BASE_URL
unset ANTHROPIC_API_KEY
```

Or simply open a new terminal without those exports.

## Wrapping Up

With Ollama's Anthropic API compatibility, you can run Claude Code with local models for free. Your code stays on your machine, there are no API bills, and you can experiment with different models to find what works best for your workflow. The Qwen 2.5 Coder model is a solid starting point for code-related tasks. It won't match Claude's full capabilities, but for everyday coding help, it gets the job done.
