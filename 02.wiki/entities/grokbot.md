---
title: GrokBot
type: entity
category: product
tags: [persistent-agents, messaging-ui, agent-teams, cursor]
sources: [tech-bridge-grokbot-agent-teams, tech-bridge-cursor-legacy-refactoring, tech-bridge-lauren-tan-trusting-agents, tech-bridge-lauren-tan-2000-prs, tech-bridge-lauren-tan-agent-dev-workflow, tech-bridge-lauren-tan-pocock-podcast-full, tech-bridge-lee-robinson-always-on-agents, tech-bridge-jediah-katz-harness-whats-left, tech-bridge-anthropic-fold-subagents-into-skills, tech-bridge-dan-martell-grokbot-daily-automation, tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-lauren-tan-agents-merge-own-prs, tech-bridge-lauren-tan-all-code-is-slop, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-grok-bot-not-a-chatbot-ai-teammate-ama, tech-bridge-lauren-tan-restate-in-own-words-skills, tech-bridge-elon-musk-tim-pool-from-doing-to-directing, tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]
created: 2026-09-01
updated: 2026-12-29
---

# GrokBot

[[cursor|Cursor]]의 지속형(persistent) 개인 에이전트 제품. [[tech-bridge-grokbot-agent-teams]] 인터뷰 **전날 베타 출시**(즉 2026-08-30 전후).

## 구성 요소

| 요소 | 내용 |
|---|---|
| **정체성** | 이름·아바타·성격. [[lauren-tan]]의 봇은 전부 고양이, 원조는 강아지 Benny |
| **자체 컴퓨터** | 사용자가 자리에 없어도 실행. 사용자의 도구에 로그인 (예: LinkedIn) |
| **팀 구조** | 비서실장(chief of staff) 코디네이터가 다른 봇에게 임무 배분·진행 확인 |
| **메시징 UI** | 동료에게 문자하듯. "iMessage처럼 보인다"는 평 |
| **루틴·자동화** | 피드백이 들어오면 자동 실행 → 사람은 코드만 리뷰 |

## 위키에서 알려진 사실

- 데모에서 확인된 것: 마케팅 봇의 LinkedIn 실시간 게시, 비서실장이 사내 "GrokBot wins" 채널 피드백을 모아 **Figma 슬라이드**로 조립, 엔지니어링 봇 팀이 버그를 나눠 받아 **검토용 PR** 반환.
- 사내 채택이 엔지니어링을 넘어 시장 진출·운영·제품 팀까지 확산 — 강한 내부 PMF가 외부 출시 신호가 됐다.
- **GrokBot의 상당 부분이 GrokBot 자체로 만들어졌다.** 에이전트가 문제를 분류하고 코드를 써서 클라우드 에이전트에 연결하는 피드백 루프.
- 로드맵 언급: **iMessage 지원**(봇에게 문자 보내기)이 흔한 요청. 아직 확정 아님.
- 초기 실사용 사례로 Odyssey IMAX 70mm 티켓 예매, 식료품 구매.
- 남은 과제로 자잘한 버그가 인정됐다.

## 두 번째 언급 (2026-09-08 편)

[[tech-bridge-cursor-legacy-refactoring]]의 마지막 답변에서 GrokBot이 다시 나온다. 질문은 *"스케줄로 도는 cloud agent가 **로컬 머신의** 무언가에 접근해야 하면?"* 이었고, 답은 레포에 커밋된 것(스킬·계획·파일)은 되지만 머신에 있는 것은 프라이빗 커넥티비티가 필요하다는 것이었다. 그 다음에:

> **`GrokBot`이라는 정말 멋진 도구가 있습니다. 일반 지식 제품이지만 코딩에도 쓸 수 있습니다.** 그것이 **클라우드와 로컬을 함께 써서 당신 머신에서 여러 가지를 작업하는 정말 좋은 해법**을 갖고 있습니다. **다음 주 목요일에 그걸로 워크샵을 합니다.**

→ 이 위키가 [[tech-bridge-grokbot-agent-teams]]에서 *지속형 개인 에이전트* 로 기록한 GrokBot이, **로컬 머신 접근이라는 [[cursor-cloud|Cursor Cloud]]의 구조적 한계를 메우는 자리**에 놓인다. 두 제품 축이 연결되는 두 번째 지점이다.

> ⚠️ *"일반 지식 제품(general knowledge product)"* 이라는 표현은 이 소스가 처음 쓴다. GrokBot이 코딩 특화가 아니라는 [[cursor]] 페이지의 서술과 일치한다.
> **"다음 주 목요일"** 은 이 소스의 촬영 시점 추정(2026-09-01 무렵)과 맞물리는 단서이며 날짜를 확정하지 않는다.

## 두 번째 소스 — 만들어진 방식과 재작성 (2026-09-12 편)

[[tech-bridge-lauren-tan-trusting-agents]]가 GrokBot의 **코드베이스 쪽 이야기**를 준다.

- **바이브 코딩된 그린필드로 시작했다** — *"아주 빠르게 바이브 코딩됐습니다. **사람은 코드를 전혀 읽지 않았습니다.**"* → [[organic-architecture]]
- **전체를 다시 짰다** — **PR 600건 이상**을 들여 [[dune-architecture|Dune]] 아키텍처로 리팩터링(자기 보고).
- 프레임워크의 명사가 GrokBot의 개념이다 — `feature` · `entry point` · **`transcript card`**(채팅에 보이는 카드).
- **가상화(virtualization)** 가 *"누군가 만든 새 라이브러리"* 로 돌아간다 — **이름은 자막에서 확정 불가.**
- **[[grokbot|Benny]]의 동작이 구체화됐다** — 버그 리포트를 받아 **클라우드에서 자기 데스크톱을 열고 Cursor를 돌려** control 스킬로 재현한다. 소스의 예에서 Benny는 **버그를 재현했으나 이미 main에서 고쳐져 있음을 확인**해 주었다.
- **비엔지니어의 기여 경로** — PM·디자이너가 직접 기능을 내보내고 엔지니어는 리뷰만 한다. 화자는 이를 *"Dune 아키텍처가 버티고 있다는 증거"* 로 읽는다.
- **위치 규정** — Cursor의 기존 표면(agents window·CLI·IDE)은 **파워 유저 도구**였고 GrokBot은 *"기술 분야가 아닌 사람들에게 결정적 순간"*, *"iMessage처럼 보인다"*.

> ⚠️ **출시일 기록을 정정할 근거가 생겼다(확정은 하지 않는다).** 위 *"인터뷰 전날 베타 출시(즉 2026-08-30 전후)"* 는 **[[tech-bridge-grokbot-agent-teams]]의 Tech Bridge 업로드 날짜(08-31)에서 끌어온 추정**이다. 그런데 같은 날 열린 이 워크숍에서 화자는 **GrokBot이 "어제" 출시됐고 [[grok-4-6|Grok 4.6]]이 "오늘" 발표됐으며 "이번 달은 아직 12일밖에 안 됐다"** 고 말한다(양 트랙 일치). **08-30·08-31은 12일이 아니다.**
>
> 이 위키는 2026-09-03에 **"업로드 날짜 ≠ 촬영 날짜"** 를 원칙으로 세웠는데 이 페이지에는 적용되지 않았다. **달을 확정할 근거가 없으므로 어느 쪽도 채택하지 않고 반증 증거만 표시한다.** 자세한 것은 [[tech-bridge-lauren-tan-trusting-agents]]의 시점 절.

## References

- [[tech-bridge-grokbot-agent-teams]] · [[persistent-agent-teams]] · [[cursor]] · [[lauren-tan]] · [[roshan-sadanani]]

## 세 번째 본인 소스 — "바깥 루프" (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

[[lauren-tan]]의 녹화 발표가 GrokBot과 Cursor의 **역할 분담을 처음 말로 정리**한다:

> **GrokBot과 Cursor는 함께 흥미로운 역할**을 합니다. **GrokBot은 제가 바깥 루프(outer loop)라고 부르는 것을 제공하는 데 아주 뛰어나요.** **Slack, Datadog, Sentry, PlanetScale** 등 여러 커넥터에 연결해 정보를 모으고 스스로 좋은 결정을 내리게 할 수 있으니까요. (32:34~33:05)

> **GrokBot 루틴**은 **Slack 스레드나 Sentry 알림을 구독해서 자동으로 일을 시작**하게 해 줍니다. (…) GrokBot은 **바깥 루프에서 오는 이벤트에 자동으로 반응해서 cloud agent를 띄울** 수 있습니다. (33:50~34:20)

- **구도**: GrokBot = **바깥 루프**(외부 신호·이벤트) → Cursor **cloud agents** = 실행 → **코드베이스·규칙·스킬** = 공유 인프라. 여기에 **Cursor automations**와 **SDK**로 *"세팅한 에이전트 인프라를 재사용하는 추가 봇"*(34:23~34:39). 결과 사례(스크린샷): **버그 리포트 자동 재현, PR 자동 오픈**(34:48~35:04).
- 위 구성 요소 표의 **루틴·자동화** 행에 **구독 대상(Slack 스레드·Sentry 알림)** 과 **커넥터 목록**이 처음 채워졌다.
- *"어떤 사람들은 이걸 **회사 두뇌**라고 부르는데 저는 그렇게 정교한 게 필요하다고 생각하지 않는다"*(33:05~33:16) → [[company-brain]]
- **Dune의 host는 "GrokBot 가상 머신에서 돈다"**(27:31~27:36) — 위 *"자체 컴퓨터"* 행과 맞물린다. → [[dune-architecture]]
- 화자 소개가 *"**SpaceX AI에서** GrokBot을 만든다"*(00:03~00:07)로 바뀌었다. ⚠️ 이 페이지 첫 줄의 *"Cursor의 … 제품"* 은 고치지 않는다 — 화자는 *"Cursor가 SpaceX AI의 일부가 되었다"* 는 취지로만 말한다(→ [[cursor]]).

> ⚠️ **당사자의 제품 권유**이고 커넥터·루틴의 가용 범위, 비용, 실패 사례는 없다. ko·en-orig 모두 제품명을 여러 번 틀린다(en-orig *graphbot·Rockbot·Grockbots* / ko *"GraphBot"·"성장봇"*).

## 첫 버전은 god file 8개, 그리고 두 루프의 연결 (2026-10-09 · [[tech-bridge-lauren-tan-agent-dev-workflow]])

- **재작성 전 상태가 구체화됐다** — *"the very first versions of Grokbot were composed of like eight god files"*(05:47~05:53). 위 *"바이브 코딩된 그린필드 → PR 600건+ Dune 재작성"* 의 출발점이다. → [[dune-architecture]]
- **바깥 루프를 도구 중립으로** — *"maybe you have the Slack MCP, right? Or you have your own harness that you've built a Slack subscription into for a particular Slack channel"*(07:04~07:15) → 제보마다 검증 스킬로 재현하고 *"verify that it still exists on main, and confirm it wasn't something like the user's setup, their data, or maybe they didn't install a dependency"*(07:43~07:56). *"creating those two loops and connecting them is a really important part of the job these days"*(07:56~08:06).
- ⚠️ 바깥 루프를 자동화하는 도구를 꼽는 자리가 *"tools likeot"*(ko 트랙 영어 구간 06:42)로 **잘렸다.** 문맥상 GrokBot일 개연성이 높으나 판독하지 않는다.

## 풀버전 대담 — god file 10,000줄, 바깥 루프 ↔ Cursor projects (2026-10-10 · [[tech-bridge-lauren-tan-pocock-podcast-full]])

위 절의 해설 영상이 발췌한 대담의 1:04:03 판본. ⚠️ 당사자 진술, 독립 확인 없음.

- **잘렸던 이름이 확인된다** — *"tools like Grockbot are really good because they help you automate the outer loop as well"*(35:23~35:29). 위 ⚠️의 *"tools likeot"* 은 **GrokBot**이다.
- **god file의 크기** — *"the very first couple of versions of Grockbot were composed of like eight god files which were like at least 10,000 lines long if not longer"*(30:21~30:34). 해설 영상 en-orig의 *"100 lines"* 는 잘린 ASR이었다.
- ⭐ **역할 분담이 완성된다** — *"cursor projects are my inner loop and grabbot[=GrokBot] is my outer loop. Grabbot takes all the context, external context, gives it to the projects because it can actually just send messages to those projects"*(42:55~43:08). GrokBot류는 *"connectors (…) a lot of people call them personal agents"*(40:02~40:09) — 이메일·캘린더·Slack·Linear·X. 본인 사용: *"I have some Groth[=Grok] bots that look at my Slack channels, look at my X (…) they have routines that subscribe"*(41:09~41:21), 예: GrokBot 데스크톱 앱 버그를 찾으면 Cursor project로 보낸다(41:26~41:36). → [[cursor]] · [[persistent-agent-teams]]
- **GrokBot 데스크톱 앱**이 자동 머지 작업 대상으로 나온다 — chief of staff 하나는 그 성능을, 하나는 사용자 버그를, 하나는 *"rewriting it in a different language just for fun (…) a native app. It's just a toy"*(51:12~51:32)를 맡는다.
- ASR: en-orig가 이번엔 *"grockbot"·"graphbot"·"Grabbot"·"Groth bots"·"grapot"*, `en`·ko는 *"Rockbot"*(35:24)과 *"Graphbot"*(42:54)을 공유한다.

## 안쪽 설계 — 개발자의 강의 (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]([[spacex|SpaceX]])이 스탠퍼드 강의에서 GrokBot 하네스를 1인칭으로 설명한다. 지금까지 이 페이지는 사용자 쪽(봇 팀·바깥 루프)만 기록했다. 이번에는 **안쪽**이다. ⚠️ 당사자 진술, 수치 없음. → [[always-on-agent-architecture]]

- **"자체 컴퓨터"의 정체**: *"this is running a firecracker virtual machine"*(12:24~12:27). snapshot으로 재우고 깨운다. live view로 사용자가 직접 조작할 수 있고, virtual desktop으로 봇마다 브라우저를 둔다(12:36~13:13). 위 구성 요소 표의 "자체 컴퓨터" 행, 그리고 Lauren Tan의 *"Dune의 host는 GrokBot 가상 머신에서 돈다"*와 맞물린다.
- **루프는 VM 밖 서버에**: *"if you put the agent loop on the virtual machine, then you can't shut down the virtual machine independently"*(14:53~15:06).
- ⭐ **클라이언트-서버 도구는 하나**: *"The biggest difference with the Grockbot[=GrokBot] harness (…) there's only one tool that communicates between the client and the server and it's just send user."*(18:21~18:39) 클라이언트는 사인인 폼(1Password), 결제(Stripe Link·X Money), 되돌릴 수 없는 메시지의 초안 승인, 이모지 반응으로 그린다(19:24~19:58). "iMessage처럼 보인다"는 기존 평과 같은 방향이다(*"we all know how to text"* 05:52~05:54).
- **플러그인·루틴**: *"in Grockbot[=GrokBot] there is a whole system of plugins. So basically any tool that you want to use there's a plugin you can install which uses skills or servers and then also routines which if you're familiar with cron jobs"*(09:45~09:56). 위 "루틴·자동화" 행에 **플러그인 = 스킬 또는 서버**가 더해진다.
- **durable workflow**: 실패에 Temporal을 쓴다(17:08~17:11). helper 서브에이전트마다 durable workflow다(24:37~24:52).
- **오픈 판본**: *"I'm pretty sure there's like open grobbot[=GrokBot] on GitHub somewhere where somebody's like, you know, slotforked[=?] our code"*(44:11~44:15). ⚠️ 이 위키는 확인하지 않았다.
- ASR: en-orig *"Grockbot"*·*"open grobbot"*. 이번에는 ko·`en`이 *"Grokbot"*·*"Grok Bot"*으로 바르다.

> ⚠️ 이 페이지 첫 줄의 *"[[cursor|Cursor]]의 … 제품"*은 고치지 않는다. 화자는 *"We're working on at SpaceX"*(00:17~00:19)라고 한다. 조직 관계는 [[spacex]]의 원칙대로 추정하지 않는다.

## 다시 넣은 프롬프트와 가드레일 (2026-10-24 · [[tech-bridge-jediah-katz-harness-whats-left]])

[[jediah-katz|Jediah Katz]]: Cursor에서는 모델이 좋아지며 prompting·guard rails를 지웠는데 *"curiously in Grockbot[GrokBot] we've actually found ourselves putting back a lot of these things, adding new prompting, adding new guard rails. And that's because there's a lot of new tasks in this new way of working."*(03:50~04:09) → [[harness-pruning]]. ASR은 이번에도 *"Grockbot"*.
- [[tech-bridge-claude-duet-proactive-assistant]] 발췌의 *"Grockbot dots all"*(02:33)은 GrokBot · [[openai-dots|Dots]] 비교로 읽힐 수 있으나 판독 불가 — 해석하지 않는다.

## 하네스가 늘 줄지는 않는 사례로 재인용 (2026-10-29 · [[tech-bridge-anthropic-fold-subagents-into-skills]])

영어 해설자가 *"Grockbot"* 의 코디네이터 봇 + 워커 함대를 반례로 든다. 코딩 밖의 영역이라 *"adding certain guard rails back"* 한다는 것이다(05:46~06:08). 10-24 [[tech-bridge-jediah-katz-harness-whats-left|Katz 편]]과 같은 사실의 재인용이고 새 정보는 없다 → [[subagent-folding]].

## 사용자 쪽 첫 소스 — 역할별 봇을 말로 만든다 (2026-10-31 · [[tech-bridge-dan-martell-grokbot-daily-automation]])

지금까지 이 페이지의 소스는 전부 **만드는 쪽**이었다. [[dan-martell|Dan Martell]](⚠️ 설명란 · 태그 근거 추정)의 튜토리얼 발췌가 처음으로 **비엔지니어 사용자**의 쓰임을 준다. 코딩 · Cursor 연결은 한 번도 나오지 않는다.

- **구성 요소 표의 재확인**: *"Every Grok Bot comes with its own virtual computer and login that's on 24/7"*(00:18~00:22), 봇끼리 *"group chat with each other"*(00:47~00:49), 예약 · Slack 감시 트리거(00:29~00:35).
- **chief of staff가 봇을 만든다** — 사용자는 *"build me an inbox manager, name it something fun"*(01:49~01:54)처럼 말로 지시하고, 반복 일정도 설정 없이 말로 건다(01:31~01:40). 예시 봇: inbox manager · travel · people · family · constraint · finance · leadership · team bot.
- **사용자가 프롬프트로 거는 게이트** — *"ask for my okay before you pay"*(03:02~03:04), *"get me the okay before you submit anything"*(03:56~03:58), finance bot은 *"read-only access"*(04:39) + *"never move money or pay anything"*(04:51~04:53). → [[action-reversibility]] · [[least-privilege-connectors]]
- **team bot** — 플러스 아이콘 맨 아래 *"team bot"*(05:56~05:58), Slack 공유 채널에 두고 모두가 고친다(05:24~05:38). → [[multiplayer-agent-context]]
- **웹보다 API**(06:03~06:11), *"skill then routine"*(06:11), **computer use로 작업을 녹화하면 스킬이 된다**(06:16~06:24) — 위 Lee Robinson 절의 *"plugins (…) skills or servers (…) routines"* 에 **녹화 → 스킬** 경로가 사용자 발화로 붙는다.

> ⚠️ 제작사 미발화, 시연 결과 · 수치 없음, 녹화 → 스킬 기능은 미확인. 이번 en-orig는 *"Grok Bot"* 표기가 대체로 바르다(*"Grok bot"* 06:03~06:05).

## 엔지니어 사용자의 구성과 불편 — 매니저로만 쓴다 (2026-11-03 · [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]])

[[rob-shocks|Rob Shocks]](설명란 근거)가 GrokBot을 **코딩하지 않는 오케스트레이터**로 쓰는 구성을 보여 준다. 이 페이지에 처음 들어오는 **엔지니어 사용자** 소스다. 앞선 10-30 Dan Martell 편은 비엔지니어 사용자였다. → [[manager-bot-coding-agent-split]](신규)

- **역할** — *"Your bot should be the manager here, not the coder."*(00:21~00:23) first mile은 의도 관리(Slack · 이메일 · X · Linear), last mile은 *"checking the work"*(01:02~01:04)다. 코드는 Claude Code · Cursor Cloud agents에 넘긴다. Lauren Tan의 **바깥 루프**(위 10-09 · 10-10 절)를 사용자 쪽에서 다시 말한 셈이다.
- ⚠️ **요금(발표자 진술, 미확인)** — *"Grokbot runs on one weekly usage pool that's shared with Grok and Cursor. They have a unified plan now."*(02:22~02:28)
- **Lauren의 루프(2차 전달)** — Slack 피드백 → GrokBot이 Linear 티켓 생성 → Cursor Cloud agent 재현 → fix and fuzz PR → *"auto merges after an hour unless she asks for changes"*(03:56~04:00). GrokBot 루틴으로 Slack 버그 리포트에서 맥락을 모은다(10:12~10:20). → [[lauren-tan]]
- **사용자의 불편** — *"Rockbot has evolved to store all your credentials. I don't know how comfortable I feel about this."*(07:26~07:29) 메모리 · 스킬 · vault가 보이지 않고, 프롬프트로 한 설정도 *"saves this to a skill somewhere. Again, I can't see where that skill is"*(08:17~08:20). 위 Lee Robinson 절의 *"plugins (…) skills"* 가 사용자 쪽에서는 **보이지 않는 스킬**로 경험된다.
- 기기 간 조정(폰 · Mac · PC, 08:31~08:38), Claude Code headless 실행(08:46~08:48), Theo가 T3 Code로 *"drive his whole fleet of machines from Rockbot"*(09:18~09:20, ⚠️ 트윗 미확인).

> ⚠️ **Contradiction: "자체 컴퓨터"는 봇마다인가.** 위 구성 요소 표와 Dan Martell 절(*"Every Grok Bot comes with its own virtual computer"*), Lee Robinson 절(봇마다 virtual desktop)은 봇마다 컴퓨터가 있다고 기록했다. 이 소스는 *"All of your Grokbots share one cloud computer, that's including files, browser sessions, command line credentials."*(10:56~11:02)라고 하고, 그래서 *"If you log a coding CLI in with an API key on one of Grokbot's computers, every bot you have can use that key."*(11:04~11:10)라고 경고한다. 같은 문장 안에 복수형 *"computers"* 가 섞여 있다. 제품 설정이나 시점 차이일 수 있으나 확인하지 않았다. → [[agent-sandboxing]]
>
> ASR: en-orig가 07:26~09:38 구간에서 **"Rockbot"**, 나머지는 *"GrokBot"* · *"Grokbot"* 으로 적는다.

## 2026-11-14 — 바이브 코딩 프로토타입 → Dune, 그리고 PM이 코드를 보내는 팀 ([[tech-bridge-lauren-tan-agents-merge-own-prs]])

한국어 요약(해설 전달): GrokBot은 프로토타입을 바이브 코딩으로 빠르게 만들었고 코드를 읽는 사람이 없었다 → Dune으로 이전, PR 600개 이상. 보상은 엔지니어가 아닌 사람에게서 먼저 — Grok 4 팀(판독 추정)에선 PM과 디자이너도 코드를 보낸다, *"엄격한 제약이 있으니 엔지니어링 전문가가 아니어도 높은 수준으로 기여할 수 있다"*(09:28~09:31).

## 2026-11-17 — 10월 성적표: PR 10,926 · 227명 · 되돌림 0.47% · 빨간 숫자 둘 ([[tech-bridge-lauren-tan-all-code-is-slop]])

Lauren Tan의 AI Engineer Code Summit 발표 해설이 GrokBot 팀의 추이를 전한다(전부 팀 자체 집계 · 해설 전달). 월간 머지 PR 6월 809 → 10월 10,926(설명란), 안정 버전 하루 한 번꼴, 10월에 PR을 올린 사람 227명(맥락을 모르고 지나가다 고친 사람 포함), 되돌린 커밋 비율 6월 0.98% → 8월 이후 0.47% 안팎. 5월 대비 콜드 실행 39% 빨라짐 — 그러나 **대기 중 메모리 12% · 대기 중 CPU 100% 증가**. 주석은 7월 31일 65,824 → 1,227(*"그래서 그록봇 팀은 주석의 99%를 금지하기로 합니다."*(04:50~04:52)), 에이전트를 바로잡을 때마다 쌓인 검사는 7월 7 → 11월 167(단위 미발화). 릴리스 날 한 번의 결과로 버그 50개(신규 3 · 기존 47)가 슬라이드에 나오지만 무엇이 찾았는지는 캡션에 없다.

## 2026-11-19 — 1.0판 · Team Bots · Data Bot, 그리고 권한의 계단 ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Y Combinator Lightcone에 나온 팀(Lauren Tan · [[roman-ugarte|Roman Ugarte]])의 이야기를 x.ai 공식 글과 맞춘 한국어 해설. ⚠️ 출연자 원음은 전부 무캡션, 인터뷰 · 공식 글 미열람 — 아래는 모두 해설 전달이다.

- **시점**: *"그록 봇은 11월 11일에 1.0판이 나왔습니다. 발표글 조회수가 5,500만을 넘었습니다."*(01:06~01:11) YC의 소개로는 *"첫 코드부터 출시까지 7주."*(00:48) Team Bots는 9월 말. ⚠️ 이 페이지 첫머리의 *08-30 전후 베타* 추정 · 그 반증과 함께 둔다 — *출시* 가 베타인지 1.0인지 말하지 않아 7주의 기점은 계산하지 않는다.
- **소속 표기**: 이 편은 Cursor를 말하지 않는다. 공식 글 세 편이 모두 x.ai 도메인이고 영상 tags는 `SpaceXSI` · `xAI`. 조직 구조는 [[spacex]]의 원칙대로 추정하지 않는다.
- **Team Bots**(팀이 같이 쓰는 봇): *"공식 글에 따르면 팀봇은 저마다 자기 핸들이 있어서 슬랙 채널에 초대하면 누구나 말을 걸 수 있습니다."*(02:18~02:22) 회사 밖 사례 — 소상공인 보험사 Harper(철자 추정)가 24시간 만에 만들어 보험이 끊긴 고객을 되살리는 일을 맡겼고, 고객들이 아낀 돈이 12만 달러를 넘는다(대표의 말).
- **Data Bot**: *"그래서 승인된 표를 읽기 전용으로만 조회하는 봇을 만들어 슬랙에 뒀습니다."*(04:27~04:30) 데이터 팀 추정으로 지난 한 주에 약 70시간어치(ASR *이른 시간*, 추정).
- **권한의 계단**(Ugarte): 읽기 전용 → 봇이 직접 행동하며 일 하나를 끝까지 → 직무 하나를 통째로. 셋째 칸은 *"우가르테는 여기까지는 아직 한참 멀었다고 말합니다."*(04:18~04:20) 막아 둔 일의 예: *"영업 담당자는 견적 봇으로 자기 할인을 스스로 승인할 수 없다."*(04:39~04:42) → [[agent-trust-curve]] · [[least-privilege-connectors]]
- **봇끼리의 통로**: *"텐의 팀에서는 봇들도 슬랙 계정으로 대화합니다."*(08:46~08:47) 봇이 Data Bot에게 묻는 대화가 스레드에 남는다. 위 11-03 절의 Contradiction(*모든 봇이 클라우드 컴퓨터 하나를 공유*)과는 다른 층 — 대화의 통로이지 자격증명의 경계가 아니다.
- **바깥 고리의 이름**: 팀에 *샌디*(철자 미상)라는 장치가 돈다 — *"하루에 수천 건씩 들어오는 고객 의견을 봅니다."*(08:08~08:10) 작은 버그면 재현 · 수정 · 병합까지. ⚠️ 원조 봇 Benny와의 관계는 말하지 않는다.
- **내년의 바람**(Tan): *"본마다 전화번호와 신용카드까지 갖는 겁니다. 사람이 하는 일은 거의 다 할 수 있게요."*(02:09~02:13)[=봇마다]
- **출시 기준**: *"그래서 이 팀의 기본값은 내보내지 않는 쪽입니다."*(09:47~09:48) *"안에서 반응이 엇갈리기만 해도 출시하지 않습니다."*(09:54~09:55)

## 2026-11-25 — 만든 사람들의 사용법: 회의 · 전화 · 주 봇 · 웹훅, 그리고 실수 셋 ([[tech-bridge-grok-bot-not-a-chatbot-ai-teammate-ama]])

11-24 업로드 해설. [[lauren-tan|Lauren Tan]]과 [[matt-palmer|Matt Palmer]](신규)가 정식 버전을 발표한 주에 X 라이브로 시청자 질문에 답한 것을 공식 문서와 맞춘다. ⚠️ 두 사람의 원음은 열한 곳 전부 무캡션(본인 인용 0), 라이브 · 공식 문서 미열람 — 아래는 모두 해설 전달이다.

- **시점**: *"11월 13일 금요일 밤, 그록봇 정식 버전을 발표한 주에 팀의 맷 파모와 로런 탄이 X 라이브로 시청자 질문을 받았습니다."*(00:32~00:38)[=Matt Palmer · Lauren Tan] 위 11-19 절의 *1.0판 11월 11일* 과 같은 주다.
- **공식 문서의 정의**(내레이션이 옮김): *"그록봇은 먼저 나서서 일하는 AI 팀원이라고요."*(00:42~00:43) *"클라우드에 자기 컴퓨터가 있어서 브라우저와 터미널로 사람이 하는 일을 똑같이 할 수 있다는 겁니다."*(00:46~00:49) ⚠️ 위 11-03 절의 Contradiction(컴퓨터가 봇마다인가 공유인가)은 이 문장으로 갈리지 않는다.
- **회의**: *"그록봇이 구글 미트나 줌 회의에 대신 들어가 회의록을 씁니다."*(01:28~01:32) 회의 중에 Notion · Slack을 뒤져 달라고 시킬 수 있다. 기능 이름은 ASR로 판독되지 않는다.
- **메일 · 전화**: 봇마다 *"mail.grokbot.com 주소가 생기고"*(01:56~01:58) 전화를 건다 — 차량국이나 보험사에 걸어 *"자동 응답 메뉴로 넘기고 대기열에서 기다립니다."*(02:06~02:08) 상담원이 받으면 내 휴대폰으로 넘겨받는다. ⚠️ 위 11-19 절에서 *봇마다 전화번호* 는 내년의 바람이었다 — 시점 차이인지 범위 차이인지는 어느 쪽도 말하지 않는다. 전화 기능이 언제 생겼는지도 판독되지 않는다.
- **주 봇**: *"그리고 이젠 사이드바에 별표가 붙는 주 봇을 정할 수 있습니다."*(03:13~03:15) *"공식 문서를 보면 팀 봇은 주 봇이 될 수 없습니다."*(03:20~03:22)
- **Team Bots**: *"팀이나 엔터프라이즈 플랜에서는 잘 만든 봇을 팀 봇으로 공유할 수 있습니다."*(03:28~03:33) Slack 스레드에서 불러 버그를 고치게 한다(그 흐름의 설명은 무캡션).
- **코딩은 넘긴다**: *"그록 봇이 코딩을 직접 하지 않고 커서의 클라우드 에이전트에게 맡기는 겁니다."*(04:22~04:25) → [[manager-bot-coding-agent-split]] · [[cursor-cloud]]
- **사용량**: *"이날 가장 많이 나온 불만은 사용량이었습니다."*(05:27~05:28) 루틴은 바뀐 것이 없어도 깨어나는 만큼 든다 → 웹훅을 권한다. 그날 아침 하네스를 손봐 *"플랜 전체로는 7%, 루틴 실행은 최대 15% 더 쓸 수 있다는 내용이었습니다."*(06:25~06:30)(동료의 글, 기준 미상) → [[scheduled-agent-automations]]
- **실수 셋**: *"작게 쓰기, 생각 없이 돌리기, 생각까지 맡기기."*(08:04~08:06)
- **승인과 금고**: 내장 연동은 *"보내기 전에 늘 승인을 받는다고 답했습니다."*(09:22~09:23) *"비밀번호는 봇이 보지 못하는 금고에 넣습니다."*(09:25~09:27) ⚠️ 위 11-03 절의 사용자 불편(자격증명을 봇이 쥔다 · vault가 보이지 않는다)에 대한 답은 아니다 — 이 편은 그 불만을 다루지 않는다.
- **사용자 사례**(자기 보고): 고교 풋볼 스카우트가 X에서 선수를 찾아 *"3일만에 3,000명 넘게 구글 시트에 모았습니다."*(09:04~09:05) · 명함 사진 → 스프레드시트 · 장학금 찾는 루틴 · 병원 청구서 대조 · 트럭 정비 봇 · 샌프란시스코의 카페 주인.
- **소속 표기**: 설명란은 *xAI의 그록봇* 이라고 쓰고 공식 문서는 docs.x.ai다. 위 11-19 절과 같다 — 조직 구조는 추정하지 않는다.

## 2026-12-22 — 플래그 뒤에 숨기고 동료가 먼저 쓴다 ([[tech-bridge-lauren-tan-restate-in-own-words-skills]])

Lauren Tan · Matt Palmer의 Latent Space 대담 한국어 해설(내레이션 전달, 대담 원음 인용 0 — 발췌 자리 아홉 곳 약 3분 24초 — 영상의 37%가 무캡션. 원본 대담 `wyM8cSv85hk` · pstack 저장소 미열람).

- *"그룹 포 팀은 새 기능을 플래그 뒤에 숨겨두고 동료들에게 먼저 써 보게 합니다."*(08:01~08:04) *"팀 안에서 반응을 못 얻으면 내보내지 않고 이미 낸 기능도 수시로 뺍니다."*(08:07~08:11) ⚠️ *그룹 포 팀* 은 판독 미정(더빙 *Group for Teams*) — 이 팀의 이름인지 제품 이름인지 정하지 않았다.
- 같은 편의 다른 대목: Grok Bot 팀의 스킬 쓰는 법(한 문장 스킬 · 부를 때만 · 세대마다 걷어내기)은 [[restate-in-own-words]] · [[agent-skills]] · [[harness-pruning]]에 적었다.

## 2026-12-22 — Musk가 말하는 GrokBot: 직원이 구경하는 회사와 1인 회사 ([[tech-bridge-elon-musk-tim-pool-from-doing-to-directing]])

Tim Pool Show 인터뷰의 한국어 해설 + 원음 발췌. GrokBot이 처음으로 **[[elon-musk|Elon Musk]]의 입** 과 **사용자 회사의 실제 자동화** 로 나온다. ⚠️ 원음 ASR은 두 군데서 *Rockbot* 으로 적는다.

- 사용자 쪽([[tim-pool|Tim Pool]], 미디어 회사): *"Grokbot has automated a lot of the jobs in my company."*(00:25~00:27) *"what do I do when you know, I have employees who just sit in a chair looking at Grokbot do the work."*(00:07~00:10) *"Uh someone just gave me a a Grokbot prompt for uh writing a newspaper every day."*(06:28~06:34)
- Musk 쪽: *"now with with with Grokbot um uh you know, one person can can start a company."*(01:47~01:53) *"it it means that you know any anyone can be CEO of a company of and have a large number of bots."*(02:17~02:22)
- 어떤 일이 자동화됐는지, 회사 규모 · 직원 수는 캡션에 없다. 위 *소속 표기* 절들과 마찬가지로 조직 구조는 추정하지 않는다 — 이 편은 GrokBot을 *Musk가 자기 쪽 제품으로 말하는* 첫 발화다.

## 2026-12-22 — 트리거 · 루틴으로 짓는 공장, 그리고 릴리스 전 퍼징 ([[tech-bridge-lauren-tan-dont-build-factory-yet]])

[[lauren-tan|Lauren Tan]] × [[matt-palmer|Matt Palmer]] 대담 해설. 한국어 해설 — 대담 영어 원음 발췌가 ko-orig에 잡혀 있다(무캡션 구간 없음, 발췌 화자 배정은 위키의 추정).

- 루틴: *"if you use uh Grokbot or Grokbuild, formerly known as Crusor, like we have these things called triggers or routines, right?"*(01:39~01:45)[=Cursor] *"every time I get an email or uh every time someone posts on Slack, uh or I can even do like a a cron routine"*(01:52~01:58)
- 릴리스 전 퍼징: *"before we do a client release for Graph Bolt, we will like our our bots, our Graph Bot will spawn a project, a Graph Bolt project, which is an orchestrator of agents"*(06:10~06:20)[=Grok Build · Grok Bot으로 보인다, 추정] *"boot it up on its own virtual machine, like the production build"*(06:25~06:28) *"And only when it passes those fuzz tests do we uh actually roll the the build out."*(06:42~06:48)

⚠️ *Grokbuild, formerly known as Crusor* 는 원음 ASR 그대로다 — Grok Build가 Cursor의 새 이름이라는 말로 들리나 이 위키의 다른 기록과 대조하지 않았다. *Graph Bolt* 의 판독도 추정이다.

## 2026-12-29 — 팀 봇의 구조, 그리고 Grok Build의 옛 이름 ([[tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]])

한국어 해설(인용은 ko-orig, `원본` 표시는 [[matt-palmer|Matt Palmer]] 영상의 영어 자동 자막). 만든 회사 사람의 시연이다.

- **팀 봇**: *"You're creating separate instances of this bot that have shared context and memory."*(03:27~03:31) 고치는 것은 만든 사람만 할 수 있다. 11-25 절에서 무캡션이던 Slack 버그 처리 흐름이 여기서 채워진다.
- **시작 조건**: 원본은 시간뿐 아니라 이벤트와 웹훅으로도 시작한다고 한다.
- **봇이 쓴 글의 한계**(해설이 화면에서 읽은 설정): *"봇이 쓴 글만으로는 코드를 고치는 AI를 실행할 수 없대요."*(08:53~08:58) ⚠️ 원본의 말에는 없는 조건이다.
- ✅ **Grok Build = 옛 Cursor.** 12-22 절은 *formerly known as Crusor* 를 대조하지 못했다고 적었다. 이번 원본에서 같은 말이 한 번 더 나온다: *"Build, by contrast, formerly Cursor, right? Is a coding harness."*(원본 04:10~04:12) 같은 사람의 말이고 회사 문서는 열지 않았다.
