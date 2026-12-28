---
title: "Open Source Summit Japan 2026"
date: 2026-12-09
draft: false
event: "Open Source Summit Japan 2026"
city: "도쿄, 일본"
event_dates: "2026-12-07 ~ 12-09"
source_url: "https://www.linkedin.com/feed/update/urn:li:activity:7537370251324313600/"
summary: "여러 AI 에이전트가 AGENTS.md 1개를 함께 사용할 때의 이득, 손실 그리고 비용을 주제로 발표하고 일본어로 준비한 자료를 나누어 드렸으며 일본 클라우드 네이티브 커뮤니티의 쿠버스트로넛 모임에 참석했습니다."
ShowToc: false
cover:
    image: "/images/recaps/oss-summit-japan-2026/01-cover-my-talk.jpg"
    alt: "Main Hall에서 AGENTS.md를 주제로 발표하는 모습"
    caption: "Main Hall에서 진행한 AGENTS.md 발표"
    hidden: false
images:
    - /images/recaps/oss-summit-japan-2026/01-cover-my-talk.jpg
---

12월 7일부터 9일까지 도쿄 도라노몬 힐스 포럼(Toranomon Hills Forum)에서 열린 Open Source Summit
Japan 2026에 다녀왔습니다. 이번에는 리눅스 재단의 트래블 펀딩 지원을 받아 발표자로 참석했고 같은
장소에서 Automotive Linux Summit과 Embedded Linux Conference Asia가 함께 열려서 평소에는 접하기
어려운 자동차 분야의 발표까지 들을 수 있었습니다.

행사 전날 저녁에는 Cassandra Chin 님과 Stephen Chin 님을 만나 식사를 함께했습니다. 이분들은 월요일에
[Your PR Says the Tests Passed. Prove It.](https://ossjapan2026.sched.com/event/2YNSe)을
발표하셨는데, 풀 리퀘스트(PR, Pull Request)에 적힌 "테스트를 통과했다"는 말이 사실인지를 에이전트의 작업
기록으로 하나씩 확인하는 과정을 만화로 풀어서 보여 주셨습니다. 이때 소개하신
[Tracetoon](https://tracetoon.ai)은 Cassandra 님이 만든 오픈소스 프로젝트로, 이러한 작업 기록을
이용해서 무엇을 왜 바꿨고 실제로 무엇을 실행했는지를 PR에 설명할 때 사용할 수 있습니다.

![Tracetoon 발표](/images/recaps/oss-summit-japan-2026/02-tracetoon.jpg "Cassandra Chin 님과 Stephen Chin 님의 Tracetoon 발표")

월요일 오후에는 Diana Todea 님의
[Carbon as a First-Class Signal](https://ossjapan2026.sched.com/event/2YNOC)을 들었는데,
오픈텔레메트리(OpenTelemetry)로 지연 시간과 오류를 관찰하는 것처럼 탄소 배출량도 관찰하려면 어떤 속성을
표준으로 정해야 하는지를 다룬 발표였습니다. 발표가 끝난 뒤에는 같은 자리에 있던 Shu Muto, Sunyanan
Choochotkaew 그리고 Antonia von den Driesch 님과도 인사를 나누고 함께 사진을 찍었습니다.

![Diana Todea 님 발표 뒤 단체 사진](/images/recaps/oss-summit-japan-2026/03-diana-group.jpg "Diana Todea 님의 발표가 끝나고 찍은 단체 사진")

월요일 저녁에는 일본의 클라우드 네이티브 커뮤니티인 CNCJ(Cloud Native Community Japan)가 준비한
[Let's meet Kubestronaut](https://ocgroups.dev/cncf/group/bqd97by/event/bhka4hu) 모임에
참석했습니다. Nao Nishijima 님이 주최한 이 모임에서는 CNCF의 Jeffrey Sica 님이 새로
쿠버스트로넛(Kubestronaut)이 된 분들께 재킷을 전달해 주셨고 저도 준비해 간 CNCF 앰버서더(Ambassador)
패치를 일본에서 활동하는 앰버서더분들께 전해 드렸습니다. 이날 모임에서는 Nana Yamaguchi 님의 발표가 특히
인상 깊었는데, 평소에는 온프레미스 금융 시스템을 다루면서도 올해 5월에는 쿠버스트로넛이, 11월에는 골든
쿠버스트로넛(Golden Kubestronaut)이 되었다고 합니다.

![Nana Yamaguchi 님의 발표](/images/recaps/oss-summit-japan-2026/04-kubestronaut-meetup.jpg "골든 쿠버스트로넛이 되기까지의 과정을 나눈 Nana Yamaguchi 님의 발표")

화요일 오전에는 OSPO(Open Source Program Office, 조직의 오픈소스 활동을 담당하는 부서)를 주제로 한
[키노트 패널](https://ossjapan2026.sched.com/event/2aejd)을 들었습니다. Ana Jiménez Santamaría 님이
진행하신 이 패널에는 Yuichi Nakamura 님도 참여하셨는데, 직접 집필하신 책을
[KubeCon Japan 2026](/ko/archives/recaps/kubecon-japan-2026/)에서 선물해 주신 분이라 더욱 반가웠고
이야기도 매우 잘 들었습니다.

![OSPO 키노트 패널](/images/recaps/oss-summit-japan-2026/05-ospo-panel.jpg "OSPO를 주제로 한 키노트 패널")

오후에는 Hiroyuki Ishii 님과 Takashi Ninjouji 님의
[Automating SBOM Assessment in AGL](https://ossjapan2026.sched.com/event/2YNRI)을 들었습니다. 자동차용
리눅스인 AGL(Automotive Grade Linux)에서는 공급사마다 SBOM(Software Bill of Materials, 소프트웨어 구성
명세서)을 다르게 제출하는데, 이를 빌드 단계부터 자동으로 검증하는 파이프라인을 소개해 주셨고 자리가 거의
찰 정도로 많은 분이 오셨습니다.

![AGL SBOM 발표](/images/recaps/oss-summit-japan-2026/06-agl-sbom.jpg "AGL의 SBOM 자동 검증 발표")

화요일 저녁에는 후원사 전시장에서 참석자들이 교류하는 Tux Trek이 열렸습니다. 음식과 음료가 나오고 후원사
부스도 한곳에서 볼 수 있으니 다음에 참석하시는 분들은 들러 보시는 게 좋을 것 같습니다(저는 결국 혼자
셀카를 찍었습니다...).

수요일 키노트에서는 Greg Kroah-Hartman 님이
[Linux in the Land of LLMs](https://ossjapan2026.sched.com/event/2aekw)를 발표하셨습니다. 발표
자료에 따르면 올해 리눅스 커널에 반영된 변경은 40%, 버그 수정은 200% 그리고 보안 수정은 500% 늘어나서
메인테이너들이 부담을 크게 받고 있다고 합니다. Greg 님께는 밀크 캐러멜을 전해 드렸는데,
조금이라도 힘이 되셨기를 바랍니다.

![Greg Kroah-Hartman 님의 키노트](/images/recaps/oss-summit-japan-2026/07-greg-keynote.jpg "Greg Kroah-Hartman 님의 키노트")

같은 날 오후에는 Main Hall에서
[One .md File for Every AI Agent: Gains, Losses, and Costs](https://ossjapan2026.sched.com/event/2YNTQ)를
발표했습니다. AI 에이전트마다 읽는 지시 파일이 다르다 보니 같은 규칙을 여러 파일에 똑같이 작성하게 되는데, 제
발표에서는 이를 여러 에이전트가 함께 읽는 AGENTS.md 1개로 줄이면 어떤 이득과 손실이 있는지 그리고 비용은
얼마나 드는지를 직접 측정한 결과와 공개된 연구로 소개했습니다. 결론부터 말씀드리면 여러 에이전트의 규칙을
파일 1개로 관리할 수 있고 앤트로픽(Anthropic)의 코딩 에이전트인 Claude Code에서 CLAUDE.md를 AGENTS.md로
옮겨도 추가로 드는 토큰 비용은 없었습니다. 오히려 파일 2개를 함께 두면 한쪽이 경고 없이 무시될 수 있어서
AGENTS.md 1개만 유지하시는 게 좋을 것 같습니다. 이 내용을 담은
[슬라이드와 데모](https://github.com/sysnet4admin/talks/tree/main/OSSummit/2026-Japan) 그리고
[측정 결과](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration)는 저장소에
올려뒀고 [발표 영상](https://youtu.be/eMD46xdpy8s)은 리눅스 재단 YouTube 채널에서 보실 수 있습니다.

일본에서 하는 발표라서
[MCPA(Model Context Protocol Associate) 용어 치트시트](https://github.com/sysnet4admin/lf-certifications/blob/main/mcpa/cheatsheet/mcpa-cheatsheet-ja.pdf)와
[2027년 쿠버네티스와 AI 표준 아키텍처](https://github.com/sysnet4admin/_Book_k8sInfra/tree/main/docs/k8s-stnd-arch/2027)의
일본어판을 각각 100장씩 출력해서 좌석에 놓아두었습니다. 발표에는 40~50명 정도가 와 주셨고 남은 자료는 Ana
님이 다음 날 도쿄에서 열린 [PyTorch Day Japan 2026](https://pytorch.org/event/pytorch-day-japan-2026/)과
에이전틱 AI 재단(AAIF, Agentic AI Foundation) 1주년 행사에서 나누어 주셨습니다.

![발표 중 자료를 소개하는 모습](/images/recaps/oss-summit-japan-2026/08-handouts.jpg "일본어로 준비한 자료를 소개하는 모습")

발표와 별개로 지난 [KubeCon NA 2026](/ko/archives/recaps/kubecon-na-2026/)에서 이야기를 거의 나누지 못했던
Yoshiyuki Tabata 님과는 이번에 키클록(Keycloak)을 주제로 이야기할 수 있었고 내년 KubeCon Europe에서 다시
만나기로 했습니다.

선물도 여러 개 받았습니다. Divya Mohan 님께 받은 인도 과자 소안 파프디(Soan Papdi), Stephen 님께 받은
&OIMO TOKYO 과자, Ana 님께 받은 초콜릿, Cassandra 님께 받은 샌프란시스코 초콜릿 그리고 발표자에게 주는 코르크
컵받침까지 가방에 챙겼습니다.

![받은 선물들](/images/recaps/oss-summit-japan-2026/09-gifts.jpg "이번 행사에서 받은 선물들")

행사 기간에 사진을 찍어 주신 Yeonguk Choo 님과 Johannes Ott 님 그리고 이야기를 나누어 주신 모든 분께
감사드립니다. 마지막으로 다음 발표 소식을 전해 드리면 내년 3월 바르셀로나에서 열리는 KubeCon +
CloudNativeCon Europe 2027에서 CNI(Container Network Interface)마다 CPU와 메모리를 얼마나 사용하는지
측정한 결과로 찾아뵙겠습니다.

![Ana Jiménez Santamaría 님과 함께](/images/recaps/oss-summit-japan-2026/10-with-ana.jpg "행사 다음 날 Ana Jiménez Santamaría 님과 함께")
