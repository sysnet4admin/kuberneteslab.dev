---
title: "2027 AI Standard Architecture Background Briefing"
date: 2026-11-29T10:00:00+09:00
draft: false
tags: ["kubernetes", "ai", "standard-architecture", "mcp", "a2a", "agent-sandbox", "agentgateway", "llm-d", "vllm", "kserve"]
categories: ["AI"]
description: "A background briefing on the 2027 AI Standard Architecture, drawn for the first time this year. It covers why the chapter is split into an Agentic AI Platform and AI Inference Infrastructure, how selected tools were separated from Promising ones, and the candidates left off the poster."
summary: "Agent and inference tools shipped their 1.0 releases one after another over the past year, so the AI chapter now has a poster of its own. This post explains the selection criteria, which weighed managed Kubernetes support and production case studies most heavily, the two battlegrounds of gateways and agent execution environments, and what was taken off the poster."
ShowToc: true
TocOpen: true
cover:
    image: "/images/og/2027-ai-stnd-arch-backbrief.jpg"
    alt: "2027 AI Standard Architecture Background Briefing"
    hidden: true
---

[![2027 AI Standard Architecture poster](/images/2027-ai-stnd-arch-thumbnail.en.png "2027 AI Standard Architecture")](https://github.com/sysnet4admin/_Book_k8sInfra/blob/main/docs/k8s-stnd-arch/2027/ai/2027-ai-stnd-arch.en.pdf)

The AI Standard Architecture was drawn for the first time this year, so before deciding which tools to include we had to decide how to structure it. The tools selected for each cell are in the [README](https://github.com/sysnet4admin/_Book_k8sInfra/blob/main/docs/k8s-stnd-arch/2027/ai/README_en.md). This post is a background briefing that explains what is behind them: the thinking that went into the AI chapter, and why each candidate went onto the poster or was left off. How the Kubernetes chapter was decided is in a separate post, the [2027 Kubernetes Standard Architecture Background Briefing](/en/blog/2027-k8s-stnd-arch-backbrief/).

## Why a separate AI chapter this year?

The 2026 Standard Architecture left out AI-related projects other than Kubeflow. Instead, it said that once standardized patterns for inference and training became clear, they would be reflected in the 2027 Standard Architecture, and over the following year related projects reached 1.0 one after another. For example, Agent Sandbox released 1.0.0 on August 28, 2026, LeaderWorkerSet on October 16, llm-d on October 20, Agent Substrate on November 5, and kagent on November 9.

With the ways of running agents and inference on Kubernetes settling quickly like this, we judged that drawing a separate chapter made more sense than adding a few cells to the Kubernetes chapter. The tools in the AI chapter use components from the Kubernetes chapter directly, though, so the two chapters were published together and connect to each other. The 2026 edition also noted that vLLM was likely to be used as something close to the standard for LLM serving, and this year the AI chapter makes vLLM the default inference engine.

## A poster closer to a forecast, and the Promising tag

The AI chapter covers products that are expected to be widely used over the next year as well as products that have already proven themselves, which makes it closer to a forecast. If we selected only products proven over several years, as in the Kubernetes chapter, most cells would be empty. If we drew every candidate as selected, tools that are still before 1.0 or that often make breaking changes would look like standards.

So we marked tools that are not ready to be selected yet, but worth continuing to check, as "Promising". We will check these tools again every year and either move them to selected or drop them. This area is still changing fast enough that more than half of the AI tools on the poster carry this tag right now. In this post I call the tools with the Promising tag "tools to watch".

## How we separated selected tools from tools to watch

So which tools did we select, and which did we decide to watch? Going by the four criteria in the introduction, we checked user interest through managed Kubernetes support and public case studies, community interest through the number of recent contributors, sustainability through the license and whether commits are concentrated in one company or one person, and maturity through whether a tool has reached 1.0 and through recent breaking changes. The ones we weighed most heavily were managed Kubernetes support and real-world usage.

For example, vLLM is still at 0.x, but we selected it because GKE, EKS, AKS, and OpenShift AI all support it as an engine. KServe is also at 0.x, but model serving in OpenShift AI is based on KServe, and there were many public production case studies. llm-d Router, which lives in a separate repository from llm-d, released 1.0.0 only recently, on October 16, 2026, but we kept it as selected because GKE Inference Gateway is based on llm-d Router and AKS's Application Gateway for Containers also uses it for production.

On the other hand, we put ToolHive, SGLang, Dragonfly, MLflow, and Langfuse among the tools to watch. ToolHive, which runs and manages MCP (Model Context Protocol) servers, is still before 1.0 and had 17 releases with breaking changes in 2026 alone. The inference engine SGLang has a public adoption case from LinkedIn and many contributors, but KAITO (Kubernetes AI Toolchain Operator) on AKS and OpenShift AI do not support it yet. Dragonfly, which distributes model files between nodes, gets 70 to 80% of its commits in the last 90 days from one person, and about 48% of the last 90 days of commits to the experiment tracking tool MLflow come from Databricks. And for the LLM observability tool Langfuse, the scope covered by its enterprise license has widened several times since ClickHouse acquired it in January 2026.

## How the structure was decided

We compared three options for the structure: condensing the 11 layers from the research into groups by function, putting inference infrastructure in the bottom half and agents in the top half, and placing those two halves side by side. We chose the second, so that, as in the Kubernetes chapter, connections start at the top and things get closer to infrastructure as you go down.

We also renamed the two halves. The top half was first called "Agent Applications", but the tools in it actually make up the foundation for running and connecting agents, and none of them are applications. The name also read like a category of agent frameworks. In the end we renamed the top half "Agentic AI Platform" and named the bottom half "AI Inference Infrastructure".

Anything already in the Kubernetes chapter is not drawn again in the AI chapter. In the draft we considered drawing the same box in both chapters, but we decided to draw actual components such as the Sandbox Runtime only in the Kubernetes chapter and to treat AI workloads as using them. Drawing the same tool twice would also mean always keeping its marking (selected or tool to watch) the same in both places. So when an AI workload uses a Kubernetes chapter component as is, we drew a dashed box that points to the Kubernetes chapter cell, and when it extends a Kubernetes chapter component, the way Inference Extension adds features to a Gateway API implementation, we drew a dash-dot box.

## Cells in the Agentic AI Platform

For the Agent Protocols cell, we started by looking at 31 agent-related protocols. Of these, 14 fell within the scope of this cell, and only MCP and A2A (Agent2Agent) had implementations that run on Kubernetes. So we put both in one cell, but we marked A2A Promising, because versions 0.3 and 1.0 are still both in use and we had trouble finding Kubernetes production case studies that companies have disclosed themselves.

I have also written about MCP and A2A. MCP went through a big change with the July 28, 2026 revision, which removed sessions. What changed and what you need to decide is in [my Yozm IT article on the MCP spec](https://yozm.wishket.com/magazine/detail/3893/) (in Korean), and how to actually move a server to the new spec is in [Port an MCP server to the stateless spec on Kubernetes](/en/blog/mcp-stateless-migration/). Whether attaching an MCP server to a Kubernetes operations agent actually improves the results is in [Does an MCP server make a Kubernetes operations agent better?](/en/blog/mcp-server-benchmark/), and when A2A is worth using is in [What changes when you connect agents over A2A?](/en/blog/a2a-when-to-use/).

The Retrieval and Memory cell has pgvector, which the managed PostgreSQL services of AWS, Azure, and Google Cloud all support, and Milvus, a dedicated vector database with a free official operator. We thought it was still too early to judge which product should be the baseline for AI workloads, so we marked both as tools to watch. We did not make a separate cell for agent memory, because since 2025 some open source servers built only for agent memory have had their community editions discontinued or deprecated.

## Two battlegrounds

In two cells the candidates keep multiplying, enough that they deserve to be called battlegrounds.

**The first is AI and Agent Gateway.** For gateways that handle model calls and tool calls in one place, Kubernetes has no standard API yet, and each managed Kubernetes service provides this function with a different product. So we put four tools of different kinds on the poster and marked all four Promising: agentgateway, Agent Router, LiteLLM, and NeMo Guardrails. NeMo Guardrails is a guardrail library and not a gateway, so on the poster it has a small "Guardrails" label above its name. There are more candidates beyond these four, such as Bifrost, Higress, and Kuadrant, so we drew the cell large.

This year I tested agentgateway and Agent Router myself and wrote up the results. Why agentic AI needs a gateway and what role it plays is covered in [What does a gateway mean in the world of agentic AI?](/en/blog/agentic-ai-gateway/), a condensed English version of my Yozm IT article. What agentgateway can block and record when you put it in front of MCP servers is in [What changes when you put a gateway in front of MCP?](/en/blog/agentgateway-mcp-enforcement/), and what changes, and at what cost, when you group MCP servers behind Agent Router is in [What changes when you put Agent Router in front of your MCP servers?](/en/blog/agent-router-mcp-gateway/). Both posts include measurement results. If you are interested, they are worth reading together.

**The second is Agent Execution Environment.** Almost every vendor is interested in running agent-generated code and commands in isolation, so new tools such as OpenSandbox and OpenShell keep appearing. There are many tools and they do different things, so we split this cell into layers that show how they relate: Code Execution Sandbox and Behavior Restriction on top, Agent Sandbox, which manages the lifecycle of sandboxes, below them, and the Kubernetes chapter's Sandbox Runtime at the bottom.

Of these, we selected Agent Sandbox. It reached 1.0.0 in August 2026, GKE offers it as a generally available feature under the name GKE Agent Sandbox, and OpenSandbox and OpenShell also use its Sandbox API. OpenSandbox, on the other hand, has its CRD (Custom Resource Definition) at v1alpha1 and made breaking changes in 1.1 and again in 1.2, and OpenShell is at 0.x with about 64% of its commits coming from NVIDIA, so we marked both Promising. OpenShell in particular always enforces a Landlock-based default protection setting, and two external measurements show that because of this it cannot start on the gVisor runtime from the Kubernetes chapter. OpenShell is drawn above the Sandbox Runtime on the poster, so it may look as if it works on any runtime, but if you plan to use it with gVisor, check this first.

Agent Substrate runs many agents on a few pods by saving idle agents as snapshots and releasing their resources. We selected it because it has been generally available on GKE Standard 1.37 and later since November 9, 2026. However, Agent Substrate runs gVisor or Kata Containers guests directly inside its worker pods without going through the cluster's RuntimeClass, so on the poster it is drawn as a separate cell that is not connected to the Sandbox Runtime layer.

The Agent Substrate cell was named "Session Hosting" during the research, but that term does not appear in the Agent Substrate project's documentation, so we decided to rename it. We also considered "Runtime for Sandboxed Agents", but OpenSandbox and OpenShell in the neighboring cell also use the word sandbox, and the name would be hard to tell apart from the Sandbox Runtime layer below. So we added density, which is what sets it apart from the other cells, and named it "High-Density Agent Runtime".

## Cells in the AI Inference Infrastructure

In the lower AI Inference Infrastructure band, managed Kubernetes support and production case studies have already built up to some degree, so it has more selected tools than the upper band. The Inference Routing cell consists of a box that extends the Kubernetes chapter's Gateway API implementation with GAIE (Gateway API Inference Extension), and llm-d Router behind it. vLLM Semantic Router, which picks a model based on the content of a request, is at 0.4.0, so we marked it Promising and will decide next year whether to select it. The vLLM project also has vLLM Router, built as a fork of SGLang Model Gateway, but it is a standalone router that does not use GAIE, so we left it off the poster.

The Inference Serving cell has KServe and llm-d. LeaderWorkerSet, which both tools use to run models that span multiple nodes, is not drawn as a cell, but it is becoming the de facto standard, so the README calls it out separately.

The Training and MLOps cell is the MLOps cell moved over from the Kubernetes chapter, where it sat through the 2026 edition. Instead of drawing Kubeflow as one block, we drew Kubeflow Trainer and Kubeflow Pipelines separately and placed KubeRay with them. MLflow, which is widely used for experiment tracking, is a tool to watch because of the commit concentration mentioned above and because its integration with Kubeflow is still experimental. The Model Storage and Loading cell has Model Streamer, which loads weights from object storage onto GPUs quickly. It was renamed from Run:ai Model Streamer in September 2026, so we used its current name. ModelPack, which packages models as OCI (Open Container Initiative) artifacts, has no official release, and Dragonfly's commits are concentrated in one person, so both carry the same tag as MLflow.

## What we left off the poster

The draft had a cell for operations agents, meaning agents that receive an incident alert, check metrics and logs, and suggest the cause and a fix. But in the case studies three companies presented at KubeCon North America 2026, teams more often built and ran their own MCP servers and tools than adopted a finished product. So we dropped the cell and wrote about operations agents in the MCP Server Operations section of the README, along with candidates such as HolmesGPT and K8sGPT.

At first we saw kagent as an operations agent candidate too, but from 1.0 it became an agent framework that runs agents on Agent Substrate, so it was hard to treat it as an operations agent. It did not fit the Agent Execution Environment cell either: that cell shows, layer by layer, the tools that create and run sandboxes, and kagent is a framework that uses those tools. So kagent is not on this year's poster.

Operations agents did not get a cell, but this year I measured how well they handle Kubernetes incidents. The comparison of 9 models run in Claude Code, Gemini CLI, and Codex CLI on the same 10 incident scenarios is in [an article I wrote for Yozm IT](https://yozm.wishket.com/magazine/detail/3817/) (in Korean) and in [How well do Claude / Gemini / Codex CLI agents handle Kubernetes incidents?](/en/blog/aiops-agent-benchmark/). The comparison of open-weight models with commercial models is in [Can you hand Kubernetes operations to an open-weight model?](/en/blog/aiops-open-weight-benchmark/), and I also presented it at the same KubeCon (see the [talk video](https://youtu.be/0OCPyTOcsl0)).

For the MCP Server Operations cell we also looked at MCP Lifecycle Operator, which Kubernetes SIG (Special Interest Group) Apps is developing. It is the only candidate that declares MCP servers through a Kubernetes API group (`mcp.x-k8s.io`), so we are keeping an eye on whether it could become the standard API on the Kubernetes side. But it is at an early stage with release v0.4.0, and both its development and the products that ship it are concentrated at Red Hat, so we left it off the poster.

For Retrieval and Memory we looked at several products besides pgvector and Milvus. Qdrant is a dedicated vector database chosen by 8.2% of the respondents in the Stack Overflow 2025 Developer Survey who said they use agent memory or data management tools. However, the free offering is only a Helm chart, and the operator that automates operations on Kubernetes is available only in the commercial product, so it was hard to fit into a standard architecture that assumes you build the cluster yourself. Chroma is often embedded in development environments, and we could not confirm a way to run it on Kubernetes. Redis was chosen most often in the same survey, at 42.9%, but we took it to be used more for caching and semantic caching than for vector search, and judged that the case for selecting it as this cell's vector database is still weak. Weaviate's core is under the BSD-3-Clause license, but operational features such as deduplicating backups, automatic recovery, and namespaces are available only in the commercial version.

As mentioned earlier, agent memory has no separate cell. Mem0, a dedicated product, draws a lot of interest with more than 69,000 GitHub stars, but it removed the graph memory feature from its open source version and made it a feature of its commercial platform, and it does not provide a Helm chart for installing on Kubernetes.

Arize Phoenix was a candidate for the LLM and Agent Observability cell, but we excluded it because it uses the ELv2 (Elastic License 2.0) license, which prohibits other companies from offering it as a managed service, and its major version changed 10 times in the past year. On the training side, Katib handled the hyperparameter tuning that the 2026 Standard Architecture introduced as a Kubeflow feature, but Katib was deprecated in November 2026, so it is off this year's poster.

## Tools to check again next year

For the 2028 Standard Architecture, we plan to check again in particular whether Kubernetes gets a standard API for AI and agent gateways, how the many tools in the Agent Execution Environment cell consolidate, and how far the integration between MLflow and Kubeflow gets.

MCP, A2A, agentgateway, Agent Router, and OpenSandbox in the AI chapter are all projects hosted by the Agentic AI Foundation (AAIF). In November 2026 we started [Agentic AI Korea](https://agenticaikorea.org/en/), a community for studying and contributing to these projects together in Korean, and anyone interested is welcome to join.

If you have started running inference services or agents on Kubernetes, I hope this post helps you decide what to use first and what to watch.
