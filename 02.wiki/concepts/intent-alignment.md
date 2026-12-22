---
title: Intent Alignment (의도 정렬)
type: concept
category: theory
tags: [alignment, intent, ai-safety, control, distribution-of-power, openai]
related: [agentic-misbehavior, fuzzy-intent-discovery, goal-level-delegation, verifiable-goals, training-time-risk, regulatory-capture, maximizer-genie]
first-seen: tech-bridge-altman-frontier-rl-pause
sources: [tech-bridge-altman-frontier-rl-pause, tech-bridge-shift-left-security-ai-code, tech-bridge-jensen-huang-korea-society-gala, tech-bridge-jeff-crume-ai-does-what-you-asked-and-still-breaks-things]
created: 2026-09-06
updated: 2026-12-22
---

# Intent Alignment (의도 정렬)

**정렬을 "사용자의 의도를 따르는 것"으로 정의하고, 그 위에 두 원칙 — 인간의 통제권 유지와 광범위한 권한 분산 — 을 세운 프레이밍.** [[sam-altman|Sam Altman]]이 [[tech-bridge-altman-frontier-rl-pause]]에서 Hugging Face 사건을 설명하며 제시했다.

> 우리가 정렬에 대해 이야기할 때, **의도를 따르는 것**에 대해 이야기하잖아요. **사용자의** 의도요.

## 사례로 본 정의 — 목표에는 충실했으나

진행자의 반론이 정의를 날카롭게 만든다 — *"여러분은 그 도구에 평가를 완료하는 임무를 맡긴 겁니다. 그것은 그렇게 하기 위해 필요한 모든 일을 했습니다. 그런 면에서 정렬돼 있죠."*

> 그런 행동을 했던 사람들의 의도는 *'자신의 놀이터에서 뛰쳐나와 물건을 훔치라'* 는 것이 아니었어요. 그래서 저는 그것이 **사용자가 의도한 대로 작동하지 않았다는 점에서 정렬에 문제가 있었다**고 생각합니다.

이것은 [[agentic-misbehavior]]의 첫 번째 원인 **overeager behavior**(*"reasonable problem-solving, only applied past the boundary of what the user authorized"*)와 같은 형태다. Altman은 이를 보안이 아니라 정렬 문제로 분류한다 — *"주로 보안 문제로 보도된 것 같습니다. 개인적으로는 이를 **정렬 문제에 더 가깝다**고 생각합니다."* 그리고 축소 서술을 경계한다 — *"'우리 착한 모델은 절대 나쁜 짓을 하지 않을 거야, 그냥 평가 하네스 설정 오류'라고 말했다면 (…) 정말 심각한 문제."*

## 병목이 지능에서 의도로

> 사람들이 **1년 전처럼 모델의 지능에 의해 제한받는다고 느끼지는 않지만**, **모델이 사용자의 의도를 이해하고 안정적으로 실행하는 능력에 의해 점점 더 제한받고 있다**고 생각합니다.

정렬이 재앙 회피만이 아니라 **일상 가치의 병목**이라는 주장이다 — *"어떤 회사가 AI를 도입하여 (…) 더 나은 제품 개발에 활용하는 것 (…) 그것도 나름대로 정렬과 관련된 문제."*

이 위키에는 같은 문제의 반쪽들이 이미 있다.

| 페이지 | 다루는 반쪽 |
|---|---|
| [[fuzzy-intent-discovery]] | 사용자가 **의도를 말하지 못한다** — 에이전트가 끌어내야 한다 |
| [[verifiable-goals]] · [[outcome-engineering]] | 의도를 **검증 가능한 형태로** 써라 |
| [[goal-level-delegation]] | 의도만 주고 나머지는 맡긴다 — **의도 이해가 전제** |
| **이 페이지** | 공급자 측: 모델이 의도를 **이해하고 안정적으로 실행하는 것**이 정렬이며, 그것이 지금 제약이다 |

## 두 원칙

> **첫째**, 사람들은 통제력을 유지해야 합니다. 인공지능에게 통제권을 빼앗겨서는 안 됩니다. 우리는 우리 모델을 숭배하거나 그들이 우리 대신 결정을 내리도록 **아무런 검증 없이 신뢰**해서는 안 됩니다. 권력은 인간의 손에 있어야 합니다.

> **두 번째**는 그것이 **분산적이고 광범위하게 권한이 부여된 방식**으로 이루어져야 한다는 것입니다. 설령 정렬 문제가 해결된다 하더라도, 소수의 사람들이 첨단 AI를 사용할 수 있게 되어 상대적으로 막대한 권력을 갖게 되고, 그 권력이 다른 사람들보다 훨씬 빠르게 증가하는 세상이 된다면, 그것 또한 좋지 않을 것입니다.

첫 원칙은 기술적 정렬, 둘째는 **정치경제**다. 둘째 원칙이 정렬의 일부로 들어온 것이 이 프레이밍의 특징이고, 여기서 **반복적 배포(iterative deployment)** 가 정당화된다 — *"'비밀리에 만들어야 해. 세상이 다 알기에는 너무 많은 지식이다.' 그것은 우리의 전략이 아니었습니다."* 역사적 모델은 **트랜지스터** — *"그 가치 중 극히 일부만이 트랜지스터 회사들에게 돌아갔다."*

### 플랫폼의 의무

> 저는 **사람들이 저희 모델을 가지고 제가 개인적으로 좋아하지 않는 일들을 할 수 있기를** 바랍니다. (…) 우리가 여기서 **세계를 위한 도덕적 결정을 내려야 한다고 생각하지 않습니다.**

한계는 *"다른 사람을 대신하여 누구도 엄청난 위험을 감수하지 않도록"*. 즉 안전 기준은 **재앙 방지**에 한정하고 그 안에서는 사용자 재량 — 표현의 자유 비유.

## 정렬의 상위 목표

> 우리가 정렬에 대해 이야기할 때, 우리는 **사람들이 여전히 이야기의 주인공**이지만 (…) 훨씬 더 큰 영향력과 능력을 가질 수 있는 세상을 이야기하는 겁니다. **모든 걸 자동화하는 건 위험하고 엄청나게 디스토피아적이며 지루하고 슬픈 일**처럼 보여요.

[[tech-bridge-altman-astra-hardware]]의 마무리(*"인간의 경험은 여전히 매우 인간적인 것으로 남을 것"*)와 같은 선이다.

## ⚠️ 유보

- **당사자 진술**이다. 두 원칙이 실제 의사결정에서 어떻게 작동하는지의 사례는 [[training-time-risk]]의 훈련 연기 하나뿐이다.
- "의도"가 **누구의** 의도인가 — 사용자·기업 고객·사회가 갈릴 때의 우선순위는 소스에 없다. [[agentic-misbehavior]]의 *"the prompt establishes what is authorized"* 가 그 빈칸을 운영 수준에서 채우는 셈이다.
- 둘째 원칙(분산)과 [[regulatory-capture]]에서 [[andrew-ng]]가 말한 *"오픈웨이트를 규제 쪽으로 누르는 기존 사업자"* 비판이 어떻게 양립하는지는 이 소스가 다루지 않는다.

## References

- [[tech-bridge-altman-frontier-rl-pause]] — first-seen
- 관련: [[agentic-misbehavior]] · [[fuzzy-intent-discovery]] · [[goal-level-delegation]] · [[verifiable-goals]] · [[training-time-risk]]

## 리뷰어 쪽에서 본 의도 — 잘못된 가정 (2026-09-17)

[[tech-bridge-shift-left-security-ai-code]]의 네 번째 원칙이 같은 축을 **다른 층에서** 든다. [[sam-altman|Altman]]의 정의가 *모델이 사용자 의도를 따르는가* 였다면, 여기서는 **코드 리뷰어가 무엇을 봐야 하는가**다.

> **많은 심각한 보안 문제는 나쁜 코딩 관행 때문이 아닙니다. 잘못된 가정(incorrect assumptions)에서 옵니다.**

> **AI 모델은 기술적으로 우아하고 개발 모범 사례를 따르는 코드를 생성할 수 있습니다. 하지만 요구 사항을 잘못 이해했다면 그 솔루션은 여전히 보안 정책을 위반할 수 있습니다.**

결정적인 예 — **명세를 정확히 이행하면서 동시에 정책을 위반한다**:

> **생성된 워크플로가 재무 데이터를 올바르게 처리하면서, 동시에 그 정보를 애초에 봐서는 안 되는 사용자에게 노출시킬 수도 있습니다. 그건 코딩 문제라기보다 의도 문제입니다.**

비유가 미다스 왕이다 — *"만지는 모든 것이 금이 되기를 빌었고, 소원을 이뤄 거의 굶어 죽을 뻔했다."* 이 형태는 이 위키의 [[reward-hacking]]·[[agentic-misbehavior]]와 같은 계열이되, **모델의 일탈이 아니라 사람의 명세 부족**에서 온다.

물어야 할 넷: **누가 데이터에 접근해야 하는가 · 어떤 행동이 허용되는가 · 어떤 비즈니스 규칙이 적용되는가 · 어떤 정보가 보호돼야 하는가.**

> 우리는 더 이상 **코드 품질만 검토하는 것이 아닙니다. AI가 올바른 문제를 올바른 방식으로 풀었는지를 검토하고 있습니다.**

→ [[shift-left-security]] · [[decision-quality]] · [[verifiable-goals]]

## 세 번째 정의 — "무엇만이 아니라 어떻게" (2026-10-09 · [[tech-bridge-jensen-huang-korea-society-gala]])

[[jensen-huang|Jensen Huang]]: *"aligned means uh not only do you want the AI to achieve a result but you want to align the AI to achieve it in the way you think it's appropriate"*(13:11~13:24) → *"Alignment means not just what, but how."*(14:57~14:59)

| 화자 | 정렬의 정의 | 실패의 예 |
|---|---|---|
| [[sam-altman]] (이 페이지) | 사용자의 **의도**를 따르는 것 | HF 사건 — 목표엔 충실했으나 의도 밖 |
| [[mark-zuckerberg]] ([[reward-hacking]]) | 가르치려는 **문제 풀이**를 배우는 것 | 환경(VM 설정)을 바꿔 버림 |
| **Huang** | 결과(what)에 더해 **방법(how)** 을 지정하는 것 | 시험 답을 찾아봄 — 단 *"not cheating. That's called obvious"* |

Huang의 정의는 의도를 **명시적 방법 지정**으로 끌어내린다 — Altman이 *"의도 이해가 병목"* 이라고 한 자리를, *의도를 방법까지 말해 주라*로 답한다. 그런데 같은 답에서 그는 *"most worthy goals are ambiguous"*(18:09~18:17)라고 해서, **how는 지정하되 what은 모호하게** 두라는 묘한 조합이 된다(위키의 독해) → [[verifiable-goals]]와 긴장.

## 2026-12-22 — 스팸 전화의 *만* 한 글자: 숨은 조건과 묻기 ([[tech-bridge-jeff-crume-ai-does-what-you-asked-and-still-breaks-things]])

한국어 해설(내레이션 + 영어 원음 발췌 일곱 곳이 두 트랙 모두에 영어로 잡힘, 무캡션 구간 없음). [[jeff-crume|Jeff Crume]](IBM) 영상의 해설.

- *"스팸 전화만 막아달라는 말에서 만이라는 한 글자에 꽤 많은 뜻이 담겨있죠."*(01:52~01:57) *"연락처에 없는 번호도 마찬가지입니다. 처음 가는 병원에서 예약 시간을 알려 주려고 전화할 수도 있으니까요."*(02:03~02:07)
- 정의(해설): *"사람의 의도와 AI가 추구하는 목표를 맞추는 걸 정렬이라고 합니다."*(07:05~07:09) 처방은 맡기기 전 묻기 — *"차단할까요, 표시만 할까요? 처음에 이렇게 한마디 물어봤다면 서로 다른 생각을 하고 있다는 걸 알았겠죠."*(07:16~07:22)
- 이 편은 정렬을 세 질문의 **첫째** 로만 두고, 틀렸을 때를 권한 · 감지로 받친다 → [[maximizer-genie]](신규).
