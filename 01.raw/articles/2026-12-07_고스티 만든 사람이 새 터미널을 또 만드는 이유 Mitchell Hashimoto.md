---
title: "고스티 만든 사람이 새 터미널을 또 만드는 이유 | Mitchell Hashimoto"
type: video
source: https://www.youtube.com/watch?v=EQyzScOQ__Q
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 10:03
published: 2026-12-07
created: 2026-12-22
description: "Tech Bridge 한국어 해설 10:03, 공식 챕터 11, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Ghostty를 만든 Mitchell Hashimoto의 인터뷰(Show Me Your Stack S2E1, Julia Rosenberg — 설명란 표기)를 따라간다 — 기분 좋은 소프트웨어와 취향 · 터미널만 멈춰 있었다 · AI가 터미널로 돌아온 까닭 · 잠들기 전 맡기는 조사와 핸드오프 문서 · 내가 라우터 · 체인지로그와 코드 읽기 · 새 터미널 Rex · 어디서 돌아가는지 몰라야 한다 · libghostty 위의 Ghostty와 Rex · 기능보다 맞는 모양. ⚠️ 인터뷰 원음의 글자는 캡션에 없다 — 발췌 자리 열 곳(약 4분 45초 — 영상의 47%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=EQyzScOQ__Q
**Channel**: Tech Bridge · **Duration**: 10:03 · **Published**: 2026-12-07

> **게시일.** info.json `upload_date` **`20261207`**, `timestamp` 1796634027(= 2026-12-07 09:00:27 UTC = **2026-12-07 18:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다 — 게시 약 2주 뒤다.** 12-02~12-21 launchd 회차가 전부 `claude` OAuth 만료로 2초 만에 끝나(exit=1) 3주치가 밀렸고, 이 회차가 그 backlog 42편을 한꺼번에 받았다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified` — 앞선 회차의 `variant=gemini` 와 이름이 다르다) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*Ghostty, the terminal developers love most.*) 문장이 ko-orig와 같은 초에 맞물리며 화자를 3인칭(*He says jokingly*)으로 부른다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(이 회차는 본 세션이 `--sleep-subtitles 6` 으로 42편을 순차로 받았다). info.json의 `automatic_captions` 에는 `ko` 항목이 둘(`lang=ko&variant=unified` · `lang=en&tlang=ko` 기계 번역) 있었고, 받아진 `ko` 파일은 `ko-orig` 와 같았다.
> ⭐ **인터뷰 원음은 한 글자도 잡히지 않았다.** 두 트랙 어디에도 Mitchell Hashimoto나 진행자의 영어 문장이 없다. ko-orig의 `>>` 뒤 조각(*음.* 03:27 · 03:52, *예.* 03:55)과 `[음악]` · `[웃음]` 만 발췌 자리에 남았다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 열 곳: 00:14~00:20 · 00:43~00:57 · 01:32~01:57 · 02:39~03:27 · 03:57~04:08 · 04:56~05:59 · 06:05~06:22 · 06:46~07:12 · 07:44~08:15 · 08:45~09:30 — 합쳐 약 4분 45초 — 영상의 47%. ko-orig는 같은 자리에 `[음악]` · `[웃음]` · `>>` 조각이 끼어 경계가 조금 다르게 잡힌다(열두 곳).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: 첫머리 발췌(00:14~00:20) · 취향을 화자가 푸는 자리(00:43~00:57) · 터미널만 멈춰 있었다는 말의 본문(01:32~01:57) · **AI가 터미널을 좋아하는 까닭 뒤의 발췌(02:39~03:27, 48초)** · **핸드오프 때 쓴다는 그 문장(03:47 *그때 쓰는 문장이 이겁니다* 뒤, 03:57~04:08 — 문장 자체가 캡션에 없다)** · **체인지로그를 손으로 쓰고 코드를 직접 읽는다는 챕터의 본문(04:56~05:59, 가장 긴 63초)** — 챕터 제목과 설명란 · 맺음 내레이션의 요약만 있다 · Rex 소개 발췌(06:05~06:22) · Rex 데모 뒤(06:46~07:12) · **왜 Ghostty에 넣지 않았는지의 본문(07:44~08:15)** · 셰프 이야기 뒤와 마지막 챕터의 발췌(08:45~09:30).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *고스티* → Ghostty(설명란 · tags), *고스택* (00:30) → 고스티(더빙 *Ghostty*), *미첼 하시모토* → Mitchell Hashimoto, *하시코프* → HashiCorp, *테라폼* → Terraform, *클라우드 코드* (01:18) → Claude Code(더빙), *클로드 코드* (03:30) → Claude Code, *렉스* → Rex(설명란 · tags), *슈퍼로지컬* → Superlogical(더빙 표기 · 위키 미대조), *고스트 1.4* → Ghostty 1.4(더빙 *Ghost 1.4*), *다친 항목* → 닫힌 항목(더빙 *closed*), *립코스티* → libghostty로 보인다(더빙 *Libcosty* — 표기는 위키의 추정), *페이블* → Fable, *아스트라* → Astra, *오퍼스* → Opus, *솔* → Sol, *PE1 T1* 은 ASR 그대로(더빙도 *PE1 T1*, 뜻은 내레이션이 *1단계의 1번 작업* 으로 푼다), *클라우드를 띄울 수 있습니다*(06:42) → Claude인지 클라우드인지 정하지 못했다(더빙 *the cloud*).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *사람 100명에게 물으면 58명은*(01:08) — 더빙도 *58* 이다. 숫자가 어색하나 고치지 않았다. ② *렉스 스튜디오에서 렉스를 완전히 껐다가*(06:25) — *Rex Studio* 가 무엇인지(제품명 · 데모 화면 · ASR 오인식) 캡션에서 알 수 없다. ③ *클라우드를 띄울 수 있습니다*(06:42~06:44) — Claude(Code)일 수도 있다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 인터뷰(*Why the Ghostty Creator Stopped Using Ghostty | Mitchell Hashimoto* — Show Me Your Stack S2E1, Julia Rosenberg, `rF50NzSIpik`)와 ghostty.org를 열지 않았다. 모델 구분(Fable · Astra · Opus · Sol)과 수치(100명 중 58명 · 2년 · 1,200여 개)는 내레이션이 옮긴 대로이고 대조하지 않았다. 원본 제목의 *Stopped Using Ghostty* 는 캡션에 나오지 않는다.


## 설명란

개발자들이 "그냥 기분이 좋다"고 하는 터미널 고스티(Ghostty). 그걸 만든 미첼 하시모토가 새 터미널 렉스(Rex)를 또 만들고 있습니다.
AI를 매일 쓰면서도 코드는 한 줄씩 직접 읽고, 사람에게 하는 말은 AI에 맡기지 않는 그의 작업 방식과, 고스티가 있는데 왜 또 새 터미널인지 정리했습니다.

00:00 고스티 만든 사람이 새 터미널을 또 만든다
00:30 "기분 좋은" 소프트웨어의 정체: 취향
01:19 터미널만 멈춰 있었다
02:07 AI가 터미널로 돌아왔다
03:04 잠들기 전 AI에게 맡기는 조사와 핸드오프
04:26 모델은 내가 고른다
04:43 체인지로그는 손으로, 코드는 직접 읽는다
05:58 렉스: 꺼져도 그대로, 폰에서도 이어지는 터미널
07:12 어디서 돌아가는지 몰라야 한다
07:42 왜 고스티에 넣지 않았나
08:56 기능보다 맞는 모양

원본 영상: Why the Ghostty Creator Stopped Using Ghostty | Mitchell Hashimoto (Show Me Your Stack S2E1, Julia Rosenberg)
https://www.youtube.com/watch?v=rF50NzSIpik
Ghostty: https://ghostty.org

#Ghostty #터미널 #MitchellHashimoto #AI코딩 #클로드코드 #개발자

> info.json `tags`: AI 코딩 · Claude Code · Ghostty · HashiCorp · Mitchell Hashimoto · Rex · 개발자 · 고스티 · 미첼 하시모토 · 에이전트 · 터미널

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 인터뷰 원음의 영어 글자는 한 자도 없다(발췌 자리에 `>>` 뒤 *음.* · *예.* 조각과 `[음악]` 뿐))

[00:00] 개발자들이 가장 아끼는 터미널,
[00:02] 고스티. 그걸 만든 사람이 새
[00:04] 터미널을 또 만들고 있습니다.
[00:06] 맥에서 켜둔 터미널 창이 아이폰 화면
[00:08] 크기로 줄어들고 폰에서 스크롤하면 맥
[00:11] 화면도 같이 움직입니다.
[00:20] 고스티가 있는데 왜 또 터미널일까요?
[00:22] 답은 AI로 일하는 그의 하루에
[00:24] 있습니다.
[00:25] 그 하루를 보면 내 터미널이 앞으로
[00:27] 어떻게 바뀔지도 보입니다.
[00:30] 고스택을 쓰는 개발자에게 이유를
[00:31] 물으면 답이 늘 같습니다. [음악]
[00:33] 모르겠다. 그냥 제일 기분이 좋다.
[00:36] 테라폼을 만든 하시코프의 공동 창업자
[00:38] 미첼 하시모토는 이게 바로 취향이라고
[00:41] 말합니다.
[00:57] 그가 고스티를 기분 좋게 만들려고
[00:59] 처음 한 일은 아주 작습니다. 창 맨
[01:01] 위 제목 표시줄의 색을 터미널
[01:03] 배경색과 똑같이 맞췄습니다.
[01:05] 맥 기본 터미널을 띄워 보면 둘의
[01:07] 색이 따로 놉니다.
[01:08] 사람 100명에게 물으면 58명은
[01:11] 그런 거 신경 안 쓴다고 할 거라고
[01:12] 그도 인정합니다.
[01:13] 그런데 둘을 나란히 놓고 고르라면
[01:16] 다들 맞춰 놓은 쪽을 고른다는 거죠.
[01:18] 고스티를 시작한 건 클라우드 코드가
[01:20] 나오기 2년 전입니다. [음악] 그는
[01:22] 회사가 어디든 모든 개발자 컴퓨터에
[01:25] 깔리는 프로그램이 딱 셋이라고
[01:26] 봤습니다.
[01:27] 웹 브라우저, 코드 에디터, 그리고
[01:29] 터미널입니다.
[01:55] [음악]
[01:57] 하시코프 시절 만든 것도 전부 명령줄
[02:00] 그도 평생 [음악] 터미널에서
[02:01] 살았습니다.
[02:02] 그래서 물었습니다.
[02:04] 머물고 싶은 곳으로 만들순 없을까?
[02:07] 그런데 뜻밖에도 AI 도구들이
[02:09] 터미널로 몰려들었습니다.
[02:11] 이유는 터미널이 태어난 방식에
[02:12] 있습니다. 터미널 프로그램은 처음부터
[02:15] 서로 이어지라고 만들어졌습니다. 한
[02:17] 프로그램의 출력을 파이프로 다음
[02:19] 프로그램에 넘기는 식이죠.
[02:21] 웹은 반대입니다. 사이트마다 상자에
[02:23] 가두고 서로 말을 걸려면 권한과 키가
[02:26] 필요합니다.
[02:27] 그는 농담처럼 말합니다. 터미널은
[02:29] 원격 코드 실행 서비스라고.
[02:31] 무엇이든 실행하고 어디로든 데이터를
[02:33] 보낼 수 있으니 AI에게는 이보다
[02:36] 좋은 곳이 없습니다.
[02:47] [웃음]
[03:27] >> 음.
[03:30] [음악]
[03:30] >> 어제 밤 클로드 코드에 맡긴 문제도
[03:32] 열어 보여 줍니다. 출시할 것도 정식
[03:34] 제안서도 아닙니다.
[03:35] 데이터가 많은 문제라 다이어그램까지
[03:37] 그려 달라고 해 두고 아침에 폰으로
[03:39] [음악] 읽습니다.
[03:40] 애플 메모에는 자주 쓰는 프롬프트를
[03:42] 모아 둡니다.
[03:43] 계획은 비싼 모델과 다듬고 구현은
[03:45] 다른 에이전트에게 넘깁니다. 그때
[03:47] 쓰는 문장이 이겁니다.
[03:52] >> 음.
[03:55] 예.
[04:08] >> 핸드오프 문서는 단계로 나뉘고 단계는
[04:10] 다시 작업으로 쪼개집니다.
[04:12] 작업 하나는 PR 하나 크기입니다.
[04:14] 리뷰하고 바로 내보낼 수 있을
[04:15] 만큼이죠.
[04:17] 그 다음엔 이 문서 주소를 복사해
[04:19] 에이전트에게 붙여 놓고 이렇게만
[04:20] 말합니다. PE1 T1 [음악] 해.
[04:23] 1단계의 1번 작업을 하라는
[04:25] 뜻입니다.
[04:26] 어떤 모델에 맡길지도 그가 직접
[04:28] 정합니다. [음악]
[04:29] 본인 말로는 내가 라우터입니다.
[04:32] 깊게 생각하고 계획하는 일은
[04:34] 페이블이나 아스트라, 손이 많이 가는
[04:36] 구현과 쉬운 질문은 오퍼스나 솔.
[04:39] 밤새 돌리는 조사에는 페이블을 훨씬
[04:41] 많이 씁니다.
[04:43] 촬영 당일에 한 일도 화면으로 보여
[04:44] 줍니다.
[04:45] 고스트 1.4 마일스톤에서 다친 항목
[04:48] 1,200여 개를 [음악]
[04:49] 체인지 로그 어느 칸에 들어갈지,
[04:51] 빼거나 합칠 것은 무엇인지 AI로
[04:53] 분류해 둔 문서입니다.
[05:25] [음악]
[05:58] 이렇게 일하는 사람이 지금 만드는
[06:00] 것이 슈퍼로지컬의 새 터미널,
[06:02] 렉스입니다.
[06:22] >> 렉스입니다.
[06:25] 렉스 스튜디오에서 렉스를 완전히
[06:26] 껐다가 다시 켜도 하던 자리로 그대로
[06:28] 돌아옵니다. 그리고 같은 화면이
[06:30] 폰에서도 이어집니다.
[06:32] 아이와 밖에 있다가 밤새 받은 문서를
[06:34] 읽고 이 생각은 별로라고 폰으로 바로
[06:36] 말할 수 있습니다. 받아쓰기로 음성
[06:38] 입력도 됩니다.
[06:40] 폰에서 새 탭을 열면 맥에도 탭이
[06:42] 생기고 거기서 클라우드를 띄울 수
[06:44] 있습니다.
[07:12] 요즘 도구들은 로컬이냐 클라우드냐를
[07:14] 고르는 스위치를 따로 둡니다.
[07:16] 그는 스위치를 두는 순간 이미
[07:17] 틀렸다고 말합니다.
[07:19] 일하는 곳은 하나여야 하고 그 일이
[07:21] 어디서 돌아가는지는 보이지 않아야
[07:23] 한다는 거죠.
[07:24] 아직 되지는 않지만 그가 그리는 다음
[07:26] 장면은 이렇습니다. [음악] 새 탭을
[07:28] 열면 화면이 갈라지며 윈도우 머신이
[07:31] 순식간에 뜹니다. 원격인 줄도 모르게
[07:33] 노트북을 닫아도 일은 계속 돌고
[07:35] 기차에서 폰을 열어 확인합니다.
[07:38] 그러니 렉스가 노리는 건 터미널만이
[07:39] 아닙니다. [음악] 일하는
[07:40] 장소입니다.
[08:15] >> 맨 아래에 립코스티라는 부품이 있고
[08:17] 그 위에 고스티도, 렉스도 다른
[08:20] 도구들도 올라갑니다.
[08:21] 고스티는 기분 좋은 순수한 터미널로
[08:23] 남고 렉스는 그 부품 위에서 더 큰
[08:26] 것을 노립니다.
[08:27] 더 큰 것이 뭔지 그는 요리사 친구
[08:29] 이야기로 설명합니다. [음악] 여러
[08:31] 가정을 돌며 요리하는 개인
[08:33] 셰프입니다.
[08:34] 셰프는 터미널 탭을 쓸 일이 없죠.
[08:36] 대신 손님마다 세션이 하나씩 있고
[08:39] 지난번에 만든 메뉴가 들어 있습니다.
[08:41] 다음 주엔 뭘 만들지 묻는 에이전트
[08:43] 탭도 있고요.
[09:30] 처음 질문으로 돌아가 보죠.
[09:32] 고스티가 있는데 왜 또 새
[09:33] 터미널일까요?
[09:35] 첫째, 터미널이 사람과 AI가 함께
[09:38] 일하는 곳이 됐습니다. 둘째, 그곳은
[09:40] 꺼져도 어디서 열어도 그대로여야
[09:42] 합니다. 그건 순수한 터미널인
[09:44] 고스티가 감당할 일이 아니었고요.
[09:46] 셋째, 만드는 방식은 고스티 때와
[09:49] 같습니다.
[09:50] 일은 AI에게 맡겨도 코드는 직접
[09:52] 읽고 사람에게 [음악] 하는 말은
[09:53] 직접 씁니다.
[09:55] 그가 마지막에 남긴 말도 그래서 기능
[09:57] 얘기가 아닙니다. 기능을 많이 내
[09:59] 놓는 것보다 맞는 모양을 내 놓는 게
[10:01] 먼저라는 겁니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 무캡션 열 곳(약 4분 45초 — 영상의 47%))

[00:00] Ghostty, the terminal developers love
[00:02] most.
[00:03] The person who created it is building a
[00:04] new terminal again.
[00:06] The terminal window open on your Mac
[00:08] shrinks to iPhone size, and scrolling on
[00:10] your phone moves the Mac screen too.
[00:20] With Ghostty already out there, why
[00:21] another terminal?
[00:22] The answer lies in his day-to-day work
[00:24] with AI.
[00:25] If you look at his day, you can see how
[00:27] your terminal might change in the future
[00:28] .
[00:30] When you ask developers why they use
[00:31] Ghostty, the answer is always the same.
[00:33] I don't know. It just feels the best.
[00:36] Mitchell Hashimoto, co-founder of
[00:38] HashiCorp who created Terraform, calls
[00:40] this taste.
[00:57] The first thing he did to make Ghostty
[00:59] feel good was very small.
[01:01] He matched the color of the window's top
[01:02] title bar to the terminal's background
[01:04] color.
[01:05] If you open the default Mac terminal,
[01:07] the two colors don't match.
[01:08] He admits that if you asked 100 people,
[01:11] 58 would say they don't care about that
[01:13] .
[01:14] But if you put them side by side and
[01:15] make them choose, everyone picks the one
[01:17] that matches.
[01:19] He started Ghostty two years before
[01:20] Claude Code was released.
[01:22] He saw that no matter the company, every
[01:24] developer has exactly three programs
[01:26] installed.
[01:27] A web browser, a code editor, and a
[01:29] terminal.
[01:57] Everything he made at HashiCorp was
[01:59] command-line based; he lived in the
[02:00] terminal his whole life.
[02:02] So he asked himself.
[02:04] Couldn't I make this a place where I
[02:05] want to stay?
[02:07] But unexpectedly, AI tools started
[02:09] flocking to the terminal.
[02:11] The reason lies in the way terminals
[02:13] were born.
[02:14] Terminal programs were built from the
[02:15] start to be connected to each other.
[02:17] Like passing the output of one program
[02:19] to the next via a pipe.
[02:21] The web is the opposite. Each site is
[02:23] locked in a box, and you need
[02:24] permissions and keys to talk between
[02:26] them.
[02:27] He says jokingly. The terminal is a
[02:29] remote code execution service. Since it
[02:31] can run anything and send data anywhere
[02:34] , there is no better place for an AI.
[03:27] >> Hmm.
[03:30] >> He opens up a problem he left for Claude
[03:32] Code last night. It's not a launch
[03:34] product or a formal proposal.
[03:36] It was a data-heavy problem, so he asked
[03:37] it to draw a diagram and read it on his
[03:39] phone in the morning.
[03:40] He keeps his frequently used prompts in
[03:42] Apple Notes.
[03:43] He refines the plan with an expensive
[03:45] model and hands the implementation to
[03:46] another agent.
[03:47] The sentence he uses then is this.
[03:52] >> Hmm.
[03:55] Yes.
[04:08] >> The hand-off document is divided into
[04:09] phases, and phases are broken down into
[04:11] tasks.
[04:12] One task is the size of one PR.
[04:14] Just enough to review and ship
[04:15] immediately.
[04:17] Then he copies the document address,
[04:19] pastes it to the agent, and just says
[04:21] this. Do PE1 T1.
[04:23] It means do task 1 of phase 1.
[04:26] He also decides himself which model to
[04:28] assign to the task. In his own words, "
[04:30] I am the router."
[04:32] For deep thinking and planning, I use
[04:34] Fable or Astra; for labor-intensive
[04:36] implementation and simple questions,
[04:37] Opus or Sol.
[04:39] I use Fable much more for research that
[04:41] runs overnight.
[04:43] He also shows me on screen what he
[04:44] worked on today.
[04:45] It’s a document where AI categorized
[04:47] over 1,200 items closed in the Ghost 1.4
[04:49] milestone, sorting them into changelog
[04:51] sections, and identifying what to remove
[04:54] or merge.
[05:59] The person who works this way is
[06:00] currently building Superlogical’s new
[06:02] terminal, Rex.
[06:22] >> This is Rex.
[06:25] In Rex Studio, if you turn Rex off
[06:26] completely and turn it back on, it
[06:27] returns exactly to where you left off.
[06:29] And that same screen continues on your
[06:31] phone.
[06:32] While out with my child, I can read a
[06:33] document received overnight and
[06:35] immediately say into my phone that this
[06:36] idea isn't great. Voice input via
[06:38] dictation also works.
[06:40] If I open a new tab on my phone, a tab
[06:42] appears on my Mac, and I can launch the
[06:43] cloud from there.
[07:12] Modern tools provide a separate switch
[07:14] to choose between local or cloud.
[07:16] He says that the moment you include a
[07:17] switch, you’ve already missed the point
[07:18] .
[07:19] The workspace should be unified, and it
[07:21] shouldn't matter where the work is
[07:23] running.
[07:24] It’s not possible yet, but this is the
[07:26] next scene he envisions.
[07:28] When you open a new tab, the screen
[07:30] splits and a Windows machine pops up
[07:31] instantly. You don't even know it's
[07:33] remote; even if you close your laptop,
[07:34] the work keeps running, and you check it
[07:36] on your phone while on the train.
[07:37] So, what Rex is aiming for isn't just a
[07:39] terminal. It’s a place to work.
[08:15] >> At the very bottom, there’s a component
[08:17] called Libcosty, and on top of it,
[08:19] Ghostty, Rex, and other tools are built
[08:20] .
[08:22] Ghostty remains a pleasant, pure
[08:23] terminal, while Rex aims for something
[08:25] bigger on top of those components.
[08:27] He explains what that "something bigger
[08:29] " is through a story about a chef friend
[08:30] .
[08:31] He is a personal chef who cooks for
[08:32] various households.
[08:34] A chef has no reason to use terminal
[08:35] tabs.
[08:36] Instead, there is one session for each
[08:38] client containing the menu made last
[08:40] time.
[08:41] There’s also an agent tab that asks what
[08:43] to make next week.
[09:30] Let’s go back to the first question.
[09:32] With Ghostty already here, why another
[09:34] new terminal?
[09:35] First, the terminal has become a place
[09:37] where humans and AI work together.
[09:39] Second, that space must remain the same
[09:41] whether it’s turned off or opened from
[09:42] anywhere. That was not a task Ghostty,
[09:44] as a pure terminal, could handle.
[09:46] Third, the way it’s built is the same as
[09:48] it was for Ghostty.
[09:50] Even if you delegate work to AI, you
[09:51] still read the code yourself and write
[09:53] what you say to people yourself.
[09:55] That’s why his final words weren’t about
[09:57] features.
[09:58] He means that delivering the right form
[10:00] comes before delivering many features.
