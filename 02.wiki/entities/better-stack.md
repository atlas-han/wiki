---
title: Better Stack
type: entity
category: org
tags: [observability, opentelemetry, logging, youtube, content, devtools]
aliases: [BetterStack, 베터 스택]
links:
  - https://betterstack.com
sources: [tech-bridge-better-stack-claude-code-agent-summary-cost, tech-bridge-better-stack-claude-sabotage-drama-timeout, tech-bridge-better-stack-three-claudes-f1-overtake-blender]
created: 2026-11-03
updated: 2026-12-31
---

# Better Stack

관측(observability) 플랫폼 회사이자, 이 위키에서는 [[tech-bridge|Tech Bridge]]가 자막을 입혀 재배포한 [[tech-bridge-better-stack-claude-code-agent-summary-cost]]의 **원 제작자**(설명란 근거)다.

## 위키에서 알려진 사실

- **설명란 귀속**: *"Better Stack이 두 차례 측정한 결과와 앤스로픽이 공개한 수치를 비교합니다."* info.json `tags`에는 없다.
- **발화 속 역할 — 측정 도구**: 화자가 [[claude-code|Claude Code]]의 OpenTelemetry export를 이곳으로 보내 요청을 용도별(query source)로 묶었다 — *"I turned on Claude Code's open telemetry export and sent it to Better Stack where every request comes through tagged with a query source saying what it was for."*(00:36~00:43) 그 결과가 agent summary 12% · 8%다 → [[hidden-harness-calls]].
- 자사 제품을 측정 수단으로 쓰는 구성이라 **Better Stack 자체 채널의 영상으로 추정**한다.

## 미해결 사항

- ⚠️ **발표자 개인 이름이 없다.** 1인칭 단수 *"I"* 로만 말하고, 화자는 터미널 Claude Code 대신 T3 Code를 쓴다고 밝힌다(04:41~04:44).
- 원본 영상 링크 · 채널명이 설명란에 없다. 회사 정보(규모 · 소재지 · 제품 범위)는 이 위키의 소스로 확인하지 않았다 — 위 링크는 일반 도메인이다.
- 측정 영상이 자사 제품 노출을 겸한다는 점(⚠️ vendor 맥락)은 수치를 읽을 때 염두에 둘 것. 다만 측정 대상(Claude Code)은 Better Stack 제품이 아니다.

## References

- [[tech-bridge-better-stack-claude-code-agent-summary-cost]]

## 2026-12-22 — 두 번째 원본: *The Claude sabotage drama is getting weird* ([[tech-bridge-better-stack-claude-sabotage-drama-timeout]])

Tech Bridge 해설의 바탕 영상으로 설명란에 *Better Stack, "The Claude sabotage drama is getting weird"* (`ZzGKnMD-rTs`, 위키 미열람)가 적혀 있다. 이번에는 설명란이 Better Stack을 원본 채널로 **명시** 한다.

- 진행자의 역할: 소문이 쉽게 믿긴 둘째 이유를 꼽고(무캡션 03:47~04:16), 머신러닝과 상관없는 과제로 **직접 웹 API 10번 시험** 을 했다(본문 07:10~07:43 무캡션 — 조건 · 숫자 미상). 내레이션: *"열 번 짜리 확인이라 연구라고 부르긴 어렵습니다."*(07:43~07:45)
- 원음(두 트랙에 같은 영어로 잡힌 유일한 자리): *"Overall, I would say that the viral version of this story is more based on vibes about Anthropic and frustrations at their safeguards, and what's actually being tested here just proved that Claude works longer."*(08:42~08:51)
- ⚠️ 진행자 이름은 이번에도 캡션 · 설명란에 없다(내레이션은 *원본 영상의 진행자*). → [[sandbagging]]

## 2026-12-31 — 세 번째 원본: *Claude in January vs December (Same Prompt)* ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

원본은 `MN0w_7LUGec`(10:23, 2026-12-28)이고 결과 사이트 이름은 Motion Bench다.

- Opus 4.5 · Opus 5 · [[claude-opus-5-6|Opus 5.6]]에 같은 F1 추월 장면을 3D로 재현하게 했다. API 환산 비용은 61 · 379 · 403달러다.
- 이번에는 영상 말고도 실행 기록(시각별 행동, 하위 에이전트 수, 토큰)을 사이트에 올렸다. 해설과 원본이 말하지 않은 사실이 거기 있다: *"OpenStreetMap is too busy to answer, so it builds Silverstone from memory."*(결과 사이트)
- 진행자의 맺음: 차이는 모델의 똑똑함만이 아니라 에이전트가 다른 에이전트를 얼마나 잘 지휘하는가에서도 온다.
- ⚠️ 진행자 이름은 이번 자막과 설명란에도 없다.
