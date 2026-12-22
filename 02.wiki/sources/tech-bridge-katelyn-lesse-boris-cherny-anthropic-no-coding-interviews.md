---
title: "Tech Bridge — 앤트로픽은 코딩 면접을 없앴다, 대신 AI와 일하는 실력을 본다 (한국어 해설, Lex Fridman #507 · Katelyn Lesse · Boris Cherny): Claude와 고치고 만들고 설명하는 면접 · 모델 능력의 끝자락 · 좋은 질문과 지식의 바닥 · 한 층 아래를 배워라 · 호기심과 집중 · 리뷰 코멘트를 린트 규칙으로 · 자동화할수록 일이 는다 · 도구를 다 써라 · Mythos와 코딩의 끝"
type: source
tags: [anthropic, katelyn-lesse, boris-cherny, lex-fridman, lex-fridman-podcast, hiring, coding-interviews, work-with-claude, explain-why-it-works, edge-of-model-capability, right-questions, jarred-sumner, bun, domain-knowledge, agi-pilled, one-layer-below, abstraction, assembly, python, curiosity, focus, automation, lint-rules, review-comments, more-automation-more-work, punch-cards, jetpack, outcome-over-code, claude-mythos, end-of-coding, ambition, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=j7A1ng6y8HQ
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lex Fridman Podcast #507 (Boris Cherny · Katelyn Lesse) `Ghu6Od2nCuA` (위키 미열람)
date-published: 2026-12-21
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 앤트로픽은 코딩 면접을 없앴다, 대신 AI와 일하는 실력을 본다

[[tech-bridge|Tech Bridge]]의 **9:27 한국어 해설, 공식 챕터 9.** [[lex-fridman|Lex Fridman]]의 팟캐스트 #507에 함께 나온 [[anthropic|Anthropic]]의 [[katelyn-lesse|Katelyn Lesse]](Claude 플랫폼 엔지니어링 리드)와 [[boris-cherny|Boris Cherny]](Claude Code를 만든 사람)의 말을 따라간다. 줄기: Anthropic은 코딩 면접을 없애고 **Claude와 함께 시스템을 고치거나 새로 만들고, 왜 그렇게 동작하는지 설명하게** 한다. 그래도 엔지니어가 필요한 까닭은 모델 능력의 끝자락에 부딪히는 일이 있어서이고, 좋은 질문은 전문 지식의 바닥 위에서 나온다. 열여덟 살에게는 *한 층 아래를 배워라*([[one-layer-below]] 신규), 불안한 개발자에게는 *도구를 다 써라*, 그리고 자동화할수록 일은 오히려 늘어난다. **Boris Cherny의 원음이 이 위키에 처음 들어왔다** — 앞선 기록은 전부 간접 인용이었다.

원음: *"We have phased out coding interviews."*(00:11) ⚠️ 이 한 줄의 화자는 캡션에 없다.

해설의 정리: *"정리하면 엔트로픽은 코딩 면접 대신 AI와 함께 문제를 풀고 그걸 설명하는 실력을 봅니다."*(08:48~08:53)[=Anthropic]

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션 + 영어 원음 발췌, `en-orig`는 영어 더빙의 ASR + 같은 원음 발췌다. **한국어 인용은 ko-orig, 영어 인용은 en-orig의 `>>` 발췌 자리에서만** 했다(두 트랙의 발췌 글자는 같다). 더빙 문장은 인용하지 않았다. ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성은 자막 내용으로 판정했다.
>
> ⭐ **무캡션 구간이 없다.** 원음 발췌 열두 곳이 영어로 그대로 잡혔다. ⚠️ **발췌의 화자는 캡션에 표시되지 않는다** — 내레이션이 바로 앞뒤에서 이름을 댄 곳만 그 사람으로 적었고, 다섯 곳(00:04 · 00:11 · 02:53 · 07:17 · 07:51)은 화자를 정하지 않았다(raw 머리말).
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`Ghu6Od2nCuA`)과 공식 전사를 열지 않았다 — 발췌는 본인들의 말이지만 어디를 잘랐는지는 해설의 선택이다.

## 1. 앤트로픽은 코딩 면접을 보지 않는다 (00:00~00:30)

- 첫머리: *"앤스로픽은 이제 개발자를 뽑을 때 코딩 면접을 보지 않습니다."*(00:00~00:02)[=Anthropic]
- 원음(질문, 화자 미표시): *"the coding interviews anymore? Is this a thing? Or not a thing?"*(00:04~00:08) — 답(화자 미표시): *"We have phased out coding interviews."*(00:11)
- 질문: *"클로드를 만드는 회사가 사람을 뽑을 때 코드 시험을 뺀 겁니다. 그럼 대신 뭘 볼까요?"*(00:13~00:18)
- 예고: *"끝에는 코딩은 끝났다던 앤스로픽 사람들이 며칠 만에 더 바빠진 이야기도 나옵니다."*(00:25~00:29)

## 2. 코딩 면접 대신 보는 것 (00:30~01:22)

- *"코딩 시험이 빠진 자리에 AI와 함께 문제를 푸는 실력이 들어왔습니다."*(00:29~00:33)
- 원음 — Katelyn Lesse(*"클로드 플랫폼 엔지니어링을 이끄는 케이틀린 레스의 설명입니다."*(00:35~00:36)): *"we're actually experimenting with a few different types of interviews because it's not obvious yet exactly how you suss this out in, in people"*(00:43~00:48) *"Some system and you work with Claude to like fix issues in it, or maybe you're starting from scratch and you're using Claude to build something interesting and ambitious, and you're able to explain why it works the way it works and what it's able to do."*(00:53~01:03) → [[katelyn-lesse]]
- 해설의 정리 — **두 시험 + 설명**: *"하나는 이미 돌아가는 시스템의 받아 클로드와 함께 고장난 곳을 고치는 시험입니다. 다른 하나는 빈 화면에서 시작해 클로드와 함께 새로운 걸 만드는 시험이죠."*(01:06~01:13)[=시스템을 받아] *"그리고 둘 다 끝에 왜 그렇게 동작하는지 설명해야 합니다."*(01:13~01:17) *"결과물만 내는 게 아니라 이해했는지까지 보는 거죠."*(01:18~01:19) → [[work-recording-hiring]]
- ⚠️ *몇 가지 면접을 실험 중* 이라는 본인의 단서가 붙어 있다 — 정해진 절차가 아니다.

## 3. 그래도 사람이 필요한 이유 (01:22~03:28)

- 질문: *"진행자 렉스 프리드먼이 짓궂게 물었습니다. 이제 헬로 월드도 못 짜는 엔지니어가 있냐고요."*(01:24~01:28)[=Lex Fridman] *"케이틀린의 답은 아직은 아니다였습니다."*(01:30~01:31)
- **끝자락**: *"케이틀린 팀은 전 세계 요청을 받는 네트워크를 키우는데 이런 일은 모델이 할 수 있는 일의 끝자락에 자주 부딪힌다고 합니다."*(01:31~01:38) 원음: *"We would just be stuck if we didn't have people who deeply understood those types of systems and understood, you know, how to write code to fix and evolve those types of systems."*(01:42~01:50) *"So I think for for these sorts of things, it's like you need you need an engineer."*(01:53~01:57) → [[jagged-capability-frontier]]
- **좋은 질문** — Boris Cherny(*"클로드 코드를 만든 보리스 체르닌은 지금은 다르다고 합니다."*(02:03~02:05)[=Boris Cherny]): *"I think now the thing I'm seeing is the best engineers are the ones that ask the right questions."*(02:07~02:11) *"And that's I think where almost all the Value of the best engineers that I know are, both on the product side and on the infra side."*(02:13~02:18)
- 예 — Jarred Sumner: 원음 *"he has Claude do all this completely insane stuff for the runtime that that we run on. and I just don't know any of this stuff."*(02:22~02:29) *"제레드 서브는 자바스크립트 런타임 번을 만든 사람입니다."*(02:33~02:36)[=Jarred Sumner · Bun] *"좋은 질문은 그 분야 전문 지식이라는 바닥 위에서 나옵니다."*(02:36~02:41) → [[jarred-sumner]] · [[bun]]
- *"렉스는 그 바닥을 디버깅하며 보낸 수만 시간이라고 불렀죠."*(02:42~02:44)
- **누구를 뽑나**: *"그래서 5년 전 방식 그대로 ID를 열고 직접 코드부터 짜겠다는 사람은 뽑지 않는다고 합니다."*(02:46~02:51)[=IDE] 원음(화자 미표시): *"We hire the ones who have done that in the past and have that baseline of crazy knowledge from hitting all the weird edge cases"*(02:54~03:00) *"Like the model can't solve those problems directly itself yet."*(03:08~03:10) *"But we hire the versions of those people who are like, I'm going to be AGI piled and I'm going to work in the way that we work today."*(03:10~03:20)[=AGI-pilled]
- 해설: *"지식만 있고 클로드가 없어도, 클로드만 있고 지식이 없어도 지금의 어려운 문제는 못 푼다는 거죠."*(03:21~03:26)

## 4. 열여덟 살에게: 한 층 아래를 배워라 (03:28~04:33)

- *"렉스가 또 물었습니다. 지금 18살이라면 대학은 가야 하고 무엇부터 해야 할까요?"*(03:28~03:32) *"케이틀린의 답은 내가 일하는 곳보다 한 층 아래를 이해하라였습니다."*(03:34~03:37)
- 원음(Katelyn Lesse): *"There's always been value in understanding at least one layer of abstraction lower than where you actually work."*(03:41~03:46) *"But understanding those foundations is really helpful for being able to think hard about what systems can do and what you can possibly build."*(04:09~04:15) → [[one-layer-below]]
- *"케이틀린에겐 그게 어셈블리와 운영체제였죠."*(04:22~04:24) *"렉스는 이제 파이썬이 그 어셈블리가 됐다고 보태습니다. AI에게 일을 시키는 층 바로 아래가 파이썬이라는 거죠."*(04:24~04:31)[=보탰습니다]

## 5. 호기심, 그리고 집중 (04:33~05:06)

- 원음(Boris Cherny): *"Maybe it's like the the return to curiosity has increased."*(04:38~04:41) *"And, uh I, I think now you can just do so much more if you're passionate about an area."*(04:51~04:55)
- *"하지만 렉스는 진짜 어려운 건 산만해지지 않는 거라고 짚었습니다. 큰 일은 결국 한 가지에 깊이 집중할 때 이루어진다고요."*(04:58~05:04)

## 6. 엔지니어의 핵심 기술은 자동화 (05:06~06:19)

- *"보리스는 엔지니어의 핵심 기술을 자동화로 꼽습니다. 클로드가 나오기 전에도 그랬다고요."*(05:04~05:10)
- **리뷰 코멘트 → 린트 규칙**(원음, Boris Cherny): *"Even before Claude, whenever I reviewed my peers code, what I would do is uh I I kept a spreadsheet where I tallied every single comment that I ever made."*(05:12~05:19) *"anytime that I commented about the same kind of issue a lot, I automated it and I wrote A lint rule to essentially automatically detect that kind of comment"*(05:24~05:30) → [[executable-standards]]
- *"달라진 건 클로드가 자동화를 아주 잘한다는 점입니다. 그래서 엔지니어링도 훨씬 빨리 자동화되고 있죠."*(05:41~05:47)
- **자동화할수록 일이 는다**(원음): *"This kind of weird thing happens where I would have thought that by now I wouldn't have anything to do anymore, because I would have just automated engineering."*(05:53~06:00) *"and the more that I automate, the more work there is."*(06:09~06:11) *"보리스는 탐험할수록 아직 모르는 땅과 닿는 경계선도 길어지는 것과 비슷하다고 했습니다."*(06:13~06:17) ⚠️ 원음 *make me so*(06:02)는 판독하지 못했다.

## 7. 불안한 개발자에게 (06:19~07:45)

- *"렉스는 많은 개발자의 걱정을 대신 물었습니다. 앞으로 뭘로 먹고살지, 일의 의미는 어디서 찾을지요."*(06:17~06:25)
- 원음(Boris Cherny): *"Use all the tools. You're You're not going to figure it out by ignoring what's happening."*(06:27~06:32) *"the best thing that you can do is use the tools, get to know them, figure out what it means for you."*(06:40~06:46) *"This is probably what my grandpa felt when, you know, the world moved from punch cards to software, cuz he was a punch cards guy."*(06:47~06:52) → [[ai-jobs-impact]]
- *"보리스는 몇 세대의 프로그래머가 이런 기분을 겪었다며 그 불편함을 무시하지 말라고 했습니다."*(07:03~07:08)
- 원음(화자 미표시): *"It just, it really feels like you have a jetpack. You can go 10, 100 times faster."*(07:17~07:20) *"The best programmers that I know, they care about the outcome. It's never about the code. The language is a tool. The code is a tool."*(07:37~07:44)

## 8. 코딩은 끝났다, 그리고 며칠 뒤 (07:45~08:50)

- 원음(화자 미표시): *"Within Entropic, we have this feeling every time that, you know, we have a new internal model Before, you know, before we release it."*(07:51~07:56)[=Anthropic] *"I remember Mythos before, before it came. out"*(07:56~08:00) *"people were like, oh My god, this is this is the the end of coding like this this thing is just amazing it's a superhuman coder."*(08:07~08:12) → [[claude-mythos-preview]]
- *"And this was the feeling for a few days. And then people were like oh man it actually lets me do so much more."*(08:13~08:17) *"they thought much bigger they were more ambitious and now uh they're even busier because there's even more problems to solve."*(08:21~08:26)
- **망치와 집**: *"보리스는 이걸 집 짓기에 빗댑니다. 망치가 없어서 돌멩이로 못을 하나하나 박는다고 상상해 보세요."*(08:29~08:34) *"망치가 생기면 훨씬 크게 생각하고 아름다운 집을 지을 수 있습니다."*(08:37~08:40) *"그래서 일이 사라지는 대신 더 큰 집을 짓는 일이 생기죠."*(08:44~08:48)

## 9. 정리 (08:50~09:27)

- *"그 실력은 한 층 아래까지 하는 기초, 깊은 집중, 그리고 도구를 직접 써보는 습관에서 나옵니다."*(08:56~09:00)[=아는 기초로 보인다]
- *"언어도, 코드도 도구일 뿐이라서입니다."*(09:05~09:08) *"도구가 바뀌어도 무엇을 왜 만드는지 아는 사람이 더 큰 집을 짓습니다."*(09:08~09:11)
- 다음 편 예고: *"다음 영상에서는 코드는 열 배로 늘었는데 장애는 오히려 줄었다는 이야기를 다룹니다."*(09:16~09:21) — 같은 날(12-21) 올라온 *코드는 10배 늘었는데 장애는 줄었다* 편(`k7fnanUwZfw`)으로 보인다(위키의 추정).

## 위키의 읽기

- **면접이 재는 것이 바뀐다 — 쓰기에서 설명으로.** 두 시험 모두 끝에 *왜 그렇게 동작하는지* 를 설명하게 한다. 코드를 쓰는 능력이 아니라 Claude가 쓴 것을 이해하고 책임지는 능력을 잰다는 뜻이다. [[work-recording-hiring]](면접 대신 일하는 화면)과 같은 방향이고, 같은 화자의 11-28 소스(*엔지니어는 이제 코드를 거의 읽지 않는다*)와는 긴장한다 — 읽지 않아도 설명할 수는 있어야 한다는 쪽이다. ⚠️ 이 대비는 위키의 읽기다.
- **지식의 바닥은 두 번 나온다** — 좋은 질문(Jarred Sumner)과 채용(*crazy knowledge from hitting all the weird edge cases*). 그리고 *한 층 아래* 가 그 바닥을 쌓는 방법이다. 셋을 한 줄로 이으면: 모델 능력의 끝자락에서 일하려면 한 층 아래를 알아야 하고, 그것이 좋은 질문을 만든다.
- **자동화할수록 일이 는다** 는 같은 편에서 두 번 — Boris의 개인 경험과 Mythos 때의 조직 경험으로 — 나온다. 11-30의 *병목은 토큰이 아니라 야망이다*(Thariq Shihipar, [[factory-and-renaissance]]의 소스)와 같은 주장을 같은 회사 다른 사람이 한다.
- 리뷰 코멘트를 세어 반복되는 것을 린트 규칙으로 바꾸는 습관은 [[executable-standards]]의 사람 쪽 출발점이다 — 이번엔 Claude가 그 자동화를 대신 잘한다.

## ⚠️ 유보

- 채용 방식은 *실험 중* 이다. 몇 명을 어떤 비율로 이렇게 뽑는지는 캡션에 없다.
- 발췌 다섯 곳의 화자는 캡션에서 정할 수 없다(*phased out* · *We hire the ones* · *jetpack* · *Mythos* 포함).
- *Mythos* 가 [[claude-mythos-preview]]인지는 발췌의 낱말뿐이다 — *before it came out* 이 일반 공개를 뜻하는지, 위키가 기록한 *일반 공개 안 함* 과 어떻게 맞는지는 확인하지 못했다.
- 10배 · 100배(*jetpack*)는 체감 표현이다.

## 등장 인물 · 조직 · 개념

- 인물: [[katelyn-lesse]] · [[boris-cherny]] · [[lex-fridman]] · [[jarred-sumner]] · Boris의 할아버지(펀치 카드)
- 조직 · 제품: [[anthropic]] · [[claude-code]] · [[bun]] · [[claude-mythos-preview]](판독)
- 개념: [[one-layer-below]](신규) · [[work-recording-hiring]] · [[jagged-capability-frontier]] · [[executable-standards]] · [[ai-jobs-impact]] · [[factory-and-renaissance]]

## References

- 영상: https://www.youtube.com/watch?v=j7A1ng6y8HQ (raw: `01.raw/articles/2026-12-21_앤트로픽은 코딩 면접을 없앴다, 대신 AI와 일하는 실력을 본다.md`)
- 설명란 링크(위키 미열람): 원본 *Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse)* `Ghu6Od2nCuA` · 공식 전사 lexfridman.com/boris-cherny-katelyn-lesse-transcript
- [[tech-bridge]] · [[katelyn-lesse]] · [[boris-cherny]] · [[lex-fridman]] · [[one-layer-below]]
