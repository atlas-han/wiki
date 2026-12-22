---
title: Google DeepMind
type: entity
category: org
tags: [frontier-lab, google, commerce, multimodal, agent]
links:
  - "https://deepmind.google/"
sources: [tech-bridge-multimodal-commerce-agent, tech-bridge-uncertainty-mathematics, tech-bridge-hassabis-fry-creativity-future, tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication, tech-bridge-theo-gemini-4-neon-capability-vs-coherency, tech-bridge-philipp-schmid-deleted-90-percent-harness]
created: 2026-09-04
updated: 2026-12-22
---

# Google DeepMind

Google의 AI 연구·제품 조직. 본 위키에 **Google 계열 조직 페이지로는 처음** 등장한다 — 그동안 Google은 [[gemma-4]](모델)·[[flutter]](프레임워크)처럼 **제품으로만** 스쳐 지나갔고 조직 축이 비어 있었다. 첫 등장은 [[tech-bridge-multimodal-commerce-agent]] ([[nidhi-kaushik-vyas]], 업로드 2026-09-03).

이 위키의 frontier lab 축에서 [[anthropic]]·[[openai]]·[[shanghai-ai-lab]]에 이어 네 번째다.

## 위키에서 알려진 사실

지금까지 확보한 것은 **커머스 에이전트 한 편**에서 나온 것뿐이다. 모델·연구 축은 아직 비어 있다.

- **소비자 대면 커머스 에이전트**를 만들고 있다. 대상은 *"모호한 의도(fuzzy intent)"* 로 들어오는 쇼핑 사용자. → [[fuzzy-intent-discovery]]
- 설계 원칙이 **협업**이다 — 검색 결과를 주는 게 아니라 선호를 **끌어내고** 가능성을 보여준 뒤 추천으로 수렴.
- **평가를 단계마다 붙인다.** working state·협업 전략·elicitation·응답 네 지점에 auto-rater 12종이 걸려 있다. → [[generator-evaluator-pattern]]
- 선호 추출 평가에 **사용자 시뮬레이터**를 쓴다(정답 제약을 심어두고 몇 턴에 찾아내는지 측정).
- **플랫폼 포지션이 명확하다**: 판매자는 자기 카탈로그의 **온톨로지**를 제공하고, **응답 형식은 에이전트가 정한다.**
  > 모든 판매자를 아우르는 **수평적 공통 층(horizontal common layer)** 을 구축하고 싶기 때문입니다. (…) 그건 판매자가 결정할 수 있는 문제가 아닙니다.
- 판매자–에이전트 공통 언어로 **UCP**를 최근 출시했다고 언급된다.
  > ⚠️ **약어의 뜻은 확정하지 않는다.** en-orig 자막은 *"the UCP stuff that we launched recently"* 라고만 말한다. ko 자막이 "Unified Communications Platform"으로 풀어 썼으나 이는 **자막이 만들어낸 확장**이고 문맥(커머스)과 맞지 않는다.
- 에이전트↔에이전트 상거래는 **아직 도달하지 않았다**고 밝힌다. 인터페이스로는 [[model-context-protocol|MCP]]를 예상.
- 사용자 연구에서 얻은 관찰: **upper funnel은 사용자가 직접, lower funnel은 에이전트**.

## 연구 축 (2026-09-05 ingest · [[tech-bridge-uncertainty-mathematics]])

커머스 에이전트에 이어 **연구 조직으로서의 면**이 처음 들어왔다. 출처는 **Google DeepMind 공식 팟캐스트**이고 화자는 [[zoubin-ghahramani|Zoubin Ghahramani]]다.

- **자체 팟캐스트를 운영한다.** 진행자는 "Hannah"(⚠️ 성은 소스에 없다).
- **GenCast** — 기상 예측 모델. **15일 이상** 예측을, *"거대한 슈퍼컴퓨터에서 몇 시간씩 걸리는 작업"* 을 **8분**에. 핵심 장치는 **diffusion model**로 만드는 **예측 앙상블**이고, 새 관측이 오면 앙상블을 갱신한다 — *"이것이 바로 **Bayesian update**의 기본 개념을 이러한 문제에 적용하는 것."* 허리케인 진로 예측이 사례로, *"도시를 대피시킬지, 긴급 구조대에 연락할지"* 가 걸린 결정이다. → [[bayesian-inference]]
- **AlphaFold** — 예측한 단백질 접힘 구조를 **모델의 확신도에 따라 색으로** 칠하고, 분자 위치의 불확실성을 **구름(cloud)** 으로 표현한다.
- **불확실성이 조직의 연구 축 중 하나다.** 두 제품 모두 불확실성을 산출물에 명시적으로 담고, Ghahramani는 이를 *"인공지능에 있어 매우 중요한 통찰"* 이라 부른다 — **불확실성을 넣으면 정확도가 올라간다.**
- AGI 노선에 대해 **조직 내부에 이견이 있다는 것이 드러난다.** Ghahramani는 *"새로운 아키텍처가 필요하다"* 진영이고, *"그 분야에 종사하는 **많은 사람들**"* 이 스케일링만으로 충분하다고 본다고 말한다. → ⚠️ [[sutton-bitter-lesson]]

> 규모·조직 구조·모델 라인업(Gemini 등)에 대한 정보는 이 위키에 **아직 없다.** 별도 소스 ingest 필요.

## Google의 다른 조직 (2026-09-11)

[[google-cloud|Google Cloud]] 페이지가 생기면서 이 페이지는 더 이상 유일한 Google 조직 페이지가 아니다. 두 조직의 축이 다르다 — DeepMind는 **연구·소비자 에이전트**([[fuzzy-intent-discovery]]·[[bayesian-inference]]), Google Cloud는 **인프라·플랫폼**([[mcp-toolbox-for-databases]]·[[secure-tool-evolution]]). 이 위키에 Google 모회사 페이지는 없다.

## 창업자 축 (2026-10-13 ingest · [[tech-bridge-hassabis-fry-creativity-future]])

[[demis-hassabis|Demis Hassabis]]의 1인칭 대담(RSA, 진행 [[hannah-fry|Hannah Fry]])이 들어오면서 **창업자 목소리**가 처음 생겼다. 직원 소스(커머스 에이전트·불확실성)와 달리 조직의 **기원과 노선**을 말한다.

- **기원 서사**: 게임 디자인(Elixir Studios를 AI 연구의 *"Trojan horse"* 로 04:35~04:44) → 신경과학 박사(상상력) → MIT 포스닥 중 설립(31:51~31:56). *"if you didn't realize I was trying to build deep mind and AGI then it would look a bit strange"*(07:26~07:31).
- **다학제 팀**: *"The engineering informs the research and the research informs the next part of the engineering and that's why things like Alpha Fold and Alph Go were successful."*(06:58~07:07) — AlphaGo가 이 위키에 처음 언급된다.
- **예술가 공동 설계 노선**(당사자 진술): *"We've gone a different path for some of our other competitors where we've tried to build build tools in collaboration with top artists"*(12:50~12:57) — Darren Aronofsky, Eve Online 개발사(회사명 미발화). 산출물은 발화되지 않는다.
- **상업화 순서에 대한 유보**: *"it became commercial earlier than I thought I would have done more scientific and alphafold type things first um and then gone to the more commercial chat bots"*(37:24~37:33).
- **런던 본거지**: Heatherwick이 *"your decision to not base yourself over in California"*(27:25~27:29)를 칭찬, 하사비스는 런던을 *"the most multi-disiplinary city in the world"*(34:09~34:11)로.
- 설립 당시 MIT 교수들의 반대: *"this new learning type of approach (…) it will never work it was tried in the 80s at MIT"*(32:05~32:08) → *"it just boiled down to dogma"*(32:16~32:18).

> ⚠️ 진행자 Hannah Fry와 [[tech-bridge-uncertainty-mathematics]] 팟캐스트 진행자 "Hannah"(위 "연구 축")의 동일인 여부는 판독하지 않았다 — 두 소스에 연결 근거 없음.

## References

- [[tech-bridge-multimodal-commerce-agent]] — [[nidhi-kaushik-vyas]], 2026-09-03
- [[tech-bridge-uncertainty-mathematics]] — [[zoubin-ghahramani]], 2026-09-03
- <https://deepmind.google/>

## 2026-11-23 — 사후 학습 팀이 말하는 Gemini 4 훈련 ([[tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication]])

Gemini의 사후 학습을 이끄는 [[melvin-johnson|Melvin Johnson]]이 AI Engineer CODE Summit 2026에서 한 발표의 한국어 해설. 이 페이지에 처음으로 **모델 훈련 공정** 이 들어온다. ⚠️ 해설 전달, 발표 원음은 캡션에 없음.

- **바깥의 평과 반등.** 발표는 *"구글 클라우드는 잘 나가는데 제미나이는 끝났다. 딥마인드는 더 이상 최전선 연구소가 아니다."*(00:41~00:47)라는 말로 열렸다. *"그의 계산으로 구글은 236일 동안 최전선 모델을 내지 못했습니다."*(01:20~01:22) 그 뒤 9월 말 Argon · 10월 말 Carbon · 11월 Hydrogen → [[gemini-4]]
- **구글 안의 사용.** *"지금 구글 새 코드의 75%를 AI가 씁니다. 2024년 10월에는 25%를 조금 넘었습니다. 엔지니어가 검토하고 승인한 코드 기준입니다."*(02:24~02:33) → [[antigravity]]
- **훈련 고리.** 어려운 과제 → 리뷰어처럼 채점 → 강화 학습 → 사내 10만 명 사용 → *"실제로 쓰다 깨진 것이 다음 차례의 어려운 과제가 됩니다."*(02:59~03:00) → [[reward-hacking]] · [[post-training-northstars]]
- **속도.** *"올해 초엔 출시 간격이 두 세 달이었는데 7월부터 11월까지는 16주 동안 여섯 번 출시했습니다."*(10:31~10:37)

⚠️ 전부 자기 보고다. 2026-10-13 절의 [[demis-hassabis|Hassabis]] 대담과는 층이 다르다 — 그쪽은 연구 방향, 이쪽은 코딩 모델의 훈련 운영이다.

## 2026-11-24 — Gemini 4 Neon: 바깥의 평이 돌아선 사례 ([[tech-bridge-theo-gemini-4-neon-capability-vs-coherency]])

어제 절이 만드는 쪽의 말이었다면 이쪽은 쓰는 쪽이다. [[gemini-4|Gemini 4]] Argon · Carbon을 혹평했던 [[theo|Theo]]가 11월 18일 나온 Neon을 가장 좋아하는 모델로 꼽았다(한국어 해설 전달).

- 발표에서 Theo가 짚은 한 줄: *"모델을 함께 일하기 더 좋게 만들고 있다는 문장이죠."*(01:39~01:41)
- ⚠️ **추측**(내레이션이 그렇게 밝힌다): *"딥마인드 연구팀이 내부 엔지니어들의 요구를 큰 모델 대신 중형 모델에 먼저 시험해 봤다는 겁니다."*(09:38~09:41)
- Theo 원음: *"because they wanted people to stop hating Gemini models so much."*(10:08~10:10) — 문장 중간부터 잡혔고 주어는 무캡션 구간에 있다.
- *"구글은 발표에서 일부러 낮춰 말했다는 게 태호의 설명입니다."*(10:26~10:28)[=태오]

어제 [[melvin-johnson|Melvin Johnson]] 발표의 *사내 10만 명이 깨뜨린 것이 다음 훈련 과제* 와 Theo의 추측(*내부 엔지니어들의 요구*)은 방향이 닮았지만, 둘을 잇는 말은 어느 소스에도 없다.

## 2026-12-22 — 하네스의 도구 90%를 지운 엔지니어 ([[tech-bridge-philipp-schmid-deleted-90-percent-harness]])

[[philipp-schmid|Philipp Schmid]]의 [[ai-engineer|AI Engineer]] 발표 해설. 코딩 에이전트의 도구 16개를 bash 하나(+ 이미지 보기)로 줄여 과제당 비용을 거의 절반으로 낮춘 사내 실험과, [[gemini-4|Gemini 4 Carbon]]이 명령을 묶어 스크립트를 짠다는 비교가 나온다 → [[computer-over-toolbox]]. *"구글 딥마인드의 한 엔지니어가 코딩 에이전트에게 주던 도구의 90%를 지웠습니다."*(00:00~00:04) ⚠️ 발표 원음은 캡션에 없다.
