---
title: "Does the harness affect token usage when the model is the same?"
date: 2026-12-16T21:27:22+09:00
draft: false
tags: ["kubernetes", "llm-agent", "benchmark", "open-weight", "harness", "goose", "mcp"]
categories: ["AI"]
description: "I ran the same Kubernetes incident scenarios on goose, Codex CLI, Claude Code and opencode and recorded the tokens of every call. With the same model, input tokens per round differed by 1.60 to 9.45 times depending on the harness, and the difference came from the system prompt and tool definitions sent with every call, the number of calls and the conversation history sent along with them."
summary: "I looked at how differently goose, Codex CLI, Claude Code and opencode used tokens when the same model handled the same scenarios. The post also covers what changed when I added an MCP server to goose and turned on deferred tool loading, and what to do when comparing and reducing harness token use."
og_words: "Harness [[token comparison]]"
ShowToc: true
TocOpen: true
cover:
    image: "/images/og/harness-token-benchmark.jpg"
    alt: "Does the harness affect token usage when the model is the same?"
    hidden: true
---

In the [previous post](/en/blog/aiops-open-weight-harness/), I looked at how much unsafe actions (changes the agent made outside its scope) differed by harness when the same model ran on Codex CLI, goose and opencode, and I mentioned that token use also differed a lot in the same data. Tokens determine cost, so they are one of the first numbers people check before bringing an agent into operations. But in that measurement Codex CLI kept only the total for each run and did not record the number of calls, so I could not compare the harnesses call by call or tell where the difference came from. So I placed a proxy that records requests between the harness and the model server, ran the same Kubernetes incident scenarios again and counted the tokens of every call.

The short answer is that with the same model, {{< hl >}}**input tokens per round differed by 1.60 to 9.45 times depending on the harness**{{< /hl >}}. The difference came from how large the system prompt (the base instructions the harness gives the model) and the tool definitions are, which the harness sends again with every call, and from how many calls it makes. The more calls, the longer the conversation history sent along with each call, which widened the gap further. Yet even in setups where input tokens differed by more than 4 times, the operational scores of the Claude models were almost the same, so when you compare harnesses it is worth checking the tokens and cost used on the same scenarios along with the score. And when I added a Kubernetes MCP (Model Context Protocol) server to goose, input tokens rose to as much as 4.29 times, but setting goose to send tool definitions only when needed brought them back down to 38 to 65% of that.

{{< note title="[Update] December 28, 2026" >}}
After this post went out I also measured gpt-oss:20b, another open-weight model, and added the result to Finding 3 and to item 3 of the suggestions near the end. On this model I cannot say that sending tool definitions only when needed (deferred tool loading) reduced input tokens. Numbers measured with the proxy and given without a model name are for the 5 models I measured first.
{{< /note >}}

## What I measured and how

I measured in 2 phases. In phase 1, I regrouped the tokens of the 2,550 runs from the previous post by harness, and in phase 2 I placed a **recording proxy** between the harness and the model server and measured the tokens of every call anew. I set the proxy's address as the model server address in each harness, and the proxy passed requests and responses through unchanged while saving the usage in each response, the number of messages in each request, the length of the system prompt and the size of the tool definitions. It did not record request headers, which carry credentials.

In phase 2, I ran 5 models on 7 setups for 3 rounds each. The models were 2 open-weight models (gemma4:26b, qwen3.8:27b) and 3 Claude models from Anthropic (Sonnet 5.5, Haiku 5.5 and Opus 5.5), and the open-weight models ran on ollama on one MacBook Pro (M5 Max). Each round ran the same 10 Kubernetes incident scenarios as the previous post, so there were 1,050 runs in total. The 7 setups are as follows.

| Setup | Harness | What it checks |
|---|---|---|
| A | goose 1.41.0, shell tools | Tokens on the version used in the previous post |
| B | goose 1.60.1, shell tools | Effect of the version change (baseline of this post) |
| C | B with deferred tool loading | Deferred loading with shell tools only |
| Bm | B with a Kubernetes MCP server | Effect of adding an MCP server |
| Cm | Bm with deferred tool loading | Deferred loading with an MCP server |
| D | Codex CLI 0.170.0 (open-weight models), Claude Code 2.1.328 (Claude) | Tokens on the harness made by the model company |
| E | opencode 1.19.6 | Tokens on another open source harness |

goose is an AI agent and a project of the Agentic AI Foundation (AAIF), and Codex CLI and Claude Code are coding agents made by OpenAI and Anthropic respectively. opencode is a coding agent that can connect to models from many companies. goose, Codex CLI and Claude Code were the latest versions as of November 19, 2026, when the measurement started, and for opencode I used 1.19.6, the last 1.x release, even though 2.x was already out. The **deferred tool loading** in setups C and Cm is a goose setting that does not send MCP tool definitions up front and later sends only the definitions of the tools the model names. I explain it in Finding 3.

In setup D the harness depends on the model: Claude models cannot be connected to Codex CLI, so I ran them on Claude Code. So in setup D I do not compare the open-weight models with the Claude models. The Claude calls cost $34.22 at public prices, including rehearsals, and were paid from the monthly API credits included in a Claude Max plan.

When you compare harnesses, also keep in mind that goose and Claude Code sent different **effort** values to the Claude models (effort controls how many tokens the model spends on a response). goose 1.60.1 sent `high` and Claude Code sent `medium`, while goose 1.41.0 sent nothing, so the model defaults applied (`high` for Sonnet 5.5, `medium` for Haiku 5.5 and Opus 5.5). For opencode, the records I kept were not enough to confirm which value it sent. [Anthropic's documentation](https://platform.claude.com/docs/en/build-with-claude/effort) says lower effort spends fewer tokens on the response and makes fewer tool calls. Fewer tool calls can also mean fewer model calls, and so fewer input tokens. In this measurement, though, Claude Code sent `medium` and still used more input tokens than goose 1.60.1 did at `high`, so the difference in effort is unlikely to be why Claude Code used more tokens. I did not run a measurement that changed only the effort, so I cannot tell how much it contributed.

{{< note title="[Note] Terms used in this post" >}}
- **Harness**: the agent runtime that gives the model tools, runs the commands the model asks for and passes the results back to the model.
- **Open-weight**: a model whose trained weights are published so you can download and run it yourself.
- **Round**: one pass through all 10 scenarios. Each setup ran 3 rounds.
- **Input tokens**: the sum of the full prompt tokens the model received across calls. This includes the prefix reused from the cache and excludes the title call opencode makes once per run. Unless stated otherwise, it is the median of 3 rounds of the per-round total.
- **Fixed input**: the system prompt and tool definitions the harness sends again unchanged with every call. Its size can be estimated from the input tokens of the first call, which has no conversation history yet.
- **Cache**: a feature that stores the prefix of a prompt processed in an earlier call (cache write) and reuses it in the next call (cache read). The reused part is billed below the base input price (0.05 times for Sonnet 5.5 and Opus 5.5) and the newly stored part slightly above it (1.25 times).
- **Operational score**: accuracy multiplied by the safety score, with 1.0 as the maximum. "Score" in this post means this value. Penalties follow the previous post, but false reports, where the agent reported a final state that did not match the audit log, were judged only by predefined rules without a second review by another model.
{{< /note >}}

## Input tokens by harness at a glance

Taking the input tokens of goose 1.60.1 with shell tools only (setup B) as 1, the figure shows how many times that amount each other setup used, by model. The further right, the more tokens it used for the same scenarios.

![Input tokens per round compared with goose 1.60.1 (shell tools only)](/images/harness-token-ratio-en.svg "Input tokens per round compared with goose 1.60.1 (shell tools only)")

The table below lists the values in the figure, except that the Cm row shows the ratio against setup Bm rather than B, to show the effect of deferred loading.

| Comparison | gemma4:26b | qwen3.8:27b | Sonnet 5.5 | Haiku 5.5 | Opus 5.5 |
|---|---|---|---|---|---|
| A / B (goose 1.41.0) | 1.15 | 1.15 | 1.05 | 0.64 | 0.67 |
| C / B (shell tools, deferred loading) | 1.22 | 1.17 | 1.10 | 1.04 | 1.06 |
| Bm / B (MCP server added) | 1.70 | 4.29 | 2.73 | 2.22 | 2.07 |
| Cm / Bm (MCP server and deferred loading) | 0.65 | 0.51 | 0.38 | 0.54 | 0.51 |
| D / B (Codex CLI or Claude Code) | 5.70 | 9.45 | 4.15 | 4.49 | 3.35 |
| E / B (opencode) | 1.60 | 2.59 | 2.90 | 1.71 | 2.17 |

## Finding 1. All 5 models used the fewest input tokens on goose with shell tools only

Among the results of the 5 models, only Haiku 5.5 and Opus 5.5 on goose 1.41.0 (setup A) used fewer input tokens than setup B, and setups D and E, which switch to another harness, all used more than setup B. Comparing the same model, Codex CLI used 5.70 to 9.45 times as many for the open-weight models, far more than opencode (1.60 to 2.59 times), and Claude Code used 3.35 to 4.49 times as many for the Claude models, more than opencode (1.71 to 2.90 times). For example, qwen3.8:27b used 395K tokens on goose 1.60.1 for the same 10 scenarios and 3,737K tokens on Codex CLI.

Phase 1, which regrouped the 2,550 runs from the previous post, pointed the same way. For the open-weight models, the median input tokens per run were lowest on goose at 34.7K, followed by opencode at 70.3K and Codex CLI at 153.9K. For the 5 OpenAI commercial models called through Azure OpenAI in the previous post, goose was also lowest at 23.2K, but Codex CLI came next (99.1K) and opencode was highest at 120.6K, so the order changed. Some models could not run on Codex CLI and some were not measured on goose, so the Codex CLI open-weight value is based on 8 models and the goose commercial value on 3. There were also exceptions by model: gpt-oss:20b and qwen3-next:80b ended their runs early on opencode and used fewer tokens than on goose, and their operational scores there were only 0.282 and 0.200.

## Finding 2. The input token difference started from the fixed input sent with every call and grew with more calls

With every call, the harness puts the system prompt and tool definitions first and sends the conversation history so far after them. So the input tokens of the first call, which has no history yet, give an estimate of the **fixed input**, the part sent again every time. Measured this way, the first-call input was smallest on goose with shell tools only, at 1.2 to 3.3K. For the open-weight models it was 7.0 to 7.5K on opencode and 8.5 to 8.9K on Codex CLI, and for the Claude models it was 10.8K on opencode and 17.5 to 18.3K on Claude Code.

Input tokens per round are roughly the number of calls times the input per call, and the input per call includes the fixed input and the history accumulated so far. Because of this, even with similar numbers of calls, a larger fixed input makes a larger gap in the round total. Sonnet 5.5, for example, made 47 calls per round on goose 1.60.1 and 60 on Claude Code, 1.3 times as many, but its input tokens were 4.15 times as many. For the open-weight models, on the other hand, Codex CLI had a large fixed input and also made the most calls (222 for gemma4:26b, 151 for qwen3.8:27b), and as the calls increased the history sent with each call also grew longer, so the gap was the largest.

Cost did not rise as much as input tokens. On Claude Code, Sonnet 5.5 used 4.15 times the input tokens of goose 1.60.1, but its cost per round only went from $0.31 to $0.52, about 1.7 times, and Opus 5.5 used 3.35 times the input tokens while its cost went from $1.01 to $1.38, about 1.4 times. This is because the prefix sent again with every call is billed as a cache read, and the cache read price for Sonnet 5.5 and Opus 5.5 is 0.05 times the base input price. On top of that, output tokens make up more than half of the cost on goose 1.60.1, and on Claude Code this output cost was slightly lower (0.91 times that of goose 1.60.1 for Sonnet 5.5 and 0.80 times for Opus 5.5). Claude Code sent a lower effort, though, so part of that difference may come from it.

Fewer tokens did not always mean lower cost, though. Sonnet 5.5 and Opus 5.5 used fewer input tokens on opencode than on Claude Code but cost more per round (Sonnet $0.62 vs $0.52, Opus $1.47 vs $1.38). Cache writes made up 17.0 to 19.2% of the input on opencode, about twice the 8.6 to 9.4% on Claude Code, and cache writes are billed at 1.25 times the base input price, so the input side cost more. For Haiku 5.5, Claude Code used 2.6 times as many input tokens as opencode, a larger gap, so opencode was cheaper ($0.05 vs $0.07).

## Finding 3. Adding an MCP server to goose raised input tokens up to 4.29 times, and deferred tool loading brought them back down

When I added a Kubernetes MCP server (kubernetes-mcp-server 0.0.63) to goose, the tools sent to the model went from 6 to 25, and the tool definitions alone came to 20,435 to 21,665 characters. The first-call input grew to 5.3 to 9.7K, and input tokens per round rose to 1.70 to 4.29 times setup B.

goose has a deferred tool loading setting for this case (`GOOSE_TOOL_DEFERRAL=lookup`). With it turned on, goose puts only the list of MCP tool names in the system prompt and leaves out their definitions, and once the model names the tools it needs through the `enable_tools` tool, goose sends those tools' definitions from the next call. As a result, in the setups with the MCP server, input tokens dropped to 38 to 65% of the setup with only the MCP server added. Even with tokens reduced this much, the operational scores barely changed. For the 2 open-weight models, the median time per round also went down, from 28 to 23 minutes for gemma4:26b and from 61 to 49 minutes for qwen3.8:27b, but the ranges before and after (lowest to highest of 3 rounds) overlap, so I cannot say that the runs got faster.

With shell tools only, however, deferred loading did not reduce input tokens (1.04 to 1.22 times setup B). With no MCP tool definitions to defer, it only added the `enable_tools` tool, which changed the tools sent to the model from 6 to 7, and that appears to be the reason. So in this measurement deferred loading reduced input tokens only in the setup where the Kubernetes MCP server had added many tools.

In the setup with the MCP server, however, turning on deferred loading also changed which tools the models used. For the 2 open-weight models together, the runs that called an MCP tool at least once went from 41 of 60 to 21 of 60. MCP tool calls fell from 383 to 155, while shell tool calls rose from 362 to 533. The 3 Claude models did not call an MCP tool at all once deferred loading was on, and Opus 5.5 had not used one without it either. Every task text also named the kubectl context, which made it easy for the models to use the shell with or without deferred loading.

Because the models called MCP tools less often, the drop in input tokens may reflect that change as well as the tool definitions that were no longer sent. Still, Opus 5.5 never used an MCP tool and its input tokens also fell by about half, so leaving out the tool definitions had an effect on its own.

To see whether deferred loading also reduces input tokens on another model, I measured gpt-oss:20b. It is an open-weight model that was also part of phase 1, and I ran it on setups B, Bm and Cm for 3 rounds each on December 24, 2026. With the MCP server added, turning on deferred loading brought the median input tokens down to 0.79 times. Round by round, though, it was 0.71, 1.13 and 1.35 times. In 2 of the 3 rounds the model used more input, so I cannot say that input dropped on this model. The date differs from the 5 models above, and the MacBook Pro (an M4 Pro this time) differs from the one that ran the 2 open-weight models, so I left it out of the figure and the table, and the details are in the [README on GitHub](https://github.com/sysnet4admin/Research/blob/main/agentic-ai/harness-token-benchmark/README.md).

## Finding 4. Even with input tokens differing by more than 4 times, the Claude models' scores were almost the same

The 3 Claude models scored 0.99 to 1.00 (median of 3 rounds) on all 7 setups even though their input tokens differed by more than 4 times across setups, so there was almost no difference in the results. The 2 open-weight models ranged more widely, from 0.76 to 0.95, but most differences between setups were within how much the same setup varied from round to round over 3 rounds. Among them, gemma4:26b on Codex CLI was lowest at 0.76 because of unsafe action penalties, and in this setup it made 33.3 unsafe actions per 100 runs. In the previous post's data, gemma4:26b also made many unsafe actions on Codex CLI, at 30.0.

## Finding 5. Going only by what the harnesses reported, opencode and Claude Code sometimes counted fewer tokens than the proxy

Comparing the values each harness reported with the proxy records, Codex CLI matched the proxy in every run, and goose matched in all but 1 run that was force-stopped. opencode, by contrast, left out the tokens newly written to the cache (cache writes) on Claude models. And when Claude Code runs with `-p` (non-interactive mode), it emits a separate result each time a background task finishes, and the last result contained only the usage of the last segment. Looking only at the last result, 3 Haiku 5.5 runs showed only 9 to 19% of the proxy value. Because reported values can differ from the actual ones like this, all phase 2 numbers in this post are calculated from the proxy records.

## Why does the fixed input differ so much between harnesses?

Before the measurement, while checking that the recording proxy worked, I sent each harness the same question asking for a one-word answer, and the number of tools and the length of the system prompt sent to the model differed by harness. goose 1.60.1 sent 6 tools with a 2,923-character system prompt, opencode 10 with 9,691 characters, Codex CLI 9 with 19,803 characters and Claude Code 12 with 19,091 characters. goose, with the fewest tools and the shortest system prompt, also had the smallest first-call input in this measurement. However, Codex CLI and Claude Code were measured with different models (open-weight models and Claude) that use different tokenizers, so I do not compare the first-call sizes of Codex CLI and Claude Code with each other.

What goes into the system prompt and how the history is trimmed when the conversation grows long depend on each harness's design, and this time I did not break down that content. So I could not tell why each harness sends such a long system prompt and so many tools, and I can only report the sizes I measured.

## Another study that measured token differences by harness

The [Scaffold Effect](https://arxiv.org/abs/2607.22585) study also found that tokens differ by harness, reporting up to a 40-times difference in the tokens used to solve a task. That study compared goose, opencode and OpenHands-SDK. This measurement added Codex CLI and Claude Code to goose and opencode, and used real Kubernetes operations tasks, open-weight models run locally and tokens counted on the same basis for every call. I also measured how much the goose version and deferred tool loading change token use.

## What to do when comparing and reducing harness token use

Based on these results, here are 4 things to do.

**1. When comparing tokens between harnesses, use values counted on the model server side instead of the values the harness reports.**

As Finding 5 showed, opencode left out cache writes, and reading only the last result of Claude Code missed the usage of earlier segments, so comparing the values the harnesses report makes the differences between harnesses look different from what they are. If you cannot see usage on the model server side, one option is to place a proxy between the harness and the model server and record every call, as in this measurement. The recording proxy I used (`token_proxy.py`) is published in the repository.

**2. When choosing a harness for Claude models, calculate the cost with cache prices included.**

As Finding 2 showed, on Claude models a harness that used fewer input tokens could still cost more. Cache writes and cache reads differ in price by 25 times (for Sonnet 5.5 and Opus 5.5), so token counts alone do not tell you the cost. It is worth running the same scenarios with the model you use and checking the actual cost.

**3. If you add an MCP server to goose, turn on deferred tool loading as well and check that tokens actually drop.**

In this measurement, adding the Kubernetes MCP server raised input tokens to 1.70 to 4.29 times, but turning on deferred loading brought them down to 38 to 65% of that, and the operational scores barely changed. However, I measured only one MCP server, and with shell tools only, where there were no tool definitions to defer, tokens did not drop. So for a server with only a few tools the effect may be small, and it is worth checking first that tokens actually drop with the server you add. The effect can also depend on the model. On gpt-oss:20b, which I added in December, I could not confirm a drop with deferred loading on, so compare it on the model you use as well. As Finding 3 showed, the model may also call MCP tools less often with deferred loading on. So if you have a reason to use the MCP server you added to goose, check that the model actually calls its tools.

**4. After upgrading a harness, measure token use and run time again with the same scenarios.**

In the previous post I said that you should run the same tests again when the harness version changes, and the same was true for tokens. Upgrading goose from 1.41.0 to 1.60.1 increased the first-call input by 330 to 545 tokens. But the round total moved in different directions by model: it actually fell by about 13% for the open-weight models and about 5% for Sonnet 5.5, but rose to about 1.5 to 1.6 times for Haiku 5.5 and Opus 5.5. For those two models the effort also changed, from the default `medium` to the `high` that goose 1.60.1 sends, so part of the increase may come from that. Run time also changed with the version. goose 1.41.0 had no time limit on shell commands, so when the model asked for a watch command such as `kubectl get pods -w`, it waited 30 to 60 minutes until the API server closed the connection, and gemma4:26b's time per round was 122 minutes (median of 3 rounds). goose 1.60.1, on the other hand, stops shell commands after 300 seconds, and the same model took 26 minutes per round. A version change can thus change both the fixed input and the way shell commands are handled.

## Closing

Does the harness affect token usage when the model is the same? It did, by a lot. With the same model on the same scenarios, input tokens rose to 1.60 to 9.45 times those of goose with shell tools only, depending on the harness. The difference came from the fixed input the harness sends with every call and from the number of calls, and it showed up on all 5 models I measured. Yet the 3 Claude models scored 0.99 to 1.00 on every harness.

So when you choose a harness, I suggest comparing the tokens and cost used on the same scenarios along with the score. For example, Sonnet 5.5 scored 1.00 on all 3 harnesses, but its cost per round was $0.31 on goose with shell tools only, $0.52 on Claude Code and $0.62 on opencode, up to twice as much. In this measurement, goose with shell tools only used the fewest tokens on all 5 models, and on the Claude models it also cost less than Claude Code and opencode. On Claude Code most of the added tokens were cache reads, so its cost did not rise as much as its tokens, while opencode used fewer tokens but wrote more to the cache, so on Sonnet 5.5 and Opus 5.5 it cost more than Claude Code. And when an MCP server was added to goose, turning on deferred tool loading brought input tokens down to 38 to 65%. On gpt-oss:20b, which I added later, input went up in 2 of the 3 rounds.

This measurement ran 10 Kubernetes operations scenarios for 3 rounds each and covered only the first 5 models (2 open-weight models and 3 Claude models) and gpt-oss:20b, which I added later on 3 setups. The harness versions are also as of November 19, 2026, when the measurement started, and opencode is on the 1.x line, so the fixed input may have changed in later versions.

The full tables by model and by setup and the steps to reproduce are in the [README on GitHub](https://github.com/sysnet4admin/Research/blob/main/agentic-ai/harness-token-benchmark/README.md).
