---
title: "Does an AI gateway hold up when it runs for days?"
date: 2026-12-23T13:06:24+09:00
draft: false
tags: ["mcp", "agentgateway", "agent-router", "gateway", "soak-test", "benchmark", "kubernetes"]
categories: ["Kubernetes"]
description: "I put agentgateway and Agent Router in front of the same MCP server and sent both the same load for three days. Gateway memory and latency barely changed, but the MCP server behind them reached its memory limit and restarted 13 times."
summary: "A short load test cannot show memory use or latency after a few days, so I sent MCP tool calls to two AI gateways for three days. The gateways barely changed. The MCP server behind them restarted 13 times, because an SDK defect combined with a gateway setting pushed its memory to the limit. Whether sessions opened before a restart recovered depended on the gateway and its settings."
og_words: "What happens to an AI gateway\n[[after 3 days of load?]]"
ShowToc: true
TocOpen: true
cover:
    image: "/images/og/mcp-gateway-soak.jpg"
    alt: "Does an AI gateway hold up when it runs for days?"
    hidden: true
---

## Is a short load test enough?

How long do you run a load test before you adopt an AI gateway? I suspect many people send requests for a few minutes, or a few tens of minutes at most, look at latency and errors, and move on. But an AI gateway runs continuously between agents, models, and MCP (Model Context Protocol) servers, and a short load test cannot tell you whether its memory grows or its latency rises a few days later.

So I put agentgateway and Agent Router, two AI gateways that are both Agentic AI Foundation (AAIF) projects, in front of the same MCP server and sent them the same load for days. This is called a **soak test**. AI gateways also handle LLM calls, but this time I measured only the **MCP gateway** function, which handles MCP tool calls.

The result first: {{< hl >}}**gateway memory and latency over three days**{{< /hl >}} barely changed, while the MCP server behind the gateways reached its memory limit and restarted 13 times. Whether sessions opened before a restart recovered depended on the gateway and its settings.

I had planned two weeks. After three days the network between the host and the VMs went down, so I have data for three days only. I did not find out why it went down. The three days were enough to answer the original question, so I did not start over. I checked the questions that came up along the way with five shorter measurements: two latency comparisons, recovery after a restart, a count of backend requests, and an SDK session test.

I did not measure this to rank the gateways. Both projects change quickly, so please read the numbers as values for the versions and settings I used. All the numbers and the steps to reproduce them are in the [README on GitHub](https://github.com/sysnet4admin/Research/blob/main/agentic-ai/mcp-gateway-soak-benchmark/README.md).

{{< note title="[Note] Terms used in this post" >}}
- **Session**: a group of related requests that a client starts with an `initialize` request. If the server returns a session ID, the client sends that ID with every later request and closes the session with `DELETE` when it is done. The server can also end a session first.
- **Specification version**: MCP names its specification versions by date. The load in this post came from a client that speaks 2025-06-18, which uses sessions. The 2026-07-28 specification is a stateless protocol that removed them.
- **Backend**: the MCP server behind the gateway that actually handles the tool calls.
{{< /note >}}

## What I measured and how

I ran everything on a Kubernetes 1.37.0 cluster made of three VirtualBox VMs on one MacBook Pro. I installed agentgateway v1.8.1 and Agent Router v1.3.0 there and connected both to a server built with the Python MCP SDK (`mcp` 2.0.0), with a memory limit of 512 MiB. The load kept four sessions open and called one addition tool 20 times per second. Separately, it opened a new session every two seconds, called the tool once, and closed the session. During the three days, three paths (direct calls, agentgateway, and Agent Router) took turns receiving load in slots of 10 minutes. Each gateway was therefore under load for about 24 hours and received about 1.6 million requests.

Two conditions are worth knowing before the results.

First, agentgateway ran the three-day load with `sessionRouting: Stateless` (**Stateless mode** below), which is not its default. I reused a route that I had made for a 2026-07-28 server when I measured the [MCP stateless migration](/en/blog/mcp-stateless-migration/). The client in this load speaks 2025-06-18, so it was not the right setting here. I measured the default, Stateful mode, separately, and findings 2 to 4 cover how the setting changes the results.

Second, I gave the direct path the wrong address during the three-day load, and it went to a different MCP server in the same cluster. For that reason I did not use the three-day data to calculate how much latency the gateways add. I measured that again on December 22.

## Memory over three days at a glance

This is the memory I recorded over the three days.

![Gateway and backend memory during three days of load](/images/mcp-soak-memory-en.svg "Gateway and backend memory during three days of load")

The memory of the gateway containers stayed at the same level for all three days. The memory of the backend, the MCP server, kept climbing to its 512 MiB limit and starting over after a restart. The findings below look at where that difference came from.

## Finding 1. Gateway memory and latency barely changed over three days

The agentgateway container and the two Agent Router containers (Envoy and extproc) all grew by less than 0.2 MiB per day, and none of them restarted. extproc is the container that handles MCP requests next to Envoy. It grew to about 60 MiB under load and went back to 50 MiB when idle, and that range also stayed about the same for three days. For latency, I left out the slots in which the backend was close to its memory limit or restarted. In the remaining slots, the daily median changed by at most 0.11 ms for p50 and at most 0.7 ms for p99.

The agentgateway values are for Stateless mode. I did not run a multi-day load on the default, Stateful mode. All I checked there is that memory went from 57 MiB to 58 MiB when 9,000 sessions were opened and closed in 15 minutes. Also, the connections between the gateways and the backend were made again each time the backend restarted, so this measurement may have missed memory that grows slowly on long-lived connections.

## Finding 2. The MCP server reached its memory limit and restarted about every 5.5 hours

The MCP server restarted 13 times in three days. I did not record the termination reason. Memory just before each restart was 511 to 512 MiB, the same as the limit, so I concluded that it had reached the limit.

The effect was not limited to the moment of the restart. After memory passed 480 MiB, it took 42 to 82 minutes to restart, and during that time responses sometimes became slow or returned HTTP 500. Out of 147 slots of 10 minutes per path, 23 were affected on agentgateway (one of them is the network loss on the last day) and 20 on Agent Router. I counted a slot as affected if it had errors, if a new session could not be opened, if at least 1% of the requests could not be sent, or if no result was recorded. In some slots the p50 rose to about 10 seconds on the agentgateway path and to as much as 22 seconds on the Agent Router path.

Memory reached the limit because of a known defect in the Python MCP SDK ([CVE-2026-59951](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-84m7-p3x7-pcfv)). `mcp` 2.0.0 does not remove a session from its registry after the session is closed with `DELETE`. To confirm this, I opened and closed 5,000 sessions on the MCP server without a gateway. All 5,000 remained with 2.0.0, and none remained with 2.2.0, which has the fix.

agentgateway's Stateless mode made memory grow faster, because it opens and closes a backend session for every tool call. When I measured each path again on December 22, the memory of the same MCP server grew by 0 to 2 MiB in 10 minutes with direct calls and Agent Router, by 1 MiB with the agentgateway default, and by 42 to 45 MiB with Stateless mode.

## Finding 3. Whether sessions opened before a restart recovered depended on the gateway and its settings

What happens to sessions that were already open when the MCP server restarts? In the 2025-06-18 specification, the server answers a request for an ended session with HTTP 404, and a client that receives 404 opens a new session. I implemented this behavior in the load generator and put four paths under load at the same time. Then I caused an **out-of-memory restart** eight times and a **pod replacement** eight times, and watched each one for about 50 seconds. The pod keeps its address after an out-of-memory restart, and gets a new one after a pod replacement (`kubectl delete pod`).

| Path | Out-of-memory restart | Pod replacement |
|---|---|---|
| Direct calls | recovered 8 of 8 times (5.0 s) | recovered 8 of 8 times (7.5 s) |
| agentgateway v1.8.1 (Stateful, default) | recovered 8 of 8 times (4.4 s) | did not recover, 0 of 8 (500) |
| agentgateway v1.9.0 (Stateful, default) | recovered 8 of 8 times (3.9 s) | recovered 8 of 8 times (4.8 s) |
| agentgateway v1.8.1 (Stateless) | recovered 8 of 8 times (3.9 s) | recovered 8 of 8 times (4.3 s) |
| Agent Router | did not recover, 0 of 8 (500) | did not recover, 0 of 8 (500) |

The time in parentheses is the median from the restart command to the first success after the last failure. Each path waits for connections in its own way, so these times do not compare recovery speed. agentgateway v1.9.0 came out on December 30, after I published this post, so I measured it in the same way on December 31 and added its row. In every case that did not recover, the gateway returned 500 instead of 404. Sessions opened after the server was ready again succeeded on all four paths within 11 seconds of the restart, with v1.9.0 as well. In other words, where the gateway returned 500, sessions opened before the restart kept failing for the roughly 50 seconds I watched, even though the MCP server was running again.

![What a client does after 404 and after 500](/images/mcp-soak-recovery-en.svg "What a client does after 404 and after 500 for an ended session")

Sessions opened while the MCP server was down could fail in another way. Agent Router had two backends in this setup, and a session opened while one of them was down got 403 when it called a tool of the server that had been down.

## Finding 4. agentgateway's Stateless mode is not the stateless protocol of the 2026-07-28 specification

The names make them easy to confuse, but agentgateway's Stateless mode does not switch on the stateless protocol of the 2026-07-28 specification. What the mode changes is how the gateway handles backend sessions. Stateful mode maps the client's session to a backend session, and Stateless mode opens a new backend session for each call. I ran only the agentgateway binary and an MCP server on one machine and counted the requests the backend received for each tool call.

| Client specification | agentgateway mode | Backend session ID | Backend requests per tool call |
|---|---|---|---|
| 2025-06-18 | Stateful (default) | issued | 1 |
| 2025-06-18 | Stateless | issued | 4 |
| 2025-06-18 | Stateless | not issued | 3 |
| 2026-07-28 | Stateful (default) | issued | 1 |
| 2026-07-28 | Stateless | issued | 1 |

The four requests are `initialize`, `notifications/initialized`, `tools/call`, and `DELETE`. There are more of them because servers of the earlier specification need a session. Stateless mode does not keep the client's session, so it opens and closes a backend session for each call, and the source code shows that this is by design. Clients that speak 2026-07-28 were handled without a session in either mode.

![Requests the backend receives for one tool call](/images/mcp-soak-stateless-en.svg "Requests the backend receives for one tool call (2025-06-18 client)")

To make this easier to see in the documentation, I opened a [PR](https://github.com/agentgateway/website/pull/1860) in the agentgateway website repository that adds a note saying `sessionRouting` is separate from the 2026-07-28 protocol. It has since been merged, and the note is now in the documentation.

## Finding 5. With default settings, agentgateway added about 1 ms and Agent Router about 18 to 20 ms

To measure the latency the gateways add, I connected every path to the same MCP server and sent 20 requests per second. I did this twice on December 22, during the day (comparison 1) and at night (comparison 2). The agentgateway default, Stateful mode, is only in comparison 2. The figure and the table show the median of three 10-minute runs per path in each comparison.

![Tool call latency by path in comparison 2](/images/mcp-soak-latency-en.svg "Tool call latency by path (comparison 2)")

| Path | Comparison 1 p50 | Difference from direct | Comparison 2 p50 | Difference from direct |
|---|---|---|---|---|
| Direct calls | 1.85 ms | | 3.46 ms | |
| agentgateway (Stateful, default) | | | 4.43 ms | +1.0 ms |
| agentgateway (Stateless) | 3.73 ms | +1.9 ms | 6.05 ms | +2.6 ms |
| Agent Router (default) | 21.58 ms | +19.7 ms | 21.13 ms | +17.7 ms |

Even the direct path differed by 1.6 ms between the two comparisons. The MCP server pod ran on the same node as the gateways in comparison 1 and on another node in comparison 2, but I did not check whether that is the cause. Because the values moved between measurements, I would read the latency Agent Router adds as a range of about 18 to 20 ms.

This difference alone does not show which gateway is better, because the size of the latency can depend heavily on settings. Agent Router decrypts the session ID on every request, and it derives the key with PBKDF2 (Password-Based Key Derivation Function 2), repeating the calculation 100,000 times. The repetition slows down an attacker who tries likely values of an easily guessed seed, the string the key is made from. In [my earlier post on Agent Router](/en/blog/agent-router-mcp-gateway/) (v1.1.0), lowering only this iteration count to 1,000 reduced the p50 from 21.0 ms to 1.55 ms, measured with one request at a time. For v1.3.0, the version in this post, I measured only the default and did not repeat the test with a lower count.

## Why did this happen?

The backend's memory grew because the SDK defect and the gateway setting came together. As finding 2 showed, closed sessions stay in memory, so memory grows with the number of sessions. The client in this load opens about one new session every two seconds. In Stateless mode, each of the 20 tool calls per second also opens and closes its own backend session, so far more sessions are created and the limit comes sooner. The interval of about 5.5 hours also comes from three paths taking turns. If all the load went through Stateless mode without a break, the interval could be shorter.

Clients that received 500 did not recover because the specification tells them to open a new session after a 404 and says nothing about what to do after a 500. The 404 rule is the same in the 2025-03-26, 2025-06-18, and 2025-11-25 specifications. When a gateway in the middle returns 500, a client that follows the specification cannot tell that the session has ended, so it keeps sending requests on the same session.

The two gateways return 500 for different reasons. The agentgateway default ties a session to the address of the pod it first connected to, and v1.8.1 returns 500 when that address is gone. That is why it recovered after an out-of-memory restart, where the address stays the same, and did not recover after a pod replacement, where it changes. v1.9.0 returns 404 instead ([#4710](https://github.com/agentgateway/agentgateway/pull/4710)), and when I measured again, all eight pod replacements recovered. Stateless mode keeps no backend session, so an ended session does not affect it, and it recovered after both kinds of restart. The behavior that made memory grow quickly in finding 2 helped recovery here.

Agent Router puts the 404 from the MCP server into the body of a 500 response. To see whether changing this would let sessions recover, I modified the latest development version to pass the 404 through and tried three restarts locally. Before the change, sessions recovered in none of the three. After the change, they recovered in all three. On December 23 I opened an [issue](https://github.com/theagentrouter/agent-router/issues/3335) with this result, asking whether I can send a PR.

## What to do when you run an MCP gateway

These are six things I would do based on the results.

**1. Check that your Python MCP SDK is a version with the fix.**

If you run a Streamable HTTP server with the default setting, which keeps sessions, versions 1.8.0 to 1.29.1 and 2.0.0 to 2.1.1 are affected by this defect. It is fixed in 1.30.0 and 2.2.0, so upgrade to a fixed version.

**2. Watch the backend's memory and restart count too.**

If I had watched only the memory and restart count of the gateways, it would have been hard to notice that the backend restarted 13 times.

**3. Check that agentgateway's `sessionRouting` is set the way you intend.**

You do not need to switch to Stateless mode to accept 2026-07-28 clients. With the default, one call is already one backend request. For 2025-06-18 clients, Stateless mode recovers after a pod is replaced, but one call becomes three or four backend requests, so watch the number of backend sessions as well.

**4. Check whether your client opens a new session after 404 and after 500.**

Some real MCP clients do not open a new session even after a 404. The specification does not cover 500, so clients may differ. As finding 3 showed, Agent Router can also return 403. Since 403 is also used to refuse permission, limit the number of retries if you make the client open a new session after a 403.

**5. If you use the agentgateway default, check that you run v1.9.0 or later.**

With v1.8.1, when I deleted a pod to replace it, requests on sessions opened before the replacement failed with 500 for the roughly 50 seconds I watched. With v1.9.0, all eight replacements recovered. A client that does not open a new session after a 404 still did not recover with v1.9.0, so check item 4 as well. I did not measure a rolling update, which prepares the new pod first, or the latency and memory of v1.9.0.

**6. Check the seed before you lower Agent Router's iteration count.**

If you leave an easily guessed seed in place and lower only the iteration count, the protection of the session ID gets weaker too. Replace the seed with a secure random value first, and then lower the count.

## Limits of these numbers

These values come from a VM cluster on one Mac, at 20 requests per second with one addition tool. They do not cover maximum throughput or large responses. I tested recovery only with an MCP server that has one replica. I also could not check for memory that grows slowly over a period longer than three days.

I recommend not calculating differences between values from separate measurements. The p50 of agentgateway in Stateless mode was about 7.5 ms in the three-day load, higher than both of its values in the finding 5 table, even though the mode was the same.

## Closing

While I ran the gateways for three days and sent them MCP tool calls, I found no growth in gateway memory or latency in the periods when the MCP server behind them was healthy. The trouble came when the MCP server reached its memory limit and restarted. Whether sessions opened before the restart recovered depended on how the gateway handles backend sessions and what it returns for a session that has ended.

A load test of a few tens of minutes would probably have missed a restart that comes about every 5.5 hours. When you load test a gateway, I recommend also checking the backend's memory and restart count, and whether your client opens a new session.

Detailed numbers and the scripts to reproduce the measurements are in the [README on GitHub](https://github.com/sysnet4admin/Research/blob/main/agentic-ai/mcp-gateway-soak-benchmark/README.md).
