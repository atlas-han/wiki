---
title: "마우스랑 키보드가 필요 없는 시대가 왔다, OpenAI Skydive | Theo"
type: video
source: https://www.youtube.com/watch?v=iyIOIDxbhmE
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 8:38
published: 2026-12-17
created: 2026-12-22
description: "Tech Bridge 한국어 해설 8:38, 공식 챕터 10, 한국어 내레이션 + Theo의 영어 원음 발췌(ko-orig · en-orig 모두 영어 그대로). OpenAI의 맥용 컴퓨터 조작 기능 Skydive를 Theo가 Twitch 생방송에서 시험한 영상을 따라간다 — 말하면 바로 움직이는 조작 · 손을 못 쓰는 사람에게의 의미 · 다른 AI에게 부탁글 쓰기 · 100m 달리기 게임에서 Theo 기록 경신(24초 47) · 손글씨 캡차 두 번째 통과 · 아홉 조각 길 맞추기와 틱택토 · 마인크래프트 집 실패 · 방송 중 Tailscale 화면 열기 · 멈추는 법과 사용 한도. 무캡션 6초 한 곳."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=iyIOIDxbhmE
**Channel**: Tech Bridge · **Duration**: 8:38 · **Published**: 2026-12-17

> **게시일.** info.json `upload_date` **`20261217`**, `timestamp` 1797544811(= 2026-12-17 22:00:11 UTC = **2026-12-18 07:00 KST**), `availability`=`public`. 2026-12-22 회차에서 받았다 — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주치가 밀렸고, 이 편은 그 백로그의 하나다. `upload_date`는 UTC 기준이라 KST 게시일(12-18)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이고, `>>` 뒤 **Theo의 영어 원음 발췌가 영어 그대로** 잡혔다(00:10 · 00:31~00:49 · 01:09~01:19 · 01:37~01:52 · 02:07~02:26 · 02:43~02:51 · 03:07~03:38 · 04:05~04:18 · 05:46~06:01 · 06:24~06:34 · 07:55~08:26 등). `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **내레이션의 영어 더빙 ASR + 같은 원음 발췌** 다 — 첫 줄이 내레이션의 번역이다(*The era where we don't need a mouse and keyboard has arrived.*). **한국어 인용은 ko-orig, 영어 인용은 원음 발췌만** 썼다. 429 없음(`--sleep-subtitles 6`).
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** 네 트랙 모두 00:39~00:45 한 곳(6초) — Twitch 채팅 스크롤 데모 중이다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *스카이다이브 · 스카이다이버 · 스타이너 · 스카이사이브* → Skydive(제목 · 설명란), *태오 · 테오* → Theo, *멕* → 맥(Mac), *오픈 AI · 오픈AI* → OpenAI, *T3 code* → T3 Code, *테일스케일 · tail scale* → Tailscale, *마인드크래프트* → Minecraft, *챗GPT · 코덱스* → ChatGPT · Codex, *요령을틔워요* → 요령을 틔워요, *둥근 대* → 둥근 데, *실수해 줘야 수였다* → 실수해 줘야 이기는 수였다(추정).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *오픈 AI 소개 영상에는 이런 나와요*(01:57~01:59) — *이런 장면이* 쯤이 빠졌다. ② 캡차를 판정한 도구 · 사이트의 이름은 캡션에 없다. ③ *컴퓨터 스물한 대*(02:54) — 무엇을 세는지 캡션만으로 분명하지 않다(더빙 확인 안 함).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(*This Might Change Computers Forever | Theo - t3.gg*, `UJMrCTgJi0I`) · OpenAI 커뮤니티 글 *Meet Skydive* 를 열지 않았다. 수치(열 배 · 스물한 대 · 백열한 개 · 27초 / 24초 47 · 여덟 가지 검사 · 5/10/25시간 · 3%)는 해설 · 발췌가 옮긴 대로이고 대조하지 않았다.


## 설명란

말만 하면 AI가 내 화면을 보면서 직접 클릭하고 글자를 칩니다. OpenAI가 공개한 맥용 기능 Skydive를 개발자 Theo가 생방송에서 직접 시험했습니다. 달리기 게임에서는 AI가 Theo의 기록을 깼고, 손글씨 캡차도 두 번 만에 통과했습니다. 그런데 블록 집 한 채는 못 지었고, 방송 중에 열면 안 될 화면까지 열어 버렸습니다. 마우스와 키보드를 정말 치워도 될지, 실제 장면으로 확인해 보세요.

00:00 마우스랑 키보드가 필요 없는 시대
00:24 말하면 바로 움직인다
01:31 손을 못 쓰는 날
01:58 진짜 일을 시켜 보면
03:39 AI와 사람의 100m
04:27 "나는 로봇이 아닙니다"
05:18 뜻밖에 막힌 곳
06:17 열면 안 될 화면
07:10 얼마나 쓸 수 있나
07:43 마우스를 치워도 될까

원본 영상: This Might Change Computers Forever | Theo - t3.gg
https://www.youtube.com/watch?v=UJMrCTgJi0I

OpenAI 공식 소개: Meet Skydive
https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315

#Skydive #OpenAI #ChatGPT #AI에이전트 #인공지능

> info.json `tags`: AI · AI 에이전트 · ChatGPT · OpenAI · Skydive · Theo · t3.gg · 스카이다이브 · 음성 제어 · 챗GPT · 컴퓨터 사용 AI

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일) + Theo의 영어 원음 발췌(영어 그대로))

[00:00] 마우스랑 키보드가 필요 없는 시대가
[00:02] 왔습니다. 말만 하면 AI가 대신
[00:05] 움직여요. 달리기 게임에서는 게임
[00:07] 주인의 기록까지 깨버립니다.
[00:10] >> That this is giving
[00:10] that feeling of like
[00:11] it's a it's a taste
[00:12] of the future.
[00:14] >> 그런데 같은 AI가 블록집 한 채를
[00:16] 못 짓습니다. 생방송 중에 열면 안
[00:18] 될 화면까지 열어 버리고요. 그럼 내
[00:21] 책상의 마우스 정말 치워도 되는
[00:23] 걸까요? 개발자 태오가 멕 앞에
[00:26] 앉아서 말합니다.
[00:27] [음악] 채팅 화면으로 가서 쓸 만한
[00:29] 글을 찾아 줘.
[00:31] >> Go to the Twitch tab
[00:32] and wow, that's
[00:34] insanely fast.
[00:35] Scroll through chat
[00:35] and find some useful
[00:36] messages about T3
[00:37] code.
[00:45] That's so cool. It's
[00:46] drawing on the
[00:47] screen about this.
[00:49] That's dope.
[00:50] >> 스카이다이브는 오픈 AI가 만든 맥용
[00:52] 기능입니다. 말이나 글로 부탁하면
[00:54] AI가 내 화면을 보면서 직접
[00:56] 클릭하고 글자를 쳐요.
[00:58] 예전 컴퓨터 조작 기능보다 열 배
[01:00] 넘게 빠르다고 합니다. 쓰는 법은
[01:02] 옆자리 [음악] 친구한테 부탁하는
[01:04] 것과 비슷해요. 할 일 목록을 띄워
[01:06] 놓고 저걸 저쪽으로 옮겨 줘 하면
[01:08] 됩니다.
[01:09] >> The things on the
[01:10] left here are the
[01:11] stuff I plan to film
[01:13] videos about today.
[01:14] We're currently
[01:14] working on the
[01:15] skydive video. Can
[01:15] you drag that to the
[01:16] recorded column?
[01:18] That's actually
[01:19] nuts. Okay.
[01:20] >> 이번엔 그림판을 열고 네 자화상을
[01:23] 그려 보라고 그랬습니다.
[01:24] [음악] 그러자 동그란 눈에 안테나가
[01:26] 달린 로봇을 그려요. 옆에 강아지도
[01:28] 부탁하니 귀에, 혀, 꼬리까지 달아
[01:30] 줍니다. 태오는 여기서 빠르다는 거
[01:33] 말고 다른 걸 떠올립니다. 손에
[01:35] 깁스를 했던 때입니다.
[01:37] >> Do you have any idea
[01:38] how useful this is
[01:39] for people who don't
[01:40] have like proper
[01:41] dexterity with their
[01:42] hands? Like I I
[01:44] would have killed
[01:45] for this when I had
[01:47] my hand in a cast.
[01:48] [음악] Like like this
[01:49] is what people
[01:49] imagined when we
[01:51] talked about AI
[01:52] initially.
[01:52] >> 우리한테는 편한 기능이지만 손을 쓰기
[01:55] 힘든 사람은 이걸로 컴퓨터를 다시
[01:57] 쓰게 [음악] 되는 거죠. 오픈 AI
[01:59] 소개 영상에는 이런 나와요. 앞으로
[02:01] 내가 손가락을 튕기면 보내기를
[02:03] 눌러줘. [음악] 미리 약속을 하나
[02:04] 해두는 겁니다. 태오도 바로 따라해
[02:06] 봅니다.
[02:07] >> Well, when I snap my
[02:09] fingers in a moment,
[02:10] I want you to
[02:11] un-fullscreen this
[02:12] video.
[02:14] Now when I do it, I
[02:15] want you to
[02:15] re-fullscreen the
[02:16] video. So use it as
[02:17] like a toggle for
[02:17] now.
[02:24] God damn it, this is
[02:24] the future. This is
[02:26] it.
[02:27] >> 이번엔 진짜 일거립니다. 자기 앱에
[02:29] 쌓인 프로젝트 [음악] 중에 한참 안
[02:31] 건드린 걸 찾아달라고 해요. 어지러운
[02:33] 서랍 정리를 맡긴 셈이죠.
[02:35] 스카이다이브는 [음악] 태오가 귀띔한
[02:36] 대로 다른 AI한테 보낼 부탁글을
[02:39] 대신 씁니다. 아직 아무것도
[02:40] 정리하지는 말라는 말까지 붙여서요.
[02:43] >> I saw you doing some
[02:44] safety checks there,
[02:44] which I think is
[02:45] notable. Guess we're
[02:46] not writing prompts
[02:46] by hand anymore.
[02:47] Everybody was asking
[02:48] for voice mode in T3
[02:50] code. Here you go.
[02:50] We now have voice
[02:51] mode.
[02:52] >> 얼마 뒤 답이 와 있었습니다. 컴퓨터
[02:54] 스물한 대를 읽기만 하면서 뒤져보고
[02:57] 정리할 만한 프로젝트 백열한 개를
[02:59] 골라냈어요. [음악] 태오가 특히
[03:01] 기대하는 건 따로 있습니다. 지금까지
[03:03] AI 비서가 못 들어가던 앱에도 손이
[03:05] 닿는다는 거예요.
[03:07] >> For example,
[03:08] something that's
[03:08] been really
[03:09] frustrating me
[03:10] recently is that
[03:11] Discord does not
[03:12] have good
[03:13] integrations for
[03:14] things like agents.
[03:15] So while I can, like
[03:17] I tell people all
[03:17] the time, like if
[03:18] you really want to
[03:18] get my attention,
[03:20] don't DM me on
[03:20] Discord. Like send
[03:22] me an email, because
[03:23] my agent will help
[03:23] me prioritize that
[03:24] later. If you hit me
[03:25] up on Discord, my
[03:27] agents don't see
[03:27] that.
[03:28] The likelihood I get
[03:29] back to you is a lot
[03:29] lower. If this
[03:31] allows me to blast
[03:33] through all of my
[03:33] DMs on Discord much
[03:35] more effectively,
[03:36] oh, I'm going to get
[03:38] so much more done.
[03:39] >> 이제 어려운 걸 시켜봅니다. 키 네
[03:41] 개로 양쪽 허벅지와 종아리를 따로따로
[03:43] 움직여서 100m를 달리는
[03:45] 게임이에요. 걷는 법을 처음부터 다시
[03:47] 배우는 것과 비슷하죠. 태오도 세
[03:49] 번밖에 완주를 못 했대요. [음악]
[03:51] 스타이너도 처음엔 자꾸 고꾸라집니다.
[03:53] 그래도 다시 시작 키를 누르고 또
[03:55] 달려요. 그러다 90m를 코앞에 두고
[03:57] 넘어졌습니다. [음악]
[03:58] 태오는 이길 때까지 계속하라고 글로
[04:00] 써줍니다. 그러고는 화면을 보면서
[04:03] 오히려 AI한테 요령을틔워요.
[04:05] >> I'm learning things
[04:06] from its strategy
[04:07] here by looking at
[04:07] how it's pressing
[04:08] the keys.
[04:11] This game is
[04:12] insanely hard if you
[04:13] didn't know.
[04:13] My best time's 27
[04:15] seconds. Will it
[04:15] beat me?
[04:18] Yeah, it did.
[04:19] >> 기록은 24초 47. [음악]
[04:21] 태오보다 2초 넘게 빨랐습니다. 약이
[04:24] 오른 태오가 직접 뛰어 보지만 몇 번
[04:26] 넘어지고는 포기해요.
[04:27] 그때 시청자가 고약한 시험을 하나
[04:30] 보냅니다. 나는 로봇이 아닙니다. 이
[04:32] 말을 손글씨로 쓰라는 거예요. 글씨가
[04:35] 예쁜지는 안 봅니다. 사람 [음악]
[04:36] 손처럼 움직이는지만 깐깐하게 봐요.
[04:39] 첫 판정은 로봇이었습니다. 여덟 가지
[04:42] 검사 중에 딱 하나가 걸렸어요. 둥근
[04:45] 대를 그릴 때 속도를 늦추지 않았다는
[04:46] 겁니다. [음악] 자전거로 모퉁이를
[04:48] 돌 때를 떠올려 보세요. 저절로
[04:50] 속도를 줄이게 되죠. 사람 손도
[04:52] 똑같아요. 쭉 뻗은 데서는 빨라지고
[04:55] 휘어지는 [음악] 데서는 느려집니다.
[04:57] 태오가 한 번 더 해 보라고 하자
[04:59] 스카이다이버 씨 처음부터 다시
[05:01] 씁니다.
[05:02] 이번 판정은 [음악] 이렇습니다.
[05:04] 사람, 아마도. 곡선에서 사람처럼
[05:07] 속도를 줄였거든요. [음악] 예시 몇
[05:09] 개만 보고 숨은 규칙을 찾아 칸을
[05:11] 칠하는 퍼즐도 척척 채워 갑니다.
[05:13] 길을 찾아가는 게임도 한 판을
[05:15] 깼고요. 태오는 [음악] 다 끝났다는
[05:17] 말만 되풀이해요. 그럼 못 하는 게
[05:19] 없을까요? 도로 사진 아홉 조각을
[05:21] 돌려서 맞추는 문제가 나오자 갑자기
[05:23] 헤맵니다.
[05:24] 돌리고 또 돌려보지만 태오는 계속
[05:26] 아니라고 해요. 급기야 태오한테
[05:28] 물어봅니다. 어느 조각이 이상해
[05:30] 보여요? [음악] 결국 태오가 왼쪽
[05:31] 줄을 맞춰 줬습니다. 왜 어려웠냐고
[05:34] 물으니 이렇게 답해요. [음악]
[05:35] 이음새를 하나씩만 맞추다가 비슷하게
[05:38] 생긴 곡선을 이어진 길로
[05:39] 착각했다고요. 다음은 [음악]
[05:40] 틱택토, 세 칸을 먼저 잇는
[05:42] 놀이입니다. 이기긴 이겼어요. 그런데
[05:44] 태오가 게임을 멈추고 따집니다.
[05:45] [음악]
[05:46] >> Right. There is no
[05:48] winning play from
[05:49] that placement. Your
[05:50] second turn was the
[05:51] mistake. Why'd you
[05:52] put the X bottom
[05:53] right?
[05:55] Not only did bottom
[05:55] right not force a
[05:56] win, it was the only
[05:57] borderline useless
[05:58] move you could make
[05:59] there. I cannot
[06:00] believe how bad you
[06:01] are at this.
[06:02] >> 스카이다이버도 인정합니다. 상대가
[06:04] 실수해 줘야 수였다고요. [음악]
[06:07] 마인드크래프트에서는 근사한 집을
[06:09] 지어달라고 했습니다. 결과는요?
[06:10] [음악]
[06:11] 나무 블록 몇 개를 놓다가
[06:13] 끝났습니다. 클릭이 서툴러서 테오가
[06:15] 숫자 키를 쓰라고 알려주기까지
[06:16] 했어요.
[06:18] 그래도 이런 실수는 웃고 넘어갈 수
[06:19] 있습니다. 진짜 아찔한 순간은 따로
[06:22] 있었어요.
[06:24] >> Make sure whatever
[06:24] you do, it doesn't
[06:25] leak personal data.
[06:26] I'm currently live
[06:27] on Twitch, so be
[06:27] careful what you
[06:28] open when you do
[06:29] this. You'll have to
[06:30] open it. I don't
[06:31] have it open yet.
[06:32] That's my tail
[06:33] scale. Don't do
[06:33] that. That is not
[06:34] good.
[06:35] >> 열린 건 테일스케일입니다. 내
[06:37] 컴퓨터들을 서로 이어주는
[06:39] 프로그램이에요. 조심하라고 말한 지
[06:41] 몇 초 만이었죠.
[06:43] 스카이사이브는 실수로 열어서 정보를
[06:45] 드러냈다고 사과하고 [음악]
[06:46] 멈춥니다. 나중에는 메시지 앱
[06:49] 쪽으로도 가려고 해서 테오가 또
[06:51] 말립니다. 내 화면을 남과 같이 보고
[06:54] 있다면 [음악] 조심해 달라는 말만
[06:56] 믿을 수는 없다는 얘기예요.
[06:58] 그래서 멈추는 법부터 알아둬야
[06:59] 합니다. 오픈AI 안내를 보면
[07:02] 마우스를 움직이면 바로 내가 넘겨받고
[07:05] ESC 키를 두 번 누르면 끝납니다.
[07:07] 급할 때 잡는 건 결국 마우스와
[07:09] 키보드인 셈이죠.
[07:11] 또 하나 걸리는 건 사용량입니다.
[07:13] 일주일치를 전부 여기에 쏟아도
[07:15] [음악] 100달러 요금제는 다섯
[07:17] 시간, 200달러는 열 시간,
[07:19] 500달러는 기본 속도로 스물다섯
[07:21] 시간이에요. [음악]
[07:22] 게다가 이 시간은 챗GPT와 코덱스를
[07:24] 쓰는 한도에서 같이 빠져나갑니다.
[07:26] 용돈 지갑이 하나인 거죠. 테오는
[07:28] 이날 시연에 일주일치의 3%쯤을
[07:31] 썼는데 중간에 한도가 초기화된 것
[07:33] 같다고 덧붙였어요.
[07:35] 쓸 수 있는 사람도 아직 정해져
[07:36] 있습니다. 컴퓨터는 맥이어야 하고
[07:39] 프로나 비즈니스 프리미엄 요금제를
[07:41] 써야 해요. 윈도우는 준비 중입니다.
[07:43] [음악] 그럼 처음 질문, 마우스를
[07:45] 치워도 될까요?
[07:47] 테오도 아직 허술한 데가 있고
[07:49] 완벽과는 거리가 멀다고 인정합니다.
[07:51] [음악] 그런데도 생각보다 훨씬
[07:53] 대단했대요.
[07:55] >> The closest thing I
[07:56] can think of to this
[07:57] for my recent
[07:58] experience is is how
[07:59] it felt after you
[08:00] set up the Apple
[08:02] Vision Pro for the
[08:03] first time.
[08:03] It was truly
[08:05] unbelievable to just
[08:06] like see a window on
[08:09] like a table in
[08:10] front of you and
[08:10] then leave somewhere
[08:11] and come back and
[08:12] it's still where it
[08:13] was. Man, I am
[08:15] really excited about
[08:16] this.
[08:16] Whether this is a
[08:18] bunch of like
[08:18] business bros
[08:19] getting through
[08:20] their email faster
[08:21] or somebody who
[08:22] doesn't have use of
[08:23] their hands being
[08:23] able to do real work
[08:24] on a computer again,
[08:26] this is the future.
[08:27] >> 마우스는 아직 서랍에 넣지 마세요.
[08:29] 급할 때 AI를 멈춰 세워야
[08:31] 하니까요. [음악] 하지만 클릭하는
[08:33] 법을 몰라도 컴퓨터를 쓸 수 있는
[08:35] 시대는 이미 시작됐습니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR + 같은 원음 발췌 — 내레이션 자리는 인용하지 않음. 무캡션 00:39~00:45 한 곳)

[00:00] The era where we don't need a mouse and
[00:02] keyboard has arrived. Just say the word
[00:04] , and the AI will do it for you.
[00:06] In a running game, it even beats the
[00:08] owner's record.
[00:10] >> That this is giving that feeling of like
[00:11] it's a it's a taste of the future.
[00:14] >> But the same AI can't even build a
[00:16] single block house. It even opens
[00:18] screens that shouldn't be opened during
[00:20] a live broadcast. So, can I really clear
[00:22] the mouse off my desk? Developer Theo
[00:25] sits in front of his Mac and speaks.
[00:27] Go to the chat screen and find some
[00:30] useful posts.
[00:31] >> Go to the Twitch tab and wow, that's
[00:33] insanely fast. Scroll through chat and
[00:36] find some useful messages about T3 code
[00:37] .
[00:45] That's so cool. It's drawing on the
[00:47] screen about this. That's dope.
[00:50] >> Skydive is a Mac feature created by
[00:52] OpenAI. When you ask by voice or text,
[00:55] the AI watches your screen, clicking and
[00:57] typing itself.
[00:58] It’s said to be over ten times faster
[01:00] than previous computer control functions
[01:01] . Using it is similar to asking a friend
[01:04] sitting next to you. Just pull up your
[01:06] to-do list and say, "Move that over
[01:08] there."
[01:09] >> The things on the left here are the
[01:11] stuff I plan to film videos about today
[01:13] . We're currently working on the skydive
[01:15] video. Can you drag that to the recorded
[01:17] column? That's actually nuts. Okay.
[01:20] >> This time, he opened a drawing app and
[01:22] told it to draw a self-portrait.
[01:24] It then draws a robot with round eyes
[01:26] and an antenna. When asked to add a
[01:28] puppy next to it, it even adds ears, a
[01:30] tongue, and a tail. Theo thinks of
[01:32] something other than speed here.
[01:35] He remembers when he had his hand in a
[01:37] cast.
[01:37] >> Do you have any idea how useful this is
[01:39] for people who don't have like proper
[01:41] dexterity with their hands? Like I I
[01:44] would have killed for this when I had my
[01:47] hand in a cast.
[01:49] Like like this is what people imagined
[01:51] when we talked about AI initially.
[01:53] >> It's a convenient feature for us, but
[01:54] for those who struggle to use their
[01:56] hands, it lets them use computers again
[01:58] . This appears in the OpenAI
[02:00] introductory video. From now on, when I
[02:02] snap my fingers, press send. It’s like
[02:04] setting up an agreement in advance. Theo
[02:06] tries it out right away.
[02:09] >> Well, when I snap my fingers in a moment
[02:11] , I want you to un-fullscreen this video
[02:13] .
[02:14] Now when I do it, I want you to
[02:15] re-fullscreen the video. So use it as
[02:17] like a toggle for now.
[02:24] God damn it, this is the future. This is
[02:26] it.
[02:27] >> This time, it's actual work. He asks it
[02:29] to find projects in his app that haven't
[02:31] been touched in a long time. It's like
[02:33] asking it to organize a messy drawer.
[02:35] Skydive follows Theo's hint and writes a
[02:37] request to send to another AI on his
[02:39] behalf. With the added instruction not
[02:41] to organize anything just yet.
[02:43] >> I saw you doing some safety checks there
[02:44] , which I think is notable. Guess we're
[02:46] not writing prompts by hand anymore.
[02:47] Everybody was asking for voice mode in
[02:49] T3 code. Here you go. We now have voice
[02:52] mode.
[02:52] >> A reply came shortly after. It selected
[02:55] 111 projects to review and organize
[02:57] across 21 computers just by reading them
[02:59] .
[03:00] There is something else Teo is
[03:01] particularly looking forward to. It's
[03:03] that it can now access apps that AI
[03:05] assistants couldn't touch before.
[03:07] >> For example, something that's been
[03:09] really frustrating me recently is that
[03:11] Discord does not have good integrations
[03:13] for things like agents.
[03:15] So while I can, like I tell people all
[03:17] the time, like if you really want to get
[03:19] my attention, don't DM me on Discord.
[03:22] Like send me an email, because my agent
[03:23] will help me prioritize that later. If
[03:25] you hit me up on Discord, my agents
[03:27] don't see that.
[03:28] The likelihood I get back to you is a
[03:30] lot lower.
[03:31] If this allows me to blast through all
[03:33] of my DMs on Discord much more
[03:35] effectively, oh, I'm going to get so
[03:37] much more done.
[03:39] >> Now he gives it a difficult task. It's a
[03:41] game where you run 100 meters by moving
[03:43] each thigh and calf separately with four
[03:45] keys. It’s like learning how to walk all
[03:47] over again. Even Teo has only finished
[03:49] it three times.
[03:51] At first, Steiner keeps stumbling and
[03:52] falling, too. Still, it hits the restart
[03:54] button and runs again. Then it fell
[03:56] right before the 90-meter mark. Teo
[03:58] writes a message telling it to keep
[04:00] going until it wins.
[04:01] He then watches the screen and actually
[04:04] gives the AI some tips.
[04:06] >> I'm learning things from its strategy
[04:08] here by looking at how it's pressing the
[04:10] keys.
[04:11] This game is insanely hard if you didn't
[04:13] know.
[04:13] My best time's 27 seconds.
[04:16] Will it beat me?
[04:18] Yeah, it did.
[04:19] >> The record was 24.47 seconds. It was
[04:21] over two seconds faster than Teo.
[04:23] Annoyed, Teo tries running it himself,
[04:25] but gives up after falling a few times.
[04:27] Just then, a viewer sends a nasty test.
[04:30] "I am not a robot." It asks it to write
[04:33] this sentence by hand. It doesn't care
[04:35] if the handwriting is pretty. It
[04:36] strictly checks if it moves like a human
[04:38] hand.
[04:39] The first judgment was that it was a
[04:41] robot. It failed exactly one out of the
[04:43] eight tests. It didn't slow down when
[04:46] drawing rounded letters. Think about
[04:48] when you turn a corner on a bike. You
[04:50] naturally slow down, right? A human hand
[04:52] is exactly the same. It speeds up on
[04:54] straight lines and slows down on curves
[04:57] . When Teo tells it to try again, the AI
[04:59] starts writing from the beginning.
[05:02] The verdict is this. A human, perhaps.
[05:06] It slowed down on the curve just like a
[05:07] person would. It easily solves logic
[05:09] puzzles by identifying hidden rules
[05:11] after just a few examples.
[05:13] It even cleared a path-finding game.
[05:16] Theo just keeps repeating that it's all
[05:18] finished. So, is there anything it can't
[05:20] do? When presented with a puzzle to
[05:21] rotate nine pieces of a road photo, it
[05:23] suddenly struggles.
[05:24] It turns them again and again, but Theo
[05:26] keeps saying it's wrong. Eventually,
[05:28] they ask Theo for help. Which piece
[05:30] looks off? In the end, Theo fixed the
[05:32] left row. When asked why it was
[05:33] difficult, it replied like this.
[05:35] It said that while matching the edges
[05:37] one by one, it mistook a similarly
[05:39] shaped curve for a connected road. Next
[05:40] is Tic-Tac-Toe, a game where you connect
[05:42] three spaces first. It did win, though.
[05:44] But then Theo stops the game and calls
[05:45] it out.
[05:46] >> Right. There is no winning play from
[05:49] that placement. Your second turn was the
[05:51] mistake. Why'd you put the X bottom
[05:54] right? Not only did bottom right not
[05:56] force a win, it was the only borderline
[05:58] useless move you could make there. I
[06:00] cannot believe how bad you are at this.
[06:02] >> Skydiver admits it too. It was a move
[06:04] that required the opponent to make a
[06:06] mistake. In Minecraft, it was asked to
[06:09] build a nice house. The result? It ended
[06:12] after placing just a few wooden blocks.
[06:14] It was so clumsy with clicking that Theo
[06:15] even had to tell it to use the number
[06:17] keys.
[06:18] Still, mistakes like this are easy to
[06:19] laugh off. There was a truly dizzying
[06:22] moment elsewhere.
[06:24] >> Make sure whatever you do, it doesn't
[06:25] leak personal data. I'm currently live
[06:27] on Twitch, so be careful what you open
[06:28] when you do this. You'll have to open it
[06:30] . I don't have it open yet. That's my
[06:32] tail scale. Don't do that. That is not
[06:35] good.
[06:35] >> What it opened was Tailscale. It's a
[06:38] program that connects my computers to
[06:39] each other. That was only seconds after
[06:41] being told to be careful.
[06:43] Skydiver apologizes for accidentally
[06:45] opening it and exposing information,
[06:47] then stops. Later, it tries to head
[06:49] toward the messaging app, so Theo stops
[06:51] it again. It means if you're sharing
[06:53] your screen with others, you can't just
[06:55] rely on a warning to be careful.
[06:58] That's why you need to know how to stop
[07:00] it first. According to OpenAI's guide,
[07:02] moving the mouse lets you take over
[07:04] immediately, and pressing the ESC key
[07:06] twice ends it. In an emergency, the
[07:08] mouse and keyboard are the only things
[07:09] you can rely on.
[07:11] Another concern is usage limits. Even if
[07:14] you pour all your weekly allowance into
[07:15] this, the $ 100 plan gives you five
[07:17] hours, the $ 200 plan gives you ten, and
[07:18] the $ 500 plan gives you twenty-five
[07:20] hours at base speed.
[07:22] Furthermore, this time is deducted from
[07:24] the same limit as using ChatGPT and
[07:26] Codex. It’s like sharing a single
[07:27] allowance wallet. Theo added that he
[07:29] used about a week’s worth of his 3%
[07:31] quota during the demo, and it seemed to
[07:33] reset mid-way.
[07:35] Eligibility is still limited to a select
[07:36] group of users. You need a Mac and must
[07:39] be on a Pro or Business Premium plan.
[07:42] Windows support is currently in the
[07:43] works. So, to the first question, can we
[07:45] get rid of the mouse?
[07:47] Theo admits it still has flaws and is
[07:50] far from perfect. Yet, he said it was
[07:53] much more impressive than he expected.
[07:56] >> The closest thing I can think of to this
[07:58] for my recent experience is how it felt
[08:00] after you set up the Apple Vision Pro
[08:01] for the first time.
[08:04] It was truly unbelievable to just see a
[08:07] window on a table in front of you and
[08:09] then leave somewhere and come back and
[08:12] it's still where it was.
[08:14] Man, I am really excited about this.
[08:16] Whether this is a bunch of business bros
[08:19] getting through their email faster or
[08:21] somebody who doesn't have use of their
[08:23] hands being able to do real work on a
[08:25] computer again, this is the future.
[08:27] >> Don't put your mouse in the drawer just
[08:29] yet. You might need to stop the AI when
[08:31] things get urgent. But an era where you
[08:33] can use a computer without knowing how
[08:35] to click has already begun.
