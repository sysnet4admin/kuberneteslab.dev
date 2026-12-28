---
title: "Open Source Summit Japan 2026"
date: 2026-12-09
draft: false
event: "Open Source Summit Japan 2026"
city: "Tokyo, Japan"
event_dates: "2026-12-07 ~ 12-09"
source_url: "https://www.linkedin.com/feed/update/urn:li:activity:7537370251324313600/"
summary: "A talk on the gains, losses, and costs of sharing one AGENTS.md across AI agents, handouts in Japanese for the audience, and an evening with the Kubestronauts of Cloud Native Community Japan."
ShowToc: false
cover:
    image: "/images/recaps/oss-summit-japan-2026/01-cover-my-talk.jpg"
    alt: "Speaking about AGENTS.md in the Main Hall"
    caption: "My AGENTS.md talk in the Main Hall"
    hidden: false
images:
    - /images/recaps/oss-summit-japan-2026/01-cover-my-talk.jpg
---

Open Source Summit Japan 2026 ran December 7-9 at Toranomon Hills Forum in Tokyo. I
attended as a speaker with travel funding from the Linux Foundation. Automotive Linux
Summit and Embedded Linux Conference Asia ran in the same venue, so I also got to hear
an automotive talk, a field I rarely come across.

The evening before the event I had dinner with Cassandra Chin and Stephen Chin. On
Monday they gave
[Your PR Says the Tests Passed. Prove It.](https://ossjapan2026.sched.com/event/2YNSe),
which took the words "tests passed" in a pull request and checked them against the
agent's session logs, all told as a comic. The talk introduced
[Tracetoon](https://tracetoon.ai), Cassandra's open source project. It uses those logs
to explain in the PR what changed, why, and what was actually run.

![Tracetoon talk](/images/recaps/oss-summit-japan-2026/02-tracetoon.jpg "Cassandra Chin and Stephen Chin presenting Tracetoon")

On Monday afternoon I went to Diana Todea's
[Carbon as a First-Class Signal](https://ossjapan2026.sched.com/event/2YNOC). It asked
which attributes need a standard before carbon emissions can be observed with
OpenTelemetry the way latency and errors are. Afterwards I met Shu Muto, Sunyanan
Choochotkaew, and Antonia von den Driesch, and we took a photo together.

![Group photo after Diana Todea's talk](/images/recaps/oss-summit-japan-2026/03-diana-group.jpg "Group photo after Diana Todea's talk")

That evening I joined
[Let's meet Kubestronaut](https://ocgroups.dev/cncf/group/bqd97by/event/bhka4hu), a
meetup by Cloud Native Community Japan (CNCJ) and hosted by Nao Nishijima. Jeffrey Sica
of the CNCF handed jackets to the new Kubestronauts, and I gave CNCF Ambassador patches
I had brought to ambassadors based in Japan. Nana Yamaguchi's talk left a big impression
on me. Alongside a day job on on-premises financial systems, Nana became a Kubestronaut in May
and a Golden Kubestronaut in November.

![Nana Yamaguchi's talk](/images/recaps/oss-summit-japan-2026/04-kubestronaut-meetup.jpg "Nana Yamaguchi on the road to Golden Kubestronaut")

Tuesday morning had a
[keynote panel on OSPOs](https://ossjapan2026.sched.com/event/2aejd) (Open Source Program
Offices), moderated by Ana Jiménez Santamaría. Yuichi Nakamura was one of the panelists.
Yuichi gave me a signed book at
[KubeCon Japan 2026](/en/archives/recaps/kubecon-japan-2026/), so it was good to meet
again, and I really enjoyed Yuichi's part of the panel.

![OSPO keynote panel](/images/recaps/oss-summit-japan-2026/05-ospo-panel.jpg "Keynote panel on OSPOs")

In the afternoon I heard
[Automating SBOM Assessment in AGL](https://ossjapan2026.sched.com/event/2YNRI) by
Hiroyuki Ishii and Takashi Ninjouji. In Automotive Grade Linux (AGL), each supplier
delivers its SBOM (Software Bill of Materials) differently, and their pipeline checks
them automatically from the build onwards. The room was almost full.

![AGL SBOM talk](/images/recaps/oss-summit-japan-2026/06-agl-sbom.jpg "Automated SBOM checks for AGL")

Tuesday evening was Tux Trek, a social hour in the sponsor hall. There is food and drink,
and all the sponsor booths are in one room, so I recommend it if you come next time (I
ended up taking a selfie alone...).

On Wednesday, Greg Kroah-Hartman gave the keynote
[Linux in the Land of LLMs](https://ossjapan2026.sched.com/event/2aekw). According to the
slides, the Linux kernel accepted 40% more changes this year, with 200% more bug fixes
and 500% more security fixes, and the maintainers are under stress. I gave Greg a milk
caramel and hope it helped a little.

![Greg Kroah-Hartman's keynote](/images/recaps/oss-summit-japan-2026/07-greg-keynote.jpg "Greg Kroah-Hartman's keynote")

That afternoon I gave my talk in the Main Hall,
[One .md File for Every AI Agent: Gains, Losses, and Costs](https://ossjapan2026.sched.com/event/2YNTQ).
Each AI agent reads its own instruction file, so teams end up keeping the same rules in
several files. I looked at what you gain, lose, and pay when you cut that down to one
AGENTS.md that many agents read, using my own measurements and published research. In
short, one file can hold the rules for several agents, and moving from CLAUDE.md to
AGENTS.md added no token cost in Claude Code. Keeping two different files is the riskier
choice, because one of them can be skipped without a warning. I recommend keeping a
single AGENTS.md. The
[slides and demos](https://github.com/sysnet4admin/talks/tree/main/OSSummit/2026-Japan)
and the
[measurements](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration)
are public, and the [recording](https://youtu.be/eMD46xdpy8s) is on the Linux Foundation's YouTube
channel.

Since the talk was in Japan, I printed two handouts in Japanese, 100 copies of each, and
left them on the seats: an
[MCPA (Model Context Protocol Associate) cheat sheet](https://github.com/sysnet4admin/lf-certifications/blob/main/mcpa/cheatsheet/mcpa-cheatsheet-ja.pdf)
and the
[2027 Kubernetes and AI Standard Architecture](https://github.com/sysnet4admin/_Book_k8sInfra/tree/main/docs/k8s-stnd-arch/2027).
About 40 to 50 people came. Ana took the remaining copies and shared them the next day in
Tokyo, at [PyTorch Day Japan 2026](https://pytorch.org/event/pytorch-day-japan-2026/) and
the first anniversary event of the AAIF (Agentic AI Foundation).

![Introducing the handouts](/images/recaps/oss-summit-japan-2026/08-handouts.jpg "Introducing the Japanese handouts during the talk")

I had barely talked with Yoshiyuki Tabata at
[KubeCon NA 2026](/en/archives/recaps/kubecon-na-2026/). This time we talked about
Keycloak, and we plan to meet again at KubeCon Europe next year.

I also received gifts: Soan Papdi, an Indian sweet, from Divya Mohan, &OIMO TOKYO sweets
from Stephen, chocolate from Ana, San Francisco chocolate from Cassandra, and the cork
coasters given to speakers.

![Gifts](/images/recaps/oss-summit-japan-2026/09-gifts.jpg "Gifts from this event")

Thanks to Yeonguk Choo and Johannes Ott for taking photos, and to everyone who stopped to
talk. My next talk is at KubeCon + CloudNativeCon Europe 2027 in Barcelona in March, where
I will share how much CPU and memory each CNI (Container Network Interface) uses.

![With Ana Jiménez Santamaría](/images/recaps/oss-summit-japan-2026/10-with-ana.jpg "With Ana Jiménez Santamaría, the day after the event")
