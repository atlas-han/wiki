---
title: "클로드 코드 모범 사례를 다시 생각하다 | Lydia Hallie"
type: video
source: https://www.youtube.com/watch?v=1ibDn2uqAog
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:51
published: 2026-12-19
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:51, 공식 챕터 10, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Lydia Hallie(Anthropic)의 글 Rethinking Claude Code best practices(claude.dev 블로그 — 설명란)를 로그인 예제 하나로 따라간다 — 같은 지시에 전부 로그아웃 · 완료 조건을 테스트로 먼저 · verify 스킬 · CLAUDE.md에서 덜어낼 것 · 승인 창 14% vs auto mode 89%와 분모 · 저장된 허용 규칙 · 금지 규칙과 샌드박스 · 클라우드에 따라가는 것과 남는 것 · Stop 훅 exit 2와 세 번 시도 · CODEOWNERS와 별도 세션 리뷰 · 50번 넘게 오간 PR. 원음 발췌는 없다(블로그 글 해설) — 무캡션 구간 0."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=1ibDn2uqAog
**Channel**: Tech Bridge · **Duration**: 9:51 · **Published**: 2026-12-19

> **게시일.** info.json `upload_date` **`20261219`**, `timestamp` 1797638408(= 2026-12-19 00:00:08 UTC = **2026-12-19 09:00 KST**), `availability`=`public`. ⚠️ **2026-12-22 회차에서 받았다 — 게시 사흘 뒤다.** 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 2초 만에 끝나(exit=1) 3주치 업로드가 밀렸고, 이 회차가 그 밀린 42편을 한꺼번에 넣었다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*You ask Claude to fix the login feature, and suddenly everyone logged in gets kicked out.*) 화자를 3인칭(*Lydia points out …*)으로 부른다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, 42편을 순차로 받음).
> ⭐ **원음 발췌가 없는 편이다** — 바탕이 발표가 아니라 블로그 글이라 Lydia Hallie의 목소리 자리가 없다. `gaps.py` 4.5초 기준 무캡션 구간이 네 트랙 모두 0이다.
> ⚠️ **같은 주제의 앞선 해설과 바탕이 다르다.** 2026-11-12 업로드 [[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]](`7Yj-f3izMbE`)는 같은 제목의 **AI Engineer Code Summit 발표**(`vlfCjWuv4es`)를 따라갔고, 이 편은 설명란이 링크한 **claude.dev 블로그 글** 을 따라간다. 두 편의 수치(1,053명 · 14% · 89%)와 예제(인증 API 교체 · 로그아웃)가 겹친다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *엔트로픽* → Anthropic, *리디아 할리* → Lydia Hallie(설명란), *클로드 앤디* → CLAUDE.md(설명란 · tags, 더빙은 *.claudeprompt*), *베리파이(verify)* — ASR 그대로, *닥터 프롬프트 오딧* → 판독 미정(더빙 *Doctor Prompt Audit* — 명령 이름으로 보이나 원문과 대조하지 않았다), *키가든* → 키가 든, *묶기도 전에* → 묻기도 전에(더빙 *before even consulting*), *되게 빼도* → 대개 빼도, *한 곳으로 보입니다* → 한 곳으로 모입니다(더빙 *appears in one place*), *넘길 말해도* → 넘길 말에도, *집습니다* → 짚습니다(더빙 *points out*), *깃 푸시* → git push, *NPM 테스트* → `npm test`, *코드 오너스 파일* → CODEOWNERS, *스톱 훅* → Stop 훅.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *어떤 일은 자동 모드가 한 가 한 판단해도 곤란합니다*(03:57~04:01) — 더빙 *even if auto mode makes a judgment*. ② *맨 처음에 만들어둔 테스트, 어떻게 알 수 있을까요?*(06:03~06:06) — *통과했는지* 쯤이 빠진 것으로 보인다(더빙 *How can we check the test created at the very beginning?*). ③ *가령 바꾸기 전에 로그인을 둡니다*(01:12~01:14) — *해 둡니다* 로 보인다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원문(claude.dev/blog/rethinking-claude-code-best-practices)을 열지 않았다. 수치(1,053명 · 14% · 89% · 숫자 1/2 · 세 번 · 50번)와 기능 이름은 내레이션이 옮긴 대로이고 원문 · 문서와 대조하지 않았다.

## 설명란

로그인 시스템을 바꿔 달라고 했더니 이미 로그인한 사람들까지 전부 로그아웃된다면, 클로드는 일을 제대로 끝낸 걸까요?

앤트로픽 엔지니어 리디아 할리의 공식 가이드를 바탕으로, 클로드 코드에 긴 작업을 맡기기 전에 어디까지 허용하고 어떤 결과를 확인해야 하는지 살펴봅니다. CLAUDE.md에서 덜어낼 지침부터 자동 승인, 샌드박스, 테스트 실패를 다시 알려 주는 Stop 훅과 코드 리뷰까지 다룹니다.

00:00 같은 지시를 했는데 전부 로그아웃됐다면
00:26 기존 사용자도 로그인 상태를 유지할까
01:43 CLAUDE.md에 남길 지침
02:47 승인 창을 매번 읽을 수 있을까
03:58 금지 규칙과 샌드박스의 차이
05:12 클라우드에 따라가는 것과 남는 것
05:59 테스트 실패를 클로드에 돌려주는 Stop 훅
07:16 테스트를 바꿔 버리면 누가 잡을까
08:30 여러 작업을 한꺼번에 맡기는 법
09:23 마무리

원문 · Lydia Hallie, Rethinking Claude Code best practices
https://claude.dev/blog/rethinking-claude-code-best-practices/

#클로드코드 #ClaudeCode #앤트로픽 #AI코딩

> info.json `tags`: AI 코딩 · Anthropic · CLAUDE.md · Claude Code · Lydia Hallie · Tech Bridge · 샌드박스 · 앤트로픽 · 코드 리뷰 · 클로드 코드

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 블로그 글 해설이라 원음 발췌 자리가 없고 무캡션 구간 0)

[00:00] 클로드한테 로그인 기능을 고쳐달라더니
[00:02] 쓰고 있던 사람들이 전부
[00:04] 로그아웃됩니다. 엔트로픽 엔지니어
[00:06] 리디아 할리가 공식 가이드에서 든
[00:08] 예시인데요. 똑같이 시켜도 어떤 때는
[00:10] 이런 일이 생긴다는 겁니다.
[00:12] 그렇다고 클로드가 일하는 내내 옆에
[00:14] 앉아서 지켜볼 수도 없잖아요. 내가
[00:16] 자리를 비운 사이에 누가 이런 실수를
[00:18] 잡아줄까요? 클로드 코드 팀이 요즘은
[00:21] 프롬프트보다 작업 환경을 어떻게
[00:23] 꾸릴지에 더 신경을 쓰는 이유가 여기
[00:25] 있습니다.
[00:26] 우선 로그인 화면을 열고 아이디와
[00:28] 비밀번호를 넣어봅니다. [음악] 내
[00:30] 계정이 잘 열립니다. 이 정도면 다
[00:32] 고친 걸까요? 정작 문제가 생긴
[00:35] 사람은 로그인 버튼을 누를 일이
[00:37] 없었습니다. 이미 로그인을 해 둔
[00:39] 채로 서비스를 쓰고 있었거든요.
[00:40] [음악]
[00:41] 리디아의 예시에서 클로드가 맡은 일은
[00:43] 사용자 신원을 확인하는 창구를 새
[00:45] 걸로 바꾸는 겁니다. 이 창구가 인증
[00:48] API예요.
[00:49] 같은 부탁을 해도 클로드가 예전
[00:51] 창구를 그대로 남겨둘 수 있고요.
[00:53] 새로 로그인하는 사람만 새 창구로
[00:55] 보낼 수도 있습니다. 아예 모든
[00:57] 사람을 새 창구로 보내버리면
[00:59] 어떨까요? 깔끔하게 바뀌긴 했는데
[01:01] 다들 비밀번호를 다시 쳐야 할지도
[01:03] 모릅니다. 그래서 리디아는 클로드가
[01:06] 코드를 고치기 전에 어떤 결과가
[01:08] 나와야 일이 끝나는지부터 테스트로
[01:10] 써보라고 합니다.
[01:12] 가령 바꾸기 전에 로그인을 [음악]
[01:14] 둡니다. 창구를 교체합니다. 그
[01:15] 상태에서 내 계정 페이지를 다시
[01:17] 열어도 내 이름이 떠야 합니다. 작은
[01:20] 부품마다 따로 시험해서 전부 통과해도
[01:22] [음악] 한데 모아놓으면 동작이
[01:24] 어긋날 수 있습니다. 그래서 앱도
[01:26] 직접 켜보게 합니다. 사용자가 어디를
[01:28] 누르고 뭘 확인하는지 순서대로
[01:30] 적어두는 거예요.
[01:31] 베리파이(verify)라는
[01:33] 이름으로 스킬에 담아둡니다.
[01:35] 클로드 코드가 변경 사항을 기록하기
[01:38] 전에 이 절차를 따라보라고
[01:39] 일러줍니다. 매번 내가 옆에서
[01:41] 일러주던 일을 하나 더는 셈이죠.
[01:43] 그럼 지켜야 할 건 죄다 한 파일에
[01:45] 모아서 클로드가 일을 시작할 때마다
[01:48] 읽게 하면 어떨까요?
[01:50] 이미 그렇게 쓰는 분들 계실 겁니다.
[01:52] 프로젝트에 두는 지침 파일, 클로드
[01:54] 앤디가 그런 용도죠. 예전엔 클로드가
[01:56] 자꾸 멈춰서 계속하라고 등을
[01:58] 떠밀어줘야 했습니다. 로그인 코드를
[02:01] 자꾸 새로 짜서 이런 지침을 적었다고
[02:03] 해 보죠. 중요. 인증 작업은 반드시
[02:06] 이 도우미 함수를 쓸 것. 그런데
[02:08] 요즘 모델은 주변 코드를 보면 어디서
[02:10] 그 함수를 쓸지 제법 잘 알아냅니다.
[02:13] 거기에 반드시 쓰라고 강조하면
[02:15] 어떨까요? 원래는 그 함수를 쓸
[02:17] 생각도 없던 곳에까지 가져다 쓸 수
[02:19] 있습니다. 클로드가 말을 너무 잘
[02:21] 들어서 생기는 문제죠. 리디아는 이
[02:23] 파일에서 프로젝트가 무슨 기술을
[02:25] 쓰는지, 어떤 폴더부터 살펴봐야
[02:27] 하는지 같은 설명은 되게 빼도 된다고
[02:29] 합니다.
[02:30] 대신 예전 코드를 아직 쓰는 서비스가
[02:33] 따로 있는데 여기선 그 연결이 안
[02:35] 보인다. 이런 사정은 적어둡니다.
[02:37] 테스트 명령도 정확히 써두고요. 뭘
[02:39] 지울지 애매하면 닥터 프롬프트 오딧을
[02:42] 실행해 봅니다. 지금 쓰는 모델을
[02:44] 기준으로 지침 파일과 스키마를
[02:46] 훑어줍니다. 지침을 정리하고 나니
[02:48] 이번엔 클로드가 물어봅니다. 이
[02:50] 명령을 실행해도 될까요? 하루 종일
[02:52] 뜨는 승인 창을 얼마나 꼼꼼히
[02:54] 읽으세요?
[02:55] 엔트로픽이 유료로 모집한 참가자
[02:58] 1,053명에게 실험 환경에서 일을
[03:00] 맡겼습니다. 도중에 승인 창 하나를
[03:02] 몰래 바꿔놨어요. 딱 봐도 위험한
[03:04] 명령을 하나 끼워 넣은 겁니다.
[03:06] 이걸 알아챈 사람이 얼마나 됐을까요?
[03:09] 대략 14%였습니다. 클로드 코드의
[03:11] 자동 모드에도 같은 명령들을
[03:13] 줘봤습니다. 이번엔 89%를
[03:15] 막았습니다.
[03:16] 여기서 분모를 잘 봐야 합니다.
[03:18] 연구진이 일부러 섞어둔 위험한 명령
[03:20] 중에 얼마나 걸러냈느냐는 얘기예요.
[03:22] 평소 작업에 그런 명령이 얼마나 자주
[03:24] 뜨는지는 모릅니다. [음악] 자동
[03:26] 모드에선 코드를 짜는 클로드 말고
[03:29] 모델이 하나 더 있습니다. 명령을
[03:30] 보고 이 상황에서 허용할 만한지
[03:32] 판단하는 역할입니다. [음악]
[03:34] 가령 프로젝트에 이미 목록이 있는
[03:36] 도구를 설치하거나 테스트를 돌리는 건
[03:38] 보통 통과합니다. 부탁하지도 않은
[03:41] 강제 푸시는 막고요. 그런데 이
[03:42] 모델이 명령을 볼 기회조차 없는
[03:44] 경우가 있습니다. 혹시 예전에
[03:46] 허용하고 다시 묻지 말라는 버튼을
[03:48] 누른 적 있으신가요? [음악] 그때
[03:51] 저장한 규칙이 남아 있을 수 있어요.
[03:53] 예를 들어 깃 푸시 뒤에 뭐가 붙든
[03:55] 허용해 뒀다면 강제로 덮어 쓰는
[03:57] 옵션까지 통과합니다. 어떤 일은 자동
[03:59] 모드가 한 가 한 판단해도
[04:01] 곤란합니다. 리디아는 이렇게
[04:03] 물어보라고 합니다. [음악] 한 번
[04:05] 잘못되면 되돌릴 수 있나? 비밀
[04:06] 키가든 파일을 못 읽게 금지 규칙을
[04:08] 걸어봅니다. 이 규칙에 걸리면 자동
[04:11] 모드에 묶기도 전에 클로드 코드가
[04:13] 막습니다.
[04:14] 여기까지 괜찮아 보이죠? 그런데
[04:16] 클로드가 테스트를 돌리겠다고 합니다.
[04:19] 화면에 뜨는 명령은 NPM 테스트.
[04:21] 실행해도 될까요? 로그인이 잘 되는지
[04:24] 확인하려면 돌려야죠. 명령 어디에도
[04:26] 비밀 키가든 파일을 열겠다는 얘기는
[04:29] 없습니다. 그런데 테스트를 시작하면
[04:31] 남이 만든 프로그램도 같이
[04:33] 돌아갑니다. 만약 그 중 하나가 실행
[04:35] 도중에 그 파일을 열려고 하면
[04:37] 어떨까요?
[04:38] 입구에서 명령만 살펴봐서는 알아내기
[04:41] 어렵습니다. 그래서 명령이 실행된 뒤
[04:43] 돌아다닐 수 있는 구역도 정해둡니다.
[04:45] 이게 샌드박스예요. 읽을 수 있는
[04:47] 파일, 쓸 수 있는 폴더, 접속할 수
[04:49] 있는 서버를 정해둡니다. 운영체제가
[04:51] 뒤따라 실행된 프로그램에도 이 제한을
[04:54] 적용합니다. 아까 그 파일을 못 읽게
[04:56] 설정했다면 테스트는 시작해도 중간에
[04:58] 그 파일을 열려는 순간 막힙니다.
[05:00] 다만 기본 설정으론 읽을 수 있는
[05:02] 곳이 꽤 많습니다. 리디아도 악의적인
[05:05] 코드까지 완전히 가둘 수 있다고 믿진
[05:07] 말라고 합니다. 게다가 클로드가 직접
[05:09] 쓰는 파일 도구는 이 울타리 밖에서
[05:11] 돌아갑니다. 오래 걸리는 일이라면
[05:13] 아예 비밀 파일이 없는 컴퓨터를
[05:15] 빌려주면 어떨까요? 클라우드에서 새로
[05:18] 작업을 시작하는 방식입니다. 내
[05:20] 노트북을 통째로 옮기는 게 아닙니다.
[05:22] 그쪽 컴퓨터가 깃허브에서 프로젝트를
[05:24] 새로 받아옵니다. 여기서 두 가지
[05:26] 차이가 생깁니다.
[05:27] 내 컴퓨터에만 둔 비밀 키 파일은
[05:29] 따라가지 않습니다. 물론 예전에 그
[05:31] 파일을 코드와 함께 올린 적이
[05:33] 없어야겠죠. 반대로 방금 내가
[05:35] 고쳐놓은 설정도 아직 내 컴퓨터에만
[05:37] 있다면 따라가지 않습니다.
[05:39] 작업 중인 브랜치부터 깃허브에
[05:41] 올려두라는 이유예요. 외부 서비스에
[05:43] 접속하느라 키가 꼭 필요할 때도
[05:45] 있습니다. 이럴 땐 요청이 컴퓨터를
[05:47] 빠져나갈 때 키를 붙여주면 클로드가
[05:49] 키 값을 몰라도 됩니다.
[05:50] 이제 내 노트북은 닫아도 됩니다.
[05:53] 다만 빌린 컴퓨터를 나중에 없애더라도
[05:55] 그동안 밖으로 보낸 메시지나 올려둔
[05:57] 코드는 남겠죠? 자, 이제 클로드가
[06:01] 혼자서 로그인 코드를 고쳤습니다.
[06:03] 맨 처음에 만들어둔 테스트,
[06:06] 어떻게 알 수 있을까요? 쉬운 방법은
[06:08] 테스트 결과를 그대로 보여달라고 하는
[06:10] 겁니다. 목표를 등록해두고 매번 답이
[06:13] 끝날 때마다 다른 모델이 달성 여부를
[06:15] 볼 수도 있고요.
[06:17] 꼭 실행해야 하는 검사라면 클로드가
[06:19] 이를 끝내려는 순간에 맞춰서 검사
[06:22] 프로그램이 자동으로 돌게 할 수
[06:24] 있습니다. 이게 스톱 훅입니다.
[06:25] 프로그램은 끝날 때 숫자로 결과를
[06:28] 알립니다. 테스트에 실패하면 흔히
[06:30] 숫자 1로 끝납니다. 이 값을 그대로
[06:32] 넘기면 어떻게 될까요? 클로드 코드는
[06:35] 검사 장치 자체에 문제가 생겼다고
[06:37] 보고 그냥 작업을 끝낼 수 있습니다.
[06:39] [음악] 정작 고쳐야 할 로그인
[06:41] 문제는 남았는데 말이죠. 그래서 이
[06:43] 예제에선 실패했을 때 훅이 돌려주는
[06:45] 값을 숫자 2로 바꿉니다. 어디서
[06:47] 실패했는지도 오류 메시지가 나가는
[06:49] 통로로 보내줍니다.
[06:51] 그러면 클로드가 그 내용을 읽고 다시
[06:53] 고치러 갑니다. 아까처럼 기존
[06:56] 사용자가 로그아웃됐다고 뜨면 그
[06:57] 원인을 찾아볼 수 있겠죠. 그런데
[07:00] 아무리 고쳐도 통과할 수 없는
[07:02] 검사라면 밤새 붙들고 있을 겁니다.
[07:04] 리디아 팀은 세 번 시도하면 그만두게
[07:06] 해둔다고 합니다. [음악] 그럼
[07:08] 작업이 끝났다는 표시만 보고는
[07:10] 통과했는지 세 번 다 실패했는지
[07:12] 모르겠죠? 그래서 코드를 합치기
[07:14] 직전에 다시 확인합니다.
[07:16] 여러 곳에서 각자 고친 코드는 한
[07:18] 곳으로 보입니다. 이 부분을 이렇게
[07:20] 바꿨으니 합쳐달라는 요청을 올리죠.
[07:22] 이걸 PR이라고 합니다. PR이
[07:25] 올라올 때마다 똑같은 검사를 돌리는
[07:27] 게 CI입니다.
[07:28] 누가 어느 컴퓨터에서 일했든 마지막엔
[07:31] 같은 시험을 치르는 거예요. 그런데
[07:33] 시험 보는 사람이 시험 문제까지 고칠
[07:35] 수 있다면 어떨까요? 클로드는 기능을
[07:38] 고치다가 테스트 파일도 바꿀 수
[07:39] 있습니다.
[07:40] 예를 들어 로그인 상태를 유지하는지
[07:42] 검사하는 줄을 지워버리면 사람들이
[07:44] 전부 로그아웃돼도 그 테스트에선 빨간
[07:46] 불이 안 들어옵니다. 그래서 테스트
[07:47] 파일을 바꿀 때는 담당자가 꼭 보게
[07:50] 합니다. 코드 오너스 파일에 담당자를
[07:52] 적고 그 사람 승인이 있어야 합칠 수
[07:54] 있게 설정합니다. 검사 항목에 없는
[07:56] 문제는 누가 찾을까요? 리디아 팀에선
[07:59] 모든 PR을 클로드가 먼저 읽습니다.
[08:01] 단 코드를 짠 대화 창과는 따로
[08:03] 열죠. 거기서 버그를 찾으면 다른
[08:06] 에이전트들이 정말 문제가 맞는지 다시
[08:08] 봅니다. 이때 사소한 흠까지 일일이
[08:10] 지적하면 의외의 일이 생깁니다.
[08:12] 사람이라면 그냥 넘길 말해도 클로드는
[08:15] 코드를 고칩니다. 고쳤으니 또
[08:17] 검토하고 또 고칩니다.
[08:19] 실제로 하룻밤에 50번 넘게 오간
[08:20] PR도 있었답니다. 그래서 다시 볼
[08:23] 땐 달라진 부분에 집중하고 몇 번까지
[08:25] 주고받을지도 정해둡니다. 위험한
[08:27] 변경을 누가 승인할지도 미리
[08:29] 정해두고요.
[08:30] 클로드 코드 프로젝트에선 대화창
[08:32] 하나에 할 일을 쭉 얘기하면 클로드가
[08:34] 일을 나눠서 작업마다 별도 공간을
[08:36] 마련합니다. 한 가지 주의할 게
[08:38] 있어요. 이 기능으로 띄운 클라우드
[08:40] 작업은 저장소 안에 둔 클로드 설정
[08:42] 파일을 읽지 않는다고 리디아가
[08:44] 집습니다.
[08:45] 프로젝트 지침은 전달되지만 거기에
[08:47] 테스트를 꼭 돌리라고 써둬도 결국
[08:49] 말로만 부탁입니다. 그래서 PR마다
[08:52] 같은 검사를 거는 게 중요합니다.
[08:54] 처음 로그인 얘기로 돌아가 볼게요.
[08:56] 새 인증 창으로 옮겨 줘. 이
[08:58] 한마디만 들으면 기존 사용자를 다시
[09:00] 로그인시켜도 될지 알기 어렵습니다.
[09:02] 그건 내가 정해야죠. 지금 쓰고 있는
[09:04] 사람은 계속 쓸 수 있어야 한다.
[09:06] 그걸 시험할 방법을 먼저 보고
[09:08] 실패하면 합칠 수 없게 해 둡니다.
[09:11] 리디아는 일단 큰 일을 맡겨보라고
[09:12] 권합니다. 그러고는 어디서 클로드가
[09:14] 멈춰 나를 다시 부르는지 살펴보라는
[09:16] 거예요. 다음에도 여기서 내가 직접
[09:18] 확인해야 할까? 로그인 상태를
[09:20] 확인했듯이 이것도 미리 검사해 두면
[09:22] 어떨까?
[09:23] 로그인 상태가 유지되는지 확인하는
[09:25] 테스트를 만들어두면 다음에 코드를
[09:27] 고칠 때도 같은 실수를 잡아낼
[09:28] [음악] 수죠. 엔트로픽이 이번
[09:29] 가이드에서 프롬프트보다 작업 환경에
[09:31] 더 신경을 쓰는 이유도 여기에
[09:33] 있습니다.
[09:34] 클로드가 어디까지 손댈 수 있는지
[09:36] 일을 끝내려면 어떤 검사를 통과해야
[09:38] 하는지 미리 설정해 두자는 겁니다.
[09:40] 오늘 영상이 도움이 되셨다면 구독과
[09:42] 좋아요 부탁드립니다. 다음엔 더 좋은
[09:44] 영상으로 찾아뵙겠습니다. 끝까지
[09:46] 시청해 주셔서 감사합니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용)

[00:00] You ask Claude to fix the login feature
[00:02] , and suddenly everyone logged in gets
[00:04] kicked out. This is an example given by
[00:06] Anthropic engineer Lydia Hallie in their
[00:08] official guide. The point is that even
[00:10] with the same instructions, this kind of
[00:11] thing can happen.
[00:13] But you can't just sit next to Claude
[00:14] and watch it work the whole time.
[00:16] Who will catch these mistakes while I'm
[00:18] away from my desk?
[00:20] This is why the Claude Code team is
[00:22] focusing more on setting up the work
[00:23] environment than on prompts these days.
[00:26] First, you open the login screen and
[00:28] enter your ID and password. My account
[00:30] opens up just fine. Is that all there is
[00:33] to fixing it? The people who actually
[00:35] ran into problems didn't have to click
[00:36] the login button.
[00:38] They were already logged in and using
[00:40] the service. In Lydia's example,
[00:42] Claude's task was to replace the gateway
[00:45] that verifies user identity. That
[00:47] gateway is the authentication API.
[00:49] Even with the same request, Claude might
[00:51] leave the old gateway as it is. Or it
[00:53] could send only new users to the new
[00:56] gateway. What if we send everyone to the
[00:58] new gateway entirely?
[01:00] It might be a clean transition, but
[01:02] everyone might have to re-enter their
[01:03] passwords.
[01:04] That's why Lydia suggests having Claude
[01:07] write a test for the desired outcome
[01:09] before fixing the code.
[01:12] For example, log in before making any
[01:14] changes. Then, replace the gateway. Even
[01:16] after that, my name should still appear
[01:18] when I reopen my account page. Even if
[01:20] every small part passes its own test,
[01:22] things can go wrong when they are put
[01:24] together.
[01:26] So, you make it launch the app itself as
[01:27] well. You write down exactly where the
[01:29] user clicks and what they check in
[01:31] sequence. You save it in a skill named "
[01:34] verify."
[01:36] You instruct Claude Code to follow this
[01:38] procedure before committing any changes
[01:40] .
[01:40] It’s like taking one more task off your
[01:42] plate that you used to have to oversee.
[01:44] Then, what if we gather all the rules to
[01:46] follow into one file and have Claude
[01:47] read it every time it starts a task?
[01:50] Some of you might already be doing that
[01:52] . The instruction files you keep in a
[01:53] project, like .claudeprompt, serve that
[01:55] purpose. In the past, Claude kept
[01:57] stopping, so I had to nudge it to keep
[01:59] going. Let's say I wrote an instruction
[02:02] because it kept rewriting the login code
[02:04] . Important. Always use this helper
[02:06] function for authentication tasks. But
[02:08] these days, models are pretty good at
[02:09] figuring out where to use that function
[02:11] just by looking at the surrounding code
[02:13] .
[02:13] What if you emphasize that it must be
[02:15] used there?
[02:16] It might end up using it in places where
[02:18] it wasn't even meant to be used.
[02:20] It's a problem that arises because
[02:21] Claude listens too well. Lydia suggests
[02:23] that you can remove details from this
[02:25] file, such as what technologies the
[02:27] project uses or which folders to look at
[02:29] first.
[02:31] Instead, note that there's a separate
[02:32] service still using older code, as that
[02:34] connection isn't visible here. Make sure
[02:36] to document such circumstances. Also,
[02:38] write down the test commands accurately
[02:39] . If you're unsure what to delete, try
[02:41] running Doctor Prompt Audit. It scans
[02:44] your instruction files and schema based
[02:45] on the model you're currently using.
[02:47] Once the instructions are organized,
[02:49] it's Claude's turn to ask. "May I
[02:50] execute this command?" How carefully do
[02:52] you read the approval windows that pop
[02:54] up all day?
[02:56] Anthropic assigned tasks in an
[02:57] experimental environment to 1,053 paid
[03:00] participants. Midway through, they
[03:01] secretly swapped one of the approval
[03:03] windows. They inserted a command that
[03:04] was clearly dangerous.
[03:06] How many people noticed this? It was
[03:09] approximately 14%. They tried the same
[03:11] commands on Claude Code's auto mode.
[03:14] This time, it blocked 89%. You have to
[03:17] look closely at the denominator here. It
[03:18] refers to how many of the dangerous
[03:20] commands the researchers intentionally
[03:21] mixed in were filtered out. We don't
[03:23] know how often such commands appear
[03:24] during regular work.
[03:26] In auto mode, there is another model
[03:28] besides the Claude that writes the code
[03:30] . Its role is to look at the command and
[03:32] judge if it’s acceptable in that
[03:33] situation. For instance, it usually
[03:35] approves installing tools already on the
[03:37] project list or running tests.
[03:40] It blocks forced pushes that weren't
[03:41] requested. However, there are cases
[03:43] where this model doesn't even get a
[03:44] chance to see the command. Have you ever
[03:46] clicked "Always allow" or "Don't ask
[03:48] again" in the past?
[03:50] The rule saved back then might still be
[03:52] active. For example, if you allowed git
[03:54] push regardless of the arguments, it
[03:56] will even pass options that force an
[03:57] overwrite. Some tasks are problematic
[04:00] even if auto mode makes a judgment.
[04:02] Lydia suggests asking this question: "
[04:04] If something goes wrong, can I undo it?
[04:06] " Set a prohibition rule to prevent
[04:08] reading files that contain secret keys.
[04:09] If a command triggers this rule, Claude
[04:11] Code blocks it before even consulting
[04:13] auto mode.
[04:14] Everything looks fine so far, right? But
[04:16] then, Claude says it wants to run a test
[04:19] . The command on the screen is "npm test
[04:21] ." Should I let it run? You have to run
[04:23] it to check if the login works properly
[04:25] .
[04:26] Nowhere in the command does it mention
[04:27] opening a file containing secret keys.
[04:30] But when the test starts, programs
[04:32] created by others also run. What if one
[04:34] of them tries to open that file during
[04:37] execution?
[04:38] It’s hard to detect just by checking the
[04:40] command at the entrance. That is why we
[04:42] also define the areas it can roam after
[04:44] the command is executed. This is a
[04:46] sandbox. You define the files it can
[04:47] read, the folders it can write to, and
[04:49] the servers it can access.
[04:51] The operating system applies these
[04:52] restrictions to subsequently executed
[04:54] programs as well. If you configured it
[04:56] so that the file cannot be read, the
[04:57] test will start but be blocked the
[04:58] moment it tries to open that file.
[05:00] However, with default settings, there
[05:02] are quite a lot of accessible places.
[05:04] Lydia also says not to trust that it can
[05:06] completely contain malicious code.
[05:08] Furthermore, the file tools that Claude
[05:10] uses directly run outside of this fence
[05:12] . If it's a long task, how about lending
[05:14] it a computer that has no secret files
[05:16] at all?
[05:17] This is a method of starting a new task
[05:19] in the cloud. It is not moving your
[05:21] entire laptop over. That computer
[05:23] fetches the project anew from GitHub.
[05:25] This creates two differences here.
[05:27] Secret key files kept only on your
[05:29] computer do not follow. Of course, you
[05:31] must not have uploaded that file with
[05:33] the code in the past. Conversely,
[05:35] settings you just fixed will not follow
[05:37] if they are still only on your computer
[05:38] .
[05:39] This is the reason you should push your
[05:41] working branch to GitHub first.
[05:42] Sometimes, keys are essential for
[05:44] connecting to external services. In this
[05:46] case, you can attach the key when the
[05:47] request leaves the computer, so Claude
[05:48] doesn't need to know the key value.
[05:51] Now you can close your laptop. Even if
[05:53] you dispose of the borrowed computer
[05:55] later, the messages sent out and code
[05:57] uploaded during that time will remain,
[05:59] right? Now, Claude has fixed the login
[06:01] code on its own.
[06:03] How can we check the test created at the
[06:06] very beginning? An easy way is to ask it
[06:09] to show the test results as they are.
[06:11] You can also register goals and have
[06:13] another model check if they were
[06:14] achieved every time an answer is
[06:15] finished.
[06:17] If it is a test that must be run, you
[06:19] can have the test program run
[06:21] automatically at the moment Claude
[06:23] intends to finish. This is a stop hook.
[06:26] Programs notify results with a number
[06:27] when they end.
[06:29] If a test fails, it typically ends with
[06:31] the number 1. What happens if you pass
[06:33] this value as is? Claude's code might
[06:35] see it as a problem with the testing
[06:37] device itself and just end the task.
[06:39] Even though the login issue that
[06:41] actually needs fixing remains. So, in
[06:42] this example, we change the value
[06:44] returned by the hook upon failure to the
[06:46] number 2. We also send where it failed
[06:48] through the error message channel.
[06:51] Then, Claude reads the content and goes
[06:53] back to fix it.
[06:55] If it says an existing user was logged
[06:57] out like before, it can find the cause.
[06:59] However, if it's a test that can't pass
[07:01] no matter how much it fixes, it will be
[07:03] stuck all night.
[07:04] The Lydia team says they have it set to
[07:06] stop after three attempts. Then, just
[07:08] seeing the sign that the task is
[07:10] finished, you wouldn't know if it passed
[07:12] or failed three times, right? That is
[07:14] why we check again just before merging
[07:15] the code.
[07:16] Code fixed by various people in
[07:18] different places appears in one place.
[07:19] You submit a request to merge your
[07:21] changes, saying you’ve modified this
[07:22] part. This is called a PR. CI is what
[07:25] runs the same checks every time a PR is
[07:27] submitted.
[07:28] No matter which computer someone worked
[07:31] on, they take the same test at the end.
[07:33] But what if the test-taker could also
[07:35] change the test questions? Claude can
[07:37] modify test files while fixing a feature
[07:39] .
[07:40] For example, if it deletes the line that
[07:42] checks if a login session is maintained
[07:44] , the test won't flag an error even if
[07:46] everyone gets logged out. That’s why you
[07:48] must have a reviewer check whenever test
[07:49] files are changed.
[07:51] You list the owner in a CODEOWNERS file
[07:53] and set it so a merge requires their
[07:55] approval.
[07:55] Who finds issues not covered by the test
[07:58] items? In Lydia’s team, Claude reads
[08:00] every PR first.
[08:01] It does this in a separate chat window
[08:03] from where the code was written. If it
[08:04] finds a bug there, other agents review
[08:06] it to see if it’s truly an issue. If you
[08:09] point out every minor flaw at this stage
[08:11] , something unexpected happens. Even for
[08:13] comments a human might ignore, Claude
[08:15] will try to fix the code. Since it fixed
[08:16] it, it gets reviewed again, and it fixes
[08:18] it again.
[08:19] They say there was actually a PR that
[08:20] went back and forth over 50 times in one
[08:22] night. So, you should focus on the
[08:24] changes during review and set a limit on
[08:26] the number of exchanges. You also decide
[08:28] in advance who approves risky changes.
[08:31] In Claude Code projects, if you list
[08:33] tasks in one window, Claude divides the
[08:35] work and creates a separate space for
[08:37] each. There is one thing to be careful
[08:39] about. Lydia points out that Claude
[08:40] tasks launched via this feature don't
[08:42] read the Claude configuration file in
[08:43] the repository.
[08:45] Project guidelines are passed on, but
[08:47] even if you write "run tests" there,
[08:49] it's ultimately just a suggestion.
[08:51] That’s why it’s important to run the
[08:53] same checks on every PR. Let’s go back
[08:54] to the login topic from earlier.
[08:56] "Move to the new authentication window.
[08:58] " Hearing just this one instruction
[08:59] makes it hard to know if existing users
[09:01] should be logged back in. That’s
[09:02] something I need to define. Users
[09:04] currently logged in must be able to keep
[09:05] using the service. You first define how
[09:07] to test that, and if it fails, you block
[09:09] the merge.
[09:11] Lydia suggests starting by assigning a
[09:12] large task. Then, observe where Claude
[09:15] stops and calls you back for input.
[09:17] Should I have to check this myself next
[09:19] time, too? Just like we checked the
[09:20] login status, why not pre-set a test for
[09:22] this as well?
[09:23] If you create a test to verify that
[09:25] login status is maintained, you can
[09:26] catch the same mistake the next time you
[09:28] fix the code. This is why Anthropic
[09:30] focuses more on the workflow environment
[09:32] than on prompts in this guide.
[09:35] The idea is to pre-define the scope of
[09:36] what Claude can touch and which tests it
[09:38] must pass to finish the job.
[09:40] If you found today's video helpful,
[09:42] please subscribe and like.
[09:44] I will be back with an even better video
[09:45] next time. Thank you for watching until
[09:47] the end.
