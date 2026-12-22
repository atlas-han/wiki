---
title: Agent Skills
type: concept
category: pattern
tags: [skills, harness, governance, mcp, workflow]
related: [harness-engineering, spec-driven-development, frontier-engineering, agent-org-adoption, model-context-protocol, self-harness, prompt-injection, generator-evaluator-pattern, claude-code, agent-knowledge-sourcing, retrieval-augmented-generation, agent-memory, adjective-verb-steering, impeccable, no-one-shot-design, google-skills, harness-as-platform, mcp-skill-distribution, run-trace-skill-distillation, product-polish-patterns, three-level-agent-review, connector-skill-plugin-layers, bare-model-baseline]
first-seen: tech-bridge-ai-native-skills
sources: [tech-bridge-ai-native-skills, tech-bridge-flutter-ai-workflow, tech-bridge-six-agent-skills, tech-bridge-agent-knowledge-four-ways, tech-bridge-cursor-legacy-refactoring, tech-bridge-company-brain-security, tech-bridge-agent-to-agent-as-search, tech-bridge-impeccable-design-steering, tech-bridge-lauren-tan-trusting-agents, tech-bridge-graft-code-knowledge-graph, tech-bridge-vercel-eve-filesystem-agent, tech-bridge-bm25-agentic-search, tech-bridge-lopopolo-agent-harness, tech-bridge-sdd-full-course, tech-bridge-skill-engineering-dark-arts, tech-bridge-anthropic-dreaming-memory, tech-bridge-sdd-enterprise-lessons, tech-bridge-pocock-pr-bottleneck, tech-bridge-uber-debug-assist, tech-bridge-composio-dashboard-is-dead, tech-bridge-tessl-harness-engineering-factory, tech-bridge-runlayer-self-improving-skills-mcp, tech-bridge-sentry-stop-prompting-codify-linters, tech-bridge-five-concepts-coding-with-ai-agents, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-railway-polished-internal-tools, tech-bridge-three-level-agent-review, tech-bridge-anthropic-fold-subagents-into-skills, tech-bridge-nick-saraev-shortest-claude-code-course, tech-bridge-matt-pocock-home-repo-pattern, tech-bridge-chase-ai-mcp-2-0-biggest-upgrade, tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to, tech-bridge-lauren-tan-restate-in-own-words-skills, tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-owain-lewis-deleted-all-claude-code-skills]
created: 2026-08-31
updated: 2026-12-22
---

# Agent Skills

조직 know-how를 에이전트가 실행 가능한 단위로 묶은 것. [[imad-touil|Imad Touil]]([[tech-bridge-ai-native-skills]])이 hooks / [[model-context-protocol|MCP]] / sub-agents와 구분해 first-class로 둔다. [[harness-engineering]] AI Layer의 "Skills & MCP" 칸을 **조직·거버넌스 면**으로 확장한 페이지.

> AI-native organizations run on skills — and ungoverned skills become a new class of technical debt.

## 스택에서의 자리

| 루프 | 역할 |
|---|---|
| **Inner harness** | coding agent: context · tools/MCP · memory · **skills loader** |
| **Outer workflows** | skills · sub-agents · MCP · hooks — Touil은 워크플로를 "harness blueprints"라고 부름 |

Hooks는 이벤트 트리거, MCP는 대개 **제공 도구를 소비**, sub-agent는 컨텍스트 위임. **구조화된 가치가 모이는 곳은 skills.**

## 설계 원칙 (마이크로서비스 유추)

Reusable · discoverable · portable across harnesses(Claude Code 스킬이 Cursor에서도) · specialized(모놀리스 금지) · composable · deterministic · cost efficient.

비용 축은 **progressive disclosure**: 맞는 스킬을 맞는 양·타이밍에 넣어 토큰을 줄인다.

## 거버넌스

거버넌스 없으면 부채: 중복, 품질(최신 모델 대비 미검증), 발견 불가, 오너 없음, 조합 충돌, [[prompt-injection]]/스킬 내 스크립트, ACL 부재.

처방: 개인 → 팀 → 중앙 플랫폼(catalog+metadata, MCP/CLI, 의존성, 버전, eval, ACL) + 도메인 오너. 다음 단계는 registry/IDP, static eval, auto-evolve — 가드레일 없이 돌리면 부채를 증폭([[self-harness]]와 맞닿되 조직 전제가 다름).

15팀×6개월은 **시뮬레이션**. 현장 A/B가 아님.

## 위키 자매

- [[frontier-engineering]]: 개인 steering/skills 습관. 여기는 그 파일을 **전사 카탈로그**로 올리는 면.
- [[spec-driven-development]]: spec–plan–task는 product increment 한 칸. 스킬 거버넌스는 그 앞뒤 SDLC까지.
- [[agent-org-adoption]]: 도구가 같아도 방식·가시성이 가른다.

## 실무자 관점: 언제 쓰고, 어떻게 만들고, 무엇을 경계하나 (2026-09-02)

[[ivanna-kacevica|Ivanna Kaceviča]]([[tech-bridge-flutter-ai-workflow]])가 같은 개념을 **한 개발자의 프로젝트** 수준에서 말한다. Touil의 카탈로그가 *조직*의 progressive disclosure라면 이쪽은 *파일 하나*의 progressive disclosure다.

### 세 층위 — 읽히는 시점으로 구분

| 층위 | 형태 | 읽는 시점 |
|---|---|---|
| Prompt | 메시지 | 그때그때 |
| Rules | 프로젝트 지식 마크다운 하나 | **항상** |
| Skills | 마크다운 + 스크립트·에셋·레퍼런스 | 에이전트가 **필요하다고 판단할 때만** |

> 프로젝트 규칙에 입력한 모든 규칙을 읽는 대신, 이 특정 작업과 관련된 스킬만 불러오면 됩니다.

### 스킬을 쓸 두 가지 신호

1. **반복** — *"스킬을 쓰기 시작해야 한다는 주요 지표는 반복입니다."*
2. **한 번만 하지만 자동화하고 싶은 워크플로** — 모바일 광고 설치처럼 앱당 한 번인 큰 작업. 남의 스킬을 가져와 **쓰고 지운다.**

두 번째는 위의 마이크로서비스 유추(재사용·조합)가 놓친 용례다. 일회성 스킬은 재사용이 아니라 **절차의 임대**이고, 그래서 곧장 공급망 문제가 된다 — 아래 보안 절.

### description이 트리거다

> 스킬 설명에 "앱에 새 기능을 추가할 때 사용"이라고 명시하는 것이 매우 중요합니다. 그러면 에이전트가 새 기능 추가를 요청받을 때마다 "아, 이 내용을 모두 읽어야겠군 (…)"라고 인식하게 됩니다.

"discoverable" 원칙의 파일 수준 구현. 발견 조건이 설명에 적혀 있지 않으면 progressive disclosure는 작동하지 않는다.

### 만드는 법: 관리자, 카피라이터 아님

> 거의 모든 툴에는 스킬 생성기 명령이 있고 (…) 하지만 작성된 내용을 확인하고 수정하는 것은 중요합니다. (…) 단순히 자동화에만 의존하지 말고, 어느 정도 통제권을 가지는 것이 중요합니다.

추천 1순위 스킬이 **스킬을 만드는 스킬**(skill creator)이다 — `SKILL.md`만 쓰고 끝내기 쉬운데 스크립트·에셋·레퍼런스까지 생성해 준다는 이유. Touil의 "auto-evolving skills에 가드레일 전제"를 개인 수준에서 *사람이 읽고 고친다*로 대신한다.

### 보안: MD 파일은 무해하지 않다

> 우리가 스킬이라고 생각하는 것은 그저 무해한 MD 파일일 뿐이라고 여기기 때문입니다. 무슨 문제가 생길 수 있을까요? (…) MD 파일은 사실 그렇게 무해한 파일이 아닙니다.

위 거버넌스 표의 "Security" 한 줄이 실무자 입에서 구체화됐다 — 인터넷에서 받은 스킬이 *"에이전트에게 당신의 키를 훔치도록"* 지시할 수 있고, *"겉보기에는 멀쩡해 보여도 숨겨진 Unicode 지시사항"*이 있을 수 있다. 처방: **공식 출처**(Google의 Flutter·Dart 스킬, 패키지 maintainer 스킬) 우선, 아니면 **내용을 읽을 것**, 첫 검색 결과를 받지 말 것. → [[prompt-injection]]의 스킬 파일 벡터.

### 유지보수는 저장소 하나만큼

Flutter 팀 진행자: 공식 스킬의 *"유지 관리해야 할 양이 거의 새로운 저장소를 만드는 것과 맞먹을 정도"*. 발표자는 커뮤니티 목록을 **최소 2주에 한 번** 점검한다. 거버넌스 표의 "Quality — 최신 모델 대비 미검증" 부채가 실제로 어떤 노동인지에 대한 유일한 현장 수치.

### 추천 스킬 5개와 그 자리

| 스킬 | 이 위키에서의 자리 |
|---|---|
| Skill Creator | 위 "만드는 법" |
| Code Review + PR triage **교차 확인** | [[generator-evaluator-pattern]] — 두 evaluator가 서로의 보고서를 본다 |
| 새 기능 스캐폴딩 | 반복 신호의 전형. description=트리거 |
| [[flutter|Flutter]] Row/Column 레이아웃 | 학습 데이터가 적은 도메인의 지식 주입 — [[sutton-bitter-lesson]] 반례 |
| 스크린샷 시각 QA | [[verifiable-goals]]의 UI verifier를 **에이전트가 보게** 함 |

리뷰 스킬의 남은 한계가 정확하다 — *"코드가 좋은지는 평가할 수 있지만 그 코드가 필요한지는 항상 판단할 수 없다."* [[signal-layer]]의 채점기 경계선이 코드 리뷰 안에도 있다.

> ⚠️ 효과 진술은 모두 일화("1년 넘게 잘 됐다")이고 측정치가 없다.

## 스킬이 담는 지식의 범위가 넓어진다 (2026-09-05 · [[tech-bridge-six-agent-skills]])

지금까지 이 페이지의 소스들([[tech-bridge-ai-native-skills]]·[[tech-bridge-flutter-ai-workflow]])은 전부 **기술 지식**을 스킬에 담았다 — 프레임워크 사용법, 라이브러리 버전, 코딩 규약. [[ai-labs]]의 6종 카탈로그는 그 범위를 두 방향으로 넓힌다.

### ① 스킬이 자기를 고친다

`task-observer`는 작업 중 실패를 관찰해 스킬 개선안을 로그에 쌓되 **반영은 사람이 결정한다.** → [[skill-self-improvement]]

> **가장 큰 문제는 스킬을 만드는 것 자체가 아닙니다. 최신 상태로 유지하는 것입니다.**

### ② 제품·시장 지식이 스킬에 들어간다

[[corey-haines]]의 마케팅 스킬 48종 중 **온보딩 · 페이월 · churn** 3종이 앱에 직접 박힌다. 왜 스킬이어야 하는지에 대한 논거가 명확하다.

> 이런 패턴은 다른 앱에서도 많이 보셨을 겁니다. 하지만 **에이전트에게 페이월 추가를 요청하면, 일반적으로 이런 선택을 하지 않습니다. 그 원칙이 내재되어 있지 않기 때문입니다.**

에이전트는 *동작하는* 페이월은 만들지만 *전환되는* 페이월은 만들지 않는다. 스킬이 메우는 것이 API 지식이 아니라 **도메인 판단**인 사례다.

[[sahil-lavingia]]의 미니멀리스트 엔트러프러너 10종은 한 걸음 더 나가 **착수 자체를 막는다** — 코드를 쓰기 전에 *"이름을 밝힐 수 있는 실제 인물 10명"* 과 *"최소 3명의 유료 의사"* 를 요구한다.

### 스킬 컬렉션이라는 유통 형태

이 소스가 소개하는 6종 중 셋이 **모음집**이다(마케팅 48종 · 미니멀리스트 10종 · OpenCLI 스킬 세트). [[tech-bridge-ai-native-skills]]의 **registry** 논의가 조직 내부 배포였다면, 여기서는 **공개 GitHub repo가 사실상의 레지스트리** 역할을 한다. ⚠️ 그만큼 [[prompt-injection]]과 [[tech-bridge-flutter-ai-workflow]]가 경고한 *"MD 파일은 무해하지 않다"* 가 그대로 적용된다 — 소스는 이 위험을 다루지 않는다.

### 설치 스코프

`task-observer`는 **프로젝트별 설치를 권장**한다 — *"각 프로젝트의 교훈이 분리되어 관리하기가 더 쉬워집니다."* 반대로 [[llm-coding-guidelines|Karpathy 4원칙]]은 스킬로 설치하지 않고 **상위 폴더 `CLAUDE.md`** 로 상속시킨다. 같은 소스 안에서 **스킬로 둘 것과 규칙으로 둘 것이 갈린다**는 점이 실무적으로 유용하다 — 프로젝트마다 다른 것은 스킬, 전부에 걸리는 것은 계층적 `CLAUDE.md`.


## 스킬이 멈추는 자리 (2026-09-08 · [[tech-bridge-agent-knowledge-four-ways]])

이 페이지는 스킬을 **조직 지식·거버넌스** 축으로 키워 왔다([[tech-bridge-ai-native-skills]]의 registry, [[tech-bridge-six-agent-skills]]의 도메인 판단). [[tech-bridge-agent-knowledge-four-ways]]는 반대로 **스킬의 경계**를 긋는다 — 스킬이 무엇을 주고, **어디서 멈추는지**.

정의부터 두 항으로 나눈다.

> 에이전트 스킬은 특정 작업을 수행하기 위해 에이전트에게 전달할 수 있는 **일련의 지침**입니다. (…) 그것은 **따라야 할 단계와 같은 절차**를 나열하고, **언제 그 단계를 따라야 하는지에 대한 판단**을 포함할 수도 있습니다.

**절차 + 판단.** 그리고 판단의 예가 구체적이다 — *"에이전트가 자체적으로 탐색하는 것을 멈추고 (…) 실제 담당자에게 에스컬레이션해야 할 때"*. 이 위키가 [[verifiable-goals]]·[[skill-self-improvement]]에서 다룬 판단이 *산출물이 됐는가*였다면, 여기서는 **언제 손을 떼는가**다.

그리고 곧바로 경계를 긋는다.

> 그러니까 스킬은 에이전트에게 명확한 절차를 제공하고, 그 절차를 어떻게 실행할지에 대한 약간의 판단력도 부여합니다. **하지만 이야기는 거기서 끝납니다.** 해당 스킬은 에이전트에게 오류율을 확인하라고 지시할 수 있지만, **에이전트가 실제로 대시보드에 접속하여 오류율을 확인할 수 있는 것은 아닙니다.**

**이 문장이 [[model-context-protocol|MCP]]와의 분업을 한 줄로 준다** — 스킬은 *무엇을 할지* 알고, MCP는 *그것을 할 수 있게* 한다. 두 페이지는 지금까지 서로를 `related`로만 걸고 있었고 왜 함께 있어야 하는지는 어느 소스도 말하지 않았다. → [[agent-knowledge-sourcing]]

같은 소스가 스킬을 [[retrieval-augmented-generation|RAG]]·[[agent-memory|메모리]]와도 가른다 — **따라야 할 절차·반복 가능한 일**이면 스킬이고, 적어둔 지식이면 RAG, 겪은 지식이면 메모리다. 스킬을 *지식 조달 수단 중 하나*로 상대화한 첫 소스다.

> ⚠️ progressive disclosure(*"작업에 실제로 필요할 때만 해당 스킬을 활용"*)를 이미 확립된 것으로 전제하고 설명한다. 발표자·촬영 시점은 미상이다.

## 플러그인이 스킬의 유통 경로가 된다 (2026-09-08)

[[tech-bridge-cursor-legacy-refactoring]]이 이 페이지에 **배포 채널**이라는 축을 더한다. 지금까지 이 위키가 본 스킬은 대개 *개인이나 팀이 자기 저장소에 쓰는 것* 이었다.

> **Atlassian 플러그인에는 MCP도 있지만 Atlassian 팀이 퍼블리시한 스킬들도 있습니다.** 플러그인을 쓰면 **MCP만이 아니라 그들의 스킬도 함께 얻습니다.**

즉 **도구 제공자가 자기 도구를 쓰는 법을 스킬로 함께 배포한다.** Figma도 같다. → [[model-context-protocol]]과의 분업이 *한 패키지 안에서* 이루어지는 첫 사례다.

**세 층위의 스킬**이 한 소스에 나온다:

| 출처 | 예 |
|---|---|
| **제품 내장** | `/canvas` — *"내장 스킬이라 여러분 모두 갖고 계실 겁니다"* |
| **벤더 배포** | Atlassian · Figma 플러그인에 딸려 오는 스킬 |
| **자작** | 발표자의 **`/onboard`** — 새 레포의 기술 스택·버전·백엔드/프런트엔드 위치를 파악 |

그리고 [[cursor|Cursor]]는 **사내에서 쓰는 스킬 전체를 `superpowers` 플러그인으로 오픈소스 공개**했다고 말한다. Cursor 안에 **`create skill` 기능**이 있고 발표자의 권고는 *"솔직히 직접 스킬을 만드는 것"* 이다.

> ⚠️ 스킬의 품질·충돌·버전 관리가 다뤄지지 않는다. 벤더가 배포한 스킬과 자작 스킬이 충돌할 때의 우선순위도 소스에 없다. [[imad-touil]]([[tech-bridge-ai-native-skills]])이 제기한 **스킬 거버넌스** 문제가 유통 경로가 넓어지면서 커지는데 이 소스는 언급하지 않는다.

## 공유 스킬은 누가 쓰는가 — 두 소스의 충돌 (2026-09-10)

2026-09-09 업로드 두 편이 **같은 날, 서로 모른 채** 공유 스킬 저장소에 대해 반대로 말한다.

| | [[tech-bridge-company-brain-security]] ([[tanmai-gopal]]) | [[tech-bridge-agent-to-agent-as-search]] ([[jean-denis-greze]]) |
|---|---|---|
| 진술 | *"**아무도 GitHub에 다른 사람을 위한 스킬을 쓰지 않을 겁니다.** 그건 우리에게 자연스러운 일이 아니에요. (…) 제 메모리 큐레이션도 겨우 하는데 다른 사람을 위해 적어 둘 시간은 없습니다."* | *"저장소에 공유 스킬이 있고 **누구나 더 좋게 만들 수 있죠.** (…) 다음에 누가 '쿼리가 너무 느려' 하면 프로파일링 스킬을 쓰고 **모두가 더 나은 엔지니어**가 됩니다."* |
| 조건 | (없음 — 인간 본성) | *"에이전트가 그 도구와 공유 사일로에 데이터를 넣고 빼게 하는 **궤적 인센티브**를 갖는 한"* |
| 처방 | 스킬 대신 **위키 + 에이전트 제안 + 사람 승인** → [[no-silent-write]] | 스킬을 포함한 공유 사일로 + [[sweeper-agent\|청소부 에이전트]] |

> ⚠️ Contradiction: 위키는 어느 쪽도 채택하지 않는다. 다만 둘의 차이는 **누가 쓰는가**로 좁혀진다 — Gopal의 반론은 *사람이* 남을 위해 쓰지 않는다는 것이고, Greze의 긍정은 *에이전트가* 인센티브를 갖고 쓴다는 조건부다. 둘을 합치면 *"사람은 안 쓰니 에이전트가 쓰게 하되 사람이 승인하라"* 가 되고, 그것이 정확히 Gopal의 처방이다. 이 합성은 위키의 것이며 어느 소스도 말하지 않았다.

이 페이지의 실무자 관점([[ivanna-kacevica]])이 *스킬은 반복·자동화하고 싶은 워크플로에* 라고 했던 것과 대비하면, 두 소스가 다투는 것은 스킬의 **가치**가 아니라 **조직 안의 유통**이다. → [[agent-knowledge-sourcing]]

## 어휘를 담는 스킬 — 그리고 자동화를 거부하는 스킬 (2026-09-12 · [[tech-bridge-impeccable-design-steering]])

[[paul-bakaus]]의 [[impeccable]]은 이 페이지에 **새 종류의 스킬**을 더한다. 지금까지 스킬이 담은 것은 절차([[ibm]]: 절차+판단), 프레임워크 지식([[flutter]]), 도메인 판단(페이월)이었다. Impeccable이 담는 것은 **단어의 뜻**이다 — *"bolder라고 하면 로드되는 파일"* 에 *bolder* = **그라데이션·글래스·네온이 아니라 위계·스케일·결정적 타이포** 라고 쓰여 있다.

> 두 사람이 정확히 같은 과제를 시도하는 걸 봤는데 (…) **같은 모델, 같은 하네스**를 써도 **쓰는 언어에 따라** 결과에 확연한 차이가 있습니다. 그래서 그 언어를 **스킬로, 시스템으로 압축**했습니다.

**왜 프롬프트가 아니라 스킬인가** — *"뒤에 아무것도 없는 형용사는 그냥 좀 더 나은 프롬프트일 뿐."* 단어는 모델 안에서 다의적이라 뜻을 고정해야 조향이 되고, 그 고정이 스킬이다. 그리고 *"bolder라고 하면 로드"* 는 위 실무자 절의 progressive disclosure 그대로다. → [[adjective-verb-steering]]

세 가지가 이 페이지의 기존 항목과 맞물린다:

| 항목 | Impeccable |
|---|---|
| **portable across harnesses** ([[imad-touil]]) | *"모든 하네스에서 동작 — Claude Code, GitHub Copilot, Cursor, Codex"* — 원칙의 실증 |
| **승격 게이트** ([[skill-self-improvement]]) | 확신 없는 명령(`overdrive`)을 **커뮤니티로 테스트**하고 *"정착하면"* 남긴다 — 사람 대신 커뮤니티 반응 |
| **자동화** | *"auto는 없고 앞으로도 없다"* — 자동 모드 PR을 닫는다. **스킬이 명시적으로 자동화를 거부하는 첫 사례.** 이유는 능력이 아니라 *"결정하는 것이 요점"* → [[no-one-shot-design]] |

⚠️ 효과는 슬라이드 시연과 관찰 진술뿐. 스킬의 전체 구조·명령 수·라이선스는 소스에 없다.

## 스킬은 실패 모드에서 자란다 (2026-09-12 Lauren Tan 편)

[[tech-bridge-lauren-tan-trusting-agents]]가 스킬의 **생성 경로**를 구체적으로 보여 준다 — 설계가 아니라 관찰이다.

> 저는 **[[pstack|Pstack]]을 만들려고 시작한 적이 전혀 없습니다.** 그냥 스킬 몇 개로 시작한 거죠. (…) **에이전트의 온갖 실패 모드를 정말로 관찰**하는 것에서 시작해서, **볼 때마다 "이건 스킬로 만들자"** 했습니다.

스킬의 성격에 대한 진술도 명확하다:

> 스킬은 **그냥 마크다운**이지만 **정보와 지시를 많이 인코딩**합니다. **고품질 토큰을 앞에 주면** (…) **에이전트에게서 많은 지능을 끌어낼 수 있습니다.**

트위터식 표현이 붙는다 — *"에이전트를 다른 잠재 공간(latent space)으로 끌어당긴다"*.

> ⚠️ **그러나 스킬은 소프트 강제다.** 같은 소스가 경고한다 — *"규칙과 bugbot과 스킬과 스타일 가이드만 있으면, 코드베이스가 완전히 쓰레기처럼 보이는 건 시간문제."* → [[hard-vs-soft-enforcement]]

스킬을 고칠 때마다 검증하는 절차는 [[skill-evals]]에 있다.


## 2026-09-15 — 스킬과 훅의 경계

[[tech-bridge-graft-code-knowledge-graph]]에서 [[graft]]의 `init`은 **스킬 하나와 훅 셋을 함께** 설치한다. 둘의 역할이 갈린다.

- **스킬**은 컨텍스트에 놓이는 **지시**다 — 에이전트가 무시할 수 있고, 컨텍스트가 길어지면 잊는다([[context-resets-and-compaction]]).
- **훅**은 하네스가 실행하는 **코드**다 — 화자의 표현으로 *"에이전트가 워크플로를 따르도록 **강제**한다"*.

즉 **스킬은 능력을 주고 훅은 선택지를 없앤다.** [[hard-vs-soft-enforcement]]가 정책 층에서 세운 구분이 하네스 층에서 반복된다 → [[hook-enforced-workflow]].

## 스킬의 새 원천 — 실제 질의의 증류 (2026-09-19)

[[tech-bridge-vercel-eve-filesystem-agent]]가 스킬이 **어디서 오는가**에 갈래를 하나 더한다. 지금까지 이 위키의 스킬은 사람이 쓰거나([[tech-bridge-six-agent-skills]]) 실패 관찰로 고쳐졌는데([[skill-self-improvement]]), [[vercel|Vercel]]은 **하루 수천 건의 실제 질의를 주기적으로 압축**한다.

> **가장 최근의 쿼리를 가져와서** 처리하는 **반복 작업**을 만들었습니다. 이러한 기능들을 **하나의 스킬로 압축(distill)** 하려고 합니다. 현재 저희는 … **약 100개의 스킬**을 보유하고 있습니다. (10:19~10:30)

논거는 **매 실행이 빈손에서 시작한다**는 것이다 — 스킬은 [[file-system-agent]]가 매번 다시 하는 탐색의 **결과물을 고정**한다. → [[query-to-skill-distillation]]

그리고 스킬의 **유통**에도 한 줄이 붙는다: Vercel은 `skills.sh`를 만들어 *"에이전트 스킬을 찾고 직접 실행하는 가장 인기 있는 방법"* 이라고 주장한다(⚠️ 근거 없음). [[eve-framework|Eve]]에서는 스킬이 **`skills/` 폴더라는 컨벤션**이 된다 → [[framework-defined-agent-infrastructure]].

⚠️ **승격 게이트가 없다** — 증류를 누가 검토하는지, 100개가 서로 충돌하지 않는지, 낡은 스킬이 어떻게 폐기되는지 소스가 말하지 않는다.

## 2026-09-20 — progressive disclosure가 검색 결과에 적용됐다

[[jo-bergum|Bergum]]이 [[tech-bridge-bm25-agentic-search]]에서 **스킬의 점진적 정보 공개를 검색된 문서에 그대로 옮긴다.**

> 이 작업 공간을 **파일 시스템처럼 구성하면 [스킬]에서 사용하는 것과 같은 방식으로 활용할 수 있습니다. 점진적 정보 공개(progressive disclosure) 방식을 이용할 수 있습니다.** 문서 제목과 문서의 일부 내용만 가져와서 모델에 노출할 수 있기 때문입니다. **그러면 모델은 '아, 문서를 더 읽어봐야겠군'이라고 판단할 수도 있습니다.** (13:09~13:31)

→ [[corpus-as-filesystem-workspace]]

**이 위키는 progressive disclosure를 *사람이 쓴 문서의 계층화*로만 봐 왔다** — 스킬 파일의 앞머리, [[three-tier-ai-skill-stack]]의 층, [[minimizing-reader-load]]. 여기서는 **검색 결과에 자동으로 붙는다**: 제목 + 스니펫이 1층이고, 본문이 2층이며, **무엇을 펼칠지는 모델이 정한다.**

즉 **스킬에서 나온 규율이 스킬 밖의 임의 코퍼스에 적용 가능한 패턴이었다**는 것이 이번에 드러난 것이다.

## 2026-10-02 — plan/tasks 자리를 스킬이 메운다, "we don't prompt" ([[tech-bridge-sdd-enterprise-lessons]])

[[simon-martinelli|Simon Martinelli]]의 [[ai-unified-process|AI Unified Process]]는 스펙(use case + entity model)에서 바로 코드로 가므로 그 사이의 스킬이 *"probably the most important thing of the whole process. So that means the skills must match the outcome."*(09:08~09:17) 고객 6곳의 스킬이 모두 다르다(React · Vaadin · Angular · Quarkus · 사내 프레임워크, 09:23~09:48).

- ⭐ *"in those projects we don't prompt. So we have skills for everything and we iterate on the skills."*(15:30~15:34) — 개선 대상이 프롬프트가 아니라 스킬.
- **두 층** — 스펙 작성 스킬 + 스택별 구현 스킬. 스택 조합은 회사가 만들 일(16:39~16:58).
- **배포 문제** — *"not everybody in the organization is maybe using the same agent. So we need some skill distribution"*(15:42~15:49) → [[cross-harness-skill-compilation]]
- **스킬은 작게** — 사내 프레임워크의 큰 문서는 스킬에 넣지 않고 vector search가 있는 MCP 서버로(23:44~23:56) → [[model-context-protocol]]
- **스택 수 = 스킬 유지 비용** — 한 스택이면 스킬·가드레일을 한 번만, 프런트·백엔드가 다르면 *"create this twice and also maintain that twice"*(20:15~20:20) → [[self-contained-systems]]

⚠️ 실무자 진술, 스킬 품질의 측정·eval은 말하지 않는다([[skill-evals]]의 빈자리 그대로).

## References

- [[tech-bridge-ai-native-skills]] · [[imad-touil]] · [[harness-engineering]] · [[tech-bridge-frontier-engineering]]
- [[tech-bridge-flutter-ai-workflow]] · [[ivanna-kacevica]] — 실무자 관점 (두 가지 트리거 · description 트리거 · 보안 · 5개 스킬)
- [[tech-bridge-agent-knowledge-four-ways]] · [[ibm]] — 스킬의 경계(절차+판단, 그리고 멈추는 자리) · [[agent-knowledge-sourcing]]
- [[tech-bridge-company-brain-security]] · [[tech-bridge-agent-to-agent-as-search]] — 공유 스킬의 유통에 대한 반대 진술 (2026-09-10)

## 벤더가 자사 플랫폼 지식을 스킬로 유통한다 (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

[[google-skills|Google Skills]] — Google Cloud·Firebase·Flutter·Maps 등 **100+ 스킬**, 명령 하나로 설치, **하네스 무관**(Claude Code·Codex·Antigravity). 그리고 스킬·MCP·플러그인의 경계를 **벤더가 직접 긋는다**:

> **스킬은 코딩 에이전트가 필요에 따라 불러오는, 엄선된 도메인 지식입니다.** 그러니까 **이건 단순한 MCP 서버가 아니라는 거죠. [무거운 플러그인도 아닙니다.]** (29:04~29:14)

(⚠️ ko는 뒤 문장을 *"이 플러그인은 용량이 크지 않습니다"* 로 **뒤집었다**.)

같은 에피소드의 [[ryan-lopopolo|Lopopolo]]는 스킬의 **발동 조건**을 자율성의 핵심으로 든다 — *"에이전트가 수행할 작업을 분류하고, 이를 바탕으로 필요한 컨텍스트를 동적으로 파악하는 것이 높은 자율성의 핵심 요소"*(12:58~13:30). 이 페이지의 progressive disclosure와 같은 자리다. → [[agent-loop-size]] · [[tools-and-context-over-harness]]

⚠️ **09-10에 기록한 *공유 스킬은 누가 쓰는가* 의 문제가 벤더 규모로 커졌다** — *명령 하나로 100+ 외부 스킬*(29:34~29:39)을 권하면서 **검토·버전 고정·[[prompt-injection|인젝션]] 표면**을 말하지 않는다. 품질 근거는 **GitHub 별 19,000개**뿐이다.

## 스킬이 워크플로 자체를 담는다 — SDD 강좌 (2026-09-27 · [[tech-bridge-sdd-full-course]])

[[spec-driven-development|스펙 주도 개발]] 강좌([[jetbrains|JetBrains]] 협업)는 스킬을 **자기 개발 프로세스를 자동화하는 단위**로 쓴다. 정의는 기존과 같다 — *"a package of instructions and resources providing the agent new capabilities and expertise"*, *"great for definable, repeatable workflows that require context specific to your project or organization"*(33:35~33:51).

- **재계획의 산물로서의 스킬** — 비기술 이해관계자용 **changelog 스킬**(33:53~35:09), validation 단계(README 갱신 · lint · format · 테스트)를 묶는 **validation 스킬**(34:29~34:47), 매번 같은 프롬프트를 치던 **feature-spec 스킬**(50:19~51:04). 셋 다 **에이전트의 스킬 작성 스킬(skill creator)과 대화해서** 만든다.
- **범위** — 에이전트가 changelog 스킬을 스스로 **global skills area**에 만들었다(34:57~35:04). 프로젝트 전용이냐 전사 표준이냐는 *"a style choice"*(34:24~34:26).
- ⭐ **progressive disclosure는 컨텍스트가 커질수록 믿기 어렵다** — *"their judgment isn't always perfect, especially as the context window gets larger"*(51:37~51:44). 처방: *"If you know you want a skill used, name it."*(51:48~51:51) — 파일 태깅과 같은 휴리스틱. 스킬이 **다른 스킬을 부르게** 할 수도 있다(51:23~51:27).
- **슬래시 커맨드 → 스킬** — *"many agents are moving from custom {slash} commands over to skills"*(52:05~52:10).
- **MCP → CLI + 스킬** — Context7 설치 화면이 MCP 서버와 CLI+skills 중 고르게 하고, 강좌는 후자를 고른다(53:14~53:21). *"CLI tools can take action with less setup and less context usage"*(53:56~54:02). → [[model-context-protocol]]
- **이식성** — feature-spec 스킬을 Codex의 다른 경로로 복사하자 *"It runs just fine once migrated"*(57:45~57:53). 강좌는 agent skills를 MCP · AGENTS.md · ACP와 함께 **에이전트 독립의 네 표준** 중 하나로 둔다(57:14~57:31).
- ⚠️ **플러그인** — *"plugins are not yet a cross-agent standard. Like apps or dependencies, plugins can execute code. So, make sure you trust them"*(54:31~54:42). 09-23에 표시한 **외부 스킬의 검토·버전 고정·인젝션 표면** 문제에 대한 처방은 이번에도 "신뢰하라" 한 줄이다.

## 스킬은 포장한 프롬프트가 아니라 하네스 확장이다 — Impeccable 워크숍 (2026-09-28 · [[tech-bridge-skill-engineering-dark-arts]])

[[paul-bakaus]]가 [[impeccable|Impeccable]]을 만들며 배운 **아홉 "dark arts"** 를 푼 워크숍. 09-12 절(어휘를 담는 스킬)의 같은 스킬이 **왜 스크립트 폴더로 가득한가**에 대한 답이다. 테제: *"prompting is sort of like the starter level, but harness engineering is where you should end up"*(06:23~06:28) — 스킬을 *"the same way as MCP is an extension to the coding harness"*(06:34~06:36)로 생각하라. 근거: 250줄의 공들인 산문도 *"The median is the model's gravity"*(05:58~06:09)를 못 바꾼다.

| 기법 | 이 페이지에 더하는 것 |
|---|---|
| 서로 못 보는 두 서브에이전트(LLM 디렉터 + 결정론적 린터) | 스킬이 **평가 구조**를 담는다 → [[generator-evaluator-pattern]] |
| [[anti-attractor]] — 무작위 시드 | 금지 목록 대신 **출발점을 흔드는** 스킬 |
| 내부 라우팅 | 한 SKILL.md에 다 넣으면 *"it kind of blurs them"*(20:31~20:37) → **명령별 MD 파일** 로드 + brand/product **register 전환**(21:43~22:19). progressive disclosure를 스킬 **안에서** 한 번 더 |
| 기억 | 스킬은 *"by default don't have long-term memory"*(22:41~22:43) → 저장소의 `.impeccable` 폴더에 비평을 남기고 다음 세션이 읽는다, 사용자의 반대를 **선호로 기록**(23:07~24:12). *"compound engineering"*(24:15) → [[agent-memory]] |
| [[scripts-that-talk-back]] | 산문 규칙보다 **스크립트 stdout 지시**를 잘 따른다 — 대가는 프롬프트 캐싱 |
| 동봉 훅 | 하네스가 **명시하지 않으면 스킬 호출을 잊는다**(30:00~30:06) → [[hook-enforced-workflow]] |
| 라이브 모드 | 인앱 브라우저·폴러로 **하네스 기능끼리 연결**(36:53~36:58) — MCP 없이 |
| [[cross-harness-skill-compilation]] | 형식은 이식돼도 **동작은 컴파일해야** 한다 — 하네스·모델별 빌드, 가장 약한 모델 기준, *"if the gate can be skipped it will be"*(48:19~48:23) |

⭐ **09-10 절(공유 스킬은 누가 쓰는가)에 배포자 자신의 세 번째 입장**: *"most skills should probably be written by the individual users"*, 배포한다면 *"need to invest more time than they currently do"*(59:25~59:36) — 작성자가 안 쓴 모델에서 동작하지 않는 스킬이 많다(59:41~59:49), *"I would rather see less skills in the ecosystem that are really battle tested and proven"*(59:57~1:00:04). 그리고 **스킬 배포 표준이 없다**(1:03:46~1:03:47) — 벤더 마켓플레이스는 업데이트가 잘 안 되고(1:02:38~1:02:50) npx skills는 하네스별 디렉터리를 존중하지 않는다(46:27~46:44).

⚠️ 당사자 진술. 수치 없음, 검증 도구(eval 하네스)는 비공개. Impeccable 자신은 *"definitely outgrowing the skill platform"*(58:44~58:48) — 스킬 형식의 **한계**를 제작자가 말한 첫 소스다.

## 2026-10-01 — 스킬의 병목은 "누가 스킬을 정하나" ([[tech-bridge-anthropic-dreaming-memory]])

[[anthropic|Anthropic]] 응용 AI 팀의 [[lamis-mukta|Lamis Mukta]]는 스킬을 컨텍스트 엔지니어링 1년의 세 번째 정거장으로 놓는다. 잘하는 곳: *"processes where you have like a procedural workflow"*(05:48~05:50). progressive disclosure는 **책장 비유** — 누가 프랑스어로 말을 걸면 프랑스어 사전을 꺼내 읽으면 되지, 7년치 프랑스어 수업을 미리 머리에 넣어 둘 필요가 없다(06:18~06:48). 병목: *"it's still kind of driven by humans and agents together (…) you're still being quite opinionated about like what things need skills"*(06:57~07:07) — 그래서 다음 단계가 **에이전트가 자율로 쓰는 파일 시스템 메모리**와 세션 밖의 [[agent-dreaming|dreaming]]이다. [[skill-self-improvement]]·[[query-to-skill-distillation]]이 *스킬 생성의 자동화*로 같은 병목을 푸는 것과 달리, 이 발표는 **스킬이 아니라 메모리 쪽으로** 우회한다. ⚠️ ko는 *progressive disclosure* 를 **"점진적 확산"**(07:48), *bottleneck* 을 **"목 … 병"**(06:53~06:56)으로 옮겼다.

## 2026-10-09 — 스킬을 어느 에이전트에 줄 것인가 ([[tech-bridge-pocock-pr-bottleneck]])

[[matt-pocock|Matt Pocock]]의 스킬 저장소(AIhero.dev/skills, *"I'll be shipping version 1.3 this week"* 22:19~22:21)는 **PR 생애주기를 스킬로 나눈다** — 코드베이스 설계(deep module 기회를 HTML로) · 코드 리뷰(diff + coding standards, 서브에이전트) · PR(merge danger · 다이어그램, *"in progress"*) · retro(리뷰에서 검사·표준 갱신 제안). 새 지점은 **배치**: 코딩 표준은 전역(AGENTS.md)에 두면 구현 에이전트의 창에서 *"drown out"* 되니(14:07~14:11) **리뷰 서브에이전트만 읽는 파일**에 둔다. progressive disclosure를 *언제 읽느냐* 가 아니라 *누가 읽느냐* 로 적용한 것. Dex의 *show me* 스킬(*"the human layer skills repo"* 18:53~18:58)을 빌려 온다고 밝히는 것도 [[agent-skills]]의 공유·유통 사례. ⚠️ 측정 없음, 화자 자신의 제품.

## 2026-10-09 — 골격은 고정, 스킬은 런타임에: 프로덕션 에이전트에서의 스킬 ([[tech-bridge-uber-debug-assist]])

[[uber|Uber]] [[debug-assist|Debug Assist]]는 스킬을 **에이전트 골격과 분리된 비즈니스 로직**으로 다룬다. *"this is the basic skeleton of the agent. It never changes. What changes is the skills and plugins."*(14:56~15:04) LLM 노드마다 자기 스킬(*"How to create a good PR at Uber"*, 테스트 계획 관행, 안드로이드 수정 관행)이 있고 런타임에 가져온다 — 그래서 새 에이전트는 *"a matter of crowd sourcing the skills"*(15:33~15:37). 사내 마켓플레이스는 플러그인 약 3,000개, 에이전트 타입으로 범위를 자른다(17:09~17:27). Ask AI에서 개발자가 RCA를 교정하면 *"a feedback loop to the agent which helps improve its own prompts and skills"*(18:20~18:27) — ⚠️ 자동 반영인지 사람 승격인지 미발화([[skill-self-improvement]]의 *"승격은 사람이"* 와 대조 불가). 스킬 거버넌스(누가 검토하나)는 말하지 않는다. → [[harness-as-platform]]

## 2026-10-10 — "skills is just a band-aid": 컨텍스트 비용 쪽의 반론 ([[tech-bridge-composio-dashboard-is-dead]])

[[composio|Composio]]의 [[sarah-simionescu|Sarah Simionescu]]: 에이전트는 매 대화를 0에서 시작해 어제의 실수(Slack 링크 서식)를 오늘 반복한다 — *"And we patch this with skills. But skills is just a band-aid because agents become dumber with the more context you provide. And loading more tools, more skills takes more context."*(03:49~04:00) 그리고 데모 뒤 *"I didn't have to build a workflow or write a skill to teach it how to do this."*(05:51~05:58) — 앱 사용법(호출 순서)을 스킬로 에이전트에 싣는 대신 **도구 제공자가 과제별 계획으로 돌려준다**는 처방 → [[agent-native-interface]] · [[deferred-tool-context]].

위키의 주석: 위 *"벤더가 자사 플랫폼 지식을 스킬로 유통한다"* 절과 같은 문제(앱 사용법을 누가 에이전트에게 주나)에 **다른 전달 경로**를 고른 것이다 — 스킬(상시 설명 + 본문 로드) 대 런타임 반환. ⚠️ 벤더 발언이고 *"dumber with the more context"* 의 측정은 없다([[context-rot]] 참조). ko는 *skills* 를 일반명사 **"기술"** 로 옮겨(03:49~03:51) 이 반론이 ko만으로는 보이지 않는다.

## 스킬 레지스트리 = control plane의 셋째 요소 (2026-10-11 · [[tech-bridge-tessl-harness-engineering-factory]])

[[dru-knox|Dru Knox]]([[tessl|Tessl]])는 소프트웨어 팩토리의 control plane에 *"some way to uh standardize and distribute workflows, playbooks (…) Typically, that ends up being something like a skills registry or a shared GitHub repo where you push skills that improve agent quality."*(12:24~12:38)를 넣는다. 자사 레지스트리는 *"built-in governance things like security reviews, quality reviews, controls for who can publish and update what"*(16:41~16:50)를 단다(⚠️ 당사자 진술) — [[tech-bridge-ai-native-skills]]의 registry 논의와 같은 방향. 그리고 스킬은 meta loop의 **수정 대상**이다: 에이전트 실수를 보면 *"Let's update a skill"*(14:56~15:05). 요약 루프: *"find an improvement, take a workflow, turn it into a skill, ship it to everyone"*(19:15~19:23).

## 2026-10-13 — 긴 작업일수록 초기 궤적, 그리고 MCP로 배포하는 스킬 ([[tech-bridge-runlayer-self-improving-skills-mcp]])

[[rafal-wilinski|Rafal Wilinski]]([[runlayer|Runlayer]])가 스킬이 필요한 이유를 **작업 시간**에서 찾는다: *"If an agent can reason for much longer, it also means that it can dig a really really uh deep rabbit hole. um it can spend hundreds of tool calls trying to defend a wrong thesis"*(03:41~03:54) → *"the initial trajectory matters a lot and that's why skills are so important"*(04:00~04:05). 정의는 *"a playbook that essentially agent can read um when it thinks that the knowledge is relevant"*(02:08~02:15)이고, *"valuable skills are the rituals that nobody wants rediscovered"*(04:17~04:22)라고 덧붙인다.

스킬의 세 문제로는 ① dev-centric(비개발자는 만들지도 나누지도 못함) ② playbook을 남기는 데 드는 비용 ③ 클라이언트 지원이 엇갈린다는 점을 든다. 처방은 [[mcp-skill-distribution|MCP를 배포 계층으로]](①③)와 [[run-trace-skill-distillation|트레이스 자동 증류]](②, 화자가 명시적으로 매핑하지는 않음)다.

- 09-10 "공유 스킬은 누가 쓰는가" 충돌과의 관계: 문제 ②(*"it takes time and effort and intention and energy (…) to leave something useful for posterity"* 06:34~06:42)는 Gopal과 같은 진단이다. 처방은 Greze 쪽(에이전트가 쓴다)인데, Gopal이 둔 **사람 승인 단계는 뺐다.**
- ⚠️ `npx skills` 공급망 경고 → [[prompt-injection]]

## 2026-10-14 — 스킬이 API와 어긋나지 않게: linter로 동기화 ([[tech-bridge-sentry-stop-prompting-codify-linters]])

[[sentry|Sentry]]는 디버깅 에이전트가 오래된 endpoint를 다루도록 스키마 대신 스킬로 안내한다(*"So instead we guide that through skills, which is a pretty common pattern in the agent week[=agentic] world"* 07:46~07:50). 생성한 스킬의 예제가 환각이어서 lint를 걸었다. 그 결과 *"when API changes, we actually don't have to follow up on the agent skills all the time. It's It's It's kept in sync through the through the linters."*(09:42~09:49) → [[skill-linting]]. 위 Lopopolo 절(벤더가 플랫폼 지식을 스킬로 유통)의 **유지 비용**에 대한 한 가지 답이다.

## 2026-10-17 — "매 요청마다"? 입문 해설의 정의 ([[tech-bridge-five-concepts-coding-with-ai-agents]])

[[cedric-clyburn|Cedric Clyburn]]: *"skills, which are markdown files that add reusable and contextual information about your code and project with each AI request"*(06:21~06:30). 형식(마크다운)과 목적(재사용 가능한 맥락)은 이 페이지와 같다. 그러나 *with each AI request* 를 문장 그대로 읽으면 **매 요청 주입**이고, 이 페이지의 **progressive disclosure**(필요할 때만 넣는다)와 긴장한다. 입문 해설의 단순화일 수 있다. 같은 화자가 바로 앞에서 컨텍스트 창의 *"resource limitations"*(04:05~04:11)를 강조했다는 점도 함께 적어 둔다. ⚠️ ko는 skills를 "기술"(04:19, 06:21)로 옮긴다.

## 2026-10-19 — 호스팅 스킬은 살아 있는 산출물, 그리고 스킬로 배포한 워크숍 ([[tech-bridge-claude-managed-agents-workshop-2]])

- [[managed-agents|Claude Managed Agents]]: *"these skills are live artifacts that you can update (…) any new sessions that the reference that skill will get that new information."*(22:30~22:46) 갱신은 **새 세션**에 전파된다(실행 중 세션 반영은 발화되지 않음 — 챕터 제목 "실행 중 스킬 업데이트"는 과장).
- 스킬 내용 예(SEC EDGAR): Python 패키지 사용법과 호출 신원(EDGAR identity) 규칙(14:13~14:20).
- 교재가 스킬이다: 워크숍 저장소에 Claude Code 스킬을 넣어 `workshop start`/`workshop next`로 6막을 진행한다(06:11~06:19, 07:25~07:57).

## 2026-10-19 — 의견은 스킬로, 그리고 배포 플랫폼의 스킬 ([[tech-bridge-railway-polished-internal-tools]])

[[mahmoud-abdelwahab|Mahmoud Abdelwahab]](⚠️ 이름 추정, [[railway|Railway]]): *"whenever you have opinions about something, they should be packaged as agent skills. And then this way, your agent, whenever it's building something, it will actually follow those skills pretty closely."*(10:45~10:56)

- 사내 도구에 쓴 스킬 셋: 디자인 엔지니어링 둘(UI·타이포그래피·레이아웃·오류 메시지 / 애니메이션, ⚠️ 이름 미발화)과 *"the Railway agent skills, of course"*(11:18~11:21).
- 벤더 스킬: *"for the agent to effectively work with Railway and be able to deploy everything, we just give it the AI agent skills and it was just able to do it."*(11:32~11:42) 2026-09-23 절(Google Skills)에 이어 **배포 플랫폼 회사**가 자사 지식을 스킬로 낸 사례다. ⚠️ 자사 직원의 자사 제품 언급이고, 검토·버전 고정·인젝션 표면은 말하지 않는다.
- 10-10 절의 *"skills is just a band-aid"* 반론과 관련해, 이 화자는 컨텍스트 비용을 말하지 않는다.

## 2026-10-20 — 검토 방법론을 스킬로, "Point your agent at the write-up" ([[tech-bridge-three-level-agent-review]])

[[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)은 세 검토 단계를 각각 agent skill로 만들어(*"I built each level as an agent skill"* 01:12) 오픈소스로 공개했다고 말한다(*"I've packaged the three review levels as agent skills, and I've released them as open source. The write-up is at gallon.me."* 11:35~11:43). 배포 방식이 특이하다 — 저장소 설치가 아니라 *"Point your agent at the write-up, and it will know how to check its own work using this review method"*(11:43~11:48), 곧 **글 자체를 스킬 입력으로** 쓰라고 한다. Railway 편의 "의견은 스킬로"와 같은 계열이고, 대상이 **검토 절차**라는 점이 다르다. ⚠️ 저장소(설명란 `captivus/agent-review`)의 구성은 확인하지 않았다. → [[three-level-agent-review]] · [[agent-verification-skill]]

## 서브에이전트의 대체물, 그리고 busy work (2026-10-29 · [[tech-bridge-anthropic-fold-subagents-into-skills]])

- **대체물**: 서브에이전트 파일(description + system prompt)과 스킬(description + instructions)은 구조가 같다. 서브에이전트 프롬프트를 `SKILL.md` 본문으로 옮기고 progressive disclosure로 필요할 때만 불러온다 → [[subagent-folding]] (Anthropic 권고, 영어 해설자 경유 2차 진술).
- **busy work**: Microsoft Research와 두 대학의 논문(제목 없음)에 따르면 스킬이 검증 체크리스트를 *"mandatory work"* 로 바꾼다. *"always run the full test suite"* 라고 쓰면 버튼 한 줄 변경에도 전체 테스트를 돌린다(05:00~05:20).
- **비용**: 7월 논문(제목 없음)에서 스킬을 *"up to 54%"* 줄여도 작업당 비용이 반드시 내려가지 않았다. 스킬은 대부분 캐시되기 때문이다 → [[prompt-caching]].

## 입문자에게 주는 정의: "해 보고, 스킬로 만들라고 말한다" (2026-11-05 · [[tech-bridge-nick-saraev-shortest-claude-code-course]])

[[nick-saraev|Nick Saraev]](설명란 근거): *"A skill is a saved set of instructions for the jobs that you're doing."*(03:18~03:22) 만드는 법은 *"Easiest way to do this right is just do the thing you want to do and tell Claude"*(03:33~03:37) *"make this into a skill."*(03:38) 평가 · 검증 단계는 말하지 않는다. [[skill-evals]]와 위 busy work 절이 다루는 위험은 입문 소개에서 빠진다.

## 스킬은 어디에 사는가 — 홈 레포 (2026-11-16 · [[tech-bridge-matt-pocock-home-repo-pattern]])

이 페이지는 스킬을 *무엇으로 · 어떻게 배포하나* 를 다뤄 왔다. [[matt-pocock|Matt Pocock]]의 [[home-repo-pattern|홈 레포 패턴]]은 **멀티 레포 팀에서 스킬이 사는 자리** 를 정한다: 저장소마다 복사(고칠 때 30~40곳) · 사용자 폴더(드리프트) 대신, 스킬 · 설정 · 코딩 표준을 집 저장소 하나에 git으로 두고 에이전트를 늘 거기서 실행한다. 도입 프롬프트는 스킬 · 문서를 *공용 · 중복 · 한 저장소 전용 · 설치형* 으로 분류해 공용과 중복만 옮긴다(해설 전달). 수천 개 저장소 규모에선 *스킬 마켓플레이스가 더 맞다* 고 스스로 선을 긋는다 → [[mcp-skill-distribution]]

## 2026-11-27 — 스킬이 MCP 서버에 실려 온다 ([[tech-bridge-chase-ai-mcp-2-0-biggest-upgrade]])

한국어 해설이 입문자에게 주는 정의: *"스킬은 AI에게 일하는 요령을 적어 준 설명서 파일입니다."*(02:47~02:49) [[anthropic|Anthropic]]이 MCP에 더한 Skills over MCP(공개 베타)로 서버가 도구와 함께 스킬을 보낸다 — *"쓰는 사람은 할 일이 거의 없습니다. 서버를 연결하면 스킬이 같이 따라옵니다."*(07:10~07:13) → [[mcp-skill-distribution]]

- 발표 글의 사례(내레이션 전달): *"쇼피파이가 온라인 상점 설계를 처음부터 끝까지 돕고 허브스팟은 고객 온보딩을 맡습니다."*(03:11~03:17)
- 위 09-08 분업(스킬 = 절차, MCP = 능력)은 그대로이고 **배포 경로만 합쳐졌다.** 설치 · 갱신이 사용자 손을 떠난다(*"서버가 업데이트되면 스킬도 같이 바뀌어서 사용자가 따로 설치할 것도 없습니다."*(03:07~03:10)). ⚠️ 뒤집어 보면 사용자가 읽어 보지 않은 지시문이 서버 갱신과 함께 바뀐다는 뜻이기도 하다 — 소스는 이 면을 다루지 않는다(위키의 메모, [[prompt-injection]]).

## 2026-12-01 — 도구는 무엇을, 스킬은 어떻게: 런북을 AI가 읽는 형태로 ([[tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to]])

[[rob-shocks|Rob Shocks]]의 영상을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발췌 자리 여섯 곳 약 2분 4초 — 영상의 24%가 무캡션. 원본 영상 · Anthropic 글 · 문서는 미열람).

- 한 줄 정의: *"도구는 AI에게 무엇을 할 수 있는지 알려주고 스킬은 그걸 어떻게 잘하는지 알려줍니다."*(02:06~02:11)
- 왜 필요한가: *"요즘 AI는 방법을 스스로 알아내기도 합니다. 다만 그러느라 토큰 그러니까 사용량이 많이 듭니다."*(02:13~02:17) — 스킬이 없어도 되긴 하지만 비싸다는 논거다.
- 무엇을 적는가: *"회사 쪽에는 원하는 방식이 따로 있습니다. 업무 매뉴얼, 런북, 플레이북."*(02:19~02:22) *"스킬은 그걸 AI가 읽는 형태로 적은 겁니다."*(02:22~02:24)
- 회사 쪽의 이득: *"회사는 AI가 문제를 미리 정해둔 길대로 풀게 할 수 있습니다. 이른 바 해피 패스입니다."*(03:25~03:30)

위 09-02 절의 실무자 정의 · 11-05 절의 입문자 정의에 이어 **비용 논거** 가 붙은 정의다 — 모델이 방법을 스스로 찾을 수 있다는 것을 인정하고, 그 탐색에 드는 토큰과 회사가 원하는 길(해피 패스)을 이유로 든다. 10-10 절의 *skills is just a band-aid* 와는 반대 방향의 비용 계산이다(그쪽은 스킬이 맥락을 먹는다고 했고, 이쪽은 스킬이 탐색을 줄인다고 한다). ⚠️ 측정은 없다.

배포 쪽 변화(서버가 스킬을 싣고 온다 · `서버 이름:스킬 이름` 표기 · 버전 허용 물음)는 [[mcp-skill-distribution]]에, 커넥터 · 스킬 · 플러그인의 구분은 [[connector-skill-plugin-layers]]에 적었다.

## 2026-12-22 — 스킬이 컨텍스트를 먹는다: 책상 메모 100장 · 부를 때만 · 저장해 둔 프롬프트 ([[tech-bridge-lauren-tan-restate-in-own-words-skills]])

Lauren Tan · Matt Palmer의 Latent Space 대담 한국어 해설(내레이션 전달, 대담 원음 인용 0 — 발췌 자리 아홉 곳 약 3분 24초 — 영상의 37%가 무캡션. 원본 대담 `wyM8cSv85hk` · pstack 저장소 미열람).

- 비용: *"스킬은 이름과 설명이 늘 에이전트의 작업 기억 컨텍스트에 미리 올라가 있습니다. 책상에 붙여둔 메모 같은 거예요."*(03:15~03:21) *"정작 일할 자리가 없어집니다."*(03:24) *"다른 스킬이 있다는 것만으로 내 스킬이 영향을 받을 수 있다는 거죠."*(03:50~03:51)
- 상한: *"진행자는 100개가 현실적인 최대치라고 봤고 로린도 동의했습니다."*(03:45~03:47)
- 해법: *"에이전트가 알아서 꺼내 쓰지 말고 내가 부를 때만 쓰라는 뜻입니다."*(03:59~04:02) *"이러면 설명이 기본 컨텍스트에 올라가지 않습니다."*(04:02~04:04) — [[pstack]] 59개 중 58개에 붙어 있다고 한다. ⚠️ 설정 키 이름은 캡션에 없다.
- 정의와 변화: *"로렌은 스킬을 저장해 둔 프롬프트라고 부릅니다."*(04:20~04:22) *"모델이 좋아지면서 그 부분이 줄고 있다는 겁니다."*(04:29~04:31)
- 쓰는 법: 버그 목록은 과적합(*"기출문제 답만 외우는 것과 같죠."*(04:42)), 대신 *"사고 하나에서 출발하되 그 사고만이 아니라 한 단계 위의 교훈을 적어 두는 겁니다."*(05:38~05:43)

위 절들이 스킬을 *자동으로 골라 쓰는 것* 을 장점으로 다뤄 온 것과 반대 방향의 실무 선택이다 — 자동 선택을 끄고 사람이 부른다. 근거는 컨텍스트 예산과 스킬끼리의 간섭이다. 도구 정의에 대한 같은 걱정은 [[deferred-tool-context]]에 있다.

## 2026-12-22 — 스킬 설명은 매 대화에 실린다: 시작부터 컨텍스트 10% ([[tech-bridge-lauren-tan-dont-build-factory-yet]])

[[lauren-tan|Lauren Tan]] × [[matt-palmer|Matt Palmer]] 대담 해설. 한국어 해설 — 대담 영어 원음 발췌가 ko-orig에 잡혀 있다(무캡션 구간 없음, 발췌 화자 배정은 위키의 추정).

- *"스킬은 설명이 전부 하나로 이어붙어서 대화를 시작할 때마다 에이전트에게 먼저 읽힙니다."*(04:44~04:49)
- 〔Lauren Tan〕 *"you start your conversation and you're like, Why am I already at like 10% context window used? That's why"*(05:06~05:10) *"not just for you, but everyone working in your codebase is just wasting tokens."*(05:23~05:26)
- 효과 확인의 값: *"게다가 그 글이 정말 효과가 있는지 알려면 평가를 돌려야 합니다. 다른 AI에게 채정을 시키는 식이죠."*(05:28~05:32)[=채점] *"그런데 새 모델이 나올 때마다 다시 돌려야 합니다."*(05:35~05:36) → [[skill-evals]]

스킬을 *쌓을수록 좋은 자산* 이 아니라 **매 대화 · 팀 전체가 내는 고정비** 로 본다. ⚠️ 10%는 화자의 예시이고 측정이 아니다.

## 2026-12-22 — 스킬을 전부 지운 사람: 98개 중 92개는 차이 없음 · 56%는 열지도 않았다 ([[tech-bridge-owain-lewis-deleted-all-claude-code-skills]])

한국어 해설(내레이션 + 원음 발췌 네 곳 약 55초가 두 트랙에 영어로 잡힘, 무캡션 구간 없음).

- 원음: *"I moved on to gravity recently and I decided just to remove all of my skills completely and start from fresh."*(00:03~00:07)[=Antigravity] → [[owain-lewis]](신규) · [[bare-model-baseline]](신규)
- 이미 아는 일: *"그런데 워크 트리가 뭔지부터 어떻게 만드는지까지 가르치는 스킬을 따로 붙이면 어떨까요?"*(02:02~02:09)
- SWE-Skills-Bench: *"실험에 쓴 스킬 아흔여덟 개 가운데 아흔두 개에선 통계적으로 의미 있는 차이를 찾지 못했습니다."*(02:51~02:55) 해석: *"설명서를 끝까지 읽고도 일이 잘 안 풀린 걸까요? 아니면 설명서가 있는 줄도 모르고 그냥 일을 끝낸 걸까요?"*(03:02~03:08)
- 발견 실패: *"그런데 스킬을 써 보라고 따로 일러주지 않았을 때 평가 사례의 56%에서 AI는 그 스킬을 한 번도 열지 않았어요."*(03:23~03:31) 해법은 첫 안내서의 짧은 목차: *"버셀의 이 테스트에선 목차를 미리 보여 준 쪽이 더 잘 풀었습니다."*(03:48~03:51)
- 고르는 부담: *"그러면 일을 하나 끝낼 때마다 다음에 무슨 스킬을 꺼낼지도 결정해야 하죠."*(04:14~04:18)
- 남길 기준: *"그리고 같은 일을 시켜봤을 때 내 마음에 드는 결과를 꾸준히 내주는 스킬이라면 그건 남길 이유가 있습니다."*(08:57~09:05)

점진적 공개가 기대는 **발견** 단계가 실패하는 경우(Vercel 56%)와, 반복 절차를 스킬 대신 스크립트로 옮기는 흐름이 함께 나온다. ⚠️ 두 실험의 수치는 내레이션 전달이고 원문(arXiv 2603.15401 · Vercel 글)은 미열람.
