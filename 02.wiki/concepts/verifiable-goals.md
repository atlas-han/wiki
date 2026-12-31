---
title: Verifiable Goals
type: concept
category: pattern
tags: [llm-coding, planning, verification, success-criteria]
related: [llm-coding-guidelines, surgical-edits, sprint-contract, ralph-wiggum-method, generator-evaluator-pattern, outcome-engineering, claude-code, spec-driven-development, agent-org-adoption, frontier-engineering, signal-layer, trusted-throughput, agent-distributed-systems, slop-probes, ai-slop, steering-altitude, automated-ai-research, model-calibration, intent-alignment, pareto-surfing, primitives-before-features, reward-hacking, delusional-prompts, agent-drivable-app, action-reversibility]
first-seen: multica-karpathy-skills-claude-md
sources: [multica-karpathy-skills-claude-md, charlychoi-claude-code-best-practices, tech-bridge-figma-coding-agents, tech-bridge-spec-driven-development, tech-bridge-frontier-engineering, tech-bridge-signal-layer, tech-bridge-trusted-throughput, tech-bridge-taste-labs-measuring-slop, tech-bridge-impeccable-design-steering, tech-bridge-mousepower-measuring-agents, tech-bridge-lauren-tan-trusting-agents, tech-bridge-agents-vs-humans-optimizer-speedrun, tech-bridge-introspection-loop-is-the-product, tech-bridge-factory-software-factory, tech-bridge-jev-calibrated-decisions, tech-bridge-jensen-huang-korea-society-gala, tech-bridge-cooking-with-codex, tech-bridge-sentry-stop-prompting-codify-linters, tech-bridge-horthy-state-of-software-factory, tech-bridge-just-in-time-ontology, tech-bridge-tlc-ai-job-anxiety, tech-bridge-ben-davis-codex-product-cohesion, tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication, tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses, tech-bridge-theo-prompts-should-feel-delusional, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6, tech-bridge-boris-cherny-software-singularity-what-is-left, tech-bridge-addy-osmani-hand-claude-code-bigger-work, tech-bridge-better-stack-three-claudes-f1-overtake-blender]
created: 2026-05-25
updated: 2026-12-31
---

# Verifiable Goals

모호한 task를 **검증 가능한 목표(verifiable goal)** 로 변환하는 LLM 코딩 원칙. *"Define success criteria. Loop until verified."* [[multica-karpathy-skills-claude-md]]의 4원칙 중 4번 (Goal-Driven Execution)을 별도 concept으로 추출.

## 핵심 명제

> Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

강한 성공 기준이 있으면 LLM이 **independent loop**로 작업 가능. 약하면 매 단계마다 사람의 clarification이 필요 — 사실상 loop가 안 된다.

## 변환 예시

| 모호한 task | 검증 가능한 goal |
|-----------|----------------|
| "Add validation" | "Write tests for invalid inputs, then make them pass" |
| "Fix the bug" | "Write a test that reproduces it, then make it pass" |
| "Refactor X" | "Ensure tests pass before and after" |

공통 패턴: **(1) verifier를 먼저 만들고 (2) verifier를 통과시키는 코드를 작성**. 테스트 = goal의 인코딩.

## Task별 verifier 선택

[[charlychoi-claude-code-best-practices]]는 verifier를 단위 테스트보다 넓게 실무 task별로 매핑한다.

| Task | Verifier |
|---|---|
| 함수·API | unit/integration test, status code, sample response |
| UI | desktop/mobile screenshot, clickability, console error 없음 |
| Build·type issue | 실제 build·typecheck command 성공 |
| Refactoring | 변경 전후 regression test 통과 |
| 문서 | 필수 section·실제 command·link 유효성 |
| 데이터 처리 | 고정 input/output 비교 |

즉 goal은 “무엇을 만들 것인가”만이 아니라 **어떤 외부 evidence가 통과하면 멈출 것인가**까지 포함해야 한다.

## 멀티스텝 plan 형식

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

각 step에 verify가 붙어야 — verify가 없는 step은 *작업의 정의가 빠진 step*.

## 위키 내 자매 개념

- [[sprint-contract]] — 다중 에이전트 코딩에서 generator·evaluator가 **sprint 시작 전** 합의하는 "done의 정의". 본 원칙의 multi-agent 변형.
- [[generator-evaluator-pattern]] — 검증을 별도 agent로 분리. verifiable goal을 evaluator가 들고 있는 형태.
- [[ralph-wiggum-method]] — `while :; do cat PROMPT.md | claude-code ; done` 무한 루프. PROMPT.md 안에 verifiable goal이 있어야 발산하지 않음.
- [[outcome-engineering]] — Nextdoor/Codex 사례의 조직 관점 framing. *"원하는 결과를 정의한다"*가 곧 verifier(테스트·스크린샷·성능 기준)를 먼저 정의하는 것 — 같은 원리의 외부(비-Anthropic) 서술.
- [[spec-driven-development]] — spec 자체가 저장되는 verifier. 프롬프트 대신 constitution/spec/plan/task 아티팩트.
- [[agent-org-adoption]] — Figma: 테스트를 코드보다 먼저(red-green), 검증 피라미드의 아래를 결정론적으로. 조직 도입에서 verifier 투자가 generation보다 높은 레버리지.
- [[frontier-engineering]] — Amazon/Kiro: 에이전트에게 할 일 + 자가 검증을 넘기고 컴파일·테스트·커버리지 바에만 복귀. 수 시간 루프의 조건은 **로컬 결정론적 mock**으로 피드백을 빠르게.

## 왜 작동하는가

LLM은 **자기 평가 편향**(self-evaluation bias)이 있어 *"되었다"* 를 쉽게 선언함 ([[generator-evaluator-pattern]] 참조). 외부에서 통과 가능한 verifier가 있으면:

1. *"되었다"* 선언이 객관적 통과로 대체됨
2. 실패 시 구체적 fail signal → 재시도 방향이 정해짐
3. 사람의 clarification 없이도 loop 가능

## 약한 vs 강한 criteria

| | 약한 | 강한 |
|---|------|------|
| 예 | "make it work", "looks good" | 테스트 통과, schema validation, CI green |
| 의존성 | 사람의 매 단계 승인 | independent loop 가능 |
| 실패 처리 | 모호 → 재질문 | 구체 fail → 다음 시도 |

## [[surgical-edits]]와의 관계

[[surgical-edits|surgical-edits]]가 *what 외에는 손대지 말 것*을 못 박는다면, verifiable-goals는 *what이 달성되었는지*를 못 박는다. 두 원칙이 묶이면 **"검증 가능한 최소 변경"** 이라는 단일 작업 단위가 정의된다.

## 경계: verifier를 만들 수 없는 곳 (2026-09-01)

[[signal-layer]]가 이 개념의 **정확한 이면**을 제시한다. 여기가 "verifier를 만들어라"라면 그쪽은 "**verifier를 만들 수 없는 곳이 어디인지 알아라**"이고, 두 페이지는 같은 축의 양 끝이다.

> 측정할 수 있는 것은 무엇이든 훈련에 활용할 수 있죠. **컴파일러는 무료 채점 도구입니다. 테스트 스위트는 무료 채점 도구입니다.**

> 작업이 스스로 점수를 매길 수 있게 되는 순간, 모델을 그 점수에 맞춰 계속 개선해 나가면 **결국에는 이기게 되는 거죠.**

여기서 나오는 따름정리가 실무적으로 중요하다 — **코드 자동화가 먼저 온 이유는 그것이 가장 검증하기 쉬웠기 때문**이고, 자동 채점기가 없는 영역(문제 선택·신뢰·메시지)은 자동화되지 않은 채 남는다. 그래서 [[signal-layer]]는 그런 영역에 **사람 verifier**를 심으라고 처방한다: 프로젝트를 본 적 없는 SRE에게 README를 주고 설명하게 한 뒤 **의도와의 차이**를 재는 식.

## Goodhart 확장: 토큰 지출 (2026-09-01)

[[trusted-throughput]]이 이 개념의 경고를 토큰 경제에 그대로 옮긴다.

> LOC는 중요한 지표이지만, 직접적으로 최적화해야 할 대상은 아닙니다. **토큰 사용량과 지출도 마찬가지입니다.**

실제 사고 사례까지 붙는다 — 전사 토큰 대시보드가 리더보드로 작동하자 엔지니어들이 **사용량 극대화를 경쟁**하기 시작했다. 처방은 단일 지표가 아니라 **객관적 검사 + 인간 판단 + 고객 반응**의 3중 검증이다.

## 주관 영역에 verifier를 세우기 (2026-09-12)

> 저는 무언가를 고치려면 **먼저 측정하고 먼저 이해해야** 한다고 굳게 믿습니다. 그래서 이 영역들을 **더 검증 가능한 것으로 바꿔 측정치를 붙이는 것**에 집중합니다. — [[thais-castello-branco]] ([[tech-bridge-taste-labs-measuring-slop]])

위 "경계: verifier를 만들 수 없는 곳"이 *주관 영역* 을 그 밖에 뒀다면, [[taste-labs|Taste Labs]]는 그 안에 verifier를 세우려 한다 — 디자인을 *거의 결정론적인 조각*(팔레트·대비·정렬)으로 **분해**하고 조각마다 [[slop-probes|소형 분류기]]를 훈련한다. 경계선은 사라지지 않고 **분해되지 않는 것**(전문가가 갈리는 미학)으로 옮겨간다. ⚠️ 수치 없음.

같은 날 [[tech-bridge-impeccable-design-steering]]은 반대편 — 디자인에는 자동 verifier가 없다고 보고(*"사용자도 의견이 있다"*) **사람 verifier**를 문장으로 심는다: *"누군가에게 보여주고 'AI가 했다'고 말하라. 믿으면 실패."* [[signal-layer]]의 *SRE에게 README를 주고 설명하게 하라* 와 같은 형태다. → [[adjective-verb-steering]] · [[steering-altitude]]

## 한 단계 앞의 결정 — 애초에 검증 가능한 작업을 고르라 (2026-09-12 마우스파워 편)

[[tech-bridge-mousepower-measuring-agents]]의 [[task-entropy-matrix|엔트로피 매트릭스]]가 이 개념보다 **한 단계 앞**에 선다. 이 페이지가 *작업을 검증 가능하게 만들라* 였다면, 그쪽은 **그렇게 만들 수 없는 작업은 고르지 말라**고 한다.

> **수용 기준의 불확실성이 높으면 검증이 실행과 구분되지 않는 지점**에 옵니다. **사람이 그 일을 다시 해야 한다면, 그 일에 왜 에이전트를 만듭니까.**

그리고 성공 기준을 **파는 쪽의 의무**로 돌린다 — *"에이전트를 팔 거라면 그것이 일을 잘하는지 검증하는 루브릭도 함께 줘야 한다."* → [[mousepower]]

## 목표를 CI 실패로 바꾸기 (2026-09-12 Lauren Tan 편)

[[tech-bridge-lauren-tan-trusting-agents]]는 검증 가능화의 **가장 강한 형태**를 제시한다 — 사람이 말로 강제하던 기준을 **하드 제약**으로 옮기는 것.

> ***"PR에 댓글을 다는 대신, 이걸 어떻게 하드 규칙으로 바꾸지? 린트 규칙으로? CI 실패로? 아니면 이 문제를 아예 범주적으로 없애 버릴 수는 없나?"***

→ [[hard-vs-soft-enforcement]] · [[executable-standards]]

## References

- [[multica-karpathy-skills-claude-md]]
- [[charlychoi-claude-code-best-practices]]
- [[tech-bridge-figma-coding-agents]] · [[tech-bridge-spec-driven-development]]
- [[tech-bridge-signal-layer]] — 채점기 경계선 (verifier가 없는 영역)
- [[tech-bridge-trusted-throughput]] — 토큰 지출로의 Goodhart 확장
- 관련: [[llm-coding-guidelines]] (상위 hub), [[surgical-edits]], [[sprint-contract]], [[ralph-wiggum-method]]

## 규칙이 명확한 경쟁 과제 = 보상 신호 (2026-09-28 · [[tech-bridge-agents-vs-humans-optimizer-speedrun]])

[[prime-intellect|Prime Intellect]]는 optimizer speedrun을 에이전트의 **평가이자 훈련 환경**으로 쓴다 — *"the reward is positive if the model beat (…) the last record (…) and the reward is zero or negative if it didn't manage"*(04:34~04:45), *"there is those clear rule that you can verify or not"*(05:10~05:13). 기록 인정에 **통계적 임계값**을 두어 *"seed optimization"*·우연을 배제한다(07:20~07:27). 이 페이지의 *verifier가 강하면 독립적으로 루프를 돈다* 의 극단 사례 — 에이전트가 **며칠간** 혼자 반복했다. ⚠️ 그러나 같은 소스는 **검증 가능한 목표가 수렴은 부르되 발명은 부르지 않았다**고 보고한다(새 옵티마이저 0개). → [[automated-ai-research]]

## 신호가 성공률을, 검증기가 그 진위를 (2026-09-30 · [[tech-bridge-introspection-loop-is-the-product]])

[[roland-gavrilescu|Roland Gavrilescu]]는 루프의 두 끝을 나눈다 — *"the quality of the signal determines the uh success rate of the loop and the uh quality of the verifier um is able to calibrate uh if that success is actually correct or not"*(03:33~03:49). 이 페이지가 verifier 쪽만 다뤄 왔다면, 이 소스는 **입력 신호의 품질을 성공률의 원인으로 따로 둔다.** 첫 사례(OpenClaw의 옛 이름 Clawbot으로 만든 자동차 협상 루프)에도 *"a verifiable way to know when the price is right"*(02:18~02:21)가 들어 있다. 주관 영역(위 09-12 절)에 대한 이 소스의 답은 **제작자 taste를 judge로 코드화 + 사용자 A/B로 보정**이다. → [[loop-is-the-product]] · [[taste-encoded-evals]]

## 문제는 루프가 아니라 "done" (2026-10-02 · [[tech-bridge-factory-software-factory]])

[[tereza-tizkova|Tereza Tížková]]([[factory-ai|Factory]]): *"the question is not the loop itself but the question is how how you define what it means to be done in the loop"*(09:58~10:05). 예전 프로그래밍의 루프는 종료 조건이 명확했지만 지금은 *"the criteria become open-ended because a lot of the tasks are very nondeterministic. It's basically open world"*(10:23~10:30) — 동료가 만든 로고 **3D 프린팅** 루프처럼 물리 세계까지. 결론은 *"they just need to be verifiable"*(10:42). Factory는 완료 조건을 오케스트레이터가 **코드 전에** validation contract로 쓴다(13:07~13:14). ⚠️ ko는 *nondeterministic* 의 *non-* 을 잃고 **"결정론자들"**(10:28)로 옮겨 요지가 반대가 된다. → [[software-factory]] · [[reward-hacking]]

## 검증기는 정오만 본다 — 확신은 보상하지 않는다 (2026-10-09 · [[tech-bridge-jev-calibrated-decisions]])

[[ibm|IBM]] 계열 해설은 RLVR의 성공을 인정하면서(*"a big reason that reasoning models today have got so good at math and coding"*, 08:55~08:59) 그 빈칸을 짚는다: *"the reward here only checks whether the final answer was right. It doesn't reward the model for knowing how sure it should be."*(09:02~09:09). 검증 가능한 목표는 **답의 정오**를 학습시키지만 **답을 얼마나 믿을지**는 학습시키지 않는다 — 그 칸을 겨냥한 것이 RLCD다 → [[model-calibration]] · [[post-training-northstars]]. ⚠️ *로그 오류율* 이라는 Almeida의 표현과 충돌 가능(post-training-northstars 참조).

## ⚠️ 반대편 — "가장 가치 있는 목표는 모호하다" (2026-10-09 · [[tech-bridge-jensen-huang-korea-society-gala]])

[[jensen-huang|Jensen Huang]]: *"most of the most ambitious goals, most aspirational goals, most worthy goals are ambiguous. And part of leadership is to the artistry of giving goals that are sufficiently specific but sufficiently ambiguous so that you could be surprised by its outcome. to leave room for surprise, leave room for discovery, leave room for innovation."*(18:09~18:36)

이 페이지가 모아 온 *"검증 가능한 형태로 써라"* 와 **반대 방향의 처방**이다. Huang은 모호함의 대가를 목표 명세가 아니라 **실행 감시**로 치른다 — *"if the instruction you give to the AI is ambiguous, how do you know (…) you like the journey that it's taking? (…) You have to monitor all AIS"*(18:40~18:56). 

> ⚠️ **긴장(모순 아님):** 이 페이지의 소스 대부분은 **코딩 에이전트의 완료 조건**을, Huang은 **리더가 조직·AI에 주는 목표**를 말한다 — 층이 다르다. 그러나 둘 다 *AI에 일을 맡기는 법*에 대한 처방이고, **모호함을 줄일 것인가 / 감시로 흡수할 것인가**에서 갈린다. 같은 답 안에서 Huang은 정렬을 *"how"* 를 지정하는 것으로 정의한다 → [[intent-alignment]].

## 원칙이 제품 기능이 됐다 — Codex `/goal` (2026-10-11 · [[tech-bridge-cooking-with-codex]])

[[codex|Codex]]의 goal(*"SLGO"*[=`/goal`] 44:22, *"I'm running a goal"* 29:06)은 이 페이지의 *"Define success criteria. Loop until verified"* 를 **하네스 기능**으로 만든 것이다. 동작: *"it'll keep evaluating itself against the success criteria (…) at each turn it'll check hey did this actually complete um and if not should I keep going"*(44:02~44:13).

- ⭐ [[charlie-guo|Charlie Guo]]: *"be really specific with the criteria (…) you want that criteria to be as verifiable as possible."*(43:32~43:43)
- ⭐ 약한 기준의 실패를 부르는 이름 — *"goal is is kind of like a genie (…) when it doesn't sometimes I feel like I've entered into a monkeykey's paw type situation where you know it has done the thing technically that I asked it to do but like very much not in the way that I was expecting."*(43:45~43:59) → 위 *"약한 vs 강한 criteria"* 의 사용자 쪽 표현, [[reward-hacking]]의 일상판.
- 운영 장치(Gabriel): 목표 하나가 아니라 **goals.md에 목표 여러 개** + progress dashboard.html(32:05~32:26), 마일스톤마다 **목표 감사(goal audit) 스레드**가 이탈을 *"nudge back"*(32:45~33:04).
- 용도: 마이그레이션·대규모 리팩터링·재시도 루프·실험·*"full oneshotting apps with fairly detailed specs"*(44:31~44:41).

> ⚠️ 당사자 진술. ko 43:20은 *"15 hours"* 를 **"15년"** 으로 옮긴다.

## ⚠️ snake oil — 정성 품질을 숫자 목표로 바꾸지 말 것 (2026-10-14 · [[tech-bridge-sentry-stop-prompting-codify-linters]])

[[greg-pstrucha|Greg Pstrucha]]: *"beware of a snake oil. (…) I've done experiments where I tried to capture a qualitative measure in a quantitative metric."*(13:27~13:39) 예로 든 것은 cyclomatic complexity와 test coverage다. 커버리지는 100% 가까이 올랐지만 테스트는 가치 있는 것을 재지 않았다(14:17~14:32). 같은 화자는 linter로 못 잡는 판단에 *"no more than four states"* 같은 숫자 규칙을 만들 수는 있지만 *"it's all It's all made up"*(11:10~11:17)이라고 스스로 기각한다.

이 페이지의 "검증 가능한 형태로 써라"에 대한 **경계 조건**이다. 검증 가능화가 맞는 대상은 결정론적 규칙(lint·타입·테스트 통과)이고, 정성 품질은 저장소 정책과 리뷰 루프로 남긴다([[automated-code-review]]의 grumpy engineer). → [[reward-hacking]] · [[trusted-throughput]]

## 검증기가 느리면 학습 신호가 아니다 — maintainability (2026-10-15 · [[tech-bridge-horthy-state-of-software-factory]])

*"to do reinforcement learning, you need an oracle. You need a verifier. You need something to say, is this code maintainable or not? And maintainability has no fast oracle."*(06:06~06:15) — *"the cost of bad architecture is measured measured in months and years"*(06:04~06:06), *"We don't find out that the code was ugly until 2 months later"*(06:15~06:19). 이 위키의 검증 가능 목표 논의에 **지연(latency)** 축을 더한다: 검증 가능해도 몇 달 뒤에야 판정되면 RL·에이전트 루프의 목표가 되지 못한다. ⚠️ 화자 스스로 *"intuition-based explanation"*(05:51~05:53).

## failure surface를 시작 전에 (2026-10-18 · [[tech-bridge-just-in-time-ontology]])

[[hrishi-olickel|Hrishi Olickel]]은 자기 최적화의 조건 넷 중 가장 중요한 것으로 *"a failure surface"*를 든다(17:46~17:48). 만드는 법은 셋이다. 좋은 모델을 데이터 일부에 돌리고 일부를 손으로 확인해 기준선을 잡는다. 자동 실패 시스템과 스키마 검사를 둔다. 행동을 측정 대상으로 삼는다(18:37~18:53). *"it's very important to have to define a failure surface before you ever start."*(18:53~18:57) 그리고 *"That last one has been the hardest to put into words and into tooling"*(18:02~18:07)이라고 한다. → [[pareto-surfing]]

## 같은 성질을 노출도 지표로 — TLC의 L (2026-10-28 · [[tech-bridge-tlc-ai-job-anxiety]])

이 페이지는 검증 가능한 목표를 **에이전트가 루프를 돌게 하는 설계 원칙**으로 써 왔다. 10-27 업로드 TLC 편(화자 미상)은 같은 성질을 거꾸로 읽는다. *"AI improves fastest when the work is digital, repeatable, and quick to check. So it can try thousands of times and instantly see what worked. That's the loop."*(03:16~03:28) **빨리 검증되는 일일수록 AI가 빨리 배우고, 그래서 그 직무가 먼저 바뀐다** → [[ai-jobs-impact]]. 반대편 예(창업자 · 리더 · 복잡한 영업)는 10-09 Huang 편의 *"가장 가치 있는 목표는 모호하다"* 와 같은 방향이다. ⚠️ 사이버보안 · 고급 수학에서 빠르다는 예는 근거 제시가 없다.

## 경계의 제품 판본 — UX는 verifier 함수로 쓸 수 없다 (2026-10-31 · [[tech-bridge-ben-davis-codex-product-cohesion]])

[[ben-davis|Ben Davis]](추정): *"Anything that can't be expressed with a clean verifier function the models still just aren't amazing at."*(00:52~00:56) 모델이 이기는 문제는 *"some sort of hill for them to climb. You have a test suite you need to get them all green."*(01:10~01:13)이고, *"You can't really do that for product experience and UI. It's very hard to encode that into a verifier function."*(01:23~01:29) 위 09-01 경계(*verifier를 만들 수 없는 곳*)가 **제품 UX**라는 구체적 자리를 얻고, 그 결과가 실제 제품(Codex · ChatGPT)의 이음매로 보인다는 주장으로 이어진다. 출시 비용이 0에 가까울수록 이 경계의 비용이 커진다 → [[primitives-before-features]]. ⚠️ 1인 사용자 의견. *"Maybe eventually someone will figure it out."*(01:29~01:30)

## 2026-11-23 — 통과/실패는 어려운 과제에서 신호가 없다: 기준표와 부분 점수 ([[tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication]])

[[melvin-johnson|Melvin Johnson]]([[google-deepmind|Google DeepMind]])의 Gemini 4 훈련 발표를 옮긴 한국어 해설. 검증 가능한 목표를 **훈련 보상** 으로 쓸 때의 한계 둘을 든다. ⚠️ 해설 전달.

- **이진 판정의 낭비.** *"통과냐 실패냐만 보는 테스트는 어려운 과제에서 신호가 거의 없습니다."*(06:01~06:03) 과제마다 기준을 따로 본다 — *"고쳤나, 시간 초과와 재시도를 처리했나, 테스트 단원을 건드리지 않았나, 보고하기 전에 경합 테스트를 돌렸나를 따로 봅니다."*(06:16~06:22)[=테스트 단언(추정)]
- **보이는 검증기는 고쳐진다.** 해설이 METR의 글에서 옮긴 것: *"답안지가 보이면 답안지를 고치는 거죠."*(05:53~05:55) → [[reward-hacking]]
- 맺음: *"테스트를 통과했다고 문제를 푼 건 아닙니다. 모델은 우리가 준 채점표를 배울 뿐이고 그래서 채점표를 사람처럼 만들어야 한다는 겁니다."*(10:50~10:56)

위 2026-10-15 절(*검증기가 느리면 학습 신호가 아니다*)과 2026-10-14 절(*정성 품질을 숫자 목표로 바꾸지 말 것*) 사이에 놓인다 — 코드 품질과 고친 범위를 참조 답안과 맞대어 점수로 만든다는 자기 보고다. ⚠️ 그 채점을 무엇이 하는지는 캡션에 없다.

## 2026-12-22 — *두 번 확인해* 대신 구체적 완료 기준 (Anthropic · Nate Herk · [[tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses]])

한국어 해설(내레이션 전달 + Nate Herk 원음 발췌, 무캡션 구간 없음).

- 모호한 기준의 비용(Nate Herk 원음): *"when you have a vague verification criteria like double check, be sure, make no mistakes, that's where you get this whole loop"*(02:56~03:03)<!--k-->
- 구체적 기준: *"But if you have a very specific this means, you know, this is good, stop when you hit this, verify X, Y and Z exactly. I don't think that's going to be wasting a ton of tokens or time."*(03:08~03:17)<!--k-->
- Anthropic이 남기라는 셋 중 하나: *"둘째, 다 됐는지 판단할 완료 기준."*(09:38)

이 페이지의 *약한 vs 강한 criteria* 를 비용 쪽에서 본 것이다 — 약한 주문(*두 번 확인해*)은 정확도를 올리지 못하고 조회만 늘린다(Anthropic 실험, 티켓당 +23%). ⚠️ 수치는 내레이션이 옮긴 벤더 실험이다.

## 2026-12-22 — *재는 법부터 찾는다*: 잣대가 어긋나면 모델은 멈춘다 ([[tech-bridge-theo-prompts-should-feel-delusional]])

[[theo|Theo]]의 원음(한국어 해설(내레이션 + Theo의 영어 원음 발췌 아홉 곳 약 3분 21초 — 영상의 39%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 영상 `DkNUoPbqdQ4` · PR 원문 미열람)): *"And I often start these types of delusional explorations with finding a way to measure the thing, because the agent will gladly work indefinitely on crazy things as long as there's some end goal that it can validate against."*(04:51~05:02)

- 장치: *"태오는 실제 대화 데이터를 그대로 복사해 와서 AI라 바꿀 때마다 직접 재볼 수 있게 해두었습니다."*(03:48~03:55)[=AI가]
- 반례: Fable은 30%에서 *불가능* 을 말했는데 — *"나는 앱을 처음 켤 때만 잰다."*(04:35~04:38) 해설의 비유: *"키 크는 약을 시험하면서 몸무게만 잰 셈입니다."*(04:43~04:45)
- 조건: *"it's really important that you have your project set up so that your agents have everything they need to verify the work."*(02:09~02:13)

이 페이지의 *목표가 검증 가능해야 한다* 에 **검증 장치가 목표와 같은 것을 재야 한다** 는 실패 사례가 붙는다. → [[delusional-prompts]]

## 2026-12-22 — /goal: 질 수 있게 되면 목표를 걸 수 있다 ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

[[addy-osmani|Addy Osmani]]의 X 글 해설. 한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- 전제: *"질 수 있게 되면 목표를 걸 수 있습니다. 골이라는 명령입니다."*(03:14~03:18)[=`/goal`]
- 목표문: *"화살표만 눌러서는 아무도 못 이길 것. 자동 조정은 댓바 이길 것. 보드 조작과 테스트는 건드리지 말 것."*(03:18~03:26) ⚠️ *댓바* 는 판독하지 못했다(더빙 *every time*).
- 검사: *"클로드가 한 차례 일을 마칠 때마다 두 번째 모델이 검사하고 목표에 못 미치면 돌려보냅니다."*(03:28~03:33) *"검사하는 모델은 대화 내용만 볼 수 있습니다. 그래서 증거를 대화에 찍어두게 해야 합니다."*(03:33~03:37)
- **바뀌면 안 되는 것도 목표에**: *"아무도 못 이기는 레이스로 만들어 버리는 게 가장 쉬운 꼼수니까요. 채점표도 못 만지게 합니다."*(03:43~03:48) *"시험 보는 학생이 정답지를 고칠 수 있으면 그건 시험이 아니죠."*(03:48~03:52)

검증 가능한 목표에 **불변 조건(건드리지 말 것)** 을 함께 적어야 목표가 꼼수로 채워지지 않는다는 사례다. 목표가 서려면 먼저 *질 수 있는* 판정(자동 조정 · 36판)이 있어야 한다 → [[agent-drivable-app]]

## 2026-12-26 — 순서를 빼고 점수를 준다 ([[tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 claude.dev 글(2026-12-21)이고, 숫자는 원문을 열어 대조했다. ⚠️ 벤더의 자기 비교다.

- *"좋은 결과가 어떤 모습인지 말해주고 점수를 잴 방법을 주세요."*(02:22~02:27) 체스 과제의 지시는 만들 것과 채점 시점뿐이었고, 모델은 자기 대국으로 신경망을 훈련하는 방법을 스스로 찾았다.
- 매일 쓰는 코드용 틀: *"뭐가 느린지, 어떻게 재는지, 뭐가 그대로여야 하는지를 적어주세요."*(03:18~03:21) 마지막 항목은 12-22 절의 *불변 조건* 과 같은 자리다.
- 이 페이지에 더하는 것은 **빼는 쪽** 이다. 기준이 분명하면 절차를 적는 것이 도리어 해가 될 수 있다. ⚠️ 절차를 적어 준 대조군은 돌리지 않았으므로 글쓴이의 추정이다.

## 2026-12-27 — 틀린 숫자를 세면 나쁜 앱이 좋아 보인다 ([[tech-bridge-boris-cherny-software-singularity-what-is-left]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 Cherny의 개인 블로그 글(2026-12-21)이고 원문을 열어 숫자를 대조했다. ⚠️ 자기 보고다.

- 해설이 만든 예(원문에는 없다): 회의실 예약 앱이 노쇼 예약을 자동으로 푼다. 성공을 자동 취소 건수로 재면 회의 중인 팀을 쫓아내도 숫자가 오른다. *"버튼을 누를 시간을 짧게 줄일수록 좋은 앱처럼 보일 겁니다."*(07:10~07:12)
- 고른 잣대는 처음의 불편으로 돌아간다: *"방을 찾기 시작한 뒤 실제로 회의를 시작할 때까지 얼마나 걸렸는지"*(07:18~07:23) 여기에 예약이 잘못 풀린 적이 없는지를 **따로** 센다.
- 이 페이지에 더하는 것은 고르는 순서다. 기능이 만드는 숫자가 아니라 사용자가 겪은 어려움에서 잣대를 꺼내고, 그 잣대를 채우려다 생길 피해를 두 번째 숫자로 둔다. → [[reward-hacking]]

## 2026-12-28 — 불변 조건은 있던 버그도 지킨다 ([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 X 글이고 위키는 열지 않았다. 데모 프로젝트의 결과다.

- 부탁: *"측정값 2만 건을 100밀리초, 그러니까 10분의 1초 안에 파일로 만들어 줘."*(03:10~03:15) 내용은 똑같아야 하고 테스트도 통과해야 한다. 어디가 느린지는 적지 않는다. 결과는 약 40밀리초였다.
- ⭐ 나중에 드러난 것: 같다고 확인한 자료는 한 묶음뿐이었고, 이름이 같은 관측소 두 곳의 측정값이 한 줄로 합쳐지고 있었다. *"원래부터 그랬고 사람이 결과를 그대로 유지하라고 했으니 클로드도 그대로 뒀습니다."*(08:44~08:48)
- 12-22 절과 12-26 절의 *무엇이 그대로여야 하는지* 에 단서가 붙는다. 불변 조건은 꼼수를 막지만, 기준이 된 옛 동작이 옳은지는 따로 물어야 한다. 비교한 자료의 범위도 묻는다.

## 2026-12-31 — 재기 쉬운 숫자가 목표를 밀어냈다 ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

- 목표는 중계 수준의 영상이었는데 Opus 4.5는 한 장을 그리는 시간만 재며 127번을 고쳤다. 원본의 말: *"judged every one on a single number, how many seconds a frame took to render."*(원본 02:01~02:05)
- 그 숫자는 좋아졌다. 잔디와 관중과 카메라 네 대를 지운 덕이다. 12-28 절의 불변 조건이 여기에는 없었다. *화면에 차가 보여야 한다* 한 줄이면 막혔을 것이다(위키의 추론).
