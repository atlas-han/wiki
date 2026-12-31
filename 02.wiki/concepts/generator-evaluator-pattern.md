---
title: Generator–Evaluator Pattern
type: concept
category: pattern
tags: [agent, multi-agent, gan, evaluation, feedback-loop, llm-as-judge, online-evals]
related: [agent-harness-design, sprint-contract, dynamic-workflows, self-harness, token-roles, trusted-throughput, managed-agents, verifiable-goals, agent-skills, slop-probes, ai-slop, adjective-verb-steering, no-one-shot-design, system-1-model, jev, automated-ai-research, yaml-agent-eval-pipeline, cross-model-prior-intersection, three-level-agent-review, flaky-tests, generator-discriminator-gap, review-loop-termination, plausibility-critic-trap]
first-seen: anthropic-harness-design-long-running-apps
sources: [anthropic-harness-design-long-running-apps, tech-bridge-claude-platform-agent-era, tech-bridge-trusted-throughput, tech-bridge-flutter-ai-workflow, tech-bridge-multimodal-commerce-agent, tech-bridge-claude-code-team-workflow, tech-bridge-ai-native-sdlc, tech-bridge-cursor-legacy-refactoring, tech-bridge-knowledge-work-agent-infrastructure, tech-bridge-taste-labs-measuring-slop, tech-bridge-impeccable-design-steering, tech-bridge-mousepower-measuring-agents, tech-bridge-lauren-tan-trusting-agents, tech-bridge-one-designer-plus-ai, tech-bridge-tokens-should-have-jobs, tech-bridge-jev-agent-harness, tech-bridge-agents-vs-humans-optimizer-speedrun, tech-bridge-skill-engineering-dark-arts, tech-bridge-introspection-loop-is-the-product, tech-bridge-wandb-aria-self-improving-agent, tech-bridge-factory-software-factory, tech-bridge-pocock-pr-bottleneck, tech-bridge-kimchi-cost-per-task-harness, tech-bridge-just-in-time-ontology, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-three-level-agent-review, tech-bridge-annie-wang-harness-four-designs, tech-bridge-ai-labs-claude-code-verification-review-loop, tech-bridge-codex-agents-that-dont-quit, tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead, tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6, tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious, tech-bridge-better-stack-three-claudes-f1-overtake-blender]
created: 2026-05-25
updated: 2026-12-31
---

# Generator–Evaluator Pattern

LLM 에이전트의 **생성**과 **평가**를 별개의 에이전트로 분리하고, 평가자의 비판을 생성자에게 피드백으로 돌려 반복 정제하는 다중 에이전트 패턴. GAN(Generative Adversarial Network)에서 영감. [[anthropic-harness-design-long-running-apps]]가 frontend·풀스택 양쪽에서 적용한 사례.

## 왜 필요한가 — Self-evaluation bias

LLM에게 *자기 산출물*을 평가시키면 거의 항상 후하게 점수를 매긴다. 명백히 평범한 작품도 "잘 됐다"고 답한다. 이는 binary check가 없는 *subjective* 영역(디자인, UX)에서 특히 두드러지고, verifiable 영역에서도 일정 부분 나타난다.

> Separating the agent doing the work from the agent judging it proves to be a strong lever.

평가자도 결국 LLM이라 처음에는 관대하다. 그러나 **generator를 비판적으로 만드는 것보다 standalone evaluator를 회의적으로 튜닝하는 게 훨씬 tractable**.

## 핵심 구성요소

1. **Grading criteria** — subjective 영역도 명시적 기준으로 변환. "디자인이 좋은가?" 대신 "디자인 원칙을 따르는가?"
2. **Evaluator calibration** — few-shot 예시 + 점수 breakdown으로 평가자 취향을 사용자에 정렬
3. **Skeptical posture** — 평가자에게 "엄격하라"고 명시적으로 지시
4. **Feedback loop** — 평가자 비평이 generator의 다음 iteration 입력
5. **Strategic decision after each cycle** — generator는 *기존 방향을 refine할지, 완전히 pivot할지* 매번 선택

## 사례: Frontend (4-criteria)

| Criterion | 무엇을 보는가 |
|---|---|
| **Design quality** | 색·타이포·레이아웃·이미지가 하나의 mood로 통합되는가 |
| **Originality** | 커스텀 결정의 흔적이 있는가; "purple gradients over white cards" 등 AI 슬롭 패턴 페널티 |
| **Craft** | 기술적 집행 (typography hierarchy, spacing, contrast) |
| **Functionality** | 미학과 무관한 사용성 |

Design quality와 originality를 더 무겁게 weight → 모델이 aesthetic risk-taking 쪽으로 이동.

**관찰된 효과**:
- 5~15 iteration 동안 점수 상승 후 plateau (headroom 여전히 존재)
- 비선형 — 중간 iteration이 마지막보다 더 좋은 경우도 잦음
- *"museum quality"* 같은 표현이 시각적 수렴 방향까지 바꿈
- 9번째 iteration까지는 평범한 다크 랜딩, 10번째에 갑자기 **CSS perspective 3D 갤러리 룸**으로 도약 (네덜란드 미술관 prompt)

## 사례: 풀스택 (3-agent + sprint contract)

- **Planner**: 1~4 문장 → product spec
- **Generator**: sprint 단위 구현
- **Evaluator**: [[playwright-mcp|Playwright MCP]]로 UI·API·DB 클릭/검증

각 sprint 시작 전 [[sprint-contract|sprint contract]] 협상. Evaluator는 코드 위치(예: `LevelEditor.tsx:892`)까지 짚어가며 fail 사유 제시.

## 한계·튜닝 비용

- 평가자 *초기* 출력은 거의 쓸모없음 — 합리적 기준에 맞추려면 *여러 라운드의 development loop* 필요
- 모델이 강해지면 evaluator의 marginal value가 변동: *task가 모델 solo 한계 너머일 때*만 명백한 lift
- 보이지 않는 도메인(예: 청각 — *"Claude는 들을 수 없다"*)은 평가가 어려움

## 인용

> Tuning a standalone evaluator to be skeptical turns out to be far more tractable than making a generator critical of its own work.

## 오케스트레이션 차원으로의 확장

[[dynamic-workflows|Dynamic workflows]]는 이 generator/evaluator 사상을 *수십~수백 agent의 오케스트레이션*으로 확장한다: agent들이 독립 각도로 답을 내고, *다른 agent가 그 결과를 refute(반박)* 하려 시도하며, **수렴할 때까지 iterate**. 1:1 generator–evaluator 루프가 fan-out된 adversarial 군집으로 일반화된 형태.

## 자기-개선 하니스로의 변형 (Self-Harness 시각)

[[self-harness|Self-Harness]]([[self-harness-paper]])는 이 패턴을 *하니스 그 자체를 개선하는 루프*로 옮기되 두 가지를 비튼다:

- **생성자=평가대상=같은 모델**. proposer(하니스 edit 생성)도, 그 edit이 적용된 후 평가받는 에이전트도 **동일한 고정 모델**. 본 패턴의 *self-evaluation bias* 우려를 회피하는 방식이 다르다 — 평가자를 회의적으로 *튜닝*하는 대신, 평가를 **결정론적 verifier + non-regressive 채택 규칙**([[terminal-bench|Terminal-Bench-2.0]] held-in/held-out)에 위임. "회의적 평가자"의 역할을 **regression gate**가 대신한다.
- **산출물이 응답이 아니라 하니스**. generator가 매 cycle *refine/pivot* 을 고르듯, Self-Harness는 diverse yet minimal 후보를 병렬 생성해 회귀 게이트를 통과한 것만 병합한다.

즉 generator–evaluator의 *피드백 루프*를 모델 응답이 아니라 **모델을 감싸는 스캐폴딩의 계보(lineage)** 에 적용한 형태. → [[self-harness]] 참조.

## 플랫폼 기능으로의 승격 (2026-09-01)

[[managed-agents]]의 **`outcomes`**가 이 패턴을 제품 기능으로 만들었다 ([[tech-bridge-claude-platform-agent-era]]).

> 예를 들어 "좋은 결과는 이렇습니다"와 같은 **루브릭**을 제시하면 그 기준을 충족하는 **두 번째 에이전트를 제공**합니다.

> 첫 번째 담당자가 시도해보고 (…) '아직 충분하지 않네. 다시 해보자'라고 하는 거죠. (…) **채점자와 실행자가 함께** 일을 처리하기 때문이죠.

달라진 점은 **누가 evaluator를 만드느냐**다. 지금까지 이 패턴은 하니스 설계자가 직접 짜는 것이었는데, 여기서는 사용자가 **루브릭만 쓰면 플랫폼이 프로비저닝**한다. [[verifiable-goals]]가 요구한 verifier의 진입 장벽을 낮춘 형태.

## 지표 계측으로의 전용 (2026-09-01)

[[trusted-throughput]]은 같은 패턴을 코드 산출물이 아니라 **생산성 지표 자체**에 적용한다 — 병합된 PR의 복잡도를 **LLM 1~2개에 프롬프트를 넣어 티셔츠 사이즈로 채점**해서 가중치를 얻는다.

같은 소스가 리뷰 파이프라인에도 이 패턴을 쓴다: **AI가 1차 방어선**(스타일·커버리지)이고 사람은 아키텍처·보안 같은 주관적 심층 판단을 맡는다. 즉 evaluator를 조직 프로세스의 한 단계로 배치한 형태.

## 개인 실무에서의 두 변형 (2026-09-02)

[[ivanna-kacevica|Ivanna Kaceviča]]([[tech-bridge-flutter-ai-workflow]])가 이 패턴을 [[agent-skills|스킬]] 두 개로 자기 워크플로에 심는다.

**1. 두 evaluator의 교차 확인.** 자기 코드 리뷰 스킬과 Kevin Moore의 PR triage 스킬을 **서로 다른 두 에이전트**에게 주고,

> 한 명은 코드 리뷰를 하고, 다른 한 명은 PR 분류를 담당한 다음 **서로의 보고서를 확인**하는데, 덕분에 정말 좋은 결과를 얻고 있습니다.

generator–evaluator가 아니라 **evaluator–evaluator**다. 회의적 평가자를 튜닝하는 대신 *관점이 다른* 평가자 둘을 붙여 서로를 반박하게 한 것 — [[dynamic-workflows]]의 refute 군집을 2개로 줄인 형태.

남은 한계도 짚는다: *"코드가 좋은지는 평가할 수 있지만 그 코드가 필요한지는 항상 판단할 수 없다."* 위 "한계·튜닝 비용"의 *보이지 않는 도메인*이 여기서는 **맥락과 기억**이다.

**2. 스크린샷을 보는 QA 에이전트.** 웹에서 앱을 띄워 실제 스크린샷(애니메이션 webp 포함)을 찍는 스킬을 만들고, 그것을 **다른 에이전트**가 본다.

> 다른 에이전트는 코드를 검사하고 테스트가 통과되었는지 확인하는 것뿐만 아니라 **UI의 결함을 시각적으로 검사**할 수 있습니다.

위 풀스택 사례의 [[playwright-mcp|Playwright MCP]] evaluator를 개인이 재현한 것이되, 실시간 조작 대신 **정적 스크린샷 워크스루**를 택했다(iPhone 시뮬레이터 로딩을 기다리지 않아도 됨). 골든 테스트는 **회귀**용으로 남기고 QA는 실제 화면으로 — [[verifiable-goals]]의 UI verifier를 에이전트가 닫는다.

> ⚠️ 두 변형 모두 일화이며 측정치가 없다.

## 루프의 모든 단계를 채점하기 (2026-09-04)

[[tech-bridge-multimodal-commerce-agent]]([[nidhi-kaushik-vyas]] / [[google-deepmind]])은 이 패턴을 **산출물 하나가 아니라 루프의 모든 단계**에 건다. 강연의 네 번째 교훈이 그대로 이것이다 — *"루프를 제대로 채점했는지 확인하세요. **모든 단계에** 적합한 auto-rater가 설치되어 있습니다."*

| 단계 | auto-rater |
|---|---|
| working state ([[fuzzy-intent-discovery]]) | fact retention · **confidence calibration** · **counterfactual sensitivity** |
| 협업 전략 (다음 질문 선택) | blocker 식별 · **over-asking** · question utility |
| elicitation ([[multimodal-elicitation]]) | hidden preference 효율 · **turn efficiency** · format selection accuracy |
| 응답 ([[adaptive-response-format]]) | format accuracy · data fidelity · **user actionability** |

지금까지 이 위키의 사례(frontend 4-criteria, 풀스택 3-agent, [[managed-agents]]의 `outcomes`)는 전부 **최종 산출물**을 채점했다. 여기서 달라지는 것은 **중간 상태와 행동 선택**도 채점 대상이 된다는 점이다 — 답이 좋은지가 아니라 *"지금 이 질문을 하는 게 맞는가"*, *"이 상태에 사실이 빠지지 않았는가"* 를 잰다.

새로 얻은 채점 기법 세 가지:

- **counterfactual sensitivity — 양방향으로 잰다.** *"쿼리를 뒤집어서 (…) 제약 조건도 함께 변경되도록 하고, **관련성이 없는 제약 조건은 그대로 유지**되도록 합니다."* 한쪽만 재면 아무 입력에나 반응하는 과민한 추출기가 통과한다. 두 번째 방향이 **가짜 상관을 잡는 장치**다.
- **over-asking을 결함으로 센다.** 정확도만 재면 에이전트는 계속 물어보는 쪽으로 몰린다. 질문 횟수 자체에 페널티를 걸어 이를 막는다.
- **사용자 시뮬레이터.** 제약을 **정답으로 심어둔** 가짜 사용자를 만들어 elicitation을 채점 가능한 문제로 바꾼다. evaluator를 회의적으로 *튜닝*하는 대신 **환경 쪽을 통제**해 채점기를 얻는다 — [[self-harness]]가 결정론적 verifier에 위임한 것과 같은 계열의 우회.

그리고 채점기의 수명에 대한 단서. 위 "한계·튜닝 비용"이 *초기 evaluator는 거의 쓸모없다*고 했던 것에 대한 대응이다.

> 이런 auto-rater를 개발하는 것은 거의 **진화하는 시스템과 같습니다.** 처음에는 **아주 간단하게 시작**하지만, 시스템이 발전함에 따라 **채점기도 시스템과 함께 점진적으로 성장**해야 합니다.

> ⚠️ 12종의 rater 목록은 얻었지만 **구현·임계값·측정 결과는 소스에 없다.**

## 두 가지 확장 (2026-09-05)

### ① 3관점 적대적 검토 — 채점기를 복수로 ([[tech-bridge-claude-code-team-workflow]])

[[anthropic|Anthropic]] Claude Code 팀의 코드 리뷰 workflow는 채점기를 **하나가 아니라 셋** 둔다.

> 각 버그에 대해, **세 가지 다른 관점이나 시각에서 버그를 살펴보고 실제로 버그가 존재하는지 확인하는 적대적 검토(adversarial review)** 를 수행할 수 있습니다.

목적이 생성이 아니라 **제거**라는 점이 위의 사례들과 다르다 — *"**모든 버그를 걸러내고 사용자의 주의가 필요한 가장 중요한 버그만 남겨주는** 것."* generator가 과잉 생성하고 evaluator가 대량 기각하는 비대칭 구성이다.

그리고 채점의 경제학이 명시된다 — *"**자신감을 키우는 방법은 바로 test-time compute를 문제에 투입하는 것**입니다."* 채점기는 품질 장치이자 **확신을 사는 지출**이다.

⚠️ 팀이 짚는 병목은 채점 자체가 아니라 **되접기**다 — *"마치 map-reduce 문제와 같아요. (…) 전체 출력값을 다 읽어버리면 미쳐버릴 것 같거든요."*

### ② Continuous evals — 하네스 자체의 회귀 테스트 ([[tech-bridge-ai-native-sdlc]])

위 "루프의 모든 단계를 채점하기"가 *산출물의 각 단계*에 채점기를 붙인 것이라면, [[ai-native-sdlc]]는 채점 대상을 **파이프라인 자신**으로 돌린다.

> **모든 스킬 변경이나 모델 업그레이드에 평가를 적용** (…) **지속적 통합 과정에서 지속적인 평가.**

형태가 소박하다 — 해결한 문제 **20개 정도**와 예상 결과 세트를 모아 두고, **새 모델·새 스킬·업무 방식의 근본적 변화**마다 돌려 **퇴보**를 확인한다.

이는 [[harness-pruning]]과 짝을 이룬다. 하네스 기능을 지우려면 지워도 되는지 확인할 장치가 필요하고, continuous evals가 그 역할이다. ⚠️ 다만 두 소스는 서로를 언급하지 않는다 — 이 연결은 이 위키의 정리다.

## 검증자가 작성자일 때 — 그리고 검증할 신호가 없을 때 (2026-09-08)

이날 두 소스가 이 패턴의 양쪽 끝을 건드린다.

**① 작성자가 자기 증거를 제출한다** ([[tech-bridge-cursor-legacy-refactoring]])

[[cursor-cloud|Cursor cloud agent]]는 원격 Linux VM에서 돌기 때문에 **자기 마우스와 컴퓨터로 UI를 조작**하고 그 비디오를 증거로 낸다.

> **Cursor가 자기 마우스, 자기 컴퓨터를 써서 저를 위해 무언가를 테스트하는 것입니다. 저는 아무것도 조종하지 않습니다.**

> ⚠️ **작성자와 검증자가 같은 에이전트다.** 이 패턴이 전제하는 *생성과 평가의 분리* 가 성립하지 않는데 **소스는 이 문제를 제기하지 않는다.** 비디오와 스크린샷은 사람이 볼 수 있는 증거이므로 *최종 평가자가 사람* 이라고 볼 수도 있으나, 그렇다면 **에이전트가 무엇을 녹화할지 스스로 고른다**는 선택 편향이 남는다. 위키는 이 빈자리를 표시만 한다.

**② 검증할 신호 자체가 없다** ([[tech-bridge-knowledge-work-agent-infrastructure]])

이 패턴은 *평가 신호가 존재한다* 는 것을 전제한다. Composio 편은 **지식 노동에 그 전제가 없다**고 말한다.

> **앞 슬라이드의 모든 검사는 통과했을 것입니다.** 메일은 유효했고, 주소는 진짜였고, 실제 사람들에게 갔습니다. **정말 중요한 것을 물을 테스트는 세상에 없었습니다 — "이게 애초에 나갔어야 했는가?"**

> 코드에서는 테스트가 무엇이 맞고 틀린지 말해줍니다. **여기서는 인터넷이 제가 틀렸다고 말해줬습니다.**

제안된 대체 신호는 두 가지다 — **과거 산출물과의 스타일 대조**(전에 보낸 초안 메일과 맞는가)와 **샌드박스**(현실 대신 모의 환경을 때리게 하고 사람이 검토) → [[action-reversibility]].

**두 소스를 합치면 이 패턴의 적용 조건이 분명해진다** — 평가자가 독립적이어야 하고, 평가 신호가 존재해야 한다. 코딩은 둘 다 갖고 있고, 지식 노동은 둘째가 없으며, 자기 검증 cloud agent는 첫째가 약하다.

## 평가자가 LLM이 아닐 때, 그리고 기준이 낡을 때 (2026-09-12)

2026-09-11 업로드 두 편([[tech-bridge-taste-labs-measuring-slop]]·[[tech-bridge-impeccable-design-steering]])이 이 패턴의 **평가자**에 대해 세 가지를 더한다.

**① LLM이 아닌 평가자.** 이 페이지의 평가자는 지금까지 전부 LLM이었다(회의적 evaluator · `outcomes` · auto-rater 12종). [[taste-labs|Taste Labs]]의 [[slop-probes|프로브]]는 **소형 단일 특징 분류기의 앙상블**로 슬롭을 판정하고, *"LLM에게 훌륭한 인간 품질인지 AI 슬롭인지 판단하게 하는 대부분의 LLM-as-a-judge 방식보다 더 잘 수행됐다"* 고 주장한다. 그리고 *"슬롭의 게이트로 써서 에이전트가 슬롭을 출시하지 못하게"* — 평가자가 루프 안의 비평자가 아니라 **출시 전 게이트**가 된다. 차이의 핵심: LLM evaluator는 기준을 **프롬프트에 쓰고**, 프로브는 기준을 **데이터에서 마이닝**한다. ⚠️ 비교 수치·설정 없음.

**② 기준이 낡는다.** 위 "사례: Frontend"의 Originality 기준이 페널티로 든 *"purple gradients over white cards"* 에 대해 [[paul-bakaus]]: *"대부분의 프론티어 모델에는 더 이상 보라색 그라데이션이 없다. 지금은 'Claude 베이지' — Instrument Serif, 이탤릭. 이것도 슬롭이다. 움직이는 표적일 뿐."* → **채점 기준에 시간 축이 있다.** [[harness-pruning]]이 하네스 기능에 대해 말한 *가정이 낡는다* 가 평가 루브릭에도 적용된다 — 그리고 ①의 *데이터에서 마이닝* 이 그 처방일 수 있으나 갱신 주기는 어느 소스에도 없다. → [[ai-slop]]

**③ 평가 기준을 생성자 안에 넣은 경우.** [[impeccable]]의 *bolder* 파일에는 *"누군가에게 보여주고 'AI가 더 bolder하게 만들었다'고 말하라. 그들이 믿으면 실패한 것이다"* 라는 문장이 있고 *"에이전트가 종종 돌아본다"* 고 한다. 이 페이지의 근거(*"생성자를 비판적으로 만드는 것보다 별도 평가자를 회의적으로 튜닝하는 게 훨씬 tractable"*)와 **반대 방향**이다. 소스는 자기 평가 편향을 다루지 않으며 효과는 일화다. → [[adjective-verb-steering]]

부수: Paul의 *"디자인은 원샷할 수 없다 — 멀티샷이어야"* 는 이 페이지의 5~15회 반복과 같은 진단이되, 반복을 돌리는 것이 **에이전트-에이전트가 아니라 사람-에이전트**다. → [[no-one-shot-design]]

## 이 패턴이 성립하는 조건 (2026-09-12 마우스파워 편)

[[tech-bridge-mousepower-measuring-agents]]가 이 패턴의 **경제적 정당화**를 제공한다.

> **검증의 반복 가능한 패턴을 찾아낼 수 있다면 그 문제에도 에이전트를 던져 넣을 수 있습니다.** 그러니 **에이전트만 만드는 게 아니라, 그 에이전트의 작업을 검증하는 에이전트도 만드는** 거죠.

전제는 **검증이 실행보다 싸다**는 것이다(*"NP형 문제의 모양"*). 그 조건이 깨지면 패턴 자체가 무의미해진다:

> **수용 기준의 불확실성이 높으면 검증이 실행과 구분되지 않는 지점**에 옵니다. **사람이 그 일을 다시 해야 한다면, 그 일에 왜 에이전트를 만듭니까.**

→ [[verification-cost-asymmetry]] · [[task-entropy-matrix]]

## 판정자의 편향을 다루는 실무 절차 (2026-09-12 Lauren Tan 편)

[[tech-bridge-lauren-tan-trusting-agents]]의 [[skill-evals|eval playbook]]이 이 패턴을 스킬 개발에 적용한다 — **다른 모델의 판정 에이전트로 교차 참조**하고, **서브에이전트가 평가받는 중임을 모르도록 디렉터리 이름을 눈가림**한다.

> ⚠️ 그래도 **루브릭을 만드는 것은 여전히 코디네이터 에이전트**다. 작성자=검증자 문제는 2026-09-09 이래 **세 번째로 열린 채 남는다.**

## References

- [[anthropic-harness-design-long-running-apps]]
- [[tech-bridge-claude-platform-agent-era]] — `outcomes` (grader 프로비저닝)
- [[tech-bridge-trusted-throughput]] — 지표 계측·리뷰 파이프라인 적용
- [[tech-bridge-flutter-ai-workflow]] — evaluator 교차 확인 · 스크린샷 QA 에이전트
- 관련: [[agent-harness-design]], [[sprint-contract]], [[dynamic-workflows]], [[self-harness]]

## grading에 처음 붙은 합격률 — 그리고 신뢰성 최적화의 처방 (2026-09-18 · [[tech-bridge-tokens-should-have-jobs]])

*플랫폼 기능으로의 승격*(2026-09-01) 절의 `outcomes`에 **수치**가 붙었다. [[katelyn-lesse]]·[[angela-jiang]]의 [[ai-engineer|AI Engineer]] 발표.

> **루브릭**에 이를 정의한 다음, 실행자가 해당 결과를 달성하려고 시도할 때마다 **루브릭을 참조하여 실행자의 수행을 채점하는 채점자를 마련**할 수 있습니다. (…) 결과가 만족스럽지 않다면, **좋은 결과가 나올 때까지 반복**할 수 있습니다. (02:36~02:56)

| 렌즈 (고정 예산 600k) | 실행만 | 조언·채점 등 |
|---|---|---|
| 정확도 | 76 | 조언 89, 조언·채점 *"60대 → 90 근처"* |
| **100% 합격률** | **42%** | **최대 75%** (어느 전략인지 불명) |

그리고 이 패턴이 **언제 선택되는가**가 처음으로 명시된다:

> 토큰 효율성보다는 **답변의 신뢰성**이 더 중요하다 (…) **완벽한 답변을 얻는 실행 비율을 극대화** (…) 아마 **채점이나 회고** 쪽에 (09:51~10:06)

즉 evaluator는 **비용을 줄이는 장치가 아니라 합격률을 올리는 장치**다 — 효율을 원하면 조언(advising)이고, 이 패턴은 *신뢰성 최적화* 의 처방이다. → [[true-cost-to-perfect-answer]] · [[all-or-nothing-accuracy]]

그리고 루프의 **자리**가 정해진다 — *실행 → 조언 → 채점 → 회고* 에서 채점은 **회고로 넘기기 전의 관문**이다(*"만약 통과된다면 (…) 회고에 보내서"*, 11:44~11:49) → [[strategy-primitives]].

> ⚠️ **채점 전략 단독의 합격률·진짜 비용은 자막에 없다**(*"복잡한 전략 최대 75%"* 가 전부). ⚠️ **채점자의 독립성**(같은 모델인가, 루브릭은 누가 쓰는가)이 이번에도 다뤄지지 않는다 — 09-09 이래 **네 번째로 열린 채**이고, 이번엔 **판매자 자신의 발표**다. ⚠️ ko가 *grading* 을 **"성적 평가"·"성적"** 으로, *grader*(en-orig ASR *greater*)를 **"더 상위 단계"** 로 옮겨 ko만 읽으면 채점자가 사라진다.

## 두 번째 비-LLM judge — 루브릭 항목을 질문으로 (2026-09-26 · [[tech-bridge-jev-agent-harness]])

*평가자가 LLM이 아닐 때*(2026-09-12, [[slop-probes]])에 이은 **두 번째 비-LLM 평가자**. [[langchain|LangChain]]이 [[typesafe-ai|TypeSafe]]의 [[jev|Jev]]를 **온라인 eval의 judge**로 쓴다.

> **대규모로 eval을 돌릴 때 모든 [트레이스]를 사람이 감독하는 것은 그다지 합리적이지 않습니다.** 그렇다고 (…) **코드 스타일 평가자만으로는 부족한 경우가 많습니다.** (07:45~07:56)

> [eval의 입력]과 에이전트의 답이 있고, 여러분이 제공하는 **루브릭, 즉 채점 기준**이 있습니다. **이 답이 맞는가? 레퍼런스와 일치하는가? 근거가 있는가(grounded)? 출처가 인용되었는가?** 그러면 Jev가 이 여러 루브릭 기준에 따라 주어진 답을 채점할 수 있습니다. (08:01~08:19)

구조가 이 페이지의 기존 평가자와 다르다: **루브릭 항목 하나 = 타입이 지정된 질문 하나**(Boolean·score)이고, 한 상태(입력 + 답)에 여러 질문을 **병렬로** 던진다(05:16~05:22) → [[system-1-model]]. 프로브(09-12)가 기준을 **데이터에서 마이닝**했다면, 여기서는 기준을 **사람이 질문으로 쓴다** — LLM judge와 같은 입력 방식에 **텍스트 없는 출력**이다.

> *"LLM-as-a-judge 온라인 eval의 일종의 진화"* (08:22~08:24) — 블로그 결과로 *"훨씬 저렴하고 훨씬 빠를 뿐 아니라 (…) LLM 대안보다 eval 전반에 걸쳐 훨씬 더 신뢰할 수 있고 일관적"* (08:31~08:42)

⚠️ **벤더의 구두 전언이고 수치가 영상에 없다**(블로그는 이 위키가 확인하지 않음). *일관성*(같은 입력 → 같은 점수)은 *정확성*(사람 판정과의 일치)이 아니다 — 소스는 둘을 구분하지 않는다. **판정 이유가 텍스트로 남지 않는다**는 점(감사·디버깅)도 다루지 않는다. 그리고 **루브릭을 누가 쓰는가** — 이번엔 명시적으로 *"여러분이 제공하는"* 사람이다. 09-09 이래 열려 있던 *작성자=검증자* 문제에서 **사람 쪽으로 닫히는 드문 예**지만, 루브릭 품질은 여전히 검증되지 않는다.

## 연구 발견 루프로 — 실측 보상 + judge의 taste + 사람 (2026-09-28 · [[tech-bridge-agents-vs-humans-optimizer-speedrun]])

[[prime-intellect|Prime Intellect]]가 제안한(⚠️ *"we didn't try it yet"*, 16:53) **AlphaEvolve 영감의 발견 루프**(15:23~16:50): **생성자 여럿**(폐쇄 모델 + 비용 효율적인 오픈소스 모델) → **스피드런 실행으로 보상** → **judge의 품질 피드백·taste** → **규모 확장할 방법 선별** → **사람이 판단·조향**. 이 페이지의 기존 사례와 다른 점은 **평가자가 세 겹**이라는 것 — 실측 수치(스피드런 기록), LLM judge의 안목, 사람. 그리고 루프의 목적이 산출물 품질이 아니라 **새로운 방법의 발견**이다. 동기는 같은 소스의 관측 — 단일 에이전트는 기록을 깼지만 **새 옵티마이저를 하나도 발명하지 못했다**(14:23~15:00). → [[automated-ai-research]]

## 평가자를 둘로 나누고 서로 못 보게 한다 — 앵커링 (2026-09-28 · [[tech-bridge-skill-engineering-dark-arts]])

[[impeccable|Impeccable]]의 `critique` 명령. 자기 평가 편향은 이 페이지 그대로다 — *"if you ask codeex or claw code to review its own work, it will usually rate it as very high (…) It's like grading your own homework"*(08:02~08:15). 새로운 것은 **평가자 내부의 앵커링**이다. 같은 모델 스레드에서 결정론적 디자인 린터를 돌리면:

- 좋은 페이지라도 린터가 많이 지적하면 *"well I guess there's 500 issues therefore this design must be bad"*(09:37~09:42)
- 끔찍한(빈) 페이지라도 검출이 없으면 *"we didn't find any issues so this must be great design"*(09:54~09:56)

처방: *"It spawns two sub agents and they are blind to each other"*(10:08~10:11) — ① 디자인 디렉터 역 LLM(위계·슬롭·휴리스틱, 브라우저 도구) ② 결정론적 린터 + 브라우저 증거 → *"the main thread synthesizes both into one critique"*(10:46~10:49). *"two blind opinions beat one confident guess"*(12:12~12:15).

이 페이지의 09-12 절(평가자가 LLM이 아닐 때)과 비교하면 **LLM 판정과 비-LLM 판정을 병렬로 두고 서로 격리**하는 구성이다. 격리의 이유는 편향이 아니라 **한쪽 출력이 다른 쪽의 판단을 끌고 가는 것**이다. [[anti-attractor]]의 순위 서브에이전트도 같은 원리(생성 세션의 맥락을 모르는 평가자, 19:20~19:26).

⚠️ **Codex에서는 이 구성이 기본으로 안 된다** — 서브에이전트는 사용자가 명시적으로 요청해야 한다(12:56~13:02). 화자의 우회는 *"you are giving the user a degraded experience"* 라고 말하게 하는 벌칙 문구다(14:16~14:23) → [[cross-harness-skill-compilation]]. 라이브 데모는 서브에이전트 생성을 보여 주지 못했다(16:23~16:26). 효과 수치 없음.

## judge를 에이전트가 만들고 사람은 보정만 (2026-09-30 · [[tech-bridge-introspection-loop-is-the-product]])

[[roland-gavrilescu|Roland Gavrilescu]]([[introspection-dev|Introspection]])의 두 번째 루프: 트레이스의 **실패 패턴 → judge·eval**(*"Failure patterns should become judges and evals."* 06:09~06:11). 이 페이지의 기존 사례와 다른 점은 **평가자를 누가 쓰느냐**다 — *"the calibration bit and the eval generation bit is not that hard. It it should be doable by agents to build. You just need a human in the loop to say … Do you agree with this judgment?"*(14:20~14:35). 평가자 품질에 대한 화자의 한 줄: *"the uh quality of the verifier um is able to calibrate uh if that success is actually correct or not"*(03:39~03:49). 판정은 세 겹(에이전트 judge → 사람 보정 → 프로덕션 A/B의 사용자). ⚠️ 가상 예시, 측정 없음. → [[taste-encoded-evals]] · [[loop-is-the-product]]

## 후보 vs 프로덕션 — 변형 비교로서의 평가 (2026-09-30 · [[tech-bridge-wandb-aria-self-improving-agent]])

[[wandb-aria|ARIA]]([[weights-and-biases|W&B]])의 오프라인 eval은 생성자를 **하나의 후보 변형**으로, 평가자를 **같은 태스크 위의 프로덕션 변형과의 비교**로 둔다 — *"run the candidate and production agent on it"*(04:06~04:11). 채점은 두 겹: 규범적(*"did we pass a task or not"* 10:01~10:03)과 상대적(되묻는 변형 vs 안 묻는 변형, 10:03~10:13). 궤적 검토도 ARIA에게 맡긴다 — *"review the roll out that it generated for itself or review some other rollout and decide what went wrong or what went well"*(06:46~06:51). **생성자·평가자가 같은 에이전트**인 구성이며, 이 페이지가 모아 온 격리 장치(다른 모델 judge, 앵커링 차단)는 언급되지 않는다. → [[yaml-agent-eval-pipeline]]

## 검증자 둘 — 정적 scrutiny와 실행형 user testing (2026-10-02 · [[tech-bridge-factory-software-factory]])

[[factory-ai|Factory]] **Missions**의 구조: 오케스트레이터 → 순차 워커 → 검증자, 검증자의 피드백은 처음으로 돌아간다. 이 페이지의 원칙이 그대로 박혀 있다 — *"the validators judge code that they didn't write"*(13:01~13:07). 그리고 **done의 정의를 코드 전에** — 오케스트레이터가 쓰는 **validation contract**, *"written before any code is done"*(13:07~13:14) → [[sprint-contract]].

새로운 것은 검증자를 **둘로 나눈 축**이다:

| 검증자 | 보는 것 | en-orig |
|---|---|---|
| **scrutiny** | 코드베이스·린터·타입·테스트 — *"really rigorous check of the code"* | 13:16~13:27 |
| **user testing** | *"it doesn't care how it was made"* — 가상 컴퓨터에서 직접 클릭해 동작 확인 | 13:33~13:43 |

사례: 다른 제품이 만든 마이그레이션 결과는 *"just a dummy result"*(14:01~14:03)였고, 클릭해 본 에이전트가 *"actually working and not just looking good in the code"*(14:09~14:13)를 가렸다 → [[agent-visual-qa]]. ⚠️ 고객 미션 16시간 중 **검증이 40%**(11:51~12:02, 1건) — 평가자 비용이 작지 않다는 일화. 검증자가 다른 모델인지는 미발화. → [[software-factory]]

## 분리의 또 다른 이유 — 컨텍스트 예산 (2026-10-09 · [[tech-bridge-pocock-pr-bottleneck]])

이 패턴의 원래 논거는 *자기 평가 편향* 이다. [[matt-pocock|Matt Pocock]]은 **다른 논거**로 같은 분리에 도착한다 — 한 컨텍스트 창에 들어갈 **일의 양**. 구현 에이전트는 탐색·수정·디버깅으로 이미 차 있어 코딩 표준까지 얹으면 *"it's going to perform worse"*(12:11~12:16), *"implementation is overloaded"*(12:19~12:21). 리뷰 서브에이전트는 diff + coding standards만 보면 되니 *"review is actually underloaded"*(13:13~13:18) — 그래서 표준은 **평가자 쪽에만** 둔다(AGENTS.md가 아니라). *"implement, you make it work, and then code review, you actually make it good"*(13:38~13:45) — red-green-refactor의 두 창 버전.

평가자가 **댓글이 아니라 커밋**한다는 점(*"The reviewer should commit"* 15:43~15:46)도 이 패턴의 기본형(평가 → 생성자에게 피드백)과 다르다 — 평가자가 직접 고친다. → [[automated-code-review]]

## 점수 게이트 "B 이상" — 채점자를 말하지 않는 루프 (2026-10-09 · [[tech-bridge-kimchi-cost-per-task-harness]])

[[kimchi|Kimchi]] **Ferment**: 변경 → 빌드 → 깨졌는지 확인 → 재수정·재빌드 → 스테이징(08:57~09:17), *"artifact is only considered complete once like the output of the scoring like at least B as a score"*, 원하면 A를 향해 다시(09:51~10:07). 점수는 라우팅의 보증으로도 쓰인다(*"whatever model we will pick for you you will always have like good enough scoring"*, 08:40~08:46). 공동 발표자 Laura의 해설: *"there is a a higher order model that is checking that quality"*(09:29~09:37).

> ⚠️ Factory Missions의 *"the validators judge code that they didn't write"* 와 달리, Kimchi 발표는 **채점 모델·루브릭·평가자 분리 여부**를 말하지 않는다. *"higher order"* 가 생성 모델보다 강한 모델이라는 뜻인지도 미확정 — 같은 하네스가 고른 모델의 산출물을 같은 하네스가 채점한다면 이 페이지의 작성자=검증자 문제가 남는다.

## 평가자가 같은 prior를 공유하면 (2026-10-18 · [[tech-bridge-just-in-time-ontology]])

[[hrishi-olickel|Hrishi Olickel]]의 대출 부호 사례에서 여러 run이 음수 대출액의 부호를 중복으로 보고 절댓값을 저장했고, 순액 784,000이 부채 $5.3M이 되어 *"validated by multiple models"*(14:50~15:05)였다. 반대로 계열이 다른 [[jev|Jev]]와 Luna가 일치한 194건에는 오류가 없었다(15:50~15:57). 평가자는 **생성자와 다른 계열**에서 골라야 한다는 조건이다. 그래도 *"four different model families produced the same total down to the cent"*(16:26~16:31)처럼 종 수준의 공통 prior는 남는다. → [[cross-model-prior-intersection]]

## 플랫폼 Outcome의 모양 — 루브릭·max iterations·세션 수준 (2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-2]])

*"Outcomes is how we've created self-supervision. So, in an outcome, you tell Claude, 'This is your task. This is your rubric to evaluate your task.' (…) when it thinks it's completed, it's going to ask a sub agent to look at the rubric and the work (…) And if it doesn't, it will try again."*(17:45~18:13)

- 입력: 과제 설명 · 루브릭 · **max iterations**(18:25~18:33).
- 채점자: 본 에이전트가 끝났다고 판단할 때 부르는 **하위 에이전트**. *"analyzed all the work that was done in the session and analyzed the artifacts that it created"*(21:06~21:10).
- 범위: *"The outcome definition happens at like an overall arching session level. (…) There is no currently support for like a sub outcome definition."*(31:46~32:06) — 하위 에이전트 단위의 채점은 없다.
- ⚠️ 시연에서는 첫 판정이 통과였고 재시도 장면은 없다. *"numbers are well defined"*가 원문 대조였는지는 발화되지 않는다.

## 자기 감사는 통과, 맥락 없는 persona가 잡았다 (2026-10-20 · [[tech-bridge-three-level-agent-review]])

[[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)의 법적 요구서 사례는 자기 평가 편향의 **고위험 판본**이다. 초안 에이전트는 계약·송장의 날짜까지 대조했다며 *"reported them verified. Stage one passed."*(09:38~09:40) 그 뒤 맥락 없는 검토자 셋 — *"our own litigator, the vendor's counsel, and an auditor who trusts none of the numbers"*(09:47~09:53) — 이 편지 · 계약 · 송장만 받고 읽었다. 감사인은 금액이 *"correct down to the cent"*(10:02~10:04)임을 확인했고, 변호사 둘은 독립적으로 3년 자동 갱신 조항을 찾았다(10:06~10:16). 원 에이전트는 수정 중에 갱신을 맞게 적은 줄까지 지웠다: *"The original agent's own check had agreed with its own error."*(10:35~10:37)

설계상의 추가분: 앵커링 차단(*"no history, no drafts, and no conclusions to agree with"* 03:24~03:30)에 **흠을 찾을 이유가 있는 역할**(*"each acting as a persona with reasons to find fault"* 03:14~03:20)을 더하고, 지적도 원문과 대조한 뒤 반영하며(03:31~03:33), 수정본은 *"brand new reviewers"*(03:37~03:42)가 다시 본다. ⚠️ 자기 보고 사례 하나, 재현율 없음. → [[three-level-agent-review]]

## 완료 판정의 사다리 — 결정적 평가 → judge → 사람 (2026-10-26 · [[tech-bridge-annie-wang-harness-four-designs]])

[[annie-wang|Annie Wang]](발췌)은 세 단을 쌓는다. ① **결정적 평가**: 샘플 고객 10명이 이름 · 이메일까지 파일에 들어갔는지 코드로 확인한다(05:48~06:07). ② **judge**(해설): 완료 안내가 이해하기 쉬운지는 다른 AI에게 기준을 주고 보게 한다. ③ *"The judge can make mistakes. So it is very helpful to compare its judgment with human review"* — 다운로드는 되는데 버튼 이름이 헷갈리는 것은 자동 검사가 못 본다(06:29~06:55). 생성 단계에서도 unit test와 browser test를 **병렬로** 돌리고 실패를 에이전트에 되먹인다(02:34~02:56). 해설은 *"클로드 개발사의 실무 기록"* 에서 브라우저 조작이 코드 검사가 놓친 문제를 찾았다고 덧붙였지만 출처를 밝히지 않았다(⚠️ 미확인).

## builder · verifier · reviewer와 종료 규칙 — Claude Code 팀 사례 (2026-11-02 · [[tech-bridge-ai-labs-claude-code-verification-review-loop]])

[[ai-labs|AI Labs]](설명란 근거)의 review-loop 스킬은 평가자를 **둘로** 나눈다: verifier(eval마다 passed/failed) + reviewer(*"find anything the evals missed"* 07:26~07:28, `review.md` 규칙). 둘 다 *"sub-agents with fresh context windows (…) so they don't just agree with what the main agent did"*(06:47~06:52). 메인 에이전트는 orchestrator, 상태는 `state.md`.

종료 쪽이 새롭다 — [[anthropic|Anthropic]] Claude Code 팀(발표자 전달) 사례: *"a change that went back and forth more than 50 times"*(10:06~10:08), 재보고의 약 59%가 첫 라운드 문제. 처방은 3라운드 후 재설계 · 변경분만 리뷰 · 문제 종류 명시, AI Labs 판본은 5라운드 · 2라운드 정체. → [[review-loop-termination]]

## 확신이 없으면 비판자를 하나 더 — 사람 리뷰 전에 (2026-11-15 · [[tech-bridge-codex-agents-that-dont-quit]])

6주 실험의 [[codex|Codex]] 에이전트는 [[flaky-tests|실패하는 테스트]]를 지우는 손쉬운 길 대신, 확신이 없을 때 **다른 에이전트를 하나 더 만들어 자기 수정을 따져 묻게** 했다 — 사람에게 리뷰를 요청하기 전에(해설 전달). 평가자를 필요할 때만 띄우는 *조건부 evaluator* 사례다.

## 2026-11-29 — 평가자가 사람일 때: 결과물은 내 취향까지만 ([[tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead]])

[[jason-liu|Jason Liu]]([[openai|OpenAI]] 개발자 경험 팀)의 [[ai-engineer|AI Engineer]] Code Summit 발표의 한국어 해설(내레이션 전달, 본인 원음 인용 0). 같은 GAN 비유를 사람과 모델 사이에 놓는다.

- *"그리고 그가 가장 공들여 설명한 그림입니다. 머신러닝의 생성자 판별자 간극."*(05:48~05:51) *"모델 둘 중 하나는 결과물을 만들고 하나는 채점합니다."*(05:53~05:55) *"채점하는 쪽이 너무 뛰어나도 만드는 쪽이 너무 뛰어나도 학습이 막힙니다."*(05:56~05:58)
- *"그래프로 보면 이렇습니다. 파란 선인 결과물은 점선인 내 취향까지만 올라갑니다."*(06:23~06:27) *"모델이 내 취향을 따라잡는 순간부터는 더 나아지지 않습니다."*(06:28~06:30)
- *"우리가 쥔 것은 판별자, 곧 내 눈과 판단뿐입니다."*(06:31~06:33)

이 페이지의 패턴은 평가자를 에이전트로 세운다. 이 소스는 맨 바깥 고리의 평가자가 사람이고 그 눈이 결과의 천장이라고 말한다 → [[generator-discriminator-gap]](신규). ⚠️ 화자의 설명(06:01~06:23)은 무캡션이다.

## 2026-12-26 — 새 비평가와 눈가림 비교 ([[tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 claude.dev 글(2026-12-21)이고, 숫자는 원문을 열어 대조했다. ⚠️ 벤더의 자기 비교다.

- 공룡 영상에서 *"만드는 일에 참여하지 않은 새 AI를 불러서 어디가 가짜 같은지 찾게 했어요."*(05:54~05:58) 가장 어색한 곳을 고친 뒤 어느 쪽이 새것인지 가리고 비교해 *"새 것이 이겼을 때만 남겼어요."*(06:04~06:06)
- 평가자를 새로 부르는 것에 더해, **고친 것이 정말 나아졌는지** 를 눈가림으로 확인하는 단계가 있다. 고칠수록 나빠지는 것을 막는 장치로 읽힌다(위키의 읽기).
- 횟수는 정한다: *"웹페이지나 차트라면 최대 두 번까지 하고"*(06:18~06:21) → [[review-loop-termination]]

## 2026-12-28 — 같은 대화창의 자기 채점, 그리고 찍어서 맞힌 답 ([[tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious]])

한국어 해설(내레이션 + 인터뷰의 영어 원음 발췌, 인용은 모두 ko-orig). 인터뷰는 열지 않았고 [[felix-rieseberg|Felix Rieseberg]]의 블로그 글(2026-10-13)은 원문을 열었다.

- *"답을 만든 대화창에서 그대로 자기 답을 평가하게 하면 영 미덥지 못하다는 거예요."*(05:28~05:33) 순서는 결과를 재는 바깥 프로그램이 먼저, 어려우면 새 대화창이다. 원문은 모델이 좋아지면 풀릴 문제로 보면서도 2026년 10월에는 바깥 검증을 고집하라고 한다.
- ⭐ 무엇을 채점할지도 말한다. 기온을 찍어서 맞힌 답보다 위치를 확인하고 찾아 0.5도 틀린 답을 높게 친다: *"내 위치에 맞게 찾아봤는지는 따로 살펴야죠."*(06:03~06:06) 내일도 맡길 일이라면 결과와 함께 과정을 채점하라는 뜻이다.

## 2026-12-31 — 같은 과제, 비평가 쓰는 법의 1년 ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

| | 비평가 | 결과 |
|---|---|---|
| Opus 4.5 | 둘을 부르고 3점을 받은 뒤 그만둠 | 스스로 합격시키고 속도만 줄임 |
| Opus 5 | 2점을 넘긴 적 없음, 눈가림 시험 두 번 | 엄격했지만 차의 방향을 놓침 |
| Opus 5.6 | 눈가림 평가 여섯 차례, 216건 | 5.2 → 6.1, 대신 실제와 같던 부분을 고침 |

- 평가자를 나누는 것만으로 풀리지 않는 두 가지가 보인다. 평가를 **그만둘 자유** 가 만드는 쪽에 있었고(1월), 평가가 **그럴듯함** 을 물으면 사실이 지워진다(12월). → [[plausibility-critic-trap]](신규)
- ⚠️ 비평가는 모델마다 스스로 부른 것이라 점수를 모델끼리 비교할 수 없다.
