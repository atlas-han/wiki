---
title: "컴퓨트 배수 (Compute Multiplier) — 칩은 세지만 아이디어는 못 센다"
type: concept
category: theory
tags: [ai-safety, pretraining, algorithms, compute, diffusion, export-controls, governance, anthropic]
aliases: [compute multiplier, CM, 컴퓨트 멀티플라이어, 컴퓨트 배수, 알고리즘 효율]
related: [differential-capability-limitation, automated-ai-research, pacing-the-frontier, compute-constrained-growth]
first-seen: tech-bridge-theo-anthropic-blocks-pretraining-research
sources: [tech-bridge-theo-anthropic-blocks-pretraining-research, tech-bridge-anthropic-founders-secret-making-of-anthropic]
created: 2026-12-30
updated: 2026-12-30
---

# 컴퓨트 배수 (Compute Multiplier)

**같은 성능의 모델을 더 적은 칩으로 학습하게 해 주는 알고리즘 개선.** [[anthropic|Anthropic]]이 [[claude-opus-5-6|Opus 5.6]]부터 LLM 사전학습 연구를 막으면서 댄 이유의 중심 개념이고, 위키에는 [[tech-bridge-theo-anthropic-blocks-pretraining-research]]로 자세히 들어왔다. 말 자체는 11월의 [[tech-bridge-anthropic-founders-secret-making-of-anthropic|창업사 편]]에 먼저 나왔다.

> ⚠️ 정의와 위험 평가는 모두 Anthropic의 글(2026-12-18, Sam McCandlish 명의)에서 왔다. 배수를 많이 가진 쪽이 배수의 확산을 걱정하는 글이다.

## 성질

- **곱해진다.** 칩을 절반으로 줄이는 방법 셋을 겹치면 8분의 1이 된다. *"그런 방법을 세 개 찾으면 칩 여덟 개가 필요하던 일을 한 개로 할 수 있어요."*(03:01~03:05)
- **옮기기 쉽다.** 논문, 유출, 코드, 이직으로 퍼진다. *"Once shared, they cannot be recalled."*(글)
- **찾는 값이 떨어진다.** 사람이 1년 넘게 걸린 것을 모델이 몇 시간 만에 찾을 수도 있다고 글은 말한다. ⚠️ 실제 사례는 대지 않는다.

## 칩과의 비대칭

| | 칩 | 컴퓨트 배수 |
|---|---|---|
| 형태 | 물건 | 아이디어 |
| 만드는 곳 | 공장 몇 곳 | 값싼 실험을 할 수 있는 누구나 |
| 막는 수단 | 수출 통제 | 비밀 유지, 모델의 기능 제한 |
| 퍼진 뒤 | 셀 수 있다 | 되돌릴 수 없다 |

이 비대칭이 차단의 근거다. 칩만 통제하면 배수가 퍼지는 만큼 통제가 헐거워진다.

## 다른 읽기

- [[theo|Theo]]는 같은 사실을 경쟁으로 읽는다. 배수를 모델 밖으로 내보내지 않으면 다른 회사가 따라오기 어렵다: *"This is because they want to make it harder for other parties to train models that are as smart as their best models."*(원본 19:46~19:50)
- 두 읽기는 함께 성립한다. 배수는 안전의 문제이면서 회사의 자산이다(위키의 읽기).

## 다른 개념과의 관계

- [[differential-capability-limitation]]: 모델이 배수를 찾는 능력을 덜 키우고, 이제는 요청도 막는다.
- [[automated-ai-research]]: 배수를 찾는 일을 에이전트에 맡기는 시도다. 막는 쪽과 재는 쪽이 같은 능력을 본다.
- [[compute-constrained-growth]]: 컴퓨트가 제약이라는 전제에서, 배수는 그 제약을 푸는 다른 길이다.

## ⚠️ 유보

- 배수의 크기를 재는 방법, 공개 연구에서 나오는 배수의 비중은 소스에 없다.
- 차단이 확산을 얼마나 늦추는지도 측정이 없다.

## References

- [[tech-bridge-theo-anthropic-blocks-pretraining-research]] · [[tech-bridge-anthropic-founders-secret-making-of-anthropic]]
- https://www.anthropic.com/news/expanding-safeguards-ai-research
