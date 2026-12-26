---
title: "System 1 모델 (분류형 결정 모델을 하네스 부품으로)"
type: concept
category: architecture
tags: [system-1-model, classifier, typed-output, structured-decisions, agent-harness, model-routing, guardrails, llm-as-judge, latency, cost]
aliases: [System 1 model, 시스템 1 모델, typed decision model, 분류형 결정 모델]
related: [jev, typesafe-ai, agent-harness-design, harness-engineering, model-mixing-economics, transcript-classifier, generator-evaluator-pattern, slop-probes, post-training-northstars, privacy-auto-mode, model-calibration, risk-proportional-human-review, prompt-injection, agent-state-machine, inference-speed-as-capability, cross-model-prior-intersection, pareto-surfing, clef]
first-seen: tech-bridge-jev-agent-harness
sources: [tech-bridge-jev-agent-harness, tech-bridge-jev-calibrated-decisions, tech-bridge-altman-devday-dots, tech-bridge-goodbye-slop-state-machines, tech-bridge-just-in-time-ontology, tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens, tech-bridge-michelle-chen-cloudflare-neolab-system-1, tech-bridge-ibm-eight-ai-predictions-2027]
created: 2026-09-26
updated: 2026-12-26
---

# System 1 모델

**텍스트를 생성하지 않고, 상태(state)와 질문을 받아 타입이 지정된 답(choice · score · Boolean)과 확률을 즉시 돌려주는 모델 — 그리고 그런 모델을 에이전트 하네스 안의 결정 지점(라우팅 · 안전 게이트 · 채점)에 끼워 LLM 호출을 대신하게 하는 설계.** 이름은 카너먼의 System 1(빠르고 싼 직관) / System 2(느리고 비싼 추론)에서 왔고, 표준 LLM을 System 2에 둔다. 이 위키에는 [[tech-bridge-jev-agent-harness]]([[langchain|LangChain]]이 소개한 [[typesafe-ai|TypeSafe]]의 [[jev|Jev]])로 들어왔다.

> 그들의 문서에 따르면, **System 1 모델은 소프트웨어가 바로 사용할 수 있는 빠르고 구조화된 결정을 내리도록 만들어진 AI 모델 [부류]**입니다. **System 1 모델은 상태(state)와 질문을 평가하고 타입이 지정된 답변(typed answers)과 확률을 반환합니다.** — [[tech-bridge-jev-agent-harness]] (01:52~02:06)

> ⚠️ **이 개념의 유일한 소스는 벤더 영상 한 편**이고, 용어 자체가 **한 회사(TypeSafe)의 제품 범주 이름**이다. 이 위키는 이것을 일반 개념으로 올리되, "System 1 모델"이라는 범주에 Jev 외의 사례가 있다는 근거는 **없다.**

## 구조를 어디서 얻는가 — 세 단계

| 단계 | 방법 | 모델의 출력 |
|---|---|---|
| 1 | **도구 호출** — 구조화된 요청 | 텍스트 + 구조화된 요청 |
| 2 | **구조화된 출력** — 출력 타입 바인딩, JSON 스키마 준수 | 스키마에 맞춘 텍스트 |
| 3 | **System 1 모델** | **텍스트 없음 — 타입이 지정된 답 + 확률** |

소스의 서사(00:39~01:34 → 01:38~02:20)가 이 순서다: LLM은 *text in / text out* 이라 **구조를 바깥에서 덧대 왔고**, System 1 모델은 **처음부터 구조로 답한다.** *"LLM의 drop-in 대체가 아니다"*(02:35) — 열린 문제의 단계별 추론은 여전히 LLM(System 2)의 몫이다.

## 인터페이스

- **입력**: 상태(텍스트 한 덩어리) + 질문 여러 개
- **질문 유형 셋**: **choice**(하나 고르기, 예: 어느 팀이 처리하나) · **score**(척도, 예: 얼마나 화났나) · **Boolean**(예/아니오, 예: 긴급한가)
- **출력**: 질문별 타입 답 + 확률/점수
- **병렬**: *"하나의 상태에 많은 질문을 보낼 수 있고 (…) 병렬로 답한다"*(05:16~05:22)

→ 이 모양이 [[post-training-northstars]]에서 [[diogo-almeida]]가 말한 *"API의 모양조차 다르다"* 의 한 구체형일 **수는 있지만**, 두 소스 모두 이 연결을 하지 않는다. ⚠️ 위키의 관찰일 뿐이다.

## 하네스 안의 세 자리

에이전트 루프에는 **"LLM에게 시키고 있지만 사실은 분류인 결정"** 이 많다는 것이 전제다(*"현재 우리가 에이전트에게 LLM으로 시키는 분류·의사 결정 [스타일] 작업 중에는 속도와 비용 면에서 더 최적일 수 있는 것이 많다"*, 03:58~04:07).

| 자리 | 질문 | 위키의 인접 페이지 |
|---|---|---|
| **라우터** | 이 프롬프트는 빠른 모델로 충분한가 | [[model-mixing-economics]] — *"난이도를 누가 판정하나"* 의 한 답 |
| **안전 게이트** | 이 도구 호출은 위험한가 | [[transcript-classifier]] · [[privacy-auto-mode]] |
| **judge** | 이 답은 루브릭 항목 각각을 만족하나 | [[generator-evaluator-pattern]] · [[slop-probes]] |

세 자리의 공통점: **매 스텝(또는 매 트레이스)마다 호출되므로 지연과 단가가 곱해진다.** 그래서 이 설계의 논거는 정확도가 아니라 **속도·비용**이다.

## 지연이 게이트를 끄게 만든다

> **최근 제 코딩 에이전트에서 auto mode를 껐었습니다. 주어진 [도구 호출]이 위험한지 분류하는 단계가 너무 느려서** (…) **하지만 Jev가 이렇게 빨리 결정할 수 있으니 [지금은 다시 켜 두었습니다].** — [[tech-bridge-jev-agent-harness]] (07:02~07:16)

이 위키가 안전 분류기를 다룬 자리([[transcript-classifier]])는 FPR/FNR만 봤다. 여기서 **지연이 채택률을 결정한다**는 축이 추가된다 — 느린 게이트는 정확해도 **꺼진다.** 09-19 [[model-mixing-economics]]의 *기준이 지연일 때*(음성 에이전트)와 같은 방향의 관찰이다.

## 프론티어 랩의 응답 — 같은 것을 만들지 않는다 (2026-10-09 · [[tech-bridge-altman-devday-dots]])

[[openai|OpenAI]] DevDay 2026에서 Decisions API가 나왔고, 진행자는 그것을 [[jev|Jev]]와 같은 계열로 소개했다. [[sam-altman|Altman]]의 답은 **System 1 모델을 따로 만들지 않고, 주력 모델의 비용·속도를 밀겠다**는 것이다:

> *"we want to make the best cheapest fastest most capable model at every point on the paro[=Pareto] curve of cost and speed and modality but I think there will be new approaches new architectures new technologies that are things we just can't cover all of but for the the kind of mainline workhorse like we will try to deliver that."* (20:31~20:48)

이 페이지의 *"지연이 게이트를 끄게 만든다"* 문제에 대한 **두 가지 답이 갈렸다** — ① 전용 분류형 모델(TypeSafe) ② 범용 모델의 가장 싸고 빠른 등급(OpenAI). Altman도 Luna(⚠️ 미판독 모델명)의 1순위 요청이 *"even cheaper and even faster"* 였다고 한다(19:27~19:30). → [[inference-speed-as-capability]]

⚠️ **Decisions API가 타입 출력·확률을 돌려주는지, 별도 모델인지 소스는 말하지 않는다.** 이 위키는 Decisions API를 System 1 모델로 분류하지 않는다.

## 네 번째 자리 — 상태 머신의 다음 이벤트 선택자 (2026-10-09 · [[tech-bridge-goodbye-slop-state-machines]])

라우팅·auto mode·judge에 이어, [[david-khourshid|David Khourshid]]의 에스프레소 데모는 System 1 모델을 **결정론적 그래프 안의 선택자**로 쓴다 — 상태 머신과 허용 이벤트 전부를 [[jev|Jev]]에 주고, 다음 이벤트를 확률과 함께 고르게 한다(18:54~19:57). *choice* 질문의 선택지가 **현재 상태에서 나가는 전이 목록**과 같아지므로, 모델이 무엇을 골라도 그래프 밖으로는 못 나간다. ⚠️ 1회 시연. → [[agent-state-machine]]

## ⚠️ 유보

- **정확도가 비어 있다.** 소스는 속도·비용만 비교하고 **분류 품질을 LLM과 비교하지 않는다**(judge 쪽의 *"더 신뢰할 수 있고 일관적"* 은 블로그의 구두 전언). 안전 게이트에서 속도를 얻고 **놓친 위험(FNR)** 이 늘었는지 알 수 없다.
- **확률의 의미.** *"확률을 반환한다"* 는데 그것이 **보정(calibrated)** 되어 있는지는 주장되지 않았다 — 게이트 임계값을 정하려면 필수인 정보다. → [[decision-quality]] → **2026-10-09**: [[tech-bridge-jev-calibrated-decisions]]이 *"Because the numbers are calibrated"*(12:05)라고 **주장**한다(RLCD로 학습). ⚠️ 실측 없음, TypeSafe 자료의 재진술 → [[model-calibration]]
- **수치.** *"20~200배 빠르고 40~400배 저렴"*(02:22~02:34)의 기준 LLM·작업·하드웨어가 없다.
- **LLM은 순차적이라는 대조**(05:28~05:32)는 벤더의 성격 규정이다. LLM도 한 호출에서 여러 필드를 구조화된 출력으로 채울 수 있다 — 차이는 **생성 비용**이지 병렬 가능성이 아닐 수 있다(⚠️ 위키의 추정).
- **텍스트 없는 답의 감사 가능성.** 게이트가 *왜* 막았는지 설명이 남지 않는다. [[transcript-classifier]]의 2단계 CoT와 대조되지만 소스는 이를 다루지 않는다.

## 두 번째 소스 — 임계값 3분기, 그리고 System 1 ↔ System 2 워크플로 (2026-10-09 · [[tech-bridge-jev-calibrated-decisions]])

[[ibm|IBM]] 계열 해설이 LangChain 편에 없던 세 가지를 더한다.

1. **확률을 코드 분기로** — 지원 이메일이 환불 요청일 확률 **> 0.9 → 자동 환불 큐 · 0.1~0.9 → 사람 호출 · < 0.1 → 무시**(10:45~12:05, 값은 예시). *"So the more a mistake is going to cost, the higher we would set the threshold."*(12:18~12:20) → [[model-calibration]] · [[risk-proportional-human-review]]
2. **System 1 → System 2 → System 1** — Jev가 분류하고, LLM이 답장을 쓰고(*"the slower work"*), Jev가 고객 답신을 다시 분류한다(13:08~13:39). *"is it time to throw away large language models (…)? No, hardly."*(12:54~13:02) — LangChain 편의 *"drop-in 대체가 아니다"* 와 같은 결론. → [[model-mixing-economics]]
3. **게이트의 한계** — 안전 게이트(탈옥 감지, 12:25~12:41)로 쓰이는 Jev 자신도 *"can be tricked by instructions hidden in the data it's reading"*(12:52~12:54). 텍스트 입력만, 수학·숫자 세기에 약하다(12:41~12:48). → [[prompt-injection]]

⚠️ **"System 1 모델" 범주에 Jev 외의 사례가 있다는 근거는 여전히 없다** — 두 소스 모두 Jev 하나다. 두 소스의 예시 골격이 같아(지원 티켓·팀·긴급도) **TypeSafe 문서에서 나온 같은 그림**일 가능성이 있다.

## 작업자 층의 decision model — 그리고 질문의 정의가 손잡이다 (2026-10-18 · [[tech-bridge-just-in-time-ontology]])

[[hrishi-olickel|Hrishi Olickel]]은 모델의 세 역할(설계·작업·hill climber)을 나누고 decision model을 **작업자**에 둔다: *"they're workers. They're built for quick contact with information, and they're deployed at the bottom end of large workloads."*(09:59~10:04) 오하이오 entity resolution에서 시험한 배치는 셋이다. ① 싼 reasoning 모델 단독 ② [[jev|Jev]] + 불확실하면 reasoning 모델(이 페이지의 "Jev → LLM" 워크플로) ③ reasoning 모델이 제안하고 Jev가 검사(Jev-as-a-judge).

새로 기록되는 것은 실패와 그 손잡이다. Jev는 가구 연결 9건을 *"confidently"* 놓쳤고, 고친 것은 모델도 임계값도 아닌 **질문의 정의**였다(*"the household question now said what counts as enough evidence"* 11:38~11:41). 그 뒤 *"over a dozen rounds of such qualification. Each round fixed a definition"*(11:47~11:53)이 이어졌다. **typed question의 품질이 이 하네스 부품의 성능을 정한다**는 첫 사용자 증언이다. ⚠️ 자기 보고, 확률값·임계값은 발화되지 않는다.

## References

- [[tech-bridge-jev-agent-harness]] — first-seen
- [[jev]] · [[typesafe-ai]] · [[langchain]]
- 관련: [[agent-harness-design]] · [[harness-engineering]] · [[model-mixing-economics]] · [[transcript-classifier]] · [[generator-evaluator-pattern]] · [[slop-probes]] · [[post-training-northstars]] · [[decision-quality]]
- [[tech-bridge-jev-calibrated-decisions]] — 두 번째 소스 (IBM 계열: RLCD · 임계값 · 워크플로 · 한계) · [[model-calibration]]
- [[tech-bridge-altman-devday-dots]] — 프론티어 랩의 응답(Decisions API, Altman) · [[inference-speed-as-capability]]
- [[tech-bridge-goodbye-slop-state-machines]] — 상태 머신의 다음 이벤트 선택자 · [[agent-state-machine]]

## 2026-11-30 — *결정 모델*: 하드코딩과 추론 루프 사이 (Thariq Shihipar) ([[tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]])

[[thariq-shihipar|Thariq Shihipar]]의 Latent Space 대담을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 대담 원음 열두 곳 약 6분 25초 — 영상의 51%가 무캡션). ⚠️ **내레이션의 낱말은 *결정 모델* 뿐이다.** 화자가 *System 1* 이라는 용어나 [[jev|Jev]] 같은 특정 제품을 말했는지는 캡션에 없다 — 이 절은 설명된 구조가 이 페이지의 것과 같아 여기에 붙였고, 그 판단은 위키의 것이다.

- *"모델과 일하는 방식으로 그가 요즘 가장 꽂혀 있는 건 결정 모델입니다."*(06:53~06:54)
- 자리: *"게임 AI로 예를 들면 한쪽 끝은 전부 하드코딩이고 다른 끝은 메탄 도구를 부르는 추론 루프입니다."*(06:57~07:01) *"결정 모델은 그 사이에서 지금 게임 상태를 보고 정해진 선택지 중 하나를 고릅니다."*(07:03~07:07) ⚠️ *메탄 도구* 는 판독하지 못했다(더빙 *meta-tools*).
- 왜 되는가에 대한 비유: *"마지막 문장 범인은 누구다. 모델은 한 번 계산하면 이미 답을 압니다."*(07:09~07:11) *"그러니 문장을 길게 풀어낼 필요 없이 용의자 목록 중 하나를 고르게 하면 된다는 거죠."*(07:14~07:17)
- 쓰고 싶은 곳: *"그래서 지금 해보고 싶은 건 결정 모델 기반 고객 지원 봇입니다. 지원 봇은 결국 갈림길로 된 나무고 필요할 때만 추론으로 넘기면 되니까요."*(07:18~07:24)
- 반박과 답: *"진행자는 싸고 빠르면 결국 덜 똑똑하지 않냐고 반박했습니다."*(07:25~07:27) *"그가 관심 있는 건 바로 그 한 번 계산의 지능입니다."*(07:29~07:31)
- 실제로 쓴 곳: *"에이전트가 모드를 직접 고치고 결정 모델로 내 활동과 알림을 실시간 분류에 대응합니다. 앞에서 본 그 결정 모델이죠."*(07:49~07:55)[=분류해 대응합니다] *"행사장에서는 트위터를 봐도 되지만 친구들과 있을 땐 보지 말자. 이런 판단을 결정 모델에 맡기는 식입니다."*(09:09~09:13)

이 페이지의 유보(*유일한 소스는 벤더 영상*)에 견주면, 벤더가 아닌 사람이 같은 구조를 **자기 앱에 썼다** 는 전달이 하나 더해졌다. 다만 그 앱을 그는 쓰지 않게 됐고(까닭은 무캡션) 성능 · 비용 수치는 없다. *필요할 때만 추론으로 넘긴다* 는 이 페이지의 라우팅 용법과 같다.

## 2026-12-22 — 두 번째 공급자: Cloudflare가 직접 학습한 Clef · Clairic ([[tech-bridge-michelle-chen-cloudflare-neolab-system-1]])

위의 *"System 1 모델"이라는 범주에 Jev 외의 사례가 있다는 근거는 없다* 에 대한 첫 반례다. [[cloudflare|Cloudflare]]의 [[michelle-chen|Michelle Chen]] 발표 해설. 한국어 해설(내레이션 전달, 발표 원음의 글자는 캡션에 0 — 발췌 자리 다섯 곳 약 1분 51초 — 영상의 20%가 무캡션).

- 동풍: *"타입세이프라는 회사가 재비라는 모델을 내놓으며 시스템 1 모델이라는 개념을 들고 나왔죠."*(02:27~02:31)[=TypeSafe · Jev 로 판독] — 범주의 이름은 여전히 TypeSafe에서 빌렸다.
- 정의(내레이션): *"시스템 1 모델은 입력을 딱 한 번 훑고 미리 정한 답마다 확률을 매깁니다."*(02:36~02:40) *"걸리는 시간은 밀리초 단위입니다."*(02:45)
- 분업: *"결정하고 분류하고 뽑아내는 일은 작고 빠른 시스템 1 모델에, 글을 쓰고 추론하고 계획하는 일은 거대 LLM, 시스템 2에."*(03:20~03:28)
- **두 모델**: 결정의 [[clef|Clef]] — *"그러면 급할 확률과 팀별 확률이 돌아옵니다. 가중치도 아파치 라이선스로 공개했습니다."*(04:57~05:00) · 추출의 [[clairic|Clairic]] — *"클리어릭은 보기를 미리 늘어놓을 수 없는 답을 받습니다."*(05:32~05:34)[=Clairic] *"답마다 확신도 점수가 붙고요."*(05:41)
- **하네스 안의 자리 — 데모(빨간불 CI)**: 도구 고르기(*"먼저 클레버 플래시가 도구 40개 중 필요한 열 개만 고릅니다."*(07:02~07:04)) · 인자 뽑기 · 로그 요약(*"로그도 클리어링이 읽고 필요한 필드 여섯 개만 넘깁니다."*(07:10~07:12)) 뒤에 *"LLM은 마지막에 딱 한 번 판단만 합니다."*(07:14~07:16) 결과는 비용 72% · LLM 토큰 94% 감소라고 한다.
- 버리자는 게 아니다: *"다만 LLM을 버리자는 얘기는 아닙니다. 시스템 원과 시스템 2가 같이 일합니다."*(08:08~08:11)

이 편으로 범주가 바뀌는 곳이 셋이다 — ① 공급자가 둘이 됐다(TypeSafe · Cloudflare), ② **가중치가 공개된** 모델이 생겼다(Apache), ③ 인터페이스에 **타입 있는 추출**(숫자 · 날짜 · ID, 빈 값 허용)이 더해졌다. 위 *하네스 안의 세 자리*(라우팅 · 안전 게이트 · 채점)에 데모는 **도구 고르기 · 인자 뽑기 · 로그 압축** 을 더한다. ⚠️ 벤더 발표의 해설이다. *재비 · 잽* 을 Jev로 읽은 것과 *클레버 플래시* 를 Clef Flash로 읽은 것은 위키의 판독이다.

## 2026-12-26 — 2027년 예측으로: 스위치가 아니라 연속 ([[tech-bridge-ibm-eight-ai-predictions-2027]])

한국어 해설(내레이션 + IBM 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 예측이고, 원본 영상은 열지 않았다.

- [[aaron-baughman|Aaron Baughman]](신규)은 뇌의 전력 효율에서 출발한다: *"쉬운 판단은 한 번에 점수를 매기는 가벼운 모델이 맞습니다."*(03:46~03:48)
- *"둘 사이가 스위치처럼 딱 끊긴 것도 아닙니다."*(03:54~03:56) 문제에 따라 중간 어디든 쓸 수 있다고 한다. 이 페이지의 설계는 대개 둘을 다른 모델로 가른다.
- ⚠️ 중간을 무엇으로 채우는지, 절감이 얼마인지는 나오지 않는다. 제품 이름도 없다.
