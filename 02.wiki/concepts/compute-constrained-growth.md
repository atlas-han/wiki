---
title: Compute-Constrained Growth (성장은 컴퓨팅 배분의 함수)
type: concept
category: theory
tags: [compute, scaling, growth, efficiency, demand, data-center, bubble, openai]
related: [intelligence-as-infrastructure, trusted-throughput, token-roles, sutton-bitter-lesson, training-time-risk, agi-definition, power-shortfall, intelligence-abundance]
first-seen: tech-bridge-altman-agi-superintelligence
sources: [tech-bridge-altman-agi-superintelligence, tech-bridge-altman-astra-hardware, tech-bridge-jensen-huang-g20-agi, tech-bridge-altman-g20-economic-boom, tech-bridge-elon-musk-g20-ai-future, tech-bridge-brockman-agi-era-defender-window, tech-bridge-nadella-copilot-autopilot, tech-bridge-zuckerberg-wang-muse-wonder-cheeky-pint, tech-bridge-musk-spacex-ai-compute-outlook, tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code, tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]
created: 2026-09-06
updated: 2026-11-30
---

# Compute-Constrained Growth (성장은 컴퓨팅 배분의 함수)

**제품 성장이 컴퓨팅을 어디에 배분하느냐로 결정되고, 효율 개선은 수요 증가에 흡수되며, 그래서 컴퓨팅 구축은 "더 많은 자본"이 아니라 "비용을 크게 낮추고 양을 크게 늘리는" 기술 문제라는 [[sam-altman|Sam Altman]]의 진술 묶음.** → [[tech-bridge-altman-agi-superintelligence]] · [[tech-bridge-altman-astra-hardware]]

> ⚠️ 당사자 진술이며 수치 근거가 없다. 같은 날 [[jensen-huang]]의 인프라 프레이밍([[intelligence-as-infrastructure]])과 짝으로 읽는다.

## 성장 = 컴퓨팅 배분

ChatGPT 10억 사용자 도달이 예상보다 늦었느냐는 질문에:

> 저희는 코딩에 집중하기로 결정하면서, **채팅 제품에 투입할 수 있었던 컴퓨팅 자원을 코딩에 재배정**하기로 했습니다. 그래서 놀라운 일은 아니었어요.

진행자: *"성장은 컴퓨팅 자원을 어디에 투자하느냐에 따라 결정되는 거니까요."* — *"**100% 동감입니다.**"*

즉 제품 로드맵이 **컴퓨팅 예산 배분표**다. [[anthropic]]의 Claude Platform 팀이 *"컴퓨팅이 제약이라 포트폴리오"* 라고 한 것과 같은 조건에서 반대 선택(집중)을 한 사례.

## 효율은 수요가 삼킨다

> 저는 컴퓨팅 제약이 완화되기를 항상 바라고 있어요. 더 효율적인 모델을 만들 수 있을 테니까요. (…) **효율성 향상을 찾을 때마다 전 세계 토큰 수요가 계속 급증해서 그걸 다 잡아먹어 버리죠.**

[[trusted-throughput]]이 구매자 쪽에서 *"토큰 단가는 잘못된 최적화 대상"* 이라 했고 [[token-roles]]가 *"더 크고 비싼 모델이 더 나은 선택일 수도"* 라 했는데, 여기서는 공급자가 **효율이 총량을 줄이지 못한다**고 말한다. 세 진술이 합쳐지면 토큰 총량은 어느 층에서도 줄어들 유인이 없다.

## 목표 — 상위 0.001%를 모두에게

> 만약 우리가 전 세계 모든 사람들이 현재 **상위 0.001%의 AI 사용자**만큼 AI를 활용할 수 있기를 바란다고 생각해 보세요. 그러면 *'우리가 컴퓨팅 인프라 구축을 올바른 방향으로 가고 있는 게 아니었구나'* 라고 생각하게 될 겁니다.

*"몇 년 전 매우 야심찬 컴퓨팅 내기(Stargate) (…) 그런 걸 다시 한번 해봐야."* 진행자가 *"더 많은 자본"* 으로 받자:

> 제가 말하려던 건 **인공지능의 비용과 양, 즉 풍요(abundance)를 — 비용은 크게 낮추고 양은 크게 늘릴 것인가** 하는 문제였습니다. 이건 **기술적인 측면에서 한 말이지, 재정적인 측면이 아닙니다.**

예로 든 것 — 자체 칩(진행자: *"아직 개발하지 못한 칩"*), 로봇공학, *"공급망 속도를 높이는 능력."* 3부에서 추론용 맞춤 칩 **Jalapeno**가 언급된다.

## 거품 — 자기 계획이 아니라 세계의 계획

> 저는 **우리 회사의 컴퓨팅 구축 계획은 걱정하지 않습니다. 오히려 전 세계의 컴퓨팅 구축 계획이 걱정됩니다.** (…) 무작위로 새로운 **네오클라우드**가 생겨나고, 내년에 엄청난 규모의 컴퓨팅 시설을 구축하겠다고 주장하는 사람들이 있는데, 그들이 감당할 **수익이나 구매자가 없다**고 생각합니다.

역설이 명시된다 — *"만약 저희가 **컴퓨팅 비용을 대폭 낮추고 효율성을 높이는 데 성공**한다면, 모든 호황기에 흔히 발생하는 어리석은 재정적 결정을 내린 사람들이 있을 수 있습니다."* 즉 한쪽의 효율 성공이 다른 쪽의 고가 구축을 좌초시킨다. 전염(contagion)은 인정한다 — *"경제 전체가 붕괴된다면 (…) 약정한 컴퓨팅 자원을 자신 있게 지불하는 데 어려움."*

## 판매자의 시각과 나란히

같은 날 [[tech-bridge-jensen-huang-g20-agi|Jensen Huang]]:

> 1기가와트는 약 **500억~600억 달러** (…) **2020년대 말까지 100기가와트**.

Huang은 그 규모를 *"전 세계에 필요한 지능을 생산"* 하기 위한 것으로, Altman은 그 규모의 일부를 *"비용을 고려하지 않고 (…) 누군가는 더 높은 가격을 지불할 것이라고 생각"* 하는 것으로 본다. 그리고 Huang이 파는 **대체 가능성(fungibility)** 이 Altman의 **맞춤 칩**과 정확히 반대 방향이다. ⚠️ 두 시각을 해소하지 않는다 — 각자의 위치와 정렬돼 있다.

## 위키에서의 좌표

- [[sutton-bitter-lesson]] — *"컴퓨트가 이긴다"* 의 경제 측면. 이 페이지는 컴퓨트가 이기는 세계에서 **컴퓨트 자체가 희소 자원**이 된 상태를 기술한다.
- [[training-time-risk]] — 안전을 위해 컴퓨팅을 **실행에서 감시로** 재배분한 사례. 성장이 컴퓨팅 배분의 함수라면 안전도 그렇다.
- [[agi-definition]] — Altman의 *"기하급수적 증가 추세는 계속"* 이 이 페이지의 수요 측 전제다.

## 수요의 크기 — 토큰 외삽 (2026-09-07 추가)

G20에서 Altman이 *"효율은 수요가 삼킨다"* 에 **숫자를 붙였다.** → [[tech-bridge-altman-g20-economic-boom]]

| 시점 | 최다 사용자 | 평균적인 사람 |
|---|---|---|
| 2020년 초 | OpenAI 직원, **월 10만 토큰** | 사실상 0 |
| 2026년 중반 | **월 수천억 토큰** | **월 10만 토큰** |
| +6년 반 (외삽) | ⚠️ 미확정 | **월 1,000억 토큰** |

> **6년 반 만에 수백만 배 증가**한 거죠.

> **효율성 면에서 큰 성과를 거두더라도 훨씬 더 많은 인프라를 구축해야 할 것입니다.** 우리가 이것이 매우 비싼 상품이 되는 것을 원하지 않는 한 말이죠.

즉 이 페이지의 *"효율은 수요가 삼킨다"* 가 **관찰에서 계획 전제로** 바뀐다. ⚠️ 단 외삽 방식이 *"순진하게(naively) 다시 예측"* 이라고 본인이 말한 그대로이고, **최다 사용자 수치는 발화 중 세 번 바뀌어 채택하지 않는다.**

그리고 Altman이 그 단위를 스스로 부정한다 — *"**저는 여기서 토큰이라는 단위를 정말 싫어합니다. 어리석은 단위이고 아무도 신경 쓰지 않아야 하지만**, 그냥 지능 수준을 나타내는 약어로."* [[intelligence-as-infrastructure]]에서 [[jensen-huang]]이 같은 회의에서 토큰을 *상품 단위*로 굳히는 것과 나란히 둔다. → [[token-roles]]

## 물리적 상한 — 전력 (2026-09-07 추가)

이 페이지는 컴퓨팅을 **배분의 문제**로 다뤄 왔다. [[elon-musk]]가 그 정의역에 물리적 천장을 놓는다 — AI 칩 생산 연 **40~50%** vs 중국 외 가용 전력 연 **10~20%**, *"2027년 최소 15 GW 부족"*.

세 진술이 하나의 그림이 된다: **수요는 효율로 줄지 않고**(Altman) · **공급은 GW당 수백억 달러가 들며**(Huang) · **그래서 결손이 남는다**(Musk). → [[power-shortfall]]

## ⚠️ 유보

- *"효율을 수요가 삼킨다"* 는 관찰이지 법칙이 아니다 — 소스에 기간·수치가 없다.
- 상위 0.001%의 사용량이 얼마인지, 그것을 모두에게 주려면 몇 배가 필요한지 계산은 없다.
- OpenAI가 컴퓨팅 공급자가 될 가능성은 *"당분간은 아닐 것"* — 진행자는 *"내부 논의 중이며 미결"* 로 읽는다.

## References

- [[tech-bridge-altman-agi-superintelligence]] — first-seen
- [[tech-bridge-altman-astra-hardware]] · [[tech-bridge-jensen-huang-g20-agi]]
- 관련: [[intelligence-as-infrastructure]] · [[trusted-throughput]] · [[token-roles]] · [[sutton-bitter-lesson]] · [[training-time-risk]]

## 컴퓨트보다 먼저 묶는 것이 있다 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

이 페이지는 컴퓨트를 **성장의 제약**으로 다뤄 왔다. [[greg-brockman|Greg Brockman]]은 그 제약을 인정하면서 **순위를 뒤집는다.**

제약은 그대로 인정된다:

> 저는 우리가 **이미 시장에서 보고 있는 수요를 컴퓨트가 따라잡기 어려운 세상**에 있다고 생각합니다. … **이 모델들의 날것의 잠재력과 역량을 모두에게 확장하는 것이 매우 어려울 것**이라고 봅니다. (02:26~02:40)

> 그러니까 **모델은 충분히 강력해지거나 속도를 유지할 텐데, 모두에게 감당 가능한 방식으로 닿게 하는 것은 어렵겠군요. 모두에게 서비스할 컴퓨트가 없을 테니까요.** (02:54~03:12)

⭐ **그런데 병목의 순위가 다르다:**

> 그것들[안전·보안·정렬]이 실제로 **진보의 병목에 가까워지거나** … **제 머릿속에서는 컴퓨트보다 오히려 그 제약들**이고, **컴퓨트는 해낼 수 있다고 생각합니다.** (03:24~03:41)

→ [[pacing-the-frontier]]

**이 페이지가 [[power-shortfall]]·[[intelligence-as-infrastructure]]와 함께 그려 온 그림에 반례가 아니라 상위 제약이 붙는다.** 컴퓨트 부족이 사라진다는 말이 아니라, **역량 성장의 속도를 실제로 정하는 것은 다른 것**이라는 주장이다.

그리고 화자는 **분배 쪽**을 별도 문제로 세운다 — *"그 힘과 혜택과 권한 부여를 모두에게 분배하는 것 — 그게 사람들이 과소평가하고 있는 엄청난 도전 과제"*(02:40~02:54). **역량과 접근이 분리되는 구도**이고, 이것이 [[defenders-window]]의 *"차별적 접근"* 논지와 같은 뿌리다.

> ⚠️ **당사자 진술이고 수치가 없다.** 그리고 **화자는 컴퓨트를 대규모로 조달하는 회사의 사장**이다 — *"컴퓨트는 해낼 수 있다"* 는 그 위치에서 읽어야 한다. 같은 대담에서 진행자가 **데이터센터 규제**를 가장 강하게 밀어붙인다(→ [[a16z]] · [[ben-horowitz]]).

→ [[tech-bridge-brockman-agi-era-defender-window]] · [[greg-brockman]] · [[pacing-the-frontier]] · [[defenders-window]] · [[power-shortfall]]

## 하이퍼스케일러의 판단 규칙 — 추론 매출 대비 훈련 R&D (2026-09-29 · [[tech-bridge-nadella-copilot-autopilot]])

[[satya-nadella|Satya Nadella]]([[microsoft|Microsoft]])는 *"과잉 구축과 과소 구축 중 무엇이 더 큰 위험인가"* 에 **완벽한 선은 없다**(*"there will never be a way … to say there's a perfect line of under build over build"*, 21:06~21:13)고 답하고, 대신 **회계 규칙**을 준다 — *"inference has to dominate because otherwise … what are you training for?"*(22:58~23:01), 훈련은 매출의 일정 비율인 R&D(*"Is it 10? Is it 15? Is it 20?"*, 23:09~23:11), *"the laws of physics of the income statement"*(23:29~23:34). → [[inference-revenue-training-rnd]]

- **이 페이지의 "거품 — 자기 계획이 아니라 세계의 계획"과 같은 구조** — *"we feel pretty confident about our compute ramp, and others will … decide on what compute ramp they want"*(22:49~22:53), 남들은 *"catching up"*, MS는 *"a more gradual ramp"*(22:24~22:28). ⚠️ Altman과 Nadella **둘 다 거품의 위험을 남에게** 둔다.
- **성장의 척도가 다르다** — Altman은 **컴퓨트 배분**이 성장을 정한다고 했고, Nadella는 **확산**(*"the market is still a lot more concentrated. It's about the hit app"*, 20:53~21:00)과 **실질 GDP**(21:17~21:25)를 척도로 둔다. 컴퓨트가 모자라다는 말은 하지 않는다.
- ⚠️ 10·15·20%는 **질문형**이고 MS 자신의 비율은 말하지 않는다. *"whether that will be a linear line, I don't know"*(21:28~21:29).

## 결과보다 앞선 수표 — Meta (2026-10-22 · [[tech-bridge-zuckerberg-wang-muse-wonder-cheeky-pint]])

원음(Zuckerberg · Wang, 문장별 화자 미확정): *"be radically behind if you wa[it] to see if things are working"* · *"We haven't seen the models yet. (…) we're going to write this check for (…) [?] billion or [?] billion. I'm like, You sure this is going to work?"* · *"the whole exec team scared"*(08:14~08:52). 해설: *"결과를 확인하고 투자 규모를 조금씩 늘리는 방식으로는 필요한 시점에 컴퓨터가 준비되지 않는다"*, 금액 *"1천억 달러가 넘는"*(⚠️ 원음에서 숫자 누락). 근거는 *"vibe report"* 와 *"some plots"* 였다는 자기 진술이 붙는다.

## 수요 쪽 두 가지 — 에이전트의 대역폭, 그리고 "rent out several times over" (2026-10-30 · [[tech-bridge-musk-spacex-ai-compute-outlook]])

[[elon-musk|Musk]](설명란 · 태그 근거)의 발언에서 수요 논리 두 개가 나온다.

- **에이전트가 통신을 먹는다** — *"AI or ASI agents will (…) even on a per agent basis use far more bandwidth than a person and there will be far more agents than there are people."*(02:14~02:27) 3~5년 안에 대역폭 수요가 1,000배라고 한다 → [[starlink]]. 위 「수요의 크기 — 토큰 외삽」과 같은 모양이다(에이전트 수 × 에이전트당 사용량). 이번엔 대상이 **연산이 아니라 대역폭**이다.
- **임대 초과 수요** — *"hounded relentlessly by (…) every hyperscaler and by (…) dozens of smaller companies (…) to rent more of our compute"*(05:43~05:56), *"we could rent out our compute several times over if we said yes to everyone"*(06:00~06:03). 화자는 이것을 **SpaceX ARR 2027년 말 5,000억~1조**(06:06~06:21)로 잇는다.

⚠️ 위 「판매자의 시각과 나란히」의 원칙이 그대로 적용된다. 화자는 컴퓨트를 **빌려 주는 쪽**이다. *"several times over"* 는 고객 이름 · 계약 · 가격이 없는 일화이고, ARR 전망에는 통화 단위 · 계산이 없다.

## 2026-11-28 — GPU가 아니라 CPU가 모자랐다 ([[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]])

이 페이지의 소스들은 추론용 컴퓨팅(GPU · 전력)을 말한다. [[anthropic|Anthropic]] 플랫폼 팀의 사례([[katelyn-lesse|Katelyn Lesse]] 인터뷰의 한국어 해설, 내레이션 전달)는 그 **앞단** — 인증 · 토큰화 · 과금 · 안전 검사를 하는 API 층의 CPU가 병목이 된 경우다.

- *"케이틀린은 커리어 내내 CPU는 돈만 내면 얼마든지 늘릴 수 있는 자원이었다고 말합니다. 그런데 처음으로 클라우드의 CPU를 더 달라고 하는 일이 어려운 대화가 됐습니다."*(01:03~01:12) ⚠️ *클라우드의 CPU* 가 Claude용인지 cloud인지는 판독하지 못했다.
- 수요의 출처: *"광고를 보고 바로 API를 붙이는 사람은 없겠지만 앱을 깔아보는 사람은 많고 그 요청도 전부 이 API를 지납니다."*(00:58~01:03)
- 작은 최적화로는 모자랐다: *"다른 리전을 늘리고 작은 효율과 인프라 최적화도 찾았습니다. 그래도 부족했습니다."*(01:12~01:17)
- 그래서 고른 것이 언어 교체였다: *"결국 한 엔지니어가 말을 꺼냈습니다. 완전히 다른 걸 해 보자고. 러스트를 써 보자고요."*(01:18~01:21)

*효율 개선은 수요에 흡수된다* 는 이 페이지의 명제와 나란히 읽힌다 — 자원을 더 사는 길이 막히자 재작성이 선택지가 됐고, 구현이 싸져서 그 선택을 감당할 수 있었다는 설명이다. ⚠️ 한 회사의 한 층 이야기다. → [[rust]]

## 2026-11-30 — 개인의 토큰은 남고, 연구의 컴퓨트는 정해져 있다 (Thariq Shihipar) ([[tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]])

[[thariq-shihipar|Thariq Shihipar]]의 Latent Space 대담을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 대담 원음 열두 곳 약 6분 25초 — 영상의 51%가 무캡션). 한 편 안에 서로 다른 두 층의 말이 있다.

- 개인 쪽: *"200달러 요금제를 두 개나 쓰는데 한도에 걸린적이 한 번도 없답니다. 토큰은 병목이 아니라는 거죠."*(00:00~00:04) *"정리하면 토큰은 남고 진행도 충분합니다. 모자란 건 야망 그리고 모델과 함께 일하는 방식입니다."*(06:01~06:06) ⚠️ *진행도* 는 판독하지 못했다(*지능도* 로 읽힐 만함).
- 연구 쪽: *"그는 누구에게나 컴퓨터 예산은 정해져 있다고 말합니다. 그걸 어디에 쓰고 쉬면 되죠."*(11:30~11:33)[=컴퓨트 예산으로 보인다] ⚠️ 끝 문장은 판독하지 못했다.

이 페이지의 주장(성장은 컴퓨트 배분의 함수)과 부딪히지 않는다 — 한 사람이 200달러 요금제 둘로 한도에 닿지 않는다는 말과 연구소의 실험 예산이 한정돼 있다는 말은 규모가 다르다. ⚠️ 다만 *한도에 걸린 적이 없다* 는 한 사람의 사용 경험이고, 요금제 이야기의 본문(05:36~06:01)은 무캡션이다.
