---
title: "소프트웨어 팩토리 (Software Factory)"
type: concept
category: architecture
tags: [software-factory, autonomy, sdlc, orchestrator-worker-validator, model-routing, verification, continuous-improvement, agent-org, factory-engineering, skill-loop, data-plane, open-source]
related: [orchestras-not-factories, defense-factory, loop-is-the-product, automatic-model-routing, deferred-tool-context, agent-readiness, generator-evaluator-pattern, sprint-contract, agent-swarm, verifiable-goals, reward-hacking, agent-org-adoption, outcome-engineering, codebase-gardening, model-mixing-economics, verification-bottleneck, factory-engineering, build-in-the-open, skill-self-improvement, spec-driven-development, risk-proportional-human-review, slop-cannon, automated-code-review, inner-outer-meta-loops, agent-trust-curve, back-pressure, expected-pain-planning, agent-platform-layers, model-swap-acid-test, tactical-vs-strategic-programming, no-ai-slop-manifesto, workshop-before-factory, factory-and-renaissance, factory-is-trigger-and-loop]
first-seen: tech-bridge-factory-software-factory
sources: [tech-bridge-factory-software-factory, tech-bridge-conductor-orchestras-not-factories, tech-bridge-warp-factory-engineering, tech-bridge-pocock-pr-bottleneck, tech-bridge-kent-beck-craft-augmented-development, tech-bridge-agentcraft-strategy-game, tech-bridge-lauren-tan-pocock-podcast-full, tech-bridge-tessl-harness-engineering-factory, tech-bridge-cooking-with-codex, tech-bridge-horthy-state-of-software-factory, tech-bridge-factory-bug-report-to-production, tech-bridge-anthropic-30k-merges-verification, tech-bridge-lauren-tan-all-code-is-slop, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-nadella-pragmatic-engineer-after-code-is-cheap, tech-bridge-zechner-ronacher-verification-is-overrated, tech-bridge-walden-yan-cognition-no-laptop-development, tech-bridge-thariq-shihipar-human-folder-unacceptable, tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages, tech-bridge-dex-horthy-twelve-rules-no-slop-factory, tech-bridge-armin-ronacher-workshop-before-software-factory, tech-bridge-steve-yegge-software-factories-trash-mountain, tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens, tech-bridge-ishaan-dey-judgement-is-the-last-job, tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]
created: 2026-10-02
updated: 2026-12-29
---

# 소프트웨어 팩토리 (Software Factory)

**코드 생성만이 아니라 신호 수집 → 우선순위 → 오케스트레이션 → 실행 → 검증 → 프로덕션 테스트 → 반복 → 학습까지, 소프트웨어 개발 생애주기 전체를 에이전트가 자율로 도는 루프.** 이 위키에서는 [[factory-ai|Factory]]의 [[tereza-tizkova|Tereza Tížková]]가 [[tech-bridge-factory-software-factory]]에서 처음 정의를 달았다.

> *"I would define the software factory as the whole loop the whole life cycle of developing software with autonomy which doesn't mean just coding and generating code by that I mean collecting all the signals reacting to user feedback to logs prioritizing what's important then orchestrating it all executing validating doing really good uh testing in production and then iterating on all this uh while also continuously improving in the process"* (00:47~01:18)

> ⚠️ **정의의 출처가 하나, 그것도 벤더다.** 화자는 "software factory"를 제품 이름 겸 범주로 파는 회사 소속이다. 용어 자체는 그보다 넓게 쓰인다(*"everyone is talking about software factory but only few people are actually building one"* 00:05~00:13). 이 페이지의 구조·수치는 **Factory의 정의**이고, 다른 화자가 같은 말을 다르게 쓰면 아래에 추가한다. → 두 번째 벤더 정의는 아래 **"두 번째 정의 — Warp"** 섹션([[tech-bridge-warp-factory-engineering]]), 세 번째 벤더 정의는 아래 **"세 번째 정의 — Tessl"** 섹션([[tech-bridge-tessl-harness-engineering-factory]]).

## 아닌 것으로 정의하기

| 아닌 것 | 이유 (en-orig) |
|---|---|
| **코딩 에이전트** | *"generating code writing code that's the easy part compared to all the others"*(02:27~02:32) |
| **코딩 에이전트 스웜** | *"it's not even a swarm of coding agents even thousands of agents"*(02:25~02:29) — 수를 늘리는 것이 정의가 아니다 |
| **컨설팅·추상 전략** | *"you can't invite a consultancy and just throw something in the middle of your organization. You should really be mindful and rebuild it from scratch"*(03:01~03:09) |

## 왜 지금인가

2023년 무렵 AutoGPT·BabyAGI가 이미 *반복하는 루프*를 시도했지만 환각·컨텍스트 길이·추론 품질, 그리고 *"good environments where the agents can actually work in the isolation"*(02:03~02:07)이 없어서 안 됐다. 화자가 든 지금의 조건은 그 역 — 특히 **컴퓨터 사용과 에이전트용 영속 VM**(14:13~14:25)이 실행형 검증을 가능하게 했다.

## 3원칙

Tereza는 소프트웨어 팩토리 짓기를 **사람 팀을 꾸리는 일**에 빗댄다 — 에이전트가 많아지면 *"it all can end up as a big chaos"*(03:28~03:31).

### ① Agnostic — 모델·도구·업무 방식에 비종속

- 기존 환경(Slack·GitHub)에 붙고 기존 구독을 가져오게 한다 — 누가 이길지 예측할 수 없으니까(04:40~05:03)
- 모델 비종속의 구현이 [[automatic-model-routing]] — 난이도 분류 → 임계값 → **임계값 위 최저가 모델**, 실패·공급자 장애 시 전환. ⚠️ *"for example 25%"* 절감(07:03~07:07, 벤더 벤치마크)
- 비용 쪽 레버: 사람별 기본 모델, 캐싱, 한도 대신 결과 확인, 라우팅(Coinbase 사례, 05:36~06:06) → [[model-mixing-economics]]

### ② Autonomous — 오래 믿고 맡긴다

- 권한·거버넌스를 주고 *"trust it to run really for a long time"*(03:49~03:53). ⚠️ *"a year or more years without the human in the loop"* 는 출처 없는 **예측**(03:53~03:58)
- 핵심 난제는 루프가 아니라 **완료의 정의** — *"how you define what it means to be done in the loop"*(10:03~10:05), 과제가 비결정적·열린 세계라서. 잘못 정의하면 테스트만 통과하는 **cheating**(11:08~11:23) → [[verifiable-goals]] · [[reward-hacking]]
- 구현: **Missions** (아래)

### ③ Always improving — 사람 조직처럼 배운다

- 새 팀원 온보딩처럼 코드베이스 이해·구조·문서를 주고, 배운 것을 팀에 공유하게(04:09~04:27)
- 도구 bloat → [[deferred-tool-context]] (⚠️ *"50% of tokens or more"*)
- 준비 안 된 코드베이스는 AI로 더 나빠진다(power law) → [[agent-readiness]] · [[codebase-gardening]]
- 관찰로만 배우는 암묵지 → plugins(스킬+컨텍스트 패키지)·AutoWiki(문서 자동 갱신) → [[agent-skills]] · [[llm-wiki-pattern]]

## 실행 구조 — Missions (orchestrator → sequential workers → validators)

```
오케스트레이터 ── validation contract(코드 전에 작성) ──┐
   │                                                    │
   ▼                                                    ▼
워커 1 → 워커 2 → 워커 3 …  (순차, 각자 병렬 서브에이전트)  →  검증자
   ▲                                                    │  scrutiny: 코드·린터·타입·테스트
   └──────────────── 피드백, 처음으로 ───────────────────┘  user testing: 가상 컴퓨터에서 클릭
```

- **순차** — *"they don't work in a swarm or parallel"*, 이유는 *"more fresh context and kind of fresh head"*(12:17~12:32). 동료가 코드를 봐 주는 것과 같다
- **검증자는 남이 쓴 코드를 판정** — *"the validators judge code that they didn't write"*(13:01~13:07) → [[generator-evaluator-pattern]]
- **validation contract** — 오케스트레이터가 *"written before any code is done"*(13:07~13:14) → [[sprint-contract]]
- **두 검증자** — 정적(scrutiny)과 실행형(user testing). 실행형은 *"doesn't care how it was made"*(13:35~13:38) — 결과만 본다 → [[agent-visual-qa]]
- ⚠️ 고객 미션 16시간 중 **검증 40%**(11:51~12:02, 1건) — 검증이 비용의 큰 몫이라는 [[verification-bottleneck]]과 같은 방향의 일화
- *"it's just a loop with smaller loops"*(14:47~14:49)

## 사람의 자리

추상화 사다리 — 사람이 계산기였던 시절 → 프로그래밍 언어 → 코딩 에이전트(가까이서 감시) → 소프트웨어 팩토리(*"we just monitor and decide what to build"* 20:48~20:51). ⭐ **사람은 what, 에이전트는 how**(20:54~21:02). 에이전트가 가져가는 것은 멋진 일이 아니라 정렬·회의·상태 공유(21:15~21:39). → [[outcome-engineering]]

## 비슷한 이름과의 구분

| | **소프트웨어 팩토리** (Factory) | **[[defense-factory\|방어 공장]]** (OpenAI) |
|---|---|---|
| 범위 | 개발 생애주기 전체 | 보안 — 발견·분류·교정·배포·검증 |
| 트리거 | 사용자 피드백·로그 등 신호 | **새 모델 릴리스**(새 사이버 역량) |
| 끝 | 프로덕션 테스트 → 반복 → 학습 | 검증 → 다음 모델 세대에서 다시 |
| 공통 | 사람 없이 **검증으로 닫히는** 상시 루프, "기계 속도" 지향 | 〃 |

방어 공장은 소프트웨어 팩토리의 **한 전문화된 라인**으로 볼 수도 있지만, 두 소스는 서로를 언급하지 않는다. → 둘을 같은 개념으로 묶지 않는다.

**[[loop-is-the-product]]**(Introspection)도 *신호 → 행동 → 검증 + 두 번째 개선 루프*로 거의 같은 골격을 말한다 — 차이는 단위: 그쪽은 **에이전트 제품 하나의 루프**, 이쪽은 **조직의 개발 공정 전체**.

## 긴장과 미해결

> ⚠️ **Contradiction: 스웜 대 순차.** [[agent-swarm]]은 문제를 쪼개 병렬로 주는 패턴을 다루고, OpenAI는 에이전트 1만 개를 말한다([[tech-bridge-brockman-agi-era-defender-window]]). Factory는 정의상 스웜을 배제하고 상위 흐름을 **순차**로 둔다(하위 잡일은 병렬 허용). 측정 비교는 어느 쪽도 없다.

- **"직접 지을까, 외주를 줄까"** — 화자가 의제로 꺼냈지만 답은 *"rebuild from scratch"* 뿐.
- **비용** — 의제 *"how much is this all going to cost?"*(00:26~00:29)에 대한 답은 라우팅·캐싱·지연 로딩의 **절감률**이지 총비용이 아니다. 검증 40%가 비용에서 차지하는 몫도 없음.
- **검증자의 독립성** — 다른 모델·다른 프롬프트인지 미발화.
- **사람이 루프에 언제 들어오는가** — *"monitor and decide what to build"* 외 승인 게이트·중단 조건이 없다. → [[risk-proportional-human-review]]

## 반론 — "공장이 아니라 오케스트라" (2026-10-02 · [[tech-bridge-conductor-orchestras-not-factories]])

[[charlie-holtz|Charlie Holtz]]([[conductor|Conductor]])는 같은 행사의 software factory 트랙 안에서 *"I honestly kind of hate the term. I think it's the wrong way of thinking about these new tools"*(14:26~14:34)라 하고, 사람이 *"factory line managers like pushing buttons"*(15:20~15:24)가 아니라 지휘봉을 든 지휘자로 사람·에이전트 혼성 팀을 이끌며 원할 때만 줌인하는 그림을 제시한다 → [[orchestras-not-factories]]. 근거는 측정이 아니라 10년 전 *"feature factories (…) just doesn't work"*(15:28~15:33)라는 일화와 도구 제작자의 언어 책임이다. ⚠️ 화자 회사명이 곧 그 은유(Conductor)이고, 그의 제품도 병렬 에이전트 관리 도구다. 같은 날 ingest된 이 페이지의 first-seen 소스(Factory)와 **같은 날 업로드**됐지만 서로를 언급하지 않는다.

## 두 번째 정의 — Warp: "SDLC 그 자체" (2026-10-03 · [[tech-bridge-warp-factory-engineering]])

[[warp|Warp]]의 [[zach-lloyd|Zach Lloyd]]는 같은 말을 **더 낮게** 정의한다 — *"There's nothing that complicated about loops. (…) This loop could literally just say like the software development life cycle. It's the same thing."*(03:15~03:25) 그리고 **채택 예측**을 붙인다: *"every company every open-source project will have at its core a software factory, kind of like the way that CI/CD became just like, "Oh, of course you have that.""*(08:33~08:44) ⚠️ 이 화자도 공장 인프라(Warp 에이전트 플랫폼)를 파는 쪽이고, 측정치는 없다.

**루프와 사람 칸**(03:25~03:50):

```
아이디어 → [에이전트] triage ─(쉽고 모호하지 않음)→ 바로 구현
                 └─(어려움)→ [에이전트] product spec + tech spec → [사람] spec 리뷰
→ [에이전트] 구현(클라우드) → [사람+에이전트] 코드 리뷰 → [에이전트] 검증(computer use·영상·스크린샷)
→ [사람] 제품 리뷰 → 출시 → [에이전트] 모니터링(크래시? 쓰이나?) → 맨 위로
```

**구성요소 넷**(07:51~08:13): 자동화 · 컨텍스트와 스킬 · 적시에 사람(*"when things get stuck on the factory"*) · 자기개선 루프.

**아키텍처**(12:22~13:11): 여러 입구(task tracker·Slack·Teams·터미널/IDE·모니터링) → **control plane**(일 분배) → **클라우드 샌드박스**(어느 harness·어느 model) → 그 아래 ⭐ **data plane** — *"something that lets agents remember what they've done, learn, um improve over time"*(13:01~13:11).

**측정과 skill loop**(13:11~14:35): 효율 = 출시량 대비 *"human time and token time"*(13:32~13:40). 루프의 전형은 **skill loop** — 공장 에이전트가 스킬을 돌리고 **observer 에이전트**가 적용을 지켜보며 스킬을 고친다; 예: 시니어가 리뷰 에이전트의 코멘트를 교정하면 observer가 다음 실행을 위해 리뷰 에이전트를 개선(14:17~14:33). → [[skill-self-improvement]]

**지을까 살까**: Uber는 내부 버전을 지었다(11:53~12:01, 같은 행사의 다른 발표). 그러나 *"to build a thing that actually scales is probably like you should probably focusing on your own product, not building this infrastructure"*(12:09~12:18) — 엔지니어링은 **튜닝**(*"are these the right skills for my domain?"* 17:09~17:14)에 남는다. → [[factory-engineering]]

**오픈소스 운영에 쓰기**: Warp는 5년 closed 끝에 오픈소스로 전환했고, 이유 하나가 **공개 공장** build.warp.dev였다(04:19~04:49). 노이즈 이슈·sloppy PR·리뷰 지옥을 공장으로 감당한다. → [[build-in-the-open]]

### Factory 정의와 비교

| | **Factory** (Tereza Tížková) | **Warp** (Zach Lloyd) |
|---|---|---|
| 정의의 높이 | 조직을 *"rebuild it from scratch"* | *"the software development life cycle. It's the same thing"* |
| 사람의 자리 | 루프 밖 — *"monitor and decide what to build"*, *"a year or more"* 무인 예측 | **루프 안 세 칸** — spec·코드·제품 리뷰. 코드 리뷰 투입은 리스크 관리(11:05~11:10) |
| spec | 오케스트레이터의 **validation contract**(코드 전) | 어려운 이슈만 **product spec(불변식) + tech spec(아키텍처)** |
| 검증 | scrutiny + user testing validator(가상 컴퓨터 클릭) | computer use로 영상·스크린샷, CI/CD |
| 개선 | deferred context · Agent Readiness · plugins/AutoWiki | **data plane** + **skill loop**(observer 에이전트) |
| 출시 후 | 프로덕션 테스트 → 반복 | **모니터링 에이전트**가 크래시·사용을 보고 맨 위로 |
| 짓기 | 처음부터 다시 | 대부분은 사서 **튜닝** |
| 측정 | 벤더 수치(25%·50%·40%) | 없음 — 효율 지표의 *정의*만 |

> ⚠️ **Contradiction: 사람 게이트의 위치.** 같은 "software factory" 아래 Factory는 사람을 **루프 밖 감독자**로(무인 1년 이상 예측), Warp는 **루프 안 고정 리뷰 칸**으로 둔다. 어느 쪽이 결과가 나은지 측정은 양쪽 다 없다.

> ⚠️ **Contradiction: 직접 지을까.** Factory: *"rebuild it from scratch"*(조직 재설계). Warp: 공장 인프라는 짓지 말고 핵심 제품에 집중, 튜닝만. 둘 다 그 인프라를 파는 회사다.

**은유에 대해**: Zach Lloyd는 공장 은유가 *"mechanizing or dehumanizing"* 으로 들릴 수 있음을 인정하면서도 *"leaning into it"*(19:14~19:23) — 핵심은 *"are you building something useful?"* 이고 taste가 들어가는 touch point는 사람 몫이라 한다. 위 Conductor 반론과 **사람이 중심**이라는 결론은 같고, 은유의 선택만 갈린다. → [[orchestras-not-factories]]

## 가속기와 브레이크 — Pocock (2026-10-09 · [[tech-bridge-pocock-pr-bottleneck]])

[[matt-pocock|Matt Pocock]]은 이 말을 *"probably the biggest buzz word of the day"*(01:02~01:05)로 부르며 두 축으로 나눈다. **가속기** — 사람이 아니라 결정론적 코드가 작업을 촉발한다(*"a classifier like Jev"* 가 이슈를 fix·reproduction으로 분류, PlanetScale의 느린 쿼리 리포트가 다른 작업을 띄움 — 01:48~02:05; *"All of this is not humans triggering it. It's uh deterministic code triggering it"* 02:06~02:12). **브레이크** — *"mechanisms that slow down, that increase quality"*(02:35~02:38), 세 겹: 자동 검사(CPU) → 자동 리뷰(토큰) → 사람 리뷰. 브레이크가 없으면 [[slop-cannon]](02:18~02:26).

| | Factory (Tížková) | Warp (Lloyd) | **Pocock** |
|---|---|---|---|
| 정의의 축 | 생애주기 전체의 자율 루프 | SDLC 그 자체를 짓는 일 | **가속기 vs 브레이크** |
| 리뷰 칸 | validators | *"the most painful part"* — 에이전트 먼저, 사람은 리스크 관리 | **발표 전체** — 브레이크 세 겹, one-way door만 전부 사람 |

⚠️ 01:20~01:48 자막 공백 — 가속기 목록 앞부분이 비어 있다.

## 반론 2 — "다크 팩토리는 언제나 탈선한다" (2026-10-09 · [[tech-bridge-kent-beck-craft-augmented-development]])

[[kent-beck|Kent Beck]]: *"anytime I've tried fully agentic the dark factory the dark software factory (…) there's no human involved There's no feedback. And that always goes off the rails. Always."*(30:46~31:17) 그리고 *"It's amazing while it's going off the rails"*(31:19~31:23) — 산출량은 인상적이지만 *"it's still complete crap"*(31:34).

- 이유는 피드백: 더 빠른 도구는 *"can create opportunities for feedback faster than we're prepared to gather that feedback or analyze that feedback"*(30:23~30:32).
- 다크 팩토리에서 배우는 것은 *"how unreliable the genie really is. But we already knew that."*(34:14~34:20)
- [[features-vs-futures]]로 보면 피드백 없는 기능 연속 = futures를 0까지 태우는 가장 빠른 길.

> ⚠️ **Contradiction.** Factory·Warp의 자율 루프(검증자·validator 포함)와 Beck의 *"no human (…) no feedback"* 은 **같은 것을 말하지 않을 수 있다** — Factory의 Missions는 validator를 둔다. Beck은 특정 제품을 겨누지 않고 **본인 경험 일반화**만 말한다(측정 없음). [[orchestras-not-factories]]와 같은 편, 근거는 다르다(역할·즐거움 vs 피드백 부재).

## 이름이 기능을 따라잡다 (2026-10-09 · [[tech-bridge-agentcraft-strategy-game]])

[[agentcraft|AgentCraft]]의 [[ido-salomon|Ido Salomon]]: *"Now it's called software factories, but at the time it was just doing stuff autonomously."*(06:13~06:18) — 오케스트레이터가 의도를 쪼개 로컬 컨테이너에서 격리 실행하고, 루프가 Twitter·GitHub를 훑어 백그라운드로 기능을 만드는 것(06:20~06:54). Factory·Warp의 정의(신호 수집부터 검증·학습까지의 SDLC 루프)보다 **훨씬 좁은 용법**이다 — *사람이 babysit하지 않는 자율 실행* 정도. ⚠️ 이 용법이 퍼지면 이 페이지의 *"아닌 것으로 정의하기"* 가 더 중요해진다(위키의 관찰).

## References

- [[tech-bridge-factory-software-factory]] — first-seen (Tereza Tížková, Factory)
- [[tech-bridge-figma-coding-agents]] — 이전에 한 단어로만 등장(*"계획만 있으면 그 위의 루프·워크플로·'software factory'"*)
- [[factory-ai]] · [[tereza-tizkova]] · [[defense-factory]] · [[loop-is-the-product]] · [[automatic-model-routing]] · [[deferred-tool-context]] · [[agent-readiness]]
- [[tech-bridge-conductor-orchestras-not-factories]] — 반론(Charlie Holtz, Conductor)
- [[tech-bridge-warp-factory-engineering]] — 두 번째 정의(Zach Lloyd, Warp) · [[warp]] · [[zach-lloyd]] · [[factory-engineering]] · [[build-in-the-open]]
- [[tech-bridge-pocock-pr-bottleneck]] — 가속기 vs 브레이크(Matt Pocock) · [[slop-cannon]]
- [[tech-bridge-kent-beck-craft-augmented-development]] — 반론 2(Kent Beck, 다크 팩토리)
- [[tech-bridge-agentcraft-strategy-game]] — 좁은 용법(Ido Salomon, AgentCraft)
- [[tech-bridge-lauren-tan-pocock-podcast-full]] — 다크 팩토리 수용(Lauren Tan, *"It kind of is"*)
- [[tech-bridge-tessl-harness-engineering-factory]] — 세 번째 벤더 정의(Dru Knox, Tessl) · [[tessl]] · [[dru-knox]] · [[inner-outer-meta-loops]]
- [[tech-bridge-cooking-with-codex]] — 하네스 제작사의 목표, "기계를 만드는 기계"(Charlie Guo, OpenAI) · [[charlie-guo]]

## 다크 팩토리 수용 — "It kind of is" (2026-10-10 · [[tech-bridge-lauren-tan-pocock-podcast-full]])

[[matt-pocock|Matt Pocock]]: *"this isn't a dark factory, right? This the lights are on, right?"*(50:44~50:49) — [[lauren-tan|Lauren Tan]]: ***"It kind of is. Yeah, actually."***(50:49). ⚠️ 당사자 진술, 독립 확인 없음.

- **어떤 의미에서 어두운가**: *"if my agents are merging their own pull requests it's sort of become dark where I go to sleep my agents now work 24/7"*(50:56~51:05). 영역별 chief of staff(코디네이터) *"more than 10"*(51:05~51:10), PR마다 verifier 에이전트가 앱을 퍼징하는 [[pstack|Pstack]] *full autopilot*(51:42~52:21), 사람은 *"I'll review it in the morning by looking at my commit history"*(52:49~52:52) 후 되돌리거나 린트 규칙을 더한다.
- **이름에 대한 태도**: 같은 대담 초반 *"I've never really liked the term software factory. Not because you know it's not accurate"*(10:14~10:22) — 싫은 것은 품질·장인정신을 떠올리지 않는 **함의**다. 대안 비유는 미슐랭 주방([[agent-manager-analogy]]), 표본 리뷰에서만 *"the factory analogy is a bit more apt"*(48:47~48:52).
- **진행자의 구분**: 다크 팩토리를 Karpathy의 원래 *vibe coding*(코드가 거의 존재하지 않는 것)으로 읽으면 Lauren의 방식은 반대 — 코드와 환경이 본질(53:45~54:05). Lauren: *"maybe there's a dimmer switch"*(54:11~54:15).

> ⚠️ **Contradiction: 위 "반론 2"(Kent Beck)와.** Beck은 *"no human involved There's no feedback. And that always goes off the rails. Always."* Lauren은 다크 팩토리를 **받아들이고 잘 잔다**(*"I'm sleeping so much better now"* 53:10~53:12). 다만 Lauren의 구조엔 **verifier 에이전트 + 아침의 사람 사후 리뷰 + 환경 교정**이라는 피드백이 있다 — Beck이 겨눈 *"no feedback"* 이 아니다. 둘 다 측정은 없다. 그리고 Lauren 스스로 *"it's very hard to get to this point"*(50:15~50:18), 첫날은 *"very scary"*(53:18~53:20)였다고 한다.

## 세 번째 정의 — Tessl: 산출물 기준, 세 기둥의 순서 (2026-10-11 · [[tech-bridge-tessl-harness-engineering-factory]])

[[tessl|Tessl]]의 [[dru-knox|Dru Knox]]: *"a software factory is any agentic system where all of the end product of what you're building and shipping to users is created by agents and your software engineering teams effectively focus on building the factory."*(02:11~02:27) — *"everyone on your team effectively becomes internal tool builders"*(02:38~02:43). ⚠️ en-orig 01:49~02:11이 비어 있어, `en`·ko에만 있는 *"엄격한 정의는 없다"* 는 서두는 인용하지 않는다.

**세 기둥 — 순서가 있다**(02:47~04:20):

| 기둥 | 정의 | 루프 |
|---|---|---|
| autonomy | *"how much human intervention do you need to get to the right answer"*(03:00~03:04) | inner |
| automation | *"how much can you let them run (…) How much do you need to review or build trust in the solution before you accept it?"*(03:21~03:27) | outer |
| quality | *"how good is the product that you're actually producing for your users?"*(03:58~04:01) | meta |

*"You can have high autonomy (…) but low automation because you don't trust it yet."*(03:30~03:41) → *"improving autonomy, then improving automation, all while keeping quality constant."*(04:11~04:20) → [[inner-outer-meta-loops]] · [[agent-trust-curve]]

**보상은 속도가 아니라 품질**: 속도는 *"a very shortterm phenomenon"*(04:43~04:49), *"the idea of a backlog kind of goes away"* → 테스트 품질·아키텍처 리팩터링에 쓸 여력(05:06~05:18). 지표: manual takeovers ↓ · human PR comments ↓ · 사람 입력 없이 시작된 PR ↑ · 품질 유지 후 ↑(19:26~19:50).

| | Factory (Tížková) | Warp (Lloyd) | Pocock | **Tessl (Knox)** |
|---|---|---|---|---|
| 정의의 축 | 생애주기 전체의 자율 루프 | SDLC 그 자체를 짓는 일 | 가속기 vs 브레이크 | **산출물 전부를 에이전트가 + 기둥의 순서** |
| 품질은 어디서 | validators | 리뷰(리스크 관리) | 브레이크 세 겹 | **백로그 소멸로 생긴 여력 + meta loop** |
| 사람의 자리 | 무엇을(what) | 루프의 고정 칸·taste | one-way door 리뷰 | PR 코멘트·수동 인수 — **줄여야 할 지표** |

> ⚠️ **Contradiction: 위 "반론 2"(Kent Beck)와.** Knox: *"ultimately we think you can raise quality once you have a factory"*(04:22~04:29). Beck: 다크 팩토리는 *"always goes off the rails"*. 다만 Knox의 지표는 사람 코멘트·수동 인수를 **세는** 구조라 Beck이 겨눈 *"no feedback"* 상태가 아니다. 둘 다 측정 없음, Knox는 팩토리 인프라 벤더(⚠️ 당사자 진술). Pocock과는 품질의 원천(브레이크 vs 여력)이 갈린다.

## 하네스 제작사의 목표로 — "기계를 만드는 기계" (2026-10-11 · [[tech-bridge-cooking-with-codex]])

[[openai|OpenAI]]의 [[charlie-guo|Charlie Guo]]가 [[codex|Codex]] 워크숍을 이 말로 맺는다: *"how do we figure out how to build the machine that builds the machine right I think like it is one thing to sit with a coding agent and build a single piece of software is another thing to start zooming out and say actually I want to build a software factory right I want to build a system that um that then builds individual pieces of software on an assembly line"*(1:03:53~1:04:14). 그 앞의 사다리: *"have you asked Codex?"* → 루프(*"loop maxing"*) → 무엇이 막았나(맥락·권한) → 하나에서 여럿으로 → *"why does this process need a human at all"*(1:02:12~1:03:23).

- 데모로 보인 조각: Slack 피드백을 30분마다 분류 → 버그·기능 요청은 worktree 스레드에서 PR → 리뷰어 독촉, *"imagine then you wake up and this is a bit like that software factory where all the PRs are ready"*(54:40~54:45).
- Factory(신호 → 검증 → 학습의 루프)·Warp(SDLC 그 자체)·Tessl(위 세 번째 정의)에 이은 **네 번째 화자, 이번엔 범용 하네스 제작사.** 정의를 따로 주지 않고 **조립 라인 은유**만 쓴다.
- 사람의 자리: *"we do still want humans in the loop like where they need to be"*(1:03:44~1:03:48) — Kent Beck의 *"다크 팩토리는 언제나 탈선한다"* 와 Lauren Tan의 *"It kind of is"* 사이에서 **"필요한 곳에만"** 으로 선다(위키의 독해).
- ⚠️ 당사자 진술. ko는 PR을 **"홍보"**(54:42, 54:56)로 옮긴다.

## 반론 3 — "unattended models will not improve or maintain your code base quality" (2026-10-15 · [[tech-bridge-horthy-state-of-software-factory]])

[[dex-horthy|Dex Horthy]]([[humanlayer|HumanLayer]]): 공장은 AI 이전부터 있었다 — *"software factory is not an AI thing. This has been around since 1968."*(02:24~02:27, 출처 미제시). 2022년형 공장(트래커 → 빌드 → 테스트 → PR → CI·사람 리뷰 → 카나리 → 사용자 피드백 → 모니터링)에서 agentic형은 **builder 한 칸만** 바뀌었고 리뷰는 여전히 병목이다(04:31~04:47). 그 끝의 *"lights-off software factory"*(04:49~04:50, `en`·ko는 *"dark"*)에 대한 판정: *"unattended models will not improve or maintain your code base quality over time."*(05:17~05:23) 원인은 *"maintainability has no fast oracle"*(06:13~06:15) — RL이 좋은 아키텍처를 보상하지 못한다. 근거로 [[slopcodebench|SlopCodeBench]](GPT-5.5 14.8%, 06:53~06:59)와 Steve(Gas Town)의 입장 변화(08:33~08:43). 결론 *"for now we should probably read the code"*(09:03~09:07). 다만 *"theoretically, if you invest into all this other stuff, you could like, probably get uh, close to a place where where this would actually work"*(05:03~05:11) — **원리적 불가능이 아니라 "지금은 아니다"**. Kent Beck(반론 2)과 같은 편이고, Lauren Tan의 수용(*"It kind of is"*)과 반대 → ⚠️ Contradiction 유지. 처방은 공장에 사람의 관행을 다시 까는 "12 factor factories"(실제 9개): [[expected-pain-planning]] · 시각적 정렬 · [[back-pressure]] · anti-slop 규칙 · 피드백·인시던트 → 에이전트 PR · feature flag 실험 · 세션에서 compound. 도구 쪽은 [[agent-platform-layers]].

## 같은 회사의 두 번째 정의 — 도입 순서·조직 축·표면 비종속 (2026-10-17 · [[tech-bridge-factory-bug-report-to-production]])

[[davis-palmie|Davis Palmie]]([[factory-ai|Factory]]): *"the software factory, which is the system of agents that will take you from input signal to production deployment."*(06:11~06:20) 골격은 Tereza 판본과 같다. *"coding was the easy part. This actually was never the bottleneck."*(04:48~04:53)이라고 하고, 추상화 사다리(*"From tokens to files to context, now to entire systems."* 01:33~01:38)도 같다. 새로 더하는 것은 셋이다.

- **도입 순서**: *"you don't want to jump into that all at once"*(06:54~06:57). 첫걸음은 *"start with something narrow and verifiable, like incident triage"*(07:06~07:09)이고, 루프는 마지막이다: *"You want to automate the individual pillars first before you turn this system into a loop."*(15:11~15:17) → [[agent-trust-curve]]
- **조직 축**: *"your software factory should take this pain from O of N to O of 1 conservatively."*(11:24~11:30) 가드레일·에이전트·문서·테스트 정책을 *"just one time"* 정의해 조직 전체에 표준화한다(11:32~11:44). 기준은 *"everyone is pulled to the highest bar, not the lowest common denominator."*(11:49~11:53)
- **표면 비종속**: *"even though humans and agents may use different surfaces, everything should share the same underlying harness and context."*(12:54~13:02)

바탕에는 [[agent-readiness]] **8기둥**이 있다. 잴 것은 *"outcomes, not tokens"*(16:18~16:22)다 → [[trusted-throughput]]

> ⚠️ **Contradiction(같은 회사 안): 3원칙이 다르다.** Tereza(10-01 업로드)의 3원칙은 **agnostic · autonomous · always improving**, Palmie(10-15 업로드)의 3원칙은 **model agnostic · sovereign deployment · SDLC 통합**이다. 겹치는 것은 비종속 하나뿐이다. *autonomous* 자리에 배포 주권이, *always improving* 자리에 SDLC 통합이 들어간다. 두 발표 모두 *"principles"* 라고 부르며 서로를 언급하지 않는다. 회사의 공식 프레임이 바뀐 것인지 청중에 맞춘 것인지는 알 수 없다.

> ⚠️ **사람의 자리.** Palmie는 *"Humans need to stand as validation gates in this factory"*(15:51~15:55)라고 하고 *"Engineers will not be replaced, but judgment and prioritization now beat mechanical implementation skill."*(15:36~15:43)이라고 한다. Tereza의 루프 밖 감독자보다 이 페이지의 Warp 쪽(사람 게이트)에 가깝다. 다만 *"code does not have to be written by hand"*(16:01~16:03)라고 할 뿐 코드를 읽으라고는 하지 않는다. 그 점에서 Horthy 편의 *"for now we should probably read the code"* 와 갈린다. 벤더 발표이고 측정은 없다.

## lights-on과 dark를 가르는 정의 — "harnessing loops at scale" (2026-10-31 · [[tech-bridge-anthropic-30k-merges-verification]])

[[addy-osmani|Addy Osmani]]([[anthropic|Anthropic]] 쪽, 본인 1인칭)의 정의: *"software factory is harnessing loops at scale"*(01:00~01:02). 그리고 두 공장:

- **lights-on**: *"agents that are helping you um with planning, building, checking, and shipping code again and again, but you as a person still apply your judgment and taste inside the picture."*(01:04~01:14)
- **dark**: *"a little bit closer to how, you know, a car factory with robotics might be working"*(01:18~01:22) — 사람은 *"thinking about intent"* 로 물러나고 *"the greatest of exceptions"* 에만 불려 온다(01:29~01:35).

Pocock의 *"the lights are on"*(10-10) · Horthy의 *"lights-off software factory"*(10-15)가 이름으로만 쓰던 구분이 여기서 **사람의 판단 · taste가 루프 안에 있는가**라는 기준을 얻는다. 대부분의 팀은 그 사이에서 *"how do I get further and further into automation in a way that I can trust it"*(01:43~01:46)을 찾는 중이라고 본다. 진행 쪽([[manish-kapur]] 추정)의 맺음은 *"We will get to software factories very soon, if not next year"*(10:51~10:54)와 *"autonomy is earned"*(10:48~10:51), 조건은 *"independent automated verification inside each loop of your factory"*(10:56~11:00) → [[layered-verification-every-loop]].

> ⚠️ Kent Beck(반론 2) · Horthy(반론 3)의 *dark factory는 탈선한다 / 지금은 아니다* 와 달리 이 대담은 dark를 **도달 목표**로 놓는다. 다만 Addy 본인은 Anthropic이 dark라고 말하지 않는다 — 그가 설명하는 워크플로(사람이 증거를 확인, 이름 붙은 책임자)는 lights-on 쪽이다.

## 2026-11-17 — *"이건 사람이 빠진 무인 공장이 아니다"* ([[tech-bridge-lauren-tan-all-code-is-slop]])

Lauren Tan 발표 해설이 본인 X 게시물(*not a dark factory*)을 인용한다: *"이건 사람이 빠진 무인 공장이 아니다."*(10:41~10:43) 같은 발표에서 사람은 코드 대신 검증 결과물(영상 · 스크린샷 · 다이어그램)을 본다. ⚠️ 위 10-10 절의 *"It kind of is"* 와 방향이 다르게 들리지만 게시물 원문 · 시점을 열지 않아 입장 변화인지 맥락 차이인지 판단하지 않는다. 챕터 제목 *나쁜 루프를 자동화하지 마라* 의 본론은 무캡션이다.

## 2026-11-19 — 진행자는 공장이라 부르고 당사자는 싫어한다 ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Lightcone 인터뷰 해설: *"진행자들은 이걸 소프트웨어 공장이라고 부릅니다."*(06:46~06:48) 정작 [[lauren-tan|Lauren Tan]]은 그 말을 좋아하지 않고, 얼마 뒤 X에 썼다고 한다 — *"필요한 건 좋은 소프트웨어 엔지니어링 그리고 토큰을 옳은 곳에 쓰는 일이라고요."*(06:53~06:57) ⚠️ X 글은 미열람, 해설 전달. 11-17 편의 *이건 사람이 빠진 무인 공장이 아니다* 와 같은 게시물인지 확인하지 않았다. 이 페이지가 기록해 온 **이름에 대한 당사자의 거리 두기** 가 두 소스째다.

## 2026-11-20 — Microsoft CEO의 공장: 블로그 두 편 · 변화 셋 · 브라운필드의 바닥 ([[tech-bridge-nadella-pragmatic-engineer-after-code-is-cheap]])

[[satya-nadella|Satya Nadella]]도 이 말을 쓴다 — 다만 *"사티아도 아직 감을 잡는 중이라며 블로그 두 편을 가리킵니다."*(03:50~03:53) ⚠️ 한국어 해설의 전달, 공식 글 미열람.

- **사례 둘** — Copilot Cowork 팀: *"엔지니어 아홉 명이 하루에 풀 리퀘스트 1,211개를 머지했다고 요."*(04:12~04:16) / [[github-copilot|GitHub Copilot]] 런타임: 80만 줄 넘는 Rust를 주로 개발자 한 명이 몇 달 만에. ⚠️ *하루* 가 최고 기록인지 평균인지, revert · 품질 수치는 캡션에 없다. 같은 Cowork 팀의 **첫 Rust 이전은 되돌렸다** — 공장 서사에 드문 실패 기록.
- **변화 셋** — *"코드는 입력에서 출력이 됐고 그래서 스펙과 의도가 중요해졌습니다."*(04:32~04:34) *"공장에서는 모든 게 문서로 남아서 신입의 온보딩이 오히려 쉬워졌다고요."*(04:36~04:38) 그리고 운영 로그가 돌아와 수정 → 검증 → 배포로 닫히는 고리(원음: *"it's sort of the ability to take my production logs and then to be able to verify the fix"*(04:47~04:52)).
- **공장을 짓는 것도 일** — Azure 네트워크 팀: *"일을 직접 하던 팀이 이제 일을 하는 공장을 지었습니다. 그래도 그 역시 일이라고 사티아는 덧붙입니다."*(05:45~05:49) 위 Warp의 *factory engineering* 과 같은 쪽이다.
- ⭐ **바닥은 그대로** — *"새 공장을 지어도 바닥의 빌드와 CICD는 그대로입니다. 브라운필드에서는 거기가 가장 풀기 어려운 병목이라고 사티아는 말합니다."*(06:34~06:39) → [[greenfield-vs-brownfield-agent-risk]]
- **채용** — 신입 채용 둔화는 *공장을 짓느라* 그런 것이라는 전망(수치 없음).

이 페이지의 화자들은 지금까지 공장을 파는 쪽(Factory · Warp)이거나 안에서 돌리는 쪽(Anthropic · xAI)이었다. 하이퍼스케일러 CEO가 자사 팀을 예로 든 것은 처음이다.

## 2026-11-21 — 다크 팩토리: *돈이 되면 생길 것이고 아직 본 적은 없다* ([[tech-bridge-zechner-ronacher-verification-is-overrated]])

[[pi-coding-agent|Pi]]를 만드는 [[mario-zechner|Mario Zechner]]와 [[armin-ronacher|Armin Ronacher]]의 판정(한국어 해설의 전달).

- 정의: *"이슈가 들어오면 알아서 고쳐 내보내는 공장 말입니다."*(11:51~11:55)
- Ronacher가 친구와 나눈 대화의 요지: *"공장은 돌아가는데 아무도 안 보고 토큰만 쓰고 있었던 거죠."*(12:19~12:21) ⚠️ 대화 자체(12:01~12:19)는 무캡션 — 누구의 어떤 공장인지 모른다.
- Zechner의 결론: *"돈이 되면 생길 것이고 아직 본 적은 없다."*(12:27~12:31) 블로그의 문장(내레이션이 옮김): *"제품 코드를 100% AI가 쓴다는 회사들은 상상할 수 있는 최악의 쓰레기를 꾸준히 내놓는다."*(12:33~12:38)
- 그들 자신의 반(半)공장: Pi 저장소에는 이슈 분류 봇이 있고(*"봇은 버그가 진짜인지 살피고 재현해 본 뒤 고칠 방법과 우선순위를 붙입니다."*(04:37~04:41)) 자동 수정에는 조건이 붙는다 — *"조건은 셋입니다. 라벨, 지금 코드에서 실패하는 테스트, 그리고 고친 뒤에 통과. 기능 작업은 예외고요."*(05:31~05:37) 그리고 유지보수자가 *"자동으로 고친 이슈의 변경 내역까지 꽤 많이 읽습니다."*(05:42~05:43)

이 페이지의 벤더 자기 보고들 옆에 놓을 회의론이다. 위 11-17 절의 [[lauren-tan|Lauren Tan]](*사람이 빠진 무인 공장이 아니다*)과 결론은 닿아 있으나 근거가 다르다 — Tan은 검증 층을, 이쪽은 사람의 이해를 든다. ⚠️ 수치 없음, 단정의 근거는 블로그 한 문장과 무캡션 일화.

## 2026-11-22 — Cognition의 공장: *기본값은 자율주행* 과 사람 승인 없는 머지 999개 ([[tech-bridge-walden-yan-cognition-no-laptop-development]])

[[cognition|Cognition]]의 [[walden-yan|Walden Yan]]이 AI Engineer Code Summit(2026-11-12)에서 한 발표의 한국어 해설. 첫째 변화로 꼽은 것이 *소프트웨어 공장이라는 생각* 이다.

- 정의: *"버그 신고가 들어오면 분류부터 구현, 테스트, 리뷰까지 데빈이 합니다. 배포와 장애 대응도 마찬가지입니다. 사람은 판단이 필요할 때만 불러옵니다."*(01:25~01:33) 챕터 제목은 *기본값은 자율주행*.
- 공장을 고치는 고리: *"에이전트가 일을 하고 다른 에이전트가 그 일하는 방식을 고칩니다."*(05:26~05:28) → [[run-trace-skill-distillation]]
- 조직 축: 역할별 분업(기획자 · 엔지니어 · QA · 온콜)을 없애고 *"두 세 명 짜리 작은 팀, 포드로 쪼갰습니다."*(02:18~02:20) — 2026-10-17 [[factory-ai|Factory]] 절의 *조직 축* 에 대응하는 구체 형태다.
- ⭐ 숫자: 새로 만든 안드로이드 앱에서 *"1,134개 중 999개는 사람의 승인 없이 머지되었습니다."*(08:46~08:48) 사람의 품은 *"메시지 183개입니다."*(08:36~08:37) 발표 원음(두 자막 트랙 일치): *"escalating only the most important decisions to a human at the end of the day."*(08:07~08:11)
- 전사 그래프: 머지된 PR 40배 · 엔지니어 2.7배(1년).

이 페이지의 벤더 자기 보고들 가운데 **사람 승인을 뺀 머지의 비율(약 88%)을 숫자로 낸 첫 사례** 다. 어제 [[mario-zechner|Zechner]]의 *아직 본 적은 없다* 바로 다음 날 들어온 반대쪽 보고이기도 하다. ⚠️ 범위가 좁다 — 기존 iOS 앱을 설계도 삼아 맞춰 가는 신규 앱 하나이고 아직 공개 테스트 중이다. 해설의 맺음: *"사람 승인 없는 머지가 어디까지 안전한지도 이 발표에는 나오지 않았습니다."*(10:05~10:08) 발표자는 *"it's not a slop application."*(08:53~08:55)이라고 하지만 근거는 캡션에 없다.

## 2026-11-23 — 공장이면서 공방: 산업 혁명과 르네상스가 동시에 ([[tech-bridge-thariq-shihipar-human-folder-unacceptable]])

[[thariq-shihipar|Thariq Shihipar]]의 발표(한국어 해설 전달, 원음 무캡션)는 공장을 부정하지 않고 그 옆에 다른 것을 놓는다.

- *"그는 지금의 AI를 산업 혁명이면서 동시에 르네상스라고 봅니다."*(03:34~03:37)
- 공장 쪽은 이미 왔다: *"소프트웨어 공장이라는 말이 흔해졌고 소프트웨어 만들기는 더 이상 병목이 아니게 됐습니다."*(03:41~03:45)
- 둘의 경쟁은 다르다: *"산업화는 빠르고 믿을 수 있고 싸게 내 놓는 경쟁입니다. 르네상스는 아무도 본 적 없는 것을 내 놓는 일이고요."*(03:46~03:52) *"지금은 둘이 동시에 돌아간다는 겁니다."*(04:21~04:23)
- 공방 쪽의 재료로 꼽은 것: *"빠르고 표현력 있고 고치는 즉시 반영되는 새 언어, 새로운 데이터베이스와 서버, 운영체제와의 새로운 상호작용, 다시 읽어볼 만해진 옛 HCI 연구, 새로운 미학, 그리고 쓰는 사람이 고쳐 쓸 수 있는 소프트웨어."*(10:18~10:32)

위키의 읽기: [[orchestras-not-factories]]가 공장 은유 자체를 반대한다면 이것은 **병치** 다 — 공장의 지표(속도 · 신뢰 · 비용)로 잴 수 없는 일이 따로 있고, 그 일에는 사람이 코드를 읽고 고르는 구조가 필요하다는 것([[human-readable-folder]]). 같은 행사에서 하루 전 소스 [[tech-bridge-walden-yan-cognition-no-laptop-development]]가 공장 쪽의 숫자(사람 승인 없는 머지 999개)를 냈다. ⚠️ 원음(03:54~04:19)은 무캡션.

## 2026-11-24 — 불을 전부 끈 공장은 싫다: *방마다 밝기 스위치* ([[tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages]])

[[matt-pocock|Matt Pocock]]의 NetworkChuck 대담 해설(내레이션 전달, 원음 무캡션)에서 다크 팩토리에 대한 그의 입장이 한 줄로 나온다.

- 모듈 하나는 꺼도 된다: *"그러면 모듈 안은 마음껏 바꿔도 됩니다. 메트 표현으로는 그 방은 불을 꺼도 되는 거죠."*(10:26~10:30) → [[deep-modules]]
- 공장 전체는 아니다 — 불을 전부 끈 채 에이전트만 일하는 공장은 싫다고 했다는 전달(10:32~10:34, ASR *공장을 싫다고*)에 이어: *"대신 방마다 밝기를 조절하는 스위치를 달자는 겁니다."*(10:36~10:38)

11-21 절(*돈이 되면 생길 것이고 아직 본 적은 없다*)이 다크 팩토리의 존재를 물었다면 여기서는 **단위** 가 바뀐다 — 켜고 끄는 것은 공장이 아니라 모듈이고, 끌 수 있는 조건은 좁은 입구와 그 입구로 도는 테스트다(위키의 읽기). 같은 대담의 틀로는 전술은 맡기되 전략은 사람이 쥔다는 말이다. → [[tactical-vs-strategic-programming]](신규)

## 2026-11-26 — *그냥 좋은 엔지니어링* : 한 칸만 바뀐 공장의 규칙 12가지 ([[tech-bridge-dex-horthy-twelve-rules-no-slop-factory]])

[[dex-horthy|Dex Horthy]]의 Code Summit 발표 해설(내레이션 전달 + en-orig에 잡힌 원음 조각). 10-15 절(반론 3)의 화자가 같은 그림을 다시 그리고 목록을 채웠다.

- 정의: *"그는 결론부터 꺼냅니다. 소프트웨어 공장은 그냥 좋은 엔지니어링이라는 겁니다."*(01:21~01:24) *"에이전트 시대에 바뀌는 건 딱 한 칸입니다. 사람이 만든다가 에이전트가 만든다로 바뀌는 거죠."*(01:38~01:42) *"공장을 새로 짓는 게 아니라 원래 공장의 한 칸을 바꾸는 겁니다."*(01:45~01:48) (10-15의 원음은 *since 1968* 이었고 이 편의 내레이션은 *30년 전부터* 라고 한다 — 가리키는 것이 다를 수 있어 모순으로 올리지 않는다.)
- 본인은 공장 반대자가 아니라고 한다(원음, 단일 트랙): *"I actually love software factories. I'm a huge fan"*(00:59~01:02)
- 키우는 방향은 둘 — 일을 시작시키는 앞 압력과 걸러 내는 뒤 압력 → [[back-pressure]]. 목표: *"일은 자동으로 시작되고 사람 손에 닿을 때쯤엔 쉬운 문제는 이미 다 고쳐져 있어야 한다는 겁니다."*(02:44~02:49)
- 공장의 목적: *"공장의 목적은 사람의 지렛대를 키우는 것, 우리 시간을 가장 값지게 쓰는 것이라고 했습니다."*(08:55~08:59)
- 해설의 세 줄 정리: *"앞에서 밀고 뒤에서 거는 루프, 기계가 잡을 건 기계에게 맡기는 도구, 그리고 사람이 끝까지 쥐는 판단."*(11:58~12:04)
- 근거 수치가 갱신됐다: [[slopcodebench|SlopCodeBench]] 엄격 기준 1등이 16.33%(10-15에는 GPT-5.5 14.8%). 그래서 결론은 *"사람이 시스템과 코드를 계속 이해하고 있어야 한다는 겁니다."*(05:14~05:17)

위키의 읽기: 같은 행사의 [[tech-bridge-walden-yan-cognition-no-laptop-development]](기본값은 자율주행)와 [[tech-bridge-lauren-tan-all-code-is-slop]](판정을 검사로)에 견주면 Horthy는 여전히 사람 쪽에 무게를 두지만, 이번에는 *슬롭도 도구다*(시제품 · 수요 확인에는 대충 만든 코드도 괜찮다)와 *검토하지 않은 출력이 다 나쁜 것도 아니다* 를 함께 말한다 — 11-24 절의 *방마다 밝기 스위치* 와 같은 방향이다. 반론 3의 ⚠️ Contradiction(Lauren Tan의 수용과 반대)은 그대로 둔다. 선언은 → [[no-ai-slop-manifesto]](신규).

## 2026-11-26 — 공장보다 공방을 먼저: 시작한 141개와 손보는 열 개 ([[tech-bridge-armin-ronacher-workshop-before-software-factory]])

[[armin-ronacher|Armin Ronacher]]의 [[ai-engineer|AI Engineer]] Code Summit 발표 *Build the Workshop Before the Software Factory*(한국어 해설 전달 · 원음 무캡션). 위 11-21 절에서 *다크 팩토리는 아직 본 적 없다* 던 사람이 엿새 뒤 편에서는 **순서** 를 말한다.

- 첫 슬라이드(내레이션이 옮김): *"모두가 소프트웨어 공장을 지으려 한다. 그런데 자기를 포함한 대부분은 공방에서 이 도구를 잘 쓰는 법 조차 아직 못 배웠다."*(00:38~00:43)
- 공장이 내놓는 것에 대한 평: *"그가 바라는 건 대량 생산된 슬롭, 그러니까 대충 찍어낸 결과물이 아니라 더 높이 겨누는 훌륭한 소프트웨어입니다."*(00:45~00:51)
- 자기 숫자: *"여덟 달 동안 AI로 프로젝트를 141개 시작했습니다."*(00:06~00:07) *"그런데 한 달에 닷새 넘게 손본 건 매달 열 개 남짓입니다."*(00:09~00:12) — 에이전트 시간은 하루 여섯 시간에서 마흔세 시간으로 늘었는데 프롬프트 수는 그대로다.
- 결론: *"완전히 자동화해도 사람이 관심이 떠나면 프로젝트는 멈춥니다."*(04:53~04:55) *"그래서 공장보다 공방을 먼저 짓자는 겁니다."*(05:01~05:02) → [[workshop-before-factory]](신규)

위키의 읽기: 이 페이지의 벤더 보고들은 공장의 **산출**(머지 수 · PR 수)을 세는데 이 발표는 **생존**(한 달에 닷새 넘게 손본 프로젝트)을 센다. 11-21 절의 *공장은 돌아가는데 아무도 안 보고 토큰만 쓰고 있었던 거죠* 에 자기 숫자를 붙인 셈이다. 11-23 절의 [[thariq-shihipar|Thariq Shihipar]](*공장이면서 공방*)가 둘을 나란히 놓는다면 이쪽은 앞뒤로 놓는다. ⚠️ 한 사람의 자기 계측(n=1)이고 팀 단위 공장에 대한 자료는 아니다. 논증의 대부분은 무캡션.

## 2026-11-27 — 공장은 매번 쓰레기 산이 된다: 여섯 번 지은 사람의 운영 보고 ([[tech-bridge-steve-yegge-software-factories-trash-mountain]])

[[steve-yegge|Steve Yegge]](신규)의 [[ai-engineer|AI Engineer]] CODE Summit 발표 *Software Factories: Escape from Trash Mountain*(한국어 해설 전달 · 원음은 한 마디만 캡션). 위 11-26 두 절과 같은 행사에서 나온 세 번째 공장 발표다.

- 본인 발화: *"And then it just turns into garbage mountain. Every single time."*(00:10~00:15)
- 해설의 정의: *"소프트웨어 공장은 AI 에이전트 여럿이 알아서 코드를 짜고 리뷰하고 배포하는 시스템입니다."*(00:39~00:43)
- 이력: 공장을 여섯 번 지었다(내레이션 *18년 동안*, 설명란 *18개월 동안* — 정하지 않음). *"그중 게스타운은 올해 첫 날 공개한 그가 첫 번째 소프트웨어 공장이라 부르는 물건입니다."*(00:53~00:56)[=Gas Town]
- 규모: *"이 공장은 에이전트 50개 정도가 동시에 돌아갑니다."*(03:26~03:28) *"토큰은 하루 50억 개쯤 씁니다."*(04:07)
- 공장만 짓는 사람들에 대한 평: *"다들 공장을 만드는 공장만 만든다는 거죠."*(02:02~02:04) — 그의 공장은 30년 된 게임 Wyvern을 만든다.
- 받는 쪽: *"그의 공장은 넉 달 만에 60년치 일을 해치웠습니다. 그런데 그 결과를 받은 사람들은 제발 늦춰달라고 했습니다."*(00:17~00:22)
- 공장을 괴롭히는 것들(일 · 연료 · 컨텍스트 · 기술 부채 · 직원)과 *신뢰는 돈이다* → [[trash-mountain]](신규)
- 결론(마지막 슬라이드, 내레이션이 옮김): *"그러니 사람은 여전히 많이 필요하다."*(11:31)

위키의 읽기: 이 페이지의 회의론은 대개 공장 밖에서 나왔다. 이 절은 **가장 크게 굴려 본 쪽의 내부 보고** 다 — 그리고 결론이 회의론자들과 같은 곳(사람)에 닿는다. Horthy(규칙 열둘)가 공장을 고치는 법을, Ronacher(공방 먼저)가 순서를 말했다면 Yegge는 **허물고 다시 짓는 주기** 를 말한다: *"그래서 그는 오늘도 두 달마다 공장을 허물고 다시 짓습니다."*(11:51~11:53)(해설의 맺음) ⚠️ 한 사람의 공장 하나이고 수치는 자기 보고다. 구독 계정 스물두 개라는 전제는 본인도 회사에서는 못 한다고 한다. 발표 발췌 여덟 곳(약 4분 2초)은 무캡션.

## 2026-11-30 — 공장을 부정하지 않고 층을 나눈다: 엔진은 공장, 위층은 사람 ([[tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]])

[[thariq-shihipar|Thariq Shihipar]]의 Latent Space 대담을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 대담 원음 열두 곳 약 6분 25초 — 영상의 51%가 무캡션).

- 틀: *"그가 꺼낸 틀은 산업혁명과 르네상스 두 단어입니다."*(00:38~00:41)
- *"공장은 같은 품질을 싸게 많이 찍어냅니다. 르네상스는 조금 더 다듬을 때마다 그만큼 가치가 올라가는 시대입니다."*(01:30~01:35)
- *"둘 중 하나를 고르라는 말은 아닙니다. 한 프로젝트 안에서 엔진은 공장처럼 그 위층은 사람이 다듬으면 된다고 했습니다."*(01:37~01:42)
- 르네상스 쪽 일: *"진행자도 맞장구쳤습니다. 모델은 기본값을 잘 만듭니다."*(03:36~03:38) *"그 기본값을 넘어서는 게 르네상스 쪽 일이라는 겁니다."*(03:44~03:46)

설명란은 *2026년이 소프트웨어 공장의 해였다면 다음은 사람이 루프에 남아 한 번 더 다듬는 시대* 라고 적는다(캡션에는 없음). 공장을 지을지 말지가 아니라 한 제품 안에서 어디까지를 공장에 맡길지의 문제로 옮긴 것이다 → [[factory-and-renaissance]] · [[human-readable-folder]]. ⚠️ 화자가 틀을 직접 푸는 자리(00:43~01:30)는 무캡션.

## 2026-12-22 — 공장의 꼭대기에는 무엇이 남나 (Ishaan Dey, [[tech-bridge-ishaan-dey-judgement-is-the-last-job]])

한국어 해설 + 발표 원음 영어 발췌 여덟 곳(두 트랙 일치, 무캡션 구간 없음). 원본 발표 `JNcLmpm7Gds` 미열람.

- 내레이션: *"요즘은 소프트웨어 공장이라는 말까지 나옵니다."*(05:08~05:12) *"그럼 맨 꼭대기에는 뭐가 남을까요?"*(05:16~05:18)
- 원음: *"But if all the parts of what software engineering used to look like get abstracted away, then how do we define what the remaining value in our human judgment is?"*(05:21~05:29) *"I'll argue that human judgment is more important than ever."*(05:31~05:34)
- 결론(내레이션): *"코드 쓰기부터 리뷰까지 다 넘겨도 꼭대기에는 사람의 판단이 남습니다."*(08:19~08:21)

공장을 짓는 방법이 아니라 공장이 다 지어진 뒤 **사람의 자리** 를 묻는 쪽이다 → [[taste-vs-judgment]].

## 2026-12-22 — 공장은 그냥 자동화다: 트리거 하나와 루프 하나 ([[tech-bridge-lauren-tan-dont-build-factory-yet]])

[[lauren-tan|Lauren Tan]]([[grokbot|Grok Bot]]) × [[matt-palmer|Matt Palmer]] 라이브 대담 해설. 한국어 해설 — 대담 영어 원음 발췌가 ko-orig에 잡혀 있다(무캡션 구간 없음, 발췌 화자 배정은 위키의 추정).

- 말부터: *"the word software factory, I think is very ambiguous and uh it's like so broad that you can really contort it to mean anything."*(00:45~00:53) *"basically you can build one of your own."*(01:09~01:13)
- 정의: *"정리하면 공장은 트리거 하나와 루프 하나입니다."*(02:36~02:38) → [[factory-is-trigger-and-loop]](신규)
- 나쁜 루프의 자동화: *"Well, all all you've done is you've created a new problem for yourself where you now have to review like a thousand pull requests that are all crap."*(00:05~00:12)
- 순서: *"대충 한 번 시켜두고 자리를 떠도 에이전트가 알아서 PR을 머지할 수 있는가? 그게 될 때 비로소 트리거를 붙입니다."*(04:05~04:12)
- 초보자의 함정: *"They geek out on the factory, right?"*(08:06~08:08) *"just mute that word software factory"*(09:45~09:46)

공장을 늦추는 쪽(공방 먼저 · 쓰레기 산 · 열두 규칙)에 서되, **정의를 줄여서** 늦춘다 — 지을 것은 *트리거 + 루프* 뿐이고 고칠 것은 루프다. 품질 신호를 *자리를 떠도 에이전트가 PR을 머지하는가* 로 둔 것은 같은 화자의 11-14 소스(*에이전트가 자기 PR을 직접 머지한다*)와 이어진다.

## 2026-12-29 — 공장의 시작은 자기를 빼는 것 ([[tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]])

한국어 해설(인용은 ko-orig, `원본` 표시는 [[matt-palmer|Matt Palmer]] 영상의 영어 자동 자막). 만든 회사 사람의 시연이다.

- 원본에서 Palmer는 봇이 원인을 찾고 코딩 에이전트가 PR을 여는 데까지를 *"This is the start to a software factory"*(원본 14:26)라고 부른다. 뜻은 *"taking yourself out of the loop, letting agents do more on your behalf, and then reviewing that code."*(원본 14:19~14:24)이다.
- 한국어 해설은 *공장* 이라는 말을 쓰지 않고 개발팀에 빗댄다.
- 자기를 빼도 허락과 검토는 남는다: *"시작을 허락하고 고친 코드를 살펴보는 일은 남았습니다."*(09:23~09:25)
