---
title: Outcome Engineering
type: concept
category: pattern
tags: [agent, workflow, llm-coding, productivity, codex]
related: [verifiable-goals, sprint-contract, harness-engineering, agent-harness-design, context-engineering, spec-driven-development, agent-org-adoption, curiosity-maxing]
first-seen: openai-nextdoor-codex
sources: [openai-nextdoor-codex, tech-bridge-figma-coding-agents, tech-bridge-spec-driven-development, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-nick-saraev-shortest-claude-code-course, tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app, tech-bridge-vb-junior-hired-irrefutable-proof, tech-bridge-boris-cherny-software-singularity-what-is-left]
created: 2026-06-27
updated: 2026-12-27
---

# Outcome Engineering

**Outcome engineering**은 [[cory-dolphin|Cory Dolphin]](Nextdoor Head of Engineering)이 [[openai-nextdoor-codex|OpenAI Codex 케이스 스터디]]에서 제시한 프레이밍으로, *에이전트를 반복적으로 프롬프팅(iteratively prompting)하는 작업 방식에서 벗어나, **원하는 결과(outcome)를 정의하고 에이전트와 함께 그 결과를 engineer**하는 방식*으로의 전환을 가리킨다.

> "away from iteratively prompting an agent, and towards **outcome engineering**, where engineers start to think about the result they want to see and work with an agent to engineer that result." — Cory Dolphin

> ⚠️ 이 용어는 OpenAI 마케팅 케이스 스터디에서 나온 **현장 coinage**다. 학술·업계 표준 용어가 아니라 한 조직의 framing이며, 아래 연결은 본 위키의 기존 개념과의 *해석적* 매핑이다.

## 핵심 전환

| 기존 (prompt engineering 루프) | Outcome engineering |
|---|---|
| *어떻게(how)* 만들지를 에이전트에 단계별 지시 | *무엇을(what/result)* 원하는지를 정의 |
| 프롬프트를 반복 수정하며 수렴 | 결과물(스크린샷·영상·성능·테스트 통과)을 목표로 에이전트가 수렴 |
| 엔지니어 = 특정 시스템/프레임워크 전문가 | 엔지니어 = 제품을 end-to-end 소유 |

원하는 outcome의 구체적 형태(원문): **스크린샷이나 영상**(에이전트가 그쪽으로 빌드), **특정 성능·테스트 결과**, 또는 **새로운 기능 아이디어**.

## 조직적 귀결 — "스택 위로 이동"

- 엔지니어가 시스템/프레임워크 전문가에 묶이지 않고 제품 경험을 거의 end-to-end로 소유 (mobile·frontend·backend 경계를 넘나듦).
- 사례: 과거 3개 팀 협업이 필요해 백로그에 묻혔을 기능("지도에 서비스 제공자 표시")을 **한 명이 end-to-end 구축**.
- **병목 이동**: 생산성이 가속되면서 병목이 *엔지니어링*에서 *"무엇을 만들지"라는 전략적 질문*으로 이동.

## 위키 내 자매 개념

- [[verifiable-goals]] — *"원하는 결과를 정의한다"* 는 곧 **verifier를 먼저 정의**하는 것. outcome engineering의 *result*(스크린샷/테스트 통과)는 verifiable-goals의 *verifier* 와 같은 자리에 있다. 두 framing이 사실상 같은 원리를 조직 관점(Nextdoor) vs 코딩 원칙 관점(multica CLAUDE.md)에서 서술.
- [[sprint-contract]] — 코드 작성 *전에* "done의 정의"를 못 박는 다중 에이전트 인공물. outcome을 계약으로 형식화한 형태.
- [[spec-driven-development]] · [[agent-org-adoption]] — 프롬프팅 대신 spec/plan을 쓰는 제품화(Spec Kit)와 조직 운영(Figma). 같은 *how → what* 전환의 2026-08 교차.
- [[harness-engineering]] — 원문은 Nextdoor가 에이전트에 *"clean environment and harness for investigation"* 를 제공한다고 언급. outcome을 향한 작업도 결국 harness 위에서 일어난다.
- [[agent-harness-design]] — outcome engineering은 *모델이 더 잘하게 되면서* 사람의 역할이 how→what으로 올라가는 사례. "harness가 인코딩한 가정이 stale된다"는 일반 원리의 인적(human-role) 버전.

- [[managed-agents]]의 **Outcome**(2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-2]]): 결과를 *과제 + 루브릭 + max iterations*로 선언하면 플랫폼이 채점 하위 에이전트를 붙인다. 이름이 같을 뿐 이 개념의 조직론과는 층이 다르다 — 제품 기능 차원의 "결과 선언".

## 대비 — context/prompt engineering과의 관계

[[context-engineering]]·prompt 반복이 *입력*을 정교화하는 영역이라면, outcome engineering은 *목표(출력 명세)*를 정교화하는 영역으로 프레이밍된다. 모델 capability가 올라갈수록 작업 무게중심이 입력 튜닝 → 결과 명세로 이동한다는 주장.

## 한계·주의

- 출처가 **벤더 케이스 스터디**라 정량 근거 없이 생산성·역할 변화를 *주장*한다. "병목이 엔지니어링이 아니다" 같은 진술은 Nextdoor 1개 조직의 경험담.
- "스택 위로 이동"이 모든 조직·도메인에 일반화되는지는 미검증.

## 입문 판본: "단계가 아니라 결과를" (2026-11-05 · [[tech-bridge-nick-saraev-shortest-claude-code-course]])

[[nick-saraev|Nick Saraev]](설명란 근거): *"In general, you want to describe the outcome and not the steps to get there."*(01:06~01:09) *"Claude can usually figure that part out."*(01:09~01:10) 위 절들과 달리 완료 조건이나 검증 기준은 붙지 않는다. 원칙만 전하는 입문자용 문장이다.

## References

- [[openai-nextdoor-codex]] — 원 출처 (OpenAI 고객 사례, 2026-06-09)
- 자매 개념: [[verifiable-goals]] · [[sprint-contract]] · [[harness-engineering]]

## 2026-12-16 — *That's not a business*: 빌드 통과 뒤의 사용자 행동 (Fabian Hedin · [[tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app]])

한국어 해설(내레이션 + 인터뷰 영어 원음 발췌 열 곳, 무캡션 없음 — 영어 인용은 en-orig의 원음 자리, ko-orig도 같은 영어를 잡았다).

- *"it's not only about capturing the build errors in the code, right? That's not a business."*(04:32~04:37) *"You can look are are people paying me if if I have this version of the product and so on."*(04:49~04:54)
- 제품의 답: *"러버블이 앱을 만들어 준 뒤에도 사람들이 어디를 누르는지 볼 수 있게 하고 여러 버전을 나눠 보여주는 기능까지 붙인 이유가 여기 있습니다."*(04:55~05:01)
- 해설의 맺음: *"손님이 무슨 행동을 하면 이 앱이 더 낫다고 말할 수 있을까요?"*(09:09~09:12) — 산출물(앱)이 아니라 결과(주문)를 기준으로 후보를 고른다.

## 2026-12-22 — "결과를 정하고 도구를 쥐여 주고 맡긴다" (OpenAI VB) ([[tech-bridge-vb-junior-hired-irrefutable-proof]])

[[vaibhav-srivastav|VB]](OpenAI 개발자 경험 팀)의 대담 해설에서 같은 처방이 일하는 방식의 1년 변화로 나온다.

- 전(원음): *"12 months back, I would spend so much time looking at each and every line of code that my agent would create."*(03:04~03:08)
- 지금(내레이션): *"그래서 VB는 일을 시킬 때 방법을 하나하나 적지 않습니다. 끝났을 때 무엇이 있어야 하는지 결과를 먼저 정합니다."*(03:37~03:44) 예 — 새 모델의 개발자 문서는 목표가 튜토리얼 한 편, 도구는 *"깃허브, 리니어, 슬랙."*(03:56~03:57)[=GitHub · Linear · Slack]
- 원음: *"I don't have a lot of custom instructions. I don't have like, you know, a lot of skills and so on. All I have is a set of plugins which are very important and I define an outcome"*(04:03~04:10)
- 내레이션의 정리: *"결과를 정하고 도구를 쥐어주고 맡긴다. 이 세 가지예요."*(04:16~04:20)

커스텀 지시와 스킬을 적게 두고 **플러그인(도구)과 결과 정의** 만 남긴다는 고백이 이 페이지의 *단계가 아니라 결과를* 에 하네스 쪽 근거를 더한다.

## 2026-12-27 — 앱은 완성됐는데 방은 여전히 없다 ([[tech-bridge-boris-cherny-software-singularity-what-is-left]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 Cherny의 개인 블로그 글(2026-12-21)이고 원문을 열어 숫자를 대조했다. ⚠️ 자기 보고다.

- 해설의 예: 달력도 초대장도 잘 되는 예약 앱이 나왔지만 월요일 아침 빈방은 없다. 부탁을 바꾼다: *"예약한 사람이 오지 않으면 다른 사람이 그 방을 쓸 수 있게 해주세요."*(05:40~05:43)
- 문제를 이렇게 적고 나면 버튼을 키우는 일이 소용없다는 것이 보인다. 결과를 정의하는 일이 할 일 목록을 줄인다.
- [[boris-cherny|Boris Cherny]]의 원문은 소프트웨어를 만드는 일의 대부분이 이제 *무엇을 만들지 또렷이 말하는 것* 이라고 적는다. → [[software-singularity]](신규)
