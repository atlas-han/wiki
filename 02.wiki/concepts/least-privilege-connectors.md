---
title: 최소 권한 커넥터 (Least-Privilege Connectors)
type: concept
category: pattern
tags: [security, permissions, connectors, least-privilege, agents]
aliases: [읽기 전용으로 시작한다, least privilege]
related: [secure-tool-evolution, confused-deputy-attack, bound-parameters, credential-injection-outside-sandbox, sentinel-agent, build-time-vs-runtime-tools, agent-sandboxing, claude-artifact-apps, silent-tool-choice, row-level-security, machine-trust-layers, maximizer-genie, proactive-vs-aggressive-agents]
first-seen: tech-bridge-zuckerberg-muse-personal-agent
sources: [tech-bridge-zuckerberg-muse-personal-agent, tech-bridge-zuckerberg-muse-in-daily-use, tech-bridge-jensen-huang-korea-society-gala, tech-bridge-alexandr-wang-muse-launch, tech-bridge-tailscale-aperture-ai-without-lock-in, tech-bridge-openhands-sandboxing-coding-agents, tech-bridge-jediah-katz-harness-whats-left, tech-bridge-claude-duet-proactive-assistant, tech-bridge-dan-martell-grokbot-daily-automation, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-nick-saraev-claude-artifacts-install-as-app, tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts, tech-bridge-rob-shocks-how-hackers-get-into-your-app, tech-bridge-cj-avilla-machine-trust, tech-bridge-jeff-crume-ai-does-what-you-asked-and-still-breaks-things, tech-bridge-josh-elman-peter-yang-personal-agents-2027]
created: 2026-09-14
updated: 2026-12-29
---

# 최소 권한 커넥터

**에이전트를 외부 서비스에 연결할 때 읽기 전용에서 시작하고, 필요할 때만 권한을 올린다.**

> 어떤 사람들은 **연결하면 곧바로 모든 것에 접근**하게 설계하지만, **우리 접근은 "이메일에 연결하면 **읽기 전용으로 시작**한다"** 입니다. **보내게 하고 싶으면 따로 요청하면 됩니다.** — [[tech-bridge-zuckerberg-muse-personal-agent]] (35:38~36:02)

> **우리의 핵심 설계 원칙은 **최소 권한(least privilege)** 입니다. 각 단계에서 필요한 **최소 권한만 갖고, 필요할 때만 더합니다.** 이건 제품 설계에서 아주 근본적입니다.** (36:03~36:23)

함께 놓인 것이 **보안 자격증명 저장소**다:

> **신용카드·비밀번호·일회용 카드 번호를 열린 채로 둘 이유가 없습니다. **에이전트는 그걸 알아서는 안 됩니다.** 로그인해 달라고 요청했을 때 필요한 만큼만 접근할 수 있고 그 외에는 아니어야 합니다.** (34:11~34:31)

→ [[credential-injection-outside-sandbox]]

## 같은 원칙이 두 층에서 확인됐다

2026-09-10 [[tech-bridge-build-time-vs-runtime-tools|Google Cloud 편]]이 **데이터베이스 앞의 에이전트**에 대해 같은 사다리를 제시했다 — *슈퍼유저 → 제로 트러스트*, 그리고 [[bound-parameters]](JWT 클레임으로 범위를 묶기).

**이 위키에서 같은 보안 원칙이 인프라 층과 소비자 제품 층 양쪽에서 확인된 첫 사례다.** 어휘까지 같다(*least privilege*).

| | [[tech-bridge-build-time-vs-runtime-tools]] | **이 개념** |
|---|---|---|
| 대상 | 데이터베이스 | 이메일·메시징·건강 정보·광고 시스템 |
| 사용자 | 개발자 | **일반 소비자** |
| 승격 방법 | 도구 정의·바운드 파라미터 | **사용자에게 따로 요청** |
| 근거 | [[confused-deputy-attack]] · [[lethal-trifecta]] | 신뢰 확보(제품 논리) |

**승격 방법이 다르다는 것이 소비자 층의 어려움을 드러낸다** — 개발자는 설정 파일을 읽지만 소비자는 **매번 뜨는 확인창을 읽어야 한다.** 소스는 이 부담을 인정한다:

> **특히 이런 제품을 처음 써 보는 분이 대부분일 테니 복잡하게 느껴질 수 있습니다.** (36:03~36:06)

## 열려 있는 것

- ⚠️ **권한 승격의 UX가 실제로 어떻게 생겼는지 없다.**
- ⚠️ **"항상 허용"의 위험이 다뤄지지 않는다.** 소스는 그 선택지가 있다고만 말하고(*"이런 종류는 일반적으로 괜찮다"*), **그것이 최소 권한을 무력화하는 경로**라는 점은 논의하지 않는다.
- ⚠️ **읽기 전용도 충분히 위험할 수 있다** — 읽은 내용이 [[prompt-injection|인젝션]]의 경로이고([[lethal-trifecta]]), 유출의 원천이다. 소스는 쓰기 권한만 제한 대상으로 본다.

## References

- [[tech-bridge-zuckerberg-muse-personal-agent]] · [[muse]] · [[meta]]
- 관련: [[secure-tool-evolution]] · [[confused-deputy-attack]] · [[bound-parameters]] · [[credential-injection-outside-sandbox]] · [[sentinel-agent]] · [[confidential-vm]] · [[build-time-vs-runtime-tools]] · [[lethal-trifecta]]

## 두 번째 서술과 두 방향의 최소 노출 (2026-09-17)

[[tech-bridge-zuckerberg-muse-in-daily-use]]가 같은 원칙을 같은 예로 반복한다.

> **새 시스템에 연결할 때 — 이메일이든 뭐든 — 가능한 한 최소 권한(least privilege)으로 기본 설정됩니다.** 뭔가에 연결하고 싶다고 해서 **콘텐츠를 편집할 쓰기 권한까지 꼭 줄 필요는 없습니다.** (19:49~20:01)

> **근본 아키텍처와 설계가 기본적으로 가능한 한 최소의 권한을 주고, 하려는 일을 완료하는 데 필요한 최소의 정보만 노출하는 것입니다.** (20:08~20:21)

이번 편이 더하는 것은 **원칙이 두 방향으로 적용된다**는 점이다:

| 방향 | 장치 | 무엇을 감추나 |
|---|---|---|
| **에이전트를 향해** | 자격증명 저장소 | 카드 번호·비밀번호를 **에이전트가 모른다** |
| **거래 상대를 향해** | [[one-time-virtual-card\|일회용 가상 카드]] | 실제 카드 번호를 **판매자가 못 본다** |

같은 문단이 근거까지 준다 — *"이게 에이전트를 갖는 것의 가치 중 하나입니다 — **에이전트는 그 추가 수고를 마다하지 않습니다.**"* **최소 권한이 지켜지지 않는 이유가 기술이 아니라 마찰이었다면, 에이전트는 그 마찰을 치른다.**

⚠️ ko 자막이 *"right access"*(en-orig ASR of **write access**)를 쓰기 권한으로 명시하지 못했다.

## 세 번째 서술 — "권한은 능력이 자격을 갖춘 만큼" (2026-10-09 · [[tech-bridge-jensen-huang-korea-society-gala]])

[[jensen-huang|Jensen Huang]]: *"the only information, the only tools, the only rights you will give to AI are the ones that it deserves because its capabilities deserve it. And so the first thing that you do with an AI is you say, I give you no rights. (…) minimal rights, minimal access, minimal everything. based on the job that I want you to do and your capabilities, I would give you more rights, more tools, more access."*(17:23~17:51)

Zuckerberg 편의 *"읽기 전용으로 시작한다"* 와 같은 출발점(0에서 시작)이고, **확대 조건을 명시**한다 — **일(job)과 능력(capabilities)**. 커넥터 단위가 아니라 *정보·도구·권리* 전체를 한 말로 묶는다. ⚠️ 능력을 무엇으로 재는지는 없다. 행동 증거로 넓히는 [[agent-trust-curve]]와 비교.

## 네 번째 서술 — Meta 공식 소개의 2차 요약 (2026-10-15 · [[tech-bridge-alexandr-wang-muse-launch]])

Tech Bridge 해설이 Meta의 Muse 소개를 이렇게 요약한다. *"Muse is designed to use a browser on a separate virtual machine and ask for user confirmation before sending emails or making purchases. It is a structure where users also define the access permissions for required apps."*(07:48~07:57, 해설). Zuckerberg 편의 *"이메일은 읽기 전용으로 시작"*·*"로그인·결제·민감 정보 전송은 매번 승인"* 과 같은 원칙이다. ⚠️ 화자 발화가 아니라 해설이 Meta 자료를 요약한 것이고, 이 위키는 원 자료를 열어 보지 않았다.

## 팀 신원별 커넥터 권한 — 게이트웨이에서 (2026-10-17 · [[tech-bridge-tailscale-aperture-ai-without-lock-in]])

[[remy-guercio|Remy Guercio]]([[tailscale|Tailscale]]): *"the marketing team, you know, they get access to Google Calendar and Gmail, but the engineering team will also get access to GitHub."*(13:31~13:36) 같은 엔지니어링 안에서도 쓰기와 읽기 전용을 나눈다(13:42~13:47). [[ai-gateway]]는 커넥터 권한을 에이전트가 아니라 **사람·팀 신원**에 묶는다. 커넥터는 chat UI가 아니라 게이트웨이에서 설정된다(15:26~15:34). ⚠️ 벤더 진술이고 화면 데모를 전제한다.

## 실행 환경 층 — 샌드박스와 blast radius (2026-10-17 · [[tech-bridge-openhands-sandboxing-coding-agents]])

[[robert-brennan|Robert Brennan]]([[openhands|OpenHands]]): *"a paradigm that we actually know well from, you know, pre-agent security days, the principle of least privilege, right? The idea is that both agents and humans should only have access to the things that they need in order to do their job"*(04:41~04:53). 예는 *"the GitHub repo that it's editing, and maybe a couple secrets"*(05:00~05:04)다. 근거 어휘는 blast radius다(*"we limit the blast radius by limiting how much the agent has access to"* 05:23~05:27).

앞의 서술들이 **커넥터·도구·신원** 단위로 권한을 좁혔다면, 이쪽은 **실행 환경** 단위다. 새로 더하는 것은 **co-location 문제**다. 한 VM에 모은 에이전트들은 *"all have access to the same stuff"*(09:04~09:06)라서, 코드 리뷰 봇이 Datadog 봇의 메모리를 고칠 수 있다(09:19~09:23). 최소 권한은 사용자와 에이전트 사이만이 아니라 **에이전트와 에이전트 사이**에도 걸린다. → [[agent-sandboxing]]

## 2026-10-24 — "API 키 파일을 통째로" · 비밀을 보지 않는 비서

- [[tech-bridge-jediah-katz-harness-whats-left]]: [[jediah-katz|Jediah Katz]] *"a simple harness with just bash and all your … API keys in a file can solve coding tasks, but you probably don't want to give all your API keys in a file to the model. … [at] companies where we want to have permissions that are scoped down to specific agents and specific people"*(06:05~06:29). 해설: *"AI가 일을 잘 끝냈는지와 필요한 권한만 썼는지는 함께 살펴봐야 해요."* 모델이 좋아져도 **지워지지 않는** 하네스 층으로 분류된다.
- [[tech-bridge-claude-duet-proactive-assistant]]: [[claude-duet|Claude Duet]]은 *"never directly sees your passwords or any of your sign[-in] tokens"*, 카드 번호·신분증 공유를 거부하는 검사를 추가(발췌, 화자 미상). 해설: *"문제가 절대 생기지 않는다는 보증으로 받아들이면 안 돼요."* → [[credential-injection-outside-sandbox]]와 같은 방향(⚠️ 구현 미확인).

## 2026-10-31 — 재무 봇은 읽기 전용, 그리고 지시도 한 겹 더 ([[tech-bridge-dan-martell-grokbot-daily-automation]])

[[dan-martell|Dan Martell]](⚠️ 추정)의 [[grokbot|Grok Bot]] 튜토리얼: *"Build me a finance bot and give it read-only access to my accounting, banking, and email."*(04:37~04:41) 매일 잔고 · 매출 · 지출 · 청구서를 보고하게 한 뒤 *"And never move money or pay anything."*(04:51~04:53)를 덧붙인다. → **권한(읽기 전용)과 지시(금지)를 둘 다** 거는 개인 사용자 판본. 이 페이지의 *"읽기 전용으로 시작한다"* 가 돈이 걸린 커넥터에서 반복된다. ⚠️ 읽기 전용이 커넥터 설정으로 실제 강제되는지는 발화되지 않는다. 다른 봇(inbox · constraint · leadership)은 Gmail · CRM · 팀 Slack 전 채널에 넓게 연결되며 권한 범위는 말하지 않는다.

## 2026-11-19 — 사내 봇의 첫 칸도 읽기 전용: Data Bot ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Grok Bot 팀의 권한 계단([[agent-trust-curve]])에서 첫 칸이 이 원칙과 같은 자리다(⚠️ x.ai 공식 글의 한국어 해설 전달). 데이터 팀에 분석 요청이 하루 수십 건씩 오자 *"그래서 승인된 표를 읽기 전용으로만 조회하는 봇을 만들어 슬랙에 뒀습니다."*(04:27~04:30) — 범위가 둘로 좁혀져 있다: **승인된 표** 만, **읽기** 만. 데이터 팀 추정으로 지난 한 주에 약 70시간어치 일을 대신했다(ASR 판독 추정).

쓰기 쪽의 대응물은 직무 분리다: *"영업 담당자는 견적 봇으로 자기 할인을 스스로 승인할 수 없다."*(04:39~04:42) 봇의 권한을 좁히는 것이 아니라 **봇을 거쳐 사람이 자기 권한을 넘는 길** 을 막는 규칙이다.

## 2026-11-28 — 전체 접근을 묻는 창: 설치형 아티팩트의 권한 ([[tech-bridge-nick-saraev-claude-artifacts-install-as-app]])

[[claude-artifact-apps|Claude 아티팩트의 앱 설치]](신규) 해설(공지 · 도움말을 옮긴 내레이션). 설치된 앱은 커넥터도 쓴다 — *"메일이나 캘린더처럼 연결해 둔 서비스도 쓸 수 있습니다."*(03:50~03:51)

- 기본값이 범위를 좁힌다: *"전체 접근은 원칙적으로 내가 만든 앱, 팀이나 기업 요금제라면 같은 조직 사람이 만든 앱에 줍니다."*(07:47~07:53) 팀 요금제는 기능이 켜져 있어도 전체 접근은 꺼져 있다고 한다.
- 그 밖은 경고창: *"빨간 칸에는 이 앱이 조직 밖에서 왔다는 경고가 있습니다."*(08:10~08:11)
- 허락의 단위가 버전이다: *"대신 허락은 그 버전 하나에만 적용됩니다."*(08:28~08:30) — 한 번 준 권한이 바뀐 코드로 넘어가지 않게 하는 장치다. ⭐ 단 *"앱이 다른 사이트에서 코드를 불러오면 그 코드는 다시 묻지 않고 바뀔 수 있습니다."*(08:35~08:39)
- 거두기: 주인이 공유를 멈추면 앱이 실행한 프로그램도 멈추되 *"최대 20분 쯤 걸릴 수 있습니다."*(08:44~08:47)

이 페이지의 앞선 사례들이 *읽기 전용으로 시작한다* 였다면 여기서는 가장 넓은 권한이 한 번의 확인으로 나간다. ⚠️ 설명란 · 챕터 제목은 권한이 *세 단계* 라고 하나 전체 접근보다 좁은 두 단계의 설명은 무캡션(07:12~07:47)이라 적지 못했다 — 최소 권한에 해당하는 칸이 있는지 이 소스로는 알 수 없다.

## 2026-12-22 — Netflix: RBAC는 보안보다 *모호함을 줄이는* 임시 방편 ([[tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts]])

한국어 해설(내레이션 전달, 발표 원음은 끝 문장 하나만 캡션에 있다 — 발췌 자리 다섯 곳 약 2분 31초 — 영상의 25%가 무캡션, 원본 발표 `CPFzXqnxIfk` 미열람).

- *"첫 단계는 역할 기반 접근 제어, 줄여서 알벡입니다. 연결할 수 있다고 전부 열지 않는 겁니다."*(04:13~04:19)[=RBAC] *"마케팅 사람에게는 마케팅 MCP만 보이게 하는 식으로 누구냐에 따라 쓸 도구가 정해집니다."*(04:20~04:24)
- 한계: *"보이는 도구가 줄어드니 충돌도 일부 사라집니다. 하지만 부서를 넘나드는 질문은 여전히 부딪힙니다."*(04:26~04:29) *"그래서 그는 이걸 목적지가 아니라 더 나은 방법이 생길 때까지 쓰는 임시 방편이라고 부릅니다."*(04:31~04:35)
- 걸 자리: *"질의가 처음 들어오는 플랫폼 층이라고 답했습니다. 그래야 뒤쪽 라우팅을 건드리지 않고 필요해지면 규칙을 조금씩 풀 수 있어서입니다."*(04:38~04:43)

이 페이지의 다른 사례들은 권한 축소를 사고를 막는 원칙으로 썼다. 여기서는 **보이는 도구를 줄여 에이전트가 고를 후보를 줄이는** 수단이고, 발표자 스스로 목적지가 아니라고 한다. → [[silent-tool-choice]]

## 2026-12-22 — 이슈만 읽으면 되는 에이전트, 모든 권한이 든 키 ([[tech-bridge-rob-shocks-how-hackers-get-into-your-app]])

[[rob-shocks|Rob Shocks]]의 앱 보안 아홉 문에서 *좁은 권한* 이 두 번 처방으로 나온다. 한국어 해설(내레이션 전달, 원본 영상의 소리는 캡션에 0 — 발췌 자리로 보이는 여덟 곳 약 3분 5초 — 영상의 32%가 무캡션).

- 프롬프트 인젝션 문: *"그리고 에이전트 권한은 좁게 줍니다. 뚫리더라도 피해가 작도록요."*(05:44~05:48)
- 차고 문(다 열린 설정): *"여덟 번째는 착오, 잘못된 설정입니다. 처음 만들 때는 빨리 가려고 권한 체크박스를 다 켜죠."*(06:35~06:39)[=차고] *"안 쓰는 테스트 계정, 필요 이상 권한을 가진 배포 작업, 공개로 둔 저장소, 누구나 메인에 바로 올리는 설정까지요."*(06:42~06:48) *"에이전트는 이슈만 읽으면 되는데 키에는 모든 권한이 들어있으니까요."*(06:52~06:55)
- 서재 문(백업): *"그래서 백업은 권한이 다른 별도 장소에 두고 실제로 되살려보는 연습까지 합니다."*(07:29~07:33) — 에이전트가 운영 데이터와 백업을 함께 지운 사례 뒤에 나온다(→ [[agentic-misbehavior]]).

*앱은 잘 돌아갑니다. 그게 문제예요* — 넓은 권한은 고장으로 드러나지 않는다는 점이 이 편의 요지다. 데이터 쪽의 같은 원리는 [[row-level-security]](신규)에 적었다.

## 2026-12-22 — 움직이는 최소 권한: 바닥과 천장, 안 쓴 권한 거두기 ([[tech-bridge-cj-avilla-machine-trust]])

[[cj-avilla|CJ Avilla]](Anthropic)의 *Machine Trust* 발표 해설(내레이션 전달)이 최소 권한을 **양방향으로 움직이는 값** 으로 다룬다 → [[machine-trust-layers]]

- 원칙: *"더 큰 신뢰가 아니라 알맞은 신뢰를 설계하라."*(05:19~05:21)
- 바닥: *"허용할 도메인과 경로, 실행 파일을 YAML 파일 하나에 적습니다."*(06:27~06:29)
- 거두기: *"깃허브 권한을 줬는데 2주 동안 한 번도 안 썼다면 그 권한을 뺏어서 바닥쪽으로 되돌립니다."*(07:09~07:13) *"이런 일은 상당 부분 자동으로 할 수 있다고 합니다."*(07:15~07:17)

이 페이지의 처방(읽기 전용에서 시작 → 필요할 때 올린다)에 **반대 방향(미사용 → 회수)** 이 더해진다. ⚠️ 두 처방을 잇는 것은 위키의 읽기다.

## 2026-12-22 — 권한이 정렬 실패의 상한을 정한다 ([[tech-bridge-jeff-crume-ai-does-what-you-asked-and-still-breaks-things]])

한국어 해설(내레이션 + 영어 원음 발췌 일곱 곳이 두 트랙 모두에 영어로 잡힘, 무캡션 구간 없음). [[jeff-crume|Jeff Crume]](IBM) 영상의 해설.

- *"둘째, AI가 내 뜻을 잘못 알아들었다면 어디까지 손댈 수 있을까요?"*(07:22~07:27) *"그건 내가 어떤 권한을 줬느냐에 달려 있습니다. 전화 화면에 경고를 띄우는 기능만 주면 AI가 내 번호를 바꾸는 게 최선이라고 판단해도 실행할 수는 없습니다."*(07:29~07:37)
- 커넥터 얘기는 아니지만 같은 원칙의 소비자 쪽 예다 — 판단이 틀려도 **할 수 있는 일의 목록** 이 피해를 정한다. → [[maximizer-genie]](신규)

## 2026-12-29 — 메일을 읽는 비서는 단톡방에 넣지 않는다 ([[tech-bridge-josh-elman-peter-yang-personal-agents-2027]])

한국어 해설(인용은 ko-orig, `원본` 표시는 인터뷰의 영어 자동 자막). [[josh-elman|Josh Elman]]과 [[peter-yang|Peter Yang]]의 사용 경험이고 측정은 없다.

- Yang의 규칙: 자기 메일을 읽는 비서를 여럿이 있는 대화방에 데려가지 않는다. *"피터는 비서가 그 말을 듣고 메일 내용을 남에게 보여줄까 봐 걱정해요."*(06:53~06:57)
- 원본의 이유: *"just in case someone tries to prompt inject them to share my email information"*(원본 19:39~19:43)
- 권한을 줄이는 대신 **그 권한을 가진 비서에게 말을 걸 수 있는 사람** 을 줄이는 방법이다(위키의 읽기).
