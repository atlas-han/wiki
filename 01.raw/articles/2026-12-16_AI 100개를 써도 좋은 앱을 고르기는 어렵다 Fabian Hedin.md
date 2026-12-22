---
title: "AI 100개를 써도 좋은 앱을 고르기는 어렵다 | Fabian Hedin"
type: video
source: https://www.youtube.com/watch?v=kVH_RBdU4lI
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:14
published: 2026-12-16
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:14, 공식 챕터 8, 한국어 내레이션 + 인터뷰 영어 원음 발췌 열 곳(자막 없이 원음 그대로 — 두 트랙 모두 영어로 잡힘). Lovable 공동창업자 겸 CTO Fabian Hedin의 Latent Space × Syntax 인터뷰를 케이크 가게 예약 앱 비유로 따라간다 — 그럴듯한 첫 화면 · 서비스를 안으로 들이기 · 옛 설명서로 공부한 AI · 에이전트와 컴퓨터를 함께 포크 · 빌드 오류는 쉽게, 사업 가치는 어렵게 검증 · 다들 닮은 앱과 슬롭 · 버튼 색은 작은 모델로(라우팅) · 메모리 한 줌 × 하루 백만 · 오늘 되는 것을 위해 지어라. 무캡션 구간 없음."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=kVH_RBdU4lI
**Channel**: Tech Bridge · **Duration**: 9:14 · **Published**: 2026-12-16

> **게시일.** info.json `upload_date` **`20261216`**, `timestamp` 1797379226(= 2026-12-16 00:00:26 UTC = **2026-12-16 09:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다** — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 멈춰 3주 밀린 몫을 한 번에 받은 것이다(게시 약 6일 뒤). 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats`는 스토리보드 이미지뿐) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이고, 발췌 자리 열 곳에서는 **영어 원음을 영어 글자 그대로** 받아 적었다(*>> L1 can have like a hundred agents …*). `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 내레이션 자리에서는 **영어 더빙의 ASR**(*If 100 AIs made the same app, which one would you choose?*)이고, 발췌 자리에서는 같은 영어 원음을 받아 적었다(말 더듬음이 조금 정리돼 있다). 발췌 자리는 **두 트랙이 같은 영어를 독립으로 받친다.**
> ⭐ **지난 회차들과 다른 구성이다** — 원음 발췌가 더빙 · 번역 없이 영어 그대로 나오고(한국어는 앞뒤 내레이션이 풀어 준다), 두 트랙 모두 그 영어를 잡았다. 그래서 **무캡션 구간이 없다**(`gaps.py` 4.5초 기준 0곳). 발췌 열 곳: 00:04~00:10 · 00:54~01:10 · 01:28~01:53 · 02:46~03:06 · 03:46~04:09 · 04:32~04:55 · 05:41~06:07 · 06:42~07:04 · 07:24~07:44 · 08:12~08:44(합쳐 약 3분 33초 — 영상의 38%). **인용 규칙**: 한국어는 ko-orig 내레이션, 영어는 en-orig의 발췌 자리(원음)만 인용했다. en-orig의 내레이션 자리(더빙)는 인용하지 않았다.
>
> **ASR 판독(→ 판독, 괄호는 근거).** *러버블* → Lovable(설명란 · tags · 원음), *파비안 헤딘* → Fabian Hedin(설명란 · tags), *러스트* → Rust, *예로든* → 예로 든, *여러질 수 있는* → 여러 개일 수 있는(문맥), *안으로 들어옵니다* → 들여옵니다(문맥, 더빙 *bringing the services*), *메모리에요* → 메모리예요, *미리 만들어 편이* → 만들어 두는 편이(문맥).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① 첫 발췌의 *L1*(00:04, 두 트랙 모두 *L1*) — 무엇을 가리키는지 모른다. ② *if you run V On your local development environment*(07:33) — *V* 는 빌드 도구 Vite로 읽힐 만하나(앞뒤 문맥: 코드를 조립해 주는 도구를 Rust로 다시 만들었다) 정하지 않았다. 어떤 도구를 Rust로 다시 만들었는지는 캡션에 이름이 없다. ③ *there should be a memo, by the way*(08:30) — 무엇에 대한 메모인지 캡션에 없다. ④ 마지막 발췌는 *applying them to some* 에서 끊긴다(08:41~08:44).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 인터뷰(Latent Space × Syntax, `BSh9_j5MtOA`)와 인터뷰 전문(latent.space/p/lovable)을 열지 않았다. 케이크 가게 예약 앱은 **해설이 만든 비유** 이고 Hedin의 사례가 아니다 — 화면에 나오는 두 갈래 시안도 해설의 그림으로 보인다(캡션으로는 확인 불가). 진행자 이름은 캡션에 없다(설명란 *Latent Space × Syntax*).


## 설명란

AI 100개가 같은 앱을 서로 다르게 만든다면, 어떤 버전을 고르시겠어요?

케이크 사진이 먼저 보이는 예약 앱과 주문 가능한 날짜부터 보여 주는 앱. 둘 다 오류 없이 돌아가도 손님이 실제로 주문하는 쪽은 다를 수 있습니다.

러버블 공동창업자 겸 CTO 파비안 헤딘이 여러 AI에 일을 나눠 주는 방식과 결과를 검증하는 기준을 설명합니다. AI가 만든 앱들이 닮아가는 이유, 버튼 색 하나를 바꿀 때 어떤 모델을 쓰는지도 살펴봅니다.

00:00 좋은 앱을 고르는 법
00:27 그럴듯한 첫 화면
02:02 같은 실수를 반복하는 이유
03:06 작업 공간도 복사한다
04:09 오류가 없는 앱의 함정
05:21 AI가 만든 앱은 왜 닮았을까
06:32 버튼 색을 바꾸는 비용
08:02 지금 확인할 수 있는 것

원본 인터뷰 · Latent Space × Syntax
https://www.youtube.com/watch?v=BSh9_j5MtOA
인터뷰 전문
https://latent.space/p/lovable/

#러버블 #바이브코딩 #AI에이전트

> info.json `tags`: AI 에이전트 · AI 코딩 · Fabian Hedin · Lovable · Tech Bridge · 러버블 · 멀티 에이전트 · 바이브 코딩 · 앱 개발

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 인터뷰 발췌 열 곳은 영어 원음을 영어 글자 그대로 받아 적었다)

[00:00] AI 100개가 같은 앱을 만들면
[00:02] 여러분은 뭘 고르시겠어요?
[00:04] >> L1 can have like a
[00:05] hundred agents
[00:06] working on on the
[00:06] same problem kind of
[00:08] exploring different
[00:09] solutions to it.
[00:11] >> 케이크 가게를 연다고 해 볼게요.
[00:13] AI가 만든 예약 앱이 쭉 늘어서
[00:15] 있습니다. 다 예쁘고 주문 버튼도 잘
[00:18] 눌려요. 그런데 정작 손님이 어느
[00:21] 앱에서 케이크를 주문할지 그건 어떻게
[00:23] 알아낼까요?
[00:24] 러버블이 앱을 만들면서 이 답을
[00:26] 어떻게 찾는지 보죠. 가장 마음에
[00:28] 드는 앱을 하나 골라서 직접 케이크를
[00:30] 주문해 봅니다. [음악] 날짜를
[00:32] 고르고 초를 몇 개 꽂을지 쓰고
[00:34] 예약을 누릅니다.
[00:35] 화면에는 예약이 끝났다고 뜨죠.
[00:37] 그런데 가게 주인이 열어볼 주문
[00:39] 장부가 아예 없다면요? 손님 생일에
[00:42] 케이크가 나올 리가 없죠. 러버블
[00:44] 공동 창업자 파비안 헤딘이 처음 꿈꾼
[00:46] 건 자기가 평생 마지막으로 만들
[00:48] 소프트웨어였습니다.
[00:50] 그다음부터는 필요한 게 생길 때마다
[00:52] 거기에 말만 하면 되니까요.
[00:54] >> And when we started
[00:55] it it honestly
[00:56] didn't quite work.
[00:57] You could create
[00:58] like simple kind of
[00:59] front end prototypes
[01:00] um but um not really
[01:02] what we wanted it to
[01:04] be um but we kind of
[01:05] believe that the
[01:06] technology would
[01:07] continue evolving
[01:09] and it has.
[01:10] >> 처음에는 구조도 무척 단순했습니다.
[01:12] [음악] 만들고 싶은 걸 적어 보내면
[01:14] AI가 긴 답장을 써 줍니다.
[01:16] 러버블은 거기서 코드만 골라내서 옆
[01:18] 창에 띄웠어요.
[01:19] 가게 주인 입장에선 이제부터가
[01:21] 시작입니다. 주문을 어딘가에 기록해야
[01:23] 하고 손님한테 확인 메일도 보내야
[01:25] 하고 결제도 받아야 하죠.
[01:28] >> And so if if you're
[01:28] building anything,
[01:29] you kind of have to
[01:30] go to like all of
[01:31] these different
[01:31] services and sign up
[01:33] and like put in your
[01:34] credit card and you
[01:36] you often end up
[01:37] with like 10, 20, 30
[01:38] different services
[01:39] if You're building a
[01:40] somewhat complex
[01:41] product, and so we
[01:42] just want to remove
[01:43] that overhead. Like
[01:44] before, the overhead
[01:45] used to... be
[01:45] writing the code and
[01:46] that is shifting
[01:47] more and more to
[01:48] like copying over
[01:49] API keys and using
[01:51] these different
[01:51] different services.
[01:53] >> 그래서 러버블은 사용자가 가입하러
[01:55] 나가던 서비스들을 하나씩 안으로
[01:57] 들어옵니다. 앱을 인터넷에 올리고
[01:59] 메일을 보내고 돈을 받는 일까지요.
[02:02] 그럼 코드 쪽은 그냥 AI한테
[02:04] 맡겨두면 될까요? [음악] 헤딘이
[02:06] 예로든 건 개발자들이 자주 겪는 꽤
[02:08] 성가신 오류입니다.
[02:10] 누군가 만들어 둔 결제 도구를 가져다
[02:11] 쓴다고 해 보죠. 그 도구가
[02:13] 업데이트되면서 사용법이 바뀌었습니다.
[02:15] 그런데 AI는 예전 설명서로
[02:17] 공부했어요. 고쳐달라고 새로 부탁해도
[02:20] 그럴듯한 옛날 답이 또 나옵니다.
[02:22] 이럴 땐 한 번 더 물어보는 것보다
[02:24] 설명서 한 장을 바꿔 주는 게
[02:26] 낫겠죠. 러버블은 이런 오류를
[02:28] 발견하면 같은 상황이 왔을 때 최신
[02:30] 사용법을 AI한테 건네줍니다.
[02:33] 사용자가 매번 설명서를 찾아 붙일
[02:35] 필요가 없도록요. [음악] 이제
[02:37] 정답이 여러질 수 있는 문제로 넘어가
[02:39] 볼게요. 같은 주문 화면을 두고도
[02:41] 누군가는 사진부터, 누군가는 예약
[02:43] 가능한 날짜부터 보여주고 싶겠죠.
[02:46] >> Um, and now when we
[02:47] have much better
[02:48] models than than we
[02:49] had back in 2023,
[02:51] um. we were able to
[02:52] build this very
[02:53] complex system
[02:54] around around what
[02:56] you're building,
[02:56] where you have kind
[02:57] Of multiple agents
[02:57] talking to each
[02:58] other, you have
[02:59] computers that
[03:00] agents can use, and
[03:01] we can, we can fork
[03:02] the agents, we can
[03:03] fork the computers,
[03:04] we can run things in
[03:05] parallel.
[03:06] >> 여기서 재밌는 건 AI가 쓰는
[03:08] 컴퓨터도 함께 복제한다는 겁니다.
[03:10] 같은 책상에 [음악]
[03:11] 종이 한 장을 놓고 여럿이 동시에
[03:13] 그리면 옆 사람이 뭘 지웠는지 알 수
[03:15] 없잖아요.
[03:17] 화면에 보이는 두 갈래를 보세요.
[03:18] 어느 시점까지 만들어 놓은 걸 통째로
[03:20] 복사하면 각자 자기 책상에서 마음껏
[03:23] [음악] 고쳐볼 수 있습니다. 원래
[03:24] 작업은 그대로 남고요. 한쪽에선
[03:27] 케이크 사진을 크게 키우고 다른
[03:29] 쪽에선 달력을 맨 앞으로 옮깁니다.
[03:31] [음악]
[03:32] 이젠 두 앱을 실제로 띄워 놓고
[03:34] 비교할 수 있어요. 그런데 후보를 더
[03:36] 많이 만들수록 마지막에 고르는 사람
[03:38] 앞에는 일이 더 쌓입니다. 진행자도
[03:41] 바로 이 대목에서 묻습니다.
[03:43] AI를 계속 늘려도 그만큼 효과가
[03:45] 있냐고요.
[03:46] >> So, um I think as
[03:47] long as you're able
[03:48] to to verify what
[03:49] you're doing, you
[03:50] can you can start
[03:51] scaling it out,
[03:51] right? If you have,
[03:52] if you have bad
[03:53] signal of, of what
[03:54] agents are doing,
[03:55] it's very hard to do
[03:57] anything in parallel
[03:58] or do anything on a,
[03:59] on a long horizon.
[04:00] Um, and so, um,
[04:02] when, when you're
[04:03] building software,
[04:03] it's, it's quite
[04:04] easy to verify kind
[04:05] of the, uh, build
[04:06] errors and the type
[04:07] errors and, and
[04:08] these things, right?
[04:09] >> 빌드라는 말이 나왔죠? 작성한 코드를
[04:12] 조립해서 실행할 수 있는지 확인하는
[04:14] 과정입니다. [음악] 여기서 막힌
[04:15] 후보는 비교적 쉽게 걸러낼 수
[04:17] 있습니다. 가령 주문 수량을 숫자로
[04:19] 바꾸기로 했는데 코드 어딘가에서
[04:21] 글자를 넘겨줬다면 타입 검사기가
[04:23] 찾아줄 수 있어요.
[04:25] 그런데 달력이 먼저 뜨는 앱도,
[04:27] 사진이 먼저 뜨는 앱도 [음악] 이
[04:28] 검사를 통과합니다. 가게 주인이
[04:30] 궁금한 건 이제부터죠.
[04:32] >> And and when you're
[04:33] doing that, it's not
[04:34] only about kind of
[04:35] capturing the uh the
[04:37] build errors in in
[04:38] the code, right?
[04:39] That's not a
[04:39] business. Uh the
[04:40] business is are you
[04:41] actually providing
[04:42] value for for your
[04:43] users? And verifying
[04:45] that I would say is
[04:46] quite a hard problem
[04:46] actually. Um and you
[04:48] can do things you
[04:48] can look at metrics
[04:49] in your product. You
[04:50] can look are are
[04:51] people paying me if
[04:52] if I have this
[04:53] version of the
[04:54] product and so on.
[04:55] >> 러버블이 앱을 만들어 준 뒤에도
[04:57] 사람들이 어디를 누르는지 볼 수 있게
[04:59] 하고 여러 버전을 나눠 보여주는
[05:01] 기능까지 붙인 이유가 여기 있습니다.
[05:03] 사진만 한참 보다가 날짜를 누르니
[05:06] 생일 당일엔 예약 안 됩니다. 손님은
[05:08] 그제야 그냥 나가버려요. 그럼 달력을
[05:10] 먼저 보여주면 나아질까요? 그럴 거
[05:13] 같아도 아직은 짐작이죠. 손님들에게
[05:15] 두 화면을 나눠 보여주고 실제
[05:17] 주문까지 이어지는지 [음악] 봐야
[05:19] 비로소 다음에 뭘 바꿀지 알 수
[05:21] 있습니다. 이번엔 가게 이름을 가려
[05:23] 볼게요.
[05:24] 커다란 제목 아래 둥근 버튼이 있고
[05:26] 배경에는 [음악]
[05:27] 보라색이 은은하게 번집니다. 분명
[05:29] 처음 온 가게인데 왠지 낯이 익죠.
[05:32] [음악] 인터뷰에서도 비슷한 질문이
[05:34] 나왔습니다.
[05:35] 따로 디자인을 정해 주지 않으면 왜
[05:37] 다들 같은 틀에서 찍어낸 것처럼
[05:39] 보일까요?
[05:40] >> It it, it wasn't
[05:41] slop when it
[05:42] started. But then,
[05:43] when you have so
[05:44] many people doing
[05:44] the same thing, you
[05:45] start recognizing.
[05:46] it and you start
[05:47] recognizing that
[05:47] there was no kind of
[05:48] effort put into it
[05:49] and therefore it's
[05:49] slop.
[05:50] Um we've put a lot
[05:51] of Effort into the
[05:53] generation of
[05:53] Lovable to to be
[05:54] more opinionated.
[05:55] And so, we've had
[05:56] our design team kind
[05:57] of go in and, uh,
[05:58] run. like big eval
[05:59] sets of uh of
[06:01] initial generations
[06:02] and kind of be
[06:03] opinionated in uh in
[06:05] the initial
[06:06] direction if the
[06:06] user is not.
[06:07] >> 러버블 디자인 팀은 사람들이 처음
[06:09] 받게 될 시안을 여럿 뽑아 놓고
[06:11] 평가했습니다. 이용자가 아무 말도 안
[06:13] 했을 때 어떤 디자인을 먼저 내밀지
[06:15] 정하기 위해서죠.
[06:17] 이미 가게에 쓰는 글꼴과 색이 있다면
[06:19] 얘기가 달라집니다. [음악] 작업
[06:20] 공간에 미리 넣어두면 새로 만드는
[06:22] 페이지에도 그걸 가져다 씁니다.
[06:24] 말로는 조금 더 따뜻하게 해달라고
[06:26] 밖에 못하던 사람도 두 화면을 나란히
[06:29] 놓으면 왼쪽 글씨에 오른쪽 배경을
[06:31] 쓰자고 말할 수 있잖아요.
[06:33] 마음에 드는 쪽을 골랐습니다. 이제
[06:35] 마지막으로 주문 버튼 색깔만 바꾸고
[06:36] 싶어요. [음악] 이 부탁에도
[06:38] 러버블은 가장 똑똑한 AI를
[06:40] 부를까요?
[06:41] >> And uh, on top of
[06:43] this, we we have our
[06:44] own routing model
[06:45] where we'll uh look
[06:46] at the request that
[06:47] that you're sending
[06:48] us; and if it's
[06:49] something simple
[06:49] like change the
[06:50] color of this
[06:50] button, there's no
[06:52] need for anyone. to
[06:53] run like a a very
[06:54] large model. And so
[06:55] then we can go to a
[06:57] smaller model and we
[06:58] fine-tune Open
[06:58] source models, for
[06:59] example for, for
[07:00] this use case. Um,
[07:01] and that is better
[07:02] for the user because
[07:03] it's faster.
[07:04] >> 작은 모델로 충분한지 애매하면 그때는
[07:06] 제일 좋은 모델로 넘깁니다. 색 하나
[07:09] 바꾸는데 오래 기다릴 일도 줄고 쓰는
[07:11] 사람과 러버블 양쪽 다 비용을
[07:13] 아끼죠. 우리가 미리보기 창 하나를
[07:16] 켜놓고 고민하는 동안 러버블은 또 한
[07:19] 가지를 신경 씁니다. 지금 보고 있는
[07:21] 화면을 띄워놓는 데 필요한
[07:22] 메모리에요.
[07:24] >> Um and I I think for
[07:26] like what is
[07:26] happening here right
[07:27] is that we're taking
[07:28] this kind of general
[07:29] open source software
[07:30] and we're optimizing
[07:31] it for our use case.
[07:32] Like if you if you
[07:33] run V On your local
[07:35] development
[07:35] environment, you
[07:36] don't really care
[07:37] about like a few
[07:38] hundred megabytes of
[07:39] RAM, probably. But
[07:40] if you do that and
[07:41] you multiply it by a
[07:42] million per day,
[07:43] like we start
[07:43] caring.
[07:44] >> 그래서 러버블 팀의 한 개발자는
[07:46] 코드를 조립해 주는 도구를 러스트라는
[07:49] 다른 언어로 다시 만들었습니다.
[07:50] [음악]
[07:50] 여기서도 아까 얘기한 선택의 기준이
[07:53] 등장해요. 똑같은 코드를 넣었을 때
[07:55] 새 도구가 기존 도구와 같은 결과를
[07:57] 내놓는지 비교할 수 있거든요.
[07:59] 미리 만들어둔 테스트가 많을수록
[08:01] 확인하기도 쉽고요. 그럼 조금만
[08:03] 기다리면 더 좋은 AI가 나올텐데
[08:06] 거기에 맞춰 미리 만들어 편이 낫지
[08:08] 않을까요? 러버블은 초기에 바로 그
[08:11] 길을 택했습니다.
[08:12] >> Well, um because in
[08:14] in the beginning of
[08:14] Lovable, we did
[08:15] exactly kind of what
[08:16] you're alluding to
[08:17] here in that we
[08:17] wanted to build for
[08:18] for the future where
[08:20] we wanted to um um
[08:22] kind of build A
[08:22] system that, uh,
[08:24] would be able to
[08:24] leverage the next
[08:25] generation of models
[08:26] on.
[08:27] And we ended up.
[08:27] Kind of over
[08:28] investing into this
[08:29] system. And since
[08:30] then, there should
[08:31] be a memo, by the
[08:31] way. But but since
[08:33] then, I've kind of
[08:33] gone around given
[08:34] the advice of like,
[08:35] hey, build for what
[08:36] works today because
[08:38] there's so much
[08:38] value in being able
[08:40] to kind of capture
[08:41] the intelligence of
[08:42] these models and
[08:43] applying them to
[08:43] some
[08:44] >> 처음 만들고 싶었던 건 앞으로 필요한
[08:46] 모든 프로그램을 대신 만들어 줄
[08:48] 도구였죠. 정작 눈앞에 있던 일은
[08:50] 코드 한 줄 못 쓰는 사람도 자기
[08:52] 아이디어를 화면에 띄워 보게 하는
[08:54] 거였습니다.
[08:55] 다시 케이크 가게로 돌아가 보죠. 첫
[08:57] 주문이 들어왔습니다. 주인은 날짜를
[08:59] 보고 케이크를 만들고 [음악] 손님은
[09:01] 약속한 날 찾아갑니다. 이제야 그
[09:03] 예약 버튼이 제 몫을 했네요.
[09:05] AI 100개에게 일을 나눠 주기
[09:07] 전에 우리가 먼저 정해 둘 건
[09:09] 이겁니다. 손님이 무슨 행동을 하면
[09:11] 이 앱이 더 낫다고 말할 수
[09:12] 있을까요?

## 트랜스크립트 — en-orig (내레이션 자리는 영어 더빙 ASR(인용하지 않음), 발췌 열 곳(약 3분 33초 — 38%)은 영어 원음 — 영어 인용은 여기서. 무캡션 없음)

[00:00] If 100 AIs made the same app, which one
[00:03] would you choose?
[00:04] >> L1 can have like a hundred agents
[00:06] working on on the same problem kind of
[00:08] exploring different solutions to it.
[00:11] >> Let’s say you’re opening a cake shop.
[00:13] There’s a long line of reservation apps
[00:15] created by AI. They’re all pretty, and
[00:17] the order button works perfectly. But
[00:19] how do you figure out which app a
[00:21] customer will actually use to order a
[00:23] cake?
[00:24] Let’s see how Lovable finds that answer
[00:26] while building the app. You pick the app
[00:29] you like best and try ordering a cake
[00:31] yourself. You select the date, write how
[00:33] many candles you need, and hit reserve.
[00:36] The screen says the reservation is
[00:37] complete. But what if the shop owner has
[00:39] no order book to check? There’s no way
[00:41] the cake will be ready for the
[00:43] customer’s birthday. What Lovable
[00:44] co-founder Fabian Hedin first dreamed of
[00:46] was the last software he would ever have
[00:48] to build.
[00:50] Because from then on, whenever you need
[00:52] something, you just have to say it.
[00:54] >> And when we started it it honestly
[00:56] didn't quite work.
[00:58] You could create like simple kind of
[01:00] front end prototypes um but um not
[01:02] really what we wanted it to be um but we
[01:04] kind of believe that the technology
[01:06] would continue evolving and it has.
[01:10] >> At first, the structure was very simple
[01:12] too. You write down what you want to
[01:14] build, and the AI writes a long response
[01:16] . Lovable just extracted the code and
[01:18] displayed it in a side window.
[01:19] From the shop owner’s perspective, the
[01:21] real work starts now. You need to record
[01:23] the order somewhere, send a confirmation
[01:26] email, and process the payment.
[01:28] >> And so if if you're building anything,
[01:30] you kind of have to go to like all of
[01:32] these different services and sign up and
[01:34] like put in your credit card and you you
[01:36] often end up with like 10, 20, 30
[01:38] different services if You're building a
[01:40] somewhat complex product, and so we just
[01:42] want to remove that overhead. Like
[01:44] before, the overhead used to...be
[01:46] writing the code and that is shifting
[01:48] more and more to like copying over API
[01:50] keys and using these different different
[01:52] services.
[01:53] >> So, Lovable is bringing the services
[01:55] users used to sign up for externally,
[01:57] one by one, inside. From hosting the app
[01:59] on the internet to sending emails and
[02:01] receiving payments. So, can we just
[02:03] leave the coding part to the AI? Hedin
[02:06] uses a common and annoying error that
[02:07] developers often face as an example.
[02:10] Let’s say you’re using a payment tool
[02:12] someone else built. The tool gets an
[02:13] update, and how to use it changes. But
[02:16] the AI studied the old manual. Even if
[02:19] you ask it to fix it, it gives you a
[02:20] plausible but outdated answer again.
[02:23] In cases like this, it’s better to
[02:25] update the manual than to ask again.
[02:27] When Luvable finds such errors, it
[02:29] provides the AI with the latest usage
[02:30] instructions whenever the same situation
[02:32] occurs.
[02:33] This is so the user doesn't have to look
[02:35] up and attach manuals every time. Now,
[02:37] let’s move on to problems that can have
[02:38] multiple correct answers. Given the same
[02:40] order screen, someone might want to show
[02:42] the photo first, while another might
[02:43] prefer to show available dates.
[02:46] >> Um, and now when we have much better
[02:49] models than we had back in 2023, um.
[02:51] we were able to build this very complex
[02:54] system around what you're building,
[02:55] where you have kind of multiple agents
[02:57] talking to each other, you have
[02:59] computers that agents can use, and we
[03:01] can, we can fork the agents, we can fork
[03:03] the computers, we can run things in
[03:05] parallel.
[03:06] >> The interesting thing here is that the
[03:08] computer the AI uses is also replicated
[03:10] . If several people draw on a single
[03:12] sheet of paper at the same desk, you
[03:13] wouldn't know what the person next to
[03:15] you erased.
[03:17] Look at the two paths visible on the
[03:18] screen. If you copy the work created up
[03:20] to a certain point in its entirety,
[03:22] everyone can make their own edits on
[03:23] their own desks. The original work
[03:25] remains intact. On one side, they
[03:27] enlarge the cake photo, and on the other
[03:29] , they move the calendar to the front.
[03:32] Now you can actually launch and compare
[03:34] both apps. However, the more options you
[03:37] create, the more work piles up for the
[03:38] person who has to choose at the end. The
[03:40] host asks exactly about this point.
[03:43] Whether increasing the number of AIs is
[03:45] just as effective.
[03:46] >> So, um I think as long as you're able to
[03:48] verify what you're doing, you can start
[03:50] scaling it out, right?
[03:52] If you have bad signal of what agents
[03:54] are doing, it's very hard to do anything
[03:57] in parallel or do anything on a long
[03:59] horizon. Um, and so, when you're
[04:02] building software, it's quite easy to
[04:04] verify the build errors and the type
[04:07] errors and these things, right?
[04:09] >> Did you hear the term "build"? It's the
[04:11] process of assembling the written code
[04:13] to verify if it can be executed.
[04:15] Candidates that get stuck here can be
[04:16] filtered out relatively easily. For
[04:18] instance, if you decided to change the
[04:20] order quantity to a number but the code
[04:22] passed a string somewhere, a type
[04:23] checker can find it.
[04:25] However, both the app with the calendar
[04:27] first and the app with the photo first
[04:29] will pass this check. What the store
[04:31] owner is curious about starts here.
[04:32] >> And when you're doing that, it's not
[04:35] only about capturing the build errors in
[04:37] the code, right? That's not a business.
[04:40] Uh the business is, are you actually
[04:42] providing value for your users? And
[04:44] verifying that I would say is quite a
[04:46] hard problem actually. Um and you can do
[04:48] things you can look at metrics in your
[04:49] product. You can look are are people
[04:51] paying me if if I have this version of
[04:54] the product and so on.
[04:56] >> This is why Lovable allows you to see
[04:58] where people click and adds features to
[05:00] show different versions even after
[05:01] building the app.
[05:04] Customers stare at photos for a while,
[05:05] only to click a date and find out they
[05:06] can’t book on their birthday. Only then
[05:08] do they just leave. So, would showing
[05:11] the calendar first make it better? Even
[05:12] if it seems like it would, it’s still
[05:14] just a guess.
[05:15] You have to split-test two screens for
[05:17] customers and see if it actually leads
[05:19] to orders to know what to change next.
[05:22] Let’s try hiding the store name this
[05:23] time.
[05:24] There’s a large title with a rounded
[05:26] button underneath, and a soft purple
[05:28] glow on the background. It’s clearly a
[05:30] store you’ve never visited, yet it feels
[05:32] familiar, right? A similar question came
[05:34] up in the interview.
[05:35] If you don’t specify a design, why does
[05:37] everything look like it was stamped out
[05:39] from the same mold?
[05:41] >> It it, it wasn't slop when it started.
[05:43] But then, when you have so many people
[05:44] doing the same thing, you start
[05:45] recognizing. it and you start
[05:47] recognizing that there was no kind of
[05:48] effort put into it and therefore it's
[05:49] slop.
[05:50] Um we've put a lot of Effort into the
[05:52] generation of Lovable to to be more
[05:54] opinionated. And so, we've had our
[05:56] design team kind of go in and, uh, run.
[05:58] like big eval sets of uh of initial
[06:01] generations and kind of be opinionated
[06:04] in uh in the initial direction if the
[06:06] user is not.
[06:08] >> The Lovable design team generated and
[06:09] evaluated several initial drafts that
[06:11] people would receive. This is to decide
[06:13] which design to present first when the
[06:15] user hasn't provided any input.
[06:17] If your store already has specific fonts
[06:19] and colors, things change. If you put
[06:21] them in the workspace in advance, it
[06:22] uses them for any new pages it creates.
[06:24] Even someone who could only ask for it
[06:26] to look "a bit warmer" can point to two
[06:28] screens side-by-side and say, "Let's use
[06:29] the text from the left with the
[06:31] background from the right."
[06:33] They’ve chosen the one they like. Now,
[06:34] finally, I just want to change the color
[06:36] of the order button. Does Lovable call
[06:38] upon its smartest AI even for this
[06:40] request?
[06:42] >> And uh, on top of this, we we have our
[06:44] own routing model where we'll uh look at
[06:45] the request that that you're sending us
[06:47] ; and if it's something simple like
[06:49] change the color of this button, there's
[06:51] no need for anyone.
[06:53] to run like a a very large model.
[06:55] And so then we can go to a smaller model
[06:57] and we fine-tune Open source models, for
[06:59] example for, for this use case.
[07:01] Um, and that is better for the user
[07:03] because it's faster.
[07:04] >> If it's unclear whether a small model is
[07:06] enough, we then pass it to the best
[07:07] model.
[07:08] It reduces waiting times for simple
[07:11] changes and saves costs for both the
[07:13] user and Lovable. While we are busy
[07:15] deliberating with a preview window open
[07:17] , Lovable is focused on one more thing.
[07:20] It's the memory needed to keep the
[07:22] screen you're looking at running.
[07:24] >> Um and I I think for like what is
[07:26] happening here right is that we're
[07:27] taking this kind of general open source
[07:29] software and we're optimizing it for our
[07:31] use case.
[07:33] Like if you if you run V On your local
[07:35] development environment, you don't
[07:36] really care about like a few hundred
[07:38] megabytes of RAM, probably.
[07:40] But if you do that and you multiply it
[07:41] by a million per day, like we start
[07:43] caring.
[07:45] >> So, a developer on the Lovable team
[07:47] rebuilt the code assembly tool using a
[07:49] different language called Rust.
[07:51] The criteria for decision-making we
[07:52] mentioned earlier also apply here. It
[07:54] allows us to compare if the new tool
[07:55] produces the same results as the
[07:57] existing one when given the same code.
[07:59] The more pre-built tests we have, the
[08:01] easier it is to verify.
[08:03] Then, wouldn't it be better to just wait
[08:05] a little for better AI to come out and
[08:07] build accordingly?
[08:09] Lovable chose exactly that path in the
[08:11] beginning.
[08:12] >> Well, um because in in the beginning of
[08:14] Lovable, we did exactly kind of what
[08:16] you're alluding to here in that we
[08:18] wanted to build for for the future where
[08:20] we wanted to um um kind of build A
[08:22] system that, uh, would be able to
[08:23] leverage the next generation of models
[08:25] on.
[08:26] And we ended up. Kind of over investing
[08:28] into this system. And since then, there
[08:30] should be a memo, by the way.
[08:32] But but since then, I've kind of gone
[08:34] around given the advice of like, hey,
[08:36] build for what works today because
[08:38] there's so much value in being able to
[08:39] kind of capture the intelligence of
[08:41] these models and applying them to some
[08:44] >> What we wanted to build at first was a
[08:46] tool that would create every future
[08:48] program for us. But the task right in
[08:50] front of us was to let people who can't
[08:52] write a single line of code see their
[08:53] ideas on screen.
[08:55] Let's go back to the cake shop. The
[08:57] first order has arrived. The owner
[08:59] checks the date to bake the cake, and
[09:01] the customer picks it up on the promised
[09:02] day. Now, that reservation button has
[09:04] finally done its job.
[09:05] Before we distribute work to 100 AIs,
[09:08] this is what we must decide first. What
[09:10] user action would lead us to say this
[09:12] app is better?
