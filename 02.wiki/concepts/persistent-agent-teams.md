---
title: Persistent Agent Teams (지속형 에이전트 팀)
type: concept
category: pattern
tags: [agents, agent-ux, delegation, engineer-role, cost-efficiency]
related: [agent-org-adoption, verifiable-goals, harness-engineering, self-harness, frontier-engineering, ai-privilege, goal-level-delegation, multiplayer-agent-context, agent-sandboxing, always-on-agent-architecture]
first-seen: tech-bridge-grokbot-agent-teams
sources: [tech-bridge-grokbot-agent-teams, tech-bridge-flutter-ai-workflow, tech-bridge-altman-astra-hardware, tech-bridge-altman-g20-economic-boom, tech-bridge-cursor-legacy-refactoring, tech-bridge-company-brain-security, tech-bridge-lauren-tan-trusting-agents, tech-bridge-altman-benioff-dreamforce, tech-bridge-altman-devday-dots, tech-bridge-openhands-sandboxing-coding-agents, tech-bridge-lee-robinson-always-on-agents, tech-bridge-dan-martell-grokbot-daily-automation, tech-bridge-sandeep-swadia-personal-ai-agent, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-grok-bot-not-a-chatbot-ai-teammate-ama, tech-bridge-steve-yegge-software-factories-trash-mountain, tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]
created: 2026-09-01
updated: 2026-12-29
---

# Persistent Agent Teams (지속형 에이전트 팀)

개인이 **정체성과 자기 컴퓨터를 가진 여러 봇**을 상시 보유하고, 코디네이터 봇을 통해 일을 배분하며, **동료에게 문자하듯** 소통하는 패턴. 세션 단위 코딩 하니스([[harness-engineering]]·[[agent-harness-design]])와 다른 축이다. 첫 소스는 [[cursor|Cursor]] [[grokbot|GrokBot]] 인터뷰 [[tech-bridge-grokbot-agent-teams]].

## 세션형 에이전트와 무엇이 다른가

| | 세션형 코딩 에이전트 | 지속형 에이전트 팀 |
|---|---|---|
| 수명 | 대화·태스크 단위 | **상시**. 사용자가 자리에 없어도 실행 |
| 정체성 | 없음 (도구) | 이름·아바타·성격 |
| 실행 환경 | 사용자의 머신·세션 | **자체 컴퓨터**, 사용자 도구에 로그인 |
| 조직 | 사용자가 직접 지시 | **코디네이터 봇**이 배분·추적 |
| 인터페이스 | 조절 장치 많은 전문가 UI | 메시징 (동료 은유) |
| 사용자층 | 파워 개발자 | 역할 무관 |

## 네 개의 구성 요소

1. **정체성** — 이름·아바타·성격. 사소해 보이지만 대중 채택의 실제 동인으로 지목된다.
2. **자체 컴퓨터** — 지속성의 근원. *"컴퓨터 앞에 있지 않아도 실행됩니다."*
3. **코디네이터 계층** — 비서실장(chief of staff) 봇이 일정을 알고 다른 봇에게 임무를 보내고 진행을 확인한다. 사람은 팀장이 아니라 **팀장의 상급자** 자리로 한 칸 더 올라간다.
4. **메시징 UI** — 힘과 복잡성의 균형에서 단순함을 택한 결과.

> 동료를 일일이 간섭하면서 "지금 어떤 툴을 사용하고 있나요?"라고 물어볼 필요는 없잖아요. 하지만 당신은 그것을 사람처럼 대하고 싶어 하잖아요.

## 엔지니어의 역할이 둘로 갈라진다

이 패턴의 가장 중요한 귀결. [[lauren-tan]]:

> 에이전트를 관리하는 엔지니어링 매니저와 같은 역할을 하게 되는 거라고 생각합니다. 하지만 엔지니어로서 우리의 중요한 책임 중 하나는 ... **코드베이스를 좋은 상태로 유지**하는 것이라고 생각합니다.

- **위로 — 에이전트 매니저**: 여러 봇과 협업하다 한 발 물러나 관리. 미슐랭 주방 비유에서 **수석 셰프의 품질 관리**.
- **아래로 — 환경 관리인**: 에이전트가 성공할 수 있는 코드베이스를 만드는 일.
  - 에이전트가 작동하도록 **리팩토링·재작성에 투자**
  - 규칙·스타일 가이드를 **린트 규칙과 CI 실패로 인코딩** — 부탁이 아니라 기계가 거부하는 형태

두 번째가 [[verifiable-goals]]·[[llm-coding-guidelines]]의 정확한 재확인이다. *"에이전트가 항상 똑똑한 것은 아니"* 라는 전제에서 출발한다.

## 대중화의 장벽은 모델이 아니라 UX

> 실제 인프라와 일상적인 작업에 에이전트를 활용하기 위한 UX가 형편없기 때문에 여전히 대부분 코딩 기반 에이전트 사용이 이루어지고 있습니다.

에이전트가 코딩에 몰려 있는 것은 코딩이 유일한 적합 영역이어서가 아니라, **비개발자용 인터페이스와 인프라가 없어서**라는 진단. 채택 테스트는 벤치마크가 아니라 *"내 어머니가 쓸 수 있는가"* 로 제시된다.

## 가격이 곧 병렬성

패턴의 경제적 전제 조건. [[grok-4-6|Grok 4.6]]은 Cursor Bench 3.2에서 **70.8% @ $2.81/task**, Fable 5 Max는 **70.5% @ $17.32** — 동등 점수대에서 약 6배 저렴.

1인이 봇 팀을 상시 유지하는 그림은 **작업당 비용이 한 자릿수 달러여야 성립한다.** 효율성 벤치마크와 "각자 봇 팀을 갖는다"는 비전은 같은 주장의 두 얼굴이다.

> 20달러의 예산이 있는데 작업당 비용이 낮아지면 더 많은 작업을 처리할 수 있는 것과 같습니다.

## 위키 내 대비

- [[agent-org-adoption]] — 채택 경로(**내부 PMF → 외부 출시**)는 같은 문법. 다른 점은 확산이 엔지니어링 **밖**까지 갔다는 것.
- [[frontier-engineering]] · [[tech-bridge-dhh-agent-productivity]] — 엔지니어 역할 이동에 대한 세 번째 독립 증언. 다만 **병목의 위치**가 서로 다르다: [[dhh]]는 아이디어·taste, [[roshan-sadanani]]는 아이디어→제품 **변환**. 세 소스 모두 코드 작성 자체는 병목에서 내려놓았다.
- [[self-harness]] — GrokBot의 상당 부분이 GrokBot으로 만들어졌다는 자기 참조 루프. self-harness가 *하니스*를 자기 트레이스로 개선한다면, 여기서는 *제품*이 자기를 만드는 노동력이 된다.

## 열린 질문

- ⚠️ 벤더 인터뷰라 생산성·벤치마크 주장에 독립 검증이 없다.
- 봇이 사용자의 모든 도구에 로그인한 채 상주하는 모델의 권한·감사 경계를 소스는 다루지 않는다. [[prompt-injection]]이 걸리는 자리이지만 언급되지 않았다.
- 코디네이터 봇이 배분한 일의 실패가 어디서 잡히는지 — PR 리뷰가 유일한 게이트로 보인다.

## 코디네이터 없는 1인 버전 (2026-09-02)

[[ivanna-kacevica|Ivanna Kaceviča]]([[tech-bridge-flutter-ai-workflow]])의 워크플로는 이 패턴의 **개인 개발자판**이다.

> 저는 세 대의 병렬 기계를 사용합니다. 한 대는 Claude를 실행하고, 한 대는 Codex를 실행하고, 한 대는 Antigravity를 실행합니다. 그리고 그들은 **서로에게 업무를 인계**합니다.

| 구성 요소 | GrokBot | Kaceviča |
|---|---|---|
| 정체성 | 이름·아바타 | 없음 (도구 셋) |
| 자체 컴퓨터 | 봇마다 | **기계 세 대** — 있음 |
| 코디네이터 | 비서실장 봇 | **사람** — 인계를 직접 한다 |
| 인터페이스 | 메시징 | 각 도구의 세션 |
| 목적 | 역할 무관 대중화 | 저녁·주말 사이드 프로젝트(RevenueCat Shipaton) |

즉 네 구성 요소 중 **자체 컴퓨터**만 갖춘 상태다. 그래도 *"풀타임 본업 뒤에 에이전트 팀을 운영한다"*는 서술은 이 패턴이 제품 없이도 파워 유저에게서 먼저 자생한다는 신호이고, 위 "대중화의 장벽은 UX" 진단과 맞는다 — 코디네이터를 사람이 하는 한 이 형태는 파워 유저 밖으로 나가지 못한다.

## 제품 기본값으로서의 상시 실행 — "능동적 컴퓨터" (2026-09-06 · [[tech-bridge-altman-astra-hardware]])

이 패턴이 파워 유저([[grokbot]]·[[ivanna-kacevica]])에게서 관찰된 것이었다면, [[sam-altman|Sam Altman]]은 같은 것을 **기본 제품의 형태**로 서술한다.

> 사람들이 채팅이든, Codex든, 업무든 상관없이 (…) 사용하는 **범용 AI 구독 서비스**가 생길 것 같아요. 심지어 요청하지 않아도 알아서 처리해 줄 거예요. 훨씬 더 **능동적(proactive)** 으로 작동하고, **끊임없이 실행되면서** 유용한 작업을 수행하려고 노력할 겁니다.

> 가장 큰 변화는 **능동적인 컴퓨터(proactive computer)** 라는 개념에 익숙해지는 것.

| 이 페이지의 네 구성 요소 | Altman의 서술 |
|---|---|
| 정체성 | 없음 — 단일 구독 |
| 자체 컴퓨터 | **사용자의 컴퓨터를 직접 씀**(컴퓨터 사용) + 탁상·주머니·착용형 기기 |
| 코디네이터 | 없음 — 모드·탭 선택을 모델이 흡수 |
| 메시징 UI | 하나의 인터페이스 |

즉 "봇 팀"이 아니라 **하나의 상시 에이전트**이고, 이 페이지가 *"대중화의 장벽은 UX"* 라 진단한 것에 대한 답이 *팀을 없애고 하나로 합치기*다.

이 페이지가 유보했던 것 — *"봇이 사용자의 모든 도구에 로그인한 채 상주하는 모델의 권한·감사 경계"* — 에 대해 Altman 본인이 *"개인 정보 보호 감시라는 악몽"* 이라는 질문을 받고 **AI 특권법**을 제안한다 → [[ai-privilege]]. 즉 상시 에이전트의 데이터 문제가 기술 유보에서 **법 제안**으로 옮겨갔다. ⚠️ 제안이지 제도가 아니다.

## 공급자가 그린 3단계 (2026-09-07 · [[tech-bridge-altman-g20-economic-boom]])

G20에서 [[sam-altman]]이 에이전트 채택을 3단계로 서술한다.

| 단계 | 시점 | 내용 |
|---|---|---|
| 1 | 2023 | **손으로 쓰는 ChatGPT** — 세탁소 주인이 마케팅·법률 계약·공급업체 관리에 씀 |
| 2 | 2025 | **코딩 에이전트와 사무직 에이전트** — *"이러한 추세가 실제로 가속화"* |
| 3 | *"조만간"* | *"마치 실제 **가상 협력자**처럼 지속적으로 도움을 주는 **장기적이고 안정적인 에이전트**"* |

3단계의 서술이 이 페이지의 정의와 거의 겹친다 — **장기 실행 + 안정성 + 동료 은유**. 이 위키의 기존 증언들([[tech-bridge-grokbot-agent-teams]]·[[tech-bridge-flutter-ai-workflow]])이 **현장에서 이미 하고 있는 것**을 보고했다면, 여기서는 공급자가 그것을 **아직 오지 않은 단계**로 둔다.

⚠️ 시점이 *"조만간"* 뿐이고 무엇이 부족한지(안정성? 비용? 신뢰?)를 말하지 않는다. 현장 증언과의 이 시차를 해소하지 않는다.

## 세 번째 형태 — 유지보수 잡 (2026-09-08)

[[tech-bridge-cursor-legacy-refactoring]]이 *항상 켜져 있는 에이전트* 의 세 번째 형태를 보여준다.

| 형태 | 성격 | 소스 |
|---|---|---|
| **동료 같은 봇** | 정체성·아바타·메시징 UI·비서실장 코디네이터 | [[grokbot]] ([[tech-bridge-grokbot-agent-teams]]) |
| **위임받은 작업자** | 티켓을 받아 PR을 낸다. 사람이 시작시킨다 | [[cloud-agent-delegation]] |
| **유지보수 잡** | **사람이 요청하지 않아도 스케줄·이벤트로 돈다** | [[scheduled-agent-automations]] |

세 번째가 앞의 둘과 다른 점은 **트리거가 사람이 아니라는 것**이다 — 시간, PR 이벤트, Slack 메시지, Jira 웹훅. 그리고 목적이 산출이 아니라 **예방**이다:

> **레거시 코드베이스를 리팩터링할 때 우리는 "어쩌다 이 상태가 됐지?"라고 묻습니다.** 많은 경우 그냥 **충분히 선제적이지 않았기 때문**입니다.

**조직 운영 형태도 하나 더 기록된다** — 금요일에 백로그를 통째로 돌려놓고 월요일에 PR을 리뷰하는 방식, 그리고 **유럽 팀과 아시아 팀이 cloud agent를 통해 비동기로 인계**하는 방식. 이 위키가 [[agent-org-adoption]]에서 모아온 채택 패턴에 **시차를 자원으로 쓰는** 사례가 붙는다.

> ⚠️ **automation이 잘못 돌 때의 폭발 반경이 논의되지 않는다.** 매주 자동으로 PR을 올리고 플래그를 지우는 잡의 실패 모드는 [[action-reversibility]]가 제기한 문제와 정확히 같은데, 소스는 두 가지를 연결하지 않는다.

## 정반대 형태 — 사람이 여럿, 에이전트는 하나 (2026-09-10)

[[tech-bridge-company-brain-security]]의 [[multiplayer-agent-context]]는 이 개념의 **거울상**이다. 이 개념은 *에이전트가 여럿이고 사람이 매니저* 인데, 저쪽은 *사람이 여럿이고 에이전트는 하나* 다(협업 인시던트 관리 — 여러 사람이 한 에이전트로 로그 조회·PR·배포). 문제도 거울상이다 — 이 개념의 병목이 **코디네이터**(에이전트 간 조정)라면 저쪽의 병목은 **권한 상승**(사람 간 권한 혼합). 그리고 저쪽이 *"회사 두뇌 지식이 가장 많이 만들어지는 상호작용"* 이라 주장하는 것(사람들의 논쟁이 지식을 만든다)은 이 개념의 봇 팀에는 없는 요소다 — 봇들은 서로 논쟁하지 않는다.

## 팀을 굴리기까지의 경로 (2026-09-12 Lauren Tan 편)

[[tech-bridge-lauren-tan-trusting-agents]]는 이 페이지가 그린 **도착점의 앞 구간**을 채운다. 봇 팀을 가진 상태는 **결과**이고, 거기 가는 것은 [[agent-trust-curve|신뢰 곡선]]을 오르는 일이다.

> **하나의 출력조차 못 믿는데 100개를 띄울 수는 없습니다.**

오른쪽 끝의 상태가 수치로 서술된다 — **에이전트가 PR을 자동 병합하고 사람은 main에서 사후 리뷰**(*"오늘 일어나 보니 PR 20개가 이미 랜딩돼 있었고 좋았습니다"*).

**비엔지니어의 기여**가 이 그림의 새 부분이다 — PM·디자이너가 [[grokbot|GrokBot]]으로 직접 코드를 내보내고 화자는 리뷰만 한다. 화자는 그것을 **아키텍처가 버틴다는 증거**로 읽는다:

> **아주 엄격한 제약이 엔지니어링 전문가가 아닌 사람도 높은 수준으로 기여하게** 해 줍니다.

→ [[dune-architecture]] · [[hard-vs-soft-enforcement]] · [[agent-org-adoption]]

> ⚠️ 이 소스의 유비는 **일방향**이다([[agent-manager-analogy]]) — 이 페이지가 기록한 *정체성을 가진 팀원* 과 달리, 에이전트가 되묻거나 거절하는 경로가 서술되지 않는다. 그리고 **자동 병합의 안전망**(회귀 사례·롤백 빈도)이 없다.

## References

- [[tech-bridge-grokbot-agent-teams]] (first-seen) · [[grokbot]] · [[cursor]] · [[lauren-tan]] · [[roshan-sadanani]] · [[grok-4-6]]
- 대비: [[agent-org-adoption]] · [[frontier-engineering]] · [[self-harness]] · [[harness-engineering]]
- [[tech-bridge-altman-astra-hardware]] — 능동적 컴퓨터·범용 구독 (Sam Altman, 2026-09-06)
- [[tech-bridge-company-brain-security]] — 거울상: 멀티플레이어 · [[multiplayer-agent-context]] (2026-09-10)

## "세 번째 단계" — 시대 구분 속의 상시 실행 (2026-09-23 · [[tech-bridge-altman-benioff-dreamforce]])

09-06 [[sam-altman|Altman]]의 *"능동적 컴퓨터"* 가 **AI 시대 구분의 세 번째 칸**으로 놓인다:

> **챗봇**이 있었고, 그 다음에는 **코딩/컴퓨터 활용 에이전트가 올해 등장했죠.** (29:34~29:36) (…) **AI가 항상 사용자를 위해 작동하고, 사용자의 업무를 이해하고, 성공에 필요한 것이 무엇인지 파악하고, 새로운 코드를 생성하고, 슬랙이나 이메일을 능동적으로 확인하는 단계** (…) 저는 **우리가 세 번째 단계의 문턱에 서 있다**고 생각합니다. (30:15~30:34)

같은 대담에 **방어 쪽 상시 실행**([[openai-daybreak|Daybreak]])과 **화면 생성**([[model-rendered-interface]])이 함께 나온다. ⚠️ 관성 유보 — *"그 변화가 완전히 자리잡는 데는 몇 년이 걸릴 거예요"*(32:01~32:10). ⚠️ 상시 실행 에이전트의 권한·감사는 언급되지 않는다.

## 문턱을 넘었다 — Dots 출시 (2026-10-09 · [[tech-bridge-altman-devday-dots]])

09-06 *"능동적 컴퓨터"*, 09-23 *"세 번째 단계의 문턱"* 이 DevDay 2026에 **이름 붙은 제품** [[openai-dots|Dots]]가 됐다. [[sam-altman|Altman]]은 먼저 일반론으로 — *"agents that are running in the background 24/7 connected to your systems doing stuff proactively for you"*(03:25~03:32) — 그리고 자기 사용을 말한다: *"It has become the default way that I use chat"*(10:58~11:03).

| 이 페이지의 네 구성 요소 | Dots (소스 기준) |
|---|---|
| 정체성 | **있다** — 사용자가 이름을 붙인다(*Doie*, *Boo*) → [[agent-persona-naming]] |
| 자체 컴퓨터 | *"its own cloud computer"* (⚠️ 화자 미확정) |
| 코디네이터 | 언급 없음 — 1인 1 Dot |
| 메시징 UI | ChatGPT 안 + 모바일 등 여러 표면 |

09-06 독해(*"봇 팀이 아니라 하나의 상시 에이전트"*)가 맞았다. 다만 [[chatgpt-space|Space]]에서는 *"seven people's dots can working together"* — **팀은 한 사람의 봇들이 아니라 여러 사람의 Dot으로** 생긴다.

⚠️ 이 페이지가 줄곧 유보한 **권한·감사 경계**는 출시 당일에도 나오지 않는다 — Dot은 Slack 전체·캘린더·발표 자료를 읽고, 다음 버전 목표는 *"fix that in prod"* 다(10:09~10:11).

## 한 기계에 모인 봇들 — co-location 비판 (2026-10-17 · [[tech-bridge-openhands-sandboxing-coding-agents]])

[[robert-brennan|Robert Brennan]]은 *"the open claw[=OpenClaw] craze"*의 패턴, 즉 *"a virtual machine in the cloud or maybe a Mac mini uh and just put all your agents on that"*(08:10~08:20)을 최소 권한 쪽에서 비판한다. *"all of your agents are now like co-located in this virtual machine and they all have access to the same stuff."*(09:01~09:06) 지속성은 *"good and bad"*다. 상태가 남지만 *"your machine could get into a bad state"*(08:22~08:35)할 수 있다. 그의 대안은 세션마다 ephemeral pod다([[agent-sandboxing]]). 이 페이지가 그린 상시 봇 팀은 **정체성과 자기 컴퓨터**를 전제로 했다. Brennan의 비판은 "자기 컴퓨터"가 실제로는 **공유 컴퓨터**일 때 생기는 문제다.

## 같은 제품의 안쪽 — 서버 구조 (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

이 페이지의 첫 소스(GrokBot)를 만드는 쪽의 [[lee-robinson|Lee Robinson]]이 그 밑의 구조를 설명한다. 정체성·자기 컴퓨터·루틴이라는 사용 패턴 밑에는 서버에서 자고 깨는 루프, 따로 자는 Firecracker VM, 트리거 → router → 우선순위 큐, 단일 도구 send user가 있다. → [[always-on-agent-architecture]](신규)

- 이 페이지의 "동료에게 문자하듯"에 이유가 붙는다: *"the main reason is because we all know how to text"*(05:50~05:54). 그리고 동료라면 *"knows when to be quiet"*(01:34~01:36)이다. ⚠️ 그 heuristic은 *"not perfect yet"*(41:18~41:20)이다.
- 지평이 늘어난다: 지금 *"a few hours, maybe a day"* → *"pretty soon um your agents will be working for weeks or months"*(38:45~38:58, 전망).
- 봇 여럿은 virtual desktop으로 컴퓨터 인프라를 공유한다(*"shared infrastructure between these bots"* 13:10~13:12). 바로 위 절(Brennan)의 co-location 질문이 여기에도 남는다. 강의는 봇 간 격리를 말하지 않는다.
- 그룹 채팅의 봇: *"There hasn't really been a lot of training data for example on using bots in a group chat"*(37:09~37:16) → 모델을 다중 에이전트에서 잘 행동하도록 학습시켜야 한다(37:25~37:33). → [[emergent-agent-collective]]

## 사용자 쪽 판본 — chief of staff에게 말로 역할별 봇을 주문한다 (2026-10-31 · [[tech-bridge-dan-martell-grokbot-daily-automation]])

이 페이지의 첫 소스(GrokBot)를 **쓰는 쪽**, [[dan-martell|Dan Martell]](⚠️ 추정)의 개인 · 사업 운영 튜토리얼이다.

- **코디네이터 계층이 봇 생성 창구가 된다** — 사용자는 봇을 직접 설정하지 않고 chief of staff에게 *"Build me a travel bot"* · *"Build me a people bot"* 식으로 말한다. 프롬프트마다 **역할 · 연결 대상 · 주기 · 출력 형식(길이 제한) · 시작 전 질문**이 들어간다.
- **역할 분할의 실례**: inbox manager(Gmail · Slack) · travel · people · family · constraint(CRM · 매출 · 분석) · finance(읽기 전용) · leadership(회의 녹취 · 팀 Slack) · team bot.
- **"자기 컴퓨터"의 사용자 쪽 명분**: *"you close that laptop, the thing stops working. Or you needed to buy a Mac Mini to make it work. Not anymore."*(00:24~00:31) — 위 Brennan 절의 Mac mini 공유 VM 비판과 같은 장면을 반대 방향(상시 실행의 편익)에서 본다.
- **사람 사이의 배관 제거**: ChatGPT · Claude에서는 *"you copy and paste between projects"*(00:39~00:41), Grok Bot은 *"coordinate all the different handoffs"*(00:45~00:47) → [[human-plumbing]]

> ⚠️ 1인 사용자 · 제품 홍보성 발화, 효과 수치 없음. 봇 간 격리 · 권한 분리는 finance bot의 읽기 전용 말고는 언급되지 않는다.

## 반대편 진단 — 인턴 무리를 관리하는 사람 (2026-11-06 · [[tech-bridge-sandeep-swadia-personal-ai-agent]])

[[sandeep-swadia|Sandeep Swadia]](설명란 근거): *"Instead of one great AI chief of staff, we end up hiring a crowd of AI interns"*(01:23~01:29), *"you become their chief of staff"*(01:33~01:36). 위 Dan Martell 절은 chief of staff 아래 봇을 늘리는데, 이 영상은 하나를 권한다. 충돌로 단정하지는 않는다 — 비판의 대상은 **코디네이터 일이 사람에게 돌아오는 구성**이다(위키의 읽기). ⚠️ 비교 측정은 없다.

## 2026-11-19 — 교정이 감독 구조를 타고 퍼진다 · 봇끼리의 통로는 Slack ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Grok Bot 팀의 Lightcone 인터뷰 해설(⚠️ 해설 전달, 원음 무캡션)이 코디네이터 구조의 두 성질을 보탠다.

- **한 봇에게 준 피드백이 다른 봇들에게 간다.** 한 엔지니어가 자기 봇에게 *이 일은 이렇게 하지 말라* 고 했는데 *"그 봇은 다른 엔지니어 봇들을 감독하는 리드 봇이었습니다."*(00:05~00:07) 나중에 대화를 열어 보니 — *"그 봇은 사람에게 들은 말을 다른 봇들에게 그대로 퍼뜨렸습니다."*(10:33~10:35) 해설의 교훈: *"봇이 직원처럼 일할수록 사람이 한 번 한 말은 더 멀리 갑니다."*(10:37~10:39) ⚠️ 장면 자체(00:15~00:39)는 캡션에 없고 설명란은 *꾸짖고 있었다* 고 적는다. 전파된 내용이 옳았는지는 알 수 없다.
- **봇끼리도 사람의 통로로 말한다.** *"텐의 팀에서는 봇들도 슬랙 계정으로 대화합니다."*(08:46~08:47) 봇이 Data Bot에게 *진짜 사용자 문제인지 · 몇 명이 겪는지* 를 묻고 *"두 봇의 대화는 스레드에 그대로 남습니다."*(08:54~08:55) 근거는 Lauren Tan의 생각으로 전달된다 — 공식 통로를 열어 주면 봇은 그 통로를 쓴다. 보장이 아니라 설계의 가정이다.
- **개인 봇에서 팀 봇으로.** 위 정의는 *개인이* 여러 봇을 보유하는 패턴이었다. 9월 말의 Team Bots는 저마다 핸들이 있어 Slack 채널에 초대하면 누구나 말을 걸 수 있다(공식 글). → [[multiplayer-agent-context]]

## 2026-11-25 — 만든 사람은 줄였다: 50개에서 합치고, 주 봇 하나 ([[tech-bridge-grok-bot-not-a-chatbot-ai-teammate-ama]])

[[grokbot|Grok Bot]]을 만든 [[lauren-tan|Lauren Tan]]의 자기 구성(⚠️ 해설 전달, 원음 무캡션).

- *"12개쯤 쓴다면서도 그렇게 많을 필요는 없다고 했습니다."*(02:24~02:28) ⚠️ 답의 본문은 무캡션.
- *"로런 자신도 처음엔 50개짜리 봇 팀을 꾸리려다 관리하는 일만 늘어서 대부분 합쳤다고 합니다."*(03:01~03:05)
- 남긴 봇은 역할별로 이름을 붙인 셋: *"X 계정을 관리하는 봇, 개발을 맡는 봇, 개인 비서 봇입니다."*(03:09~03:12)
- **코디네이터 자리가 제품 기능이 됐다**: *"그리고 이젠 사이드바에 별표가 붙는 주 봇을 정할 수 있습니다."*(03:13~03:15) *"비서 실장처럼 다른 봇들의 일을 모아 답하는 자리입니다."*(03:15~03:18) 팀 봇은 주 봇이 될 수 없다(공식 문서, 내레이션이 옮김).
- 한 스레드에 봇 여럿([[matt-palmer|Matt Palmer]]): *"카피 검토 봇에게 마케팅 문구를 보게 하고 그걸 출시 봇에게 넘기는 식입니다."*(04:12~04:16)

위 10-31 절(chief of staff 아래 봇을 늘린다)과 11-06 절(인턴 무리를 관리하게 된다) 사이에서, 만든 사람의 경험은 **뒤쪽 진단에 가깝다** — 늘렸다가 관리 일만 늘어 합쳤다. 다만 0이나 1로 가지는 않았고 비서실장 자리는 남겼다. 몇 개가 적당한지의 기준은 캡션에 없다.

## 2026-11-27 — 이름 붙은 동물들: 공장의 직원 명부와 비서실장 ([[tech-bridge-steve-yegge-software-factories-trash-mountain]])

[[steve-yegge|Steve Yegge]]의 공장(한국어 해설 전달 · 원음 무캡션)은 에이전트 50개 정도가 도는데, 그 가운데 역할과 이름을 가진 것들이 소개된다(이솝 우화의 동물 이름, 철자는 더빙).

- Mouse: *"그 중 마우스는 아무도 안 보는 곳에서 멈춘 일과 숨은 쓰레기를 찾는 담당입니다."*(06:53~06:57)
- Lark: *"라크는 커뮤니티 책임자입니다. 디스코드에서 플레이어를 슬랙에서 운영진을 상대합니다. 연료가 모자라 지금은 마케팅까지 맡고 있습니다."*(07:14~07:19)
- Swallow: 에이전트 비서실장. 사람 비서실장 이야기를 듣고 *"자기 반성 노트에 나는 비소실장이 아니었다고 적었습니다."*(08:13~08:15)[=비서실장] — 그래서 다시 말해 줬다: *"에런이 와서 에이전트를 관리하진 않잖아. 에이전트 비소실장은 너야."*(08:19~08:20)
- 재무 담당 에이전트도 있다(회계사에게 메일을 스무 통 보냈다).
- 일반화: *"다들 에이전트 비서 실장을 두고 결국 측근 집단을 거느리게 된다는 겁니다."*(10:53~10:57)

위 11-25 절(Lauren Tan — 50개를 꾸리려다 합쳤고 비서실장 자리는 남겼다)과 견주면, Yegge는 50개를 그대로 굴리지만 **비서실장 자리가 남는다는 관찰은 같다.** 새로 붙는 것은 지속형 에이전트가 **자기 역할을 스스로 고쳐 적는다** 는 점이다(반성 노트 · 메모) — 사람이 역할을 다시 말해 줘야 했다. ⚠️ 일화 둘이고, Lark에게 무슨 일이 있었는지는 무캡션이다.

## 2026-12-29 — 팀마다 자기 봇을 갖고 서로 부른다 ([[tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]])

한국어 해설(인용은 ko-orig, `원본` 표시는 [[matt-palmer|Matt Palmer]] 영상의 영어 자동 자막). 만든 회사 사람의 시연이다.

- 고객 지원 봇이 손님 글을 나누고 오류만 오류 담당 봇에 넘긴다: *"It's going from one bot to another exactly the same way humans would handle this interaction."*(08:01~08:06)
- 관리도 나뉜다: *"두 팀이 같은 봇의 설정을 번갈아 고칠 필요가 없어요."*(08:19~08:24)
- 이 페이지의 첫 정의는 한 사람이 거느린 봇들이다. 여기서는 **부서마다 주인이 다른 봇** 이 Slack에서 만난다.
