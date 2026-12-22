---
title: Model Context Protocol (MCP)
type: concept
category: pattern
tags: [protocol, agent-tooling, interoperability, anthropic, open-standard]
aliases: [MCP]
related: [agent-harness-design, brain-hands-decoupling, agent-knowledge-sourcing, agent-skills, secure-tool-evolution, mcp-toolbox-for-databases, ai-data-exposure, mcp-skill-distribution, mcp-elicitation, silent-tool-choice, warehouse-as-agent-context]
first-seen: anthropic-harness-design-long-running-apps
sources: [anthropic-harness-design-long-running-apps, anthropic-managed-agents, tech-bridge-multimodal-commerce-agent, tech-bridge-agent-knowledge-four-ways, tech-bridge-cursor-legacy-refactoring, tech-bridge-build-time-vs-runtime-tools, tech-bridge-acp-universal-remote, tech-bridge-graft-code-knowledge-graph, tech-bridge-brockman-agi-era-defender-window, tech-bridge-agents-as-catalyst, tech-bridge-sdd-full-course, tech-bridge-ai-data-exposure-hidden-risk, tech-bridge-uber-debug-assist, tech-bridge-composio-dashboard-is-dead, tech-bridge-runlayer-self-improving-skills-mcp, tech-bridge-tailscale-aperture-ai-without-lock-in, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-annie-wang-harness-four-designs, tech-bridge-chase-ai-mcp-2-0-biggest-upgrade, tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to, tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts, tech-bridge-george-fraser-dont-connect-everything-warehouse-context]
created: 2026-05-25
updated: 2026-12-22
---

# Model Context Protocol (MCP)

[[anthropic|Anthropic]]이 주도해 만든 **오픈 표준** — AI 애플리케이션과 외부 시스템(데이터 소스·도구·워크플로) 사이의 연결 인터페이스. 본 위키에서 [[playwright-mcp|Playwright MCP]] 같은 구체적 서버가 등장.

## 한 줄 비유

> Think of MCP like a USB-C port for AI applications.

USB-C가 전자기기 연결의 표준이 된 것처럼, MCP는 AI 앱이 외부 시스템에 붙는 표준.

## 무엇을 가능하게 하나

- Agent가 Google Calendar·Notion에 접근해 개인화된 비서가 됨
- [[claude-code|Claude Code]]가 Figma 디자인으로 전체 웹 앱 생성
- 엔터프라이즈 챗봇이 여러 DB를 가로질러 데이터 분석
- AI가 Blender에서 3D 디자인을 만들어 3D 프린터로 출력

## 생태계 — 광범위한 클라이언트·서버 지원

| 카테고리 | 예 |
|---|---|
| AI 어시스턴트 | [Claude](https://claude.com/docs/connectors/building), [ChatGPT](https://developers.openai.com/api/docs/mcp/) |
| 개발 도구 | [VS Code](https://code.visualstudio.com/docs/copilot/chat/mcp-servers), [Cursor](https://cursor.com/docs/context/mcp) |
| 호환 클라이언트 | MCPJam 등 다수 |

"build once, integrate everywhere" — 한 번 MCP 서버로 노출하면 여러 클라이언트가 그대로 사용.

## 본 위키에서 등장한 MCP 사례

- [[playwright-mcp]] — 브라우저 자동화 (Playwright)를 MCP 서버로. [[anthropic-harness-design-long-running-apps]]의 evaluator agent가 실제 페이지 클릭·스크린샷·검증에 사용.
- [[anthropic-managed-agents]]에서: **MCP + secure vault + dedicated proxy** 패턴으로 토큰을 sandbox 밖에 격리. *"Claude calls MCP tools via a dedicated proxy; this proxy takes in a token associated with the session."*
- [[debug-assist|Uber Debug Assist]] — Jaeger·인시던트 조회 + 기능 플래그 MCP로 자동 롤백 ([[tech-bridge-uber-debug-assist]])

## [[agent-harness-design]] 관점

MCP는 [[brain-hands-decoupling]]의 *hands* 쪽 구체적 구현체. `execute(name, input) → string`이라는 일반 인터페이스가 MCP tool 호출과 정합. Brain은 sandbox가 컨테이너인지·휴대폰인지·Pokémon emulator인지·MCP 서버인지 알 필요 없다.

## 에이전트 간 상거래의 인터페이스 기대 (2026-09-04)

[[tech-bridge-multimodal-commerce-agent]] Q&A에서 *"사용자가 사람이 아니라 에이전트가 되면"* 이라는 질문에 [[nidhi-kaushik-vyas]]가 답한 내용이다.

> **MCP가 이 둘 사이의 인터페이스 역할을 확실히 할 거라고 예상합니다.** 솔직히 말씀드리면, **아직 우리 에이전트가 다른 에이전트와 상호작용하는 단계에는 이르지 못했습니다.**

위 사례들이 전부 MCP를 *에이전트 → 도구* 방향으로 쓴 것과 달리, 여기서는 **에이전트 ↔ 에이전트**의 접점으로 지목된다. 다만 이는 **기대이지 구현이 아니다** — 같은 답변이 아직 그 단계가 아니라고 명시한다.

같은 소스가 판매자–에이전트 공통 언어로 **UCP**를 별도로 언급하는데, MCP와의 관계는 소스에 설명돼 있지 않고 약어의 뜻도 확정할 수 없다 ([[google-deepmind]] 참조).


## 스킬과의 분업 (2026-09-08 · [[tech-bridge-agent-knowledge-four-ways]])

이 페이지는 MCP를 **연결 표준**으로 설명해 왔고, [[agent-skills]]는 **조직 지식**으로 자라 왔다. 두 페이지가 서로를 `related`로만 걸고 있었는데 [[tech-bridge-agent-knowledge-four-ways]]가 **왜 둘이 함께 있어야 하는지**를 하나의 사고 위에서 보인다.

500 에러를 고치는 예제에서, [[agent-skills|스킬]]이 *"우선 오류율을 살펴봐야 합니다"* 라는 절차를 준 직후:

> **하지만 이야기는 거기서 끝납니다.** 해당 스킬은 에이전트에게 오류율을 확인하라고 지시할 수 있지만, **에이전트가 실제로 대시보드에 접속하여 오류율을 확인할 수 있는 것은 아닙니다.** 그래서 (…) **MCP**를 사용하는 것입니다.

> MCP를 사용하면 에이전트가 **MCP 호출을 통해 모든 로그 정보**를 얻을 수 있으므로 (…) 같은 방식으로 **지표**도 얻을 수 있으며, **실제 오류율을 확인**할 수 있습니다.

**스킬은 무엇을 할지 알고, MCP는 그것을 할 수 있게 한다.** [[brain-hands-decoupling]]의 뇌/손 분리를 **지식 조달 층**에서 다시 그린 형태이고, 이 페이지가 이미 적어 둔 *"MCP는 hands 쪽 구체적 구현체"* 라는 관찰과 정확히 맞물린다.

소스는 호스트/서버 관계도 간단히 정리한다 — *"에이전트 자체, 즉 **MCP 호스트**와 해당 에이전트가 통신하려는 **각 시스템(MCP 서버 뒤에 위치함)**"*. 그리고 MCP가 메우는 것이 **모델의 무지**임을 명시한다.

> 이 **모델 자체는 특정 로깅 스택의 백엔드를 쿼리하는 방법을 알지 못할 수도 있지만**, 해당 로깅 스택의 **MCP 서버는 연결 방법을 알고 있으며** 에이전트가 호출할 수 있도록 해당 연결을 제공합니다.

같은 소스의 라우팅 규칙에서 MCP는 *"바깥에서 실제로 조회해야 하는 것"* 에 배정된다. → [[agent-knowledge-sourcing]]

> ⚠️ 규칙의 한정어 *"without using proprietary code"* 가 무엇을 가리키는지 **소스가 부연하지 않는다.**

## 플러그인 — MCP와 스킬이 한 패키지로 (2026-09-08)

[[tech-bridge-cursor-legacy-refactoring]]에서 [[cursor|Cursor]]는 MCP를 **"플러그인"** 이라는 상위 단위로 감싸 배포한다. 그리고 그 단위에는 **MCP와 [[agent-skills|스킬]]이 함께** 들어간다.

> Atlassian 플러그인에는 **MCP도 있지만** Atlassian 팀이 퍼블리시한 **스킬들도 있습니다.**

이 위키는 [[tech-bridge-agent-knowledge-four-ways|IBM 편]]에서 둘의 분업을 *스킬 = 따라야 할 절차, MCP = 그 절차를 수행할 외부 접근* 으로 정리했다. 이 소스는 그 분업이 **유통 단위에서는 합쳐진다**는 것을 보여준다 — 도구를 주는 쪽이 *그 도구를 쓰는 법* 도 함께 준다.

목록에 오른 것: **Atlassian · Datadog · Figma · Google(Drive · Calendar · Gmail) · granola · PagerDuty · [[sentry|Sentry]].**

**클라우드 승계** — [[cursor-cloud|cursor cloud]]의 원격 에이전트도 **로컬에서 쓰던 MCP를 그대로 연결**할 수 있다. 자체적으로 **cursor cloud MCP**가 있어 실패한 실행과 환경을 진단하는 데 쓴다.

> ⚠️ 시연 중 **Statsig MCP 연결에 실패**해 Datadog으로 대체했다. 플러그인 목록에 있다고 항상 연결되는 것은 아니다.

## MCP 서버가 가드레일의 자리 — MCP Toolbox for Databases (2026-09-11)

[[tech-bridge-build-time-vs-runtime-tools]]([[google-cloud|Google Cloud]])는 이 페이지가 지금까지 *연결 표준* 으로 다룬 MCP를 **보안 경계가 사는 자리**로 쓴다. [[mcp-toolbox-for-databases|MCP Toolbox for Databases]](오픈소스 데이터베이스 MCP 서버, 자기 진술로 별 15.7k·DB 40+)의 **YAML 설정**에 [[secure-tool-evolution|안전한 도구의 진화]] 전부가 들어간다 — 연결 정보(source), 읽기 전용(드라이버 수준), 허용 데이터셋, 출력 크기, 고정 SQL(prepared statement), 사용자 신원 바인딩([[bound-parameters]]).

[[anthropic-managed-agents]]의 *MCP + vault + 프록시* 가 **토큰**을 서버 쪽에 격리했다면, Toolbox는 **연결·SQL·신원**을 격리한다. 두 사례 모두 *"에이전트가 무엇을 믿든 서버 설정이 허용하는 것만 된다"* 는 형태이고, [[agent-governance-layers]]의 벽이 MCP 서버에 놓인 것이다.

같은 소스에서 나온 사실 몇 가지: 호스팅 버전 **Google managed MCP**(관리형 MCP + Toolbox 합산 **월 도구 호출 2천만 건**, 자기 진술) · 연결 대상으로 *"에이전트·IDE·**하네스**"* — Gemini CLI, Antigravity, *"Cloud Code"*(Google Cloud Code인지 [[claude-code|Claude Code]]인지 **판정 불가**) · 그리고 도구 설명·읽기/쓰기 분리·조치 가능한 오류 등 [[agent-tool-design-practices|도구 설계 다섯 규칙]].

[[tech-bridge-agent-knowledge-four-ways|IBM 편]]이 MCP를 *"바깥에서 실제로 조회해야 하는 것"* 에 배정했는데, 이 소스는 그 조회가 **어떻게 안전해지는가**를 데이터베이스에서 보여준다. 그리고 *하네스* 라는 말이 Google 엔지니어의 입에서 에이전트·IDE와 나란히 쓰이는 것은 [[agent-harness-design]]이 적어 둔 용어 확산의 한 관측이다.

## 반대 방향의 표준 — ACP (2026-09-12 편)

[[tech-bridge-acp-universal-remote]]가 MCP의 위치를 **방향으로** 정의한다. MCP는 **에이전트 → 도구** 이고, **클라이언트 → 에이전트** 방향에는 표준이 없었다 — 그 자리를 [[agent-client-protocol|ACP]]가 맡는다.

그리고 MCP의 성공 요인에 대한 진술이 하나 더 붙는다:

> **MCP의 가장 강력한 점은 MCP 자체의 무엇이 아니라, 모두가 MCP를 쓴다는 것**입니다. 그래서 전 세계에 **수천~수만 개의 서버**가 있고, 모든 에이전트가 거기 연결해 다른 시스템에서 일을 할 수 있습니다.

**규격이 아니라 보편 채택을 가치의 근거로 든다** → [[standards-as-market-makers]]. 화자([[alex-hancock]])는 MCP 메인테이너이자 **Rust SDK** 담당이다.

[[agentic-stack-decomposition]]에서 MCP는 네 칸 중 **도구** 칸을 맡고, 이미 **원격 전송을 가진 층**으로 분류된다.

> ⚠️ 오프닝에서 **MCP의 tasks 기능**이 언급되지만(앞 발표자가 다룬 주제) 설명되지 않는다. 위키가 아직 모르는 기능이다.

## 최후의 수단으로서의 컴퓨터 사용 (2026-09-12 편)

[[tech-bridge-mousepower-measuring-agents]]는 MCP를 **선호 경로**로 놓는다 — [[yutori|Yutori]]의 컴퓨터 사용 모델은 *"API나 MCP에서 정보를 얻을 수 없을 때"* 쓰는 것이고 *"당연히 API·MCP보다는 비효율적"* 이다.


## 2026-09-15 — MCP의 값이 기능이 아니라 타이밍의 주도권인 경우

[[tech-bridge-graft-code-knowledge-graph]]는 **같은 인덱스를 CLI(훅)와 MCP 두 방식으로 배포하고 스스로 비교한다.** 이 위키에서 MCP가 *"에이전트에게 도구를 주는 규약"* 이 아니라 **동일한 데이터에 대한 두 조달 방식 중 하나**로 놓인 첫 사례다.

| | CLI(훅) | MCP |
|---|---|---|
| 조회 시작 | **도구가 프롬프트를 보고 추측** | **에이전트가 필요할 때 질의** |
| 첨부 | 매 메시지에 최대 3개 위치(*"필요로 했든 아니든"*) | 없음 |
| 자체 테스트 | **더 빠름** | **정답 몇 개 더 맞힘** |

**밀어 넣기는 낭비를 감수하고 지연을 없애고, 물어보기는 턴을 하나 쓰고 적합성을 얻는다** → [[push-vs-pull-context-retrieval]].

## References

- [[anthropic-harness-design-long-running-apps]]
- [[anthropic-managed-agents]]
- [[playwright-mcp]]
- [공식 사이트 modelcontextprotocol.io](https://modelcontextprotocol.io/introduction)
- [[tech-bridge-agent-knowledge-four-ways]] — 스킬과의 분업 · [[agent-knowledge-sourcing]]
- [[tech-bridge-build-time-vs-runtime-tools]] — MCP 서버가 가드레일의 자리 · [[mcp-toolbox-for-databases]] (2026-09-11)

## "세상을 다시 도구화하고 있다" — 도구 층을 임시방편으로 보는 시각 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

[[greg-brockman|Greg Brockman]]이 컴퓨터 사용을 설명하면서 이 프로토콜이 속한 층 전체를 **과도기로** 규정한다.

> 사람들이 이 **MCP 서버들과 CLI들을 만들어 왔고, 소프트웨어의 세계를 가져다가 사람을 위한 것이 아닌 거의 뻣뻣한(stilted) 방식으로 접근 가능하게 만들어 왔습니다** — 말하자면 **세상을 다시 도구화(retooling)하고 있는 거죠.** (21:58~22:13)

> *"API를 만들자, 소프트웨어니까"* 같은 건데, **만약 그것이 정말 사람처럼 행동한다면? 그냥 컴퓨터를 쓰면 안 되나?** (22:13~22:33)

> **그것들은 늘 아주 이상하고 준최적으로 느껴졌습니다.** (22:33~22:49)

논거는 2015년으로 거슬러 간다 — *"환경이 화면 픽셀, 키보드, 마우스인 강화 학습 … 그러면 갑자기 컴퓨터로 할 수 있는 어떤 과제든 분포 안에(in distribution) 있게 되는 거죠"*(22:49~23:04).

### 이 위키가 이 방향을 세 번째로 받는다

| 소스 | 어디까지 갔나 |
|---|---|
| [[graft\|Graft]] 편 (09-15) | **CLI vs MCP** 를 측정해 트레이드오프를 잰다 → [[push-vs-pull-context-retrieval]] |
| [[tech-bridge-vercel-eve-filesystem-agent\|Vercel]] 편 (09-19) | **도구를 깎지 말고 파일 시스템을 줘라** → [[file-system-agent]] |
| **이 소스** (09-20) | **도구 층 자체가 임시방편**이고 사람용 인터페이스가 목적지다 |

**세 소스가 같은 방향을 서로 다른 거리에서 가리킨다.** 이 페이지가 [[model-context-protocol|MCP]]를 *표준화된 접근 경로* 로 다뤄 온 것에 대해, **가장 먼 지점에서 온 반론**이다.

> ⚠️ **진행자가 즉시 지적한다** — *"그 다른 레이어를 만든 결과로 이제 또 다른 보안 과제 레이어가 생기는 거죠"*(22:13~22:33). **화자는 *"정확합니다"* 로만 받고, 컴퓨터 사용의 보안 모델은 대담 전체에서 한 번도 다뤄지지 않는다.** 보안을 40분간 이야기한 대담에서 [[prompt-injection]]·[[lethal-trifecta]]·[[agent-identity-separation]]이 통째로 비어 있다.
>
> ⚠️ 그리고 **MCP를 대체할 무엇이 실제로 무엇인지** — 권한·감사·재현성을 어떻게 다루는지 — 가 없다. 주장은 방향뿐이다.

→ [[tech-bridge-brockman-agi-era-defender-window]] · [[greg-brockman]] · [[openai-astra]] · [[file-system-agent]] · [[push-vs-pull-context-retrieval]]

## 상호운용성의 기본값 — "MCP와 A2A 같은 아이디어" (2026-09-27 · [[tech-bridge-agents-as-catalyst]])

[[ibm|IBM Technology]] 계열 해설은 MCP를 **도구 접속 규약이 아니라 시스템 간 상호운용성의 표준화**로 놓는다 — 그리고 **A2A와 한 묶음**으로.

> **MCP와 A2A 같은 아이디어들은 공통 패턴을 세우고, 외부 도구·시스템·에이전트와 통신하는 방식을 표준화하는 데 도움을 주었습니다.** 이것들은 시스템 계층을 열어, **기본값으로 시스템 간 연결을 가능하게 하고 상호운용성 쪽으로** 이동하게 했습니다. (05:09~05:30)

> **통합은 (…) 노력이 아니라 기대가 되어 가고 있습니다.** (05:41~05:48)

전제는 *"사람이 단절된 시스템들 사이의 다리였다"*(04:53~05:03). 그리고 테제([[agents-as-catalyst]])상 이 표준화는 **에이전트가 사라져도 남는 이득**이다.

> ⚠️ Contradiction: 앞의 *"세상을 다시 도구화하고 있다"* 절에서 [[greg-brockman|Brockman]]은 MCP·CLI 층을 *"거의 뻣뻣한 방식"* 의 **과도기적 재도구화**로 본다. 이 소스는 같은 층을 **오래 남을 기반**으로 본다. 두 소스는 서로를 모르고, 이 위키는 판정하지 않는다.

⚠️ 영상은 MCP·A2A를 **"아이디어"** 로만 부르고 **A2A를 풀어 말하지 않는다**(설명란도 MCP만 풀어 적음). ko·en 자막은 A2A를 **"8020"** 으로 적었다. 이 위키에는 A2A 프로토콜 페이지가 없다 — [[agent-collaboration-as-search]]의 *A2A* 는 에이전트 간 협업 일반을 가리키는 다른 용법이다.

## 교육 콘텐츠가 "MCP → CLI + 스킬"을 추세로 가르친다 (2026-09-27 · [[tech-bridge-sdd-full-course]])

[[jetbrains|JetBrains]] 협업 SDD 강좌: MCP는 *"Until now, the universal way to extend an agent"*(52:21~52:27)였지만 *"skills that use code tools like a CLI (…) often accomplish the same purpose more elegantly"*(52:49~52:58). 예시는 패키지 최신 문서를 주는 **Context7** — 설치 과정이 **MCP 서버 대 CLI+skills**를 고르게 하고, 강좌는 후자를 고른다(53:14~53:21). *"This trend from NCP[=MCP] servers to skills plus CLI is accelerating. People are rethinking MCP because CLI tools can take action with less setup and less context usage."*(53:51~54:02)

- 같은 강좌가 MCP를 여전히 **에이전트 독립의 네 표준**(*"MCP for external tools"* 57:16~57:20) 중 하나로 둔다 — **대체가 아니라 역할 축소**로 읽힌다.
- [[tech-bridge-graft-code-knowledge-graph|Graft 편]]의 CLI 대 MCP 비교([[push-vs-pull-context-retrieval]])가 **측정**이었다면, 이 강좌의 근거(설정·컨텍스트 사용이 적다)는 **주장**이다.
- ⚠️ ko는 이 문장의 방향을 바꿨다 — *"MCP 서버에 더 많은 CLI 기능을 제공합니다"*(53:52). `en`도 같은 오독(*"MCP servers moving towards more CLI capabilities"*).

## 2026-10-01 — MCP가 보안 인벤토리 항목이 됐다

[[tech-bridge-ai-data-exposure-hidden-risk]]([[jeff-crume|Jeff Crume]] / [[ibm|IBM]])에서 MCP는 **데이터 노출 discovery의 대상**으로 두 번 나온다 — 렌즈가 다르다.

- **agentic platform discovery**(런타임): *"who prompted which particular model, and which agent actually ran, which MCP tool was called"*(08:11~08:18)
- **endpoint DLP discovery**(설치 인벤토리): *"which agents and extensions and MCP servers exist on each of these devices"*(08:30~08:35)

화자의 요점은 두 렌즈가 *"Each one of these only sees part of the picture"*(09:04~09:06)라는 것 — 어떤 MCP 서버가 깔려 있는지와 어떤 MCP 도구가 실제 호출됐는지가 **다른 도구에 흩어져** 있다. ⚠️ 첫 렌즈 이름(*agentic*)은 세 자막 트랙 모두 깨졌다(en-orig *"a Gentic"*, `en` *"Agility"*). → [[ai-data-exposure]]

## 2026-10-09 — 조회에서 프로덕션 완화 행동으로 ([[tech-bridge-uber-debug-assist]])

[[uber|Uber]] [[debug-assist|Debug Assist]]의 RCA 노드는 데이터가 부족하면 *"it goes and queries Uber ecosystem. So, it does that via MCP connections like (…) Jaeger distributed tracing, logging, uh incident data"*(10:58~11:13) — 여기까지는 읽기. 수정 노드는 **기능 플래그 MCP**에 붙어 크래시와 플래그의 상관을 찾고, 강하면 *"it simply goes and rolls the feature flag back and the issue is mitigated"*(13:41~13:47) — **프로덕션 상태를 바꾸는 쓰기 행동**이다. ⚠️ 승인 게이트·임계값·감사 기록은 발화되지 않는다. [[mcp-toolbox-for-databases]]가 보여 준 *"MCP 서버가 가드레일의 자리"* 를 쓰기 쪽에서 물을 자리.

## 2026-10-10 — "프로토콜은 채널일 뿐": 표준 ≠ 좋은 인터페이스 ([[tech-bridge-composio-dashboard-is-dead]])

[[composio|Composio]]의 [[sarah-simionescu|Sarah Simionescu]]는 MCP의 역사(*"In November of 2024, Enthropic[=Anthropic] announced the MCP protocol"* 02:52~02:57)를 인정한 뒤 이렇게 선을 긋는다: *"MCP is a protocol. It's a channel for communication between agents and your service. And it's up to you, the service, to choose how to communicate with the agent. And it turns out that makes all the difference."*(03:19~03:31) 이 페이지가 MCP를 *연결 표준* 으로 다뤄 온 것에 **"표준을 지켰다 ≠ 에이전트가 쓰기 좋다"** 는 구분을 더한다.

*"If you've ever actually wired up a dozen MCP servers, you will know the reality is a mess for three reasons"*(03:29~03:41): ① 에이전트는 배우지 않는다(스킬은 *"band-aid"*) ② 도구 정의 수천 개에 *"The model just drowns"*(자사 GitHub 툴킷만 200개+) ③ *"Each MCP server knows about itself and nothing else"*(04:20~04:25). 요약: *"MCP gave agents a door into every app. but it left them standing in thousands of separate rooms with no map and no memory of ever being there."*(04:32~04:42) → [[agent-native-interface]] (신규)

- 처방은 MCP를 버리는 게 아니라 **MCP·CLI·네이티브 도구 위에** 에이전트용 층을 짓는 것(*"we build on top of MCP, CLI, and native tools"* 06:52~06:55) — 위 *"MCP → CLI+스킬"* 논쟁을 전송 계층의 선택으로 내린다.
- ⚠️ **벤더 비교**: Composio vs *"each app's own native MCP that's listed in the clawed[=Claude] uh marketplace"*, 같은 과제·같은 모델, *"a clear difference"*(06:16~06:32) — **미공개 초기 결과, 수치 미발화, 당사자 진술.**
- [[greg-brockman|Brockman]]의 *"세상을 다시 도구화"* 절과 반대 방향: 그는 MCP 층을 과도기로, Simionescu는 **불충분하니 더 깊이** 지을 것으로 본다.

## 2026-10-13 — MCP가 스킬을 운반한다: "skills over MCP" ([[tech-bridge-runlayer-self-improving-skills-mcp]])

[[rafal-wilinski|Rafal Wilinski]]([[runlayer|Runlayer]])는 스킬 도입기의 MCP 사망론(*"thank god MCP is finally dead because I'm not interested in dealing with oath[=OAuth]. I can now hardcode a bunch of CLI commands um hardcode my API key inside markdown file and call it a progress"* 07:19~07:30)을 *"everyone missed the point"* 로 기각한다. 그가 보는 MCP의 역할은 두 가지다. 도구(능력)를 주고, 동시에 **스킬(지식)의 배포 계층**이 된다(07:41~07:51) → [[mcp-skill-distribution]]

- *"there's already a working group called skills over MCP and while the exact API is not final direction is clear"*(08:28~08:36)
- *"the official spec is leaning towards MCP resources the support for resources is also mixed. So we are going with tools."*(08:43~08:51) — resources 지원이 클라이언트마다 엇갈린다는 실무 진술이다.
- 09-08 분업(스킬 = 무엇을, MCP = 할 수 있게)을 한 단계 더 밀고 간다. 09-27 "MCP → CLI + 스킬"과는 방향이 반대다. ⚠️ 화자 회사가 MCP gateway를 운영한다.

## 2026-10-17 — "표준은 있는데 다들 다른 버전을 따른다", 그리고 MCP gateway의 기능 ([[tech-bridge-tailscale-aperture-ai-without-lock-in]])

[[remy-guercio|Remy Guercio]]([[tailscale|Tailscale]]): *"there's a standard, but everybody follows a different version of that standard. Uh you know, you can tell exactly when an MCP server was built by exactly how they decided to do off[=auth]."*(13:05~13:14) 그는 이것을 *"a great uh you know, kind of archaeology lesson"*(13:18~13:20)이라 부른다. 대응은 auth를 게이트웨이에 모으고 일반 API를 MCP로 재노출하는 것이다(12:33~12:43). 바로 위 Runlayer 편에 이어 MCP gateway가 다시 나오는데, **기능(auth 주입·API → MCP 재노출·팀별 권한)이 발화된 것은 처음**이다 → [[ai-gateway]]

데이터 층을 MCP와 동일시하지도 않는다: *"this is MCP for a lot of people, but in reality it's, you know, CLI or APIs or really just any way that you get data"*(06:03~06:10). ⚠️ 벤더 발표.

## MCP tunnels — 인터넷에 내놓지 않는 MCP (2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-2]])

[[managed-agents|Claude Managed Agents]]에서 사내 데이터를 MCP로 노출하는 세 경로: ① MCP + 인증 vault ② *"If you don't want to expose your MCP to the internet, we have a feature called MCP tunnels which lets you create a tunnel from your um network into ours"*(33:37~33:49) ③ 고객 네트워크에 peer한 자체 호스팅 샌드박스. 09-01([[tech-bridge-claude-platform-agent-era]])의 *"MCP 터널(방화벽 뒤 MCP 서버 접근)"*과 같은 기능. 외부 메모리 공급자도 *"you would just build an MCP or a custom tool"*(30:44~30:48).

## 입문자용 정의 — 결정은 파일을 바꾸지 않는다 (2026-10-26 · [[tech-bridge-annie-wang-harness-four-designs]])

[[annie-wang|Annie Wang]](발췌): *"[The model] might decide, okay, I need to edit this file. But that decision doesn't change the file itself. A tool has to apply the edit (…) You can also connect tools through an MCP server (…) It gives your application a standard way to discover and call tools exposed by a server."*(01:48~02:13, 마지막 문장은 en-orig 기준)

## 2026-11-27 — *MCP 2.0*: 설명서 · 번호표 · 되묻기 · 따로 내는 창구 ([[tech-bridge-chase-ai-mcp-2-0-biggest-upgrade]])

[[chase-ai|Chase AI]]의 영상을 따라간 한국어 해설(3차 전달 — Anthropic 발표 글과 원본 영상은 미열람). [[anthropic|Anthropic]]이 MCP에 네 가지를 한꺼번에 더했고 Chase는 그 묶음을 *"This is basically MCP 2.0."*(00:22) 이라 부른다. ⚠️ 공식 버전 이름이 아니다.

해설은 MCP가 남긴 구멍 넷(*"설명서, 기다림, 안전장치, 채팅"*(02:39))에 넷을 하나씩 짝짓는다.

| 더해진 것 | 내레이션의 설명 | 상태 |
|---|---|---|
| Skills over MCP | *"이제 MCP 서버가 도구와 함께 스킬을 직접 실어 보냅니다."*(02:49~02:53) | 공개 베타 → [[mcp-skill-distribution]] |
| Tasks | *"오래 걸리는 일을 MCP 서버 뒤편에서 돌리는 기능입니다."*(03:33~03:36) 작업마다 상태(진행 중 · 입력 필요 · 완료 · 실패 · 취소)와 번호 — *"중간에 연결이 끊겨도 그 번호로 다시 상태를 물어볼 수 있습니다."*(04:25~04:29) | 발화 없음 |
| Elicitation | *"서버가 호출 도중에 멈추고 묻습니다."*(05:11~05:14) | 발화 없음 → [[mcp-elicitation]](신규) |
| File Uploads | *"PDF나 스프레드시트 이미지를 컨텍스트 창을 거치지 않고 서버로 바로 보냅니다."*(05:37~05:41) | *"넷 중 유일하게 아직 나오지 않았고 곧 배포됩니다."*(05:33~05:36) |

- 같은 방향으로 함께 열거된 것: 도구 검색 · *"서버를 늘리기 쉬운 상태 없는 규격, 대화 옆에 화면을 띄우는 MCP 앱까지."*(06:13~06:17) ⚠️ 이름만 나온다.
- 범위: *"네 기능 모두 열린 MCP 규격의 일부라 클라우드가 아닌 다른 호환 클라이언트에서도 돌아갑니다."*(07:35~07:40)[=Claude가 아닌] — 다만 *"네 기능 중 무엇을 쓸지는 서버마다 다릅니다."*(06:30~06:31) (데모의 GitHub MCP는 Tasks를 쓰지 않는다.)
- **CLI 논쟁의 세 번째 자료.** 위 09-27 절(*MCP → CLI + 스킬*)과 10-13 절(사망론 기각)에 이어, CLI 쪽에 있던 사람이 물러서는 장면이다: *"why would I even use MCPs when CLIs exist? It may be time to kind of rethink that because these MCP servers are getting way more robust and just from sort of the context wins alone, it might be worth it to start transitioning from CLIs to MCPs, or at least think about it."*(08:05~08:18) 해설은 배경을 이렇게 적는다 — *"올해 개발자들 사이에선 MCP 대신 CLI를 쓰자는 말이 돌았습니다."*(07:42~07:44)

⚠️ 구멍 넷 가운데 둘째(기다림)의 설명과 Tasks의 *번호표* 비유는 무캡션이다. 내레이션이 옮긴 발표 글 · 확장 문서 · 규격 문서의 문구는 원문과 대조하지 않았다. Chase의 근거(서버가 튼튼해졌다 · 컨텍스트 절약)에는 측정이 붙지 않는다.

## 2026-12-01 — *MCP는 죽었다* 에 대한 인정과 답 셋, 그리고 REST 대신 MCP를 요구하는 플랫폼 ([[tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to]])

[[rob-shocks|Rob Shocks]]의 영상을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발췌 자리 여섯 곳 약 2분 4초 — 영상의 24%가 무캡션. 원본 영상 · Anthropic 글 · 문서는 미열람).

- 정의와 지위: *"MCP는 AI가 바깥 서비스를 쓰게 해주는 연결 규격입니다."*(00:32~00:34) *"2년 전 엔트로픽이 공개했고 지금은 여러 회사가 함께 관리하는 공개 표준입니다."*(00:36~00:39)[=Anthropic]
- **반론**: *"여기서 반론이 나옵니다. MCP는 죽었다."*(03:31~03:33) *"도구 설명이 AI의 맥락을 너무 많이 잡아먹는다는 말입니다."*(03:34~03:36) **인정**: *"롭도 그 불만은 맞았다고 인정합니다. 모든 도구 설명을 맥락에 쏟아부으면 지저분하고 AI가 헷갈리기도 했으니까요."*(03:38~03:44)
- **바뀐 것 셋**(내레이션 열거): 코드 모드 — *"엔트로픽이 작년에 낸 연구에서 15만 토큰이 2,000 토큰으로 줄었습니다."*(03:48~03:51)[=Anthropic] · 점진적 공개 — *"MCP 규격 제안서 2,640번이 이 방식을 정했습니다."*(04:03~04:05) · 툴 서치 — *85% 넘게* (→ [[deferred-tool-context]])
- 공개 규격: *"이 기능들은 MCP 공개 규격에 들어갑니다. 지원하는 서버라면 클라우드가 아닌 다른 AI에서도 똑같이 돌아갑니다."*(01:05~01:10)[=Claude가 아닌]
- 규모: *"SDK 다운로드는 한 달에 7억 번이 넘습니다. 유행으로 끝날 것 같지는 않습니다."*(07:51~07:55) ⚠️ 출처는 캡션에 없다. 앞 문장 *"MCP는 이번 달로 두 달입니다."*(07:49) 의 *두 달* 은 판독하지 못했다(*두 돌* 로 읽힐 만하나 더빙은 *two months*).
- **플랫폼이 요구한다**: *"롭이 튼 얘가 구글 워크스페이스입니다."*(07:56~07:57)[=롭이 든 예가] *"내년 2월 1일부터 AI 에이전트는 레스트 API 대신 MCP를 쓰라고 요구합니다."*(07:59~08:02)[=REST API] *"레스트를 직접 부르는 에이전트는 막히는 건 아니지만 사용 한도가 기본 등급에 묶입니다."*(08:04~08:07)

위 11-27 절이 *CLI 쪽에 있던 사람이 돌아서는 장면* 이었다면 이 절은 **불만이 옳았다고 인정한 뒤의 답** 이고, 새 자료는 마지막 줄이다 — 채택이 사용자의 선택이 아니라 플랫폼의 사용 한도로 밀린다. → [[standards-as-market-makers]] ⚠️ Google Workspace의 정책은 내레이션 발화 그대로이고(*내년 2월 1일* = 2027-02-01로 읽힌다) 설명란의 안내 문서를 위키는 열지 않았다.

## 2026-12-22 — Netflix: 기존 API 위에 MCP 한 층, 그리고 *스위치만 켜면* 생기는 모호함 ([[tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts]])

한국어 해설(내레이션 전달, 발표 원음은 끝 문장 하나만 캡션에 있다 — 발췌 자리 다섯 곳 약 2분 31초 — 영상의 25%가 무캡션, 원본 발표 `CPFzXqnxIfk` 미열람).

- *"지금은 데이터베이스 위에 MCP가 올라갑니다."*(01:13~01:15) *"그 위에서 에이전트 하나가 여러 부서의 데이터를 한꺼번에 읽습니다."*(01:20~01:21)
- *"넷플릭스는 팀마다 MCP를 새로 만들게 하지도 않았습니다."*(01:24~01:25) *"기존 API 위 계층에 MCP를 하나 얹어 기본 커넥터로 한꺼번에 열었습니다."*(01:25~01:29)
- 값: *"MCP 덕에 정보를 여는 값은 싸졌지만 누구 답이 기준인지는 정한 적이 없습니다."*(03:07~03:11)
- 처방 하나: *"새 MCP 서버가 나가기 전에 기존 목록과 겹치는지 보는 검사를 CI에 넣습니다."*(09:37~09:41)

연결이 싸진 것 자체가 새 문제를 만든다는 보고다 — 겹치는 커넥터가 둘 다 맞는 답을 가지면 에이전트는 하나를 말없이 고른다. → [[silent-tool-choice]]

## 2026-12-22 — 원천 시스템마다 MCP를 꽂는 *안티패턴* : 탓할 것은 규약이 아니라 뒤에 붙은 도구 ([[tech-bridge-george-fraser-dont-connect-everything-warehouse-context]])

[[fivetran|Fivetran]] CEO [[george-fraser|George Fraser]]의 발표를 따라가는 한국어 해설(내레이션 전달, 발표 원음 인용 0 — 발췌 자리 여섯 곳 약 2분 52초 — 영상의 25%가 무캡션. 원본 발표 `sMkeP2FQWbc` · Fivetran 문서는 미열람).

- **안티패턴**: *"MCP는 AI의 외부 도구를 꽂는 연결 규격인데 AI 비서에 세일즈포스 MCP, 지라 MCP, 슬랙 MCP를 하나씩 꽂는 거죠."*(02:14~02:21) *"그는 이게 직관에 어긋나지만 잘 안 된다고 말합니다."*(02:26~02:28)
- 까닭(캡션에 남은 둘): *"세일즈포스는 SOQL이라는 자기만의 SQL 방언을 쓰고 지라의 JQL은 방언 축에도 못 낀다고 그는 농담합니다."*(03:15~03:20) *"그리고 시스템이 다 따로라 서로 조인할 수가 없습니다."*(03:24~03:26) ⚠️ 첫 번째 까닭(02:33~03:11)은 무캡션.
- **규약은 무죄**: *"그는 MCP 자체를 탓한 게 아니라고 짚습니다. MCP는 도구를 잇는 규약일 뿐이고 문제는 그 뒤에 붙은 도구들이었다는 겁니다."*(04:25~04:31) Fivetran 자신은 *"셋 다 같은 MCP 서버를 거쳐 같은 빅쿼리 웨어하우스에 붙습니다."*(04:16~04:18)[=BigQuery]

[[mcp-toolbox-for-databases]]가 서버를 *가드레일의 자리* 로 본 것에 이어, 이 절은 서버 **뒤에 무엇을 둘지** 를 묻는다 — 답은 정리된 웨어하우스와 그 안의 지도다. → [[warehouse-as-agent-context]] ⚠️ 당사자(커넥터 회사)의 처방이다.
