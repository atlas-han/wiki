---
title: "기본값 수렴 (Default Convergence) — 정하지 않은 것은 모두 같은 것으로 채워진다"
type: concept
category: pattern
tags: [homogenization, prompting, creativity, preference-data, ai-slop, ai-games]
aliases: [default convergence, 기본값 수렴, 수렴, homogenization, lighthouse stories]
related: [anti-attractor, ai-slop, taste-vs-judgment, intentional-out-of-distribution]
first-seen: tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game
sources: [tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]
created: 2027-01-02
updated: 2027-01-02
---

# 기본값 수렴 (Default Convergence)

**서로 모르는 사람들이 서로 다른 말로 부탁했는데도, 부탁에서 정하지 않은 부분이 같은 이름 · 같은 소품 · 같은 조작으로 채워지는 현상.** [[himanshu-kattelu|Himanshu Kattelu]]가 모은 AI 게임 사례를 다룬 [[tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]]에서 정리했다. ⚠️ *기본값 수렴* 은 위키가 붙인 이름이다.

## 관찰

| 자리 | 값 | 출처 |
|---|---|---|
| 이야기 | 2만 편 가운데 88.3%가 열한 단어 중 하나 이상을 쓴다. 모델 사이의 차이는 작다 | 논문 초록 |
| 게임 이름 | 다른 회사의 모델로 만든 두 던전 게임이 모두 Emberdeep | 글 |
| 이름 짓기 | Opus 5.6이 좀비 게임 이름을 20번 모두 같게 답함 | Tech Bridge의 시험 |
| 부탁한 글 | 43개 가운데 다른 계정끼리 길게 겹친 것은 한 쌍 | 글 |

넷째 줄이 중요하다. 입력이 달랐으므로 겹침은 베끼기로 설명되지 않는다.

## 회사가 달라도 같은 까닭

논문은 사전학습이 아니라 **선호 데이터** 를 가리킨다. 더 나은 답을 고르게 하는 작은 자료를 여러 모델이 함께 썼으리라는 추정이다. 초록은 이 결과가 *"the potentially disproportionate impact of small datasets combined with powerful alignment algorithms"*(논문) 를 보인다고 맺는다. 정작 그 자료 안에서도 등대 이야기는 드물다고 한다. 많아서가 아니라 증폭돼서 나온다는 뜻이다.

⚠️ 논문이 다룬 것은 이야기다. 게임 이름과 조작키까지 같은 까닭이라는 것은 Kattelu와 해설의 연결이다.

## 모델을 바꾸는 것은 답이 아니다

겹침이 회사를 넘어 나타나므로 다른 모델에 맡겨도 비슷한 곳에 닿을 수 있다. 갈리는 것은 사람이 정한 부분이다.

- **먼저 정한다**: *"다른 게임을 만들고 싶다면 무엇을 다르게 할지 내가 먼저 정해야 합니다."*(08:07~08:12)
- **직접 겪고 고친다**: Fall Line을 만든 사람은 7일 동안 타 보며 느낌을 고쳤다.
- **출발점을 흔든다**: 금지 대신 무작위 씨앗을 넣는 [[anti-attractor]].

## 다른 개념과의 관계

- [[ai-slop]]: 슬롭은 품질의 문제이고 수렴은 분포의 문제다. 하나만 보면 괜찮은 결과도 백 개가 모이면 같아 보인다.
- [[taste-vs-judgment]]: 무엇을 정할지 아는 것이 취향의 몫이다.
- [[intentional-out-of-distribution]]: 의도로 분포 밖에 나가는 쪽.

## ⚠️ 유보

- 사람이 만든 작품의 겹침과 견준 기준선이 없다.
- 스무 번의 시험은 질문 문장을 공개하지 않았다. 질문이 다르면 답도 달라질 수 있다고 해설이 밝힌다.

## References

- [[tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]] · [[himanshu-kattelu]]
- https://arxiv.org/abs/2605.26492
