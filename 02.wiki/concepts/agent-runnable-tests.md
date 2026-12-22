---
title: "에이전트가 혼자 돌리는 테스트 (Agent-Runnable Tests) — 명령 한 줄 · 분명한 합불 · 어긋난 값을 말하는 실패"
type: concept
category: pattern
tags: [testing, coding-agents, feedback-loop, determinism, failing-test-first, actionable-failure-messages, e2e, parallel-agents, claude-code]
aliases: [agent-runnable tests, 에이전트가 혼자 돌리는 테스트, 스스로 다시 시도하려면, Testing for coding agents]
related: [model-proof-tests, flaky-tests, hook-enforced-workflow, structure-sensitive-tests, property-based-testing, verifiable-goals, linear-vs-closed-loop-harness]
first-seen: tech-bridge-addy-osmani-testing-for-coding-agents
sources: [tech-bridge-addy-osmani-testing-for-coding-agents]
created: 2026-12-22
updated: 2026-12-22
---

# 에이전트가 혼자 돌리는 테스트 (Agent-Runnable Tests)

코딩 에이전트가 **사람 없이 테스트를 돌리고, 실패를 읽고, 고치고, 다시 돌릴 수 있도록** 테스트를 만드는 조건들. [[claude-code|Claude Code]] 팀의 [[addy-osmani|Addy Osmani]]가 X 글 *Testing for coding agents* 에서 정리했고, 위키에는 한국어 해설 [[tech-bridge-addy-osmani-testing-for-coding-agents]]로 들어왔다. ⚠️ 이름 *agent-runnable tests* 는 위키가 붙인 것이다 — 챕터 제목은 *AI가 스스로 다시 시도하려면* 이다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig(한국어 내레이션)가 글을 옮기고 풀어 쓴 말이다 — 글의 원문 문장이 아니다. 위키는 원문 X 글을 열지 않았다.

## 조건

- **사람이 끼지 않는다**: *"사장님이 대신 로그인해 줘야 한다면 AI는 매번 거기서 멈춥니다."*(01:26~01:30) *"AI 혼자 명령 한 줄로 검사를 시작할 수 있어야 합니다. 결과도 합격인지 불합격인지 분명해야죠."*(01:34~01:39)
- **실패가 무엇이 어긋났는지 말한다**: *"예상한 합계는 40달러인데 실제로는 45달러가 나왔습니다. 이러면 AI가 어디서 금액이 어긋났는지 찾아서 고치고 다시 돌려볼 수 있겠죠."*(01:46~01:54)
- **결정적이다**: *"같은 조건에선 결과도 같아야 합니다. 아니면 될 때까지 통과할 수도 있거든요."*(01:56~02:00) 그래서 플레이키도 버그다: *"코드를 고치지도 않았는데 됐다 안 됐다 하는 검사도 버그로 보고 고쳐야 합니다."*(04:33~04:37) → [[flaky-tests]]
- **빠르다**: *"검사 한 번에 한 시간이 걸리면 작업이 다 끝나고 나서야 겨우 돌릴 겁니다."*(02:00~02:04) 그래서 린터 · 빌드부터: *"오스만이는 이런 검사부터 켜라고 합니다."*(02:15~02:17)
- **먼저 실패하는지 본다**: *"할인 규칙이 틀린 채로 돌렸는데도 통과한다면 그 검사로는 이 실수를 찾아낼 수가 없잖아요."*(01:13~01:17) *"그래서 버그를 고쳐달라고 할 땐 그 버그가 다시 나타나는 테스트부터 짜달라고 하는 겁니다."*(01:17~01:23) 통과한 뒤에는 거꾸로: *"통과한 뒤엔 일부러 기능을 망가뜨려 봅니다."*(07:56~07:58)
- **검사마다 따로**: *"검사마다 손님도 따로 만들고 주문 내역도 따로 준비합니다."*(04:08~04:10) 기다리기는 시간이 아니라 조건으로: *"결제가 끝났다는 문구가 나타날 때까지 기다리면 됩니다."*(04:28~04:30)

## 무엇을 위해서인가

- *"오스만이는 이렇게 스스로 검사하고 고칠 수 있어야 클로드를 수십 개씩 동시에 돌릴 수 있다고 설명합니다."*(08:41~08:44)
- 그래도 답은 사람이 쓴다: *"그래도 100달러짜리 주문에 할인을 해줘야 할지는 알 수 없죠."*(02:17~02:21) *"딱 100달러를 샀을 때 할인을 해 줄지 말지 누가 정해야 할까요? 그 답은 사람이 정합니다."*(08:56~09:00) — 돌리는 것은 에이전트, 기대값은 사람. → [[model-proof-tests]]

## 위키의 읽기

- 조건 하나하나는 사람을 위한 좋은 테스트의 오래된 원칙이다. 이 글이 새로 더하는 것은 **까닭** — 사람이 *읽고 판단하던* 자리(로그인 · 서버 켜기 · 애매한 실패 · 가끔 실패)가 전부 에이전트 루프를 끊는 지점이 된다는 것이다. [[linear-vs-closed-loop-harness]]의 *닫힌 루프* 가 테스트 쪽에서 요구하는 것으로 읽힌다. ⚠️ 이 연결은 위키의 읽기다.
- [[hook-enforced-workflow]]와 짝을 이룬다 — 테스트가 혼자 돌 수 있어야 훅이 *작업을 마칠 때 검사를 돌리게* 할 수 있다.

## ⚠️ 유보

- 글 하나의 권고다. 측정은 없다.
- 예시(쇼핑몰 · 40달러/45달러)는 해설이 풀어 쓴 형태로만 확인된다.

## References

- [[tech-bridge-addy-osmani-testing-for-coding-agents]] · [[addy-osmani]] · [[claude-code]] · [[model-proof-tests]] · [[flaky-tests]] · [[property-based-testing]]
