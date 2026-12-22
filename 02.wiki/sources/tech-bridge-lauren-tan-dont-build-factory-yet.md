---
title: "Tech Bridge — AI 코드 공장부터 짓지 마라, 나쁜 루프만 빨라진다 | Lauren Tan (한국어 해설): 공장이라는 말 · 트리거 하나 루프 하나 · 나쁜 루프를 자동화하면 · 글은 비싸다 · 사람보다 꼼꼼한 검사 · 장비부터 사는 친구 · 처음엔 내가 공장 · 실력은 실수로 쌓인다"
type: source
tags: [lauren-tan, matt-palmer, grokbot, grok-build, software-factory, automation, triggers, routines, agent-loop, inverted-pyramid, skills-token-cost, evals, human-review-cost, fuzz-testing, property-based-testing, beginner-trap, ship-at-85, do-things-that-dont-scale, taste, the-gap, ira-glass, paul-graham, commentary-format, korean-narration, english-original-captured, english-dub, video]
source-url: https://www.youtube.com/watch?v=bbAdQqoKlQM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lauren Tan × Matt Palmer 라이브 대담 `7_kbBlaCQ9k` (위키 미열람)
date-published: 2026-12-14
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — AI 코드 공장부터 짓지 마라, 나쁜 루프만 빨라진다 (Lauren Tan)

[[tech-bridge|Tech Bridge]]의 **12:28 한국어 해설, 공식 챕터 9.** [[grokbot|Grok Bot]]을 만드는 [[lauren-tan|Lauren Tan]]이 진행자 [[matt-palmer|Matt Palmer]]와의 라이브 대담(*Software factories, the future of engineering, and mindset*)에서 한 말을 따라간다. 줄기는 한 문장이다 — 소프트웨어 공장은 **트리거 하나와 루프 하나** 일 뿐이고, 루프가 나쁜 코드를 내고 있다면 자동화는 그 나쁜 결과를 더 빨리 쏟아낼 뿐이다. → [[factory-is-trigger-and-loop]](신규) · [[software-factory]]

해설의 질문: *"공장은 언제 지어야 할까요? 그리고 내가 일하는 방식은 지금 그 근처에라도 와 있을까요?"*(00:20~00:25)

해설의 답: *"아직 쓰는 사람이 없다면 소프트웨어 공장이라는 말은 잠시 꺼두세요. 대신 오늘 하나를 만들어 내놓으세요."*(12:18~12:25)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)에 **한국어 내레이션과 대담 영어 원음이 함께** 잡혔다. `en-orig`는 영어 **더빙의 ASR** 이다(인용하지 않음, 판독 대조용). **인용은 한국어 · 영어 모두 ko-orig다.** ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> ⭐ **원음이 있다.** 12-01 회차 세 편과 달리 발췌 자리의 영어가 캡션에 있고, ko-orig에 무캡션 구간이 없다. ⚠️ 그러나 **발췌의 화자 이름은 캡션에 없다** — 아래 〔Lauren Tan〕 · 〔Matt Palmer〕 표시는 내레이션 문맥으로 정한 위키의 추정이다. 영어 원음 ASR의 말 더듬 · 반복(*all all you've done*)은 그대로 두었다.
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 대담(`7_kbBlaCQ9k`)을 열지 않았다. 해설이 고른 발췌만 보았다.

## 1. 훅 (00:00~00:27)

- *"AI 코드 공장 아직 짓지 마세요. 나쁜 로프만 더 빨리 돌아갑니다."*(00:00~00:02)[=루프]
- 〔Lauren Tan〕 *"Well, all all you've done is you've created a new problem for yourself where you now have to review like a thousand pull requests that are all crap."*(00:05~00:12)
- *"그록봇을 만든 개발자 로렌탄의 경고입니다."*(00:13~00:15)[=Grok Bot · Lauren Tan] → [[lauren-tan]] · [[grokbot]]

## 2. 공장이라는 말 (00:27~01:30)

- *"너무 흐릿해서 아무 뜻이나 갖다 붙일 수 있다는 거죠."*(00:29~00:33)
- 〔Matt Palmer〕 *"You called it a weasel word, I believe."*(00:34~00:36) 〔Lauren Tan〕 *"I didn't call it a weasel word. I think maybe in hindsight that was a bit too harsh of a term"*(00:36~00:40) *"the word software factory, I think is very ambiguous and uh it's like so broad that you can really contort it to mean anything."*(00:45~00:53)
- 사는 물건이 아니다: *"how do I build a factory? Like do I have to buy it from someone?"*(01:00~01:04) *"basically you can build one of your own."*(01:09~01:13)
- 내레이션: *"그러니 이제는 에이전트 결과를 실제로 좋게 만드는 구체적인 기법을 얘기하자고 합니다."*(01:19~01:23) ⚠️ 바로 앞의 *본인 그래도 똑같이 썼습니다*(01:15)는 판독하지 못했다.
- *"답은 허무할 만큼 단순합니다. 공장은 그냥 자동화라는 겁니다."*(01:29~01:32)

## 3. 트리거 하나, 루프 하나 (01:30~02:44)

- 〔Lauren Tan〕 *"So I prefer to just call it what for what it is, which is an automation."*(01:34~01:36) *"if you use uh Grokbot or Grokbuild, formerly known as Crusor, like we have these things called triggers or routines, right?"*(01:39~01:45)[=Cursor] *"every time I get an email or uh every time someone posts on Slack, uh or I can even do like a a cron routine"*(01:52~01:58)
- 〔Matt Palmer〕 *"This is the good stuff, right? So this is a hot take. A factory is just an automation, right?"*(02:01~02:05) 〔Lauren Tan〕 *"Yeah, yeah, exactly."*(02:06)
- 내레이션의 비유 — **알람 시계**: *"알람 시계를 떠올려 보세요. 정한 때가 되면 저절로 울리죠? 이 언제 를 트리거라고 부릅니다."*(02:07~02:11) *"트리거가 울리면 에이전트가 코드를 쓰고 확인하고 문제가 있으면 다시 고칩니다. 이 반복이 루프예요."*(02:11~02:17)
- 예: *"사용자가 버그를 메일로 보내면 클라우드 에이전트가 바로 고치러 갑니다."*(02:21~02:25) *"진행자 맷 팔머는 아이폰 앱이 죽으면 그 기록을 에이전트에게 넘겨 고치게 했습니다."*(02:25~02:30) *"이상한 봇이 민감한 주소를 두드리면 에이전트가 로그부터 뒤지게 해 두기도 했고요."*(02:32~02:36)
- *"정리하면 공장은 트리거 하나와 루프 하나입니다."*(02:36~02:38) → [[factory-is-trigger-and-loop]]

## 4. 나쁜 루프를 자동화하면 (02:44~04:16)

- 나쁜 루프: *"에이전트가 엉성한 코드를 쓰면 사람이 앱을 켜고 이리저리 눌러보며 검사합니다."*(02:48~02:53) *"문제를 찾으면 다시 시키고 또 엉성한 코드가 나오죠."*(02:54~02:56)
- 〔Lauren Tan〕 *"if you, for example, try to automate this loop, right, where your agent is not writing good quality code and you are a bottleneck, then like how do you even do that?"*(02:59~03:08) *"you've wasted a bunch of tokens"*(03:21~03:22)
- **티셔츠 공장**: 〔Lauren Tan〕 *"If you have a factory and it produces like the lowest quality slop t-shirts ever"*(03:37~03:42) *"why would you want to automate that?"*(03:46~03:48) *"you work on that first before you even think about throughput, you think about quality."*(03:54~03:56) → [[ai-slop]]
- **순서와 신호**: *"그래서 순서는 이렇습니다. 먼저 에이전트가 좋은 코드를 쓰고 결과를 스스로 검사하게 만든다."*(03:58~04:03) *"대충 한 번 시켜두고 자리를 떠도 에이전트가 알아서 PR을 머지할 수 있는가? 그게 될 때 비로소 트리거를 붙입니다."*(04:05~04:12)

## 5. 글은 비싸다 (04:16~06:01)

- **거꾸로 선 피라미드**: *"에이전트를 고쳐줄 때마다 그 고침을 위쪽 층으로 올리라는 겁니다. 코드 구조, 린트 같은 자동 검사, 그리고 검증이요."*(04:22~04:28) *"에이전트가 깜빡할 수도 없고 토큰도 들지 않죠."*(04:31~04:33) → [[hard-vs-soft-enforcement]]
- 아래 두 층: *"규칙이나 스킬 같은 글, 그리고 사람의 리뷰입니다. 그녀가 이 두 층에 직접 써놓은 말이 있습니다. 엄청 비싸다."*(04:36~04:42)
- **스킬 설명의 값**: *"스킬은 설명이 전부 하나로 이어붙어서 대화를 시작할 때마다 에이전트에게 먼저 읽힙니다."*(04:44~04:49) 〔Lauren Tan〕 *"you start your conversation and you're like, Why am I already at like 10% context window used? That's why"*(05:06~05:10) *"not just for you, but everyone working in your codebase is just wasting tokens."*(05:23~05:26) → [[agent-skills]]
- 평가도 값: *"게다가 그 글이 정말 효과가 있는지 알려면 평가를 돌려야 합니다. 다른 AI에게 채정을 시키는 식이죠."*(05:28~05:32)[=채점] *"그런데 새 모델이 나올 때마다 다시 돌려야 합니다."*(05:35~05:36) → [[skill-evals]]
- **사람 리뷰는 더 비싸다**: *"엔지니어 연봉을 일한 시간으로 나눠보세요."*(05:41~05:43) *"PR 하나를 한 시간 꼼꼼히 보면 그 값은 토큰보다 훨씬 비쌀 가능성이 큽니다."*(05:44~05:48)
- 토큰 공주: *"그녀는 토큰을 무제한으로 쓰는 회사에 다녀서 토큰 공주라는 놀림도 받았답니다."*(05:48~05:52) *"그래서 오히려 남들이 돈을 아끼게 돕고 싶다고 합니다."*(05:54~05:56)

## 6. 사람보다 꼼꼼한 검사 (06:01~07:41)

- 검증 층: *"위쪽 층 가운데 검증은 특히 힘이 셉니다."*(05:58~06:01)
- **릴리스 전 퍼징**: 〔Lauren Tan〕 *"before we do a client release for Graph Bolt, we will like our our bots, our Graph Bot will spawn a project, a Graph Bolt project, which is an orchestrator of agents"*(06:10~06:20)[=Grok Build · Grok Bot으로 보인다, 추정] *"that will go out and actually fuzz the build."*(06:22~06:23) *"boot it up on its own virtual machine, like the production build"*(06:25~06:28) *"And only when it passes those fuzz tests do we uh actually roll the the build out."*(06:42~06:48) → [[agent-visual-qa]]
- 속성 기반 테스트: *"그래도 에이전트가 모든 경우를 다 눌러볼 수는 없습니다. 그래서 속성 기반 테스트를 했습니다."*(06:50~06:53) *"글자를 넣으면 무조건 글자가 나와야 한다 같은 규칙만 정해두면 수천, 수백만 개의 입력을 알아서 던져봅니다."*(06:55~07:02) → [[property-based-testing]]
- *"NTCs의 본바디라는 도구는 이걸 화면에서 합니다. 아무데나 누르고 마구 치고 단축키를 전부 눌러봅니다."*(07:03~07:08) ⚠️ 도구 이름은 판독하지 못했다.
- **토큰이 충분하면**: 〔Lauren Tan〕 *"given enough eyes, all bugs are shallow."*(07:14~07:16) *"But I've been thinking like given enough tokens, all bugs are shallow."*(07:20~07:22) *"you can create scenarios where you are so confident, you're more confident than having human QA testers going through your software."*(07:33~07:40) → [[behavior-validated-trust]]

## 7. 장비부터 사는 친구 (07:41~09:52)

- *"테니스를 막 배우는 친구가 최고급 장비부터 잔뜩 사 들고 나타난다면요."*(07:43~07:45)
- 〔Lauren Tan〕 *"$5,000 tennis racket, full tennis gear"*(07:57~07:59) *"They geek out on the factory, right?"*(08:06~08:08) *"so that's almost like this beginner trap, right?"*(08:18~08:19) *"people who are maybe not great at engineering who want factories are the same"*(08:22~08:24)
- 〔Matt Palmer〕 *"You haven't shipped anything and you want a software factory."*(08:38~08:40) 〔Lauren Tan〕 *"Like what does your factory produce? Nothing."*(08:40~08:42)
- *"공장은 무언가를 만들려고 짓는 겁니다. 만들 제품이 없으면 공장도 할 일이 없죠."*(08:45~08:49)
- **85%에 내놓기**: *"맷 팔머는 자기 규칙을 하나 소개합니다. 85%쯤 되면 일단 세상에 내놓는다."*(08:49~08:54)
- **처음엔 내가 공장**: *"폴 그레이엄의 말도 꺼냅니다. 처음엔 규모가 안 커지는 일을 하라."*(09:01~09:05)[=Paul Graham] *"처음엔 내가 공장입니다."*(09:10) *"손은 많이 가도 이것도 공장이에요."*(09:14~09:17)
- 〔Lauren Tan〕 *"you're starting to get a bit of product market fit, a bit of traction, then start figuring out the automation part"*(09:21~09:27) *"just mute that word software factory"*(09:45~09:46) *"just focus on your customer."*(09:49~09:51)

## 8. 실력은 실수로 쌓인다 (09:52~11:42)

- *"채팅창에 누군가 이렇게 썼습니다. 안목이란 실수를 안 하는 거라고."*(09:57~10:01) *"로렌턴은 반대로 말합니다. 안목은 실수를 아주 많이 해 봐야 생긴다고요."*(10:02~10:06)
- 〔Lauren Tan〕 *"if you want to learn anything you should build it a thousand times."*(10:18~10:22) *"that process of doing so will help you build up a lot of taste, a lot of judgment for what constitutes like quality"*(10:23~10:31) → [[taste-vs-judgment]]
- **피드백의 속도**: *"자전거는 넘어지는 순간 바로 합니다. 그래서 며칠이면 탈 수 있죠."*(10:35~10:38) ⚠️ *바로 합니다* 는 *바로 압니다* 로 보인다(더빙 *you learn immediately*). *"학교 시험은 다릅니다. 몇 달 뒤에야 내가 하나도 몰랐다는 걸 알게 됩니다."*(10:38~10:43) *"피드백이 빠를수록 빨리 배웁니다."*(10:45)
- **간극(The Gap)**: *"라디오 진행자 아이라 글래스가 말한 간극입니다."*(10:50~10:53)[=Ira Glass] 〔Lauren Tan, Ira Glass의 글을 읽음〕 *"For the first couple of years where you make stuff, it's just really not that good."*(10:57~11:02) *"And your taste is why your work disappoints you."*(11:10~11:13) *"And the most important thing you can do is a lot of work."*(11:30~11:33)
- *"내 에이전트가 저지르는 실수를 많이 지켜볼수록 더 좋은 공장을 만들 수 있다고요."*(11:37~11:41)

## 9. 결론 (11:42~12:28)

- 〔Lauren Tan〕 *"it's really just an automated trigger."*(11:49~11:51) *"if you don't have a good loop, you should fix that, right, before you start automating it."*(11:58~12:02)
- 〔Matt Palmer〕 *"Factory is a trigger and a loop. You heard it here first."*(12:08~12:09)
- 세 가지: *"루프일 뿐이다. 루프가 나쁘면 자동화하지 않는다. 그리고 공장보다 제품이 먼저다."*(12:13~12:18)

## 위키의 읽기

- **공장 담론의 반대편 끝.** [[software-factory]] 페이지에는 공장을 짓는 쪽(Factory · Tessl · Warp)과 늦추는 쪽(Armin Ronacher의 [[workshop-before-factory|공방 먼저]] · Steve Yegge의 쓰레기 산 · Dex Horthy의 열두 규칙)이 쌓여 왔다. 이 편은 늦추는 쪽에 서되 **정의를 줄여서** 늦춘다 — 공장은 사거나 지을 거창한 것이 아니라 *트리거 + 루프* 이고, 그러니 고칠 것은 루프다. → [[factory-is-trigger-and-loop]]
- **피라미드의 값 매기기.** 11-17 발표(*All Code Is Slop*)의 다섯 층 피라미드에서 아래 두 층(글 · 사람 리뷰)에 *엄청 비싸다* 가 붙었다. 글이 비싼 까닭을 **스킬 설명이 매 대화에 실린다**(대화 시작부터 컨텍스트 10%)와 **모델이 바뀔 때마다 평가를 다시 돌린다** 두 가지로 댄다. → [[hard-vs-soft-enforcement]] · [[agent-skills]] · [[skill-evals]]
- ***given enough tokens, all bugs are shallow*** 는 사람 QA보다 에이전트 퍼징을 더 믿는다는 주장이다. 근거는 Grok Bot이 띄운 오케스트레이터가 실제 프로덕션 빌드를 VM에서 두드리는 자기 팀 관행이다 — 측정치는 이 발췌에 없다.
- 〔Matt Palmer〕의 *85%에 내놓기* 와 Paul Graham의 *규모가 안 커지는 일* 은 같은 처방이다 — 처음엔 사람이 공장이고, 속도가 병목이 될 때 비로소 자동화한다.

## ⚠️ 유보

- 발췌의 화자 배정은 위키의 추정이다(캡션에 이름 없음).
- 해설이 고른 발췌다. 대담의 전체 맥락 · 순서는 확인하지 않았다.
- *Grokbuild, formerly known as Crusor* 는 영어 원음 ASR 그대로다 — Grok Build가 Cursor의 새 이름이라는 뜻으로 들리나, 위키의 다른 기록과 대조하지 않았다. 설명란은 Lauren Tan을 *전 Cursor* 로 적는다.
- *NTCs의 본바디* 는 판독하지 못했다.

## 등장 인물 · 조직 · 개념

- 인물: [[lauren-tan]] · [[matt-palmer]] · Paul Graham(인용된 말) · Ira Glass(인용된 글)
- 조직 · 제품: [[grokbot]] · Grok Build(*formerly known as Crusor* — ASR 그대로) · [[cursor]]
- 개념: [[factory-is-trigger-and-loop]](신규) · [[software-factory]] · [[workshop-before-factory]] · [[hard-vs-soft-enforcement]] · [[agent-skills]] · [[skill-evals]] · [[agent-visual-qa]] · [[property-based-testing]] · [[behavior-validated-trust]] · [[taste-vs-judgment]] · [[ai-slop]]

## References

- 영상: https://www.youtube.com/watch?v=bbAdQqoKlQM (raw: `01.raw/articles/2026-12-14_AI 코드 공장부터 짓지 마라, 나쁜 루프만 빨라진다 Lauren Tan.md`)
- 설명란 링크(위키 미열람): 원본 대담 *Software factories, the future of engineering, and mindset with Lauren Tan | Matt Palmer* `7_kbBlaCQ9k`
- [[tech-bridge]] · [[lauren-tan]] · [[matt-palmer]] · [[factory-is-trigger-and-loop]] · [[software-factory]]
