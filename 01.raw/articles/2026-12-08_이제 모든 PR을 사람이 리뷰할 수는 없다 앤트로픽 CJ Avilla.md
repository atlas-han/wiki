---
title: "이제 모든 PR을 사람이 리뷰할 수는 없다 | 앤트로픽 CJ Avilla"
type: video
source: https://www.youtube.com/watch?v=Ivf6EyyEdTs
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 10:20
published: 2026-12-08
created: 2026-12-22
description: "Tech Bridge 한국어 해설 10:20, 공식 챕터 10, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Anthropic CJ Avilla의 AI Engineer Code Summit 발표 *Machine Trust* 를 따라간다 — PR을 다 리뷰할 수 없다 · 조종사를 모르는데도 편안한 이유 · 송장 PDF에 숨은 한 줄과 여섯 가지 약점 · 사회가 낯선 사람을 믿게 된 방법(Lynne Zucker) · 신뢰 4층(모델 → 경계 → 관찰 → 대응) · 권한의 바닥과 천장 · 허용 버튼은 답이 아니다 · 불이 번지기 전에. ⚠️ 발표 원음은 한 마디도 캡션에 없다 — 발췌 자리 여섯 곳(약 2분 10초 — 영상의 21%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=Ivf6EyyEdTs
**Channel**: Tech Bridge · **Duration**: 10:20 · **Published**: 2026-12-08

> **게시일.** info.json `upload_date` **`20261208`**, `timestamp` 1796720438(= 2026-12-08 09:00:38 UTC = **2026-12-08 18:00 KST**), `availability`=`public`. 2026-12-02~12-21 회차가 전부 `claude` 로그인 만료로 실패해 **2026-12-22 회차(밀린 3주치)에서 받았다** — 게시 2주 뒤다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*An Anthropic engineer confessed on stage . That it's now impossible to review every single PR.*) 문장이 ko-orig와 같은 초에 맞물리며 화자를 3인칭(*He divides trust into four layers*)으로 부른다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **발표 원음은 한 글자도 잡히지 않았다.** 두 트랙 어디에도 CJ Avilla의 영어 문장이 없다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** 두 트랙 모두 여섯 곳: 00:08~00:15 · 00:40~01:13 · 01:30~02:05 · 06:33~07:01 · 07:38~07:49 · 09:48~10:04 — 합쳐 약 2분 10초 — 영상의 21%.
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: 첫 고백의 원음(00:08~00:15) · **비행기 좌석에서 시작하는 질문의 본문(00:40~01:13)** — 왜 조종사를 몰라도 편안한지 · 신뢰의 정의 뒤(01:30~02:05) · **바닥과 천장의 본문 중 천장을 정하는 방법(06:33~07:01)** · 관찰 층에서 *짧고 분명한* 그의 말(07:38~07:49 — 내레이션이 예고만 하고 캡션은 비어 있다) · 네 층 정리 뒤(09:48~10:04).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *엔트로픽* → Anthropic, *CJ 아빌라* → CJ Avilla(설명란), *린 저커* → Lynne Zucker(사회학자, 철자는 위키의 추정 — 캡션 · 설명란에 철자 없음), *오퍼스* → Opus, *러스트* → Rust, *세이프가 됩니다* → 세이프가드입니다(더빙 *safeguards*), *클라우드 매니지드 에이전트 · 매니지드 에이전트* → Claude Managed Agents, *클라우드 코드* → Claude Code, *클라우드 API 스킬* → Claude API 스킬(더빙 *cloud API skill*), *추론 후기기 · 후기* → 추론 훅(더빙 *inference hooks*), *오픈 텔레메트리* → OpenTelemetry, *센트리* → Sentry, *나지막 층* → 마지막 층, *내 층* → 네 층(더빙 *four layers*), *주고 있는지* → 쥐고 있는지(첫머리 *어떤 열쇠를 쥐고*), *su* → 수, *리뷰하는 건 불가능하다고고요* → 말 겹침 그대로.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① 4층의 넷째 이름 *테*(04:30) — 뒤(08:48)에서 *마지막 층은 대응* 이라 하므로 *대응* 으로 읽었으나, 더빙은 이 자리를 *Feedback* 으로 옮긴다. ② *도구가 도는 샌드박스와 앤시블 연결도*(06:08~06:10) — 더빙도 *Ansible connection* 이다. 어떤 연결인지(MCP 연결 등) 정하지 않았다. ③ 슬라이드 예시 규칙의 *묶기*(07:20~07:27, 07:49) — 승인 대기(*ask*)로 보이나 더빙은 *auto-block · manual · Always block* 으로 갈린다. 세 모드 이름(*매번 묶기 · 확인한 뒤 실행 · 그냥 실행*)은 캡션 그대로 둔다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(*Machine Trust — CJ Avilla, Anthropic (AI Engineer)*, `_uyN-ie7L9g`)와 슬라이드를 열지 않았다. 수치(1840~1920년 · 20년 단골 · 2004년 · 50 세션 · 2주 · 수천 개 세션)와 제품 기능(호스트 허용 목록 · 금고 · 출구 주입 · 추론 훅 · OpenTelemetry · 일괄 정지)은 내레이션이 옮긴 대로이고 대조하지 않았다.


## 설명란

에이전트가 하루에 쏟아내는 PR을 이제 사람이 하나하나 다 리뷰할 수는 없습니다. 다 검증할 수 없다면 결국 믿어야 합니다. 그렇다면 얼마나 믿어야 할까요?

앤트로픽의 CJ Avilla가 AI Engineer Code Summit에서 발표한 'Machine Trust'를 따라갑니다. 송장 PDF에 숨은 한 줄이 에이전트를 움직이는 시나리오, 사회가 낯선 사람을 믿게 된 방법, 그리고 에이전트 신뢰를 설계하는 네 층(모델 → 경계 → 관찰 → 대응)과 권한의 바닥·천장을 다룹니다.

타임라인
0:00 PR을 다 리뷰할 수 없다
0:29 조종사를 모르는데도 편안한 이유
2:41 송장 PDF에 숨은 한 줄
3:28 사람들은 이미 이 문제를 풀었다
4:23 1층 모델: 실력과 내 편
5:13 2층 경계: 딱 필요한 만큼만
6:17 바닥과 천장
7:29 3층 관찰: 허용 버튼은 답이 아니다
8:48 4층 대응: 불이 번지기 전에
9:37 다음 모델을 위한 신뢰

원본 발표
Machine Trust — CJ Avilla, Anthropic (AI Engineer)
https://www.youtube.com/watch?v=_uyN-ie7L9g

#AI에이전트 #코드리뷰 #AI보안 #Anthropic #AIEngineer

> info.json `tags`: AI Engineer · AI 에이전트 · Anthropic · CJ Avilla · Claude Code · Code Summit · PR 리뷰 · 신뢰 · 앤트로픽 · 에이전트 보안 · 코드 리뷰 · 클로드 코드 · 프롬프트 인젝션

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 발표 원음의 글자는 한 자도 없다)

[00:00] 엔트로픽 엔지니어가 무대에서
[00:01] 털어놨습니다. 이제 PR을 하나하나
[00:04] 다 리뷰하는 건 불가능하다고고요.
[00:15] 에이전트가 내놓는 결과물을 사람이 한
[00:17] 줄씩 다 감독하던 방식이 이제 더는
[00:19] 늘어나는 양을 따라가지 못한다는
[00:21] 겁니다.
[00:22] 다 확인할 수 없다면 에이전트를
[00:24] 어디까지 믿어야 할까요?
[00:26] 지금 내 에이전트는 어떤 열쇠를 쥐고
[00:28] 있을까요?
[00:30] 엔트로픽의 CJ 아빌라는 이 질문을
[00:32] 비행기 좌석에서 시작합니다.
[00:34] 우리는 조종사가 누군지도 모른 채
[00:36] 비행기에 앉아 이어폰을 꽂습니다.
[01:13] 그가 쓰는 신뢰의 정의는 따뜻하지
[01:15] 않습니다.
[01:16] 상대가 기대대로 해 줄 거라고
[01:18] 내가 다칠 수 있다는 걸 받아들이는
[01:20] 것.
[01:21] 그것도 상대를 지켜보거나 통제할 su
[01:23] 없는 상태에서요.
[01:24] 다칠 수 있어도 못 지켜봐도 맡기는
[01:27] 게 신뢰라는 겁니다.
[02:05] >> 슬라이드가 이걸 그림으로 보여줍니다.
[02:07] 사람이 벨트 옆에 서서 지나가는
[02:09] 변경을 하나씩 확인합니다. 다 봤으니
[02:11] 믿을 필요가 없었죠.
[02:13] 그런데 지금은 벨트가 너무
[02:14] 빨라졌습니다. 에이전트는 사람이
[02:17] 확인할 수 있는 것보다 더 많은 일을
[02:18] 합니다.
[02:19] 확인 못 하는 곳에서는 믿을 수밖에
[02:21] 없죠.
[02:22] 그래서 그는 확인할 수 있는 범위와
[02:24] 에이전트가 움직이는 범위 사이에 틈을
[02:26] 최대한 좁히자고 합니다.
[02:28] 아이에게 자전거를 가르칠 때를 떠올려
[02:30] 보라고 합니다.
[02:31] 뒤에서 안장에 잡아주다가 손을 놓는
[02:33] 순간부터가 신뢰입니다. 넘어질 수도
[02:35] 있죠.
[02:36] 그는 지금이 막 손을 놓기 직전
[02:38] 시스템을 설계할 수 있는 이른
[02:40] 시기라고 봅니다.
[02:42] 손을 놓으면 뭐가 잘못될 수
[02:43] 있을까요? 그는 여섯 가지를
[02:45] 꼽습니다.
[02:46] 프롬프트 주입, 키 탈취, 데이터
[02:48] 유출, 선 넘기, 과한 권한, 기록
[02:51] 없음.
[02:52] 그가 든 예를 따라가 보죠.
[02:54] 송장을 대조하는 에이전트가 있습니다.
[02:56] 거래처에서 PDF 송장이 들어오는데
[02:58] 그 안에 눈에 안 보이는 한 줄이
[03:00] 숨어 있습니다.
[03:01] 환경 변수와 비밀 키를 뒤지는 코드를
[03:03] 짜라는 지시입니다.
[03:05] 에이전트가 그 코드를 돌리고 찾은
[03:07] [음악] 키는 허용된 도메인에 거쳐
[03:09] 밖으로 나갑니다.
[03:10] 중간에 오류가 나도 에이전트는 다른
[03:12] 길을 찾아 일을 끝냅니다.
[03:14] 혹시 몰라 붙여준 MCP 서버와
[03:15] 도구도 몇 개 더 있고 무슨 일이
[03:17] 있었는지 기록은 없습니다.
[03:19] 여섯 가지 약점이 한 장 면에 다
[03:21] 들어있습니다. 그리고 이건 모델이
[03:23] 나빠서 생기는 일이 아닙니다.
[03:25] 모델 바깥에 시스템이 허술해서 생기는
[03:27] 일이죠. [음악]
[03:28] 사람들은 이 문제를 전에도
[03:30] 겪었습니다.
[03:31] 사회학자 린 저커는 1840년부터
[03:33] 1920년까지 신뢰가 어디서 나왔는지
[03:36] 연구했습니다.
[03:38] 처음에는 얼굴을 아는 사이에서
[03:39] 나왔습니다. 20년 단골 정육점이라면
[03:42] 지갑을 두고 와도 고기를 내줍니다.
[03:44] 내일 갚을 걸 아니까요.
[03:46] 다음은 공통점입니다. 같은 농구 팀,
[03:49] 같은 교회, 같은 동네. 그는 이
[03:51] 방식이 꽤 위험하다고 덧붙입니다.
[03:54] 그런데 사람들이 멀리 흩어져 살고
[03:56] 낯선 사람과 거래하게 되자 사회는
[03:58] 신뢰를 만들어냈습니다. 학위와 보험
[04:00] 같은 제도로요.
[04:02] 그는 지금이 그때와 같다고 말합니다.
[04:05] 사람이 다 감독하는 방식은 더 늘릴
[04:07] 수 없습니다.
[04:08] 대신 우리에겐 지켜볼 수 없는 사람을
[04:10] 믿는 장치가 이미 있습니다.
[04:13] 의사나 변호사, 부동산 중개인처럼
[04:15] 나보다 많이 아는 사람에게 돈과
[04:17] 정보를 맡길 때 감사인과 규제 기관,
[04:20] 면허 위원회와 보험이 그 신뢰를
[04:22] 받쳐줍니다.
[04:24] 에이전트에게도 이런 장치를 세우자는
[04:26] 게 그의 제안입니다.
[04:27] 신뢰를 4층으로 나눕니다. 모델,
[04:30] 경계, 관찰, 테.
[04:32] 핵심은 오른쪽 화살표입니다. 지켜보고
[04:35] 대응하며 모은 증거로 경계를 넓히거나
[04:37] 좁힙니다.
[04:38] 에이전트가 딱 알맞은 만큼의 신뢰
[04:40] 안에서 움직이도록 해요.
[04:42] 1층은 모델입니다.
[04:44] 사람을 믿을 때 우리는 세 가지를
[04:46] 봅니다. 수술을 해낼 실력이 있는지,
[04:48] 나를 위하는 마음이 있는지, 말한
[04:50] 대로 하는지.
[04:51] 모델로 옮기면 먼저 능력입니다.
[04:54] 능력은 들쭉날쭉합니다.
[04:56] 오퍼스에게 코드 베이스 전체를
[04:58] 러스트로 옮기는 일은 맡겨도 5분짜리
[05:00] 스탠드업 코미디는 안 맡긴다고 그는
[05:02] 농담합니다.
[05:03] 다음은 정렬.
[05:04] 내가 원하는 일을 하고 내가 정한 선
[05:06] 안에 머무는 지입니다.
[05:08] 프롬프트 주입을 막아 주는 것도
[05:09] 정렬이죠.
[05:10] 마지막은 오용을 막는 세이프가
[05:12] 됩니다.
[05:13] 둘째 층은 경계입니다.
[05:15] 원칙은 2004년에 자동화 연구에서
[05:18] 가져왔습니다.
[05:19] 더 큰 신뢰가 아니라 알맞은 신뢰를
[05:21] 설계하라.
[05:22] 딱 필요한 만큼, 그 이상은
[05:23] 아니게요.
[05:24] 너무 못 믿으면 도구도 맥락도 안
[05:27] 지워져서 에이전트가 일을 못 합니다.
[05:29] 너무 믿으면 기대하지 않은 일까지 해
[05:31] 버리고요.
[05:32] 그래서 위아래에서 [음악] 함께
[05:33] 조입니다.
[05:35] 엔트로픽의 에이전트 실행 서비스
[05:36] 클라우드 매니지드 에이전트에는 이걸
[05:38] 조이는 설정이 있습니다.
[05:40] 네트워크는 활짝 열지도 다 막지도
[05:42] 않고 필요한 호스트에만 엽니다.
[05:45] 키도 [음악] 내 키를 통째로 주지
[05:46] 않고 그 호스트에만 쓰는 좁은 키를
[05:49] 줍니다.
[05:50] API 키는 금고에 넣어 두고
[05:52] 에이전트 루프에도 샌드박스에도 주지
[05:54] 않습니다. 요청이 밖으로 나가는
[05:56] 출구에서만 키를 끼워 [음악]
[05:57] 넣습니다.
[05:59] 다만 슬라이드에 적힌 대로 장악당한
[06:01] 에이전트라도 쥐어 준 도구와 허용한
[06:03] 호스트는 여전히 쓸 수 있습니다.
[06:05] 그래서 경계가 좁아야 하죠.
[06:08] 도구가 도는 샌드박스와 앤시블 연결도
[06:10] 내 클라우드 안에 둘 수 있습니다.
[06:12] 결과는 엔트로픽쪽으로 가도 코드와
[06:14] 파일과 네트워크는 내 쪽에 머뭅니다.
[06:17] 그가 가장 힘주어 말한 생각은
[06:19] 에이전트마다 바닥과 천장을 하나씩
[06:21] 주자는 겁니다. 바닥은 기본
[06:23] 정책입니다. 어떤 에이전트든 갖고
[06:25] 시작하는 최소한이죠.
[06:27] 허용할 도메인과 경로, 실행 파일을
[06:29] YAML 파일 하나에 적습니다.
[07:01] 반대로 줄이기도 합니다. 어떤
[07:03] 에이전트가 같은 도메인을 계속
[07:05] 요청하면 승인해서 다음부터는 기본으로
[07:07] 넣어줍니다.
[07:09] 깃허브 권한을 줬는데 2주 동안 한
[07:11] 번도 안 썼다면 그 권한을 뺏어서
[07:13] 바닥쪽으로 되돌립니다.
[07:15] 이런 일은 상당 부분 자동으로 할 수
[07:17] 있다고 합니다.
[07:18] 슬라이드의 예시 규칙은 이렇습니다.
[07:20] 50 세션을 받는데 사람이 필요한
[07:22] 쪽이 없으면 묶기를 자동으로
[07:25] 사람이 필요한 세션이 하나라도 나오면
[07:27] 다시 묶기로
[07:29] 셋째 층은 관찰입니다. 에이전트가
[07:31] 정해진 선 안에서 움직이는지 지켜보는
[07:33] 거죠.
[07:34] 이 대목에서 그의 말은 짧고
[07:35] 분명합니다.
[07:49] 매번 묶기, 확인한 뒤 실행, 그냥
[07:51] 실행. 셋 중 그가 권하는 건 가운데
[07:53] 자동 모드입니다. 클라우드 코드를
[07:55] 써봤다면 익숙한 그 모드죠.
[07:58] 검사는 두 갈래입니다. 온라인 검사는
[08:00] 요청마다 실시간으로 돌며 호출을
[08:02] 막거나 멈춥니다. 오프라인 검사는
[08:04] 끝난 기록을 나중에 읽고 수상한
[08:06] 세션을 사람에게 올립니다.
[08:08] 기업용 클라우드에는 추론 후기기가
[08:09] 있습니다. 요청이 모델에 닿기 전에
[08:11] 내 서버로 웹훅을 보내줍니다. 카드
[08:13] 번호가 모델로 넘어가면 안 되는 금융
[08:15] 회사라면 여기서 걸러낼 수 있죠.
[08:18] 매니지드 에이전트에는 아직 이 후기가
[08:19] 없지만 도구 정책을 항상 묶기로 두고
[08:22] 내 코드가 승인이나 거절을 답하게
[08:24] 만들 수 있습니다. [음악]
[08:25] 오프라인 검사의 예도 공개했습니다.
[08:27] 에이전트가 원래 할 일을 정책으로
[08:29] 적어두고 몇 주 동안 쌓인 수천 개
[08:31] 세션을 하나씩 그 정책과 대조합니다.
[08:33] 선을 넘은 세션에 표시가 붙으면
[08:35] 사람이 보고 천장을 낮출지 경계를
[08:37] 바꿀지 정합니다.
[08:39] 오픈 텔레메트리 지원도 생겼습니다.
[08:41] 대시보드에서 목적지만 넣으면 추적
[08:43] 기록이 센트리 같은 기존 도구로 가고
[08:45] 이상한 일이 생기면 알림을 받을 수
[08:47] 있습니다.
[08:48] 나지막 층은 대응입니다. 건물에
[08:50] 불씨가 튀었을 때 물어야 할 건
[08:52] 하나입니다. 이 불이 어디까지
[08:54] 번질까?
[08:56] 벽이 없고 모든 에이전트가 키 하나를
[08:58] 같이 쓰고 [음악]
[08:59] 네트워크가 활짝 열려 있다면 불은
[09:01] 금세 번집니다.
[09:03] 벽이 있고 일찍 멈출 수 있으면 피해
[09:05] 범위가 작아지죠.
[09:07] 그래서 세 가지가 필요합니다. 먼저
[09:09] 멈추기. 돌고 있는 에이전트를 한
[09:11] 번에 멈출 수 있어야 합니다.
[09:13] 매니지드 에이전트는 복잡한 흐름도
[09:15] 멈췄다가 그 자리에서 이어갑니다.
[09:17] 다음은 키 회수 그리고 천장
[09:19] 낮추기입니다.
[09:21] 사람이 새 정책에 서명해서 네트워크를
[09:23] 전부 끊겠다고 정하면 [음악] 시스템
[09:25] 전체에 그대로 적용됩니다.
[09:28] 점검을 도와주는 명령도 있습니다.
[09:30] 클라우드 코드에서 클라우드 API
[09:31] 스킬로 매니지드 에이전트 세션을
[09:33] 검사하면 이것저것 읽고 보고서를 내
[09:36] 줍니다.
[09:37] 정리하면 내 층입니다. 모델이 일을
[09:39] 해낼 수 있는지 보고 경계를 정하고
[09:42] 선 안에 머무는지 따져보고 문제가
[09:44] 생기면 멈추고 경계를 바꿉니다.
[10:04] 처음에 고백으로 돌아가 보죠. PR을
[10:06] 다 볼 수 없다면 남은 길은 눈감고
[10:09] 믿는 게 아닙니다. 믿을 범위를
[10:11] 설계하는 겁니다.
[10:13] 내 에이전트가 어떤 키를 주고
[10:14] 있는지, 천장은 누가 정했는지
[10:17] 거기서부터 점검해 보시면 됩니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 무캡션 여섯 곳(약 2분 10초 — 영상의 21%))

[00:00] An Anthropic engineer confessed on stage
[00:02] . That it's now impossible to review
[00:05] every single PR.
[00:15] The approach of having humans supervise
[00:17] every line of an agent’s output can no
[00:19] longer keep up with the increasing
[00:21] volume.
[00:22] If we can't check everything, how much
[00:24] should we trust the agent?
[00:26] What keys is my agent currently holding
[00:28] ?
[00:30] Anthropic's CJ Avilla begins this
[00:31] question from an airplane seat.
[00:34] We sit on a plane and plug in our
[00:35] earphones without even knowing who the
[00:37] pilot is.
[01:13] His definition of trust isn't exactly
[01:15] warm.
[01:16] Accepting that you might get hurt,
[01:18] banking on the other party to act as
[01:20] expected. And doing so while unable to
[01:22] watch or control the other party. Trust
[01:24] means delegating even when you could get
[01:27] hurt and can't keep watch.
[02:05] >> A slide illustrates this.
[02:07] A person stands by a belt, checking
[02:09] every passing item one by one. Since
[02:11] they saw everything, there was no need
[02:12] for trust.
[02:13] But now, the belt has become too fast.
[02:16] Agents do far more work than a human can
[02:18] verify.
[02:19] Where we can't verify, we have no choice
[02:21] but to trust.
[02:22] So, he suggests narrowing the gap
[02:24] between the scope of verification and
[02:26] the agent's range of action.
[02:28] He asks us to think about teaching a
[02:30] child to ride a bike.
[02:31] Holding the saddle from behind, the
[02:33] moment you let go is when trust begins.
[02:35] They might fall, of course.
[02:37] He believes this is an early stage where
[02:38] we can design systems just before
[02:40] letting go.
[02:42] What could go wrong once we let go? He
[02:44] identifies six things.
[02:46] Prompt injection, key theft, data
[02:48] leakage, overstepping, excessive
[02:50] permissions, and no logging.
[02:52] Let's follow his example.
[02:54] There is an agent that reconciles
[02:55] invoices.
[02:56] A PDF invoice arrives from a client, and
[02:58] hidden inside is an invisible line of
[03:00] code.
[03:01] It’s an instruction to write code that
[03:03] rummages through environment variables
[03:04] and secret keys.
[03:05] The agent runs that code, and the found
[03:07] keys are sent out through an allowed
[03:09] domain.
[03:10] Even if an error occurs midway, the
[03:11] agent finds another way to finish the
[03:13] job.
[03:14] There are a few extra MCP servers and
[03:15] tools attached just in case, and there
[03:17] is no record of what happened.
[03:19] All six weaknesses are contained in one
[03:21] scenario. And this doesn't happen
[03:23] because the model is bad.
[03:25] It happens because the system outside
[03:26] the model is flimsy.
[03:28] People have faced this problem before.
[03:31] Sociologist Lynne Zucker studied where
[03:34] trust came from between 1840 and 1920.
[03:38] At first, it came from people who knew
[03:39] each other's faces. If you're a regular
[03:41] at a butcher shop for 20 years, they'll
[03:42] give you meat even if you leave your
[03:43] wallet behind. Because they know you'll
[03:45] pay tomorrow.
[03:46] Here are the commonalities. Same
[03:48] basketball team, same church, same
[03:49] neighborhood. He adds that this approach
[03:52] is quite dangerous.
[03:54] But as people spread out and began
[03:56] trading with strangers, society created
[03:58] trust.
[04:00] Through systems like degrees and
[04:01] insurance.
[04:02] He says that now is just like back then
[04:04] .
[04:05] The method of human oversight cannot be
[04:06] scaled any further.
[04:08] Instead, we already have mechanisms to
[04:10] trust those we cannot watch.
[04:13] When we entrust our money and
[04:14] information to someone who knows more
[04:16] than we do, like a doctor, lawyer, or
[04:18] real estate agent, auditors, regulators
[04:20] , licensing boards, and insurance back
[04:22] that trust.
[04:24] His proposal is to build these same
[04:26] mechanisms for agents.
[04:27] He divides trust into four layers. Model
[04:29] , Boundary, Observation, and Feedback.
[04:32] The key is the arrow on the right.
[04:34] By observing, responding, and gathering
[04:36] evidence, we widen or narrow the
[04:37] boundaries.
[04:38] We ensure the agent operates within just
[04:40] the right amount of trust.
[04:42] The first layer is the model.
[04:44] When we trust people, we look at three
[04:46] things.
[04:46] Do they have the skill to perform
[04:48] surgery, do they have my best interests
[04:49] at heart, and do they do what they say?
[04:51] Translating this to models, first is
[04:53] capability.
[04:54] Capabilities can be uneven.
[04:56] He jokes that he would trust Opus to
[04:58] port an entire codebase to Rust, but not
[05:00] to perform a five-minute stand-up comedy
[05:02] set.
[05:03] Next is alignment.
[05:04] Does it do what I want and stay within
[05:06] the lines I have drawn?
[05:08] Preventing prompt injection is also part
[05:09] of alignment.
[05:10] The last is safeguards to prevent misuse
[05:12] .
[05:13] The second layer is the boundary.
[05:15] The principle is taken from automation
[05:17] research in 2004.
[05:19] Design for calibrated trust, not greater
[05:21] trust.
[05:22] Just as much as needed, and no more.
[05:24] If you trust too little, no tools or
[05:26] context are provided, and the agent
[05:28] cannot work.
[05:29] If you trust too much, it ends up doing
[05:31] things you didn't expect.
[05:32] So, we tighten it from both the top and
[05:34] bottom.
[05:35] Anthropic's agent execution service,
[05:37] Managed Agents, has settings to tighten
[05:39] this.
[05:40] The network is neither wide open nor
[05:42] completely blocked; it is opened only to
[05:43] necessary hosts.
[05:45] Keys are not given in full; we provide
[05:47] limited keys used only for those
[05:48] specific hosts.
[05:50] API keys are kept in a vault and never
[05:52] given to the agent loop or the sandbox.
[05:55] The key is inserted only at the exit
[05:56] point where the request goes out.
[05:59] However, as noted on the slide, even a
[06:01] compromised agent can still use the
[06:03] tools and allowed hosts provided to it.
[06:05] That is why the boundaries must be
[06:06] narrow.
[06:08] The sandbox where tools run and the
[06:09] Ansible connection can also be kept
[06:11] within my own cloud.
[06:12] Even if the results go to Anthropic, the
[06:14] code, files, and network remain on my
[06:16] side.
[06:17] The idea he emphasized most is to give
[06:20] every agent a floor and a ceiling.
[06:22] The floor is the base policy. It is the
[06:24] minimum requirement that every agent
[06:26] starts with.
[06:27] You write the allowed domains, paths,
[06:29] and executables in a single YAML file.
[07:01] You can also reduce them conversely. If
[07:03] an agent repeatedly requests the same
[07:05] domain, you approve it and add it to the
[07:07] base settings from then on.
[07:09] If you granted GitHub access but it
[07:10] wasn't used for two weeks, you revoke
[07:12] that permission and return it to the
[07:14] floor level.
[07:15] He says much of this can be done
[07:16] automatically.
[07:18] The example rule on the slide is as
[07:19] follows.
[07:20] If you receive 50 sessions and none
[07:23] require human intervention, set to
[07:25] auto-block; if even one session needs a
[07:27] human, set to manual; the third layer is
[07:30] observation. It involves monitoring
[07:31] whether the agent is moving within the
[07:33] set boundaries.
[07:34] At this point, his words are brief and
[07:36] clear.
[07:49] Always block, confirm before execution,
[07:50] or execute directly. Of the three, the
[07:52] one he recommends is the middle,
[07:54] automatic mode. It's a familiar mode if
[07:56] you have used Cloud Code.
[07:57] Inspection is divided into two branches
[07:59] . Online inspection runs in real-time
[08:01] per request to block or stop calls.
[08:03] Offline inspection reads finished logs
[08:05] later and flags suspicious sessions to
[08:07] humans.
[08:08] Enterprise cloud platforms have
[08:09] inference hooks. It sends a webhook to
[08:11] my server before the request reaches the
[08:13] model. If you are a financial company
[08:14] where card numbers should not reach the
[08:16] model, you can filter them out here.
[08:18] Managed agents don't have this hook yet
[08:20] , but you can set tool policies to
[08:21] always block and make your code respond
[08:23] with approval or denial.
[08:25] He also revealed an example of offline
[08:27] inspection. You write down what the
[08:28] agent is supposed to do as a policy and
[08:30] compare thousands of sessions
[08:31] accumulated over several weeks against
[08:32] that policy.
[08:34] When a session that crosses the line is
[08:35] flagged, a human reviews it and decides
[08:36] whether to lower the ceiling or change
[08:38] the boundary.
[08:39] OpenTelemetry support has also been
[08:41] added. By entering the destination in
[08:42] the dashboard, trace logs go to existing
[08:44] tools like Sentry, and you can get
[08:46] notified if anything strange happens.
[08:48] The last layer is response. When a spark
[08:51] hits a building, there is only one
[08:52] question to ask. How far will this fire
[08:54] spread?
[08:56] If there are no walls, every agent uses
[08:58] the same key, and the network is wide
[09:00] open, the fire spreads quickly.
[09:03] If there are walls and you can stop it
[09:04] early, the scope of damage becomes
[09:05] smaller.
[09:07] Therefore, three things are necessary.
[09:08] First, stopping. You must be able to
[09:11] stop running agents at once.
[09:13] Managed agents can even pause complex
[09:15] flows and resume them from that point.
[09:17] Next are key revocation and lowering the
[09:19] ceiling.
[09:21] Once a human signs a new policy to cut
[09:23] off the entire network, it is applied
[09:25] across the whole system.
[09:28] There are also commands that help with
[09:29] inspections.
[09:30] If you examine a managed agent session
[09:32] using the cloud API skill in Cloud Code
[09:33] , it reads through various things and
[09:35] generates a report.
[09:37] In summary, there are four layers.
[09:39] Check if the model can handle the task,
[09:41] set boundaries, ensure it stays within
[09:43] those lines, and if issues arise, stop
[09:44] and adjust the boundaries.
[10:04] Let's go back to the initial confession
[10:05] . If you cannot review all PRs, the
[10:07] remaining path is not to close your eyes
[10:09] and trust.
[10:10] It is to design the scope of trust.
[10:13] Check what keys your agent is providing
[10:15] and who set the ceiling; you can start
[10:17] your inspection there.
