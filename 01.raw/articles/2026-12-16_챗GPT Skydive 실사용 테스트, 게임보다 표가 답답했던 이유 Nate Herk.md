---
title: "챗GPT Skydive 실사용 테스트, 게임보다 표가 답답했던 이유 | Nate Herk"
type: video
source: https://www.youtube.com/watch?v=cFJ_SNWsL2Y
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:08
published: 2026-12-16
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:08, 공식 챕터 8, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 내레이션 자리는 인용하지 않음). Nate Herk가 ChatGPT Skydive로 맥을 말로 조작해 도시 건설 게임을 만들고(Codex 병행) 최근 영상 5편의 성적을 구글 시트로 정리한 실사용 영상을 따라간다 — 게임을 직접 해보라고 했다 · 말로 도시를 짓는 순서 · 전광판의 내 얼굴(Canva 그리기) · 표도 잘 만들었는데 · 문서에 옮기는 일 · 같은 부탁을 두 번(재시작) · 화면을 꼭 눌러야 하는 일. ⭐ 무캡션 구간 없음 — Nate Herk의 영어 원음 여섯 자리가 두 트랙에 같은 영어로 잡혔다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=cFJ_SNWsL2Y
**Channel**: Tech Bridge · **Duration**: 9:08 · **Published**: 2026-12-16

> **게시일.** info.json `upload_date` **`20261216`**, `timestamp` 1797411616(= 2026-12-16 09:00:16 UTC = **2026-12-16 18:00 KST**), `availability`=`public`. 2026-12-02~12-21 회차가 전부 `claude` 로그인 만료로 실패해 **2026-12-22 회차(밀린 3주치)에서 받았다** — 게시 6일 뒤다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 내레이션 자리에서 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*I recommend SkyDive for games, but not for tables.*) 화자를 3인칭(*Huck*)으로 부른다. **en-orig의 내레이션 자리는 인용하지 않았다.** 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **원음 여섯 자리가 두 트랙에 같은 영어로 잡혔다** — `>>` 뒤 00:36~00:53 · 03:01~03:21 · 03:57~04:14 · 05:57~06:10 · 07:03~07:25 · 08:09~08:25. 1인칭으로 화면 속 에이전트에게 말을 걸거나(*Can you go faster?*) 시청자에게 말하는(*is there an API? Is there a CLI?*) Nate Herk 본인의 발화로 판정했다. 이 자리만 영어로 인용했다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** **없다** — 네 트랙 모두 빈 곳이 없다. 내레이션과 원음 발췌가 번갈아 이어진다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *스카이다이브 · 스카이 다이브 · 스카이라이브* → Skydive(설명란 · tags), *허크 · 호크* → Herk(설명란 · tags *Nate Herk*, 더빙 *Huck*), *코덱스* → Codex, *캔바* → Canva, *크롬* → Chrome, *그림을리는* → 그림 그리는, *알아듣어도* → 알아들어도, *보태입니다* → 보탭니다, *알려주자는 나옵니다* → 알려 주자는 말이 나옵니다(말 빠짐), *[콧방귀]* → ASR 표기 그대로.
> ⚠️ **판독 · 판정하지 못한 것.** ① 첫머리 *그런데 직접 써 둔 사람은 표 작업은 말립니다*(00:13~00:15) — *써 본 사람* 으로 읽힌다(더빙 *those who've used it*). ② 원음 *So don't use for things that are …*(06:04~06:06) — *use* 뒤 목적어(*this* 등)가 빠진 채로 잡혔다. ③ 재시작 뒤 빨라진 까닭 — 내레이션이 *이 장면만으론 가릴 수 없습니다* 라고 스스로 유보한다.
>
> ⚠️ **해설이고 2차 전달이다.** 설명란에 원본 영상 링크가 없다 — Nate Herk의 어느 영상인지 위키는 확인하지 못했다. Skydive의 제품 사양(출시 시점 · 요금 · 지원 OS)은 캡션 · 설명란에 없다.


## 설명란

네이트 허크가 ChatGPT Skydive로 맥을 조작해 도시 건설 게임을 만들고, 최근 영상 5편의 성적을 구글 시트로 정리했습니다. 게임을 고칠 때는 편했던 음성 조작이 표와 문서를 채울 때는 왜 답답했을까요? 허크가 직접 화면을 보며 지시할 일과 기존 자동화 도구에 맡길 일을 어떻게 구분하는지 살펴봅니다.

00:00 Skydive 실사용 테스트
00:20 게임을 직접 해보라고 했다
01:32 말로 도시를 짓는 순서
02:27 도시 한복판에 내 얼굴을
03:41 표도 잘 만들었는데
05:09 아이디어를 내고 문서에 옮기는 일
06:46 같은 부탁을 두 번 했다
07:42 화면을 꼭 눌러야 하는 일

#ChatGPT #Skydive #Codex #AI자동화

> info.json `tags`: AI 자동화 · ChatGPT · Codex · Nate Herk · OpenAI · Skydive · Tech Bridge · 구글 시트 · 스카이다이브 · 챗GPT · 컴퓨터 사용

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). Nate Herk의 영어 원음 여섯 자리도 영어로 들어 있다)

[00:00] 스카이다이브로 게임은 추천, 표는
[00:02] 비추천입니다. 말로 주문해서 이
[00:05] 도시를 만들고 게임도 직접 해보라고
[00:07] 했습니다. 똑같이 말로 부탁했더니
[00:09] 표에 색도 입히고 [음악]
[00:11] 차트도 그려줍니다.
[00:13] 그런데 직접 써 둔 사람은 표 작업은
[00:15] 말립니다. 그럼 컴퓨터로 하는 일
[00:17] 가운데 뭘 맡겨야 시간을 아낄 수
[00:19] 있을까요? 이 도시에서 공원을
[00:21] 지어달라는 주민의 부탁을 들어주면
[00:22] [음악] 보상을 받습니다.
[00:24] 건물을 눌러서 한 단계 더 올릴 수도
[00:26] 있죠. 지켜보던 허크는 마음이
[00:28] 급해져요. 게임에 이상한 데가 없는지
[00:30] 구석구석 좀 빨리 눌러봤으면
[00:32] 좋겠거든요. 여기서 화면 위쪽을
[00:34] [음악] 보세요.
[00:36] >> Can you go faster?
[00:36] Like test features
[00:37] faster, click
[00:38] around, try things,
[00:39] just move a lot
[00:40] quicker than this.
[00:44] Okay, so it's fast
[00:45] forwarding. But can
[00:46] you yourself try
[00:48] things [음악] faster?
[00:49] Build a house,
[00:50] claiming more
[00:50] challenges. Click on
[00:51] other buttons you
[00:52] haven't yet. You
[00:53] know, try to find
[00:53] the edge cases.
[00:54] >> 빨리 하랬더니 게임 속 시계를 빨리
[00:56] 돌린 겁니다. [음악] 같이 보고
[00:58] 있으니 곧장 고쳐 말할 수 있죠.
[01:00] 아, 네가 빨리 하라고. 처음 허크가
[01:02] [음악] 스카이다이브에 말을 걸 때도
[01:04] 그랬습니다. 어디에 글을 쓰면 되는지
[01:06] 알려달라고 하자 화면에 직접 표시해
[01:08] 줘요. 크롬에서 계정을 고를 때도
[01:10] 마찬가지예요. 그걸로 하자고 했다가
[01:13] 아, 잠깐 다른 걸로 바꿔줘 하고
[01:15] 말을 바꿉니다. 친구한테 길을 알려줄
[01:17] 때를 떠올려 보세요. 어느 골목 앞에
[01:20] 서 있는지 보이면 거기 말고 바로
[01:22] 다음 골목 이 한마디면 되잖아요.
[01:25] 그런데 처음부터 어느 골목으로 갈지
[01:27] 나도 모르면 어떨까요? 이 게임도
[01:29] 처음에 도시를 만들자는 얘기조차
[01:31] 없었습니다. 재미로 뭘 만들어볼까
[01:33] 물었더니 구슬이 굴러가는 장치도
[01:35] 나오고 [음악] 작은 도시도 나와요.
[01:37] 허크는 그중 작은 도시를 고릅니다.
[01:40] 원하는 건 일하다가 잠깐씩 열어볼 수
[01:42] 있는 게임이에요. 인공지능한테 일을
[01:44] 시켜놓고 답을 기다리는 그 짧은 틈에
[01:46] 말이죠.
[01:47] 다음날 열었는데 오전이랑 똑같으면
[01:49] 질리겠죠. [음악]
[01:51] 가게가 그새 좀 커졌다든가 전엔 못
[01:53] 짓던 건물이 열려야 다시 돌아갈 맛이
[01:55] 날 겁니다. 그래서 돌아올 때 그
[01:57] 사이 있었던 일을 알려주자는
[01:59] 나옵니다. 화면이 궁금한데 코덱스가
[02:01] 아직 게임을 만드는 중이에요.
[02:04] 기다리면서 일감을 더 줘요.
[02:05] 코덱스에서 한쪽은 게임을 계속 만들고
[02:08] 다른 쪽은 건물이나 자동차를 어떻게
[02:10] 그릴지 시안을 뽑는 겁니다.
[02:12] 허크는 스카이다이브한테만 말하면
[02:14] 돼요. 방금 얘기한 건 그림 쪽이
[02:16] 전해주고 게임 쪽이 어디까지 됐는지도
[02:18] 좀 봐 줘. 이런 식으로요. 같은
[02:20] 도시라도 그림마다 느낌이 꽤 다르죠?
[02:23] 허크가 원한 건 작은 마을보다는 고층
[02:25] 건물이 빽빽한 도심이었어요. 그런데
[02:27] 저 건물들 사이에 꽤 엉뚱한 걸 놓고
[02:30] 싶어 합니다. 길 가다 고개를 들면
[02:32] 커다란 전광판에 자기 얼굴이 떠 있는
[02:34] 거예요.
[02:35] 사진 한 장 붙이면 될 텐데 일부러
[02:38] 어려운 주문을 합니다. 컴퓨터에서 내
[02:40] 사진을 찾아서 어떤 걸 쓸지 나한테
[02:42] 먼저 보여 줘. 사진을 보면서 캔바의
[02:45] 그리기 도구로 최대한 똑같이
[02:47] 그려달랍니다.
[02:48] 마우스로 그림 그리는 속도가 얼마나
[02:50] 빨라졌는지도 보려고요. 그림을리는
[02:53] 중에도 허크는 건물이나 거리 얘기를
[02:56] 계속 꺼냅니다. 이러다 얼굴 그리던
[02:58] 걸 까먹으면 어쩌나 싶은데요.
[03:01] >> Yeah, it's crazy.
[03:01] It's doing such a
[03:02] good job at managing
[03:03] those two threads
[03:04] and then also coming
[03:04] back over here and
[03:05] not forgetting about
[03:06] the goal of painting
[03:08] this picture.
[03:11] Oh, it's crazy. It
[03:11] feels like you're
[03:12] literally Just
[03:12] talking to a human.
[03:13] The way that it just
[03:13] keeps switching tabs
[03:14] back and forth to
[03:16] see, just to like
[03:17] literally check in
[03:17] to see what where
[03:18] Codex is, and then
[03:19] it switches back and
[03:20] keeps working on its
[03:21] other task.
[03:22] >> 그렇게 공들여서 그린 얼굴입니다.
[03:24] 허크도 이걸 보고 잘 그렸다는 말은
[03:26] 차마 못 해요. 그래도 시간 들여
[03:28] 그렸으니까 그냥 넣자고 합니다.
[03:31] 전광판을 보세요.
[03:33] 방금 그린 얼굴이 걸려 있죠.
[03:34] [음악] 마음에 안 들면 그 자리에서
[03:36] 바꿔 달라고 하면 됩니다. 허크는
[03:38] 게임이나 웹사이트를 만들 [음악] 때
[03:40] 이 점이 좋대요. 이번은 매번 비슷한
[03:43] 순서로 하는 일입니다. 영상을 새로
[03:45] 올릴 때마다 어떤 제목과 썸네일이
[03:47] 먹혔는지 궁금하잖아요. 사람들이
[03:49] 썸네일을 보고 얼마나 눌렀는지
[03:51] 들어와서는 얼마나 오래 봤는지
[03:53] [음악] 최근 영상 다섯 편을 놓고
[03:55] 비교해 달라고 합니다.
[03:57] >> Okay, so it's
[03:57] looking through the
[03:58] reach, the
[03:58] engagement. It's
[03:59] going to do that for
[04:00] the most recent five
[04:00] videos. [음악]
[04:03] in order to really
[04:04] analyze this
[04:05] properly, could you
[04:06] throw this all in a
[04:06] quick Google sheet
[04:07] for me just so I can
[04:08] actually look at the
[04:08] data? And then also
[04:09] if you could make
[04:10] like some charts and
[04:10] visualizations, that
[04:12] really helps me
[04:13] understand what
[04:14] we're looking at.
[04:15] >> 아직 색깔 얘기는 안 했죠? 줄줄이
[04:17] 채워지는 걸 보다가 허크가 한 마디
[04:18] 더 보태입니다. 보기 좋게 색깔도 좀
[04:21] 넣어 줘. 이제 옆에 작은 표가 하나
[04:23] 더 생겨요. 차트에 쓸 데이터만 따로
[04:26] 모으는 겁니다. 차트는 또 다른 탭에
[04:28] 들어가고요. 정작 허크가 궁금한 건
[04:30] 다음 영상에서 뭘 해볼까 이거잖아요.
[04:33] 그래서 완성된 표를 놓고 한
[04:35] 문장으로만 결론을 말해 달라고 해요.
[04:38] 클릭률도 높고 평균 시청 시간도 긴
[04:40] 영상이 하나 눈에 띕니다. 다만
[04:42] 영상마다 공개 시점이 달라 비교할 때
[04:44] 조심해야 해요. 사람들이 일단 눌러본
[04:47] 이유가 궁금하면 제목과 썸네일을
[04:49] 봐야겠죠.
[04:50] 눌러놓고 얼마나 오래 봤는지는 그다음
[04:52] 얘기고요. 그래서 허크가 다시
[04:54] 물어요. 썸네일도 봐달라고 했잖아.
[04:56] 그건 어때? 표를 보며 그때그때 말로
[04:59] 물어보니 꽤 편해 보이죠.
[05:01] 그럼 어디서 시간이 아까웠을까요?
[05:03] 표를 보면서 묻고 답하는 동안엔 잘
[05:06] 안 보이던 게 긴 문서를 하나
[05:08] 써달라고 하니까 드러납니다. 허크의
[05:10] 커뮤니티엔 초보자들이 일주일 동안
[05:12] 매일 과제를 하는 과정이 있어요.
[05:14] 만든지 꽤 돼서 최근 영상에 맞춰
[05:16] 바꾸려고 해요. 스카이 다이브가
[05:18] 마지막 날까지 간 사람들이 무슨
[05:20] 얘기를 했는지 찾아봅니다. 끝까지
[05:22] 하게 만든 재미는 그대로 남겨야
[05:24] 하니까요.
[05:25] 첫날 뭘 만들고 다음 날엔 뭘 더
[05:27] 해볼지 초안이 나옵니다. 허크가
[05:30] 보기에 여기엔 한 가지가 빠져
[05:31] 있어요. 초보자한테 공부해 오라고만
[05:34] 하면 어디까지 해야 오늘 과제가
[05:36] 끝났는지 어떻게 알겠어요. [음악]
[05:38] 그래서 날마다 완료 기준을 붙여달라고
[05:40] 해요. 퀴즈 페이지나 미니게임을
[05:42] 만들면 직접 열어볼 게 남습니다.
[05:45] 따라하기 좋은 영상도 허크가 올린 것
[05:47] 중에서 골라달라고 해요.
[05:49] 이젠 구글 문서에 옮겨 적기만 하면
[05:50] 됩니다. 여기서부터는 호크도 화면을
[05:53] 보면서 할 말이 별로 없어요. 글자가
[05:55] 채워지길 기다릴 뿐이죠.
[05:57] >> But look how slow
[05:57] this is. Like
[05:58] truthfully, the
[05:59] typing is not very
[06:00] fast. It's the video
[06:01] vision, it's the
[06:02] real time listening.
[06:03] That's what's fast.
[06:04] So don't use
[06:06] for things that are,
[06:07] you know, a CLI
[06:08] could do much more
[06:09] efficient and also
[06:10] cheaper.
[06:11] >> 옆에 앉은 친구가 내 말을 찰떡같이
[06:13] 알아듣어도 마우스로 칸을 찾아 글자를
[06:15] 하나씩 입력하려면 시간이 [음악]
[06:16] 걸리죠.
[06:18] 표에 넣을 내용이 다 정해졌다면요?
[06:20] 프로그램끼리 데이터를 한꺼번에
[06:22] 주고받을 수 있는 통로가 있을 때는
[06:24] 그쪽으로 보내면 됩니다. 가령
[06:26] [음악] 마우스로 칸을 채우는 대신에
[06:28] 이 자료를 표로 옮기라는 명령을 글로
[06:30] 입력할 수 있어요. 이때 쓰는
[06:32] [음악] 게 명령줄 도구입니다. 구글
[06:34] 계정을 연결해 둔 기능을 쓰는 방법도
[06:36] 있고요. 허크도 예전보다 빠르게
[06:39] 화면을 다룬다고 감탄했어요.
[06:41] 그래도 자기가 쓰던 방식보다 표가
[06:43] 눈에 띄게 빨리 완성되는지는
[06:45] 모르겠다는 겁니다. 나중에 게임을
[06:47] [음악] 직접 고치려면 어디에 무슨
[06:49] 파일이 있는지 알아야 하잖아요. 그걸
[06:51] 보여달라더니 이번에는 반응 자체가
[06:53] 굼떠요. 지금까지 꽤 많은 일을
[06:56] 맡겼죠. [음악] 도시를 만들다,
[06:57] 얼굴을 그리고 그 와중에 수업까지
[06:59] 뜯어고쳤죠. 허크는 시청자한테도 계속
[07:02] 말을 걸었고요.
[07:03] >> Yeah, this is really
[07:04] slow right now. I'm
[07:05] going to stop this
[07:06] and then I'm just
[07:06] going to go ahead
[07:07] and start it again
[07:08] to see if it's, you
[07:09] know, quicker on a
[07:09] fresh start. So you
[07:10] just helped me build
[07:11] this tiny city. Can
[07:12] you go back into
[07:13] codex and just show
[07:14] me the project and
[07:15] The folders and
[07:15] files, and what I
[07:16] need to know about
[07:17] what you built, so I
[07:18] can maintain it
[07:19] myself?
[07:22] Oh my gosh. Yeah, it
[07:23] feels a lot quicker
[07:24] now. That's crazy.
[07:26] >> 다시 켜니 같은 부탁에도 훨씬 빠르게
[07:28] 반응하는 것 같다고 합니다. 다른
[07:30] 사람도 그런지 찾아봤지만 당장 같은
[07:32] 사례는 못 찾았어요.
[07:34] 오래 켜둔 탓인지 동시에 벌린 일이
[07:36] 많아서인지 이 장면만으론 가릴 수
[07:38] 없습니다. 얼마마다 껐다 켜야 한다고
[07:40] 정할 근거도 없고요. 허크가 그때
[07:43] 스카이라이브가 있었으면 좋겠다고
[07:45] 떠올린 일이 하나 있어요.
[07:46] 예전에 동영상 설정을 100개나
[07:48] 손으로 바꿨던 적이랍니다. 한꺼번에
[07:51] 바꾸는 버튼이 없어서요. [콧방귀]
[07:53] 보고서를 한 번에 못 받으면 하나
[07:55] 열고 내려받고 목록으로 돌아와 또
[07:58] 열어야 하죠.
[07:59] 대신 클릭해 주기만 해도 시간이
[08:00] 남습니다. 허크는 그래서 일을 맡기기
[08:03] 전에 프로그램끼리 직접 연결하는
[08:05] 통로인 API가 있는지부터 살펴보라고
[08:08] 합니다.
[08:09] >> But just really
[08:10] think about first of
[08:11] all, is there an
[08:12] API? Is there a CLI?
[08:13] If yes, use those a
[08:15] hundred times out of
[08:15] a hundred. If you
[08:16] need to be steering
[08:17] real time and it
[08:19] it's not very
[08:19] automation friendly,
[08:20] meaning, you know,
[08:21] APIs or whatever it
[08:22] may be, then that's
[08:24] when you would reach
[08:24] for something like
[08:25] this.
[08:25] >> 이 말도 호크가 스카이다이브에 일을
[08:28] 시켜 놓고 하는 겁니다.
[08:29] 맥을 자주 안 써서 방금 녹화한
[08:31] 파일이 어디 있는지 모르겠답니다. 그
[08:33] 파일을 찾아 구글 드라이브에 올리고
[08:35] 링크를 복사해서 자기한테 메시지로
[08:37] 보내달라고 했어요. 앱을 몇 번이나
[08:39] 옮겨 다녀야 하죠.
[08:40] 호크도 문득 깨닫죠. 이거 그냥
[08:42] 코덱스에 부탁했으면 사용량이 훨씬
[08:44] 적게 들었을 텐데. 앱을 많이
[08:45] 오간다고 꼭 쓸 필요는 없죠. 게임
[08:48] 속 시계가 빨라졌을 땐 호크가 옆에서
[08:50] 봐야 했죠. 무슨 버튼을 더 누를지,
[08:52] 결과를 보고 어디를 고칠지 정해야
[08:54] 했으니까요. 반대로 표를 다 채울
[08:56] 때까지 옆에서 할 말이 딱히 없다면
[08:58] 굳이 그 과정을 지켜볼 이유도
[09:00] 없겠죠. 일을 맡기기 전에 한번
[09:02] 생각해 보세요. 완성된 걸 받아보면
[09:04] 되는 일인가? 화면을 보면서 중간중간
[09:06] 내가 할 말이 있나?

## 트랜스크립트 — en-orig (내레이션 자리는 영어 더빙 ASR(인용하지 않음), 원음 여섯 자리는 ko-orig와 같은 영어. 무캡션 구간 없음)

[00:00] I recommend SkyDive for games, but not
[00:03] for tables. I told it to create this
[00:05] city and play the game myself by
[00:07] speaking. When I asked it to do the same
[00:09] , it colored the table and drew charts.
[00:13] However, those who've used it warn
[00:14] against table work. So, what computer
[00:17] tasks should we delegate to save time?
[00:20] You get rewarded for fulfilling a
[00:21] resident's request to build a park in
[00:23] this city.
[00:24] You can also click on buildings to
[00:26] upgrade them. Watching this, Huck gets
[00:28] impatient. He wants it to click around
[00:31] faster to check every corner for game
[00:33] bugs. Look at the top of the screen here
[00:35] .
[00:36] >> Can you go faster? Like test features
[00:38] faster, click around, try things, just
[00:41] move a lot quicker than this.
[00:44] Okay, so it's fast forwarding. But can
[00:47] you yourself try things faster?
[00:49] Build a house, claiming more challenges
[00:51] . Click on other buttons you haven't yet
[00:52] . You know, try to find the edge cases.
[00:55] >> I told it to be fast, so it just sped up
[00:56] the in-game clock. Since we’re watching
[00:58] together, I can correct it right away.
[01:00] Ah, I meant for you to be faster. It was
[01:02] the same when Huck first talked to
[01:04] SkyDive.
[01:05] When asked where to write, it pointed
[01:07] directly to the screen. It’s the same
[01:10] when choosing an account in Chrome.
[01:12] You might pick one, then change your
[01:14] mind and say, "Wait, switch to the other
[01:16] one." Think about when you’re giving
[01:18] directions to a friend. If you see which
[01:20] alley they're at, you just say, "Not
[01:22] that one, the next one."
[01:25] But what if you don't even know which
[01:27] alley to take yourself?
[01:29] This game didn't even start with an idea
[01:31] to build a city. I asked what we should
[01:33] make for fun, and it suggested a marble
[01:35] run and a small city.
[01:37] Huck chose the small city. What we want
[01:40] is a game we can open briefly while
[01:42] working. During those short gaps while
[01:45] waiting for AI to finish a task.
[01:47] If you open it the next day and it's the
[01:49] same, you'll get bored. It should feel
[01:52] worth returning to, like a shop growing
[01:54] or new buildings unlocking.
[01:56] So, the idea is to have it report what
[01:58] happened while you were away. I’m
[02:00] curious about the screen, but Codex is
[02:02] still building the game. While waiting,
[02:04] we give it more tasks. One side of Codex
[02:07] keeps building the game, while the other
[02:09] drafts designs for buildings or cars.
[02:12] Huck only needs to talk to SkyDive. Like
[02:15] saying, "Pass that design to the
[02:16] graphics team and check the game
[02:18] progress." Something like that. Even for
[02:20] the same city, the vibe is quite
[02:21] different for each drawing, right?
[02:23] What Huck wanted wasn't a small village
[02:25] , but a dense, skyscraper-filled
[02:26] downtown. But he wants to put something
[02:28] quite eccentric between those buildings
[02:31] . Imagine walking down the street,
[02:32] looking up, and seeing your face on a
[02:34] giant billboard.
[02:35] He could just paste a photo, but he
[02:37] makes a difficult request on purpose. "
[02:39] Find my photo on the computer and show
[02:42] me which one you'll use first." He asks
[02:44] it to draw it as accurately as possible
[02:45] using Canva's drawing tool while looking
[02:47] at the photo.
[02:48] He also wants to see how much faster it
[02:50] has become at drawing with a mouse. Even
[02:53] while it's drawing, Hurk keeps bringing
[02:55] up talk about the buildings or the
[02:56] street. I'm worried it might forget
[02:58] about drawing the face.
[03:01] >> Yeah, it's crazy.
[03:02] It's doing such a good job at managing
[03:04] those two threads and then also coming
[03:06] back over here and not forgetting about
[03:08] the goal of painting this picture.
[03:11] Oh, it's crazy. It feels like you're
[03:12] literally just talking to a human. The
[03:13] way that it just keeps switching tabs
[03:15] back and forth to see, just to like
[03:16] literally check in to see where Codex is
[03:18] , and then it switches back and keeps
[03:20] working on its other task.
[03:22] >> That is the face drawn with such effort
[03:24] . Even Hurk can't bring himself to say
[03:26] it's well-drawn when he sees it. Still,
[03:28] he says since it took time to draw,
[03:30] let's just use it. Look at the billboard
[03:32] .
[03:33] The face we just drew is up there. If
[03:35] you don't like it, you can just ask it
[03:36] to change it right there. Hurk says this
[03:38] is what's great when building games or
[03:41] websites. This time, it's a task done in
[03:43] a similar sequence every time.
[03:44] Every time you upload a new video,
[03:46] you're curious about which title and
[03:48] thumbnail worked. He asks it to compare
[03:50] the last five videos, checking how many
[03:52] people clicked the thumbnail and how
[03:54] long they watched after entering.
[03:57] >> Okay, so it's looking through the reach
[03:58] , the engagement.
[04:00] It's going to do that for the most
[04:01] recent five videos.
[04:03] In order to really analyze this properly
[04:05] , could you throw this all in a quick
[04:06] Google sheet for me just so I can
[04:08] actually look at the data? And then also
[04:09] if you could make like some charts and
[04:11] visualizations, that really helps me
[04:13] understand what we're looking at.
[04:15] >> We haven't talked about colors yet,
[04:16] right? While watching it fill in the
[04:18] rows, Hurk adds one more thing. "Add
[04:20] some colors to make it look nice." Now,
[04:22] another small table appears on the side
[04:24] . It's gathering only the data to be
[04:26] used for the charts. The charts go into
[04:28] yet another tab. What Hurk is actually
[04:30] curious about is what he should do for
[04:32] the next video. So, he asks it to give
[04:34] him a conclusion in just one sentence
[04:36] based on the completed table.
[04:38] One video stands out with a high
[04:39] click-through rate and long average
[04:41] watch time. However, since the release
[04:42] times for each video are different, you
[04:44] have to be careful when comparing them.
[04:45] If you're curious about why people
[04:47] clicked in the first place, you should
[04:48] look at the title and thumbnail.
[04:50] How long they watched after clicking is
[04:52] a different story. So Huck asks again. I
[04:55] asked you to look at the thumbnail, too
[04:56] . What about that? It looks quite
[04:58] convenient to ask questions verbally
[04:59] while looking at a table.
[05:01] So where was the time wasted? Things
[05:04] that weren't obvious while asking and
[05:05] answering over a table become apparent
[05:07] when you ask for a long document to be
[05:09] written. Huck's community has a course
[05:11] where beginners do daily assignments for
[05:13] a week.
[05:14] It's been a while since it was made, so
[05:16] he's trying to update it to match recent
[05:17] videos. He looks for what people who
[05:19] made it to the last day of Sky Dive said
[05:21] . Because the fun that kept them going
[05:23] until the end needs to be preserved.
[05:26] A draft comes out on what to build the
[05:27] first day and what to try next.
[05:29] In Huck's view, one thing is missing
[05:31] here. If you just tell beginners to
[05:34] study, how would they know when today's
[05:36] assignment is finished?
[05:38] So he asks to include completion
[05:39] criteria for each day. If they make a
[05:41] quiz page or a mini-game, there's
[05:43] something tangible for them to open. He
[05:45] also asks it to pick good follow-along
[05:46] videos from ones he has uploaded.
[05:49] Now, all that's left is to copy it into
[05:50] a Google Doc. From this point on, Huck
[05:52] doesn't have much to say while looking
[05:54] at the screen. He just waits for the
[05:55] text to be filled in.
[05:57] >> But look how slow this is. Like
[05:58] truthfully, the typing is not very fast
[06:00] . It's the video vision, it's the real
[06:02] time listening. That's what's fast. So
[06:05] don't use for things that are, you know
[06:07] , a CLI could do much more efficient and
[06:09] also cheaper.
[06:11] >> Even if a friend sitting next to you
[06:12] understands you perfectly, it takes time
[06:14] to find cells with a mouse and type
[06:16] letters one by one.
[06:18] What if the contents to put in the table
[06:20] are already decided? When there's a
[06:21] channel for programs to exchange data
[06:23] all at once, you can just send it that
[06:25] way. For example, instead of filling
[06:27] cells with a mouse, you can input a
[06:29] command in text to move this data to the
[06:31] table. This is when you use command-line
[06:33] tools. There's also a way to use
[06:35] features that connect to your Google
[06:37] account. Huck also marveled that it
[06:39] handles the screen faster than before.
[06:41] Still, he says he's not sure if the
[06:43] table is noticeably faster to complete
[06:45] than his usual method. To fix the game
[06:47] yourself later, you need to know which
[06:49] files are where, right? When he asked to
[06:52] show that, the response itself was
[06:53] sluggish this time. He’s assigned quite
[06:55] a lot of tasks so far. Building a city,
[06:57] drawing a face, and in the meantime,
[06:59] even overhauling the course. Huck kept
[07:01] talking to the viewers as well.
[07:03] >> Yeah, this is really slow right now. I'm
[07:05] going to stop this and then I'm just
[07:06] going to go ahead and start it again to
[07:08] see if it's, you know, quicker on a
[07:10] fresh start. So you just helped me build
[07:11] this tiny city.
[07:13] Can you go back into codex and just show
[07:14] me the project and The folders and files
[07:15] , and what I need to know about what you
[07:17] built, so I can maintain it myself?
[07:22] Oh my gosh. Yeah, it feels a lot quicker
[07:24] now. That's crazy.
[07:26] >> He says it seems to react much faster to
[07:28] the same request after a restart. I
[07:30] looked to see if others had the same
[07:31] experience, but I couldn't find any
[07:32] immediate examples.
[07:34] Whether it's because it was left on for
[07:36] a long time or had too many tasks
[07:37] running at once, this scene alone can't
[07:39] tell. And there’s no evidence to
[07:40] determine how often it should be
[07:41] restarted. Huck recalls one thing he
[07:44] wished SkyDive had back then.
[07:46] He once had to manually change 100 video
[07:49] settings. Because there was no button to
[07:51] change them all at once. If you can't
[07:53] get reports all at once, you have to
[07:55] open one, download it, go back to the
[07:57] list, and open another.
[07:59] Just having it click for you instead
[08:01] saves time.
[08:02] That's why Huck suggests checking for an
[08:05] API, a direct connection between
[08:06] programs, before assigning a task.
[08:09] >> But just really think about first of all
[08:11] , is there an API? Is there a CLI? If
[08:13] yes, use those a hundred times out of a
[08:15] hundred. If you need to be steering real
[08:18] time and it it's not very automation
[08:20] friendly, meaning, you know, APIs or
[08:21] whatever it may be, then that's when you
[08:23] would reach for something like this.
[08:25] >> He’s saying this while SkyDive is
[08:27] already working on a task.
[08:29] He says he doesn't use a Mac often, so
[08:31] he doesn't know where the file he just
[08:32] recorded is. He asked it to find the
[08:34] file, upload it to Google Drive, copy
[08:36] the link, and send it to him in a
[08:37] message. You have to switch between apps
[08:39] quite a few times.
[08:40] Huck suddenly realizes too. I could have
[08:42] just asked Codex, and it would have used
[08:44] much less resources. Just because you
[08:45] move between many apps doesn't mean you
[08:47] have to use it. When the clock in the
[08:49] game sped up, Huck had to watch from the
[08:50] side. Because he had to decide which
[08:52] button to press next or what to fix
[08:54] based on the results. Conversely, if you
[08:56] don't have much to say while it fills
[08:58] out a table, there's no reason to watch
[09:00] the process. Think about it before you
[09:02] assign a task. Is it something where you
[09:03] just need to receive the finished result
[09:04] ? Do you have anything to say midway
[09:06] while watching the screen?
