+++
title = "Understanding Local LLM Model Names"
slug = "understanding-local-llm-model-names"
description = "Learn what local LLM tags like Gemma 4 E2B, Qwen3 30B-A3B, and Q4_K_M mean, and use Ollama commands to check model size, quantization, and context length."
author = "Suraj Narwade"
date = "2026-04-18"
category = "Blog"
tags = ["linux", "ollama", "llm", "ai"]
series = ["local AI"]
+++

In the [first post](/blog/setting-up-ollama-on-linux/) of this series, we installed Ollama and ran our first local model. Now it is time to pull more models and play around. But open the [Ollama model library](https://ollama.com/library) and you will find plenty of options. How do you know which one to choose?

In this post, we will read a model listing, break down names like `gemma4:e2b` and `qwen3:30b-a3b`, and compare models on our own machine.

## Read the model page

Let's look at the [Qwen 2.5 model page](https://ollama.com/library/qwen2.5). Its Models section lists several variants of the same family. Here is a selection from that page:

| Model tag | Download size | Context window | Input |
| --- | --- | --- | --- |
| `qwen2.5:3b` | 1.9 GB | 32K | Text |
| `qwen2.5:7b` | 4.7 GB | 32K | Text |
| `qwen2.5:14b` | 9.0 GB | 32K | Text |
| `qwen2.5:32b` | 20 GB | 32K | Text |

These are listed download sizes, not the total memory needed to run a model. Allow extra RAM or GPU memory for Ollama, the context, and other applications. Listings can change, so check the page before downloading.

The tag identifies the variant; `7b` means roughly 7 billion parameters. Within the same family, a larger model can give better answers on harder tasks, but usually needs more memory and may run more slowly. The context window is the amount of text, measured in tokens, that a model can work with at once, including the prompt and response. The listed window is a limit, not a guarantee that Ollama has allocated all of it: a larger context also needs more memory. The input column tells you what the model accepts. [Ollama context length documentation](https://docs.ollama.com/context-length)

So which one is better? If you have limited memory or want quick responses, start with `3b`. If you have more room, try `7b` or `14b` on the same questions and see whether the answers justify the extra memory and time. Size alone does not rank different model families, and the listing does not measure quality on your particular task. Check the model card and relevant benchmarks, then test with your own prompts.

## Start with Gemma 4

In `gemma4:e2b`, `gemma4` is the model name and `e2b` is the tag. Think of the tag like a Docker image tag. It picks a specific variant of the model. [Gemma 4 tags on Ollama](https://ollama.com/library/gemma4/tags)

| Model | What the tag means |
| --- | --- |
| `gemma4:e2b` | The smaller Gemma 4 variant, in the 2 billion effective parameter class. |
| `gemma4:e4b` | The larger of the two, in the 4 billion effective parameter class. |

Parameters are numbers the model learns during training. The `B` stands for billion. Google uses `E` for *effective* because the count leaves out some extra weights the model looks up as it reads text. Both models have more total parameters than their tags suggest. When checking whether either will fit on your machine, look at the download size in Ollama. [Google's Gemma 4 guide](https://github.com/google-gemma/docs/blob/main/docs/tutorials/visual-guides/gemma-4.md)

If you have just installed Ollama and want to try the smaller model, download it with:

```bash
ollama pull gemma4:e2b
```

Ollama shows download progress and finishes with `success`. The first download can take a while. Once it finishes, ask the model a question:

```bash
ollama run gemma4:e2b "Explain what a container is in two sentences."
```

You should see a text response about containers. The exact answer will vary. You can also run `ollama run gemma4:e2b` without a question to start an interactive chat. Type `/bye` to leave it. If you have room for the larger model, try the same prompt with `gemma4:e4b`. Ollama downloads it on the first run. [Ollama CLI reference](https://docs.ollama.com/cli)

## A few more names you might see

- `qwen2.5:7b` and `qwen2.5:14b` are two sizes of Qwen 2.5. The `14b` variant has roughly twice as many parameters. If you compare them at the same quantization, expect the larger model to take more memory. [Qwen 2.5 tags](https://ollama.com/library/qwen2.5/tags)
- `qwen2.5-coder:7b` is a Qwen 2.5 variant trained for coding. The `coder` part tells you what it is for, and `7b` tells you its size class. [Qwen 2.5 Coder on Ollama](https://ollama.com/library/qwen2.5-coder)
- `gemma4:latest` is the default tag Ollama uses when you run `ollama run gemma4`. Use `gemma4:e2b` or `gemma4:e4b` when you want a specific size. [Gemma 4 tags on Ollama](https://ollama.com/library/gemma4/tags)

## What does A3B mean in a MoE model?

Take `qwen3:30b-a3b`. The `30b` is the total parameter class. The `a3b` says that about 3 billion parameters are active for each token the model processes. Qwen's model card gives the exact figures as 30.5 billion total and 3.3 billion active. [Qwen3 model card](https://huggingface.co/Qwen/Qwen3-30B-A3B)

MoE stands for *mixture of experts*. Experts are groups of weights inside the model. For each token, which is a small piece of text, the model picks a few experts to use. The next token might use a different set. The active count gives you an idea of how much work the model does per token. For storage and memory planning, check the size of the full model. Ollama currently lists `qwen3:30b-a3b` at 19 GB, and running it needs additional memory. [Qwen3 model card](https://huggingface.co/Qwen/Qwen3-30B-A3B) · [Qwen3 on Ollama](https://ollama.com/library/qwen3:30b-a3b)

Google uses the same idea in the name *Gemma 4 26B A4B*. Ollama lists it under the shorter tag `gemma4:26b`. When a tag only shows one number, look up the model card to see whether it uses experts. [Google's Gemma 4 model card](https://github.com/google-gemma/docs/blob/main/docs/models/gemma-4/model-card.md) · [Gemma 4 26B on Ollama](https://ollama.com/library/gemma4:26b)

## What about the long tags?

Take `qwen2.5:7b-instruct-q4_K_M`. We already know how to read the first two parts. The rest tells us how the model was tuned and how its weights were stored. [Qwen 2.5 model listing](https://ollama.com/library/qwen2.5:7b-instruct-q4_K_M)

- `instruct` means the model was tuned to follow instructions. If you want a model to chat with, look for `instruct`, `chat`, or `it`, which is short for instruction-tuned. A `base` model is usually intended for text completion or further training. [Qwen model card](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) · [Gemma 4 E2B model card](https://huggingface.co/google/gemma-4-E2B-it)
- `q4_K_M` is a quantization setting. Quantization stores weights using less precision so the model takes up less space. Ollama lists this Qwen variant at 4.7 GB, compared with 5.4 GB for `q5_K_M`. Both use the same 7B model. The smaller download can save memory, with a possible trade-off in answer quality. [Qwen 2.5 tags](https://ollama.com/library/qwen2.5/tags) · [llama.cpp quantization guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)

If you browse Hugging Face, you might see the same pieces in a filename ending in `.gguf`. GGUF is the file format used by tools like llama.cpp. A label such as `Q4_K_M` in the filename tells you how the weights inside that file are stored. [Qwen GGUF files](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct-GGUF/tree/main) · [GGUF specification](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)

## Check the model with Ollama

Let us check the models you downloaded. Start with:

```bash
ollama list
```

You will see a table similar to this example. The ID, size, and date depend on the package and when you downloaded it.

```text
NAME          ID              SIZE      MODIFIED
gemma4:e2b    7fbdbf8f5e45    7.2 GB    6 days ago
```

Look under `NAME` for the model and its tag. `SIZE` shows the space it takes on disk. If the list is empty, run `ollama pull gemma4:e2b` and check again. [Ollama CLI reference](https://docs.ollama.com/cli)

To see more details about the model, run:

```bash
ollama show gemma4:e2b
```

Look for fields such as architecture, parameters, and quantization in the output. These can tell you more than the short `e2b` tag. The exact fields and values depend on the model package and your Ollama version. You may also see capabilities listed, which can help you find out whether a model supports images.

If you already have the larger Qwen model, try `ollama show qwen3:30b-a3b`. Ollama's listing shows architecture `qwen3moe`, 30.5 billion parameters, and `Q4_K_M` quantization. Your output can vary with the model package and Ollama version. Use the model card for the active parameter count. [Qwen3 on Ollama](https://ollama.com/library/qwen3:30b-a3b) · [Qwen3 model card](https://huggingface.co/Qwen/Qwen3-30B-A3B)

To check a running model, start a chat with `ollama run gemma4:e2b`. Leave it open, open a second terminal, and run:

```bash
ollama ps
```

Look for your model in the list. `PROCESSOR` shows whether it is loaded on the CPU, GPU, or both. `CONTEXT` shows how much text Ollama allocated room for in that session. If the list is empty, start the model again and run `ollama ps` while the chat is still open. Return to the chat and type `/bye` when you are done. [Ollama context length docs](https://docs.ollama.com/context-length)

## Compare models on your own tasks

The best way to choose is to try a task you actually care about. For example, pull two sizes from the table and give them the same prompt:

```bash
ollama pull qwen2.5:3b
ollama pull qwen2.5:7b
ollama run qwen2.5:3b "Explain the difference between a container and a virtual machine, with one example of each."
ollama run qwen2.5:7b "Explain the difference between a container and a virtual machine, with one example of each."
```

Compare the answers for accuracy, useful detail, and whether they follow your instructions. Notice how long each takes to respond, and use `ollama ps` while it is running to see where it is loaded. Try several representative prompts: a single answer is not enough to judge a model. If the larger one is too slow or the improvement is small for your work, the smaller one may be the better choice on your machine.

For a coding task, you could also compare a general model with a coding-focused one:

```bash
ollama run qwen2.5-coder:7b "Write a Python function to count the occurrences of each word in a string."
```

Ollama downloads it on the first run. Compare its answer with `qwen2.5:7b` using the same prompt, and run tests against the generated code. [Qwen 2.5 Coder on Ollama](https://ollama.com/library/qwen2.5-coder)

## Wrapping Up

Start with a smaller model that suits what you want to do. For a first chat, `gemma4:e2b` is a good place to start. Check the download size and leave some memory for the conversation. Longer chats and larger documents use more memory because the model has more text to keep track of. Try the same prompts with a bigger variant if you have the room. [Ollama context length docs](https://docs.ollama.com/context-length)
