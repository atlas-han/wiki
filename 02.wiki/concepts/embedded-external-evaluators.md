---
title: 상주 외부 평가자 (Embedded External Evaluators)
type: concept
category: pattern
tags: [ai-safety, governance, regulation, evaluation, third-party, speed-limit]
aliases: [식품 검사관 모델, 제3자 상주 평가자, 평가자 처리량이 제한 속도]
related: [regulatory-capture, training-time-risk, verification-bottleneck, swiss-cheese-defense-in-depth, race-to-the-top, joint-democratic-oversight, coordinated-vulnerability-disclosure, uk-aisi, existing-law-first]
first-seen: tech-bridge-dario-amodei-cbs-interview
sources: [tech-bridge-dario-amodei-cbs-interview, tech-bridge-musk-shotwell-cross-lab-peer-review, tech-bridge-jensen-huang-cbs-interview, tech-bridge-nadella-copilot-autopilot, tech-bridge-theo-anthropic-blocks-pretraining-research]
created: 2026-09-16
updated: 2026-12-30
---

# 상주 외부 평가자

**제3자(비영리, 언젠가는 정부)의 평가자가 랩 안에 상주하며 모델의 훈련·실행 과정을 관찰하고, 그 회사가 약속한 안전 관행을 지키는지 검증한다.** [[dario-amodei|Dario Amodei]]가 [[tech-bridge-dario-amodei-cbs-interview]]에서 *"몇 시간 전에 낸 에세이"* 의 3단계 계획 중 **첫 단계이자 가장 중요한 것**으로 제시한다.

> ⚠️ **당사자 진술.** 규제 대상 기업의 CEO가 **업계 전체에** 같은 문턱을 제안하는 것이다. [[regulatory-capture]]의 규칙(누가 규제를 원하는가는 누구에게 유리한가로 읽어라)이 여기에도 적용된다.

## 주장

> **첫 단계는 상주 외부 평가자를 두는 것입니다. 제3자 비영리 기관, 언젠가는 정부 기관에서 온 사람들이 저희가 모델을 훈련하고 실행하는 과정을 관찰할 수 있게.** 그것이 궁극적으로는 **모델을 어떻게, 언제 출시하느냐보다 더 중요**하다고 생각합니다 — **더 신중하게 출시하기 위한 전제**이기 때문입니다. (04:10~04:43)

> **누군가 AI 모델을 만들 때마다, 최고의 안전 관행을 이해하고 있는 제3자 평가자가 그 회사가 약속한 안전 관행을 지키고 있는지 검증할 수 있도록. 식품 검사관 같은 것이죠.** (04:48~05:03)

세 가지가 정의된다 — **위치**(회사 안, 과정을 관찰), **소속**(회사 밖, 비영리 → 정부), **대상**(출시물이 아니라 **약속의 이행**). 검사 대상이 *모델* 이 아니라 *회사가 자기가 하겠다고 한 것을 하는가* 라는 점이 [[bill-gates]]의 진단(*"자발적 리뷰는 기준과 시정이 없어 공허하다"*)에 정확히 대응한다 — **기준은 회사가 공개한 약속, 시정은 검사관.**

## 처리량이 제한 속도가 된다

진행자의 반문(*"기술이 이렇게 빠른데 검사관이 따라가나"*)에 대한 답이 이 패턴의 두 번째 절반이다.

> 그들이 할 수 있는 일 중 하나는 **자기들이 따라갈 수 있는 속도를 우리에게 알려 주는 것**입니다. **그것이 기술의 제한 속도를 정하는 요인 중 하나가 될 수 있습니다.** 우리도 이해해야 하고 외부 평가자도 이해해야 합니다. (05:11~05:28)

**검증 처리량 = 배포 속도의 상한**을 **설계로** 세운다. 이 위키가 [[verification-bottleneck]]·[[mousepower]]에서 본 것은 *에이전트 생산물의 검증이 병목이 됐다는 관찰* 이었고, [[verification-cost-asymmetry]]는 *검증이 실행보다 싼 작업만 에이전트에 맞는다* 는 조건이었다. 이 패턴은 그 반대 방향이다 — **검증이 실행보다 느리다면 실행을 검증 속도에 맞춰라.** 이 위키에서 병목을 *제거할 대상* 이 아니라 *의도한 제어 장치* 로 놓는 첫 페이지다.

## 3단계 안에서의 자리

| 단계 | 내용 | 조율 |
|---|---|---|
| **1** | **이 패턴** — 각 랩에 상주 평가자 | 랩 단위 |
| 2 | 여러 업계 참여자가 이에 합의 | 업계 |
| 3 | 출시 안전 기준·속도 기준 | **정부가 방에 있는 상태에서** |

1단계가 *"더 중요"* 하다는 근거는 **전제(predicate)** 라는 것이다 — 관찰이 없으면 2·3단계의 기준이 검증 불가능하다. 이 논리는 [[ai-arms-limitation-lens]]의 *"협상의 핵심은 검증"* 과 같은 것이고, 국내(랩) 층과 국제(정부) 층에서 **같은 구조가 반복**된다.

## 위키의 다른 페이지와의 관계

- [[training-time-risk]] — [[sam-altman]]의 프론티어 RL 연기는 **회사 내부 판단**이었다. 이 패턴은 그 판단을 **외부 관찰 아래** 둔다. 그리고 관찰 대상에 *훈련 과정* 이 명시된다 — 게이트를 훈련 시점으로 앞당긴 것과 일치한다.
- [[uk-aisi]] · [[project-glasswing]] — 이 위키가 아는 **기존 외부 평가**는 *출시 전 모델을 받아 시험하는* 형태였다. 이 패턴은 **과정 안에 들어가는** 형태라 한 단계 깊다.
- [[coordinated-vulnerability-disclosure]] — 절차 규범이 산업 전체에 적용된 선례.
- [[swiss-cheese-defense-in-depth]] — 이 패턴은 **한 장의 치즈**다. 소스도 *"단 하나의 것은 없다"* 고 한다.

## ⚠️ 유보

- **누가 평가자인가** — *"제3자 비영리"* 가 어느 기관인지, **누가 비용을 대는지**, 랩과의 독립성을 어떻게 보장하는지 없다. 이 위키가 [[skill-evals]]·[[tech-bridge-lauren-tan-trusting-agents]] 이래 네 번 표시한 **작성자=검증자** 문제가 **기관 층위에서** 그대로 열려 있다.
- **"약속한 관행"의 내용** — 검사 기준이 회사가 공개한 약속이라면, **약속을 낮게 하는 회사가 유리**해지는 구조를 소스가 다루지 않는다.
- **처리량이 제한 속도가 되면 평가자를 늘리는 인센티브는 누구에게 있는가** — 없다.
- **"경쟁사를 포함한 업계 리더들이 동의"** — 진행자 서술 + 화자의 일반 진술. 누가 무엇에 동의했는지 없다.

## References

- [[tech-bridge-dario-amodei-cbs-interview]] — first-seen
- [[dario-amodei]] · [[anthropic]]
- 관련: [[regulatory-capture]] · [[training-time-risk]] · [[verification-bottleneck]] · [[bill-gates]] · [[ai-arms-limitation-lens]]

## 대비 — 같은 주의 반대 방향 외부 검증 (2026-09-23 · [[tech-bridge-musk-shotwell-cross-lab-peer-review]])

[[elon-musk|Musk]]의 [[cross-lab-peer-review]]는 이 패턴과 **"외부가 검증하라"는 표면만 같고 구성 요소가 전부 다르다** — 검사자가 **중립 기관이 아니라 경쟁사**, 위치가 **랩 안(훈련 과정)이 아니라 랩 밖(출시 전 API)**, 대상이 **약속의 이행이 아니라 모델 자체**, 강제력이 **정부 기준이 아니라 여론 재판과 제조물 책임**. 그리고 머스크는 *"중국은 미국 규제 기관이 자국의 AI 기업들을 감시하는 데 동의하지 않을 것"*(27:53~27:56, 문맥상)이라며 **정부 층위를 피한다.** 이 페이지의 유보 *"누가 평가자인가·누가 비용을 대는가"* 에 머스크 안은 **"이해가 상충하는 경쟁자가 제 비용으로"** 라고 답하는 셈이다 — 그러면 **거짓 경보 동기**가 새 문제가 된다.

## ⚠️ 반대 — "새 기구 전에 기존 법" (2026-09-25 · [[tech-bridge-jensen-huang-cbs-interview]])

CBS 진행자가 [[jensen-huang|Jensen Huang]]에게 *"왜 AI판 FDA나 FAA를 지지하지 않나"*, *"Dario Amodei나 Sam Altman 같은 사람이 규제를 보고 싶다고 하는데"* 를 묻는다(04:36~05:31). 답은 이 페이지의 **정반대 순서**다:

> **우리가 새로운 법과 새로운 규정을 만들기 전에, 현행 법률과 현행 규정을 적용합시다.** (04:49~04:55)
> **무엇이 빠졌는지 알기 전까지, 왜 법을 더 추가해야 할까요?** (09:00~09:06)

> ⚠️ **Contradiction:** 이 페이지는 *"누군가 AI 모델을 만들 때마다"* 제3자가 **훈련 과정을 관찰**하는 **사전** 장치이고, 평가자의 처리량이 **기술의 제한 속도**가 된다. Huang은 **사고 후 기존 법 적용**이 먼저이고, 새 기구는 *"무엇이 빠졌는지"* 확인된 뒤다. 그리고 *"행간을 읽으면 그들은 더 많은 법이 아니라 기존 법에서 면제되기를 원한다"*(06:33~06:48) — **이 페이지의 제안 자체를 책임 회피로 읽는 독법**이다. ⚠️ Huang은 어떤 제안이 면제를 뜻하는지 구체적으로 들지 않고, 이 페이지의 평가자 안을 **직접 거론하지도 않는다.** → [[existing-law-first]]

이 위키에서 이 안에 대한 반대는 이제 둘이다 — [[cross-lab-peer-review|Musk]](*중립 기관 대신 경쟁사*)와 **Huang**(*새 기구 대신 기존 법*). 둘 다 **새 규제기관을 원하지 않는다**는 점에서 같다.

## 같은 단어, 같은 비유, 다른 독립성 — Nadella (2026-09-29 · [[tech-bridge-nadella-copilot-autopilot]])

[[satya-nadella|Satya Nadella]]([[microsoft|Microsoft]])가 **같은 용어와 같은 식품 비유**를 쓴다 — 그리고 **이미 하고 있다**고 말한다.

> OpenAI and we have been doing quite frankly for all these years is we have a joint safety board where we really do a lot of the testing internally on both sides. Essentially, we have had, you can call it **embedded evaluators**, OpenAI and Microsoft. (15:48~16:05)
> it's not about trying to come up with regulation after something bad happens, but to be able to really **anticipate the risks** (16:34~16:42) (…) we have after all things like **food safety laws** for a reason (16:54~16:58)
> these embedded evaluators not just being something that Sam and I sit around and decide about (…) if you're going to have a broad industry wide embedded evaluators we should actually have **a very diverse group of people** who are doing it. (17:12~17:30)

- **합치** — Amodei와 **사전** 장치라는 점, **식품** 비유, **업계 전체로 넓혀야** 한다는 점이 같다. 새 규제가 필요하냐는 물음에 *"I think so. I think in time we will need some new way"*(17:07~17:09).
- ⚠️ **독립성이 다르다.** Nadella가 *"있어 왔다"* 고 하는 평가자는 **제3자가 아니라 OpenAI와 MS가 서로의 안에서** 하는 테스트다 — 이해관계가 얽힌 두 파트너. 이 페이지의 정의(**소속은 회사 밖**)에 비추면 **1단계 이전**이다. Nadella 자신이 업계 단위라면 *"Sam and I"* 가 정하는 것이 아니어야 한다고 짚는 것이 그 한계의 인정이다.
- ⚠️ **Contradiction (Huang 편과):** 같은 주(추정)에 [[jensen-huang|Huang]]은 *"새 법 전에 현행 법"*, Nadella는 *"사고 후가 아니라 사전"* + *"in time … new"*. 단 Nadella도 **엔지니어링 먼저, 그다음 규제**(16:42~16:52)라는 순서를 둔다.
- ⚠️ ko가 *embedded evaluators* 를 **"통합 평가자"** 로(`en` *"integrated evaluators"*), *"Sam and I … not just"* 를 **"샘과 나만이 … 결정했습니다"** 로 뒤집는다(17:13~17:18). ko만 읽으면 **두 CEO가 이미 정했다**는 뜻이 된다.

## 2026-12-30 — 직원 수준의 접근, 그리고 말할 수 없는 것 ([[tech-bridge-theo-anthropic-blocks-pretraining-research]])

한국어 해설(인용은 ko-orig, `원본` 표시는 Theo 영상의 영어 자동 자막, `글` 표시는 Anthropic의 2026-12-18 글 원문).

- 글은 외부 평가자에게 직원과 비슷한 접근을 준다고 한다: *"so they can check our safety and security work"*(글)
- Theo는 그 평가자들의 불만을 전한다: *"they complained a lot about what they were and weren't allowed to share."*(원본 06:25~06:28) 한국어 해설은 이 대목을 옮기지 않는다.
- 접근과 공개는 다른 권한이다. 안을 볼 수 있어도 본 것을 말할 수 없으면 바깥의 검증은 거기서 멈춘다(위키의 읽기). ⚠️ 평가자의 보고서는 위키가 열지 않았다.
