---
title: "Tech Bridge — AI 100개를 써도 좋은 앱을 고르기는 어렵다 | Fabian Hedin (한국어 해설): 그럴듯한 첫 화면 · 서비스를 안으로 · 옛 설명서로 공부한 AI · 에이전트와 컴퓨터를 함께 포크 · 빌드는 쉽게 가치는 어렵게 검증 · 닮아 가는 앱 · 버튼 색은 작은 모델로 · 오늘 되는 것을 위해 지어라"
type: source
tags: [fabian-hedin, lovable, latent-space, syntax, vibe-coding, app-builder, parallel-agents, fork-computers, verification, product-metrics, ab-test, ai-slop, design-defaults, model-routing, fine-tuned-open-models, rust, build-for-today, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=kVH_RBdU4lI
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Fabian Hedin, Latent Space × Syntax 인터뷰 `BSh9_j5MtOA` (위키 미열람)
date-published: 2026-12-16
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — AI 100개를 써도 좋은 앱을 고르기는 어렵다 (Fabian Hedin)

[[tech-bridge|Tech Bridge]]의 **9:14 한국어 해설, 공식 챕터 8.** [[lovable|Lovable]](신규) 공동창업자 겸 CTO [[fabian-hedin|Fabian Hedin]](신규 — 직함은 설명란 표기)이 [[latent-space|Latent Space]] × Syntax 인터뷰(설명란 표기)에서 한 말을, 해설이 만든 **케이크 가게 예약 앱** 비유에 꿰어 따라간다. 줄기는 한 문장이다 — 에이전트를 백 개 돌려 후보를 늘리는 건 쉬워졌지만, **어느 후보가 손님에게 더 나은지** 를 재는 일은 빌드 검사로는 안 되고 실제 행동으로만 알 수 있다.

해설의 질문: *"AI 100개가 같은 앱을 만들면 여러분은 뭘 고르시겠어요?"*(00:00~00:02)

해설의 답: *"손님이 무슨 행동을 하면 이 앱이 더 낫다고 말할 수 있을까요?"*(09:09~09:12)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션이고, **인터뷰 발췌 열 곳은 더빙 없이 영어 원음 그대로** 나와 두 트랙(ko-orig · en-orig)이 모두 그 영어를 받아 적었다. 한국어 인용은 ko-orig 내레이션, **영어 인용은 en-orig의 발췌 자리(원음)** 다. en-orig의 내레이션 자리는 영어 더빙 ASR이라 인용하지 않았다. ⚠️ 영상 포맷 목록을 받지 못해 오디오 트랙 구성은 info.json으로 확인하지 못했다.
>
> **무캡션 구간 없음.** 원음 발췌는 약 3분 33초(영상의 38%)이고 전부 캡션에 있다.
>
> ⚠️ **케이크 가게는 해설의 비유다.** 예약 앱 · 주문 장부 · 달력과 사진 시안은 Hedin이 든 예가 아니다. 아래에서 비유 대목과 Hedin의 말을 나눠 적었다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 인터뷰(`BSh9_j5MtOA`)와 전문(latent.space/p/lovable)을 열지 않았다. 진행자 이름은 캡션에 없다.

## 1. 좋은 앱을 고르는 법 (00:00~00:27)

- 원음 첫 발췌: *"L1 can have like a hundred agents working on on the same problem kind of exploring different solutions to it."*(00:04~00:08) ⚠️ *L1* 은 두 트랙 모두 같고 무엇인지 판독하지 못했다.
- 비유: *"케이크 가게를 연다고 해 볼게요. AI가 만든 예약 앱이 쭉 늘어서 있습니다."*(00:11~00:15) *"그런데 정작 손님이 어느 앱에서 케이크를 주문할지 그건 어떻게 알아낼까요?"*(00:18~00:23)

## 2. 그럴듯한 첫 화면 (00:27~02:02)

- 비유: *"화면에는 예약이 끝났다고 뜨죠. 그런데 가게 주인이 열어볼 주문 장부가 아예 없다면요?"*(00:35~00:39)
- 처음 꿈: *"러버블 공동 창업자 파비안 헤딘이 처음 꿈꾼 건 자기가 평생 마지막으로 만들 소프트웨어였습니다."*(00:42~00:48)[=Lovable · Fabian Hedin] *"그다음부터는 필요한 게 생길 때마다 거기에 말만 하면 되니까요."*(00:50~00:52) → [[fabian-hedin]] · [[lovable]]
- 원음: *"And when we started it it honestly didn't quite work."*(00:54~00:56) *"You could create like simple kind of front end prototypes um but um not really what we wanted it to be"*(00:58~01:02) *"we kind of believe that the technology would continue evolving and it has."*(01:02~01:06)
- 첫 구조: *"만들고 싶은 걸 적어 보내면 AI가 긴 답장을 써 줍니다. 러버블은 거기서 코드만 골라내서 옆 창에 띄웠어요."*(01:12~01:18)
- **새 오버헤드** — 원음: *"you often end up with like 10, 20, 30 different services if You're building a somewhat complex product, and so we just want to remove that overhead."*(01:34~01:42) *"Like before, the overhead used to...be writing the code and that is shifting more and more to like copying over API keys and using these different different services."*(01:42~01:52)
- *"그래서 러버블은 사용자가 가입하러 나가던 서비스들을 하나씩 안으로 들어옵니다. 앱을 인터넷에 올리고 메일을 보내고 돈을 받는 일까지요."*(01:53~01:59)[=들여옵니다]

## 3. 같은 실수를 반복하는 이유 (02:02~03:06)

- *"헤딘이 예로든 건 개발자들이 자주 겪는 꽤 성가신 오류입니다."*(02:04~02:08) *"그 도구가 업데이트되면서 사용법이 바뀌었습니다. 그런데 AI는 예전 설명서로 공부했어요."*(02:11~02:17) *"고쳐달라고 새로 부탁해도 그럴듯한 옛날 답이 또 나옵니다."*(02:17~02:20)
- 처방: *"러버블은 이런 오류를 발견하면 같은 상황이 왔을 때 최신 사용법을 AI한테 건네줍니다."*(02:26~02:30) *"사용자가 매번 설명서를 찾아 붙일 필요가 없도록요."*(02:33~02:35) ⚠️ 이 대목은 내레이션의 전달이고 Hedin의 원음 발췌는 없다. 어떤 결제 도구인지도 캡션에 없다.
- 원음 — 2023년 이후의 시스템: *"we were able to build this very complex system around what you're building, where you have kind of multiple agents talking to each other, you have computers that agents can use, and we can, we can fork the agents, we can fork the computers, we can run things in parallel."*(02:51~03:05)

## 4. 작업 공간도 복사한다 (03:06~04:09)

- *"여기서 재밌는 건 AI가 쓰는 컴퓨터도 함께 복제한다는 겁니다."*(03:06~03:08) 비유: *"종이 한 장을 놓고 여럿이 동시에 그리면 옆 사람이 뭘 지웠는지 알 수 없잖아요."*(03:11~03:15) *"어느 시점까지 만들어 놓은 걸 통째로 복사하면 각자 자기 책상에서 마음껏 [음악] 고쳐볼 수 있습니다. 원래 작업은 그대로 남고요."*(03:18~03:24) → [[fork-subagent]]
- 대가: *"그런데 후보를 더 많이 만들수록 마지막에 고르는 사람 앞에는 일이 더 쌓입니다."*(03:34~03:38)
- **검증이 확장의 조건** — 원음: *"So, um I think as long as you're able to verify what you're doing, you can start scaling it out, right?"*(03:46~03:50) *"If you have bad signal of what agents are doing, it's very hard to do anything in parallel or do anything on a long horizon."*(03:52~03:59) *"when you're building software, it's quite easy to verify the build errors and the type errors and these things, right?"*(03:59~04:07) → [[verification-bottleneck]]

## 5. 오류가 없는 앱의 함정 (04:09~05:21)

- 내레이션: *"여기서 막힌 후보는 비교적 쉽게 걸러낼 수 있습니다."*(04:14~04:17) *"그런데 달력이 먼저 뜨는 앱도, 사진이 먼저 뜨는 앱도 [음악] 이 검사를 통과합니다."*(04:25~04:28)
- **사업은 빌드 오류가 아니다** — 원음: *"it's not only about capturing the build errors in the code, right? That's not a business."*(04:32~04:37) *"Uh the business is, are you actually providing value for your users? And verifying that I would say is quite a hard problem actually."*(04:40~04:46) *"You can look are are people paying me if if I have this version of the product and so on."*(04:49~04:54) → [[outcome-engineering]]
- 제품의 답: *"러버블이 앱을 만들어 준 뒤에도 사람들이 어디를 누르는지 볼 수 있게 하고 여러 버전을 나눠 보여주는 기능까지 붙인 이유가 여기 있습니다."*(04:55~05:01) ⚠️ 그 기능의 이름 · 출시 시점은 캡션에 없다.
- 비유의 결론: *"손님들에게 두 화면을 나눠 보여주고 실제 주문까지 이어지는지 [음악] 봐야 비로소 다음에 뭘 바꿀지 알 수 있습니다."*(05:13~05:21)

## 6. AI가 만든 앱은 왜 닮았을까 (05:21~06:32)

- 비유: *"커다란 제목 아래 둥근 버튼이 있고 배경에는 [음악] 보라색이 은은하게 번집니다. 분명 처음 온 가게인데 왠지 낯이 익죠."*(05:24~05:29)
- **슬롭이 되는 과정** — 원음: *"It it, it wasn't slop when it started. But then, when you have so many people doing the same thing, you start recognizing."*(05:41~05:45) *"you start recognizing that there was no kind of effort put into it and therefore it's slop."*(05:45~05:49) → [[ai-slop]]
- **의견 있는 기본값** — 원음: *"Um we've put a lot of Effort into the generation of Lovable to to be more opinionated."*(05:50~05:54) *"we've had our design team kind of go in and, uh, run. like big eval sets of uh of initial generations and kind of be opinionated in uh in the initial direction if the user is not."*(05:54~06:06)
- 내레이션: *"이용자가 아무 말도 안 했을 때 어떤 디자인을 먼저 내밀지 정하기 위해서죠."*(06:11~06:15) *"이미 가게에 쓰는 글꼴과 색이 있다면 얘기가 달라집니다. [음악] 작업 공간에 미리 넣어두면 새로 만드는 페이지에도 그걸 가져다 씁니다."*(06:17~06:22)
- 고르기 쉬운 말: *"말로는 조금 더 따뜻하게 해달라고 밖에 못하던 사람도 두 화면을 나란히 놓으면 왼쪽 글씨에 오른쪽 배경을 쓰자고 말할 수 있잖아요."*(06:24~06:31)

## 7. 버튼 색을 바꾸는 비용 (06:32~08:02)

- **라우팅** — 원음: *"we we have our own routing model where we'll uh look at the request that that you're sending us"*(06:42~06:45) *"if it's something simple like change the color of this button, there's no need for anyone."*(06:47~06:51) *"And so then we can go to a smaller model and we fine-tune Open source models, for example for, for this use case."*(06:55~06:59) *"Um, and that is better for the user because it's faster."*(07:01~07:03) → [[automatic-model-routing]]
- 내레이션: *"작은 모델로 충분한지 애매하면 그때는 제일 좋은 모델로 넘깁니다."*(07:04~07:06) *"쓰는 사람과 러버블 양쪽 다 비용을 아끼죠."*(07:09~07:13)
- **메모리 × 백만** — 원음: *"we're taking this kind of general open source software and we're optimizing it for our use case."*(07:26~07:31) *"Like if you if you run V On your local development environment, you don't really care about like a few hundred megabytes of RAM, probably."*(07:33~07:38) *"But if you do that and you multiply it by a million per day, like we start caring."*(07:40~07:43) ⚠️ *V* 는 판독 미정(Vite로 읽힐 만하다).
- Rust로 다시: *"그래서 러버블 팀의 한 개발자는 코드를 조립해 주는 도구를 러스트라는 다른 언어로 다시 만들었습니다."*(07:44~07:49)[=Rust] *"똑같은 코드를 넣었을 때 새 도구가 기존 도구와 같은 결과를 내놓는지 비교할 수 있거든요."*(07:53~07:57) *"미리 만들어둔 테스트가 많을수록 확인하기도 쉽고요."*(07:59~08:01) → [[rust]] · [[legacy-code-modernization]]

## 8. 지금 확인할 수 있는 것 (08:02~09:14)

- 질문: *"그럼 조금만 기다리면 더 좋은 AI가 나올텐데 거기에 맞춰 미리 만들어 편이 낫지 않을까요?"*(08:01~08:08)[=만들어 두는 편이] *"러버블은 초기에 바로 그 길을 택했습니다."*(08:08~08:11)
- **오늘 되는 것을 위해 지어라** — 원음: *"we wanted to build for for the future where we wanted to um um kind of build A system that, uh, would be able to leverage the next generation of models on."*(08:16~08:25) *"And we ended up. Kind of over investing into this system."*(08:26~08:28) *"I've kind of gone around given the advice of like, hey, build for what works today because there's so much value in being able to kind of capture the intelligence of these models"*(08:32~08:41) ⚠️ 발췌는 *applying them to some* 에서 끊긴다. 중간의 *there should be a memo, by the way* 는 무엇을 가리키는지 캡션에 없다. → [[capability-time-window]] · [[sutton-bitter-lesson]]
- 내레이션: *"처음 만들고 싶었던 건 앞으로 필요한 모든 프로그램을 대신 만들어 줄 도구였죠. 정작 눈앞에 있던 일은 코드 한 줄 못 쓰는 사람도 자기 아이디어를 화면에 띄워 보게 하는 거였습니다."*(08:44~08:54)
- 맺음: *"AI 100개에게 일을 나눠 주기 전에 우리가 먼저 정해 둘 건 이겁니다. 손님이 무슨 행동을 하면 이 앱이 더 낫다고 말할 수 있을까요?"*(09:05~09:12)

## 위키의 읽기

- **검증의 두 층** 이 이 편의 뼈대다 — 빌드 · 타입 오류처럼 기계가 싸게 재는 층과, *are you actually providing value for your users?* 처럼 실제 사용자 행동(클릭 · 결제 · 버전 나눠 보이기)으로만 재는 층. Hedin은 앞의 층이 병렬 확장을 가능하게 한다고 말하고(*as long as you're able to verify … you can start scaling it out*), 해설은 뒤의 층이 후보를 고르게 해 준다고 맺는다. [[verification-bottleneck]] · [[outcome-engineering]]과 나란히 놓인다. ⚠️ 두 층의 이름은 위키의 정리다.
- **오버헤드의 이동**(*the overhead used to be writing the code … shifting more and more to … copying over API keys*)은 코드 생성이 싸진 뒤 남는 마찰을 서비스 연결로 본다. Lovable의 답은 그 서비스들을 제품 안으로 들이는 것이다.
- **슬롭의 정의** 가 흥미롭다 — 처음엔 슬롭이 아니었는데 *모두가 같은 걸 하니* 노력이 안 든 것이 알아보여 슬롭이 됐다. [[ai-slop]]의 다른 정의들(생성이 판단을 앞지를 때 · 만든 노력보다 읽히는 노력이 클 때)과 달리 **흔해짐** 이 슬롭을 만든다는 관점이다. 처방은 디자인 팀이 eval로 정한 의견 있는 기본값이다.
- **오늘 되는 것을 위해 지어라** 는 [[capability-time-window]](곧 될 것을 겨냥해 짓는다)와 긴장한다 — Lovable은 다음 세대 모델을 겨냥해 짓다가 과투자했다고 말한다. ⚠️ 두 주장이 겨냥하는 기간이 다를 수 있다(이 편은 *초기에* 의 경험담이다).

## ⚠️ 유보

- 케이크 가게 · 예약 앱 · 두 시안은 해설의 비유다. Hedin이 든 구체 사례는 결제 도구 업데이트(내레이션 전달) · 버튼 색 · 메모리 수백 MB × 하루 백만 정도다.
- *AI 100개* 는 첫 발췌의 *a hundred agents* 에서 왔다. Lovable이 실제로 한 요청에 몇 개의 에이전트를 돌리는지는 캡션에 없다.
- 최신 사용법을 건네주는 장치 · 클릭 보기 · 버전 나눠 보이기 기능의 이름과 시점은 캡션에 없다.
- 어떤 도구를 Rust로 다시 만들었는지(*V* = Vite?) 정하지 않았다.

## 등장 인물 · 조직 · 개념

- 인물: [[fabian-hedin]](신규) — 진행자 이름은 캡션에 없다
- 조직 · 제품: [[lovable]](신규) · [[latent-space]] · Syntax(설명란) · [[rust]]
- 개념: [[verification-bottleneck]] · [[outcome-engineering]] · [[ai-slop]] · [[automatic-model-routing]] · [[fork-subagent]] · [[capability-time-window]] · [[sutton-bitter-lesson]] · [[legacy-code-modernization]]

## References

- 영상: https://www.youtube.com/watch?v=kVH_RBdU4lI (raw: `01.raw/articles/2026-12-16_AI 100개를 써도 좋은 앱을 고르기는 어렵다 Fabian Hedin.md`)
- 설명란 링크(위키 미열람): 원본 인터뷰 · Latent Space × Syntax `BSh9_j5MtOA` · 인터뷰 전문 latent.space/p/lovable
- [[tech-bridge]] · [[fabian-hedin]] · [[lovable]] · [[latent-space]]
