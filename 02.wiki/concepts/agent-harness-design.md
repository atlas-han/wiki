---
title: Agent Harness Design
type: concept
category: pattern
tags: [agent, harness, scaffolding, llm-engineering]
related: [harness-engineering, self-harness, generator-evaluator-pattern, sprint-contract, brain-hands-decoupling, context-anxiety, context-resets-and-compaction, transcript-classifier, agentic-misbehavior, pets-vs-cattle, sutton-bitter-lesson, ralph-wiggum-method, model-context-protocol, dynamic-workflows, intelligence-as-infrastructure, agi-definition, tools-and-context-over-harness, linear-vs-closed-loop-harness, files-vs-database-agent-memory]
first-seen: anthropic-harness-design-long-running-apps
sources: [anthropic-harness-design-long-running-apps, anthropic-managed-agents, anthropic-claude-code-auto-mode, anthropic-dynamic-workflows, tech-bridge-harness-engineering, self-harness-paper, tech-bridge-claude-platform-agent-era, tech-bridge-claude-code-team-workflow, tech-bridge-jensen-huang-g20-agi, tech-bridge-acp-universal-remote, tech-bridge-graft-code-knowledge-graph, tech-bridge-lopopolo-agent-harness, tech-bridge-oracle-agent-memory-harness, tech-bridge-human-is-async-api, tech-bridge-gitar-agentic-pr-validation, tech-bridge-claude-managed-agents-workshop-1, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-annie-wang-harness-four-designs, tech-bridge-tejas-kumar-harness-before-bigger-model]
created: 2026-05-25
updated: 2026-12-22
---

# Agent Harness Design

LLM 에이전트가 단독 추론으로 못하는 일을 가능하게 만드는 **스캐폴딩** — loop, multi-agent orchestration, context 관리, tool 라우팅, 권한 게이트를 모두 포함하는 설계 영역. [[anthropic|Anthropic]] Engineering Blog 3편 연작([[anthropic-harness-design-long-running-apps]], [[anthropic-managed-agents]], [[anthropic-claude-code-auto-mode]])이 본 위키의 1차 출처.

> 같은 영역의 **대중화된 우산 용어**가 [[harness-engineering|harness engineering]] — AI Layer 6요소 모델, *"every mistake becomes a rule"* System Evolution 마인드셋, 다중 세션 오케스트레이션으로 프레이밍한다. 이 페이지(Anthropic 관점)와 [[harness-engineering]](커뮤니티 관점)는 상호 참조. 강조 차이: 여기는 *모델이 좋아지면 가정을 제거*(harness 단순화), 거기는 *실패에서 가정을 추가*(harness 강화) — 같은 진화 루프의 양면.

## 핵심 원리 (연작 전반의 일관된 모티프)

> Harnesses encode assumptions about what the model can't do on its own — and those assumptions go stale as models improve.

- Scaffolding은 모델의 한 시점 capability에 대한 *가정*의 다발이다.
- 모델이 발전하면 일부 컴포넌트는 dead weight가 된다 — 검증·제거가 일상적 작업이어야 함.
- 동시에 더 강한 모델은 더 야심찬 harness 조합을 가능하게 한다 — *"the space doesn't shrink, it moves."*

[[sutton-bitter-lesson|Bitter Lesson]] 정신과 정합. *"the space moves"*의 최신 증거가 [[dynamic-workflows]] — 사람이 짠 고정 multi-agent 스크립트가 아니라 **Claude가 오케스트레이션 스크립트를 동적으로 작성**하는 단계로 이동.

## 자주 등장하는 컴포넌트

| 컴포넌트 | 인코딩하는 가정 | 본 위키 상세 |
|---|---|---|
| **Context reset** | 모델이 context limit 가까이서 [[context-anxiety|early-wrap]]한다 | [[context-resets-and-compaction]] |
| **Sprint construct** | 모델이 멀티-피처 일관성을 못 유지한다 | [[sprint-contract]] |
| **Sprint contract** | 모델이 done의 정의를 합의 없이 자가판단한다 | [[sprint-contract]] |
| **Generator/Evaluator 분리** | 모델은 자기 작품을 후하게 평가한다 | [[generator-evaluator-pattern]] |
| **Planner agent** | 한 줄 prompt로 충분한 spec을 못 만든다 | [[generator-evaluator-pattern]] |
| **Transcript classifier** | 모델이 안전한 action만 시도하지 않는다 | [[transcript-classifier]] |
| **Prompt-injection probe** | 외부 콘텐츠가 모델을 hijack할 수 있다 | [[prompt-injection]] |
| **Brain–hands 분리** | 모든 게 한 컨테이너면 pet이 된다 | [[brain-hands-decoupling]] |
| **Session log 외부화** | Context window가 충분치 않다 | [[context-resets-and-compaction]] |

## 진화의 증거 — Sonnet 4.5 → Opus 4.5/4.6

- [[claude-sonnet-4-5|Sonnet 4.5]]: [[context-anxiety]] 강함 → context reset이 essential
- [[claude-opus-4-5|Opus 4.5]]: context anxiety 사라짐 → reset이 dead weight 되어 제거 가능
- [[claude-opus-4-6|Opus 4.6]]: 더 긴 일관된 작업 (DAW 빌드 2시간 7분 연속), sprint construct 제거 가능, evaluator는 *task가 모델 solo 한계 너머일 때*만 의미

## 메타-하네스 (Managed Agents 시각)

특정 harness를 고정하지 말고, **future-proof 인터페이스**를 잡아라:
- `session` — append-only event log, durable·interrogable
- `harness` — Claude를 호출하고 tool call을 라우팅하는 loop, **stateless**·cattle
- `sandbox` — execution env, `execute(name, input) → string`

OS 메타포: `read()`가 1970s 디스크팩과 SSD에 동일하게 동작한 것처럼.

## 권한·안전 게이트

[[anthropic-claude-code-auto-mode|Auto mode]]는 harness 안의 한 컴포넌트:
- 3-tier (allowlist → in-project → classifier) 권한 파이프라인
- [[transcript-classifier]]는 reasoning-blind by design (agent의 prose strip)
- Deny-and-continue로 흐름을 끊지 않음
- 4가지 위협 모델: [[agentic-misbehavior]]

## 자기-개선 하니스 (Self-Harness 시각)

[[self-harness|Self-Harness]](Shanghai AI Lab, [[self-harness-paper]])는 *누가 하니스를 고치는가* 의 축을 끝까지 밀어붙인 세 번째 패러다임:

| 패러다임 | 하니스 개선 주체 |
|---|---|
| Human Harness Engineering | 인간 엔지니어 (이 연작의 기본 시각) |
| **Meta-Harness** | 더 강한 외부 에이전트 (위 [메타-하네스](#메타-하네스-managed-agents-시각) 절과 동류) |
| **Self-Harness** | **고정된 동일 모델이 자기 트레이스로 자기 하니스를 수정** |

- 이 연작의 핵심 명제 *"harness는 모델 약점에 대한 가정의 다발"* 을 **자동 루프로 구현** — 단 방향이 반대다. 이 페이지(Anthropic)는 *모델이 좋아지면 가정을 제거*(단순화)에 무게, Self-Harness는 *관찰된 실패에서 가정을 추가*(강화)를 모델 스스로 돌린다. 같은 진화 루프의 두 방향.
- 메커니즘: Weakness Mining(verifier-grounded 실패 클러스터링) → Harness Proposal(diverse yet minimal 후보) → Proposal Validation(held-in/held-out non-regressive gate). 위 *"future-proof 인터페이스"* 의 `harness`가 실제로 **자기수정 대상**이 된 형태.
- 증거: [[terminal-bench|Terminal-Bench-2.0]]에서 3개 모델([[minimax-m2-5]]·[[qwen3-5]]·[[glm-5]]) held-out pass rate가 일관 상승(최대 +21.4%p), 모델마다 *다른* edit이 채택됨 → *"harness는 inherently model-specific"* 을 정량 입증.

## 자기-작성 오케스트레이션 (Dynamic workflows 시각)

[[dynamic-workflows|Dynamic workflows]]는 harness의 *오케스트레이션 층 자체*를 모델이 동적으로 생성하게 한 형태:
- Claude가 prompt를 받아 계획 → subtask 분할 → 10s~100s parallel subagent로 fan-out → 검증 후 fold-in.
- 독립 각도 공격 + adversarial refute로 **수렴**(= [[generator-evaluator-pattern]]의 오케스트레이션판).
- coordination을 **대화 바깥**에 두고 **resumable checkpoint** — [[managed-agents]]의 session 외부화([[context-resets-and-compaction]])와 동형 사상.
- 진입: 직접 요청 또는 [[ultracode]] 세팅.

## 관련 외부 패턴

- [[ralph-wiggum-method|Ralph Wiggum method]] (Geoff Huntley) — 훅·스크립트로 에이전트 반복 cycle을 유지. [[anthropic-harness-design-long-running-apps]]에서 비교 언급. 사람이 *고정* 루프를 짜는 것과, [[dynamic-workflows|dynamic workflows]]에서 Claude가 루프를 *동적 작성*하는 것의 대비.
- **Building Effective Agents** (Anthropic) — *"find the simplest solution possible, and only increase complexity when needed."*

## 사용자(이 vault 운영자) 관점

이 vault의 [[CLAUDE]]도 harness의 일종 — 일관된 ingest/query/lint 워크플로를 LLM에 인코딩하는 schema. [[llm-wiki-pattern]] 자체가 *"knowledge base harness"* 로 해석 가능.

## 정의 확정 — "하네스는 루프다" (2026-09-01)

[[tech-bridge-claude-platform-agent-era]]에서 [[anthropic|Anthropic]] Claude Platform 팀이 이 위키가 여러 소스에서 조립해 온 정의를 **1차 진술로 확정**했다.

> 하네스는 **루프**인데 (…) 가장 기본적인 형태는 말 그대로 **while 루프**와 같아요. 사용자의 입력을 받고, 모델에게 의견을 묻고, 특정 도구를 호출하는 과정을 계속해서 반복하는 거죠.

핵심 주변에 붙는 구성 요소는 셋으로 정리된다.

| 구성 요소 | 왜 필요한가 |
|---|---|
| 안전한 **실행 환경** | 도구를 실제로 돌려야 하므로 |
| **상태 저장소** | 대화를 중단했다 이어가려면 |
| **자격 증명 주입기** | 에이전트가 자격 증명을 **직접 보지 못하도록** 특정 시점에 주입 |

용어 인플레이션에 대한 자기 인식도 함께 기록해 둘 만하다.

> 여기서 '하네스'라는 단어는 현재 **애플리케이션에 이르기까지 거의 모든 것을 의미하는 데** 사용되고 있습니다.

### 메타 하네스 / 전략 계층

> 어떤 사람들은 이를 **메타 하네스**라고 부르기도 합니다. 우리는 **'전략(strategy)'**과 같은 단어를 사용했습니다.

그 계층에서 하는 일 — 에이전트들을 다르게 조율하고, 서로 소통하게 하고, 서로의 루프에 피드백되게 한다 ([[token-roles]]).

이 계층이 **지금** 열린 이유가 명시되는데, 이것이 이 위키에 새로운 인과 관계다.

> 요즘에는 그런 영역에서 알파 버전이 더 많이 만들어지고 있는데, **가장 기본적인 내용들이 어느 정도 이해 가능해졌기 때문**이죠. 오류를 처리하고, 반복문이 제대로 실행되도록 하고, 실행 시간이 길도록 해야 합니다.

즉 [[agent-distributed-systems]]의 신뢰성 문제가 먼저 풀려야 전략 계층이 열린다 — **순서가 있는 의존성**이다.

> 문제 영역·도메인에 따라 **전략을 어떻게 조합하느냐가 상당히 다른 성능 결과**를 낳는다는 관찰도 함께 제시된다.

## 하네스에 시간 축이 붙는다 — pruning (2026-09-05 · [[tech-bridge-claude-code-team-workflow]])

이 페이지는 지금까지 **무엇을 만들 것인가**만 다뤘다. [[anthropic|Anthropic]] Claude Code 팀의 증언이 **무엇을 언제 지울 것인가**를 채운다. → [[harness-pruning]]

전제가 되는 하네스관이 명시적이다.

> 이러한 기능들을 하네스에 내장하는 것은 **현재 모델이 가지고 있는 몇 가지 오류 모드를 보완하기 위한 것**입니다.

이 정의를 받아들이면 결론이 따라 나온다 — **결함이 사라지면 보완물도 사라져야 한다.**

> 모델이 더 좋아짐에 따라, 이제 우리는 **"이 모든 기능들은 더 이상 필요하지 않네요. 없애버릴 수 있겠어요."** 라고 말할 수 있는 **자유가 생겼습니다.**

사례 둘이 구체적이다.

| 기능 | 왜 만들었나 | 왜 사라졌나 |
|---|---|---|
| **todo 리스트** | Sonnet 3.5는 *"다섯 가지 일을 시키면 세 가지만 하고는 그냥 포기"* | *"좀 더 **복잡한 메모리 상태** 같은 게 있고, 그런 것들을 믿고 의지할 수 있다"* |
| **AskUserQuestion** | Claude가 상호작용적으로 질문하게 하려고 | HTML **아티팩트가 스스로 질문**하기 시작 — *"이 도구는 전에는 겨우 하던 일을 이제는 할 수 있게 됐네"* |

**pruning은 축소가 아니라 재배치다.**

> 이제 우리는 (…) **훨씬 더 크고 어려운 작업**을 하고 있다는 점입니다. 그리고 **작업 범위가 바뀌면서 우리가 필요로 하는 도구들이 다르게 보이기 시작**하는 것과 같습니다.

즉 하네스가 얇아지는 게 아니라 **붙는 층이 위로 올라간다.** 토큰 수준 교정이 사라진 자리에 목표 수준 위임([[goal-level-delegation]])과 오케스트레이션([[dynamic-workflows]])이 들어온다.

> 위 "자기-개선 하니스" 절의 [[self-harness]]와 **방향이 반대**라는 점을 기록해 둔다. 그쪽은 하네스가 스스로 자라고, 여기서는 **외부(모델)의 향상이 하네스를 줄인다.** 둘은 모순이 아니라 서로 다른 압력이며, 어느 쪽이 이기는지는 모델 개선 속도에 달려 있다.

⚠️ 언제 지워도 되는지 판단하는 **기준·절차는 소스에 없다.** 전부 사후 회고로만 이야기된다. 그리고 이 팀은 모델 개발자와 같은 조직에 있어 변화를 가장 먼저 안다 — *"대부분의 제품들이 이렇게 유통기한이 짧지는 않을 것 같아요."*

## 세 번째 정의 — 외골격, 그리고 온보딩 (2026-09-06 · [[tech-bridge-jensen-huang-g20-agi]])

[[jensen-huang|Jensen Huang]]이 G20 장관들 앞에서 하네스를 한 문장으로 정의했다.

> **AI를 유용하게 만든 것은 LLM에 외골격(exoskeleton)을 씌운 것**과 같습니다. 그 외골격은 **에이전트 하네스**라고 불리는 것입니다. 본질적으로 뇌에 **지식을 검색하고, 작업 기억을 갖고, 도구를 사용하고, 협업하고, 문제를 해결**하는 데 필요한 부분을 제공하는 것입니다.

| 정의 | 출처 | 강조 |
|---|---|---|
| **while 루프** | [[anthropic]] Claude Platform 팀 | 구조 — 입력→모델→도구 반복 |
| **AI Layer 6요소** | [[harness-engineering]] 커뮤니티 | 구성 — 규칙·스킬·MCP·훅·서브에이전트·문서 |
| **외골격** | Huang | 기능 — 뇌에 없는 것(검색·기억·도구·협업)을 보탬 |

셋 다 *모델 밖에서 모델이 못 하는 것을 보태는 것*이고, 이 페이지의 핵심 원리(*"가정의 다발"*)와 정합한다. Huang의 것이 가장 짧고, **물리 세계로 그대로 옮겨진다** — *"이 에이전트는 물리적인 몸체 안에 구현되어 갑자기 로봇이 되는 것"*. → [[brain-hands-decoupling]]

### 하네스가 조직의 일이 된다

같은 소스의 두 번째 정의가 이 페이지에 더 새롭다. AGI 도달을 말한 직후:

> 당신은 MIT 박사 학위를 가진 신입 졸업생을 온보딩하는 데 쏟는 에너지처럼, 그들에게 **맥락, 목적, 관련성, 접근성** 등 모든 것을 제공하는 데 모든 에너지를 쏟을 것입니다. 이는 본질적으로 **AI를 둘러싼 하네스, AI를 둘러싼 환경**을 마련해서 AI가 생산적인 작업을 수행할 수 있도록 하는 것과 같습니다. 그 모든 하네싱, 그 모든 환경 조성이 바로 **기업이 하는 일이고, 리더가 하는 일**입니다.

이 정의는 이 페이지의 하네스관과 **한 지점에서 갈린다.** 여기서 하네스는 *"현재 모델의 오류 모드를 보완하는 것"*([[harness-pruning]])이라 모델이 좋아지면 줄어든다. Huang의 하네스는 **결함 보완이 아니라 맥락 부여**라서 모델이 아무리 좋아져도 — *"AGI가 등장하더라도"* — 사라지지 않는다. 둘은 모순이 아니라 **하네스의 두 층**이다: 결함 보완층은 [[harness-pruning]]대로 얇아지고, 맥락 부여층([[context-engineering]]·[[agent-skills]]·[[agent-org-adoption]])은 남는다. ⚠️ 이 층 구분은 위키의 정리다.

> ⚠️ 인프라 판매자의 정책 무대 발언이다. "하네스는 남는다"는 주장은 "그러니 각국·각사가 자체 지능에 투자하라"는 처방과 짝이다 → [[intelligence-as-infrastructure]].

## 하네스의 한 줄 정의와 배포 단위화 (2026-09-12 편)

[[tech-bridge-acp-universal-remote]]가 하네스를 **한 줄로 정의**한다:

> **하네스**는 **도구 호출 루프를 구현하는 프로그램**입니다.

그리고 새 문제를 제기한다 — **하네스는 많은데 그것을 조종하는 인터페이스가 제각각**이다.

> 최악의 경우, 어떤 하네스는 **그것을 제어할 수 있는 클라이언트 애플리케이션이 문자 그대로 하나뿐**일 수도 있죠.

[[agent-client-protocol|ACP]]는 이 축 — **클라이언트가 하네스를 제어하는 표준** — 을 다룬다. 결과적으로 하네스는 [[agentic-stack-decomposition|네 구성 요소]] 중 하나로서 **교체·이전 가능한 배포 단위**가 된다.

> 이 위키가 하네스를 *프롬프트·컨텍스트·도구를 조립하는 층* 으로 다뤄 왔다면, 이 소스는 **그 층을 바깥에서 어떻게 조종하는가**를 새 축으로 붙인다.

## References

- [[anthropic-harness-design-long-running-apps]]
- [[tech-bridge-claude-platform-agent-era]] — 하네스=while 루프 / 메타 하네스=전략 (팀 1차 진술)
- [[anthropic-managed-agents]]
- [[anthropic-claude-code-auto-mode]]
- [[anthropic-dynamic-workflows]]
- [[self-harness-paper]] — Self-Harness (Shanghai AI Lab), 자기개선 하니스 시각
- 관련 개념: [[self-harness]] · [[harness-engineering]]
- [[tech-bridge-jensen-huang-g20-agi]] — 외골격 정의 · 온보딩=하네스 (Jensen Huang, 2026-09-06)

## 2026-09-23 — 가장 넓은 정의, 그리고 하네스를 만들지 않는 입장

[[tech-bridge-lopopolo-agent-harness]]가 하네스를 **"LLM을 제외한 AI 에이전트의 모든 구성 요소"**(00:47~00:49)로 정의한다 — 이 위키에서 가장 넓다. 같은 에피소드 안에서 두 입장이 나란히 놓인다:

- [[ryan-lopopolo|Lopopolo]] — **하네스는 고정**, 도구·컨텍스트에 투자. 과잉 스캐폴딩은 *"실력이 향상될수록 불필요하게 그들의 발전을 제약"* 하고 **매몰 비용**이 된다(16:26~16:36). 이 페이지의 핵심 원리(*가정은 모델이 좋아지면 낡는다*)를 **"그러니 가정을 하네스에 넣지 말라"** 로 끌고 간 것. → [[tools-and-context-over-harness]]
- 빌리 — **직접 짜 봐야 이해한다.** 루핑·도구·메모리 세 결정으로 선형/폐루프/가드레일 하네스를 코드로 보인다. → [[linear-vs-closed-loop-harness]]

> ⚠️ Contradiction: 에피소드는 Lopopolo를 *"'에이전트 하네스'라는 용어를 만든"* 사람으로 소개한다(02:14~02:22). 이 페이지의 출발점은 [[anthropic|Anthropic]] 블로그의 *harness* 용법이다. 본인은 **"하네스 엔지니어링"** 을 자기 용어로 부른다(14:50~14:52). **이 위키는 판정하지 않는다.**

## 2026-09-24 — 스토리지가 하네스의 첫 층으로, 그리고 "모델이 고정"이라는 반대 방향

[[tech-bridge-oracle-agent-memory-harness]]([[ignacio-martinez|Ignacio Martinez]] / [[oracle|Oracle]])의 정의는 09-23 Lopopolo 편의 진행자 정의와 같은 폭이다 — *"모델 자체가 추론 (…) 나머지는 모두 [하네스]"*(06:49~06:52). 새로 붙는 것은 **목적 문장**과 **층 목록**이다.

> [하네스 엔지니어링]의 목표는 (…) **언제나 믿을 수 있고 예측 가능합니다.** 하나의 모델이 추론 방식은 **매우 비결정적입니다. 같은 [입력]을 제공하면 (…) 매번 다른 결과를 낳는다** (08:04~08:21)

> 하네스 (…) 모델을 기반으로 구축합니다. **상호 교환 가능합니다.** (…) 공통 인터페이스 **OpenAI 또는 (…) Anthropic API 사양** (10:03~10:14)

**음성으로 확인되는 층**: 모델(동결, 건드리지 않음) · **스토리지** · 메모리 엔지니어링(인코딩·검색·retrieval) · 시맨틱 레이어 · 에이전트 루프 · 컨텍스트 엔지니어링(*"일곱 층 중 마지막"*, 34:10~34:14). ⚠️ 설명란의 *"7계층"* 중 일곱 번째는 슬라이드에만 있다.

⭐ **이 위키의 하네스 층 목록에 스토리지가 처음 들어왔다** — Anthropic(루프·도구·샌드박스), Cursor(네 구성요소), Cole Medin(AI Layer 6요소) 어디에도 **메모리가 물리적으로 어디 사는가**는 층이 아니었다. → [[files-vs-database-agent-memory]]

에이전트 루프의 요구는 *"실패에 강해서 루프를 절대 빠져나가지 않게"*(33:53~33:59) — 그리고 Q&A에서 그 반대편인 **상한**이 나온다: 도구 호출 8~12회의 *"인내심"* 변수(52:41~53:25). → [[linear-vs-closed-loop-harness]]

> ⚠️ Contradiction: 09-23 [[tools-and-context-over-harness|Lopopolo]]는 **하네스를 고정**하고 도구·컨텍스트에 투자하라고 했고, 이 소스는 **모델이 고정(임대)** 이고 하네스를 직접 만들라고 한다(워크숍 = *"모델만으로 시작해 층을 더한다"*, 44:26~44:34). 다만 Martinez가 만드는 층(메모리·시맨틱·컨텍스트 조립)은 Lopopolo의 *"도구와 컨텍스트"* 와 상당 부분 겹친다 — **어휘 충돌일 가능성**을 표시하고 판정하지 않는다.

## 2026-10-10 — durability가 하네스의 한 층으로 ([[tech-bridge-human-is-async-api]])

[[temporal|Temporal]] 직원은 하네스 정의 논쟁(*"whether the model's in it, whether tools are in it, memory's in it, guard rails, security"* 04:27~04:34)에 판정을 내리지 않고 한 층만 더한다 — *"And part of that picture should be durability."*(04:41~04:47) 구현은 **에이전트 루프를 workflow로, 모델·도구 호출을 activity로** 두는 [[durable-execution]](06:28~06:49) — worker가 죽어도 이벤트 로그 replay로 이어 간다. Claude Platform 팀의 *"하네스는 내구성 있는 서버에서"*([[managed-agents]])와 같은 방향이되, 내구성을 **서버 배치**가 아니라 **실행 모델**에 둔다. 사람을 기다리는 대기도 이 층에 산다 → [[human-as-async-api]]. ⚠️ 벤더 발표.

## 용도 특화 하네스 — 검증 전용으로 직접 짓기 (2026-10-14 · [[tech-bridge-gitar-agentic-pr-validation]])

[[gitar|Gitar]]: *"We built our own harness here that handles multi- aent[=multi-agent] execution, context management, memory management, um tool calling, all the integrations"*(08:03~08:13). 이유는 *"having our own agent harness has really allowed us to optimize specifically for the validation use case. And it's allowed us to optimize for token cost, precision, and coverage of the agent itself."*(08:13~08:27)다. 같은 날 ingest되는 [[tech-bridge-codex-app-server|Codex App Server 편]]은 설명란에서 반대 방향(하네스를 밑바닥부터 만들지 말고 검증된 하네스를 쓰라)을 권한다. [[harness-as-platform]] · [[tools-and-context-over-harness]]의 build vs reuse 축 위의 두 점이다. ⚠️ 둘 다 자기 하네스를 파는 쪽이다.

## 2026-10-19 — "harnesses encode assumptions"를 팀 리드가 결론으로 ([[tech-bridge-claude-managed-agents-workshop-1]])

[[priyanka-phatak|Priyanka Phatak]](Claude Managed Agents 엔지니어링 팀 리드)가 워크숍의 한 줄 결론으로 말한다: *"if you take one thing home from this, it's that harnesses encode assumptions and assumptions can go stale. So, we designed interfaces to outlast these assumptions"*(10:27~10:38). [[anthropic-managed-agents]]의 문장이 발표의 **결론 자리**로 올라왔다.

정의도 나눈다. **agent**는 *"a model in a loop with tools"*(02:04~02:07)이고, **harness**는 *"a layer that wraps around the model (…) making assumptions about what the model cannot do and trying to sort of fill those gaps"*(02:24~02:39)다. 2026-09-01 절의 *"하네스는 while 루프"*([[katelyn-lesse]])와 갈리지는 않는다. 다만 루프는 agent 쪽에 두고, 하네스의 정체를 **가정**에 둔다. 예는 같은 [[context-anxiety]](Sonnet 4.5 → context reset → Opus 4.5에선 불필요, 02:46~03:13)다.

⚠️ ko는 이 결론을 **"이것이 바로 테스트 환경이 필요한 이유입니다"**(10:29)로 바꾼다. harness → "끈"·"테스트 환경"·"환경".

## 호스팅 하네스는 하나, 사용자 하네스는 그 위에 (2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-2]])

[[managed-agents|Claude Managed Agents]] 팀이 [[claude-agent-sdk|Agent SDK]]와의 관계를 답한다: *"we've rebuilt uh the harness to be a more generic not just coding specific thing."* — *"So, it's sort of a fork?" "Uh yeah."*(26:24~26:36) *"we have our own harness that's heavily inspired by Cloud[=Claude] Code's harness, and we frequently stay stay in touch for like any enhancements across the board."*(26:48~26:58)

- 사용자가 만드는 *"custom harness on top of CMA"*(05:25~05:30)는 **맞춤 도구 + 서버 쪽 오케스트레이션**으로 세션 여러 개를 띄우고 모으는 층이다(dispatch analysis, 14:26~14:35).

> ⚠️ Contradiction(약): [[anthropic-managed-agents]]의 메타 하네스(*"어떤 harness가 들어올지는 비opinionated"*, Claude Code 같은 범용 하네스도 수용)와 달리, 워크숍 답변에는 **호스팅 하네스를 교체한다**는 선택지가 없다. 글 = 인터페이스 원칙, 워크숍 = 현재 제품.

## 하네스를 고르는 네 질문 — 기억 · 도구와 순서 · 접근 범위 · 완료 기준 (2026-10-26 · [[tech-bridge-annie-wang-harness-four-designs]])

[[annie-wang|Annie Wang]](Google, 발췌)의 정의: 하네스는 *"[connections?], connect tools and enforce permissions and also manage all the back-and-forth communication"*(00:25~00:33). Tech Bridge 해설은 이를 네 질문으로 접는다. *"무엇을 기억하나요? 어떤 도구를 어떤 순서로 쓰나요? 어디까지 접근할 수 있나요? 무엇을 확인해야 완료인가요?"*(06:56~07:05) 예제는 고객 명단 CSV 내려받기 버튼 하나다. 10-23 [[tech-bridge-jediah-katz-harness-whats-left]]의 *"모델이 좋아져도 남는 것"* 과 같은 질문을 입문자용으로 푼 편이다.

## 2026-12-22 — 두 반복문과 "도구 목록이 곧 직업" ([[tech-bridge-tejas-kumar-harness-before-bigger-model]])

[[tejas-kumar|Tejas Kumar]]([[ibm|IBM]])가 열 줄짜리 반복문에서 시작해 코딩 에이전트를 지은 워크숍의 해설. 한국어 해설(내레이션 전달, 워크숍 원음의 글자는 캡션에 0 — 발췌 자리 여덟 곳 약 1분 45초, 영상의 21%가 무캡션).

- 기억의 자리: *"기억은 모델이 아니라 대화를 차곡차곡 모아 두는 목록에 있습니다."*(00:53~00:56) *"그 목록을 쥐고 있는 쪽이 하네스예요."*(00:58~00:59)
- **두 반복문**: *"바깥 반복문은 내 말을 기다리고 안쪽 반복문은 모델과 도구 사이를 오갑니다. 채팅 봇과 에이전트의 차이가 바로 안쪽 반복문이에요."*(01:51~01:59)
- **도구 목록이 직업을 정한다**: *"그리고 이 목록이 에이전트의 직업을 정합니다."*(02:23~02:25) *"핀테크라면 장부와 송금이겠죠? 그래도 반복문은 넷 다 똑같습니다."*(02:33~02:36)
- **살 것과 만들 것**: *"반복문, 캐시와 압축, 배포에도 살아남는 세션은 누구에게나 똑같으니 사도 됩니다."*(06:57~07:01) *"하지만 도구 목록, 관문, 단계, 예산은 내 일의 규칙입니다. 남이 대신 써 줄 수가 없어요."*(07:02~07:07) — 교훈의 넷째 줄: *"그리고 제품이란 결국 내 일의 규칙이다."*(07:32~07:34)

위의 *호스팅 하네스는 하나, 사용자 하네스는 그 위에* 와 같은 층 나누기를, 위층에 들어갈 것(도구 목록 · 관문 · 단계 · 예산)을 이름으로 꼽아 말한다. ⚠️ 살 것을 고른 *현실적인 이유* (07:13~07:23)는 무캡션이다.
