---
title: Harness Engineering
type: concept
category: pattern
tags: [agent, harness, ai-layer, coding-agent, orchestration, llm-engineering]
related: [agent-harness-design, self-harness, context-engineering, ralph-wiggum-method, dynamic-workflows, generator-evaluator-pattern, model-context-protocol, llm-coding-guidelines, brain-hands-decoupling, verifiable-goals, spec-driven-development, agent-org-adoption, frontier-engineering, tools-and-context-over-harness, shift-left-interventions, agent-loop-size, yaml-agent-eval-pipeline, research-production-agent-parity, human-plumbing, feedforward-feedback-steering, domain-specific-scripts, harness-as-platform, deterministic-agent-pipeline, inner-outer-meta-loops, factory-engineering, software-factory, model-scaling-durability, chain-length-reliability]
first-seen: tech-bridge-harness-engineering
sources: [tech-bridge-harness-engineering, self-harness-paper, tech-bridge-spec-driven-development, tech-bridge-figma-coding-agents, tech-bridge-frontier-engineering, tech-bridge-ai-native-skills, tech-bridge-cursor-legacy-refactoring, tech-bridge-lopopolo-agent-harness, tech-bridge-skill-engineering-dark-arts, tech-bridge-introspection-loop-is-the-product, tech-bridge-wandb-aria-self-improving-agent, tech-bridge-sdd-enterprise-lessons, tech-bridge-rails-harness-engineering, tech-bridge-uber-debug-assist, tech-bridge-tessl-harness-engineering-factory, tech-bridge-brockman-start-building-before-ready, tech-bridge-lee-robinson-always-on-agents, tech-bridge-tejas-kumar-harness-before-bigger-model, tech-bridge-yacine-mahdid-agent-shapes-long-horizon-harness, tech-bridge-boris-cherny-lex-fridman-unship-claude-code, tech-bridge-google-cloud-five-developer-predictions-2027]
created: 2026-06-03
updated: 2026-12-27
---

# Harness Engineering

대형 언어 모델(LLM)을 감싸는 **wrapper 전체를 설계·구현하는 기술이자 마인드셋**. 모델에 올바른 컨텍스트와 프로세스를 부여해 완전한 기능의 *에이전트*를 만들고, 나아가 여러 에이전트 세션을 자동화된 워크플로로 오케스트레이션한다. 2026년 들어 대중화된 우산 용어로, 2025년의 [[context-engineering|context engineering]]에서 한 단계 진화한 개념으로 제시된다. 출처: [[tech-bridge-harness-engineering]].

> `AI 에이전트 = 기본 LLM(추론 엔진) + 하네스 래퍼(컨텍스트·프로세스 정의)`

본 위키에는 동일 영역을 **Anthropic 관점**에서 다루는 허브 [[agent-harness-design]]가 먼저 존재한다. 이 페이지는 같은 영역의 *대중화된 프레이밍*(AI Layer 모델 · System Evolution 마인드셋 · 다중 세션 오케스트레이션)을 정리하고, agent-harness-design와 상호 참조한다.

## context engineering과의 관계 (진화 지점)

[[context-engineering|Context engineering]]과 harness engineering은 단일 세션 수준에서 거의 같은 질문 — *"모델에 올바른 컨텍스트 생태계를 어떻게 주는가"* — 을 공유한다. harness engineering이 더하는 것은 두 가지:

1. **Control** — 루프, 다중 세션 오케스트레이션, sub-agent. 단순 컨텍스트 주입을 넘어 *행동을 제어*. [[ralph-wiggum-method|Ralph Loop]]가 대표.
2. **Skill issue 리프레임 (마인드셋)** — 아래 [System Evolution](#3-system-evolution-마인드셋) 참조.

> ⚠️ 영상 스스로도 *"becoming such a buzzword"* 라며 대부분이 context engineering과의 차이를 이해하지 못한다고 지적. 차별점은 control과 mindset에 있다.

## 1. 3계층 아키텍처

단일 코딩 에이전트 세션은 세 겹의 래퍼로 본다:

| 계층 | 정체 | 누가 만드나 |
|---|---|---|
| **Base LLM** | [[claude-opus-4-7|Claude]]·GPT 등 순수 추론. 단독으로는 파일시스템·명령 실행 불가 | 모델 제공사 |
| **Tool Harness** | [[claude-code|Claude Code]], Codex 등 — 모델에 터미널·시스템 프롬프트를 입힌 상용 래퍼 | 도구 회사 |
| **AI Layer** | 컨텍스트·프로세스를 정의하는 **최상위 래퍼** | **개발자(나)** |

> *"도구를 고르는 순간 이미 하네스를 고르는 것"* — Claude Code vs Codex 논쟁도 결국 어느 Tool Harness를 택할지의 문제. 하지만 진짜 차이를 만드는 건 그 위의 AI Layer다.

## 2. AI Layer — 6가지 구성 요소

개발자가 직접 제어하는 층. *"프로세스·규칙을 주입하려면 이 6가지 중 하나를 통한다."*

| 구성 요소 | 역할 | 본 위키 |
|---|---|---|
| **Global Rules** | 코딩 표준·제약·패턴 (예: CLAUDE.md / agents.md) | [[llm-coding-guidelines]] |
| **Skills & MCP** | 워크플로·외부 기능 부여 | [[model-context-protocol|MCP]] · [[agent-skills]] (조직 거버넌스 면: inner harness vs outer workflow, registry) |
| **Codebase Search** | LSP·지식 그래프로 코드 컨텍스트 파악 | [[code-knowledge-graph]] |
| **Hooks** | 이벤트 트리거 — 보안 차단·품질 검증 | (아래) |
| **Sub-agents** | 세부 태스크 위임 (병렬/순차) | [[generator-evaluator-pattern]] |
| **Context Docs** | 온디맨드 외부 지식 (markdown·Confluence) | [[context-engineering]] |

**Hooks의 실전 3종**:
- **pre-tool-use 보안 훅** — 파괴적 명령(디렉토리 삭제 등)·민감 파일 읽기를 *실행 전* 차단.
- **stop validation 훅** — 에이전트가 "완료"를 선언하면 테스트·린트·타입체크를 결정론적으로 실행, 실패 시 재반복 강제. ([[verifiable-goals]] 사상과 동형 — *"done"의 검증을 코드에 박는다.)
- **post-edit lint** — 매 파일 수정 후 빠른 lint로 코드베이스를 깨끗이.

## 3. System Evolution 마인드셋

harness engineering의 핵심은 기술 스킬을 넘어 **태도의 전환**이다.

- **Skill issue (안티패턴)**: 에이전트가 실수 → 모델 탓 → *"Opus 5 / GPT-6 나올 때까지 기다리자"*. 책임을 다음 모델 버전으로 미룸.
- **System Evolution (권장)**: *"every mistake becomes a rule"* — 모든 실패는 **legible**(원인이 읽힌다)하므로 하네스 개선의 기회로 본다.
  - 컨벤션 위반 ➡️ `agents.md`에 규칙 추가
  - 파괴적 명령 실행 ➡️ pre-tool-use hook으로 차단
  - → 다음 세션에서 같은 문제 재발 확률을 낮춤. 인간이 *steering*하는 feed-forward 시스템.

이 사상은 [[ralph-wiggum-method|Ralph]]의 *"실패를 거부하지 말고 튜닝 신호로"* 철학, [[agent-harness-design]]의 *"harness는 모델이 못하는 것에 대한 가정의 다발"* 과 정확히 맞물린다. 단, 강조점이 다르다 — agent-harness-design은 *모델이 좋아지면 가정을 제거*(harness 단순화)에, harness engineering은 *실패에서 가정을 추가*(harness 강화)에 무게. 두 방향은 같은 진화 루프의 양면.

[[tech-bridge-frontier-engineering]]의 습관 1이 이 양면을 **매일의 steering 파일 루프**로 서술한다. 에이전트 실수 → skills/steering에 뭐가 빠졌나(추가). Sonnet 3.7 quirk용 do-not은 Opus 4.5 이후 **지울 것**(제거). "아직 필요한가, 아니면 컨텍스트 팽창인가."

> **자동화된 System Evolution = [[self-harness|Self-Harness]].** *"every mistake becomes a rule"* 에서 사람이 `agents.md`에 규칙을 적는 손을 떼고, **에이전트가 자기 실행 트레이스에서 직접 규칙을 합성**하면 그것이 [[self-harness|Self-Harness]](Shanghai AI Lab, [[self-harness-paper]])다. Weakness Mining(실패 클러스터링) → Proposal(diverse yet minimal edit) → Validation(회귀 게이트)의 3단계 루프로, [[terminal-bench|Terminal-Bench-2.0]] 3개 모델에서 *모델마다 다른* 하니스 진화를 정량 입증했다. *skill issue 안티패턴*(모델 탓하며 다음 버전 대기)의 정확한 반례.

## 4. 다중 세션 오케스트레이션 (최종 진화)

거대한 task/PRD를 단일 세션에 몰아넣으면 토큰 비효율 + 모델 과부하로 *"fall flat on its face"* — AI Layer 품질과 무관하게 실패. 해법은 역할이 분리된 세션에 **focused task**를 주고 아티팩트로 핸드오프하는 것.

- **PIV 워크플로 (Plan → Implement → Validate)**: 세 단계를 *각각 별도 세션*으로 분리해 토큰 효율·집중을 유지. 각 스킬이 markdown 아티팩트를 출력 → 다음 세션 입력. 수동으로 하면 사람이 plan 산출물을 직접 implement 세션에 넘김.
- **자동화 = [[ralph-wiggum-method|Ralph Loop]]**: 핸드오프·PR 생성을 스크립트가 자동 연결. 큰 작업을 세부 태스크로 분할 → 완료 표식(`done` 파일)까지 반복 → 보안·정확성·단순성 리뷰 에이전트를 병렬 실행. 인간 베이비시팅 없이 SDLC 자동화.

이는 본 위키의 [[dynamic-workflows|dynamic workflows]](Claude가 오케스트레이션 스크립트를 *동적 작성*)와 대비된다 — Ralph Loop는 사람이 *고정* 스크립트를 짜는 자동화, dynamic workflows는 모델이 오케스트레이션 층 자체를 생성. 둘 다 [[generator-evaluator-pattern]]의 병렬 리뷰 사상을 공유.

## 생태계 도구

- [[archon|Archon]] — 오픈소스 하네스 빌더. Ralph Loop류를 자신의 프로세스·SDLC에 맞춰 커스텀 구축. (발표자의 프로젝트)
- **Google Cloud Agent CLI** — 에이전트 구축 스킬 + 로컬 Playground + 단일 명령 프로덕션 배포·옵저버빌리티 (영상 스폰서).

## 사용자(이 vault 운영자) 관점

이 vault의 [[CLAUDE]] 스키마 + skills(ingest/query/lint/graphify 등) 자체가 AI Layer의 한 구현 — Global Rules(CLAUDE.md) + Skills + Hooks로 LLM에 일관된 워크플로를 인코딩. [[agent-harness-design]]의 *"knowledge base harness"* 시각과 동일.

## 2026-08 교차: 스펙 아티팩트와 조직 도입

[[tech-bridge-spec-driven-development]]의 [[spec-driven-development]]는 AI Layer의 Global Rules / Context Docs를 **저장소 계약**(constitution → spec → plan → task)으로 제품화한 형태. 프롬프트 대신 스펙을 메인 아티팩트로 두면 PIV의 Plan이 휘발되지 않는다.

[[tech-bridge-figma-coding-agents]]의 [[agent-org-adoption]]은 System Evolution을 *조직*에 적용한다. 유용한 에이전트 발견을 즉시 결정론적 체크로 코드화하는 것은 "every mistake becomes a rule"의 팀 운영판. 다만 규칙은 훅만이 아니라 PR 출처 표기·회의론자 로드맵이기도 하다.

## cursor harness — 네 구성요소 (2026-09-08)

[[tech-bridge-cursor-legacy-refactoring]]에서 [[cursor|Cursor]]가 자기 하네스를 명시적으로 정의한다. 이 위키가 모아온 하네스 정의에 하나가 더 붙는다.

> **플랫폼과 모델 사이에 있는 것을 cursor harness라고 부릅니다.** 플랫폼은 Cursor를 쓸 수 있는 모든 표면이고, 모델은 Cursor가 활용하거나 위임할 수 있는 LLM들입니다. 그 사이에 있는 것이 **도구 실행(tool execution) · 캐시 관리(cache management) · 동적 컨텍스트 관리(dynamic context management) · 컨텍스트 조립(context assembly)** 입니다.

| 소스 | 하네스를 무엇으로 정의하는가 |
|---|---|
| [[angela-jiang]] ([[tech-bridge-claude-platform-agent-era]]) | 모델 바깥에서 에이전트를 성립시키는 것 (토큰 역할·도구·루프) |
| **[[cursor]] (이 소스)** | **플랫폼과 모델 사이의 층** — 도구 실행·캐시·동적 컨텍스트·컨텍스트 조립 |

**Cursor 정의의 특징은 캐시 관리와 컨텍스트 조립을 1급 구성요소로 든다는 것**이다. 이 위키의 [[context-engineering]]·[[harness-pruning]]이 다뤄온 것들이 하네스의 **내부 부품으로 명시된** 첫 사례다.

그리고 하네스가 왜 필요한지가 **모델 교체 가능성**으로 설명된다 — 하네스가 그 층을 맡기 때문에 계획과 실행에 서로 다른 모델을 끼울 수 있다 → [[model-mixing-economics]].

> 모델과 플랫폼만 있는 게 아니라 **그 위에 우리가 제공하는 하네스도 있습니다.**

> ⚠️ **당사자 진술.** 하네스를 파는 회사가 하네스가 중요하다고 말하는 구조다. 4월에 쓰였다는 기술 블로그가 언급되나 소스에 링크가 없다.

## "Specs are not enough — you need a harness" (2026-10-02 · [[tech-bridge-sdd-enterprise-lessons]])

[[simon-martinelli|Simon Martinelli]]의 SDD 발표 결론: *"specs are not enough. So you need to harness you need all the context around that that this really works"*(25:10~25:15). 그가 든 가드레일(22:23~24:16):

1. **프로젝트 생성은 AI에게 맡기지 않는다** — 토큰 낭비 + *"outdated application"*(22:42~22:44). start.spring.io 같은 CLI.
2. **규칙 파일은 작게** — CLAUDE.md·AGENTS.md에 다 넣지 말 것. ETH Zurich 연구를 들어 *"the bigger the system prompt the more hallucinations you get probably. So it's maybe even better to have none of those files than a big one."*(23:15~23:23) ⚠️ 연구명·수치 미발화.
3. 아키텍처 문서(arc42), [[agent-skills|스킬]], 큰 문서는 MCP vector search.
4. 결과: *"near deterministic"*(24:06~24:10) — 지우고 다시 돌려도 거의 같은 산출. ⚠️ 측정 없음.

> ⚠️ **Contradiction: Global Rules를 키울 것인가.** 이 페이지의 System Evolution은 *"every mistake becomes a rule"* → `agents.md`에 규칙 추가다. Martinelli는 규칙 파일을 **작게 유지하고 스킬·가이드라인 문서로 뺀다**(CLAUDE.md는 참조만, 16:06~16:34). 둘이 양립하려면 "규칙 추가"의 목적지가 AGENTS.md 본문이 아니라 **참조되는 문서·스킬**이어야 한다 — ⚠️ 위키의 정리.

## References

- [[tech-bridge-harness-engineering]] (1차, 영상)
- [[self-harness-paper]] — System Evolution 마인드셋의 자동화 사례
- [[tech-bridge-spec-driven-development]] · [[spec-driven-development]] — 스펙을 하니스 아티팩트로
- [[tech-bridge-figma-coding-agents]] · [[agent-org-adoption]] — 조직면
- [[agent-harness-design]] — Anthropic 관점 허브
- [[context-engineering]] — 진화의 출발점
- [[self-harness]] · [[ralph-wiggum-method]] · [[dynamic-workflows]] — 자기개선·오케스트레이션 갈래
- [[tech-bridge-tessl-harness-engineering-factory]] — 팩토리의 루프를 짓는 일 (Dru Knox, Tessl)
- [[tech-bridge-brockman-start-building-before-ready]] — "모델 한계 우회는 내구성 없음"과의 긴장 → [[model-scaling-durability]]

## "하네스는 만들지 않는다"는 하네스 엔지니어 (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

[[ryan-lopopolo|Ryan Lopopolo]](Google Cloud)가 **이 용어를 자기 것으로 부르는 사람**으로 나온다 — *"제가 '하네스 엔지니어링'이라고 부르는 것"*(14:50~14:52). 그의 정의는 이 페이지의 System Evolution과 같은 루프를 **"기본 상태로 되돌리기"** 로 요약한다.

> **기본적으로 하네스 엔지니어링의 모든 것은 에이전트를 기본 상태로 되돌리기 위한 점점 더 정교해지는 일련의 기법입니다.** (10:40~10:47)

그런데 그는 *"저는 하네스를 만들어 본 적이 없습니다"*(14:47)라고 한다 — Tool Harness(Antigravity 같은 것)는 **고정**하고 **도구와 컨텍스트**만 만진다. 위 3계층으로 옮기면 **Tool Harness는 고르고 AI Layer만 만진다**는 것과 같은 분업이다. → [[tools-and-context-over-harness]] · 개입의 순서는 [[shift-left-interventions]] · 긴 지평은 [[agent-loop-size]]

| 소스 | 하네스를 무엇으로 정의하는가 |
|---|---|
| **Google 에피소드 진행자 ([[tech-bridge-lopopolo-agent-harness]])** | **LLM이 아닌 모든 것** — *"하네스는 LLM을 제외한 AI 에이전트의 모든 구성 요소"*(00:47~00:49). 빌리: *"의도를 행동으로 연결"*(20:36~20:38) |

> ⚠️ Contradiction: 에피소드의 설명란·내레이션은 Lopopolo를 **"'에이전트 하네스'라는 용어를 만든"** 사람으로 소개한다(02:14~02:22). 본인이 명명을 주장하는 대상은 **harness engineering**이고, 이 위키의 [[agent-harness-design]]은 [[anthropic|Anthropic]] 블로그의 *harness* 용법에서 출발했다. **판정하지 않는다** — 양쪽 게재일이 위키에 월 단위로 없다. 이 페이지의 first-seen(06-03 Cole Medin 편)이 *"2026년 들어 대중화"* 라고 한 것과, Lopopolo의 **2026년 2월** 글(02:43~02:48)은 시간상 정합한다.

## 스킬 작성자에게 온 하네스 엔지니어링 — "Prompting is a spell, harnessing is magic" (2026-09-28 · [[tech-bridge-skill-engineering-dark-arts]])

[[paul-bakaus]]([[impeccable|Impeccable]])의 워크숍 테제: *"prompting is sort of like the starter level, but harness engineering is where you should end up"*(06:23~06:28). 이 페이지의 하네스 엔지니어링이 **에이전트 제작자**의 일이었다면, 이 워크숍은 **스킬 배포자**가 남의 하네스를 확장하는 일로 가져온다 — *"it is extending the harness of whoever is using that thing"*(06:46~06:50).

질문의 형태: *"what capabilities of that harness that you can exploit to make the best user experience for your use case"*(34:52~34:57). 쓰인 하네스 기능 — 서브에이전트(블라인드 평가), 스크립트 stdout([[scripts-that-talk-back]]), 편집 훅([[hook-enforced-workflow]]), 백그라운드 작업·인앱 브라우저(라이브 모드), 스킬 디렉터리 환경 변수(기억). 그리고 하네스마다 이 기능들이 다르므로 **하네스별 빌드**가 필요하다 → [[cross-harness-skill-compilation]].

⚠️ 화자는 한계도 말한다 — Impeccable은 *"definitely outgrowing the skill platform"*, 라이브 모드는 *"first party harness integration"* 이 낫겠다(58:44~59:13). 스킬로 하네스를 확장하는 데는 **천장**이 있다.

## "RLHF → 하네스 → 루프" — 다음 층을 부르는 이름 (2026-09-30 · [[tech-bridge-introspection-loop-is-the-product]])

[[roland-gavrilescu|Roland Gavrilescu]]의 한 줄 계보: *"We've started with everything goes down to RLHF for models … We then quickly moved to harnesses and how the model is a commodity and it's all about the harness. And now we're talking about loops and how you should build these loops and not touch code anymore."*(01:10~01:28). 이 페이지의 *context → harness* 진화에 **루프**를 한 단계 더 얹는다. 그의 구도에서 하네스는 루프가 남긴 것을 담는 **[[agent-recipes|레시피]] 안의 버전 관리 대상**(모델별 *"profiles of the harness"* 08:36~08:38)이 된다. ⚠️ *"not touch code anymore"* 는 화자의 요약, 근거 없음. → [[loop-is-the-product]]

## 하네스 = 실험 단위 — YAML 변형을 병렬로 (2026-09-30 · [[tech-bridge-wandb-aria-self-improving-agent]])

[[weights-and-biases|W&B]]는 자체 하네스([[wandb-aria|ARIA]])를 만든다 — 에이전트를 어떻게 포장하느냐(도구 호출 등)에 따라 벤치마크 결과가 크게 달라진다는 관찰에서(00:48~00:59). 하네스는 *"relatively agnostic software stack for how we treat compaction and how we prepare context and how we assemble UI payloads"*(07:10~07:15)이고, 설계 원칙은 **변형을 싸게**: *"YAML define different configurations of the agent to sort of get multiple parallel uh variants and then test them all"*(07:24~07:31), *"it's just better to run more experiments than fewer (…) that's the thesis behind the agent harness itself too"*(07:39~07:44). 연구·프로덕션 하네스는 byte-wise 동일(05:27~05:33) → [[research-production-agent-parity]] · [[yaml-agent-eval-pipeline]].

> ⚠️ Contradiction: [[tools-and-context-over-harness]]([[ryan-lopopolo|Lopopolo]], 09-23)는 *하네스는 고정, 도구·컨텍스트에 투자*. W&B는 하네스를 직접 만들고 **하네스 구성 자체를 실험 변수**로 둔다. 다만 데모의 실제 개선은 시스템 프롬프트·스킬(=컨텍스트)에 들어갔다(15:57~16:00) — 층을 나누면 "하네스를 누가 소유하느냐"의 차이에 가깝다. ⚠️ 위키의 정리.

## 한 언어 생태계에서 칸을 채우기 — Rails (2026-10-09 · [[tech-bridge-rails-harness-engineering]])

[[joel-quenneville|Joël Quenneville]]은 하네스를 가장 작은 형태로 정의한다 — Anthropic API 호출을 감싼 Ruby 래퍼, *"This wrapper is not just convenience. It's a thing called an agent harness."*(03:58~04:04) — 그리고 루프를 넣는다(*"a generic version of this loop is at the heart of all the commercial harnesses"* 08:08~08:12). 위 3계층으로 옮기면 그는 Tool Harness(Claude Code)는 고르고 **AI Layer의 Hooks·Skills·Sub-agents에 Rails 도구를 꽂는다**: 스타일은 RuboCop + Stop 훅, 마이그레이션은 제너레이터 + 쓰기 차단 훅(거부 사유로 *"easy path the right thing"*), 휴리스틱은 좁은 리뷰 스킬 3종을 서브에이전트로. 결론 문장이 이 페이지의 System Evolution과 같다 — *"don't just fix the mistake. (…) try to fix the system so that the next time it doesn't make that mistake again. That's at the heart of harness engineering"*(30:35~30:48). 정리 틀은 [[feedforward-feedback-steering|Böckeler의 2×2]], 사람의 역할은 [[human-plumbing]]에서 빠져나오는 것.

> ⚠️ **Contradiction: 실수의 목적지.** 위 §3의 예시 *"컨벤션 위반 ➡️ `agents.md`에 규칙 추가"* 를 Quenneville은 *"prompt and pray"* 라 부른다 — *"agents.mmd[=AGENTS.md] is not the place for your style guide"*(08:59~09:03), AGENTS.md는 *"a very thin almost routing layer"*(21:39~21:43). 10-02 Martinelli(*규칙 파일은 작게*)에 이은 **세 번째 소스**가 같은 쪽이다. 세 소스 모두 *"모든 실수를 하네스 개선으로"* 에 동의하고, 갈리는 것은 **기록 위치**(AGENTS.md 본문 vs 결정론적 도구·훅·참조 스킬)다.

## "We are the providers of the harness" — 하네스가 사내 플랫폼 제품이 될 때 (2026-10-09 · [[tech-bridge-uber-debug-assist]])

[[uber|Uber]]의 [[debug-assist|Debug Assist]] 팀은 자기를 에이전트 제작자가 아니라 **하네스 제공자**로 정의한다 — *"Because we are not the owners of domain, we are the providers of the harness."*(27:46~27:50) 골격(LangGraph, 결정론+LLM 노드)·실행 환경·의존성은 플랫폼이, 스킬·서브에이전트는 도메인 팀이(15:52~16:23). 에이전트 약 8개·모노레포 5개가 한 코드베이스를 공유한다. ⚠️ `en`·ko 자막은 이 문장들의 *harness* 를 framework/structure/infrastructure로 옮겼다. → [[harness-as-platform]] · [[deterministic-agent-pipeline]]

## 하네스 엔지니어링 = 팩토리의 루프를 짓는 일 — "loop engineering" (2026-10-11 · [[tech-bridge-tessl-harness-engineering-factory]])

[[tessl|Tessl]]의 [[dru-knox|Dru Knox]]는 이 페이지의 정의(LLM을 감싼 wrapper)를 **조직 단위**로 옮긴다 — *"I mentioned the software factory is building your product. You are building the loops that automate and improve the quality of your factory."*(06:24~06:35) 그리고 이름이 또 움직이고 있다고 증언한다: *"It's also started to be called loop engineering over the last couple weeks."*(06:09~06:13) — 위 Gavrilescu의 *RLHF → 하네스 → 루프* 와 같은 방향.

작업 대상은 세 루프([[inner-outer-meta-loops]])와 세 레이어(화자 coinage, *"aren't by any means standard terms"* 11:10~11:14):

| 레이어 | 내용 (en-orig) | 이 페이지의 칸 |
|---|---|---|
| ① **control plane** | 이슈 → 샌드박스 headless 에이전트 → PR → 엔지니어 코멘트, *"now all of your touch points with the agent are legible"*(11:40~12:03) · 이슈 추적, PR 리뷰, *"a skills registry or a shared GitHub repo"*(12:29~12:38) | Skills 배포 · 관찰 가능성 |
| ② ***"agent it"*** (챕터명 "에이전트 레디 인프라") | CLI·API, 내부 서비스 접근(거버넌스), 프로덕션 로그(컴플라이언스), 실행 환경, company brain — *"I promise it's worse than you think"*(13:10~13:12) | Tool Harness 바깥의 환경 → [[agent-readiness]] |
| ③ **improvement loops** | repo 스윕, 플레이북, 반복 작업 자동화, 출력 품질 점검 → 스킬 갱신 — *"this is where you'll end up spending most of your time"*(14:11~14:14) | §3 System Evolution의 상시화 |

**왜 어려운가**(화자: *"human psychology"* 08:56~09:04): ① 지식이 매주 바뀐다 — 모범 사례가 다음 주 낡고 결국 *"antiatterns[=anti-patterns]"*(09:23~09:31) — 위 [[tools-and-context-over-harness|harness pruning]] 논의와 같은 관찰 ② ⭐ *"harness engineering is fundamentally unplanned work"* — 출시와 경쟁해 *"no one ever does it"*(09:56~10:30) ③ 신호가 로컬 로그·머릿속에 숨는다(10:42~10:50).

**실수의 목적지**: *"Let's update a skill on (…) the playbook you have for adding features to the CLI"*(14:56~15:05) — 위 Contradiction("실수의 목적지")에서 **스킬·플레이북 쪽**에 서는 네 번째 소스(Quenneville · Martinelli · Rails 편에 이어).

> ⚠️ 당사자 진술 — 화자는 이 루프·레이어를 돕는 제품을 판다(발표 후반 4분). 화자 스스로 *"You could go do them all yourself"*(15:17~15:19)라고 기법과 제품을 분리한다. 측정 근거 없음.

> ⚠️ **정의의 범위.** 이 페이지 first-seen(Cole Medin)의 하네스는 **단일 에이전트 세션의 래퍼**(AI Layer 6 구성요소)였다. Knox의 하네스 엔지니어링은 **팩토리 전체의 루프**로, 사실상 [[factory-engineering]](Lloyd)과 같은 일을 가리킨다. 위키는 두 용법을 병기한다.

> ⚠️ Contradiction: 모델 공급자 쪽의 반대 신호 (2026-10-11 · [[tech-bridge-brockman-start-building-before-ready]]). [[greg-brockman|Brockman]]은 *"some activities that are kind of working around limitations in the model. The second one is pretty hard to be durable."*(13:44~13:53)라고 하며, 그 예로 *"We take the model, we add some prompts, we have some very handcrafted whatever"*(13:53~14:02)를 든다. 이 페이지는 하네스를 지속되는 자산으로 다뤄 왔다. *"handcrafted"* 가 하네스 전부인지 모델 결함을 땜질하는 부분만인지 발화되지 않으므로 판정하지 않는다 → [[model-scaling-durability]]

## "같은 것"이라는 용례 (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]은 *"context engineering is also known as harness engineering. Like I feel like it's kind of the same thing."*(27:26~27:33)라고 한다. 이 페이지의 정의(context engineering을 포함하는 더 큰 우산)와 넓이가 다르다. 강의 전체로 보면 그가 "harness"라고 부르는 것은 서버 구조·큐·도구·메모리까지 포함한다(→ [[always-on-agent-architecture]]). "같은 것"은 컨텍스트를 아끼는 기법 절에서만 쓰인 말로 읽는다.

## 2026-12-22 — 빈 반복문에서 짓는 하네스: 모델은 대답만 한다 ([[tech-bridge-tejas-kumar-harness-before-bigger-model]])

[[tejas-kumar|Tejas Kumar]]([[ibm|IBM]])의 [[ai-engineer|AI Engineer]] 워크숍. 한국어 해설(내레이션 전달, 워크숍 원음의 글자는 캡션에 0 — 발췌 자리 여덟 곳 약 1분 45초, 영상의 21%가 무캡션).

- 출발점: *"차이는 모델 바깥에 있습니다. 모델은 대답만 하고 나머지는 전부 하네스가 합니다."*(00:16~00:21)
- 부품을 붙이는 순서 — 빈 반복문 → 도구 하나와 안쪽 반복문 → 도구 목록 → 가드레일(예산 · 관문) → 캐시 · 결과 자르기 · 9만 토큰 압축 → 단계 나누기. 다 붙인 뒤의 정리: *"모델이 부탁하고 코드가 답하는 도구, 매번 무엇을 보여 주고 얼마를 낼지 정하는 컨텍스트, 그리고 언제 멈추고 누가 정하는 가드레일."*(07:59~08:07)
- 갈아 끼우기 시험: 모델을 IBM의 작은 모델 Granite로 바꿔 와이파이 없이 노트북에서 돌리고, 도구를 브라우저로 바꿔 행사 발표 공모를 찾게 했다 — *"캐시도, 예산도, 단계도 그대로였습니다. 바뀐 건 도구 목록과 규칙뿐이었죠."*(06:42~06:45)
- 교훈 네 줄 중 셋이 하네스 쪽이다: *"더 큰 모델을 사기 전에 사슬을 줄여라."*(07:23~07:25) *"값이 뛰기 전에 압축해라."*(07:27) *"되돌릴 수 없는 행동 앞에는 관문을 둬라."*(07:30~07:32) → [[chain-length-reliability]](신규)

이 페이지의 *하네스 = 모델 바깥의 전부* 라는 정의를 처음부터 손으로 지어 보이는 입문형 사례다. ⚠️ 해설 전달이고, 원본 워크숍(`hUCn9ZnXujQ`)과 원문 글은 위키 미열람이다.

## 2026-12-07 — 마구의 비유와 *사람이 하네스에 적어 넣는 규칙* (Yacine Mahdid · [[tech-bridge-yacine-mahdid-agent-shapes-long-horizon-harness]])

한국어 해설(내레이션 전달, 원음은 끝머리 발췌 한 곳만 캡션에 있다 — 무캡션 일곱 곳 약 2분 4초 — 영상의 19%).

- 정의: *"모델이 무엇을 보고 어떤 도구를 쓰고 결과를 어디에 다시 넣을지 이걸 정하는 바깥 틀이 하네스예요."*(00:39~00:44) 비유는 말의 마구 — *"말이 아무리 빨라도 마구가 있어야 수레를 끌고 원하는 곳으로 갑니다."*(00:34~00:36)
- 긴 일에서 무너지는 세 곳: 맥락이 길어짐(*"80만 토큰을 넘기면 모델이 놓치는 게 두 배에서 서른 배까지 늘어납니다."*(00:53~00:57)) · 너무 오래 걸림 · *"셋째, 하네스가 배우지 않습니다."*(01:06)
- 현장에서 버틴 방식: *"긴 일은 작은 고정 단계로 쪼갭니다. 단계마다 새 에이전트가 디스크에서 상태를 읽어요."*(08:53~09:00) *"포기는 열린 질문을 없애서 막습니다."*(09:01) *"규칙은 전문가가 하네스 안에 직접 적어 둡니다."*(09:07~09:09)
- 맺음: *"모델은 계속 좋아집니다. 하지만 내 일의 규칙은 그 일을 아는 사람이 하네스에 적어 넣어야 합니다."*(10:50~10:55) — 하네스가 모델 발전과 함께 줄어든다는 입장([[harness-pruning]])과 다른 쪽이다. 이 편에서 하네스는 **일의 규칙을 담는 그릇** 이다.

## 2026-12-24 — 말과 안장: 하네스는 모델과 만나는 방법 ([[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]의 정의: *"the harness is just the way that you interface with it."*(03:55~03:57) 비중은 *"like 80% model, at least."*(05:24)
- [[katelyn-lesse|Katelyn Lesse]]는 압축과 기억 같은 문제를 풀어 모델을 *"unhobble"*(06:07) 하는 분야로 설명한다.
- 모델이 좋아져도 남는 부분의 예는 컴퓨터 사용이다. 지시는 모델이 내고 클릭은 하네스가 한다(내레이션). ⚠️ 80%는 체감이고 재는 방법은 없다.

## 2026-12-27 — 같은 모델, 12.8%와 39% ([[tech-bridge-google-cloud-five-developer-predictions-2027]])

한국어 해설(내레이션 + Google Cloud Tech 영상의 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 원본 영상은 열지 않았다.

- [[gemini-4|Gemini 4]] Neon을 최소한의 래퍼에 넣으면 12.8%, [[antigravity|Antigravity]]에서 돌리면 *"the score triples to 39% on the same bench."*(04:53~04:58)
- 차이로 드는 것은 맥락, 도구, 검증을 되풀이하는 촘촘함이다(내레이션). 큰 하네스가 답은 아니다: *"Often, it's the simpler one that just gives the agent the right context and a way to check its work."*(05:39~05:45)
- 위 12-24 절의 *최소 80%는 모델* 과 긴장이 있다. 여기서는 모델을 고정하고 하네스만 바꿔 점수가 세 배가 됐다. 한쪽은 체감이고 한쪽은 최소 래퍼를 바닥으로 잡은 자사 측정이라 바로 견줄 수는 없다.
- ⚠️ 벤치마크 이름은 자막에서 판독되지 않고, 비용과 시도 횟수도 없다.
