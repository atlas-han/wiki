---
title: "수박 썰기 리뷰 (Watermelon-Slicing Review) — 한 줄씩 못 읽는 AI PR을 여러 각도로 잘라 보기"
type: concept
category: pattern
tags: [code-review, ai-generated-code, large-pr, multimodal-review, testing-md, diagrams, visual-qa, audio-review, conversational-review]
aliases: [watermelon slicing review, 수박 썰기, 수박 썰기 리뷰, slice the PR, multimodal code review, 멀티모달 코드 리뷰]
related: [compressed-review-surface, automated-code-review, agent-visual-qa, review-wip-limit, verification-bottleneck, risk-proportional-human-review]
first-seen: tech-bridge-yk-sugi-google-ai-code-review-watermelon
sources: [tech-bridge-yk-sugi-google-ai-code-review-watermelon]
created: 2026-12-22
updated: 2026-12-22
---

# 수박 썰기 리뷰 (Watermelon-Slicing Review)

**AI가 만든 PR이 너무 커서 한 줄씩 읽을 수 없을 때, 먼저 쪼갤 수 있는지 묻고 — 그래도 크면 같은 PR을 여러 각도(요약 · 대화 · 테스트 지도 · 구조 그림 · 화면 검사 · 오디오)로 잘라 보며 전체 모양을 파악하는 리뷰 방식.** [[google-cloud|Google Cloud]]의 [[yk-sugi|YK Sugi]]가 공식 영상에서 쓴 비유이고, 위키에는 한국어 해설 [[tech-bridge-yk-sugi-google-ai-code-review-watermelon]]로 들어왔다. 이름(*수박 썰기*)은 해설이 붙인 표현이고 원음은 *eating a watermelon* · *slice it in a few different ways* 다.

> ⚠️ **한 소스(벤더 자사 도구 시연의 해설)다.** 원음 영어는 ko-orig 캡션에 잡혔다. 위키는 원본 영상(`otF2zoef_b4`)을 열지 않았다.

## 순서 — 쪼개기가 먼저

- *"Before AI, it was the best practice to keep each PR small, and it is still the best practice."*(00:41~00:46) *"But these days, the reality is it's sometimes difficult to keep your PRs small."*(00:55~01:00)
- *"It used to be the case that you could eat the whole watermelon because each PR, at least... In theory, was small enough to read line by line."*(01:24~01:32) *"But with a large PR, the best you can do is slice it in a few different ways."*(01:33~01:38)

## 여섯 칼

| 칼 | 무엇을 보나 | 소스의 말 |
|---|---|---|
| 1 원샷 자동 리뷰 | 지적 댓글 | *"원샷이란 한 번 훑고 댓글을 남기면 끝이라는 뜻입니다."*(02:29~02:31) → [[automated-code-review]] |
| 2 대화형 리뷰 | 파일당 한 줄 요약 → 이어 묻기 | *"And then you can go as many rounds as you want to have a deeper understanding of the changes"*(03:21~03:26) |
| 3 테스트 지도 | 무엇을 어떻게 확인했나 | *"the idea is it's a summary of how everything has been tested and how to test everything yourself."*(04:08~04:14)(TESTING.md) |
| 4 구조 그림 · 영상 | 층별 구조 | *"지도 앱에서 동네를 확대하듯 구조를 층마다 내려가며 보는 거죠."*(05:19~05:21) → [[compressed-review-surface]] |
| 5 자동 화면 검사 | 화면 크기별 UI 결함 | *"그다음 하이드로젠 비평가 여섯이 영상과 스크린샷을 나눠봅니다."*(05:42~05:45) → [[agent-visual-qa]] |
| 6 귀로 듣기 | 몇 문단 요약의 오디오 | *"팟캐스트처럼 PR을 귀로 듣고 리뷰하는 셈입니다."*(07:07~07:09) |

- 형식은 고르는 것이다: *"Whatever format that works best for you, find that"*(07:19~07:23)
- 프로젝트에 맞춘다: *"마지막 조언은 어떻게 리뷰하고 테스트할지가 프로젝트와 PR의 성격에 따라 달라진다는 겁니다."*(07:30~07:34)

## 위키의 읽기

- 칼 2 · 3 · 4 · 6은 **리뷰어가 읽는 면을 바꾸는** 칼이고(목차 · 테스트 지도 · 구조 · 소리), 칼 1 · 5는 **기계가 대신 보는** 칼이다. 앞의 넷은 [[compressed-review-surface]]의 *구조로 압축된 검토 면* 을 리뷰 시점의 산출물로 만든다.
- 어느 칼도 *20만 줄이 맞다* 를 보증하지 않는다 — 원음 스스로 화면 검사에 *you still need to do QA testing yourself* 를 붙인다. 전체 모양을 보는 것과 각 줄이 맞는 것은 다르다(→ [[verification-bottleneck]]). ⚠️ 이 구분은 위키의 읽기다.
- 첫 단계(*정말 20만 줄이어야 하나*)는 [[review-wip-limit]]처럼 리뷰 부담을 생성 쪽에서 줄이는 입장과 같은 편에 선다.

## References

- [[tech-bridge-yk-sugi-google-ai-code-review-watermelon]]
- [[yk-sugi]] · [[google-cloud]] · [[compressed-review-surface]] · [[automated-code-review]] · [[agent-visual-qa]]
