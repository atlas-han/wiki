---
title: Lauren Tan
type: entity
category: person
tags: [cursor, grokbot, agents, refactoring]
links:
  - https://x.com/poteto
sources: [tech-bridge-grokbot-agent-teams, tech-bridge-lauren-tan-trusting-agents, tech-bridge-pstack-third-party-review, tech-bridge-lauren-tan-2000-prs, tech-bridge-lauren-tan-agent-dev-workflow, tech-bridge-lauren-tan-pocock-podcast-full, tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-theo-coding-is-gardening, tech-bridge-lauren-tan-agents-merge-own-prs, tech-bridge-lauren-tan-all-code-is-slop, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-grok-bot-not-a-chatbot-ai-teammate-ama, tech-bridge-lauren-tan-restate-in-own-words-skills, tech-bridge-theo-prompts-should-feel-delusional, tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]
created: 2026-09-01
updated: 2026-12-25
---

# Lauren Tan

[[cursor|Cursor]] 엔지니어. 본 위키 첫 등장은 MTS 인터뷰의 [[tech-bridge]] 재배포 [[tech-bridge-grokbot-agent-teams]].

## 위키에서 알려진 사실

- [[grokbot|GrokBot]]의 기원이 된 개인 봇 **Benny**(강아지 아바타) 제작자. 동기는 *"제가 자는 동안 에이전트들이 자동으로 버그를 수정"* — Cursor 버그 보고가 감당이 안 되던 상황.
- 일반화된 질문이 제품이 됨: *"모든 사람이 자신만의 봇을 만들고, 정체성을 부여하고, 자체 컴퓨터와 루틴, 자동화 기능 등을 갖출 수 있다면?"*
- 현재 자기 역할을 **디지털 동료들의 매니저**로 규정. 미슐랭 주방 비유 — 직접 요리하지 않고 **수석 셰프로서 품질 관리**.
- 엔지니어 역할론(이 소스의 핵심): 위로는 에이전트 매니저, 아래로는 **코드베이스 관리인**. PM·디자이너가 고품질 코드를 쓸 수 있도록 코드베이스를 좋은 상태로 유지하는 것이 엔지니어 책임.
  - 에이전트가 작동하도록 **리팩토링·재작성에 투자**
  - 규칙·스타일 가이드를 **린트 규칙과 CI 실패로 인코딩** ([[verifiable-goals]]와 동형)
- 레버리지 증거: Cursor에서 대규모 리팩토링·마이그레이션을 대부분 혼자 또는 한 명과 진행. 다른 팀이면 **몇 달~몇 년** 걸렸을 작업.
- 모델 사용: [[grok-4-6|Grok 4.6]]을 엔지니어링에 주로, Fable 등도 병용. 비용 논점 — 본인은 토큰 무제한이지만 고객은 아니다.
- 사내에 유명한 Slack 봇을 남겨둔 이력이 있고, 그것이 GrokBot 패키지화의 단서가 됐다.

## 두 번째 소스 — 59:41 워크숍 (2026-09-12 편)

[[tech-bridge-lauren-tan-trusting-agents]]가 첫 소스의 **방법론을 실제 내용으로 채운다.** 이력이 본인 진술로 확장됐다 — **Cursor 약 5개월**, 그 전 **Meta의 React 팀에서 React Compiler**(지금도 코어 팀), 그 전 **Netflix에서 테크리드 및 약 2년간 엔지니어링 매니저**. X 핸들 `poteto`도 **교차 확인**됐다(*"Potato — E가 들어간 철자"*).

관리와 에이전트를 잇는 유비의 출처가 그 이력이다 — *"관리 스킬과 에이전트를 다루는 법 사이에 유사점이 정말 많다."* → [[agent-manager-analogy]]

### 자기 보고 수치

| 항목 | 값 |
|---|---|
| 지난달 PR | **1,000건** |
| 이번 달(12일 시점) PR | **거의 800건** |
| 하룻밤 자동 병합된 PR | **20건** (main에서 사후 리뷰) |
| GrokBot 리팩터링 | **PR 600건 이상** |
| 평균 PR 크기 | **본인도 모름** (50~1,000줄, 하드 캡 없음) |

> ⚠️ 전부 자기 보고이고 검증 수단이 없다.

### 방법 — 세 기둥

1. **[[agent-verification-skill|검증]]** — 에이전트가 앱을 실제로 띄우고 CPU 트레이스·힙 스냅샷·시뮬레이터로 확인하게 한다. 여기에 [[feature-map]]을 붙여 *"???" 만 적힌 스크린샷 제보* 도 작업이 되게 한다. 도구는 [[pstack|Pstack]].
2. **[[dune-architecture|에이전트 친화 아키텍처]]** — *"가장 짧은 경로가 가장 좋은 경로"*([[shortest-path-architecture]]).
3. **[[hard-vs-soft-enforcement|강제의 층]]** — *"PR에 댓글로 제약을 강제하고 있다면 그건 코드 스멜."*

### 새로 알려진 입장

- **[[greenfield-vs-brownfield-agent-risk|브라운필드가 오히려 안전하다]]** — *"AI 슬롭 이전에 인간 슬롭이 있었다"*, 대기업 인프라는 이미 *가장 능력이 부족한 엔지니어* 를 위한 가드레일이다.
- **[[organic-architecture]]** — 본인 조어. 가드레일 없는 바이브 코딩 코드베이스의 운명.
- **토큰에 대한 정직한 인정** — *"저는 무제한 토큰이 있는 AI 랩에서 일합니다."* 그다음 답은 ROI 트레이드오프다.
- **에이전트의 가치 정의** — *"전에 할 수 없던 일을 할 수 있게 해 주는 것. 제게 그것은 혼자서 코드베이스에 이 수준의 제약을 강제하는 것이었습니다."*
- **맹목적 신뢰를 권하지 않는다** — *"저를 맹목적으로 믿으시라고 권하지 않습니다."*

> ⚠️ **이 소스가 위키의 시점 기록을 흔든다** — 워크숍 당일이 *[[grok-4-6|Grok 4.6]] 발표일이자 그달 12일* 이다. 소스 페이지의 시점 절을 볼 것.

## 제3자가 말하는 이 인물 (2026-09-14 · [[tech-bridge-pstack-third-party-review]])

이름이 밝혀지지 않은 리뷰어가 [[pstack|Pstack]]을 해부하며 이 인물을 소개한다. **위키에 이 인물에 대한 첫 제3자 서술**이다.

> **이 사람은 Lauren Tan, Ninja engineer입니다. Netflix에서 일했고, React 코어 팀의 일원이고요 — React는 들어 보셨겠죠 — 그리고 **SpaceX와 Cursor의 principal engineer**입니다.** (00:00~00:07)

> **기본적으로 시니어 엔지니어의 두뇌를 하나의 스택으로 추출해 놓은 것**입니다. (00:12~00:17)

> ⚠️ **SpaceX 이력은 본인 진술에 없다.** 위 본인 진술은 *Cursor 약 5개월 → 그 전 Meta React 팀 → 그 전 Netflix* 다. **리뷰어 서술로 이력을 갱신하지 않는다. 표시만 한다.** 2026-09-13에 기록한 *설명란의 "xAI GrokBot 워크숍"이 자막에 없다(나오는 것은 SpaceX AI)* 와 **같은 자리를 건드린다.**
>
> ⚠️ *"Ninja engineer"* 가 직함인지 리뷰어 채널의 표현인지 **소스에서 확정되지 않는다.**
>
> ⚠️ **ko 자막이 이 3인칭 소개를 1인칭 자기소개로 바꿔 놓았다** — *"안녕하세요, 저는 닌자 엔지니어 로렌 탄입니다."* **ko만 읽으면 리뷰어가 본인이라고 읽힌다.**

리뷰어가 전하는 입장 하나가 본인 소스에 없다 — ***"나는 계획을 믿지 않는다. 최고의 사양은 코드다."*** **간접 인용으로만 기록한다.** 그리고 *"목표는 더 많은 코드가 아니다. **가장 적은 코드로 최대의 임팩트**"* 도 같다.

영향력의 측면 증거 하나 — *"**우리 친구 Theo**도 그녀의 스킬이 얼마나 대단한지 딥다이브를 했을 정도"*(00:17~00:22). ⚠️ 그 딥다이브는 이 위키에 없다.

## References

- [[tech-bridge-grokbot-agent-teams]] · [[tech-bridge-lauren-tan-trusting-agents]] · [[tech-bridge-pstack-third-party-review]] · [[grokbot]] · [[cursor]] · [[pstack]] · [[persistent-agent-teams]]
- <https://x.com/poteto>

## 세 번째 본인 소스 — 1인 녹화 발표 "지난달 PR 2,000개" (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

09-12 워크숍과 **같은 주제(신뢰)를 진행자 없이 38분으로 압축한 판본**이다. 비교 전체는 소스 페이지의 비교 절에 있다.

- **자기소개가 바뀌었다** — *"SpaceX AI에서 GrokBot을 만듭니다"*(00:03~00:07), *"6개월 전 제가 처음 Cursor에 합류했을 때, **우리가 SpaceX AI의 일부가 되기 전**"*(02:07~02:17), *"Cursor와 SpaceX AI에서의 지난 6개월"*(04:14~04:20). 영상 제목은 *"Cursor&xAI 개발자"* 인데 **자막에 xAI는 없다.** ⚠️ **이 페이지 첫 줄의 "Cursor 엔지니어"를 고치지 않는다** — "SpaceX AI의 일부"의 형태를 화자가 말하지 않으므로 **발화만 기록**한다. 09-14 제3자의 *"SpaceX와 Cursor의 principal engineer"* 에 **본인 발화 쪽 근거가 처음 생긴 것**이지만 직함(principal)은 여전히 본인 진술에 없다.
- **수치** — **지난달 PR 2,000건**(00:07~00:16). 위 표의 *지난달 1,000 · 이번 달 12일 시점 ~800* 과 나란히 두면 **약 한 달 뒤, "지난달" = 워크숍의 그 달**일 개연성이 있으나 **채택하지 않는다**(어림수 *5개월/6개월* 과 미확정 워크숍 날짜에 기댐). ⚠️ 자기 보고.
- **기원** — Cursor 합류 직후 **agents window 성능 문제**를 맡았고, PR 홍수 속에서 트레이스·힙 스냅샷을 손으로 뜨다가 검증 스킬을 만들었다. 동기: *"내가 병목이다"*(04:49~04:51).
- **새 조어·비유** — **정원과 정원사**, **안티패턴은 바이러스처럼 퍼진다**, **코드베이스는 구체화된 스냅샷**(→ [[codebase-gardening]]), GrokBot = **바깥 루프**(→ [[grokbot]]). **"소프트웨어 공장"이라는 말을 싫어한다** — 슬라이드의 그 말에 줄을 긋는다(33:39~33:42). 대안은 여전히 **미슐랭 주방**.
- **새 입장** — *"회사 두뇌까지는 필요 없다, 에이전트는 도구를 잘 쓴다"*(33:05~33:16, → [[company-brain]]). 형식 검증(Lean·TLA+)은 *"여전히 열린 문제"*, *"없어도 검증 스킬로 멀리 간다"*(07:44~08:37).
- **빠진 것** — 워크숍의 **유보가 전부 없다**: *"무제한 토큰이 있는 AI 랩"* 인정, *"맹목적으로 믿지 마라"*, *"평균 PR 크기는 모른다"*, 자동 병합의 서술. **수치는 두 배가 되고 유보는 사라졌다** — 이 인물의 수치를 인용할 때는 워크숍의 유보를 함께 적는다.

## 네 번째 본인 소스 — 대담 발췌 + 한국어 해설 (2026-10-09 · [[tech-bridge-lauren-tan-agent-dev-workflow]])

Tech Bridge의 11:36 **해설 영상**이 원본 대담(`MN9dGgmLyso`, 이 위키에 없음)에서 **본인 발화 약 5분(6구간)** 을 발췌했다. 진행자는 **Matt Pocock**으로 판독(⚠️ 태그와 ko ASR *"몇 포코"* 에만 기댐). 해설은 09-25 발표([[tech-bridge-lauren-tan-2000-prs]])를 *"로렌의 강의"* 로 참고했다고 밝힌다. **대담 날짜는 미발화.**

- **새 발화** — *"the single most important skill that should be in your tool kit is verification"*(01:14~01:21), 에이전트에게 *"hands and eyes"*(01:29~01:35), *"the first skill I built when I joined Cursor"*(01:49~01:54).
- **CLI의 이유를 본인이 처음 말한다** — 일은 판단과 결정론의 *"gradient"*, *"I try to extract out the deterministic parts and turn that into code and just leave only the parts that actually require judgment"*(03:48~03:56). → [[build-a-lever]]
- **GrokBot 첫 버전 = god file 8개** → feature 디렉터리의 기원(05:47~05:55). → [[dune-architecture]]
- **리뷰는 표본** — *"as a quality supervisor on a factory, you can't look at every single item. You sample, right?"*(09:12~09:20). ⚠️ 09-25에 *"소프트웨어 공장"* 이라는 말을 거부했던 것과 대비 — **품질 감독이라는 한 측면에서만** 공장 비유를 받아들인다. → [[agent-manager-analogy]]
- **유보가 돌아왔다** — *"it's very hard to get to this point. I don't want to sell this as (…) something that you can just do easily by using PAC[=Pstack]"*(10:12~10:21). 09-25 발표에 없던 09-12 계열 유보가 대담에서는 본인 발화로 다시 나온다.
- **수치** — *"한 달 PR 2,500개"* 는 **내레이터가 X 프로필에서 인용**(ko 00:11~00:17), 본인 발화 아님, 달 미상. 자기 보고 계열 1,000 → 2,000 → 2,500.
- **소속** — 제목 *"SpaceX - Cursor & Grok Bot 개발자"* 이나 **발췌에 SpaceX는 없다**(본인 발화는 *"joined Cursor"*·*"Grokbot"* 뿐). 위 소속 기록을 바꾸지 않는다.
- ⚠️ en-orig 내레이션은 한국어 ASR의 번역이라 이 인물을 *"Laurent"*·*"Rolfe"*·*"Rowland"*, **"he"** 로 적는다 — 채택하지 않는다.

## 다섯 번째 본인 소스 — 같은 대담의 풀버전 (2026-10-10 · [[tech-bridge-lauren-tan-pocock-podcast-full]])

위 해설 영상이 발췌한 **바로 그 대담의 1:04:03 판본**이다(발췌 6구간이 문장 그대로 있다; `MN9dGgmLyso` 무삭제본인지는 미확정). 진행자 [[matt-pocock|Matt Pocock]]이 **발화로 확인**됐다(*"me and Matt"* 1:01:13). ⚠️ 당사자 진술, 독립 확인 없음.

- **이력·시점** — *"I used to work at Meta on the React team"* 후 번아웃으로 한 달 쉬며 1~2월 사이드 프로젝트 → 그것이 **Pstack의 바탕**(02:37~02:42), 저장소 *"potato noodle"*(`poteto/noodle` 판독, ⚠️ 미확인). ⭐ ***"I joined Cursor in March"***(04:20~04:23) — 이 페이지의 *"약 5개월"*(09-12)·*"6개월 전"*(09-25)과 정합. Netflix 이력도 다시 나온다(*"context not control"* 40:30~40:39).
- **소속** — *"before I joined cursor uh which is now SpaceX AI"*(00:58~01:04). 09-25의 *"SpaceX AI의 일부가 되기 전"* 보다 강한 표현이지만 형태는 말하지 않는다 → **이 페이지 첫 줄을 고치지 않는다.** 제목은 *"Cursor & Grok Bot 개발자"*, 설명란은 *"pstack 개발자"*.
- **수치** — 진행자가 X 게시물을 *"how I shipped 2,500 PRs last month"*(00:09~00:12)로 인용, 본인은 같은 대화에서 *"2,000 PRs"*·*"2,000 and 2,500 pull requests last month"*(38:34~38:53). ⚠️ 09-25 강연(2,000)과 어긋나며 해소하지 않는다. *"the 2,500 PRs, they're not obviously like 2,500 features (…) a lot of the work actually is spent on gardening"*(44:55~45:06).
- **새 입장** — 도메인 전문성은 *"more important than ever"*, 병목은 *"the transfer of your intent"*(05:48~07:18) · *"the new job of the engineer is really to (…) spend time on the environment"*(25:10~25:15) · 안쪽 루프 = **Cursor projects 코디네이터 에이전트**, 바깥 루프 = GrokBot(42:55~43:00) · 시작 질문은 *"how do I get to the point where my agent can merge its own code?"*(38:38~38:45) · ⭐ 다크 팩토리냐는 질문에 ***"It kind of is"***(50:49) — chief of staff *"more than 10"*, Pstack *full autopilot*(PR마다 verifier 에이전트 퍼징), 아침에 커밋 히스토리로 사후 리뷰 · one-way door엔 *"I don't really have the answer to"*(56:29~56:34).
- **유보와 인정이 함께 있다** — *"very hard to get to this point"*(50:13~50:18), *"quite token intensive"*(52:21~52:24), 첫날 자동 머지가 *"very scary"*(53:18~53:20). 09-25 강연에서 사라졌던 유보가 이 대담엔 있다.
- **"소프트웨어 공장"** — 09-25엔 줄을 그었지만 여기선 *"Not because (…) it's not accurate"*(10:19~10:22). 소스 페이지의 Contradiction 절.

## 제3자의 2차 요약 — 다섯 단계 루프 · 1시간 자동 머지 · "inverse pyramid" (2026-11-03 · [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]])

[[rob-shocks|Rob Shocks]](설명란 근거)가 Lauren의 글과 영상을 요약한다. **본인 발화가 아니다.** 원 글 링크가 없고, 설명란의 x.ai *Grok Bot for Engineering* 가이드가 그 글인지도 확인하지 않았다.

- **팀 엔지니어 봇** — *"Lauren has a post exactly on this. It's basically about making a team engineer bot. Then you add it to Slack and tag it whenever you want some coding done."*(01:38~01:47)
- ⭐ **다섯 단계 루프** — Slack 채널 감시 → GrokBot이 Linear 티켓 생성 → Cursor Cloud agent가 자기 컴퓨터에서 재현 → *"what she calls a fix and fuzz pull request with a small swarm of agents"*(03:24~03:28) → *"if the fuzz is clean, it will just ping her on Slack, and then it goes and auto merges after an hour unless she asks for changes."*(03:52~04:00) **1시간 대기 후 자동 머지라는 조건은 이 위키에 처음 기록된다.** 10-10 풀버전은 *"my agents are merging their own pull requests"* 와 아침 사후 리뷰까지만 말했다. → [[pstack]]
- ⭐ **"inverse pyramid"** — *"Lauren's answer to this is what she calls the inverse pyramid. There are four levels"*(05:11~05:17). 코드베이스 · 정적 분석 · prose(규칙 파일) · 사람 리뷰 순이다. ⚠️ **09-25 본인 발표와 어긋난다.** 거기서는 "다섯" 층이었고(이름이 붙은 묶음은 넷), 최하층은 "사람만 강제할 수 있는" **스타일 가이드**였다. 이 이름도 본인 발화로는 확인되지 않았다. 발표자가 *"Her exact line"*(05:24~05:27)이라며 옮긴 문장은 09-12와 10-09 발화를 합친 모양이다. → [[hard-vs-soft-enforcement]]
- 미슐랭 주방(04:24~04:31), GrokBot 루틴으로 맥락을 모아 *"her outer loop"*(10:18~10:20)에 넣는 것은 기존 기록과 같다.
- ⚠️ 발표자의 토큰 경고: *"that's something fine for someone like Lauren who has a ton of inference and credits to throw at these kind of things."*(10:22~10:28) 본인의 *"quite token intensive"*(10-10)와 같은 방향이다.

## 다른 실무자가 인용하는 이름 — Theo의 정원사 (2026-11-11 · [[tech-bridge-theo-coding-is-gardening]])

[[theo|Theo]]의 영상을 정리한 해설이 끝에서 Lauren을 부른다: *"리액트 컴파일러 팀의 로렌도 같은 비율로 있었죠."*(05:42~05:43) 설명란은 *"Lauren(@poteto)의 게시물"* 을 링크한다(위키 미열람). ⚠️ *비율*(머지 그래프의 수치)인지 *비유*(정원사)인지 ASR로 정해지지 않는다. 바로 뒤가 *"모든 팀에는 정환사가 필요하다."*(05:43~05:46)[=정원사]라서 비유 쪽으로 읽힌다(위키의 읽기). → [[codebase-gardening]]

09-13 [[tech-bridge-pstack-third-party-review]]의 *"우리 친구 Theo"* 가 그녀의 스킬을 딥다이브했다는 언급과 함께, 두 사람이 서로를 참조하는 고리가 하나 더 생겼다.

## 일곱 번째 소스 — 한국어 10분 요약, 그리고 워크숍 날짜의 단서 (2026-11-14 · [[tech-bridge-lauren-tan-agents-merge-own-prs]])

Tech Bridge의 AI 음성 해설(10:14)이 Maven 워크숍 *"How Cursor Turned AI Agents Into Better Engineers"*(설명란 **2026-08-12**)와 본인 글(*The Complete Guide to pstack Pt. 1* · *Loops You Can Trust*)을 신뢰 곡선 순서로 요약한다. 새 원음은 두 조각 — *"I woke up today and there were like 20 PRs landed and I just reviewed them on main"*(00:17~00:22) · *"before AI slop we had human slop"*(06:16, Meta 모노레포 품질에 대한 농담). 해설 전달 수치: 7월 PR 거의 1,000 · 8월 커밋 2,000+ · **9월 PR 2,500**(공개 게시물 조회수 460만+). 설명란의 소속 표기는 *"Cursor와 Grok Bot을 만드는 SpaceX AI 엔지니어"*.

⚠️ 이 Maven 워크숍이 [[tech-bridge-lauren-tan-trusting-agents]](09-12, 59:41)와 같은 것이라면 그 녹화일은 **2026-08-12** 다 — 사례 · 수치가 겹치지만 직접 증거는 없어 *유력(추정)* 으로만 둔다.

## 여덟 번째 소스 — *All Code Is Slop (Except Mine)*, 10월 성적표 (2026-11-17 · [[tech-bridge-lauren-tan-all-code-is-slop]])

AI Engineer Code Summit 발표의 한국어 해설(11:11). 원음은 캡션에 남지 않았고 전부 해설 전달이다. 소개: Meta · Netflix · Cursor를 거쳤고 React 코어 팀에서 React Compiler를 만들어 왔다 — *"지금은 스페이스 엑스 AI에서 그록봇이라는 제품을 만듭니다."*(00:49~00:51) (설명란 표기 `SpaceXSI Grok Bot 팀`).

- **10월 수치**: 한 사람 PR 3,127개, 팀 10,926개(설명란 — 캡션은 *1926* · *19,226* 으로 갈린다), 6월 팀 809개. 되돌린 커밋 비율 6월 0.98% → 8월 이후 0.47% 안팎. 10월에 PR을 올린 사람 227명. 앞선 소스의 *7월 ~1,000 · 8월 2,000+ · 9월 2,500* 다음 달 값이다.
- **뒤집힌 피라미드** 가 이번에는 코드베이스 · 정적 분석 · **검증** · 글로 쓴 지시 · 사람 리뷰 — *검증* 이 독립된 층으로 들어갔다. → [[hard-vs-soft-enforcement]]
- **타이머 183개** — Cursor에서 9월 9일 `setTimeout` 한 줄과 *괜찮다* 는 주석이 10월 17일 183개로 퍼진 사건. 그래서 GrokBot 팀은 주석의 99%를 금지(65,824 → 1,227). → [[codebase-gardening]] · [[comments]]
- 검증 쪽 새 사실: TLA+ 모델 검사 · Lean 증명을 *실험 중* 으로 쓴다. → [[ai-formal-verification]]
- 성적표의 빨간 숫자: 대기 중 메모리 +12%, 대기 중 CPU +100%. *"텐의 표현은 여러 면에서 나아졌다 였습니다. 전부는 아닙니다."*(09:09~09:11)
- 본인 X 게시물(해설 인용): *"이건 사람이 빠진 무인 공장이 아니다."*(10:41~10:43) — 10-10 대담의 *"It kind of is"* 와 나란히 둔다(맥락 미확인). → [[software-factory]]

## 아홉 번째 소스 — Lightcone *The Rise Of AI Coworkers* 해설 (2026-11-19 · [[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Y Combinator Lightcone에 제품 매니저 [[roman-ugarte|Roman Ugarte]]와 함께 나온 인터뷰의 한국어 해설(11:10). ⚠️ **원음 발췌 열두 곳이 전부 무캡션 — 본인 인용 0.** 아래는 내레이션이 받아 옮긴 것이다. 소개는 소속 없이 *"그록 봇이라는 제품을 만든 핵심 팀의 엔지니어입니다."*(00:41~00:43) — 이 편은 Cursor를 말하지 않는다(설명란 공식 글은 x.ai, tags `SpaceXSI` · `xAI`).

- **봇과 Slack에서 일한다** — 봇 이름은 *포테이토*(철자 미상, 본인 X 핸들은 `poteto`). X에서 본 영상 링크 하나로 시작해 *"코드 편집기를 한 번도 열지 않고 대화 200개로 기능 하나가 나왔습니다."*(05:29~05:32) 동료와 PM이 같은 스레드에서 의견을 냈다.
- **리드 봇 일화** — 한 엔지니어의 피드백을 리드 봇이 다른 봇들에게 그대로 퍼뜨렸다(장면은 무캡션, 설명란은 *꾸짖고 있었다*). → [[persistent-agent-teams]]
- **가장 작은 고리부터** — *"에이전트는 이미 코드를 씁니다. 그런데 그 코드를 돌려 보는 건 누구일까요? 준비가 안 된 팀에서는 사람입니다."*(07:03~07:08) 그 고리가 믿을 만해지면 바깥 고리(지표 알림 → 봇이 재현 · 수정 · 확인)를 얹는다. → [[agent-verification-skill]]
- ***소프트웨어 공장* 을 좋아하지 않는다** — X 글(해설 전달): *"필요한 건 좋은 소프트웨어 엔지니어링 그리고 토큰을 옳은 곳에 쓰는 일이라고요."*(06:53~06:57) 11-17 편의 *무인 공장이 아니다* 에 이은 두 번째 기록. → [[software-factory]]
- **에이전트는 유지 보수로** — *"버그와 성능은 봇에게 맡기고 제품 고민은 사람이 하는 겁니다."*(11:00~11:02)
- ⚠️ **월 PR 4,000** — *"우가르테에 따르면 텐 한 사람이 한 달에 올리는 PR이 4,000개입니다."*(09:01~09:04) 위 여덟 번째 소스의 10월 3,127과 다르다. 어느 달인지 없는 동료의 어림수라 모순으로 치지 않고 나란히 둔다.
- 내년의 바람: 봇마다 전화번호와 신용카드. 봇끼리의 대화에 대해서는 *"공식 통로를 열어주면 봇은 그 통로를 쓴다는 게 텐의 생각입니다."*(08:57~08:59)

## 2026-11-25 — 열 번째 소스: X 라이브 Q&A 해설 — 봇 12개 · 50개에서 합침 · *글은 직접 쓴다* ([[tech-bridge-grok-bot-not-a-chatbot-ai-teammate-ama]])

[[matt-palmer|Matt Palmer]](신규)와 함께 [[grokbot|Grok Bot]] 정식 버전을 발표한 주(11월 13일 금요일 밤)에 X 라이브로 시청자 질문에 답한 것의 한국어 해설. ⚠️ **본인 원음은 전부 무캡션** — 아래는 내레이션이 받아 옮긴 것이다.

- **자기 봇의 수**: *"12개쯤 쓴다면서도 그렇게 많을 필요는 없다고 했습니다."*(02:24~02:28) *"로런 자신도 처음엔 50개짜리 봇 팀을 꾸리려다 관리하는 일만 늘어서 대부분 합쳤다고 합니다."*(03:01~03:05) 남긴 것은 *"X 계정을 관리하는 봇, 개발을 맡는 봇, 개인 비서 봇입니다."*(03:09~03:12) → [[persistent-agent-teams]]
- **봇은 코딩하지 않는다**: *"봇이 직접 코딩을 하면 그 일에 매달려 다른 일을 못 합니다."*(04:26~04:30) *"클라우드 에이전트는 자기 컴퓨터에서 코드를 고치고 끝나면 사라집니다."*(04:31~04:32) → [[manager-bot-coding-agent-split]]
- **Grok Bot에 붙인 이름**: ASR *바깥 꼴*(더빙 *outer shell*) — 판독되지 않는다. 뜻풀이는 *"일에 필요한 맥락을 사람 대신 모아오는 역할이라는 뜻입니다."*(04:44~04:47) ⚠️ 위 절들의 *바깥 루프* 와 같은 말일 수 있으나 정하지 않는다([[inner-outer-meta-loops]]).
- **가장 흔한 실수**: 봇을 너무 작게 쓰는 것(ASR 판독 — 설명란 근거). 설명의 본문은 무캡션이고 받는 줄만 있다 — *"점심 주문이나 장보기 같은 일상부터 혼자서는 벅찬 큰 프로젝트까지 맡겨보라는 겁니다."*(07:17~07:21)
- **맡기지 않는 것**: *"글쓰기는 생각하는 과정이라 정보는 봇에게 모아 오게 해도 글은 직접 쓴다고 했습니다."*(07:52~07:58) → [[learning-by-thinking]]
- 일상: 회의에 대신 들어가 회의록을 쓰는 기능과 Slack 팀 봇을 아끼는 기능으로 꼽았고, 회의하느라 바쁠 때 치과 예약을 바꾸는 전화를 봇에 맡긴다고 했다.
- 사용량 불만에는 설정의 사용량 화면부터 보라고 답했다(무엇별로 거르는지는 판독 불가).

## 2026-12-22 — Latent Space 대담 해설: 가장 아끼는 스킬은 한 문장, 그리고 스킬을 줄이는 이유 ([[tech-bridge-lauren-tan-restate-in-own-words-skills]])

12-06 업로드. Matt Palmer와 함께한 Latent Space 대담(*Why Bots are Hot* — 설명란 표기)의 한국어 해설(내레이션 전달, 대담 원음 인용 0 — 발췌 자리 아홉 곳 약 3분 24초 — 영상의 37%가 무캡션. 원본 대담 `wyM8cSv85hk` · pstack 저장소 미열람).

- 가장 아끼는 스킬: *"사용자의 목표가 뭔지, 어떤 문제를 풀려는지 네 말로 다시 말해 보라는 겁니다."*(00:35~00:39) → [[restate-in-own-words]](신규)
- 스킬을 쌓지 않는다: *"그럼 이런 요령을 스킬로 잔뜩 모아두면 좋을까요?"*(03:10~03:11) *"로린의 답은 반대입니다."*(03:11~03:13)[=Lauren] 해법은 *부를 때만 쓰는* 설정 한 줄 — *"실제로 피스텍 저장소를 열어보면 스킬 쉰 아홉개 가운데 쉰 여덟 개에 이 줄이 붙어 있습니다."*(04:06~04:10)[=pstack]
- 스킬의 정의: *"로렌은 스킬을 저장해 둔 프롬프트라고 부릅니다."*(04:20~04:22)
- 채점자의 계열: *"모델은 자기와 같은 집안 모델이 쓴 답을 더 좋게 쳐줍니다."*(06:04~06:06) *"그래서 채점자는 일부러 다른 회사 모델로 고릅니다."*(06:08~06:10) → [[skill-evals]]
- 스킬의 수명: *"그렇게 공들인 스킬 묶음도 로렌은 결국 지워질 거라고 봅니다."*(06:27~06:29) *"로렌은 6개월에서 1년이면 그 부분이 점점 줄 거라고 예상합니다."*(07:16~07:18) → [[harness-pruning]]
- 다시 꺼낸 숫자: *"로렌은 지난 발표의 숫자를 다시 꺼냅니다."*(07:31~07:34) ⚠️ 그 숫자(07:36~07:59)는 무캡션 — 위 11-17 절의 10월 성적표인지는 확인할 수 없다.

⚠️ 본인의 말은 한 마디도 원음으로 잡히지 않았다. 위는 전부 내레이션이 옮긴 것이다.

## 2026-12-22 — 트윗 한 줄이 남의 영상 제목이 되다: *프롬프트는 조금 미쳐 보여야 한다* ([[tech-bridge-theo-prompts-should-feel-delusional]])

[[theo|Theo]]의 영상 *Your prompts should feel delusional* 의 출발점으로 인용된다(한국어 해설(내레이션 + Theo의 영어 원음 발췌 아홉 곳 약 3분 21초 — 영상의 39%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 영상 `DkNUoPbqdQ4` · PR 원문 미열람)). *"시작은 그록봇을 만든 개발자 로렌탄의 트윗 한 줄이었습니다. 프롬프트는 조금 미쳐 보여야 한다."*(00:26~00:31)[=Lauren Tan] 트윗에 붙은 예시 넷: *"이 앱을 100배 빠르게."*(00:34~00:36) *"코드 절반을 지우되 아무것도 깨뜨리지 말 것. 지금까지 고친 버그를 전부 테스트로 만들 것. 코드의 숨은 규칙을 모두 찾아 증명하거나 반례를 찾을 것."*(00:37~00:46) → [[delusional-prompts]](신규). ⚠️ 위키는 트윗 원문 · 날짜를 확인하지 않았다.

## 2026-12-22 — 열한 번째 소스: Matt Palmer 라이브 대담 — *공장은 트리거 하나와 루프 하나* ([[tech-bridge-lauren-tan-dont-build-factory-yet]])

한국어 해설 — 대담 영어 원음 발췌가 ko-orig에 잡혀 있다(무캡션 구간 없음, 발췌 화자 배정은 위키의 추정). 이 인물의 앞선 해설들 상당수가 원음 0이었던 것과 달리 **본인의 영어 문장이 캡션에 있다.**

- 정의: *"So I prefer to just call it what for what it is, which is an automation."*(01:34~01:36) *"if you don't have a good loop, you should fix that, right, before you start automating it."*(11:58~12:02) → [[factory-is-trigger-and-loop]](신규)
- 말에 대한 태도: *"I didn't call it a weasel word. I think maybe in hindsight that was a bit too harsh of a term"*(00:36~00:40)
- 비싼 글: 피라미드 아래 두 층(규칙 · 스킬 같은 글, 사람의 리뷰)에 *"엄청 비싸다."* — *"you start your conversation and you're like, Why am I already at like 10% context window used? That's why"*(05:06~05:10)
- 토큰 공주: *"그녀는 토큰을 무제한으로 쓰는 회사에 다녀서 토큰 공주라는 놀림도 받았답니다."*(05:48~05:52)
- 퍼징: *"But I've been thinking like given enough tokens, all bugs are shallow."*(07:20~07:22)
- 장비부터 사는 친구: *"so that's almost like this beginner trap, right?"*(08:18~08:19)
- 배우는 법: *"if you want to learn anything you should build it a thousand times."*(10:18~10:22) — 그리고 Ira Glass의 *The Gap* 을 소개했다.

⚠️ 화자 배정은 내레이션 문맥에 따른 위키의 추정이다. 원본 대담(`7_kbBlaCQ9k`) 미열람. 원음 ASR의 *Grokbuild, formerly known as Crusor*(Cursor)는 그대로 두었다.

## 2026-12-25 — 열두 번째 소스: 스트리머 xQc의 게임 훈수 ([[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]])

한국어 해설(내레이션 + 방송 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 용어를 모르면 AI에게 묻는다: *"hey, I don't know the terminology for graphics. Tell me, and then it will tell you what they mean."*(00:55~01:00)
- 무엇을 만들지 모르면 몇 가지를 만들게 하고 써 본 뒤 고른다. 게임 안에 설정창을 두고 중력 같은 값을 그 자리에서 바꿔 본다(둘 다 내레이션). → [[prototype-wide-then-one-deep]](신규)
- [[xqc|xQc]](신규)가 붙여넣은 *로렌이 보내준 자료* 의 내용은 캡션에 나오지 않는다. ⚠️ *Is it fun?* 을 말한 사람은 특정되지 않는다.
