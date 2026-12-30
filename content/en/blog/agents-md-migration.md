---
title: "Does switching CLAUDE.md to AGENTS.md slow Claude Code down?"
date: 2026-07-03
draft: false
tags: ["claude-code", "agents-md", "aaif", "context-file", "llm-agent", "benchmark", "kubernetes"]
categories: ["AI"]
description: "Measured whether the two workarounds for migrating a project context file from CLAUDE.md to AGENTS.md (import and symlink) cost speed or tokens in Claude Code, across 5 model configurations and 210 runs. No penalty on either axis."
summary: "The two AGENTS.md migration workarounds (import, symlink) were measured on Kubernetes incident-response tasks: no penalty in speed or context-load tokens; deltas moved with the symlink control, marking them as run variance."
ShowToc: true
TocOpen: true
cover:
    image: "/images/og/agents-md-migration.jpg"
    alt: "Does switching CLAUDE.md to AGENTS.md slow Claude Code down?"
    hidden: true
---

{{< note title="[Update] December 31, 2026" >}}
I wrote this post in July 2026, when Claude Code could not read `AGENTS.md` directly. Since Claude Code 2.1.277, released in September 2026, it can. The workarounds in this post are therefore no longer always necessary, but there are cases where keeping them is the safer choice, so please check the [follow-up post](https://kuberneteslab.dev/en/blog/agents-md-native/) before you migrate. The measurements in the body are left as they were.
{{< /note >}}

## The context files keep multiplying

If your team uses AI coding agents, your repository root probably collects files like these: a `CLAUDE.md` for Claude Code, a rules file for Cursor, instructions for Copilot. The content is nearly identical: build commands, test procedures, boundaries the agent must not cross. Every new tool means copying the same content under another filename, and fixing one copy means forgetting another.

[AGENTS.md](https://agents.md/) is the industry's answer: an open format governed by AAIF (Agentic AI Foundation) under the Linux Foundation, read by 30+ agents. One file to cover every tool.

But Claude Code does not read AGENTS.md natively yet ([issue #34235](https://github.com/anthropics/claude-code/issues/34235)). Migrating requires a workaround: either keep a single `@AGENTS.md` import line in `CLAUDE.md`, or turn `CLAUDE.md` into a symlink pointing at `AGENTS.md`.

That is where the worry starts. A context file loads on every agent session, so even a small cost in the indirection compounds across every session your team runs. Princeton's [measurement study](https://arxiv.org/abs/2601.20404) covered only Codex, which reads AGENTS.md natively; nobody had measured the import or symlink path. So I measured it. The numbers and the reproduction steps are in the [GitHub repository](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration).

## What was measured

The same content, delivered three ways:

- **A (native)**: the body lives in `CLAUDE.md`, as today.
- **B (import)**: `CLAUDE.md` holds a single `@AGENTS.md` line; the body moves to `AGENTS.md`.
- **C (symlink)**: the body lives in `AGENTS.md`; `CLAUDE.md` is a symlink to it.

The payload is checksum-identical across the three conditions, and it is not a synthetic document: it is the working context file of a real benchmark project (cluster rules, scoring formulas, known pitfalls).

The tasks are Kubernetes incident response. On a dedicated cluster, each run injects a fault (a broken deployment, a wrong Service selector, an OOM limit) and the agent has to find and fix it. Before measuring speed, a canary line planted in the payload ("answer PING with PONG") confirmed each delivery method actually loads: all three responded, and a no-context control did not, so the check itself is valid.

The volume: one pass over 10 scenarios (30 runs, Sonnet 5), then a sweep over the 4 low-variance scenarios with 5 models (Haiku 4.5, Sonnet 4.6, Sonnet 5, Opus 4.8, Fable 5) x 3 repetitions (180 runs). All 210 runs completed cleanly.

## The result: nothing to worry about

The closest cost signal is cache-write tokens. If the indirection inflated what gets loaded, B would exceed the symlink control C. It never did.

| Model | A (native) | B (import) vs A | C (symlink) vs A |
|---|---|---|---|
| Haiku 4.5 | 22,049 | -3.1% | +1.3% |
| Sonnet 4.6 | 14,357 | -2.7% | -1.2% |
| Sonnet 5 | 17,482 | +4.9% | +4.6% |
| Opus 4.8 | 15,542 | -3.6% | -1.0% |
| Fable 5 | 16,357 | -1.0% | -1.2% |

The table was corrected on 2026-11-25. In two runs Claude Code emitted two usage reports, and reading only the last one undercounted them. Before the correction it showed +6% and +6% for Sonnet 5 and -3% for the Fable 5 import.

On no model does B systematically exceed the symlink (C). On four models the import came in 1 to 4% lower; on Sonnet 5 it measured +4.9%, but the symlink moved by +4.6% in the same runs. A symlink cannot mechanically differ from native, so a delta that moves with it is run variance, not a delivery cost.

Wall time swings more, but with no direction: B is faster on some models and slower on others, and the largest time gaps come with near-zero token gaps. A delivery-method overhead would push one way consistently; this pattern is the agent taking a slightly different solution path each run. Per-model numbers are in the [README results section](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration).

## Why it comes out this way

The symlink being free is simple: the moment Claude Code opens the `CLAUDE.md` path, the OS resolves the link and returns the content of `AGENTS.md`. From Claude Code's side the read is identical to native; the filesystem does the work. That makes C a built-in control group.

The import never systematically exceeded that control: 1 to 4% below native on four models, and +4.9% on Sonnet 5 with the control at +4.6%. Either way, the point stands: the workaround is not a tax.

## What this means for a team

You can make AGENTS.md the canonical file and shrink `CLAUDE.md` to a single `@AGENTS.md` line. You lose neither speed nor tokens, and however many tools you add, there is one file to maintain.

Two caveats. First, this measurement answers the speed and token-cost question; answer accuracy and safety (whether destructive kubectl commands increase or decrease) need separate scoring and were not part of this pass. Second, what you put in the file matters more than how you deliver it: an [ETH Zurich study](https://arxiv.org/abs/2602.11988) found LLM-generated context files lowered success rates and raised costs by over 20%. Curate the file by hand; pick whichever delivery method is convenient.

## Closing

What blocks a migration is usually an unmeasured worry. "It might be slower" does not go away until someone measures it. Measured, there was no penalty on any configuration from Haiku to Fable, across two Sonnet generations. The harness, cluster provisioning, and aggregation scripts are all in the [GitHub repository](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration), so you can run the same comparison with your own context file.
