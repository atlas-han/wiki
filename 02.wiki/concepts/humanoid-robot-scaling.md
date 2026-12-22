---
title: Humanoid Robot Scaling (휴머노이드 로봇 — 곱셈과 재귀)
type: concept
category: theory
tags: [robotics, physical-ai, humanoid, dexterity, recursive-manufacturing, tesla]
related: [brain-hands-decoupling, agent-harness-design, ai-jobs-impact, power-shortfall, intelligence-as-infrastructure]
first-seen: tech-bridge-elon-musk-g20-ai-future
sources: [tech-bridge-elon-musk-g20-ai-future, tech-bridge-musk-abundance-work-control, tech-bridge-elon-musk-tim-pool-already-in-singularity]
created: 2026-09-07
updated: 2026-12-22
---

# Humanoid Robot Scaling (휴머노이드 로봇 — 곱셈과 재귀)

**범용 로봇의 유용성을 세 항의 곱으로 두고, 로봇이 로봇을 만드는 재귀 효과로 그 곱이 폭발한다고 보는 [[elon-musk|Elon Musk]]의 프레이밍.** → [[tech-bridge-elon-musk-g20-ai-future]]

> ⚠️ **휴머노이드 로봇을 만드는 회사([[tesla]])의 CEO가 각국 장관에게 하는 말**이며, 아래 수치에는 근거가 제시되지 않는다.

## 곱셈

> 범용 로봇의 **유용성** = **AI 소프트웨어** × **로봇에 탑재된 AI 칩** × **손의 전기기계적 정밀도**
> **지금 그 세 가지 모두 기하급수적으로 개선되고 있습니다.**

| 항 | 원 발언 | 이 위키의 대응 |
|---|---|---|
| **AI 소프트웨어** | *"AI 소프트웨어가 얼마나 좋은가"* | [[agent-harness-design]]의 brain |
| **AI 칩** | *"로봇에 탑재된 AI 칩의 성능"* | 온디바이스 추론 — 이 위키에 선례 없음 |
| **손의 정밀도** | *"특히 **손**의 전기기계적 정밀도"* | [[brain-hands-decoupling]]의 hands, 그러나 **물리적 의미** |

**곱셈이라는 것이 이 프레임의 내용이다** — 어느 한 항이 0에 가까우면 전체가 0이다. 세 항이 각각 기하급수적이면 곱은 세 지수의 합만큼 빠르다.

### [[brain-hands-decoupling]]과의 관계

그 페이지는 *"하네스는 샌드박스가 컨테이너인지 폰인지 포켓몬 에뮬레이터인지 모른다"* 며 brain과 hands의 **분리 가능성**을 말했다. [[jensen-huang]]은 그것을 *"에이전트를 물리적 몸체에 넣으면 로봇"* 으로 물리 세계까지 확장했다([[tech-bridge-jensen-huang-g20-agi]]).

Musk의 곱셈은 **모순이 아니라 그 다음 칸**이다: 인터페이스는 분리되지만 **성능은 분리되지 않는다.** 아무리 좋은 brain도 손이 무디면 유용성이 곱으로 깎인다. 이 위키의 하네스 논의가 지금까지 소프트웨어 층에만 있었기 때문에, *"hands의 품질이 상한을 만든다"* 는 관찰은 여기서 처음 나온다.

## 재귀

> 그러면 로봇을 만들면, **로봇들이 스스로 로봇을 생산하기 시작**할 겁니다. 그래서 **재귀적인 효과**가 나타납니다. **처음에는 아주 아주 느리게 시작하지만, 그 후에는 폭발적인 속도로 성장**합니다.

이것은 [[compute-constrained-growth]]·[[sutton-bitter-lesson]]이 다룬 소프트웨어 쪽 재귀(더 나은 모델이 더 나은 모델을 만든다)의 **제조업 판**이다. 차이는 **원자**다 — Musk 본인이 그 제약을 먼저 인정한다:

> **물리적인 것은 무엇이든 디지털적인 것보다 항상 시간이 더 오래 걸립니다.** (…) **엄청나게 큰 공급망 전체를 구축**해야 합니다. **아주 많은 원자들을 움직여야** 합니다.

## 수치

> **10년 후** (…) 인간형 로봇이 **10억 대**를 훨씬 넘을 거라고 예상합니다. (…) **로봇 한 대당 생산성은 아마도 인간의 다섯 배** (…) 즉, **10억 대의 휴머노이드 로봇이 모든 인류를 합친 것보다 더 생산적**일 것이라는 뜻입니다.

> 이는 **보수적인 추정치**라고 생각합니다. (…) 이건 제가 **큰돈을 걸고라도 믿고 걸 수 있는** 겁니다.

## ⚠️ 유보

- **세 항이 "기하급수적으로 개선 중"이라는 주장에 측정치가 없다.** 특히 손의 정밀도는 벤치마크도 제시되지 않는다.
- **10억 대 · 5배 · 10년의 근거가 없다.** 본인이 공급망 제약을 인정하고도 그 산수를 소스에서 보여주지 않는다. *"보수적"* 이라는 자기 평가도 마찬가지다.
- **생산성 "5배"의 정의가 없다** — 어떤 작업에서, 어떤 측정으로인지 없다. [[trusted-throughput]]이 경고한 대로 배수 주장은 분모가 없으면 읽을 수 없다.
- 재귀 효과의 **시작 조건**(로봇이 로봇을 만들 수 있게 되는 역량 수준)이 명시되지 않는다.
- 전력([[power-shortfall]])이 이 곱셈의 네 번째 제약일 수 있는데 소스는 두 화제를 연결하지 않는다.

## References

- [[tech-bridge-elon-musk-g20-ai-future]] — first-seen
- [[elon-musk]] · [[tesla]]
- 관련: [[brain-hands-decoupling]] · [[agent-harness-design]] · [[ai-jobs-impact]] · [[power-shortfall]]

## "말하는 AI에서 만드는 AI로" — 손이 생겨도 바로 잘하지는 않는다 (2026-10-27 · [[tech-bridge-musk-abundance-work-control]])

[[elon-musk|Musk]] 인터뷰를 해설한 편이다. 원음은 조각만 남았다. *"[—] becomes exponentially greater because it cannot do things you know could have a science lab and run experiments"*(01:05~01:15) 해설은 이렇게 받는다. *"요리법을 알려주는 것과 실제로 저녁을 차리는 건 다르죠. (…) 다만 손이 생겼다고 모든 일을 곧바로 잘하는 건 아니에요. 다양한 물건과 환경을 만나도 안정적으로 움직여야 해요."*(01:20~01:38) 위 「유보」 절의 *"손의 정밀도에 측정치가 없다"* 를 해설자가 같은 방향에서 지적한 것이다. 해설이 전하는 *"100만 배"* 상한(우주 · 달 mass driver 포함)은 이 페이지의 *"10배 이상"*(G20)보다 훨씬 크다. ⚠️ 원음이 캡션에 없다.

## 2026-12-22 — 수십억 대, 그리고 *원자는 느리다* (Musk, Tim Pool Show) ([[tech-bridge-elon-musk-tim-pool-already-in-singularity]])

한국어 해설(인터뷰 원음이 ko-orig에 영어 글자로 잡힌 드문 편 — 무캡션 구간 없음, 영어 인용은 원음 ASR 그대로).

- *"there there will be most likely billions of robots."*(03:39~03:42)(10~15년 뒤)
- 브레이크: *"So you've got to build a lot of robots."*(06:04~06:06) *"you've got to solve a crazy number of like 10,000 supply chain issues."*(06:08~06:12)
- 진행자 *"Let SI take over, it'll do it faster."*(06:15) — *"No, it it it has no hands, you know."*(06:17~06:18) *"humans as a meat proxy instead of robot."*(06:28~06:29)
- 내레이션(원음 아님): *"실제로 테슬라는 올해 모델 S와 X 생산을 끝냈습니다. 그 공장 자리는 사람 모양 로봇 옵티머스를 만드는 곳으로 바뀌고 있습니다."*(03:11~03:20)[=Optimus]

로봇이 많아지는 것이 **슈퍼지능의 손** 이 되는 조건이라는 점에서 이 페이지의 *곱셈* 과 이어진다. 손이 없는 동안의 대안으로 *사람을 고기 대리인으로* 쓴다는 표현이 나온다. ⚠️ 테슬라 공장 전환은 내레이션의 말이고 대조하지 않았다.
