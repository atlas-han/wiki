---
title: "OpenAI가 돌아왔다 | Theo"
type: video
source: https://www.youtube.com/watch?v=mPhtb36-s_U
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 8:32
published: 2026-12-12
created: 2026-12-22
description: "Tech Bridge 한국어 해설 8:32, 공식 챕터 8, 한국어 내레이션 + Theo 원음 발췌(영어) — 두 트랙 모두 원음 발췌를 영어로 잡았다. Theo가 얼리 액세스로 써 본 GPT-6.3 Astra 평가(*holy sh*t, they're back*)를 따라간다 — 프롬프트로 만든 3D 게임 · 벤치마크 다섯 개 전승과 '그럴듯한' 지적 11개 · Codex 스레드 145개 중 130개 · 토큰 가격과 실제 일의 값(1시간 27분 · 51달러 남짓) · 게임 엔진 이식 · 벨 문제와 코드베이스 절반 줄이기 · '가장 믿는 모델'. 무캡션 구간 없음."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=mPhtb36-s_U
**Channel**: Tech Bridge · **Duration**: 8:32 · **Published**: 2026-12-12

> **게시일.** info.json `upload_date` **`20261212`**, `timestamp` 1797112823(= 2026-12-12 22:00:23 UTC = **2026-12-13 07:00 KST**), `availability`=`public`. 2026-12-22 회차에서 받았다 — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주 밀린 분량을 한 번에 받은 회차다. `upload_date`는 UTC 기준이라 KST 게시일(12-13)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이고, ⭐ **Theo의 원음 발췌 아홉 자리(`>>` 뒤)를 영어 그대로 적었다**(*The only thing I think OpenAI got wrong here is the name.* …). `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 내레이션 자리에서는 **영어 더빙의 ASR**(*This is the conclusion developer YouTuber Theo reached …* — 3인칭)이고, 발췌 자리에서는 **같은 영어 원음** 을 적었다. 두 트랙의 영어 발췌는 낱말 몇 개만 다르다(ko-orig *make shit like this* / en-orig *make like this* · 문장 경계). **영어 인용은 en-orig에서 했고 ko-orig와 대조했다. 한국어 인용은 전부 ko-orig다.** en-orig의 내레이션 자리(더빙)는 인용하지 않았다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **무캡션 구간이 없다**(`gaps.py` 4.5초 기준 두 트랙 모두 0곳). 원음 발췌 자리: 00:07~00:14 · 01:07~01:33 · 01:39~02:01 · 02:22~02:48 · 04:48~05:19 · 05:46~05:58 · 06:21~06:36 · 07:35~07:54 · 08:16~08:21.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *테오 · 태오* → Theo(제목 · tags — 한 편 안에서 두 표기가 섞인다), *아스트라* → Astra, *제미나이 포 데온 · 네온 · 네오* → Gemini 4 Neon(앞선 Theo 편 · 원음 *neon*), *페이블* → Fable, *오퍼스* → Opus, *솔* → Sol(원음 ko-orig *Soul* · en-orig *Soul*), *닷세* → 닷새, *세 대가 바뀐* → 세대가 바뀐, *케임 엔진* → 게임 엔진, *고도* → Godot(원음 *Godot port*), *T3 코드* → T3 Code, *이전 육점이 아스트라와 솔* → 이전 6.2 Astra와 Sol(앞의 *6.2 때는*).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *위키드 엔진*(05:35) — 엔진 이름으로 보이나 확인하지 않았다. ② 원음 *This was Grock 47*(01:46~01:48, 두 트랙 같음) — 7월 비교 대상 모델 이름으로 보이나 정하지 않았다. ③ 원음 *fish flop builds*(01:39~01:42) — 게임 · 프로젝트 이름으로 보인다. ④ *유니티로는 예전에 접었던 게임 아이디어를 다시 만들겠습니다*(06:09~06:14) — 시제가 어긋난다(*만들게 했습니다* 일 수 있다).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`yvVo3eq0UKE`, *holy sh*t, they're back | Theo - t3.gg*)을 열지 않았다. 수치(벤치마크 5개 1위 · 35개 중 11개 · 145개 중 130개 · 90% · 1시간 27분 / 2시간 59분 · 51달러 · 40분 · 1시간 37분 · 탈것 12개 · 10% / 35%)는 내레이션이 옮긴 대로다. 영상은 **공개 전 얼리 액세스** 기간에 찍혔고, Astra 비용은 6.2 요금으로 계산한 추정치라고 내레이션이 밝힌다.


## 설명란

Theo가 얼리 액세스로 써 본 GPT-6.3 Astra 평가를 정리했습니다. Theo는 이름만 틀렸다, GPT-7이라고 불러야 했다고 말합니다. 벤치마크 5개에서 모두 1위를 했고, 써 보기 전 0개였던 Codex 스레드는 145개 중 130개가 Astra로 바뀌었습니다. 같은 작업을 끝내는 데 Astra는 1시간 27분, 다음으로 빠른 모델은 2시간 59분이었습니다. 코드 리뷰를 믿을 만한지, 비용은 어떤지, 게임 엔진 이식, 아직 못 하는 일까지 따라갑니다.

00:00 훅
00:30 프롬프트로 만든 게임
02:01 벤치마크 전승, 그런데
02:58 기본 모델이 되다
04:06 비싼 모델일까
05:29 며칠 걸릴 일을 한 시간에
06:49 아직 못 하는 것
07:13 그래도 믿는 이유

원본 영상: holy sh*t, they're back | Theo - t3.gg
https://www.youtube.com/watch?v=yvVo3eq0UKE

#OpenAI #GPT #AI코딩 #Codex #Theo

> info.json `tags`: AI · AI 코딩 · Astra · Codex · GPT-6.3 · GPT-6.3 Astra · OpenAI · Theo · t3.gg

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). Theo 원음 발췌 아홉 자리는 영어 그대로 적혔다)

[00:00] 오픈AI가 돌아왔습니다. 개발자
[00:02] 유튜버 테오가 GPT 6.3
[00:05] 아스트라를 먼저 써보고 내린
[00:06] 결론입니다.
[00:07] >> The only thing I
[00:08] think OpenAI got
[00:09] wrong here is the
[00:10] name. This shouldn't
[00:11] be 6.3 Astra. This
[00:13] should be GPT-7.
[00:15] >> 자기가 만든 벤치마크 다섯 개에서 이
[00:17] 모델은 처음으로 전부 1등을
[00:19] 했습니다. 정말 그 정도일까요?
[00:22] 그리고 지금 쓰는 모델을 바꿔야 할
[00:24] 만큼일까요? 게임, 디자인, 비용과
[00:27] 속도, 그리고 테오가 인정 한
[00:28] 한계까지 차례로 보겠습니다. 첫 답은
[00:31] 게임입니다. 지금 보시는 건
[00:33] 브라우저에서 돌아가는 3차원 수중
[00:35] 타워 게임인데요. 맥북에서 초당 60
[00:38] 프레임으로 돌아갑니다. 테오 말로는
[00:40] 끝까지 깨는데 두 시간은 넘게 걸리는
[00:43] 분량입니다. [음악] 그런데 도입부
[00:45] 대부분은 프롬프트 한 번으로
[00:46] 나왔습니다. 테오는 모델이 예전보다
[00:49] 3차원 데이터를 훨씬 많이 배운 것
[00:51] 같다고 추측합니다. [음악] 나머지는
[00:53] 짧은 후속 요청이었습니다.
[00:55] 동굴로 더 깊이 들어가게 해 줘.
[00:57] 밝은 [음악] 구름 줄이고 더
[00:59] 다양하게. 조금 더 무섭게. HDR
[01:01] 조명도 손 봐 줘. 모델은 이걸
[01:04] [음악] 다 처리하고 그 이상을
[01:05] 해냈다고 합니다.
[01:07] >> Do you hear what I'm
[01:08] saying though? I'm
[01:09] like excited to show
[01:10] you a reveal that I
[01:12] had very little to
[01:13] do with the creation
[01:14] of. I gave it a
[01:15] vague idea of the
[01:16] things I liked and
[01:17] what I wanted it to
[01:17] make, and it made
[01:19] something
[01:19] unbelievable because
[01:21] now the models are
[01:22] good enough to do
[01:23] this.
[01:24] Like
[01:25] do you guys
[01:26] understand how crazy
[01:26] it is that I'm
[01:27] discovering things
[01:28] in my own game that
[01:30] I just prompted into
[01:31] existence?
[01:33] >> 얼마나 빨리 달라졌는지도 보여줍니다.
[01:35] [음악] 불과 7월에 같은 요청을
[01:37] 했을 때 나온 결과부터 보시죠.
[01:39] >> Like reminder that
[01:41] fish flop builds
[01:42] looked like this.
[01:44] Not a year or two
[01:45] ago, a few months
[01:46] ago. This was Grock
[01:47] 47. Just in July,
[01:49] the model still had
[01:50] not figured out.
[01:51] What I meant when I
[01:52] said 3D Subnautica
[01:53] style. They like
[01:54] couldn't do that
[01:55] right. They would
[01:56] make shit like this
[01:57] literally 5 to 6
[01:59] months ago.
[02:00] And it looks like
[02:01] this.
[02:02] >> 이전 벤치마크는 6.2 시리즈가 이미
[02:04] 휩쓸어서 테오는 [음악] 리뷰할 풀
[02:06] 리퀘스트를 바꾸는 식으로 벤치를 새로
[02:08] 손봤습니다. 숫자로도 보겠습니다.
[02:10] 테오의 코드 리뷰 벤치마크에서도
[02:12] 아스트라가 1등입니다. 그런데 옆
[02:14] 칸이 눈에 띕니다. [음악] 찾아낸
[02:16] 문제 서른 다섯 개 가운데 열 한
[02:18] 개는 그럴듯하다로 분류됐습니다.
[02:22] >> It does still have
[02:23] one of the problems
[02:23] the 6.2 models did,
[02:25] which is that it
[02:25] reports a few too
[02:26] many things that are
[02:27] plausible but not
[02:29] necessarily true or
[02:30] even necessary to
[02:31] act against. It has
[02:33] definitely hurt in
[02:34] some of my review
[02:35] loops when I use it
[02:36] to like give
[02:37] feedback to other
[02:38] models. One of those
[02:39] death loops I showed
[02:40] in the video with
[02:41] neon getting killed
[02:42] by Soul, sadly, was
[02:44] still 6.3 Astra.
[02:46] That means you
[02:46] should be a little
[02:47] careful having this
[02:47] model reviewing the
[02:48] work of others.
[02:49] >> 그래서 조언은 [음악] 다른 모델의
[02:51] 작업을 검토하는 역할로는 조심해서
[02:53] 쓰라는 겁니다. 그런데 테오는 바로
[02:55] 이어서 자기는 [음악] 그렇게 쓰지
[02:56] 않는다고 말합니다.
[02:58] 얼마나 쓰는지도 그래프로 보여줍니다.
[03:00] 써보기 전 닷세 동안 테오가 고른
[03:02] 코덱스 스레드는 [음악]
[03:03] 0개였습니다. 써본 뒤 닷세 동안은
[03:06] 새 코덱스 스레드 145개 가운데
[03:08] 130개에서 아스트라를 골랐습니다.
[03:11] 공개 뒤에는 자기 스레드의 90%
[03:13] 이상을 이 모델로 쓰겠다고 했고
[03:15] [음악] 기본 모델도 아예
[03:16] 바꿨습니다. 클로드 모델에서 좋아하던
[03:19] 점도 이제 이 모델이 한다고 합니다.
[03:21] 글을 잘 쓰고 피드백을 주면 쓰는
[03:24] 방식을 바로 바꾸고 앞뒤 맥락을 훨씬
[03:26] 잘 이해한다는 겁니다. 얼리 액세스를
[03:29] 받긴 했지만 오픈에이아이가 [음악]
[03:31] 말을 막은 건 없다고도 강조합니다.
[03:33] 6.2 때는 대놓고 오픈했으니까요.
[03:35] 오픈에이아이 모델의 약점으로 늘
[03:37] 꼽히던 화면 [음악] 디자인도
[03:39] 달라졌다고 합니다. 아이콘, 그래픽,
[03:42] SVG, 3차원 표현은 세 대가 바뀐
[03:44] 수준이라고 말합니다. [음악] 얼리
[03:46] 액세스 동안은 이 모델이 쓴 코드를
[03:48] 배포할 수 없어서 만든 화면을 캡처해
[03:50] 다른 모델에게 참고로 줬다고 합니다.
[03:53] 다만 버릇도 있습니다. 하나, 둘,
[03:55] 셋으로 나누는 구성을 자주 되풀이해서
[03:57] [음악]
[03:58] 모두가 이 모델로 디자인하면 조금
[04:00] 다듬어진 새 슬롭이 될 수도 있다고
[04:02] 걱정합니다. [음악]
[04:03] 그래도 그 틀에서 벗어나라고 하면
[04:05] 어렵지 않게 바꾼다고 합니다. 그럼
[04:07] 함정은 값일까요? 토큰 당 가격만
[04:10] 보면 싸지 않습니다. [음악]
[04:11] 그래서 태오는 실제 일로 쟀습니다.
[04:14] 토큰 가격과 실제로 일을 시킬 때
[04:16] 드는 돈은 [음악] 전혀 다르다는 게
[04:18] 태오의 오랜 주장입니다. 자기 제품
[04:20] T3 코드의 실제 이슈 몇 개를
[04:22] [음악] 아스트라, 제미나이 포
[04:24] 데온, 페이블, 오퍼스에게 똑같이
[04:26] 시켰습니다.
[04:27] 전부 끝내는데 아스트라는 한 시간
[04:29] 27분, 그다음으로 빠른 오퍼스는 두
[04:32] 시간 [음악] 59분이었습니다.
[04:34] 첫 시도 비용은 아스트라가 51달러
[04:36] 남짓으로 네온과 거의 [음악] 같았고
[04:38] 페이블과 오퍼스는 그 두 배쯤
[04:40] 들었습니다. 토큰을 훨씬 적게 쓰기
[04:42] 때문입니다. 단 아직 공개 전이라
[04:44] 아스트라 비용은 이전 6.2 [음악]
[04:46] 요금으로 계산한 추정치입니다.
[04:48] >> It's not that it
[04:49] generates tokens
[04:50] super fast, it's
[04:50] just that through
[04:51] its efficiency and
[04:52] its desire to
[04:53] complete the task
[04:54] faster, [음악]
[04:54] it's able to get the
[04:55] work done way
[04:56] quicker.
[04:57] Just in general.
[04:58] I've been surprised
[04:59] at how good it is at
[05:00] this type of stuff.
[05:01] It's also better at
[05:02] time estimates,
[05:03] understanding Time
[05:03] in general, and I
[05:04] would argue most
[05:05] importantly,
[05:06] understanding what
[05:08] time cost comes with
[05:09] the things that it
[05:10] runs. It knows that
[05:11] when it runs a huge
[05:12] test suite, that
[05:13] it's going to take
[05:13] some time, so it
[05:14] tries to avoid. It
[05:15] until it is ready to
[05:16] do such. It has a
[05:17] better intuition; is
[05:18] the best way I can
[05:19] explain it. [음악]
[05:20] >> 다른 모델들의 피드백을 받아 다시
[05:22] 고치게 하자 오퍼스는 평균 점수가
[05:25] 오히려 떨어졌습니다. 아스트라,
[05:26] [음악] 네온, 페이블은 대체로
[05:28] 올랐습니다. 태오가 가장 놀란 건
[05:31] 케임 엔진 이식입니다. [음악]
[05:32] 앞에서 본 게임을 언리얼, 고도,
[05:35] 유니티, 그리고 위키드 엔진으로
[05:36] 옮겨달라고 한 겁니다. [음악] 오후
[05:38] 3시 23분에 시작했는데 한 시간도
[05:41] 안 돼 완전히 새 엔진으로 옮겨
[05:42] 놓았습니다. [음악] 고도 버전은
[05:44] 40분쯤 걸렸습니다.
[05:46] >> It it did it.
[05:48] I didn't think this
[05:48] would be possible.
[05:49] [음악]
[05:50] It's pretty nuts it
[05:51] can just do stuff
[05:52] like that. It was
[05:54] able to do the Godot
[05:55] port even faster.
[05:56] Took around 40
[05:57] minutes for that
[05:58] one. [음악]
[05:59] >> 대충 만든 데모라고 해도 코드가 수만
[06:01] 줄이고 물리와 조명, 물 표현까지
[06:03] 들어간 게임입니다. [음악] 태오는
[06:05] 보통 며칠 걸리고 빠지는 것도 많은
[06:07] 일인데 해보니 꽤 탄탄했다고
[06:09] 말합니다. 유니티로는 예전에 접었던
[06:12] 게임 아이디어를 다시 만들겠습니다.
[06:14] [음악] 한 시간 37분 만에
[06:15] 돌아가는 빌드가 나왔고 고치는
[06:17] 시간보다 유니티 컴파일이 더 오래
[06:19] 걸릴 정도였다고 합니다.
[06:21] >> It's on my Mac.
[06:22] But it's it's all
[06:24] over.
[06:26] It's all over.
[06:32] I I I had not seen
[06:33] this one before.
[06:34] >> Game dev is dead.
[06:35] How how did we get
[06:36] here so fast?
[06:38] >> 물론 엉뚱한 [음악] 버릇도
[06:39] 있습니다. 태오가 벨 문제라고 부르는
[06:41] 건데 자꾸 종을 집어넣습니다. 환경에
[06:45] 어울리는 탈것 12개를 만들라고
[06:46] 했더니 그중 [음악] 하나가
[06:48] 종이었다고 합니다.
[06:49] 그럼 다른 모델은 이제 안 쓸까요?
[06:52] 하나는 남겨둡니다. 성능 [음악]
[06:53] 작업입니다. 태오는 자기 코드
[06:56] 베이스를 절반으로 줄이라는 목표를
[06:58] 줬습니다. 아스트라는 10%도 못
[07:00] 지우고 멈췄고 네오는 35%까지
[07:03] 지웠습니다. [음악]
[07:04] 벤치마크 하나를 끝까지 물고 늘어지는
[07:06] 끈기는 아직 네오가 낫다는 겁니다.
[07:09] 긴 작업에서 조금 흔들린다는 점도
[07:11] 태오가 [음악] 직접 짚었습니다.
[07:13] 그런데도 태오는 아스트라가 더 좋은
[07:15] 모델이라고 말합니다. [음악] 믿을
[07:17] 수 있어서입니다. 태오는 새 모델을
[07:20] 오래 쓰다 보면 그 모델의 말과
[07:22] 행동을 믿어도 되는지 감이 생긴다고
[07:24] [음악] 말합니다. 이전 육점이
[07:25] 아스트라와 솔은 끝내 믿지 못했고
[07:28] 오퍼스는 그 기준을 넘었고 페이블은
[07:31] 반쯤, 네오는 [음악] 꼼꼼해서 믿을
[07:34] 만했다고 합니다.
[07:35] >> Astra is my new most
[07:36] trusted model. This
[07:38] is the one that if
[07:39] it says the code is
[07:40] ready to merge, I
[07:41] trust it and I
[07:41] merge. Can it send
[07:43] you down some crazy
[07:44] rabbit holes that
[07:45] aren't that
[07:45] important?
[07:46] Sure. [음악] But if it
[07:47] says you're good to
[07:48] go, it is very
[07:49] unlikely you're not,
[07:50] as long as you've
[07:50] had at least one
[07:51] other model take a
[07:52] quick look for some
[07:53] of those bigger,
[07:53] hairier changes.
[07:55] >> 실제로 지난 며칠 동안 아스트라가
[07:57] 괜찮다고 해서 그대로 머지한 코드가
[07:59] 셀 수 없이 [음악] 많다고 합니다.
[08:01] 정리하면 세 가지입니다. 같은 일을
[08:03] 절반 시간에 비슷하거나 더 적은 값에
[08:06] 끝냅니다. 게임과
[08:08] 손이 많이 가던 일이 프롬프트
[08:09] [음악] 몇 줄로 줄었습니다. 그리고
[08:12] 남의 작업 리뷰나 끝까지 버티는 일은
[08:14] 아직 조심해야 합니다.
[08:16] >> This is a great
[08:17] release and it puts
[08:18] OpenAi not just in
[08:20] second place again
[08:21] but back in first.
[08:22] >> 오픈AI가 돌아왔다는 테오의
[08:24] 결론입니다. [음악] 다만 공개 전
[08:26] 얼리 액세스로 찍은 영상이라 사용량
[08:28] 한도가 어떨지는 아직 모른다고
[08:30] [음악] 덧붙였습니다.

## 트랜스크립트 — en-orig (내레이션 자리는 영어 더빙 ASR(인용하지 않음), 원음 발췌 자리는 같은 영어 원음 — 영어 인용은 이 트랙에서 하고 ko-orig와 대조. 무캡션 구간 없음)

[00:00] OpenAI is back. This is the conclusion
[00:03] developer YouTuber Theo reached after
[00:05] getting early access to GPT-6.3 Astra.
[00:07] >> The only thing I think OpenAI got wrong
[00:10] here is the name.
[00:11] This shouldn't be 6.3 Astra. This should
[00:14] be GPT-7.
[00:15] >> It’s the first model to take first place
[00:18] across all five benchmarks he created.
[00:20] Is it really that good? And is it enough
[00:23] to make you switch from your current
[00:25] model? We’ll look at gaming, design,
[00:27] cost and speed, and even the limitations
[00:29] Theo acknowledged, in order. The first
[00:31] answer is gaming. What you’re seeing now
[00:34] is a 3D underwater tower game running in
[00:36] a browser. It runs at 60 frames per
[00:38] second on a MacBook. Theo says it takes
[00:41] over two hours to beat from start to
[00:43] finish. But most of the intro came from
[00:46] a single prompt. Theo speculates that
[00:49] the model seems to have learned much
[00:51] more 3D data than before. The rest were
[00:53] short follow-up requests.
[00:55] Make it go deeper into the cave. Reduce
[00:58] the bright clouds and add more variety.
[00:59] Make it a little scarier. Adjust the HDR
[01:02] lighting as well. The model reportedly
[01:04] handled all of this and even more.
[01:07] >> Do you hear what I'm saying though? I'm
[01:09] like excited to show you a reveal that I
[01:11] had very little to do with the creation
[01:14] of. I gave it a vague idea of the things
[01:17] I liked and what I wanted it to make,
[01:19] and it made something unbelievable
[01:20] because now the models are good enough
[01:23] to do this.
[01:24] Like do you guys understand how crazy it
[01:27] is that I'm discovering things in my own
[01:30] game that I just prompted into existence
[01:33] ?
[01:33] >> He also shows how quickly things have
[01:35] changed. Let’s look at the results from
[01:37] when he made the same request back in
[01:39] July.
[01:39] >> Like reminder that fish flop builds
[01:42] looked like this. Not a year or two ago
[01:45] , a few months ago. This was Grock 47.
[01:48] Just in July, the model still had not
[01:50] figured out. What I meant when I said 3D
[01:53] Subnautica style. They like couldn't do
[01:55] that right. They would make like
[01:57] this literally 5 to 6 months ago.
[02:00] And it looks like this.
[02:02] >> Since the 6.2 series already swept
[02:04] previous benchmarks, Theo revamped his
[02:06] benchmark by changing the pull requests
[02:08] to be reviewed. Let’s look at the
[02:09] numbers as well. Astra is also in first
[02:11] place in Theo’s code review benchmark.
[02:14] But the column next to it stands out.
[02:16] Out of thirty-five issues identified,
[02:18] eleven were classified as "plausible."
[02:22] >> It does still have one of the problems
[02:24] the 6.2 models did, which is that it
[02:26] reports a few too many things that are
[02:28] plausible but not necessarily true or
[02:30] even necessary to act against.
[02:33] It has definitely hurt in some of my
[02:35] review loops when I use it to like give
[02:37] feedback to other models.
[02:39] One of those death loops I showed in the
[02:41] video with neon getting killed by Soul,
[02:43] sadly, was still 6.3 Astra.
[02:46] That means you should be a little
[02:47] careful having this model reviewing the
[02:49] work of others.
[02:49] >> So the advice is to be careful when
[02:51] using it to review the work of other
[02:53] models. But Theo immediately follows up
[02:55] by saying that he doesn't use it that
[02:57] way.
[02:58] He even shows a graph of how much he
[03:00] uses it. In the five days before he
[03:02] tried it, the number of Cursor threads
[03:03] Theo chose was zero. In the five days
[03:05] after he tried it, he chose Astra for
[03:08] 130 out of 145 new Cursor threads.
[03:11] He said he would use this model for over
[03:13] 90%of his threads after the release, and
[03:15] he even changed his default model
[03:17] entirely. He says this model now does
[03:19] the things he used to like about the
[03:20] Claude models.
[03:22] It writes well, immediately adjusts its
[03:24] style when given feedback, and
[03:26] understands context much better. He also
[03:28] emphasizes that although he received
[03:30] early access, OpenAI did not restrict
[03:31] what he could say.
[03:33] That's because they were open about it
[03:34] when version 6.2 was released. He says
[03:36] that UI design, often cited as a
[03:38] weakness of OpenAI models, has also
[03:40] changed. He claims icons, graphics, SVGs
[03:42] , and 3D representations have improved
[03:44] by a whole generation.
[03:46] Since he couldn't distribute the code
[03:47] written by this model during early
[03:49] access, he captured screenshots of the
[03:50] screens it created and provided them to
[03:52] other models as reference. However, it
[03:53] does have a habit. He worries that
[03:55] because it frequently repeats a
[03:57] structure divided into one, two, and
[03:58] three, if everyone designs with this
[04:00] model, it could become a slightly more
[04:02] polished kind of "slop." Still, he says
[04:03] that if you tell it to break out of that
[04:05] framework, it changes without much
[04:06] difficulty. So, is the catch the price?
[04:09] If you look only at the price per token
[04:10] , it’s not cheap.
[04:11] That is why Theo measured it by actual
[04:14] work. Theo’s long-standing argument is
[04:15] that the cost per token and the money
[04:17] spent on actually getting work done are
[04:18] completely different. He gave the same
[04:21] actual issues from his T3 product code
[04:23] to Astra, Gemini 1.5 Pro (Neon), Fable,
[04:25] and Opus to solve.
[04:27] It took Astra one hour and 27 minutes to
[04:30] finish everything, and the next fastest
[04:32] , Opus, took two hours and 59 minutes.
[04:34] The cost for the first attempt was just
[04:36] over 51 dollars for Astra, which was
[04:37] almost the same as Neon, while Fable and
[04:39] Opus cost about twice that.
[04:41] This is because it uses far fewer tokens
[04:43] . However, since it hasn't been released
[04:45] yet, the Astra cost is an estimate
[04:46] calculated based on the previous 6.2
[04:48] pricing.
[04:48] >> It's not that it generates tokens super
[04:50] fast, it's just that through its
[04:52] efficiency and its desire to complete
[04:53] the task faster, it's able to get the
[04:55] work done way quicker.
[04:57] Just in general. I've been surprised at
[04:59] how good it is at this type of stuff.
[05:01] It's also better at time estimates,
[05:03] understanding Time in general, and I
[05:05] would argue most importantly,
[05:06] understanding what time cost comes with
[05:09] the things that it runs. It knows that
[05:11] when it runs a huge test suite, that
[05:12] it's going to take some time, so it
[05:14] tries to avoid. It until it is ready to
[05:16] do such. It has a better intuition; is
[05:18] the best way I can explain it.
[05:20] >> When we had Opus revise its work based
[05:22] on feedback from other models, its
[05:24] average score actually dropped.
[05:26] Astra, Neon, and Fable, on the other
[05:28] hand, generally saw an increase. What
[05:30] surprised Theo the most was the game
[05:32] engine porting. He asked it to move the
[05:34] game we saw earlier to Unreal, Godot,
[05:36] Unity, and the Wicked Engine.
[05:38] It started at 3:23 PM, and in less than
[05:40] an hour, it had completely moved it to a
[05:43] new engine. The Godot version took about
[05:45] 40 minutes.
[05:46] >> It it did it.
[05:48] I didn't think this would be possible.
[05:50] It's pretty nuts it can just do stuff
[05:53] like that. It was able to do the Godot
[05:55] port even faster. Took around 40 minutes
[05:57] for that one.
[05:59] >> Even if it's a rough demo, it's a game
[06:01] with tens of thousands of lines of code
[06:02] , including physics, lighting, and water
[06:04] effects. Theo says that while this
[06:06] usually takes days and leaves things out
[06:08] , the result was surprisingly solid. He
[06:10] used Unity to recreate a game idea he
[06:12] had shelved a long time ago.
[06:14] A working build was ready in an hour and
[06:16] 37 minutes, and he mentioned that the
[06:18] Unity compilation took longer than the
[06:20] actual fixing.
[06:21] >> It's on my Mac.
[06:22] But it's it's all over.
[06:26] It's all over. I I I had not seen this
[06:33] one before.
[06:34] >> Game dev is dead. How how did we get
[06:36] here so fast?
[06:38] >> Of course, it also has some weird habits
[06:40] . Theo calls it the "Bell Problem,"
[06:42] where it keeps inserting bells into
[06:44] things. He asked for 12 vehicles that
[06:45] fit the environment, and one of them
[06:47] turned out to be a bell.
[06:49] So, will he stop using other models?
[06:52] He's keeping one around. For performance
[06:54] tasks. Theo gave it the goal of cutting
[06:57] his codebase in half. Astra stopped
[07:00] after deleting less than 10%, while Neo
[07:02] managed to delete up to 35%.
[07:04] This shows that Neo is still better at
[07:06] sticking with a benchmark until the very
[07:08] end. Theo also pointed out that it tends
[07:11] to struggle a bit with long-term tasks.
[07:13] Still, Theo says Astra is the better
[07:16] model.
[07:17] Because it can be trusted. Theo says
[07:19] that after using a new model for a long
[07:21] time, you get a sense of whether its
[07:23] words and actions can be trusted.
[07:25] He says he couldn't trust Astra or Sol,
[07:27] Opus passed that threshold, Fable was
[07:30] halfway there, and Neo was reliable
[07:32] because it was so thorough.
[07:35] >> Astra is my new most trusted model. This
[07:38] is the one that if it says the code is
[07:40] ready to merge, I trust it and I merge.
[07:42] Can it send you down some crazy rabbit
[07:44] holes that aren't that important?
[07:46] Sure.
[07:47] But if it says you're good to go, it is
[07:49] very unlikely you're not, as long as
[07:50] you've had at least one other model take
[07:52] a quick look for some of those bigger,
[07:54] hairier changes.
[07:55] >> In fact, they say there are countless
[07:57] lines of code they've merged over the
[07:58] last few days because Astra said it was
[08:00] fine.
[08:01] To summarize, there are three things. It
[08:03] finishes the same work in half the time
[08:05] for a similar or lower cost. Gaming and
[08:08] tedious tasks have been reduced to just
[08:10] a few lines of prompts. And you still
[08:12] have to be careful with reviewing others
[08:14] 'work or handling tedious, long-term
[08:16] tasks.
[08:16] >> This is a great release and it puts
[08:18] OpenAi not just in second place again
[08:20] but back in first.
[08:23] >> That is Theo’s conclusion that OpenAI is
[08:25] back. However, he added that since the
[08:27] video was filmed with early access
[08:28] before the release, it’s unclear what
[08:30] the usage limits will be.
