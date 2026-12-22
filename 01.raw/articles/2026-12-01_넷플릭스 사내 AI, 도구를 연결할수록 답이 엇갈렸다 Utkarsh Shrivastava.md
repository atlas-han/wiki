---
title: "넷플릭스 사내 AI, 도구를 연결할수록 답이 엇갈렸다 | Utkarsh Shrivastava"
type: video
source: https://www.youtube.com/watch?v=nAtM9CkmA-g
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 10:16
published: 2026-12-01
created: 2026-12-22
description: "Tech Bridge 한국어 해설 10:16, 공식 챕터 11, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Netflix 사내 AI 엔지니어링 리드 Utkarsh Shrivastava의 AI Engineer Code Summit 발표 *Scaling Enterprise AI: Platform Challenges Beyond MCP* 를 따라간다 — 같은 질문에 1,240만 / 1,700만 · 도구는 빙산의 일각 · 스위치만 켜면 열리는 커넥터와 모호함 · 말 없는 선택 · 도구가 부딪히는 세 경우 · RBAC · eval과 CI · 소유자 · 증거 · 직관 세 심판 · 걸린 것에 비례한 깐깐함 · 못 푼 것 · 다음 주에 할 세 가지. 발표 원음은 끝 문장(*don't crown a winner, but build the court*) 하나만 캡션에 있고, 발췌 자리 다섯 곳(약 2분 31초 — 영상의 25%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=nAtM9CkmA-g
**Channel**: Tech Bridge · **Duration**: 10:16 · **Published**: 2026-12-01

> **게시일.** info.json `upload_date` **`20261201`**, `timestamp` 1796166106(= 2026-12-01 23:01:46 UTC = **2026-12-02 08:01 KST**), `availability`=`public`. 2026-12-22 회차에서 받았다 — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주 밀린 묶음의 첫 편이다. `upload_date`는 UTC 기준이라 KST 게시일(12-02)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*An AI gave two different answers to the same question.*) 화자를 3인칭(*The speaker is Utkarsh Srivastava.*)으로 부르며, ko ASR의 오독까지 그대로 옮긴다(*이별* → *Separation* 08:30 · 09:33). **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 이 회차는 자막을 본 세션이 중앙에서 순차로 받았다(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"`). 429 없음.
> ⭐ **발표 원음은 끝 문장 하나만 잡혔다.** ko-orig · en-orig 모두 10:09~10:15에 `>>` 뒤 영어 원음 *So to end, don't crown a winner, but build the court. Thank you.* 가 있다 — 이 편에서 화자 본인의 문장은 이것뿐이다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 다섯 곳: 02:06~02:35 · 03:15~03:47 · 05:47~06:11 · 07:44~08:06 · 08:46~09:30 — 합쳐 약 2분 31초 — 영상의 25%. ko-orig는 같은 자리(02:03~02:35 · 03:19~03:47 · 05:47~06:11 · 07:44~08:06 · 08:46~09:30)에 `[음악]` 표시만 끼어 있다.
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: **두 답이 각각 무엇을 셌는지를 발표가 보여 주는 자리(02:06~02:35)** — 챕터 제목 *평균과 최고치* 와 설명란(*하나는 대회 전체의 평균, 하나는 경기 순간의 최고치*)은 이 구분을 적지만 캡션에서는 뒤의 *봤다는 평균일 수도, 최고일 수도 있습니다*(02:53~02:55)로만 확인된다 · 세 가지 충돌 뒤(03:15~03:47) · 두 팀이 함께 푼 뒤(05:47~06:11) · 되돌릴 수 없는 일 뒤(07:44~08:06) · **Q&A에서 *기본 순서를 뒤집은 일* 의 본문(08:46~09:30, 가장 긴 44초)** — 무엇을 먼저 묻게 바꿨는지는 캡션에 없다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *우트카르슈 시리바스타바* → Utkarsh Shrivastava(제목 · 설명란 · tags. 더빙 ASR은 *Srivastava*), *엔트로픽* → Anthropic, *오픈 AI* → OpenAI, *어선했습니다* → 어수선했습니다(더빙 *chaotic*), *코드 리뷰 보시며* → 코드 리뷰 봇이며(더빙 *code review bots*), *알벡* → RBAC(더빙 · 챕터 제목), *이벨 · 이별* → eval(챕터 제목 · 설명란), *사이기만* → 쌓이기만, *새 짐* → 세 가지(챕터 제목 *다음 주에 할 세 가지*), *실행 틀을 맞습니다* → 맡습니다, *뜬마다* → 답마다(더빙 *label each one*), *말 없는* → 말없는.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *로즈 데 카라노 경기*(01:47~01:49) — 더빙은 *the Rose vs. Carano fight*. 어떤 경기인지 위키는 확인하지 않았다. ② *오픈 웨이트 모델이 기업 지원에 붙이고*(00:43~00:47) — 더빙 *being applied to corporate support*, 뜻이 분명하지 않다. ③ *스모그에서 슝 개면 충분합니다*(05:27~05:28) — 더빙은 *Starting with a few is enough*. 숫자가 있는지 판독하지 못했다. ④ *충돌이 슬래시 코출이 아니라*(08:17~08:19) — *Slack 호출* 쯤으로 읽힐 만하나 더빙도 *slash calls* 라 정하지 않았다. ⑤ *올해 혼자 도는 에이전트는*(06:55) — 더빙 *An agent running autonomously*, *올해* 는 군말로 보인다. ⑥ *실제 그 있습니다*(03:06) — 더빙 *and they actually do*.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(AI Engineer, `CPFzXqnxIfk`)와 설명란의 인터뷰 글(*What It Actually Takes to Roll Out AI Across Netflix*, Daily Context)을 열지 않았다. 수치(1,240만 · 1,700만 · 직원 만 명 · 석 달 · 문제 20개)와 슬라이드 문구는 내레이션이 옮긴 대로이고 대조하지 않았다.


## 설명란

넷플릭스 직원이 사내 AI에게 같은 질문을 두 번 했더니 답이 달랐습니다. 처음엔 1,240만, 몇 주 뒤엔 1,700만 가까이. 그런데 둘 다 맞는 답이었습니다. 하나는 대회 전체의 평균, 하나는 경기 순간의 최고치였고, AI는 그중 하나를 말없이 골랐습니다.

넷플릭스에서 사내 AI 엔지니어링을 이끄는 Utkarsh Shrivastava는 AI Engineer Code Summit 발표에서, MCP로 도구를 연결하는 것만으로는 이 문제가 풀리지 않는다고 말합니다. 이 영상은 그 발표를 따라가며 정리합니다. 도구가 부딪히는 세 가지 경우, 권한(RBAC)으로 좁히는 첫 처방, eval과 CI, 그리고 소유자 · 증거 · 직관이라는 세 심판까지 다룹니다.

타임라인
0:00 같은 질문에 AI가 두 번 다른 답을 했다
0:23 직원 1만 명에게 깐 사내 AI, 도구는 빙산의 일각
1:06 스위치만 켜면 연결되는 세상과 모호함
1:44 둘 다 맞았다: 평균과 최고치, 말없는 선택
2:49 도구가 부딪히는 세 가지 경우
4:13 첫 처방: 권한(RBAC)으로 좁힌다
4:45 불만을 기다리지 않으려면: eval과 CI
5:32 세 심판: 소유자, 증거, 직관
7:25 걸린 것이 클수록 깐깐하게
8:06 아직 못 푼 것, 순서를 뒤집은 이야기
9:29 다음 주에 할 세 가지

참고
원본 발표: Scaling Enterprise AI: Platform Challenges Beyond MCP — Utkarsh Shrivastava, Netflix (AI Engineer) https://www.youtube.com/watch?v=CPFzXqnxIfk
인터뷰: What It Actually Takes to Roll Out AI Across Netflix (Daily Context) https://dev.to/dailycontext/what-it-actually-takes-to-roll-out-ai-across-netflix-18h8

#넷플릭스 #MCP #AI에이전트 #사내AI #eval

> info.json `tags`: AI Engineer · AI 에이전트 · CI · Code Summit · MCP · Netflix · RBAC · Utkarsh Shrivastava · eval · 넷플릭스 · 사내 AI · 에이전트 라우팅 · 엔터프라이즈 AI

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 발표 원음은 끝 문장(10:09~10:15 *So to end, don't crown a winner, but build the court.*) 하나만 잡혔다)

[00:00] 같은 질문에 AI가 두 번 다른 답을
[00:02] 했습니다. 넷플릭스 직원이 사내
[00:04] AI에게 물었습니다.
[00:05] 이 격투기 경기 몇 명이 봤어? 답은
[00:08] 1,240만.
[00:09] 몇 주 뒤 같은 질문에는 1,700만
[00:11] 가까이라고 했습니다.
[00:12] 그런데 둘 다 맞는 답이었습니다.
[00:15] 도구를 붙일수록 답이 엇갈렸고 AI는
[00:17] 그 중 하나를 말없이 골랐던 겁니다.
[00:20] 직원 만 명에게 사내 AI를 깐
[00:21] 넷플릭스는 이걸 어떻게 풀고
[00:23] 있을까요?
[00:24] 발표자는 우트카르슈 시리바스타바.
[00:26] 넷플릭스에서 사내 AI 엔지니어링을
[00:28] 이끕니다.
[00:29] 그 조직이 만든 것은 사내 에이전트
[00:31] 묶음입니다. 에이전트 그러니까 사람
[00:33] 대신 도구를 골라 쓰며 일하는 AI를
[00:35] 직원 만 명 넘게 쓰도록 깔았습니다.
[00:37] 처음 상황은 어선했습니다. 한쪽에서는
[00:40] 엔트로픽과 오픈 AI 같은 프론티어
[00:42] 연구소가 기업용 제품을 매주
[00:43] 내놨습니다. 다른 쪽에서는 오픈
[00:45] 웨이트 모델이 기업 지원에 붙이고
[00:47] 있었습니다. 사내 팀들은 이미 코드
[00:49] 리뷰 보시며 장애 대응 에이전트를
[00:50] 저마다 만들어 쓰고 있었고요.
[00:52] 그런데 그는 어떤 도구를 고르느냐는
[00:55] 중요하지 않다고 말합니다. 계약서에
[00:57] 서명하고 배포할 지금이면 기능이 또
[00:59] 늘어 있을 만큼 빨리 바뀌니까요.
[01:01] 정말 시간에 써야 할 곳은 수면 아래
[01:02] 회사의 맥락입니다. 그중에서도 사내
[01:04] 스킬과 MCP입니다.
[01:07] AI 이전에는 부서마다 데이터베이스와
[01:09] 백엔드 화면이 따로 있었습니다.
[01:10] 재무는 재무 것만, 마케팅은 마케팅
[01:12] 것만 봤죠.
[01:13] 지금은 데이터베이스 위에 MCP가
[01:15] 올라갑니다.
[01:16] MCP는 AI의 사내 데이터와 도구를
[01:18] 꽂는 연결 규격입니다.
[01:20] 그 위에서 에이전트 하나가 여러
[01:21] 부서의 데이터를 한꺼번에 읽습니다.
[01:24] 넷플릭스는 팀마다 MCP를 새로
[01:25] 만들게 하지도 않았습니다. 기존
[01:27] API 위 계층에 MCP를 하나 얹어
[01:29] 기본 커넥터로 한꺼번에 열었습니다.
[01:32] 스위치만 켜면 전에 못 보던 정보가
[01:33] 열립니다. 속도가 붙고 다들
[01:35] 들떴습니다.
[01:37] 하지만 그는 이때 모호함이 생긴다고
[01:39] 말합니다. [음악] 도구를 하나 붙일
[01:40] 때마다 에이전트가 틀리게 고를 길도
[01:42] 하나 넣어 놨다는 겁니다.
[01:44] 처음에 그 질문이 바로 그런
[01:46] 경우였습니다.
[01:47] 지난 5월 넷플릭스는 로즈 데 카라노
[01:49] 경기를 생중계했습니다.
[01:51] 마침 사내 에이전트를 배포하던
[01:53] 때였습니다.
[01:54] 처음에는 분석 커넥터만 연결돼 있었고
[01:56] 답은 거기서 나왔습니다.
[01:58] 몇 주 뒤에는 생중계 데이터를
[02:00] 커넥터가 하나 더 붙어 있었습니다.
[02:02] 이번에는 그쪽 답이 나왔습니다.
[02:35] 에이전트는 둘 중 하나를 골랐을
[02:36] 뿐입니다. 그런데 사용자는 다른 답이
[02:38] 있다는 사실조차 몰랐습니다.
[02:46] 그는 이걸 말 없는 선택이라고
[02:47] 부릅니다.
[02:49] 그는 이런 충돌을 세 가지로
[02:50] 나눕니다. 첫째, 같은 단어인데 뜻이
[02:53] 다릅니다. 봤다는 평균일 수도,
[02:55] 최고일 수도 있습니다.
[02:56] 이건 회사마다 다른 맥락이라 LLM이
[02:58] 대신 풀어주지 못합니다. 회사가
[03:00] 용어를 정해야 합니다.
[03:01] 둘째, 범위가 겹칩니다. 두 도구
[03:03] 모두 그 정보 우리한테 있다고 하고
[03:06] 실제 그 있습니다.
[03:07] 셋째, 주인이 없습니다. MCP 덕에
[03:09] 정보를 여는 값은 싸졌지만 누구 답이
[03:11] 기준인지는 정한 적이 없습니다.
[03:17] [음악]
[03:47] 경계가 처음 무너진 곳도
[03:48] 여기였습니다. 하나의 대상이 여러
[03:50] 부서에 걸쳐 있었고 각자의 답이 다
[03:52] 맞았습니다.
[03:54] 주문 123번 상태는 같은 실시간
[03:56] 질문과 지난 달 주문은 같은 보고서
[03:58] 질문이 에이전트에게는 비슷해 보였죠.
[04:01] 외부 리포팅 도구들까지 MCP를
[04:03] 내놓으면서 고를 후보는 더
[04:04] 늘었습니다.
[04:06] 슬라이드에는 넷플릭스가 합의한 방식도
[04:08] 적혀 있습니다. 두 부서가 엇갈리면
[04:10] 기한을 둔 모임에서 대표 한 사람이
[04:12] 정한다.
[04:13] 그럼 어떻게 풀까요? 첫 단계는 역할
[04:16] 기반 접근 제어, 줄여서 알벡입니다.
[04:18] 연결할 수 있다고 전부 열지 않는
[04:19] 겁니다.
[04:20] 마케팅 사람에게는 마케팅 MCP만
[04:22] 보이게 하는 식으로 누구냐에 따라 쓸
[04:24] 도구가 정해집니다.
[04:26] 보이는 도구가 줄어드니 충돌도 일부
[04:27] 사라집니다. 하지만 부서를 넘나드는
[04:29] 질문은 여전히 부딪힙니다.
[04:31] 그래서 그는 이걸 목적지가 아니라 더
[04:33] 나은 방법이 생길 때까지 쓰는 임시
[04:35] 방편이라고 부릅니다.
[04:36] 어느 층에 걸었느냐는 청중의 질문에는
[04:38] 질의가 처음 들어오는 플랫폼 층이라고
[04:40] 답했습니다. 그래야 뒤쪽 라우팅을
[04:42] 건드리지 않고 필요해지면 규칙을
[04:43] 조금씩 풀 수 있어서입니다.
[04:46] 다음은 평가 문제 묶음, 흔히
[04:47] 이벨이라고 부르는 것입니다. 처음에는
[04:49] 손으로 써 보고 감으로 고쳐도 꽤
[04:51] 멀리 갑니다. 그러다 커넥터와 스킬이
[04:53] 들면 충돌이 생기고 사용자는 원하는
[04:55] 답이 안 나온다고 느끼기 시작합니다.
[04:57] 이벨이 없으면 디버깅은 뒷북이
[04:59] 됩니다. 불만이 올라와야 직접 재현해
[05:01] 보고 로그를 하나하나 뒤져 어디로
[05:03] 라우팅 됐는지 찾습니다.
[05:04] 그는 석 달만 미뤄도 디버깅이 걷잡을
[05:06] 수 없이 어려워진다고 했습니다.
[05:08] 그 문제 묶음을 CI에 갑니다.
[05:10] CI는 무언가 바뀔 때마다 자동으로
[05:12] 도는 검사입니다. 새 커넥터를 붙일
[05:14] 때, 도구 설명이나 프롬프트를 고칠
[05:15] 때, 모델을 바꿀 때마다 전부 다시
[05:17] 돌립니다. 같은 문제가 한 모델에서는
[05:20] 통과해도 다른 모델에서는 다른 답을
[05:21] 낼 수 있어서입니다.
[05:23] 에이전트는 돌릴 때마다 행동이
[05:24] 달라지니 같은 문제도 여러 번
[05:26] 돌립니다.
[05:27] 시작은 스모그에서 슝 개면
[05:28] 충분합니다. 지금 실제로 겪고 있는
[05:30] 실패 사례에서 뽑으면 됩니다.
[05:32] 첫 번째 심판은 소유자입니다.
[05:34] 슬라이드의 예시를 보죠.
[05:36] 누군가 생중계 최고 시청자 수 도구를
[05:38] 추가하려 하자 검사가 막아섭니다.
[05:40] 같은 질문에 [음악] 기존 분석
[05:42] 도구도 답하고 있어서입니다. 그리고
[05:44] 두 팀이 함께 풀려 나옵니다.
[06:11] >> 두 번째 심판은 증거입니다. 정해두지
[06:13] 않으면 에이전트는 엉뚱한 이유로
[06:15] 고릅니다.
[06:16] 최근에 붙은 도구라서, 설명을 더 잘
[06:18] 써놔서, 아니면 오래 써온
[06:19] 도구라서요.
[06:20] 어느 쪽이든 나쁜 행동은 같습니다.
[06:22] 이름표 없이 자신있게 답 하나만 내
[06:24] 놓는 것.
[06:26] 좋은 행동은 어느 쪽이냐고 되묻거나
[06:28] 둘 다 주고 그렇다고 밝히는 겁니다.
[06:31] 다만 이건 규칙이 아닙니다.
[06:32] 맥락으로 정할 수 없을 때 쓰는
[06:34] 차선책입니다.
[06:36] 세 번째 심판은 직관입니다. 먼저
[06:38] 누가 묻느냐를 봅니다.
[06:39] 생중계 당직에서는 엔지니어라면 최고
[06:42] 트래픽이 궁금하고 다음 행사를
[06:44] 기획하는 사람이라면 평균 시청자가
[06:45] 궁금합니다.
[06:47] 그다음은 가장 흔한 때.
[06:49] 마지막은 확신이 없을 때의
[06:50] 행동입니다.
[06:52] 대화형 에이전트는 무슨 뜻이냐고
[06:53] 되물으면 됩니다.
[06:55] 올해 혼자 도는 에이전트는 하나를
[06:56] 고르고 그렇게 가정했다고 밝힌 뒤
[06:59] 계속합니다.
[07:00] 정리하면 심판은 셋입니다.
[07:02] 소유자는 겹친 도구의 주인들을 불러
[07:04] 말뜻을 정하게 합니다.
[07:06] 증거는 미리 돌려본 문제로 가립니다.
[07:08] 직관은 질문이 들어온 그 순간에
[07:10] 판단합니다.
[07:12] 앞에 둘은 배포 전에 일하고 직관만
[07:14] 실시간으로 일합니다.
[07:15] 문제는 각 부서가 쓰고 플랫폼 팀은
[07:18] 실행 틀을 맞습니다.
[07:19] 재무와 인사에 함께 걸친 데이터처럼
[07:22] 주인이 둘이거나 없는 경우도 플랫폼
[07:24] 팀 몫입니다.
[07:25] 얼마나 깐깐하게 볼지는 걸린 것의
[07:27] 크기가 정합니다. 읽기만 하는
[07:29] 질문이면 답하고 뜬마다 이름표를
[07:31] 붙이면 됩니다. 숫자가 틀려도 바로
[07:32] 잡을 수 있으니까요.
[07:34] 대시보드를 고치는 일처럼 되돌릴 수
[07:36] 있는 쓰기라면 주인을 한 명으로
[07:37] 분명히 하고 기록을 남깁니다.
[07:39] 되돌릴 수 없는 일이라면 멈추고
[07:41] 사람에게 묻습니다.
[08:06] 새 심판이 일하는지는 네 가지로
[08:08] 확인합니다. 새 커넥터가 기존
[08:09] 커넥터에 질문을 가로채지 않는지,
[08:12] 맞는 도구로 가는 비율은 어떤지
[08:13] 봅니다. 에이전트가 답을 찾아 도구
[08:15] 사이를 헤매는 일이 줄었는지도
[08:17] 봅니다. 그리고 충돌이 슬래시 코출이
[08:19] 아니라 주인이 있는 티켓으로
[08:20] 들어오는지입니다.
[08:21] 그렇다고 다 풀었다는 얘기는
[08:23] 아닙니다. 기준이 되는 데이터의
[08:24] 주인일 누구냐고 물으면 의견이 강한
[08:26] 팀도 있지만 한 번도 논의해 본 적
[08:28] 없다는 팀도 있습니다.
[08:30] 이별도 만능이 아닙니다. 시험해 본
[08:32] 것만 잡아내니까요.
[08:33] 커넥터를 붙이는 일은 잘해 왔지만
[08:35] 걷어내는 일은 아직입니다. 이대로
[08:36] 사이기만 하면 문제는 훨씬 풀기
[08:38] 어려워질 거라고 그는 걱정합니다.
[08:40] 질의 응답에서는 어느 쪽에 먼저
[08:42] 물을지 기본 순서를 뒤집은 일도
[08:44] 털어놨습니다.
[09:10] [음악]
[09:30] 그가 다음 주에 바로 해 보라고 권한
[09:31] 것은 새 짐입니다. 실제 질문으로
[09:33] 이별 문제 20개를 쓰고 애매한
[09:35] 문제에는 표시를 해 둡니다.
[09:37] 새 MCP 서버가 나가기 전에 기존
[09:39] 목록과 겹치는지 보는 검사를 CI에
[09:41] 넣습니다. 그리고 확신이 없을 때
[09:43] 플랫폼이 어떻게 할지 정합니다.
[09:45] 되묻든, 가정을 밝히든, 둘 다
[09:47] 보여주든
[09:48] 말 없이 답 하나만 내는 것만
[09:49] 빼고요.
[09:50] 처음엔 그 질문으로 돌아가 보죠. 그
[09:52] 경기 몇 명이 봤을까요? 그가 바라는
[09:54] 답은 하나가 아닙니다. 평균과
[09:56] 최고치가 각자 이름표를 달고 나오는
[09:58] 답입니다.
[09:59] 도구들의 답은 엇갈리기도 있습니다.
[10:01] 플랫폼 팀 혼자서도, 어느 한 부서
[10:03] 혼자서도 못 풉니다. 양쪽이 함께
[10:05] 판정 절차를 만들어야 한다는 게 그의
[10:07] 결론입니다.
[10:09] >> So to end,
[10:10] don't crown a
[10:11] winner,
[10:13] but build the court.
[10:15] Thank you.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용(ko ASR의 오독까지 옮김 — *이별* → *Separation*). 끝 문장만 원음. 무캡션 다섯 곳(약 2분 31초 — 영상의 25%))

[00:00] An AI gave two different answers to the
[00:02] same question. A Netflix employee asked
[00:04] the internal AI.
[00:05] "How many people watched this fight?"
[00:07] The answer was 12.4 million.
[00:09] A few weeks later, it said nearly 17
[00:11] million for the same question.
[00:12] But both were correct answers.
[00:15] As more tools were added, the answers
[00:17] diverged, and the AI silently chose one
[00:19] .
[00:20] How is Netflix, which deployed internal
[00:21] AI to 10,000 employees, solving this?
[00:24] The speaker is Utkarsh Srivastava. He
[00:26] leads internal AI engineering at Netflix
[00:28] .
[00:29] His organization created a suite of
[00:30] internal agents. They deployed agents—
[00:33] AI that chooses and uses tools on behalf
[00:35] of humans—for over 10,000 employees. The
[00:38] initial situation was chaotic. On one
[00:40] side, frontier labs like Anthropic and
[00:41] OpenAI were releasing enterprise
[00:43] products weekly.
[00:44] On the other, open-weight models were
[00:46] being applied to corporate support.
[00:48] Internal teams were already building and
[00:49] using their own code review bots and
[00:51] incident response agents.
[00:52] However, he says it doesn't matter which
[00:55] tool you pick.
[00:56] Things change so fast that by the time
[00:58] you sign a contract and deploy, new
[00:59] features have already been added.
[01:01] Where you really need to spend your time
[01:02] is on the company's underlying context.
[01:04] Especially internal skills and MCP.
[01:07] Before AI, each department had its own
[01:08] separate database and backend interface
[01:10] . Finance only saw finance data, and
[01:11] marketing only saw marketing data.
[01:13] Now, MCP sits on top of the databases.
[01:16] MCP is a connection standard for
[01:17] plugging AI into internal data and tools
[01:19] .
[01:20] On top of that, a single agent reads
[01:21] data from multiple departments at once.
[01:24] Netflix didn't even make each team build
[01:25] their own MCP from scratch. They placed
[01:27] an MCP layer over existing APIs and
[01:29] opened them all at once with base
[01:30] connectors.
[01:32] Just flip a switch, and information that
[01:33] was previously hidden becomes accessible
[01:34] . Momentum grew, and everyone was
[01:35] excited.
[01:37] But he says this is when ambiguity
[01:38] arises.
[01:40] Every time you add a tool, you’re also
[01:41] adding another way for the agent to
[01:43] choose incorrectly.
[01:44] That initial question was exactly such a
[01:46] case.
[01:47] Last May, Netflix live-streamed the Rose
[01:49] vs. Carano fight.
[01:51] It happened to be when they were
[01:52] deploying internal agents.
[01:54] At first, only the analytics connector
[01:55] was linked, and the answer came from
[01:57] there.
[01:58] A few weeks later, a live-stream data
[02:00] connector had been added.
[02:02] This time, the answer came from that
[02:03] source.
[02:35] The agent simply chose one of the two.
[02:37] But the user didn't even know there was
[02:39] another possible answer.
[02:46] He calls this a "silent choice."
[02:49] He categorizes these conflicts into
[02:50] three types. First, the same word can
[02:52] have different meanings. "Watched" could
[02:54] mean the average or it could mean the
[02:55] peak.
[02:56] This is context specific to each company
[02:58] , so an LLM cannot solve it for you. The
[03:00] company must define its terminology.
[03:01] Second, the scopes overlap. Both tools
[03:04] claim to have that information, and they
[03:06] actually do.
[03:07] Third, there is no owner. Thanks to MCP
[03:09] , opening up information became cheap,
[03:11] but we never decided whose answer is the
[03:12] standard.
[03:47] This was also where boundaries first
[03:49] collapsed. A single object spanned
[03:50] multiple departments, and each had their
[03:52] own correct answer.
[03:54] Questions like "status of order 123"(
[03:56] real-time) and "last month's orders"(
[03:58] reporting) looked similar to the agent.
[04:01] With external reporting tools also
[04:03] releasing MCPs, the number of candidates
[04:04] to choose from grew.
[04:06] The slide also shows the method Netflix
[04:08] agreed upon. If two departments disagree
[04:10] , a representative decides in a
[04:12] time-boxed meeting.
[04:13] So how do we solve this? The first step
[04:16] is Role-Based Access Control, or RBAC
[04:17] for short. Just because you can connect
[04:19] doesn't mean you should open everything
[04:20] .
[04:21] Tools are determined by who you are,
[04:22] such as showing only marketing MCPs to
[04:24] marketing staff.
[04:26] As the visible tools decrease, some
[04:27] conflicts disappear. However,
[04:29] cross-departmental questions still clash
[04:30] .
[04:31] That is why he calls this a temporary
[04:33] measure, not a final destination, to be
[04:34] used until a better way arrives.
[04:36] To an audience question about which
[04:38] layer it was applied to, he answered the
[04:39] platform layer where queries first enter
[04:40] .
[04:41] That way, we can loosen rules gradually
[04:43] if needed without touching the routing
[04:44] behind it.
[04:46] Next is the evaluation problem set,
[04:47] commonly called "evals."
[04:49] At first, writing them by hand and
[04:50] fixing them by gut feeling gets you
[04:51] pretty far.
[04:52] Then, as connectors and skills increase
[04:54] , conflicts arise, and users start
[04:55] feeling they aren't getting the answers
[04:56] they want.
[04:57] Without evals, debugging becomes a
[04:59] reactive game. Only when complaints
[05:00] arise do you reproduce them manually and
[05:02] sift through logs one by one to find
[05:03] where it was routed.
[05:04] He said that if you delay it by just
[05:05] three months, debugging becomes
[05:06] uncontrollably difficult.
[05:08] You plug that problem set into CI.
[05:10] CI is a test that runs automatically
[05:11] whenever something changes.
[05:13] It is re-run every time you add a new
[05:15] connector, change a tool description or
[05:17] prompt, or swap a model.
[05:18] This is because the same problem might
[05:20] pass in one model but yield a different
[05:21] answer in another.
[05:23] Since agents behave differently each
[05:24] time they run, you run the same problem
[05:26] multiple times.
[05:27] Starting with a few is enough. You can
[05:29] simply pick them from failure cases you
[05:30] are actually experiencing right now.
[05:32] The first judge is the owner. Let's look
[05:34] at the example on the slide.
[05:36] When someone tries to add a tool for "
[05:37] live broadcast peak viewership," a check
[05:39] blocks it.
[05:40] This is because existing analytics tools
[05:42] are already answering the same question
[05:43] .
[05:44] Then the two teams come together to
[05:45] resolve it.
[06:11] >> The second judge is evidence. If you
[06:13] don't define it, the agent will choose
[06:14] for the wrong reasons.
[06:16] Because it’s a recently added tool, has
[06:17] a better description, or is a tool
[06:18] that’s been used for a long time.
[06:21] Either way, the bad behavior is the same
[06:22] . Providing a single, confident answer
[06:24] without a label.
[06:26] Good behavior is asking for
[06:27] clarification or providing both and
[06:29] stating so.
[06:31] However, this is not a rule.
[06:33] It’s a fallback plan for when context
[06:34] can't determine the answer.
[06:36] The third judge is intuition. First, you
[06:38] look at who is asking.
[06:40] In a live broadcast shift, an engineer
[06:42] is curious about peak traffic, while an
[06:43] event planner is curious about average
[06:45] viewers.
[06:47] Next is the most common scenario.
[06:49] Finally, it’s how to act when there is
[06:50] no certainty.
[06:52] A conversational agent can simply ask
[06:53] what you mean.
[06:55] An agent running autonomously chooses
[06:57] one, states its assumption, and proceeds
[06:59] .
[07:00] In summary, there are three judges.
[07:02] Owners bring in the stakeholders of
[07:03] overlapping tools to define the
[07:05] terminology.
[07:06] Evidence is determined by pre-run
[07:07] problems.
[07:08] Intuition makes judgments at the very
[07:10] moment the question comes in.
[07:12] The first two work before deployment,
[07:13] while only intuition works in real time
[07:15] .
[07:16] The issue is that each department writes
[07:17] , and the platform team sets the
[07:18] execution framework.
[07:19] Cases where there are two owners or no
[07:21] owners, like data spanning finance and
[07:22] HR, are also the platform team's
[07:23] responsibility.
[07:25] The stakes involved determine how
[07:26] strictly you should look at it.
[07:28] If it’s a read-only query, you can just
[07:30] answer and label each one. Because if
[07:32] the numbers are wrong, they can be
[07:33] corrected.
[07:34] If it’s reversible writing, like
[07:36] modifying a dashboard, clarify the
[07:37] single owner and keep a record.
[07:39] If it’s an irreversible task, stop and
[07:41] ask a human.
[08:06] Whether the new judge works is checked
[08:08] in four ways.
[08:09] We look at whether the new connector
[08:10] intercepts questions from existing ones
[08:12] and the rate at which they go to the
[08:13] right tool.
[08:14] We also see if the agent wanders between
[08:16] tools less often to find answers.
[08:17] And we check if conflicts come in as
[08:19] assigned tickets rather than slash calls
[08:21] .
[08:22] That doesn't mean everything is solved.
[08:24] When asked who the owner of the baseline
[08:25] data is, some teams have strong opinions
[08:27] , while others say they’ve never
[08:29] discussed it.
[08:30] Separation isn't a cure-all either. It
[08:31] only catches what has been tested.
[08:33] We’ve been good at adding connectors,
[08:34] but we’re still not there with removing
[08:36] them. He worries that if things just
[08:37] keep piling up, the problems will become
[08:39] much harder to solve.
[08:40] In the Q&A, he also revealed that he
[08:42] reversed the default order of which side
[08:44] to ask first.
[09:30] The new task he recommended trying right
[09:31] away next week is this. Use 20
[09:33] separation problems based on actual
[09:35] questions and mark the ambiguous ones.
[09:37] Before a new MCP server goes live, we
[09:39] add a check to our CI to see if it
[09:40] overlaps with the existing list.
[09:42] And we decide how the platform should
[09:44] act when it's not sure.
[09:45] Whether by asking back, stating
[09:46] assumptions, or showing both, anything
[09:48] but just giving one answer in silence.
[09:50] Let’s go back to that initial question.
[09:52] How many people watched that game?
[09:54] He’s not looking for a single answer. He
[09:56] wants an answer where the average and
[09:57] the peak are both labeled accordingly.
[09:59] Sometimes the tools provide conflicting
[10:01] answers. The platform team can’t solve
[10:03] it alone, nor can any single department
[10:04] .
[10:05] His conclusion is that both sides must
[10:06] work together to create a judgment
[10:07] process.
[10:09] >> So to end, don't crown a winner,
[10:13] but build the court.
[10:15] Thank you.
