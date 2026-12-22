---
title: "앤트로픽 개발자가 직접 밝힌 클로드 코드로 앱 만드는 법 | Addy Osmani"
type: video
source: https://www.youtube.com/watch?v=ZCc6P7_1Iqo
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 8:48
published: 2026-12-21
created: 2026-12-22
description: "Tech Bridge 한국어 해설 8:48, 공식 챕터 11, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Anthropic의 Addy Osmani가 X에 올린 글 *How I use Claude Code to build apps* 를 스노보드 게임 하나를 예로 따라간다 — 통째로 맡기기 · AI가 써 볼 수 있는 앱(숟가락 셋) · 36판과 키 하나로 이기는 허점 · /goal과 검사하는 두 번째 모델 · TLA+가 찾은 3초 버그 · 취향은 아티팩트로 · 얼마나 알려 줄까 · 조정자 하나에게만 · 노트북을 닫아라 · 이유를 CLAUDE.md에. 원본이 글이라 원음 발췌가 없고, 무캡션은 예고편 장면 한 곳(약 5~8초)뿐이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=ZCc6P7_1Iqo
**Channel**: Tech Bridge · **Duration**: 8:48 · **Published**: 2026-12-21

> **게시일.** info.json `upload_date` **`20261221`**, `timestamp` 1797843611(= 2026-12-21 09:00:11 UTC = **2026-12-21 18:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다** — 12-02~12-21 launchd 회차가 전부 `claude` OAuth 만료로 실패해 밀린 3주치(42편)를 한 회차에 받은 것이다(게시 약 15시간 뒤 — 밀린 목록의 마지막 날 업로드). 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp(2026.03.17)가 영상 포맷 목록을 받지 못해(info.json `formats` 는 이미지뿐) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*This game was built by an AI.*) 내레이션의 오독까지 따라간다(*키아나만* → *Qiyana*, *에디 오스만* → *Eddie Osman*). **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> **원본이 글이다.** 설명란의 원문은 X 글(*How I use Claude Code to build apps | Addy Osmani*)이라 영상 안에 화자의 원음 발췌가 없다 — 전부 내레이션이다. `gaps.py`(4.5초 기준)로 무캡션은 한 곳뿐이다: ko-orig 01:11~01:16(en-orig 01:09~01:17) — 게임 예고편 장면으로 ko-orig에 `[음악]` · `[종소리]` 표시만 있다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *에디 오스만* → Addy Osmani(설명란 · tags), *엔트로픽* → Anthropic, *키아나만* → 키 하나만(문맥 · 챕터 제목 *키 하나로 이기는 게임*, 더빙 *Qiyana* 는 오독), *멍멍해집니다* → 먹먹해집니다(더빙 *muffled*), *시앗값* → 시드값(더빙 *seed value*), *믿어버니까요* → 믿어버리니까요(더빙 *they'll just believe it*), *TLA 플러스* → TLA+(tags), *클로드 MD 파일* → `CLAUDE.md`, *베리파이* → verify(더빙 *a "verify" skill*), *골이라는 명령* → `/goal`(설명란 링크 *Claude Code 문서 /goal*), *펠릭스 리스버그* → Felix Rieseberg(설명란 링크).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *자동 조정은 댓바 이길 것*(03:21~03:24) — 더빙 *must win every time*. *다 / 매번* 쪽으로 읽힐 만하나 정하지 않았다. ② *산타의 도약대*(02:14~02:16) — 더빙도 *Santa's ramp*. 게임 안 지명인지 오독인지 모른다. ③ *일이 커지는 클로드마다 따로 말하지 않고*(06:17~06:19) — *일하는 클로드마다* 로 읽힐 만하나 더빙은 *as work grows*. ④ *자동 조정* 의 원문 낱말(더빙 *auto-adjust · auto-tuning*)은 확인하지 못했다. ⑤ *일시 정지 메뉴에는 예전 이름이 그대로*(06:00~06:05) — 문장이 끝나지 않고 끊겼다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원문 X 글과 설명란의 참고 링크(*How the Claude Code team thinks about verification* · *Solving code review at Anthropic* · Felix Rieseberg *Made by Mechanical Means* · Claude Code 문서 `/goal`)를 열지 않았다. 수치(36판 · 10초 · 2.5km · 49만 점 · 3초 · 18줄 · 네 단계 · 시안 25개 · 쉰 번 · 세 번 · 17장면 · 1,400프레임)는 내레이션이 옮긴 대로이고 대조하지 않았다.


## 설명란

앤트로픽에서 일하는 애디 오스마니(Addy Osmani)가 클로드 코드로 앱을 만드는 자기 방법을 글로 공개했습니다. 스노보드 게임 하나를 예로 들어, 일을 통째로 맡기고 AI가 결과물을 직접 써 보고 확인하게 만드는 방법을 설명합니다. AI가 10초 만에 36판을 타며 찾아낸 허점과, 그 36판으로도 못 잡은 버그 이야기까지 따라가 봅니다.

00:00 10초에 36판을 탄 AI
00:19 통째로 맡겨라
01:42 AI가 써 볼 수 있는 앱
02:52 키 하나로 이기는 게임
03:52 36판이 놓친 버그
04:57 취향은 사람이 고른다
05:38 얼마나 알려 줄까
06:17 한 명에게만 말한다
06:56 노트북을 닫아라
07:29 이유를 적어 둔다
08:06 오늘 밤 해 볼 것

원문: How I use Claude Code to build apps | Addy Osmani
https://x.com/addyosmani/status/2132737146096353512

참고 링크
- How the Claude Code team thinks about verification: https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
- Solving code review at Anthropic: https://claude.dev/blog/solving-code-review-at-anthropic/
- Felix Rieseberg, Made by Mechanical Means: https://felixrieseberg.com/made-by-mechanical-means/
- Claude Code 문서 /goal: https://code.claude.com/docs/en/goal

#클로드코드 #ClaudeCode #앤트로픽 #AI코딩 #AddyOsmani

> info.json `tags`: AI 에이전트 · AI 코딩 · Addy Osmani · Anthropic · Claude Code · TLA+ · 바이브 코딩 · 서브에이전트 · 애디 오스마니 · 앤트로픽 · 클로드 코드

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 원본이 X 글이라 원음 발췌 없음. 무캡션은 예고편 장면 한 곳(01:11~01:16))

[00:00] 이 게임을 만든 건 AI입니다. 해본
[00:02] 것도 AI고요. 10초 만에 서른여섯
[00:04] 판을 땄습니다. 그러다 키아나만 꾹
[00:06] 눌러도 이기는 허점까지 스스로
[00:08] 찾아냈습니다. 만든 사람은
[00:10] 엔트로픽에서 일하는 에디
[00:11] 오스만입니다. 자기 방법을 글로
[00:13] 공개했습니다. AI한테 일을 시켜놓고
[00:16] 5분마다 들여다보고 있다면 뭘 바꿔야
[00:18] 할까요? 첫 번째 답은 일을 더 크게
[00:21] 맡기라는 겁니다.
[00:22] 사람들은 대부분 클로드가 할 수 있는
[00:24] 일의 [음악] 일부만 시킨다고
[00:25] 합니다. 예전 AI는 약해서 일을
[00:28] 잘게 쪼개줘야 했습니다. 모델은
[00:30] 좋아졌는데 쪼개는 버릇은 그대로
[00:32] 남았다는 거죠.
[00:34] 이 게임도 쉰 번 주고받는 대신 이런
[00:37] 문단 하나로 시작하면 된다고 합니다.
[00:39] [음악] 햇빛 비치는 정상에서 출발해
[00:41] 오로라 아래 마을로 들어갈 것. 큰
[00:43] 점프는 정말 크게 느껴질 것.
[00:46] 그리고 이 한 줄이 붙습니다.
[00:47] [음악] 내가 직접 해보고 예고편까지
[00:49] 잘 나올 것. 프레임워크나 물리 엔진
[00:52] 이야기는 한 마디도 없습니다. 대신
[00:54] 놀 때 어떤 느낌이어야 하는지를
[00:56] 적었죠.
[00:57] 그랬더니 [음악] 가장 큰 점프에서는
[00:59] 화면이 절반 속도로 느려지고 카메라가
[01:01] 물러나고 음악이 멍멍해집니다. 이런
[01:04] 자잘한 결정을 클로드가 알아서 채운
[01:06] 겁니다.
[01:09] [음악]
[01:15] [음악][종소리]
[01:17] 예고편은 실제 게임으로 찍었습니다.
[01:18] 기차를 넘는 장면을 얻으려면 클로드가
[01:21] 정말로 기차를 넘어야 하죠. 그래서
[01:23] 그는 녹화를 보내달라고 합니다.
[01:25] 찍으려면 [음악]
[01:25] 앱을 직접 써야 하니까요.
[01:27] 오래된 회사 코드에도 똑같이 쓸 수
[01:29] 있습니다. 결제 화면을 [음악] 2초
[01:30] 안으로 줄이고 고치기 전과 후를
[01:33] 녹화해 보내라고요. 첫 문단이 안
[01:35] 써진다면 클로드에게 나를 인터뷰해
[01:37] 달라고 하면 됩니다. [음악] 내가
[01:38] 답하지 못한 질문이 만들기 전에
[01:41] 정해야 할 일이거든요. 딱 하나만
[01:43] 가져간다면 이거라고 그가 콕 집은
[01:45] 조언입니다. 클로드가 직접 쓸 수
[01:47] 있게 앱을 만들어라.
[01:48] 요리사에게 국을 끓이라면서 맛은 못
[01:50] 보게 하면 어떨까요? 짠지, 싱거운지
[01:53] 매번 내가 먹어보고 알려줘야겠죠.
[01:56] 만든 앱을 켜볼 수 없는 AI가 딱
[01:58] 그렇습니다.
[01:59] 그래서 클로드에게 숟가락을 세 개
[02:01] 쥐어줬습니다. 첫째는 다시 꺼낼 수
[02:04] 있는 우연입니다. [음악] 정해둔
[02:05] 시앗값을 넣으면 똑같은 판이 또
[02:07] 나옵니다. 둘째는 한 칸씩 넘길 수
[02:09] 있는 시계.
[02:10] 셋째는 경쟁 선수에게서 옮겨온 자동
[02:13] 조정입니다. 덕분에 [음악]
[02:14] 산타의 도약대를 볼 때 앞에
[02:16] 2.5km는 건너뜁니다. 선수를 바로
[02:19] 그 앞에 세워놓고 아무 순간에나 멈출
[02:22] 수 있거든요.
[02:23] 게다가 화면을 그리지 않고도 탈 수
[02:24] 있습니다. 선수 넷, [음악] 경기
[02:26] 방식 셋, 조작 방법 셋. 곱하면
[02:29] 서른여섯 판입니다. 한 시간 어치
[02:31] 스노보드를 클로드는 10초 쯤에
[02:33] 끝냈습니다.
[02:34] 여러분 앱이라면 미리 채워둔
[02:36] 데이터베이스, 테스트용 계정, 구석진
[02:38] 화면으로 바로 가는 링크가
[02:40] 숟가락입니다. 다음 기능보다 이것부터
[02:42] 만들게 하세요. 앞으로 하는 작업마다
[02:44] 덕을 봅니다.
[02:45] 앱을 켜서 확인하는 순서는
[02:47] 베리파이라는 스킬로 적어둡니다.
[02:49] 그러면 클로드가 코드를 커밋하기 전에
[02:51] 알아서 꺼냅니다. 성적표를 볼까요?
[02:54] 자동 조정은 선수 넷이 모두
[02:56] 레이스에서 이겼습니다. [음악] 아무
[02:57] 것도 안 누르면 모두 졌고요.
[02:59] 여기까진 정상입니다. 그런데 위쪽
[03:02] 화살표만 꾹 누르고 있어도 둘이
[03:04] 이겼습니다. 생각 없이 눌러도 이기는
[03:07] 게임인 거죠.
[03:08] 원래는 그가 직접 놀다가 발견하고
[03:10] 고쳐달라고 두 번째 메시지를 보냈을
[03:12] 일입니다. [음악] 그 메시지가
[03:14] 사라진 겁니다. 질 수 있게 되면
[03:16] 목표를 걸 수 있습니다. 골이라는
[03:18] 명령입니다. 화살표만 눌러서는 아무도
[03:21] 못 이길 것. 자동 조정은 댓바 이길
[03:24] 것. 보드 조작과 테스트는 건드리지
[03:26] 말 것.
[03:28] 클로드가 한 차례 일을 마칠 때마다
[03:30] 두 번째 모델이 검사하고 목표에 못
[03:33] 미치면 돌려보냅니다. 검사하는 모델은
[03:35] 대화 내용만 볼 수 있습니다. 그래서
[03:37] 증거를 대화에 찍어두게 해야 합니다.
[03:40] 바뀌면 안 되는 것도 꼭 적습니다.
[03:43] 아무도 못 이기는 레이스로 만들어
[03:44] 버리는 게 가장 쉬운 [음악]
[03:46] 꼼수니까요. 채점표도 못 만지게
[03:48] 합니다. 시험 보는 학생이 정답지를
[03:50] 고칠 수 있으면 그건 시험이 [음악]
[03:52] 아니죠.
[03:53] 그런데 서른여섯 판을 다 타도 안
[03:55] 나온 버그가 있었습니다. 49만 점을
[03:57] 넘겼는데 최고 기록은 0점이 된
[03:59] 겁니다. 결승선을 지나면 3초 동안
[04:02] 축하 장면이 나오고 그다음에 점수가
[04:04] 저장됩니다. [음악]
[04:05] 그 3초 사이에 일시 정지를 누르고
[04:07] 다시 시작하면 점수는 저장되기 전에
[04:09] 사라집니다. [음악]
[04:10] 자동 조정은 왜 못 찾았을까요?
[04:13] 기계는 조급해하지 않거든요. 축하
[04:15] 장면을 못 참고 [음악] 재시작을
[04:16] 누르는 건 사람입니다. 찾아낸 건
[04:19] TLA 플러스라는 도구입니다.
[04:21] [음악] 일이 벌어질 수 있는 순서를
[04:22] 하나도 빼놓지 않고 따져봅니다.
[04:25] 배우기 어려워 엄두를 못 내던
[04:26] 도구인데 이제는 클로드에게 써달라고
[04:28] 하면 됩니다. 클로드는 [음악]
[04:30] 18줄짜리 모형에 규칙을 하나
[04:32] 넣었습니다. 끝낸 판은 반드시
[04:34] 기록된다.
[04:35] 규칙은 네 단계만에 깨졌습니다.
[04:37] [음악] 그다음 브라우저에서 똑같이
[04:39] 재현해 보였고 고치는 데는 한 줄이면
[04:41] 충분했습니다. [음악] 다만 검사한
[04:43] 건 진짜 코드가 아니라 모형입니다.
[04:45] 그래서 그는 규칙을 직접 읽고 실제로
[04:48] 재현해 보이라고 요구합니다. [음악]
[04:49] 이게 부담스러우면 절대 안 깨질 것
[04:52] 같은 문장을 하나 적고 입력을 수천
[04:54] 개 만들어 깨보게 하면 됩니다. 속성
[04:56] 테스트라고 부르는 [음악]
[04:56] 방법입니다. 기계가 못 정하는 것도
[04:59] 있습니다. 카메라는 캐릭터 바로 뒤가
[05:01] 좋을까요, 멀찍이 떨어지는 게
[05:02] 좋을까요? 계획서만 [음악]
[05:04] 봐서는 모르지만 직접 타 보면 5초
[05:06] 만에 압니다.
[05:07] 그래서 취향이 갈린 문제는 아티팩트로
[05:09] [음악]
[05:09] 봤습니다. 눌러볼 수 있는 작은
[05:11] 웹페이지예요. 카메라 셋을 나란히
[05:13] 놓고 슬라이더로 조절하면 고른 값이
[05:16] 버튼 하나로 다음 주문이 됩니다.
[05:18] [음악] 동료 펠릭스 리스버그는 자기
[05:20] 사이트를 고치며 시안을 25개쯤
[05:23] 받습니다. 마음에 들면 다섯 개를 더
[05:25] 달라고 했고 작업은 대부분 휴대폰으로
[05:27] 했습니다.
[05:28] 키 하나로 눈사태를 따돌릴 수 있다는
[05:30] 건 클로드가 알려줍니다. 그게 너무
[05:33] 쉬운지 크리스마스 아침에 다섯 살
[05:35] 아이에게 딱 맞는지는 사람이 [음악]
[05:37] 정합니다.
[05:38] AI를 열었을 때 그가 따지는 건
[05:40] 조직도가 아니라 [음악] 각자에게
[05:42] 얼마나 알려줄지입니다. 곁가지 일이면
[05:45] 전부 알려줍니다. 검토라면 거의 안
[05:47] 알려줍니다. [음악]
[05:48] 왜 맞는지 설명을 들으면
[05:50] 믿어버니까요.
[05:51] 넓게 훑는 일이면 한 조각씩 [음악]
[05:53] 나눠줍니다. 산의 아홉 구역을 하나씩
[05:55] 맡기는 식이죠. 실제로 이 게임을
[05:58] 처음 본 클로드가 이상한 걸
[05:59] 찾았습니다. [음악] 카메라를
[06:00] 와이드로 바꿨는데 일시 정지 메뉴에는
[06:03] 예전 이름이 그대로
[06:05] 대신 끝없이 검토시키면 안 됩니다.
[06:07] [음악] 엔트로픽에서는 PR 하나가
[06:09] 밤새 쉰 번 넘게 검토와 수정을 오간
[06:11] 적이 있거든요. 세 번을 돌고도
[06:13] 문제가 계속 나오면 방법부터 [음악]
[06:15] 다시 생각하라고 합니다.
[06:17] 일이 커지는 클로드마다 따로 말하지
[06:19] 않고 조정자를 맡은 클로드 하나에게만
[06:22] 말합니다. 눈사태가 끊긴다. 오로라가
[06:25] 어둡다. 내 유령과 경주하고 싶다.
[06:27] [음악] 생각나는 대로 던지면
[06:29] 조정자가 작업 네 개로 나눕니다.
[06:32] 나중에 불꽃놀이도 끊긴다고 하면
[06:34] 비슷한 문제를 이미 보고 있는 쪽으로
[06:36] 넘겨줍니다. 언제 나를 부를지도
[06:38] 적어둡니다.
[06:39] 되돌리기 쉬운 일은 알아서 하고
[06:41] 알려줄 것. 저장 형식을 바꾸거나
[06:44] 코드를 합칠 때는 먼저 물어볼 것.
[06:47] 너라면 뭘 고려할지도 같이 말할 것.
[06:49] [음악]
[06:50] 내 컴퓨터에서 여럿을 돌릴 때는 받은
[06:52] 편지함처럼 봅니다. 나를 기다리는
[06:54] 것부터 열어보면 됩니다. 여기까지
[06:56] 되면 노트북을 닫아도 됩니다.
[06:59] 예고편은 17 장면, 1,400
[07:01] [음악] 프레임을 한 장씩
[07:02] 그렸습니다. 옆에서 지켜볼 이유가
[07:04] 없죠. 클라우드에서 돌리면 노트북을
[07:06] 닫아도 일이 이어지고 답장은
[07:08] 휴대폰으로 보내면 됩니다. 맡길 때를
[07:10] 아는 기준도 있습니다. 결과를 보며
[07:12] 자꾸 바꾸고 싶으면 [음악] 옆에
[07:14] 있고 무엇이 끝인지 말할 수 있으면
[07:16] 넘깁니다.
[07:17] 떠나기 전에는 울타리를 칩니다. 메인
[07:19] 브랜치를 보호하고 되돌릴 수 없는
[07:21] 명령은 막고 넘겨주는 비밀키는
[07:23] 줄입니다. 위험한 변경은 여전히
[07:25] 사람이 읽거나 클로드가 내놓은 증거를
[07:28] 확인합니다.
[07:29] 대화가 길어지면 클로드는 앞부분을
[07:31] 요약하고 이어갑니다. 이때 가장 쉽게
[07:33] 사라지는 게 이유입니다. 이 게임의
[07:36] 저장 이름은 클로드버스입니다.
[07:38] [음악] 제목에 맞춰 예쁘게 바꾸면
[07:40] 플레이어들이 모은 보드가 전부
[07:42] 날아갑니다. 그래서 바꾸지 말라고
[07:44] 클로드 MD 파일에 적어둡니다.
[07:46] [음악] 요약한 뒤에도 다시 읽는
[07:47] 파일이니까요.
[07:49] 같은 걸 두 번 고쳐줬다면 자동 검사
[07:51] 규칙으로 만듭니다. 버그가
[07:53] 빠져나갔다면 어떤 검사가 잡았어야
[07:55] 했는지 묻고 그 검사를 추가하게
[07:57] 합니다. [음악] 같은 부탁을
[07:58] 되풀이한다면 예약합니다.
[08:01] 매일 밤 클로드가 모든 선수로 다
[08:02] 보고 문제가 있으면 재현 방법과
[08:04] 수정안을 올리는 식이죠. 처음
[08:07] 질문으로 돌아가 5분마다 봐줘야
[08:09] 한다면 클로드를 두세 개밖에 못
[08:11] 돌립니다. 하루 두어 번이면 수십
[08:14] 개도 돌릴 [음악] 수 있다고
[08:15] 합니다. 그 차이는 끼어들 때마다
[08:17] 던지는 질문에서 나옵니다.
[08:19] 클로드에게 뭐가 부족했지? 그리고
[08:22] 다음번엔 [음악] 그걸 먼저 줍니다.
[08:24] 정리하면 셋입니다. 하나, 일을 크게
[08:27] 맡기기. 둘, 스스로 확인할 방법을
[08:29] 주기. 셋, [음악] 막히면 빠진 걸
[08:32] 채워주기.
[08:33] 그가 권한 숙제는 오늘 밤 할 수
[08:35] 있습니다. [음악] 미뤄둔 큰 일을
[08:37] 한 문단으로 적고 시연 영상을
[08:39] 부탁하고 주무세요. 아침에 두 번째
[08:42] 메시지를 보내고 싶어지면 클로드에게
[08:44] 먼저 물어보세요. 뭐가 있었으면 이
[08:46] 말이 필요 없었을까?

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 내레이션의 오독(키아나 → Qiyana · 에디 오스만 → Eddie Osman)까지 따라간다)

[00:00] This game was built by an AI. And it was
[00:02] played by an AI, too. It won thirty-six
[00:04] rounds in just ten seconds. It even
[00:06] discovered a loophole on its own, where
[00:07] you can win just by holding down Qiyana
[00:09] . The creator is Eddie Osman, who works
[00:11] at Anthropic.
[00:12] He shared his method in a blog post. If
[00:15] you're checking on your AI every five
[00:16] minutes after giving it a task, what
[00:18] should you change? The first answer is
[00:20] to assign it bigger tasks.
[00:22] He says most people only give Claude a
[00:24] fraction of what it can handle. Old AIs
[00:27] were weak, so we had to break tasks into
[00:29] tiny pieces. The models have improved,
[00:31] but we're still stuck in the habit of
[00:32] breaking things down.
[00:34] For this game, instead of fifty
[00:36] back-and-forth prompts, he says you just
[00:38] need this one paragraph. Start at a
[00:40] sunny peak and ride down into a village
[00:42] under the aurora. Big jumps should feel
[00:44] really big.
[00:46] And he adds this one line. I'll play it
[00:48] myself and make a great trailer for it.
[00:51] There's not a single mention of
[00:52] frameworks or physics engines. Instead,
[00:54] he described how it should feel to play
[00:56] .
[00:58] Then, for the biggest jump, the screen
[01:00] slows to half-speed, the camera pulls
[01:01] back, and the music gets muffled.
[01:04] Claude filled in all these tiny details
[01:06] on its own.
[01:17] The trailer was filmed using the actual
[01:18] game. To get a shot of jumping over a
[01:20] train, Claude actually has to jump over
[01:22] the train. So he asks the AI to send him
[01:24] a recording. Because to film it, the AI
[01:25] has to use the app itself.
[01:27] You can apply the same thing to old
[01:29] company code. Tell it to make the
[01:30] checkout screen load in under two
[01:32] seconds and record a video of the before
[01:33] and after. If you can't write the first
[01:35] paragraph, just ask Claude to interview
[01:37] you.
[01:38] The questions you can't answer are the
[01:40] things you need to decide before
[01:42] building. If there's only one takeaway,
[01:44] this is the advice he highlighted. Build
[01:46] an app that Claude can use itself.
[01:48] What if you told a chef to make soup but
[01:50] didn't let them taste it? You'd have to
[01:52] keep tasting it yourself to tell them if
[01:54] it's too salty or bland. An AI that
[01:56] can't run the app it built is exactly
[01:58] like that.
[01:59] So he gave Claude three spoons.
[02:02] First is the ability to recreate a
[02:04] specific moment. By setting a seed value
[02:06] , it can generate the exact same round
[02:08] again. Second is a clock that lets it
[02:09] skip frame by frame.
[02:11] Third is an auto-adjust feature borrowed
[02:13] from competitive players. Thanks to that
[02:15] , when looking at Santa’s ramp, it skips
[02:17] the first 2.5 km. It places the player
[02:20] right in front and can stop at any
[02:22] moment.
[02:23] Plus, it can play without even rendering
[02:25] the graphics. Four characters, three
[02:26] game modes, three control schemes.
[02:28] Multiply those, and you get thirty-six
[02:30] rounds. Claude finished an hour's worth
[02:32] of snowboarding in about ten seconds.
[02:34] For your app, the "silver spoon" means a
[02:36] pre-filled database, test accounts, and
[02:39] direct links to hidden screens. Have
[02:41] your team build these before the next
[02:42] feature. You will benefit from it in
[02:44] every task that follows.
[02:45] Write down the steps for checking the
[02:48] app as a "verify" skill. Then, Claude
[02:50] will automatically pull it up before
[02:51] committing the code. Shall we look at
[02:53] the report card? With auto-tuning, all
[02:55] four players won the race.
[02:57] If nothing was pressed, everyone lost.
[02:59] Everything is normal up to this point.
[03:01] But just by holding down the up arrow,
[03:04] two of them won. It’s a game you win
[03:06] even if you press buttons mindlessly.
[03:08] Normally, this is something he would
[03:10] have discovered while playing himself
[03:11] and sent a second message to fix. That
[03:13] message has now disappeared. Once you
[03:16] can lose, you can set goals.
[03:18] It is an instruction called a "goal." No
[03:20] one should be able to win by just
[03:21] pressing an arrow. Auto-tuning must win
[03:24] every time. Do not touch the board
[03:25] manipulation or the tests.
[03:28] Every time Claude finishes a task, a
[03:30] second model checks it and sends it back
[03:32] if it falls short of the goals. The
[03:34] model performing the check can only see
[03:36] the conversation. So, you must ensure it
[03:38] leaves evidence in the conversation.
[03:40] You must also record what should not be
[03:42] changed. Because the easiest trick is to
[03:45] just make a race where no one can win.
[03:47] You also have to keep them from touching
[03:48] the score sheet. It’s not an exam if the
[03:50] student taking it can change the answer
[03:52] key.
[03:53] But there was a bug that didn't appear
[03:54] even after playing thirty-six rounds. I
[03:56] exceeded 490,000 points, but the high
[03:59] score became zero. After crossing the
[04:01] finish line, a 3-second celebration
[04:03] scene plays, and then the score is saved
[04:05] . If you hit pause and restart during
[04:07] those 3 seconds, the score vanishes
[04:09] before it's saved. Why couldn't
[04:11] auto-tuning find it?
[04:13] Machines don't get impatient. It's
[04:15] humans who can't stand the celebration
[04:17] scene and hit restart. What found it was
[04:20] a tool called TLA +. It examines every
[04:22] possible sequence of events without
[04:23] missing a single one.
[04:25] It used to be a tool too hard to learn,
[04:27] but now you can just ask Claude to use
[04:29] it. Claude added one rule to an 18-line
[04:32] model. A finished round must be recorded
[04:35] .
[04:35] The rule was broken in just four steps.
[04:38] Then it reproduced the same thing in the
[04:40] browser, and fixing it took only one
[04:42] line. However, what was checked wasn't
[04:44] the actual code, but a model.
[04:45] So, it reads the rules itself and
[04:47] demands that it be reproduced in reality
[04:49] . If that feels overwhelming, write a
[04:51] statement that should never be broken
[04:52] and have it generate thousands of inputs
[04:54] to try to break it.
[04:55] This method is called property-based
[04:57] testing. There are things machines
[04:59] cannot decide. Should the camera be
[05:01] right behind the character, or should it
[05:03] be pulled back? You can't tell from a
[05:04] plan, but you'll know in five seconds
[05:06] once you ride it.
[05:07] That’s why I approached issues of taste
[05:09] as artifacts. They are small web pages
[05:11] you can interact with. When you set up
[05:13] cameras side-by-side and adjust them
[05:14] with sliders, the selected values become
[05:16] the next order with a single button.
[05:18] My colleague, Felix Rieseberg, receives
[05:21] about 25 drafts while fixing his own
[05:23] site. If he likes them, he asks for five
[05:25] more, doing most of the work on his
[05:27] phone.
[05:28] Claude tells you that you can outrun an
[05:31] avalanche with just one key. Humans
[05:33] decide if it's too easy or just right
[05:35] for a five-year-old on Christmas morning
[05:37] .
[05:38] When opening an AI, what he considers
[05:40] isn't the organizational chart, but how
[05:42] much to tell each one. For side tasks,
[05:45] he tells them everything. For reviews,
[05:47] he tells them almost nothing.
[05:48] Because if they hear an explanation of
[05:50] why it's right, they’ll just believe it
[05:51] . For broad tasks, he breaks them into
[05:54] pieces. Like assigning one of nine zones
[05:56] of a mountain to each. In fact, when
[05:57] Claude saw this game for the first time
[05:58] , it found something strange.
[06:00] I switched the camera to wide, but the
[06:02] pause menu still showed the old name—
[06:04] but you shouldn't make them review
[06:06] endlessly. At Anthropic, one PR once
[06:08] went back and forth between review and
[06:10] revision over fifty times overnight. If
[06:13] problems persist after three rounds, I
[06:14] tell them to rethink the method from
[06:16] scratch.
[06:17] I don't tell every Claude as work grows
[06:20] ; I only tell the one acting as the
[06:22] coordinator. The avalanche cuts out. The
[06:24] aurora is too dark. I want to race
[06:26] against my own ghost.
[06:28] If you throw ideas out as they come, the
[06:30] coordinator splits them into four tasks
[06:31] . If you later say the fireworks are
[06:33] also cutting out, it hands it to the one
[06:35] already handling similar issues. I also
[06:37] note down when to call for me.
[06:40] Do easy-to-reverse tasks on your own and
[06:41] just let me know. Ask first when
[06:43] changing save formats or merging code.
[06:47] Tell me what you would consider as well
[06:48] .
[06:50] When running several on my computer, I
[06:52] view them like an inbox. I just open the
[06:54] ones waiting for me first. Once you
[06:57] reach this point, you can close your
[06:58] laptop. The trailer was drawn frame by
[07:00] frame, 17 scenes and 1,400 frames in
[07:02] total. There’s no reason to watch from
[07:04] the sidelines. If you run it in the
[07:06] cloud, the work continues even if you
[07:07] close your laptop, and you can reply via
[07:10] phone. There are also standards for
[07:11] knowing when to delegate. Stay if you
[07:12] want to keep changing things after
[07:13] seeing results, but pass it on if you
[07:15] can define what "finished" looks like.
[07:17] Before leaving, you build a fence.
[07:19] Protect the main branch, block
[07:21] irreversible commands, and limit the
[07:23] secret keys you pass on. For risky
[07:25] changes, humans still read them or
[07:26] verify the evidence provided by Claude.
[07:29] If the conversation gets long, Claude
[07:31] summarizes the beginning before
[07:32] continuing. At this stage, the reasoning
[07:34] is what disappears most easily. The save
[07:36] name for this game is "Claude-verse."
[07:38] If you change it to something prettier
[07:40] to match the title, all the boards the
[07:41] players collected get wiped out. So I
[07:43] write in the Claude MD file not to
[07:45] change it. Because it’s a file it reads
[07:47] again even after summarizing.
[07:49] If it fixed the same thing twice, I make
[07:51] it an automated test rule.
[07:53] If a bug slipped through, I ask which
[07:55] test should have caught it and make it
[07:57] add that test.
[07:58] If I have to repeat the same request, I
[07:59] schedule it.
[08:01] Every night, Claude reviews all the
[08:02] files and, if there’s a problem, posts
[08:05] the reproduction steps and a fix.
[08:06] Returning to the first question, if you
[08:08] have to check every 5 minutes, you can
[08:10] only run two or three Claudes. If it’s
[08:13] just twice a day, they say you can run
[08:15] dozens. The difference comes from the
[08:17] question you ask every time you
[08:18] intervene.
[08:19] What was Claude missing? And next time,
[08:22] you provide that first. To summarize,
[08:25] there are three. One, delegate tasks on
[08:27] a large scale. Two, give it a way to
[08:29] verify itself. Three, fill in what’s
[08:31] missing if it gets stuck.
[08:33] You can do the homework he recommended
[08:35] tonight. Write down a big task you’ve
[08:37] put off in one paragraph, ask for a demo
[08:39] video, and go to sleep.
[08:41] If you want to send a second message in
[08:43] the morning, ask Claude first.
[08:45] What could I have provided so that this
[08:46] message wouldn’t be necessary?
