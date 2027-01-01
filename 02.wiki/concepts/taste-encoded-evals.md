---
title: "제작자의 taste를 eval로 (Taste-Encoded Evals) — 에이전트가 만들고, 사람은 보정하고, 사용자가 A/B로 승인한다"
type: concept
category: technique
tags: [evals, llm-as-judge, taste, human-in-the-loop, calibration, ab-testing, multi-armed-bandit, traces, agent-recipes]
aliases: [taste into evals, codify taste into evals, 안목을 평가 지표로, eval calibration, judge calibration, 판정관 보정, HITL calibration]
related: [taste-vs-judgment, agent-recipes, loop-is-the-product, valued-work-per-watt, generator-evaluator-pattern, skill-evals, skill-self-improvement, self-harness, verifiable-goals, production-trace-eval-flywheel, eval-platform-maturity-stages]
first-seen: tech-bridge-introspection-loop-is-the-product
sources: [tech-bridge-introspection-loop-is-the-product, tech-bridge-braintrust-eval-platform-systems-problem, tech-bridge-alexandr-wang-muse-launch, tech-bridge-dental-clinic-ax-transformation, tech-bridge-laurie-voss-product-engineer, tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious, tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]
created: 2026-09-30
updated: 2027-01-01
---

# 제작자의 taste를 eval로 (Taste-Encoded Evals)

**eval은 단순한 테스트가 아니라 "제작자의 taste"를 코드로 옮긴 것이고, 그 코드화는 에이전트가 한다 — 트레이스에서 행동 패턴을 찾고, 그 패턴을 판정하는 judge를 만들고, 사람은 "이 판단에 동의하는가"에만 답해 judge를 보정하며, 최종 검증은 프로덕션 A/B에서 사용자가 그 taste에 동의하는지로 한다.** [[roland-gavrilescu|Roland Gavrilescu]]([[introspection-dev|Introspection]])가 [[tech-bridge-introspection-loop-is-the-product]]에서 인재 발굴 에이전트 예시(가상)로 펼쳤다.

> *"It's not just tests. It's It's really what is the taste of the creator that agents should be able to reproduce and self-improve around."* (11:01~11:08)

> *"You don't need the human to actually build the evals. You need them to calibrate the evals. And agents should be the ones that really take the the the taste of the maker and and put them in into code."* (14:45~14:55)

> ⚠️ **가상 예시, 측정 없음.** *"Let's take a baseline um agent, which could be a talent sourcing agent"*(12:23~12:26). 보정에 필요한 사람의 질문 수, judge의 일치율, A/B의 표본·지표가 전혀 없다. 화자는 이 절차를 담는 제품(pi.recipes)을 판다.
>
> ⚠️ **ko가 이 페이지의 두 핵심 문장을 뒤집는다.** 14:47 *"평가는 사람이 하는 것이다"*(원문: 사람은 eval을 **만들 필요가 없다**), 11:01 *"단순히 맛의 문제만은 아닙니다"*(원문: 단순한 **테스트**가 아니라 taste다 — `en`도 *"not just about taste"*). 그리고 taste를 **"기준"·"판단력"** 으로 옮긴다(11:51 · 15:26 · 15:44 · 15:58 · 16:08).

## 절차 (12:18~15:55)

| # | 단계 | 누가 | en-orig |
|---|---|---|---|
| 0 | **베이스라인** — 웹 검색·LinkedIn 도구, 서브에이전트, 채용 담당자 시스템 지시 | 제작자 | 12:45~13:00 |
| 1 | **패턴** — 트레이스에서 공통 행동·사용자 불만을 뽑아 **클러스터**로 | 에이전트 | *"a way to look at the traces, extract some common um behaviors or common user frustrations, and turn them into like a cluster"*(13:05~13:16) |
| 2 | **judge** — 궤적을 보고 그 패턴을 판정하는 에이전트 | 에이전트 | *"did did this agent reach out to Google employees instead of trying to uh find hidden gems on GitHub?"*(14:12~14:19) |
| 3 | ⭐ **보정** — 사람은 judge의 판단에 동의하는지만 답한다 | **사람** | *"You just need a human in the loop to say, 'Hey, um this is the approach we're taking. Do you agree with this judgment?'"*(14:26~14:35) |
| 4 | **레시피 후보** — *"the diffs that you really want to taste"* + 오프라인 eval 세트 | 에이전트 | 14:57~15:08 |
| 5 | **프로덕션 A/B** — 사용자가 그 taste에 동의하는가. *"with a multi-arm bandit um scenario, for example"* | 사용자 | 15:08~15:41 |
| 6 | **승격** — *"I have great taste and my users believe uh I have great taste as well"* → 레시피 다음 버전 | — | 15:41~15:50 |

그리고 *"The secret is you keep doing this over and over again"*(15:54~15:55). → [[agent-recipes]]

### 1번의 요점 — 코드화할 생각도 못 한 행동

에이전트가 빅테크 직원에게 연락하는 경향: *"You don't want to try to hire John Carmack, but an agent would think that's oh, John Carmack is great. Why would I not reach out to him?"*(13:25~13:34). *"this is a behavior that you you'd never think of codifying, but you discover the agent tends to be that"*(13:34~13:42). 즉 **taste의 조항은 사전에 쓰는 것이 아니라 트레이스에서 발견된다.** *"Patterns is how you discover the signals and inform you what you should do next."*(13:44~13:47)

## 세 겹의 판정 (11:42~12:15)

> *"you can think of the worker as the inner loop and it generates all these artifacts. But how you look at the artifacts and know what to change is the taste. … And experiments is what how you self-calibrate that okay, my taste is actually validated in production with users."*

| 층 | 역할 |
|---|---|
| **worker** (내부 루프) | 산출물 생성 |
| **taste** (제작자 → judge) | 산출물을 보고 **무엇을 바꿀지** — 변경 후보 생성 |
| **experiments** (사용자) | 제작자의 taste가 **사용자에게도 옳은지** 보정 |

*"not only the maker is happy through the um offline evals, but the end users are happy as well and they agree with what we consider good"*(12:06~12:15). 비유: *"What would Miranda do"*(16:25~16:27, *The Devil Wears Prada*).

## taste는 이식 가능한가 — 이 소스의 입장

> *"How How do I make my taste as an artist or as a software developer um something that anyone can download in their brain and be able to be a one-to-one replica to me."* (11:14~11:26)

그리고 RL은 *"how do we uh turn these um tastemakers into environments and evals around them so then we can move them into the weights"*(11:28~11:39). → [[taste-vs-judgment]]

> ⚠️ **Contradiction: taste는 모델 수준에서 풀 수 있는가.** [[paul-bakaus|Paul Bakaus]]: *"I don't think taste can be solved at a model level"*([[tech-bridge-skill-engineering-dark-arts]] 56:28~56:34), 취향은 **희소**해서 보급되면 사라진다. 이 소스: taste를 eval로 코드화해 **남에게 내려받게 하고**, 가중치로 옮긴다. 다만 이 소스도 **최종 판정을 사용자 A/B에 넘긴다** — 즉 코드화된 taste가 옳은지는 사람(사용자)이 정한다. 둘 다 측정이 없다.

## 이 위키의 다른 eval 절차와

- [[skill-evals]]([[lauren-tan|Lauren Tan]]) — 스킬을 고칠 때마다 서브에이전트로 시험, 판정자 편향을 사람이 다룬다. 이 페이지는 **eval 생성까지 에이전트**에 맡기고 사람의 몫을 **동의/비동의 한 질문**으로 줄인다. ⚠️ 그 축소가 충분하다는 근거는 없다.
- [[generator-evaluator-pattern]] — 평가자 분리. 이 페이지의 새 점은 평가자(judge)를 **트레이스의 패턴에서 자동 생성**하고 **사람이 보정**한다는 것.
- [[self-harness]] — 트레이스 → 약점 → 수정안 → **회귀 테스트**로 채택. 이 페이지의 채택 게이트는 **사람 보정 + 사용자 A/B**.
- [[verifiable-goals]] — 주관 영역에 verifier를 세우는 문제(09-12 절). 이 페이지의 답: **verifier = 제작자 taste의 코드화 + 사용자 실험으로의 보정.**
- [[production-trace-eval-flywheel]] — 같은 날(09-29) 업로드된 W&B ARIA 편의 *프로덕션 트레이스 → 오프라인 eval* 플라이휠. 트레이스에서 eval을 뽑는 방향이 같다. ⚠️ 비교는 그 페이지 쪽을 볼 것 — 이 페이지는 내용을 확인하지 않고 링크만 건다.
- [[launch-blocking-evals]] ([[tech-bridge-alexandr-wang-muse-launch]]) — 행동 목록 eval의 행 단위 판정에서 빨강이 남으면 출시를 막는다(*"green on 80 of the rows but red on 20 of the rows. We knew that wasn't good enough"* 05:31~05:36). 여기에 제작자의 사용감을 한 겹 더한다(해설). 이 페이지의 *세 겹의 판정* 과 같은 방향이지만 목적은 출시 게이트다.

## ⚠️ 유보

- **보정의 비용** — judge 하나에 사람 질문 하나로 되는가? 불일치 시 절차는? 없다.
- **사용자가 동의하지 않으면** — 제작자 taste를 버리는가, 사용자를 고르는가? 말하지 않는다.
- **A/B 지표** — 무엇을 "동의"로 세는지(답장률·채용 성사?) 없다.
- **"one-to-one replica"** — 비유이며 검증 방법 없음.

## 인프라 쪽에서 본 judge 보정 (2026-10-12 · [[tech-bridge-braintrust-eval-platform-systems-problem]])

[[braintrust|Braintrust]] 발표는 사람의 judge 보정을 **장기 실행 쿼리 워크로드**의 예로 든다: *"have humans who are doing alignment by annotating your your judges' outcomes. Two different workloads."*(12:12~12:25) — 실시간 관측과 다른 부하라는 것. 그리고 같은 발표의 피치는 *"Rather than you having to think about these dimensions and of success and failure for your AI agent, Braintrust can surface these insights automatically"*(14:52~15:02) — pi.recipes의 *에이전트가 트레이스에서 패턴을 찾는다* 와 같은 방향의 **두 번째 벤더 주장**이다. ⚠️ 둘 다 측정 없음.

## 손으로 만든 판본 — 모델 이름을 가린 비교와 정답 자료 (2026-10-17 · [[tech-bridge-dental-clinic-ax-transformation]])

치과 원장 [[gatsbydds]]는 통화 분류·긴급도·할 일 추출을 사람이 판정하는 화면을 만들었다(03:56~04:02). *"서로 다른 AI가 같은 통화를 보고 다른 답을 내면 그 통화를 먼저 봐요. 어느 모델이 쓴 답인지 가려놓고 둘을 비교하기도 하고요."*(04:04~04:10) 판정은 *"병원 업무에 맞는 정답 자료로 쌓여요"*(04:17~04:19). 모델 간 합의를 정답으로 보지 않는다: *"AI 둘이 같은 말을 한다고 무조건 정답이 되는 건 아니니까 마지막 판정은 사람이 [맡고요]."*(04:19~04:26) 벤더 도구 없이 같은 구조(불일치 우선 → 블라인드 판정 → 축적)를 1인이 만든 사례다. ⚠️ 해설 전언이고, 자료의 규모와 용도는 발화되지 않는다.

## References

- [[tech-bridge-introspection-loop-is-the-product]] (first-seen)
- 관련: [[taste-vs-judgment]] · [[agent-recipes]] · [[loop-is-the-product]] · [[skill-evals]] · [[generator-evaluator-pattern]] · [[self-harness]]

## "best people's judgment into specs and rubrics and evals" (2026-10-27 · [[tech-bridge-laurie-voss-product-engineer]])

[[laurie-voss|Voss]](Arize)가 팀 리더에게 주는 세 번째 처방이다. *"put your best people's judgment into specs and rubrics and evals. You knew I the arise guy was going to say evals at some point."*(06:29~06:35) 화자가 평가 플랫폼 회사 소속이라는 것을 **스스로 농담으로 밝힌다**. 앞 처방(검증이 싼 것은 자동 판정 수단을 만들어 에이전트에게 먹여라)과 짝을 이룬다.

## 2026-12-28 — 서로 점수를 가리고 채점한다 ([[tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious]])

한국어 해설(내레이션 + 인터뷰의 영어 원음 발췌, 인용은 모두 ko-orig). 인터뷰는 열지 않았고 [[felix-rieseberg|Felix Rieseberg]]의 블로그 글(2026-10-13)은 원문을 열었다.

- 취향을 처음부터 말로 풀기는 어렵다. *"똑같은 결과물을 두고 내가 한번 채점해 보고 클로드도 따로 채점해 봅니다. 서로 점수는 가려두고요."*(06:31~06:35)
- 갈린 자리만 이야기한다: *"이 장면은 왜 별로였는지 얘기할 수는 있잖아요."*(06:44~06:46)
- 이 페이지의 절차는 judge의 판단에 사람이 동의하는지 묻는다. 여기서는 사람이 먼저 독립적으로 채점해 judge의 점수에 끌려가지 않는다. ⚠️ 제안이고 해 본 결과는 나오지 않는다.

## 2027-01-01 — 우선순위 평가: 자기 일은 자기가 채점한다 ([[tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Peter Yang 영상의 영어 자동 자막). ⚠️ 제품 책임자의 자기 진술이고 잰 값은 없다.

- 과제: *"given 50 to 100 tasks going on for. A certain user, are you able to identify the top five or 10?"*(02:40~02:45)
- 채점: 팀원이 결과를 나란히 놓고 **자기 사례의** 순위를 매겼다. 그다음 외부 시험 사용자로 넓혔다.
- 우선순위에는 남이 정해 줄 정답이 없다. 그 일의 주인만 판정할 수 있으니 채점자를 늘리려면 사용자를 늘려야 한다(위키의 읽기).
- 둘째 잣대는 **다음 걸음을 뗐는가** 다. 알리기만 했는지, 다른 맥락과 엮어 초안까지 만들었는지를 본다. 어디까지 해 두기를 바라는지는 직급마다 달라 아직 맞추는 중이다(원본).
