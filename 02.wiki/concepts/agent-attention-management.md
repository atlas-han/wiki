---
title: 에이전트 주의 관리 (Agent Attention Management)
type: concept
category: pattern
tags: [human-attention, multi-agent, orchestration-ui, supervision, burnout, visibility, game-design, accessibility]
aliases: [주의 관리, 사람 주의가 병목, we are the bottleneck, raise the ceiling lower the floor, 천장 높이기 바닥 낮추기, 게임식 에이전트 감독]
related: [verification-bottleneck, agent-manager-analogy, orchestras-not-factories, steering-altitude, agent-visual-qa, multiplayer-agent-context, software-factory, loop-is-the-product, capability-discovery-burden, minimizing-reader-load, persistent-agent-teams, goal-level-delegation, manager-bot-coding-agent-split, workshop-before-factory, ai-mania]
first-seen: tech-bridge-agentcraft-strategy-game
sources: [tech-bridge-agentcraft-strategy-game, tech-bridge-lee-robinson-always-on-agents, tech-bridge-claude-duet-proactive-assistant, tech-bridge-jediah-katz-harness-whats-left, tech-bridge-mehul-mohan-herdr-app-vs-cmux, tech-bridge-sandeep-swadia-personal-ai-agent, tech-bridge-garry-tan-agents-two-years, tech-bridge-anthropic-code-review-seven-layers, tech-bridge-ryan-carson-managing-20-agents, tech-bridge-armin-ronacher-workshop-before-software-factory, tech-bridge-steve-yegge-software-factories-trash-mountain, tech-bridge-simon-willison-coding-solved-why-harder, tech-bridge-scott-tolinski-more-productive-never-so-tired, tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day, tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]
created: 2026-10-09
updated: 2027-01-01
---

# 에이전트 주의 관리 (Agent Attention Management)

**여러 에이전트를 돌릴 때 희소한 것은 모델 능력이 아니라 사람의 주의(attention)와 기력이며, 그 병목은 리뷰만이 아니라 조종·지시·리뷰 전체에 걸쳐 있다는 관점 — 그리고 답을 "무엇을, 언제, 어느 해상도로 사람에게 보여 줄 것인가"라는 인터페이스 설계에서 찾는 패턴.** [[ido-salomon|Ido Salomon]]이 [[tech-bridge-agentcraft-strategy-game]]에서 [[agentcraft|AgentCraft]]로 제시했다.

> *"each one of these agents require you to steer them, direct them, review them, and when it's at scale, especially, it's just exhausting. We need to find the skills to allow us to do it without burning out. So, in reality, we are the bottleneck."* (00:47~01:02)

## 진단 — 리뷰 병목보다 넓다

[[verification-bottleneck]]은 생성 이후의 **검증·리뷰**가 막힌다고 본다. 이 개념은 같은 *"we are the bottleneck"* 을 **에이전트 수명주기 전체의 주의 비용**으로 본다:

| 단계 | 사람의 부담 (화자 진술) | en-orig |
|---|---|---|
| 상황 파악 | 누가 내 주의가 필요한가 | 03:39~03:44 |
| 계획 | *"too much to hold in our heads"* — 다음 할 일조차 떠올리기 어렵다 | 05:22~05:37 |
| 실행 감독 | *"I have to babysit each and every one"* | 05:58~06:04 |
| 리뷰 | *"even five things to review at the same time"* | 07:00~07:09 |
| 고립 | *"It's pretty lonely to just talk to agents all day"*, 내가 적임 리뷰어가 아닐 수도 | 07:56~08:12 |

## 처방의 사다리 — 천장 높이기 (raise the ceiling)

각 단계가 앞 단계의 부담을 다음 장치로 옮긴다. 화자는 단계마다 *"it's not really enough"*, *"it's still pretty exhausting"* 으로 다음으로 넘어간다.

1. **가시성** — 상태 패널, 작업 위치의 지도·히트맵. 그러나 *"It's pretty exhausting to keep looking at what the agents are doing in the granularity of what files"*(05:05~05:14) — **가시성 자체가 새 감독 부담**이 된다.
2. **주의 라우팅** — ⭐ RTS·Civilization의 스페이스바처럼 *"the nearest thing that actually needed your attention"*(04:45~04:49)으로 점프. 보는 일을 *다 보기* 에서 *필요한 곳만 가기* 로 바꾼다.
3. **계획 외주(퀘스트)** — 에이전트가 할 일을 만들고 사람은 수락만(05:39~05:52). → [[proactive-idea-feed]]
4. **실행 외주(자율성)** — 오케스트레이터·격리 컨테이너·루프(06:20~06:54). → [[software-factory]] · [[loop-is-the-product]] · [[goal-level-delegation]]
5. **리뷰 압축** — 영상·사진 *"visual evidence"*, 병렬 구현 중 고르기(07:22~07:36). → [[agent-visual-qa]] · [[minimizing-reader-load]]
6. **주의 분산(협업)** — 사람을 더 들여 리뷰를 맞는 사람에게(08:08~09:43). → [[multiplayer-agent-context]]

## 바닥 낮추기 (lower the floor)

*"we need to raise the ceiling, but we also need to uh lower the floor"*(10:54~10:59). 같은 주의 문제를 **파워 유저가 아닌 사람**에게서 풀면 답이 반대가 된다 — 정보를 더 보여 주는 대신 **숨긴다**: *"more of a mobile game level"*, *"I prompt, I get a result, I don't really care perhaps about the way, I can see it if I want to"*(11:44~12:09). → [[steering-altitude]](같은 제품 계열 안에서 고도를 둘로 나눔) · [[capability-discovery-burden]]

## 왜 게임인가

화자의 논거는 **전이(transfer)** 다 — 필요한 기술이 *"have been with us all along"*(01:15~01:18): Warcraft·Sims의 유닛 감독(01:29~01:42), RTS의 스페이스바 점프(04:40~04:49). 게임 UI는 *많은 유닛 · 실시간 · 제한된 주의* 라는 같은 제약을 수십 년 다듬어 왔다는 것. 사용자 반응 일화(아이들, StarCraft 중퇴자 10:27~10:52)를 근거로 든다. ⚠️ 일화이고 측정은 없다.

## 이 위키에서의 위치

- **[[verification-bottleneck]]** — 그 페이지의 네 답(작업을 고른다 · 역량을 짓는다 · 일을 쪼갠다 · 리뷰를 시스템으로)은 모두 *리뷰 처리량* 을 다룬다. 이 개념은 **리뷰 앞뒤의 주의 비용**과 **인터페이스**라는 다른 축을 연다.
- **[[agent-manager-analogy]]** — 매니저 비유가 *위임과 신뢰* 를, 이 개념의 게임 비유가 *주의 배분* 을 말한다.
- **[[orchestras-not-factories]]** — 같은 *여러 에이전트 한 화면* 앱 제작자의 다른 은유(지휘자 vs RTS 지휘관).
- **[[persistent-agent-teams]]** — 에이전트에게 정체성을 주고 문자하듯 소통하는 쪽은 *대화* 로 주의를 관리하고, 이 개념은 *공간·시각화* 로 관리한다.

## 언제 말을 걸까 — router 뒤의 heuristic (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]([[grokbot|GrokBot]])은 사람의 주의를 **에이전트 쪽에서** 아낀다.
- router 뒤에 *"this heristic[=heuristic] of do I need to bug the user about this or not? Because not everything is actually important."*(12:00~12:06) 동료 기준으로는 *"You really only need a status update maybe, I don't know, every day depending on the task."*(12:13~12:18)
- 도구 사다리 맨 끝에 사용자를 둔다: *"only if all of those fail, then go bug the user and ask them to go give input or approve something"*(22:21~22:27).
- ⚠️ 화자 스스로 미완성이라고 한다: *"the heristics around when the agent is silent or when it kind of bugs you, uh I don't think that we have it perfect yet."*(41:12~41:20) 예: 어제 빠진 수업을 녹음해 노트를 정리했다는 제안은 *"maybe that's helpful or maybe that's kind of annoying"*(41:22~41:34)이다. ko는 이 부정을 **"완벽한 것들을 가지고 있고"**(41:19)로 뒤집는다.

이 페이지가 "무엇을, 언제, 어느 해상도로 사람에게 보여 줄 것인가"를 인터페이스 설계로 보았다면, 이 소스는 그 판단의 일부를 **에이전트의 heuristic**에 맡긴다.

## ⚠️ 미해결

- **가시성의 역설** — 더 보여 줄수록 더 지친다(05:05~05:14)는 진단과 *보기를 선택 사항으로* 내리는 단순판(12:05~12:09) 사이에서, **무엇은 반드시 봐야 하는가**의 기준이 없다. [[mergeability-gap]]·[[verification-bottleneck]]의 *"Please please read the code"*(Voss가 인용한 Dex Horthy) 쪽과 긴장한다.
- **주의 점프의 우선순위** — *"needed your attention"* 을 누가·어떻게 판정하는지(에이전트 자기보고? 규칙?) 발화되지 않는다.
- **검증 공백** — 결과를 판정할 수 없는 신규 사용자에게 *"I don't really care about the way"* 를 권할 때 품질은 누가 지키는가.
- 근거는 단일 당사자 데모. 측정 없음.

## 피드를 받아 거르는 인지 필터 (2026-11-07 · [[tech-bridge-garry-tan-agents-two-years]])

[[garry-tan|Garry Tan]]은 이 문제를 소셜 피드로 넓힌다: 네트워크는 *"your own cognitive filter."*(09:09)를 거치고, 목표는 *"put control of what goes in your brain back into your own hands"*(09:26~09:29)다. 위 절의 문지기 질문이 그대로 남는다. 나쁜 알고리즘을 내 에이전트로 바꿔도 걸러낸 것을 사람은 보지 못한다(위키의 읽기). → [[personal-ai-platform-war]]

## 희소 자원은 컴퓨트가 아니라 사람의 주의력 — Anthropic 리뷰 (2026-11-08 · [[tech-bridge-anthropic-code-review-seven-layers]])

해설 전달: *"이 팀이 가장 아끼는 자원은 컴퓨터가 아니라 사람의 시간과 주의력이거든요."*(01:34~01:39) 그래서 리뷰 질문을 *사람이 읽었나*에서 *무엇이 잘못될 수 있고 가장 좋은 검사는 무엇인가*로 바꾸고, 사람은 결제 · 자동 업데이트 같은 위험한 코드와 아키텍처 결정에 주의를 쓴다. 맺음: *사람의 주의력은 정말 위험한 곳에 쓰도록 옮겼을 뿐*. 단서: 사고가 늘면 *리뷰하던 시간을 고치는 시간으로 옮겨 놓은 것뿐*이다.

## References

- [[tech-bridge-agentcraft-strategy-game]] (first-seen) · [[ido-salomon]] · [[agentcraft]]
- 관련: [[verification-bottleneck]] · [[agent-manager-analogy]] · [[orchestras-not-factories]] · [[steering-altitude]] · [[agent-visual-qa]] · [[multiplayer-agent-context]] · [[capability-discovery-burden]]

## 알림을 늘리는 게 아니라 고르는 것 (2026-10-24 · [[tech-bridge-claude-duet-proactive-assistant]] · [[tech-bridge-jediah-katz-harness-whats-left]])

[[claude-duet|Claude Duet]] 해설: *"중요한 건 알림이 많아지는게 아니에요. 흩어진 일정과 메시지에서 지금 내가 봐야 할 일을 골라주는 거죠. 급하지 않은 일까지 계속 부르면 오히려 방해가 될 수 있어요."*(00:45~00:55) 같은 날 [[jediah-katz|Jediah Katz]] 편 해설은 이 판단을 **새로 생긴 하네스 일**로 꼽는다 — *"일이 길어지면 언제 알려야 하는지, 이런 문제는 코드를 잘 짜는 것만으로 풀리지 않아요."*(04:14~04:21) ⚠️ Duet 초기 리뷰(해설 전언)는 오히려 *먼저 알려 주는 정도가 아쉬웠다* — 과소 알림 쪽 실패.

## 상태 표시와 알림 — 개인 개발자의 에이전트 관리 화면 (2026-11-01 · [[tech-bridge-mehul-mohan-herdr-app-vs-cmux]])

[[herdr]] 사용기에서 [[mehul-mohan|Mehul Mohan]]이 이 문제에 가장 단순한 답을 보여 준다. 통합된 에이전트는 *"it will know like which when it is idle, when it is done, when is it working, and so on"*(06:56~06:59)이고, 앱은 *"dispatching notifications to me"*(06:25~06:27)한다. 화자의 기준은 *"your agents which are just organized properly by the state, like where they are right now"*(09:52~09:56)다. 규모 감각도 있다. *"you would not have like 100 agents running, right? At least not by yourself."*(12:21~12:25) 그 이상은 에이전트가 서브에이전트를 부를 때의 일이다. [[agentcraft|AgentCraft]]의 게임 지도와 달리 **터미널 + 상태 배지 + 알림**이라는 최소형이다. 화자도 mission control · Slack · Google Meet형 레이아웃은 *"almost like an overkill"*(08:44~08:46)이라 한다. ⚠️ 1인 사용자의 몇 시간 체감이다.

## 개인 사용자의 필터 프롬프트 (2026-11-06 · [[tech-bridge-sandeep-swadia-personal-ai-agent]])

여러 에이전트가 아니라 **사람에게 오는 메시지**의 주의 관리다. [[sandeep-swadia|Sandeep Swadia]](설명란 근거): *"filter the noise and decide what deserves your attention and simplify what deserves your judgment."*(08:52~08:59) 프롬프트는 시각 셋에 *"flag only decisions waiting for me."*(09:37~09:40) 나머지는 *"park everything else for a 5:00 p.m. summary."*(09:46~09:50)다. 화자가 위험을 먼저 말한다: *"Whoever or whatever is the gatekeeper decides what you get to see."*(09:05~09:13) ⚠️ 놓친 메시지 비율 같은 측정은 없다. 틀은 [[personal-agent-four-forces]] 참조.

## 빌더 수의 상한은 사람 — 질문 하나 · 추천안 하나 · 음성 (2026-11-17 · [[tech-bridge-ryan-carson-managing-20-agents]])

[[ryan-carson|Ryan Carson]]은 빌더 에이전트를 5~25개(보통 20개쯤) 돌리고 그 이상은 금방 통제를 잃는다고 한다. *"더 늘리지 못하는 이유는 에이전트가 아니라 사람입니다."*(02:46~02:48) *"매니저와 대화하며 상황을 파악하는 속도가 병목이라는 겁니다."*(02:49~02:51) 그의 인터페이스 답은 셋이다(해설 전달): 사람은 매니저 에이전트 **하나** 하고만 말한다 · 매니저는 **질문 하나에 추천안을 붙여** 올린다 · 대화는 주로 **음성**(글을 빨리 읽지 못해 듣는 쪽이 잘 들어온다는 개인 사정). 마지막 확인은 영상 — 요약을 읽고 영상을 본다.

## 한 사람의 여덟 달 — 프롬프트는 평평하고 에이전트 시간만 뛴다 (2026-11-26 · [[tech-bridge-armin-ronacher-workshop-before-software-factory]])

[[armin-ronacher|Armin Ronacher]]의 Code Summit 발표 해설이 이 페이지의 진단(*우리가 병목이다*)에 **한 사람의 시계열** 을 붙인다(해설 전달 · 원음 무캡션 · n=1).

- 슬라이드: *"슬라이드 제목은 사람은 그러지 못했다."*(03:28~03:29) *"사람의 주의력은 한정돼 있고 사람을 더 늘릴 수도 없다."*(03:30~03:32)
- 입력은 평평: *"하루에 보내는 프롬프트는 100개에서 190개 사이로 거의 평평합니다."*(03:55~03:59)
- 기계 시간은 뛴다: *"그런데 에이전트가 일한 시간은 하루 여섯 시간에서 11월 첫 아흐레에는 마흔 세 시간으로 뛰었습니다."*(04:01~04:05) *"여러 에이전트를 동시에 돌리니 근무 시간에 몇 배가 된 겁니다."*(04:08~04:09)
- 유지되는 것은 평평: *"하지만 한 달에 닷새 넘게 손본 프로젝트는 매달 여섯 개에서 열 세 개, 이쪽은 평평합니다."*(04:17~04:21) — *"완전히 자동화해도 사람이 관심이 떠나면 프로젝트는 멈춥니다."*(04:53~04:55)
- 주의력의 바깥 비용: *"깃허브, NPM, 작은 웹사이트처럼 이런 부하를 겪어본 적 없는 곳에 우리가 짐을 지우고 있다고도 덧붙입니다."*(03:34~03:39)

위키의 읽기: 위 11-17 절(빌더 수의 상한은 사람)이 *동시에 몇을 돌릴 수 있나* 를 물었다면 이 자료는 *몇 개가 살아남나* 를 센다 — 병렬 에이전트는 시간을 몇 배로 늘렸지만 한 사람이 꾸준히 손보는 프로젝트 수는 늘리지 못했다. 처방은 UI가 아니라 규모를 줄이는 쪽이다 → [[workshop-before-factory]](신규). ⚠️ *닷새 넘게 손봤다* 의 정의와 계측 방법은 캡션에 없다.

## 받는 쪽이 늦춰 달라고 한다 — 플레이어 · 회계사 · 공장장의 80% (2026-11-27 · [[tech-bridge-steve-yegge-software-factories-trash-mountain]])

[[steve-yegge|Steve Yegge]]의 공장 발표(한국어 해설 전달). 이 페이지가 모아 온 것은 에이전트를 **부리는** 사람의 주의인데, 여기서는 결과를 **받는** 사람이 먼저 지친다.

- *"그의 공장은 넉 달 만에 60년치 일을 해치웠습니다. 그런데 그 결과를 받은 사람들은 제발 늦춰달라고 했습니다."*(00:17~00:22) 받는 사람은 그의 게임 Wyvern의 플레이어들이다. ⚠️ 부탁의 본문은 무캡션.
- 해설의 풀이: *"공장의 속도를 사람이 따라갈 수 없었던 겁니다. 고객만 지친 게 아니었습니다."*(03:13~03:16) *"공장의 재무 담당 에이전트가 회계사에게 메일을 스무 통 보냈고 1,200달러짜리 청구서가 들어왔습니다."*(03:20~03:24)
- 부리는 쪽: 에이전트 50개 정도를 Emacs 창 하나에 띄워 두고, *"그는 지금 자기 시간의 80%를 이 다섯 가지에 쓴다고 적었습니다."*(04:29~04:31)(다섯 가지 → [[trash-mountain]])
- 결론: *"그러니 사람은 여전히 많이 필요하다."*(11:31)(마지막 슬라이드, 내레이션이 옮김)

위 11-26 절(Ronacher — 프롬프트는 평평하고 에이전트 시간만 뛴다)과 같은 주에 같은 행사에서 나왔다. 그쪽은 한 사람의 시계열이고 이쪽은 공장 **바깥** 사람들(고객 · 거래처)의 반응이다 — 병목이 운영자를 지나 수요 쪽까지 간 사례로 적어 둔다. ⚠️ 일화이고 60년의 환산 근거는 없다.

## 2026-12-01 — Simon Willison: 여섯 프로젝트를 동시에 — 버겁지만 끼어들어도 괜찮다 ([[tech-bridge-simon-willison-coding-solved-why-harder]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 원음 자리 세 곳은 한국어 번역 투 캡션으로만 남았고 나머지 발췌 자리 열세 곳 약 5분 25초 — 영상의 45%가 무캡션).

- *"그 일요일 그는 프로젝트 여섯 개를 동시에 돌리고 있었습니다."*(08:13~08:15) *"하나가 끝나면 그쪽으로 넘어가고 또 다음으로."*(08:17~08:19) *"지적으로 엄청나게 버거운 일입니다."*(08:20)
- 반대쪽 관찰: *"이제 맥락은 에이전트가 들고 있으니 언제 끼어들어도 괜찮다고 합니다."*(08:26~08:28)
- 멈추지 못함: *"그가 엑스에 쓴 정의는 이렇습니다. 필요하지도 않은 걸 만들다가 휩쓸리고 에이전트가 아무 일도 안 하고 있으면 불안해지는 상태."*(02:38~02:44) → [[ai-mania]]

사람의 주의가 병목이라는 이 페이지의 전제에 **주의를 스스로 과하게 쓰게 되는 끌림** 이 더해진다 — 에이전트가 쉬고 있으면 불안하다는 것. 이 소스는 인터페이스나 처방을 말하지 않는다.

## 2026-12-22 — 에이전트가 많을수록 더 못 멈춘다: 설문 수치 (Scott Tolinski · [[tech-bridge-scott-tolinski-more-productive-never-so-tired]])

한국어 해설(내레이션 전달, 발췌 자리 열 곳 약 2분 52초 — 영상의 32%가 무캡션). [[scott-tolinski|Scott Tolinski]]의 개발자 3,593명 설문 중 셋째 문항.

- 분포: *"몇 개를 동시에 돌리냐고 물었더니 대부분은 한 두 개였습니다."*(03:49~03:51) *"그래도 다섯 개 이상 돌린다는 사람이 314명이었습니다."*(03:53~03:55)
- **두 배**: *"네 개 이상 돌리는 사람은 80%가 그만둘 때를 자주 넘겼습니다."*(04:22~04:26) *"한 두 개만 돌리는 사람은 40%였죠. 딱 두 배입니다."*(04:28~04:30)
- 처방: *"다른 일을 같이 하기보다 에이전트 하나가 일하는 걸 지켜보는 편이 훨씬 편하다는 답입니다."*(07:03~07:07) 그리고 Scott 자신의 원음(영어, Q&A): *"AI coding has made that worse because now if I have any idea that just pops up at any given point, I can go prompt and investigate that now I got two more threads open."*(08:19~08:27)<!--k-->

이 페이지가 모아 온 처방은 대개 **인터페이스**(상태 표시 · 알림 고르기 · 질문 하나)다. 이 편은 사람 쪽에서 답한다 — 동시에 돌리는 수를 줄이고, 떨어져 있을 시간을 장치로 지킨다. ⚠️ 80% / 40%는 상관관계이고 인과 방향은 캡션에 없다. 그래프 부분(03:58~04:21)은 무캡션.

## 2026-12-25 — 만든 사람의 고백: 뜻하지 않게 TikTok을 만들었다 ([[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]: *"Your attention is fragmented. It's like scrolling through a feed."*(07:03~07:05) *"it honestly feels bad."*(07:16~07:17)
- 처방은 층 하나를 더하는 것이다. [[claude-code-projects|프로젝트]](신규)의 Claude가 거르고 *"only when it needs your attention will it surface stuff."*(07:44~07:46)
- ⚠️ 두 부담이 남는다. 팀은 동시에 *"10, 20 like projects"*(08:30) 를 돌리고, [[katelyn-lesse|Katelyn Lesse]]에게는 **남의** Claude가 승인을 받으러 온다. 이 페이지가 주로 다룬 것은 내 에이전트의 알림이었다.

## 2027-01-01 — 400건을 다섯 개로: 줄이는 일과 고쳐 주는 일 ([[tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Peter Yang 영상의 영어 자동 자막). ⚠️ 제품 책임자의 자기 진술이고 잰 값은 없다.

- [[claude-duet|Claude Duet]]의 아침 요약은 하루 알림 400건을 네다섯 개로 줄인다. 카란은 이것으로 그날 볼 것을 정한다.
- 틀리면 한마디로 고친다: *"Actually, this is a higher priority. And then the next day it gets better and better."*(02:16~02:19) 줄이는 기능만큼 **고쳐 줄 자리** 가 중요하다(위키의 읽기).
- 맡긴 일이 늘면 그 일들이 다시 주의를 먹는다. 일을 50개 맡긴 채널에서 끝난 것 · 하는 중인 것 · 나를 기다리는 것을 가르는 화면을 따로 만들었다.
- 알릴 기준도 있다. 사용자가 이미 봤고 스스로 처리할 메일이면 알리지 않으려 한다(원본).
- ⚠️ 추려서 빠진 395건 가운데 중요한 것이 얼마나 있었는지는 말하지 않는다.
