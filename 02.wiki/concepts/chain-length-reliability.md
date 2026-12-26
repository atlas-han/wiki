---
title: "사슬 길이와 성공률 (Chain Length Reliability) — 더 큰 모델을 사기 전에 사슬을 줄여라"
type: concept
category: theory
tags: [agent-reliability, task-decomposition, long-horizon, retries, harness, compounding-error]
aliases: [사슬을 줄여라, shorten the chain, 0.99의 120제곱, 단계로 끊기]
related: [agent-loop-size, harness-engineering, fork-subagent, context-resets-and-compaction]
first-seen: tech-bridge-tejas-kumar-harness-before-bigger-model
sources: [tech-bridge-tejas-kumar-harness-before-bigger-model, tech-bridge-ibm-eight-ai-predictions-2027]
created: 2026-12-22
updated: 2026-12-26
---

# 사슬 길이와 성공률 (Chain Length Reliability)

단계마다 성공률이 높은 에이전트라도 **긴 일을 한 사슬로 몰아서 하면 끝까지 성공할 확률은 단계 성공률의 거듭제곱으로 떨어진다.** 그래서 성공률을 올리는 손잡이는 모델 크기보다 **사슬을 끊는 하네스** 쪽에 있다는 주장. 위키에는 [[tejas-kumar|Tejas Kumar]]([[ibm|IBM]]) 워크숍의 한국어 해설 [[tech-bridge-tejas-kumar-harness-before-bigger-model]]로 들어왔다. ⚠️ **이름은 위키가 붙였다** — 소스의 말은 교훈 첫 줄 *사슬을 줄여라* 와 챕터 제목 *긴 일은 단계로* 다.

> ⚠️ **해설 전달이고, 숫자는 실험이 아니다.** 인용은 전부 ko-orig 내레이션이다. 내레이션 스스로 29% → 85% 를 *계산과 예측* 이라고 밝힌다.

## 소스에 있는 것

- 곱셈: *"단계마다 99% 성공하는 에이전트가 있다고 해 볼게요. 꽤 믿음직하죠."*(05:05~05:09) *"그런데 120단계짜리 일을 한 번에 몰아서 하면 끝까지 성공할 확률은 0.99를 120번 곱한 값, 약 29%입니다."*(05:12~05:18)
- 끊기: *"10단계 남짓씩 끊고 단계마다 한 번 다시 해 볼 기회를 줍니다. 그러면 같은 일이 85%로 올라가요."*(05:23~05:27) *"모델은 똑같고 하네스만 바꿨습니다."*(05:30)
- 단서: *"다만 이건 실험 결과가 아니라 그가 자기 스타트업의 작업을 두고 낸 계산과 예측입니다."*(05:32~05:36)
- 단계의 모양: 빈 기억의 새 에이전트가 짧은 지시서를 받고 다섯 줄 이내의 메모를 돌려준다 → [[fork-subagent]]
- 나눔: *"압축은 비용을 고치고 성공률을 고치는 건 단계뿐이라고요."*(05:55~05:58) → [[context-resets-and-compaction]]
- 교훈: *"더 큰 모델을 사기 전에 사슬을 줄여라."*(07:23~07:25)

## 위키의 읽기

- 0.99¹²⁰ ≈ 0.30 은 산수로 맞는다(위키 계산). 85%가 어떻게 나오는지는 캡션에 없다 — 단계 안의 재시도가 단계 성공률을 올리고, 단계 사이에 실패가 번지지 않는다는 가정이 들어 있을 것이다(추정).
- [[agent-loop-size]]가 *작은 변경을 쌓아 긴 지평을 얻는다* 고 본 것과 같은 방향이다. 이 편은 그 근거를 **확률의 곱** 으로 댄다.
- 단계 성공률을 99%로 둔 것 자체가 가정이다. 실패가 독립이 아니면(같은 오해가 모든 단계에 퍼지면) 끊어도 오르지 않는다 — 소스는 이 경우를 다루지 않는다.

## ⚠️ 유보

- 측정이 아니라 한 사람의 계산과 예측이다. 어느 스타트업의 어떤 작업인지 캡션에 없다.
- 위키가 붙인 이름이다.

## References

- [[tech-bridge-tejas-kumar-harness-before-bigger-model]] · [[tejas-kumar]] · [[agent-loop-size]] · [[harness-engineering]] · [[fork-subagent]]

## 2026-12-26 — 같은 곱셈, 다른 손잡이: 단계 성공률을 올린다 ([[tech-bridge-ibm-eight-ai-predictions-2027]])

한국어 해설(내레이션 + IBM 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 예측이고, 원본 영상은 열지 않았다.

- [[martin-keen|Martin Keen]]의 숫자는 100단계 37%다: *"that whole task is probably only going to succeed statistically around 37% of the time."*(05:57~06:03)
- 여기서 당기는 것은 사슬 길이가 아니라 **단계 성공률** 이다: *"한 단계 성공률을 99.9%로 올리면 100단계 성공률은 90%로 뜁니다."*(06:16~06:22) 이어 *"1%도 안 되는 차이가 결과를 완전히 뒤집습니다."*(06:22~06:24)
- 같은 [[ibm|IBM]]의 [[tejas-kumar|Tejas Kumar]]는 사슬을 끊으라고 했다. 두 처방은 충돌하지 않는다. 끊고 다시 시도하는 것도 단계 성공률을 올리는 한 방법이고, Keen 쪽 해설도 하네스의 중간 저장을 함께 든다.
- 0.99¹⁰⁰ ≈ 0.366, 0.999¹⁰⁰ ≈ 0.905로 산수는 맞는다(위키 계산). 실패가 독립이라는 가정은 여기서도 그대로다.
