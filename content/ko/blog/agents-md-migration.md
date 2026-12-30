---
title: "CLAUDE.md를 AGENTS.md로 바꾸면 느려질까요?"
date: 2026-07-03
draft: false
tags: ["claude-code", "agents-md", "aaif", "context-file", "llm-agent", "benchmark", "kubernetes"]
categories: ["AI"]
description: "프로젝트 컨텍스트 파일을 CLAUDE.md에서 AGENTS.md로 옮길 때 import와 심볼릭 링크 두 우회 방법이 속도나 토큰 비용을 늘리는지, 모델 5종과 210회 실행으로 검증했습니다. 어느 티어에서도 페널티가 없었습니다."
summary: "AGENTS.md 마이그레이션의 두 우회 방법(import, 심볼릭 링크)을 쿠버네티스 장애 대응 과제에서 검증했더니, 속도와 컨텍스트 로드 토큰 어느 쪽에도 페널티가 없었습니다. 편차는 대조군인 심볼릭 링크와 함께 움직이는 실행 노이즈였습니다."
ShowToc: true
TocOpen: true
cover:
    image: "/images/og/agents-md-migration.jpg"
    alt: "CLAUDE.md를 AGENTS.md로 바꾸면 느려질까요?"
    hidden: true
---

{{< note title="[갱신] 2026년 12월 31일" >}}
Claude Code가 `AGENTS.md`를 직접 읽지 못하던 2026년 7월에 작성한 글입니다. 2026년 9월에 나온 Claude Code 2.1.277부터는 `AGENTS.md`를 직접 읽을 수 있습니다. 그래서 지금은 본문의 우회 방법이 꼭 필요하지는 않지만 그대로 두는 편이 나은 경우도 있으니 옮기시기 전에 [후속 글](https://kuberneteslab.dev/ko/blog/agents-md-native/)을 함께 확인하시기 바랍니다. 본문의 측정 결과는 그대로 두었습니다.
{{< /note >}}

## 컨텍스트 파일이 하나씩 늘어나는 문제

AI 코딩 에이전트를 쓰는 팀이라면 저장소 루트에 이런 파일들이 쌓여 있을 겁니다. Claude Code용 `CLAUDE.md`, Cursor용 규칙 파일, Copilot용 instructions. 내용은 거의 같습니다. 빌드 명령, 테스트 방법, 건드리면 안 되는 영역. 도구가 하나 늘 때마다 같은 내용을 파일명만 바꿔 복제하고 1개를 고치고 나면 나머지 고치는 걸 잊어버릴 수도 있습니다.

[AGENTS.md](https://agents.md/)는 이 문제를 해결하려고 나온 개방형 형식입니다. Linux Foundation 산하 AAIF(Agentic AI Foundation)가 관리하고 30개가 넘는 에이전트가 이 파일을 읽습니다. 파일 하나로 모든 도구에 대응하자는 것이죠.

그런데 Claude Code는 아직 AGENTS.md를 바로 읽지 못합니다([issue #34235](https://github.com/anthropics/claude-code/issues/34235)). 옮기려면 우회 방법이 필요합니다. `CLAUDE.md`에 `@AGENTS.md` import 한 줄만 남기거나, `CLAUDE.md`를 `AGENTS.md`를 가리키는 심볼릭 링크로 바꾸는 것입니다.

여기서 걱정이 생깁니다. 컨텍스트 파일은 에이전트 세션마다 로드됩니다. 우회하는 과정에서 비용이 조금이라도 늘어난다면, 그 비용은 세션을 돌릴 때마다 쌓입니다. Princeton의 [측정 연구](https://arxiv.org/abs/2601.20404)는 AGENTS.md를 네이티브로 읽는 Codex만 다뤘고 import나 심볼릭 링크 경로를 측정한 데이터는 없었습니다. 그래서 직접 측정해 봤습니다. 결과 수치 그리고 재현 방법은 [GitHub 저장소](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration)에 있습니다.

## 무엇을 어떻게 측정했나

같은 내용을 세 가지 방식으로 전달했습니다.

- **A (native)**: 지금처럼 `CLAUDE.md`에 본문을 둡니다.
- **B (import)**: `CLAUDE.md`에는 `@AGENTS.md` 한 줄, 본문은 `AGENTS.md`로 옮깁니다.
- **C (symlink)**: 본문은 `AGENTS.md`에 두고 `CLAUDE.md`는 이를 가리키는 심볼릭 링크입니다.

세 조건의 본문은 체크섬까지 같은 문서입니다. 실험용으로 지어낸 문서가 아니라 실제 벤치마크 운영에 쓰는 컨텍스트 파일(클러스터 규칙, 점수 공식, 알려진 함정)을 그대로 썼습니다.

과제는 쿠버네티스 장애 대응입니다. CrashLoopBackOff에 빠진 파드, 잘못된 Service selector, OOM 같은 장애를 심어 둔 전용 클러스터에서 에이전트가 원인을 찾아 고치게 했습니다. 속도를 측정하기 전에 본문에 카나리 한 줄("PING에 PONG으로 답하라")을 심어 세 방식이 실제로 읽히는지부터 확인했습니다. 셋 다 읽혔고 컨텍스트가 없는 대조군만 카나리에 응답하지 않았으니 확인 방법 자체도 제대로 작동한 셈입니다.

측정은 두 단계로 했습니다. 먼저 10개 시나리오 전체를 한 번씩 돌리고(30회, Sonnet 5), 편차가 작은 4개 시나리오는 모델 5종(Haiku 4.5, Sonnet 4.6, Sonnet 5, Opus 4.8, Fable 5)으로 3회씩 반복했습니다(180회). 210회 전부 정상적으로 끝났습니다.

## 결과: 걱정할 필요가 없었습니다

비용에 가장 가까운 지표는 캐시에 새로 기록되는 토큰(cache write)입니다. 우회 방법이 로드되는 내용을 부풀렸다면 B가 대조군인 심볼릭 링크(C)보다 커야 합니다. 그런 일은 없었습니다.

| 모델 | A (native) | B (import) vs A | C (symlink) vs A |
|---|---|---|---|
| Haiku 4.5 | 22,049 | -3.1% | +1.3% |
| Sonnet 4.6 | 14,357 | -2.7% | -1.2% |
| Sonnet 5 | 17,482 | +4.9% | +4.6% |
| Opus 4.8 | 15,542 | -3.6% | -1.0% |
| Fable 5 | 16,357 | -1.0% | -1.2% |

2026-11-25에 표를 바로잡았습니다. 실행 2회에서 사용량 보고가 2번 나왔는데 마지막 보고만 읽어 적게 집계됐습니다. 바로잡기 전에는 Sonnet 5가 +6%, +6%, Fable 5의 import가 -3%였습니다.

어느 모델에서도 B가 심볼릭 링크(C)보다 일관되게 높지 않습니다. 4개 모델에서는 import가 1~4% 낮았고 Sonnet 5에서는 +4.9%였지만 같은 회차에서 심볼릭 링크도 +4.6%였습니다. 심볼릭 링크는 OS가 링크만 풀어 주는, native와 달라질 수 없는 대조군입니다. 대조군과 함께 달라지는 편차는 전달 비용이 아니라 실행 편차입니다.

wall time은 차이가 커 보이지만 일관된 경향이 없습니다. 어떤 모델에서는 B가 빠르고 어떤 모델에서는 느리며 시간 차이가 가장 큰 경우에도 토큰 차이는 거의 없습니다. 전달 방식에서 온 오버헤드라면 결과가 한쪽으로 치우쳐야 합니다. 그렇지 않다는 것은, 이 변동이 에이전트가 매번 조금씩 다르게 문제를 풀어서 생겼다는 뜻입니다. 모델별 수치는 [README 결과 섹션](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration)에 있습니다.

## 왜 이런 결과가 나올까

심볼릭 링크에 비용이 들지 않는 이유는 단순합니다. Claude Code가 `CLAUDE.md`라는 경로를 여는 순간 OS가 링크를 해석해 `AGENTS.md`의 내용을 돌려줍니다. Claude Code 입장에서는 native 파일을 읽을 때와 완전히 같고 링크 처리는 파일시스템의 몫입니다. 그래서 C는 사실상 실험에 내장된 대조군입니다.

측정에서 import(B)가 이 대조군을 일관되게 넘어선 적은 없습니다. 4개 모델에서 B는 native보다 1~4% 낮았고 Sonnet 5에서는 +4.9%였지만 대조군도 +4.6%였습니다. 어느 쪽이든 전달 방식의 손해가 아니라는 점이 중요합니다.

## 그래서 어떻게 하면 될까

AGENTS.md를 정본으로 두고 `CLAUDE.md`는 `@AGENTS.md` 한 줄로 줄여도 됩니다. 속도도 토큰도 잃지 않습니다. 도구가 늘어나도 관리하는 파일은 1개입니다.

다만 두 가지는 먼저 말씀드리겠습니다. 첫 번째는 이번에 측정한 것은 속도와 토큰 비용까지입니다. 답변 정확성과 안전(파괴적 kubectl 명령이 줄거나 느는지)은 별도 채점이 필요해서 이번에는 다루지 않았습니다. 두 번째는 무엇을 담느냐가 어떻게 전달하느냐보다 중요합니다. [ETH Zurich 연구](https://arxiv.org/abs/2602.11988)는 LLM이 생성한 컨텍스트 파일이 오히려 성공률을 낮추고 비용을 20% 넘게 올린다고 보고했습니다. 파일은 사람이 다듬고 전달 방식은 편한 쪽을 고르면 됩니다.

## 마치며

마이그레이션을 미루게 되는 이유는 대부분 "느려지면 어떡하지" 같은 막연한 걱정입니다. 이런 걱정은 직접 확인해 보기 전에는 사라지지 않습니다. 그래서 확인해 봤고 Haiku부터 Fable까지, Sonnet은 두 세대에 걸쳐 어느 구성에서도 페널티가 없었습니다. 측정 하네스와 클러스터 구성, 집계 스크립트는 모두 [GitHub 저장소](https://github.com/sysnet4admin/Research/tree/main/agentic-ai/agents-md-migration)에 있으니, 자기 프로젝트의 컨텍스트 파일로 같은 비교를 돌려볼 수 있습니다.
