---
title: "공장과 르네상스 (Factory and Renaissance) — 같은 품질을 싸게 찍는 층과 다듬을수록 가치가 오르는 층"
type: concept
category: theory
tags: [software-factory, craft, human-in-the-loop, value-curve, defaults, taste, codebase-structure, thariq-shihipar]
aliases: [factory and renaissance, industrial revolution and renaissance, 산업혁명과 르네상스, 공장과 르네상스]
related: [software-factory, workshop-before-factory, human-readable-folder, generator-discriminator-gap, taste-vs-judgment, trash-mountain]
first-seen: tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens
sources: [tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens, tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]
created: 2026-11-30
updated: 2026-12-22
---

# 공장과 르네상스 (Factory and Renaissance)

AI가 소프트웨어에 가져온 변화를 **두 낱말로 함께** 부르는 틀. 공장(산업혁명)은 같은 품질을 싸게 많이 찍어 내고, 르네상스는 조금 더 다듬을 때마다 그만큼 가치가 오른다. 둘은 고르는 것이 아니라 **한 프로젝트 안에 층으로 함께 있다.** [[thariq-shihipar|Thariq Shihipar]]가 Latent Space 대담에서 꺼낸 것으로, 위키에는 한국어 해설 [[tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]]로 들어왔다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 한국어 내레이션(ko-orig)이고 대담 원음은 캡션에 한 마디도 없다. 발췌 자리 열두 곳(약 6분 25초 — 영상의 51%)은 두 트랙 모두 무캡션이다. 위키는 원본 대담(`Qe9d9dWyED0`)을 열지 않았다.
>
> ⚠️ **화자가 이 틀을 직접 푸는 자리(00:43~01:30)가 무캡션이다.** 이 페이지가 가진 것은 내레이션의 정리 세 문장과 설명란 한 문장이다.

## 소스에 있는 것

- 틀: *"그가 꺼낸 틀은 산업혁명과 르네상스 두 단어입니다."*(00:38~00:41)
- 두 가치 곡선: *"공장은 같은 품질을 싸게 많이 찍어냅니다. 르네상스는 조금 더 다듬을 때마다 그만큼 가치가 올라가는 시대입니다."*(01:30~01:35)
- 고르는 것이 아니다: *"둘 중 하나를 고르라는 말은 아닙니다. 한 프로젝트 안에서 엔진은 공장처럼 그 위층은 사람이 다듬으면 된다고 했습니다."*(01:37~01:42)
- 르네상스 쪽 일의 뜻: *"진행자도 맞장구쳤습니다. 모델은 기본값을 잘 만듭니다."*(03:36~03:38) *"웹사이트는 다 비슷해 보이고 게임을 만들려면 시프트 누르면 달리기부터 넣죠."*(03:39~03:43) *"그 기본값을 넘어서는 게 르네상스 쪽 일이라는 겁니다."*(03:44~03:46) — 모델이 잘 만드는 **기본값** 을 넘어서는 일이다.
- 설명란: *2026년이 소프트웨어 공장의 해였다면 다음은 사람이 루프에 남아 한 번 더 다듬는 시대라는 겁니다.* ⚠️ 캡션에는 없다.

## 화자 자신의 예

- **코드베이스.** 엔진은 모델이 만들고 사람은 따로 둔 폴더에서 읽고 고친다 — *"그래서 폴더를 하나 따로 만들었습니다. 이름은 /human."*(03:14~03:16) *"모델은 밑바닥 엔진을 만들고 그는 그 위에서 이 캐릭터가 불덩이를 세 개 한꺼번에 쏘면 어떨까 하며 직접 만져봅니다."*(03:29~03:35) → [[human-readable-folder]]
- **게임의 균형.** 많이 돌려 찾는 일과 재미를 정하는 일을 나눈다 — *"시뮬레이션은 많이 돌려서 지배적인 수를 찾아주고 조정은 디자이너가 합니다."*(05:11~05:14) *"숫자로 맞추는 균형과 재미는 다른 문제입니다."*(05:15~05:17)

## 위키의 읽기

- [[software-factory]]를 둘러싼 앞선 소스들은 공장을 지을지 · 무엇을 먼저 지을지를 다퉜다([[workshop-before-factory]] · [[trash-mountain]]). 이 틀은 **한 제품 안의 구역** 으로 문제를 옮긴다 — 어디까지가 찍어 내도 되는 층이고 어디부터가 다듬는 층인가.
- 르네상스 층에서 가치가 오르려면 다듬는 사람이 무엇이 더 나은지 알아봐야 한다. 그 천장을 말한 것이 [[generator-discriminator-gap]]이다. ⚠️ 이 연결은 위키의 것이고 소스의 말이 아니다.

## ⚠️ 유보

- 사례는 화자가 혼자 만드는 게임 하나와 진행자의 카드 게임이다. 팀이 만드는 제품에서 두 층의 경계를 어떻게 긋는지는 소스에 없다.
- *다듬을 때마다 그만큼 가치가 오른다* 는 내레이션이 옮긴 주장이고 근거나 측정은 캡션에 없다.
- 역사 비유(산업혁명 · 르네상스)가 어디까지 맞는지는 소스가 다루지 않는다.

## References

- [[tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]] · [[thariq-shihipar]] · [[software-factory]] · [[human-readable-folder]] · [[workshop-before-factory]]

## 2026-12-22 — *산업 혁명보다 르네상스* — Altman의 낙관 ([[tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 발췌 자리 열네 곳 약 4분 18초 — 영상의 41%가 무캡션).

- *"이번 변화는 산업 혁명보다 르네상스에 가까울 거라고 했습니다."*(08:30~08:32) *"여러 분야에서 새로운 생각이 한꺼번에 터지던 시대 말이죠."*(08:34~08:36)
- *"하루 1시간 반씩 출퇴근하던 일도 나중에는 그렇게 이상해 보일 거라고 했습니다."*(09:03~09:06)

[[sam-altman|Sam Altman]]이 같은 비유를 시대 전체에 썼다 — 이 페이지의 *공장 층 / 르네상스 층* 구분과 달리 그는 **변화 전체가 르네상스 쪽** 이라고 본다. ⚠️ 비유를 푸는 본인의 말(08:45~09:03)은 무캡션.
