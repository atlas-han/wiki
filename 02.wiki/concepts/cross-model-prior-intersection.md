---
title: "교차 모델 prior 교집합 (Cross-Model Prior Intersection)"
type: concept
category: technique
tags: [model-priors, silent-data-errors, correlated-errors, model-diversity, verification, ensemble, data-engineering, human-in-the-loop]
aliases: [cross-model prior intersection, prior intersection, 모델 prior, 모델의 사전 가정, 조용한 데이터 오류, silent data errors, LLMs as a species]
related: [just-in-time-ontology, generator-evaluator-pattern, cross-lab-peer-review, model-calibration, verification-bottleneck, verification-cost-asymmetry, system-1-model, ai-slop, three-level-agent-review, review-model-inversion, model-swap-acid-test, load-bearing-claim-verification]
first-seen: tech-bridge-just-in-time-ontology
sources: [tech-bridge-just-in-time-ontology, tech-bridge-three-level-agent-review, tech-bridge-greptile-daksh-gupta-build-review-agent, tech-bridge-nadella-pragmatic-engineer-after-code-is-cheap, tech-bridge-zechner-ronacher-verification-is-overrated, tech-bridge-bri-kopecki-seven-ai-skills-beyond-tools]
created: 2026-10-18
updated: 2026-12-22
---

# 교차 모델 prior 교집합 (Cross-Model Prior Intersection)

**모델은 작업마다 "세상이 어때야 하는가"에 대한 prior를 가져오고, 그 prior가 데이터와 어긋나면 조용한 오류가 생긴다. 사람이 결과를 확인하는 것은 사람의 prior와 모델의 prior를 교차시키는 일이고, 계열이 다른 모델끼리도 같은 일을 할 수 있다.** 두 모델이 일치한 답은 믿고 불일치한 답에 검증을 몰아준다. [[hrishi-olickel|Hrishi Olickel]]이 [[tech-bridge-just-in-time-ontology]]에서 이름 붙였다.

> *"Just like humans, models bring their own priors, their beliefs about what should be in the world to every task. This is the fourth schema that I mentioned before, the one the model brings with it."* (13:57~14:07)
>
> *"it turns out you can also get really far with cross-model prior intersection. On our 200 held-out families, Jev and Luna agreed on 194. And none of those shared answers was wrong. Every error sat in the six families where they disagree."* (15:45~16:01)

## 문제 — prior가 만드는 조용한 오류

| 사례 | 무슨 일이 | 결과 |
|---|---|---|
| in-kind 표기 | 파이프라인은 밑줄 표기를 찾았고 파일은 대문자 I + 하이픈이었다 | 현물 기부 15,658건을 일반 돈으로 셈, 대출 상환도 같은 식으로 사라짐(14:20~14:36) |
| 날짜 형식 | 날짜 형식 넷을 시도했는데 파일은 다섯째를 썼다 | 거래일 99.4%가 비었지만 행 수·금액 합계가 맞아 에이전트가 넘어감(14:37~14:50) |
| 대출 부호 | 음수 대출액의 부호를 중복으로 판단해 절댓값 저장 | 순액 784,000이 부채 $5.3M이 됨, *"validated by multiple models"*(14:50~15:05) |

- *"Bigger models, in a strange way, are worse at this sometimes. They hold onto their beliefs and argue for them even more vehemently."*(14:10~14:16)
- *"this is quickly becoming the largest class of error I see across companies at Data Work as models take over."*(15:07~15:12)
- 행 수·합계 같은 **집계 검사를 통과하는 오류**라는 점이 공통이다(날짜 사례).

## 처방 — prior를 교차시킨다

1. **사람.** *"Sometimes you can solve this just by not vibing, by checking results and applying human intuition. (…) You're intersecting your priors with the models."*(15:12~15:25) 단 사람은 *"expensive (…) slow, they pause timelines, they're even more non-deterministic than models, and they hate interruptions."*(15:34~15:44)
2. **다른 계열의 모델.** *"Models from different families, different pedigrees, tend to disagree more and have different priors than models in the same group."*(16:01~16:08) 예외로 *"models that are distilled outside the same company"*(16:12~16:15, ⚠️ 판독 보류, 대상 미지목)를 든다.
3. **종 수준 오류는 목록으로.** 교차로 줄인 뒤에도 *"a much smaller but persistent class of problems that apply to LLMs as a species"*(16:20~16:24)가 남는다. *"in one benchmark, four different model families produced the same total down to the cent because they all shared a sign convention that the answer key didn't."*(16:26~16:34) 처방은 *"list them, look out for them, and apply specific solutions."*(16:37~16:40)

## 위키의 다른 페이지와

- [[generator-evaluator-pattern]]: 평가자가 생성자와 같은 prior를 공유하면 검증이 무력하다. 대출 부호 사례는 여러 모델이 *validated*한 오류다. 평가자를 **다른 계열**에서 고르라는 조건이 붙는다.
- [[cross-lab-peer-review]]: 랩끼리 출시 전 모델을 검증하자는 거버넌스 제안이다. 여기서는 데이터 파이프라인의 한 단계에서 랩이 다른 모델을 교차시킨다. 층은 다르지만 "다른 출신이 다른 맹점을 본다"는 가정이 같다.
- [[model-calibration]]: 한 모델의 확률이 보정돼 있어도 prior가 틀리면 자신 있게 틀린다. Jev의 *"confidently said no"*(11:31~11:33) 참조.
- [[verification-cost-asymmetry]]: 불일치에만 검증을 몰아주면 검증 단가를 낮출 수 있다. 그래도 오하이오 사례의 검증 총액은 첫 답의 약 4배였다.
- [[ai-slop]]: *"not vibing"*.

## ⚠️ 유보

- 194/200은 한 사례의 held-out 세트다. Luna가 어느 회사의 어떤 모델인지 발화되지 않는다([[tech-bridge-altman-devday-dots]]에 같은 이름이 미판독 모델명으로 있다).
- "four different model families" 벤치마크의 이름·계열은 발화되지 않는다.
- 일치 = 정답은 이 세트의 결과다. 대출 부호·네 계열 사례처럼 일치한 오답도 있다.

## References

- [[tech-bridge-just-in-time-ontology]] — first-seen
- [[hrishi-olickel]] · [[jev]]
- 관련: [[just-in-time-ontology]] · [[generator-evaluator-pattern]] · [[cross-lab-peer-review]] · [[model-calibration]] · [[verification-cost-asymmetry]] · [[ai-slop]]

## 같은 지시의 두 에이전트 + 원문 control total은 충분한가 (2026-10-20 · [[tech-bridge-three-level-agent-review]])

> ⚠️ Contradiction(긴장): [[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)의 Level 2는 **같은 지시**를 받은 에이전트 둘이다(*"two agents get an identical set of instructions"* 02:15~02:17, *"two more agents, tasked identically"* 08:12~08:15). 모델 다양성은 발화되지 않는다. 성공의 증거도 *"the whole year balanced to the penny"*(08:43~08:45)다. 이 페이지는 여러 모델이 같은 오류를 *"validated"*하고 1센트까지 같은 합계를 내도 공통 prior는 남는다고 했다. 화자의 방어는 합계를 **모델끼리가 아니라 원문과** 맞춘다는 것이다: *"we use the balance printed on the statements as the control total for each month"*(07:50~07:55), 차이는 *"against the statements themselves"*(08:09~08:11)로 정리한다. 남는 구멍: 월 잔액은 같은 달 안의 분류·설명 오류를 잡지 못하고, 두 에이전트가 같은 prior로 같은 오독을 하면 대조자에게 차이로 보이지 않는다. 화자는 56개 차이를 잡았다고 하지만(08:37~08:42) 함께 틀린 것에 대해서는 말하지 않는다. 해소하지 않는다. → [[three-level-agent-review]]

## 코드 리뷰로 옮긴 판본 — 쓴 모델과 다른 모델이 리뷰한다 (2026-11-04 · [[tech-bridge-greptile-daksh-gupta-build-review-agent]])

[[daksh-gupta|Daksh Gupta]](설명란 근거, [[greptile|Greptile]])가 같은 직관을 코드에 적용한다: *"they fail in the same ways during review that they do during code generation."*(07:09~07:12) 자세한 내용은 [[review-model-inversion]]에 있다.

- 이 페이지의 방식은 **두 모델의 답을 비교해 불일치에 검증을 몬다.** 뒤집기는 **작성 모델과 다른 모델 하나가 리뷰한다.** 합의를 보지 않으므로 위 대출 부호 사례(여러 모델이 함께 틀린 것을 검증했다고 본 경우)와 형태가 다르다.
- ⚠️ 이질성의 근거가 처음으로 코드 버그 유형으로 나온다(Claude는 *"one-off errors"*(06:49) 약 3배, GPT는 *"off[=auth] bypasses"*(06:53~06:55)). 다만 표본 · 모델 버전이 없는 벤더 진술이고, 효과 *"10% higher cache[=catch] rate"*(08:06~08:08)도 단위가 없다.

## 2026-11-20 — 제품 원칙으로: *다른 가문에게 비평을* ([[tech-bridge-nadella-pragmatic-engineer-after-code-is-cheap]])

[[satya-nadella|Satya Nadella]]가 검증을 누가 하느냐에 대해 같은 방향을 말한다(한국어 해설 전달, ⚠️ 원음은 캡션에 없다): *"사티아는 모델 가문을 따로 두고 다른 가문에게 비평을 맡기라고 합니다."*(03:38~03:40) *"한 모델 가문의 약점이 내 제품의 약점이 되지 않게 다른 가문의 눈으로 한 번 더 보는 겁니다."*(03:42~03:45) Olickel이 데이터 작업에서 잰 것(194/200 일치, 오류는 불일치 쪽)을 근거 수치 없이 **제품 아키텍처 권고** 로 말한 것이다. 같은 인터뷰의 [[model-swap-acid-test]](어떤 모델로도 갈아 끼울 수 있어야 한다)가 이 권고의 전제다.

## 2026-11-21 — *보험* 으로서의 앙상블 리뷰 ([[tech-bridge-zechner-ronacher-verification-is-overrated]])

[[mario-zechner|Mario Zechner]]의 AI 리뷰 방식(한국어 해설의 전달, 원음 설명 08:49~09:04는 무캡션).

- *"방법은 2000년대 머신러닝 썼던 앙상블입니다."*(08:44~08:46) *"다른 회사 모델 여러 개에 같은 입력으로 리뷰를 맡기면 서로 전혀 다른 문제를 찾아냅니다."*(09:04~09:08)
- 값: *"대신 너무 열심히라 고칠 필요도 없는 것까지 문제라고 올립니다. 결국 걸러내는 건 자기 판단이라고요."*(09:09~09:13)
- 이름: *"마리오는 이걸 안전장치가 아니라 보험이라고 부릅니다."*(08:34~08:38)

이 페이지의 원 정식화는 *일치한 답은 믿고 불일치에 검증을 몰아준다* 였다. Zechner의 판본은 일치를 보지 않고 **합집합** 을 쓴다 — 서로 다른 문제를 찾아낸다는 것이 쓸모이고, 그래서 과잉 지적이 늘며 거르는 일이 사람에게 남는다. 어제 Nadella 절(*다른 가문에게 비평을*)에 이은 독립 등장. ⚠️ 어느 모델들인지, 얼마나 잡는지 수치는 없다.

## 2026-12-05 업로드 — 개인의 질문 습관으로: *삼각 측량* ([[tech-bridge-bri-kopecki-seven-ai-skills-beyond-tools]])

[[ibm|IBM]]의 [[bri-kopecki|Bri Kopecki]]가 꼽은 다섯째 기술 *종합* 의 방법이다(한국어 해설 전달, 화자 원음 무캡션).

- *"여러 AI의 답, 여러 사람의 말, 그리고 내 지식을 섞어서 내 이름을 걸 수 있는 답 하나로 만드는 거예요."*(05:14~05:19)
- *"방법은 삼각 측량입니다."*(05:19) *"서로 다른 모델 두 개에 같은 질문을 하고 같은 모델에도 말을 바꿔 두 번 묻습니다."*(05:22~05:26) *"그리고 그 답들을 내 경험에 대봅니다."*(05:28~05:29)

이 페이지의 앞선 판본들(데이터 작업 · 코드 리뷰 · 제품 원칙)이 **시스템 설계** 였다면 이것은 한 사람이 질문할 때의 습관이다. 계열이 다른 모델에 더해 **같은 모델에 말을 바꿔 묻기** 가 들어 있는 것이 다르다 — 같은 prior 안에서 표현 민감도를 보는 쪽이다. ⚠️ 이 읽기는 위키의 것이다. 답이 갈릴 때 어떻게 하는지는 무캡션 구간(05:32~06:00)에 있을 수 있고 캡션에 없다.
