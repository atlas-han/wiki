---
title: "목표는 하나, 나머지는 바닥선 (Target Plus Floors) — hill climbing에서 한 지표만 올리고 다른 지표에는 '이보다 나빠지면 안 되는' 최저선을 둔다"
type: concept
category: pattern
tags: [evals, hill-climbing, optimization, guardrail-metrics, cost-optimization, noise, tradeoff, anthropic]
aliases: [target plus floors, floor, 바닥선, 최저선, 맞바꾸기, guardrail metric, 목표 하나 바닥선]
related: [climbable-eval, cost-vs-score-frontier, reward-hacking, skill-evals, model-mixing-economics]
first-seen: tech-bridge-anthropic-hill-climbing-five-traps
sources: [tech-bridge-anthropic-hill-climbing-five-traps, tech-bridge-anthropic-path-to-ai-native-sdlc-where-to-start]
created: 2026-12-22
updated: 2026-12-22
---

# 목표는 하나, 나머지는 바닥선 (Target Plus Floors)

**자동으로 점수를 올리는 루프(hill climbing)에서 최적화 목표는 하나만 두고, 나머지 지표에는 *이보다 나빠지면 안 되는 최저선* 을 걸어 그 선을 넘는 변경은 되돌리는 규칙.** 목표 하나만 재면 다른 것을 몰래 잃는 변경도 통과하기 때문이다(*맞바꾸기* 함정). [[anthropic|Anthropic]] 공식 영상 *Hill climbing with Claude Code* 를 따라간 한국어 해설 [[tech-bridge-anthropic-hill-climbing-five-traps]](2026-12-16 업로드)의 다섯째 함정에서 왔다. 페이지 이름은 위키가 붙였다 — 원음의 말은 *floor*, 내레이션은 *바닥선* 이다.

> 아래 영어 인용은 원본 영상의 원음 발췌(두 트랙 일치)이고 한국어 인용은 내레이션(ko-orig)이다. 위키는 원본 영상(`rjI-Xieb9v8`)과 블로그 글을 열지 않았다.

## 소스에 있는 것

- **함정**: *"마지막 함정은 맛 바꾸기입니다. 하나를 얻으려다 다른 하나를 몰래 잃는 거죠."*(07:01~07:06)[=맞바꾸기] *"그런데 비용만 재면 답을 망치는 변경도 비용만 줄면 통과돼요."*(07:08~07:13)
- **규칙**: *"그래서 목표는 하나만 정하고 나머지에는 바닥선을 줍니다. 이보다 나빠지면 안 되는 최저선이에요."*(07:13~07:21)
- **바닥선의 높이 = 기준 점수 − 노이즈 폭** (원음): *"Our test score is 85 and a four-point drop could be noise."*(07:22~07:25) — 그래서 바닥선은 81. 노이즈 폭 4점은 앞선 함정에서 잰 값이다: *"On our new eval, the score is around 70% and the gap is about four points."*(04:53~04:58)
- **실행** (원음): *"We run three more rounds and each change cuts the cost."*(07:29~07:31) *"Then we switch to a cheaper model. The score stays above 81, so we keep both. But lowering the effort again takes us below the floor, so we undo that change."*(07:35~07:44)
- **목표를 바꿀 때**(블로그 글, 내레이션): *"기준 점수가 이미 95%쯤이면 더 오를 자리가 없으니 비용이나 속도를 목표로 삼으라고 권합니다."*(05:22~05:27)
- **블로그 사례**(내레이션): *"처음엔 오퍼스 4.8로 정확도 74.4%, 문의 한 건에 4.6센트가 들었습니다."*(07:50~07:57) … *"비용은 처음에 약 5분의 1이었고요."*(08:20)

## 위키의 읽기

- 이 규칙의 단위는 **노이즈 측정** 이다. 같은 4점이 두 번 쓰인다 — 채택 문턱(*노이즈보다 크게 올라야 채택*)과 바닥선(*기준 − 노이즈*). 노이즈를 재지 않으면 바닥선도 정할 수 없다. ⚠️ 이 연결은 위키의 정리다.
- [[cost-vs-score-frontier]]가 모델 선택을 프런티어 위의 점으로 읽는다면, 이 규칙은 그 프런티어 위를 **한 방향으로 움직이는 절차** 다 — 점수 축에 바닥을 깔고 비용 축으로만 내려간다(더 낮은 노력 → 더 싼 모델 → 바닥 아래면 되돌림).
- 바닥선은 [[reward-hacking]]의 한 형태(목표 지표만 오르고 다른 것이 무너짐)를 루프 안에서 기계적으로 막는 장치로 읽힌다.

## ⚠️ 유보

- 시연과 벤더 블로그의 사례다. 바닥선을 시험 점수에 걸면 시험 세트가 선택에 쓰여 새는 문제는 소스가 다루지 않는다([[climbable-eval]] *미해결* 참고).
- 바닥선을 여러 지표에 걸 때(지연 · 안전 등)의 사례는 소스에 없다 — 시연은 점수 하나에만 걸었다.

## References

- [[tech-bridge-anthropic-hill-climbing-five-traps]] · [[climbable-eval]] · [[cost-vs-score-frontier]] · [[tech-bridge-lance-martin-old-prompts-make-claude-worse]]

## 2026-12-22 — 개발 조직의 같은 꼴: 리드 타임 중앙값을 줄이되 되돌림 비율이 오르면 무효 ([[tech-bridge-anthropic-path-to-ai-native-sdlc-where-to-start]])

Anthropic의 AI-native SDLC 도입 가이드 해설. 한국어 해설(Anthropic 글을 옮긴 내레이션 — 원음 발췌 없음, 무캡션 구간 없음). 모델 튜닝이 아니라 **팀 목표** 에서 같은 구조가 나온다.

- *"우선 함께 볼 숫자를 두 개 고릅니다. 일이 얼마나 빨리 끝났는지 하나, 그 과정에서 품질은 어땠는지 하나입니다."*(02:41~02:48)
- 목표: *"앞으로 30일 동안 요청을 등록한 뒤 실제로 배포하기까지 걸리는 기간을 20일에서 15일로 줄여봅시다."*(02:50~02:57) *"한가운데 오는 값, 중앙값을 씁니다."*(03:02~03:05)
- 바닥선: *"단, 빨리 내보내려고 서두르다 문제가 생겨 원래대로 되돌리는 비율이 올라가면 목표를 달성한 걸로 치지 않습니다."*(03:06~03:12)
- 넓히는 조건도 같다: *"속도 목표를 달성했고 되돌리는 비율도 늘지 않았다면 다른 팀으로 넓혀갑니다."*(08:00~08:05)

⚠️ 이 글은 바닥선의 노이즈 폭을 말하지 않는다. 두 소스를 같은 이름 아래 둔 것은 위키의 읽기다.
