---
title: "AI에 회사 시스템을 전부 연결하면 안 되는 이유 | George Fraser"
type: video
source: https://www.youtube.com/watch?v=3SD5XFUoA0o
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 11:39
published: 2026-12-02
created: 2026-12-22
description: "Tech Bridge 한국어 해설 11:39, 공식 챕터 10, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Fivetran CEO George Fraser의 AI Engineer Code Summit 발표를 따라간다 — 원천 시스템마다 MCP를 꽂는 안티패턴 · BI는 죽었다 · Ramp · Stripe · DoorDash · OpenAI · Anthropic의 사내 데이터 에이전트 · 웨어하우스와 dbt 모델 · 데이터베이스 안의 AGENTS 스키마 · 같은 DB의 벡터 인덱스 · 5시간 만에 만든 F1 분석 에이전트. ⚠️ 발표 원음은 캡션에 없다 — 발췌 자리 여섯 곳(약 2분 52초 — 영상의 25%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=3SD5XFUoA0o
**Channel**: Tech Bridge · **Duration**: 11:39 · **Published**: 2026-12-02

> **게시일.** info.json `upload_date` **`20261202`**, `timestamp` 1796248820(= 2026-12-02 22:00:20 UTC = **2026-12-03 07:00 KST**), `availability`=`public`. 2026-12-22 회차에서 받았다 — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주치가 밀렸고, 이 편은 그 백로그의 하나다(게시 약 19일 뒤). `upload_date`는 UTC 기준이라 KST 게시일(12-03)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified` — 앞선 회차의 `variant=gemini` 와 이름이 다르다) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*Have you connected Salesforce, Jira, and Slack just to ask AI about your company data?*) 문장이 ko-orig와 같은 초에 맞물리며 화자를 3인칭(*he says*)으로 부른다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **발표 원음은 한 글자도 잡히지 않았다.** 두 트랙 어디에도 George Fraser의 영어 문장이 없다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 여섯 곳: 02:33~03:11 · 03:36~04:07 · 04:54~05:23 · 06:14~06:24 · 09:17~09:52 · 10:37~11:06 — 합쳐 약 2분 52초 — 영상의 25%. ko-orig는 같은 자리에 `[음악]` 표시가 끼어 경계가 조금 다르게 잡힌다(아홉 곳). 06:06~06:11에도 짧은 빈 곳이 있어 *데이터베이스는 …* 쪽 설명은 *정반대입니다.*(06:11) 한 마디만 남았다.
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: **원천 시스템 MCP가 안 되는 첫 번째 까닭(02:33~03:11)** — 내레이션은 그 뒤에 *슬라이드의 나머지 두 줄* 을 옮긴다 · 웨어하우스 대비 뒤(03:36~04:07) · 그냥 붙여 본 실험 뒤(04:54~05:23) · 데이터베이스의 장단점(06:06~06:24) · 긴 쿼리를 보여 주는 자리(09:17~09:52) · *모델이 똑똑해질수록* 뒤(10:37~11:06).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *파이브트렌 · 파이브트랜* → Fivetran(설명란 · tags), *조지 프레이저* → George Fraser, *디비티 랩스 · 디비티 · DBT* → dbt Labs · dbt(설명란 · tags), *세일즈포스 · 지라 · 슬랙* → Salesforce · Jira · Slack, *램프 · 스트라이프 · 도어대시* → Ramp · Stripe · DoorDash(설명란 챕터), *엔트로픽* → Anthropic, *클라우드* → Claude(더빙), *운다고* → 묻는다고(문맥), *스노우플레이크* → Snowflake, *빅쿼리* → BigQuery(tags), *로커* → Looker(더빙), *에이전트.md* → AGENTS.md, *바치고* → 받치고, *재미나이 · 제미나이 엔터프라이즈* → Gemini · Gemini Enterprise(tags), *코덱스* → Codex, *오픈 F1* → OpenF1, *컬렉터* → 커넥터(문맥), *랜스 스트롤 · 세르히오 페레스 · 샤를 르클레르* → Lance Stroll · Sergio Pérez · Charles Leclerc, *A 전체 스키마* → AGENTS 스키마(설명란 · 챕터 제목 — 더빙은 *entire schema* 로 잘못 옮긴다), *새 손님이 셈* → 새 손님인 셈, *바르셀로나의* → 바르셀로나를.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *맥락이 곧 영어나라*(00:38) — 더빙 *Context is everything.* *맥락이 곧 왕이다* 쪽으로 읽힐 만하나 정하지 못했다. ② *이후에 사람이 붙어 설명합니다*(02:28~02:30) — 더빙 *Later, a person adds an explanation.* 무캡션 발췌로 넘어가는 말로 보이나 뜻을 정하지 못했다. ③ *새로 알린도 있습니다*(02:04) — 더빙 *There is also something new.* ④ *그리고 회사에 모델링 합니다*(01:59) — *회사에 맞게* 쯤이 빠진 것으로 보인다(더빙 *model it for the company*). ⑤ Stripe *카이* · DoorDash *베라* 의 철자 — 캡션 · 설명란 어디에도 없다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(AI Engineer, `sMkeP2FQWbc`) · Fivetran 문서 *Agents Schema* · 데모 저장소 `fivetran/f1-demo` 를 열지 않았다. 발화에는 행사 이름이 없고 *AI Engineer Code Summit* 은 설명란의 표기다. 수치(10년 · 반년 · 1,000개 · 다섯 시간 = 두 시간 + 세 시간 · 테이블 30개 · 여섯 경기 평균 3.5 계단)는 내레이션이 옮긴 대로이고 대조하지 않았다.


## 설명란

AI에게 회사 데이터를 물어보려고 세일즈포스, 지라, 슬랙을 MCP로 전부 연결하면 될까요? 데이터 회사 Fivetran의 CEO George Fraser는 AI Engineer Code Summit 발표에서 이 방식을 '안티 패턴'이라고 부릅니다. 대신 데이터 팀이 이미 만들어 둔 웨어하우스와 dbt 모델 위에 AI를 붙이고, 데이터베이스 안의 AGENTS 스키마로 지도를 주라고 말합니다. 5시간 만에 만든 F1 분석 에이전트 데모까지 정리했습니다.

00:00 다 연결하지 마라
00:23 BI는 죽었다, 데이터 팀의 새 일
01:08 Ramp·Stripe·DoorDash·OpenAI·Anthropic의 공통점
02:09 MCP로 다 붙이면 안 되는 이유
04:07 Fivetran은 이렇게 쓴다
04:44 지도는 데이터베이스 안에: AGENTS 스키마
06:31 비정형 데이터도 같은 DB에
06:57 5시간 만에 만든 F1 분석가
08:48 가장 발전한 드라이버는?
10:26 데이터 팀이 맥락을 맡아라

참고
- 원본 발표: The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran (AI Engineer) https://www.youtube.com/watch?v=sMkeP2FQWbc
- Fivetran 문서, Agents Schema: https://fivetran.com/docs/context-layer/agents-schema
- 데모 저장소: https://github.com/fivetran/f1-demo

#AI에이전트 #MCP #데이터엔지니어링 #Fivetran #dbt

> info.json `tags`: AGENTS 스키마 · AI Engineer · AI 에이전트 · BigQuery · Fivetran · Gemini · George Fraser · MCP · dbt · 데이터 웨어하우스 · 데이터 팀 · 컨텍스트

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 발표 원음의 글자는 한 자도 없다)

[00:00] AI에게 회사 데이터를 물으려고
[00:02] 세일즈포스 지라 슬랙을 전부
[00:03] 연결하셨나요?
[00:05] 데이터 회사 파이브트렌의 CEO는
[00:07] 이걸 안티패턴이라고 부릅니다. 좋은
[00:09] 생각 같지만 실제로 해 보면
[00:10] 실패한다는 겁니다.
[00:11] 그런데 램프, 스트라이프, 도어대시,
[00:14] 그리고 오픈 AI와 엔트로픽은 이미
[00:16] 다른 길로 사내 데이터 에이전트를
[00:17] 만들었습니다.
[00:18] 그럼 AI에게 회사에 맥락은 어디서
[00:20] 줘야 할까요? 답은 이미 회사 안에
[00:22] 있었습니다.
[00:24] 발표자는 조지 프레이저. 회사 곳곳에
[00:26] 데이터를 한 곳으로 옮겨 주는
[00:27] 파이브트렌의 CEO입니다.
[00:29] 올해 데이터 정리 도구를 만드는
[00:31] 디비티 랩스와 한 식구가 됐고 이
[00:33] 일만 10년 넘게 해 왔습니다.
[00:35] 그가 첫 슬라이드에 쓰는 문장은
[00:36] 이렇습니다. 비즈니스 인텔리전스는
[00:38] 죽었다. 맥락이 곧 영어나라.
[00:41] SQL을 짜고 차트를 그리는 일은
[00:43] 이제 AI가 잘합니다. 사람이 만들던
[00:45] 대시보드를 AI가 만들고 금방 만드니
[00:47] 짧게 쓰고 버리는 대시보드도 늘어날
[00:49] 거라고 봅니다. 그래서 데이터 팀의
[00:51] 새 일은 AI의 맥락을 이어 주는
[00:53] 것이라고 말합니다.
[00:55] 세일즈 팀장이 클라우드나 챗
[00:57] GPT에게 이렇게 운다고 해 보죠.
[00:58] 파이프라인 전환율을 올릴 아이디어 세
[01:00] 개만 줘. 그는 이런 열린 질문을
[01:03] 오히려 권하라고 합니다. 문제는 그
[01:05] AI가 근거 있는 좋은 답 낼 수
[01:07] 있느냐입니다.
[01:08] 지난 반년 사이 앞서가는 회사들에서
[01:10] 같은 패턴이 보이기 시작했습니다.
[01:12] 법인카드 회사 램프는 작년부턴
[01:14] 에이전트 데이터 분석가를
[01:15] 만들었습니다.
[01:16] 디비티로 정리해 스노우플레이크에 쌓아
[01:18] 두던 데이터에 붙였습니다.
[01:19] 스트라이프는 카이, 도어대시는
[01:21] 베라라는 이름으로 같은 일을
[01:22] 했습니다. 둘 다 정리된 사내
[01:24] 데이터에 AI를 붙인 겁니다.
[01:26] AI 연구소도 마찬가지입니다. 오픈
[01:28] AI와 엔트로픽 모두 사내 데이터
[01:30] 에이전트를 만들었고 그 방법을
[01:31] 블로그에 공개했습니다.
[01:33] 이 회사들은 사람에게 보고서를 만들어
[01:35] 주던 바로 그 데이터 스택을
[01:36] AI에게도 그대로 씁니다.
[01:38] 업무 시스템의 데이터를 웨어하우스로
[01:39] 모으고 그 위에 BI 도구를 붙이던
[01:41] 자리에 이제 AI 에이전트도
[01:43] 붙입니다.
[01:44] AI는 데이터 스택의 새 손님이
[01:45] 셈입니다.
[01:46] 왜 이게 잘 통할까요? 그는 AI가
[01:49] 생각보다 사람을 많이 닮았다고
[01:50] 말합니다. 사람이 쓰기 좋은 데이터가
[01:52] AI에게도 쓰기 좋습니다.
[01:54] 여러 시스템의 데이터를 한
[01:55] 데이터베이스에 모아야 시스템을
[01:57] 넘나들며 조인할 수 있습니다. 그리고
[01:59] 회사에 모델링 합니다.
[02:00] 모델링은 지저분한 원본을 단순하게
[02:02] 보여주는 일입니다.
[02:04] 새로 알린도 있습니다. 비정형
[02:05] 데이터입니다.
[02:06] AI는 고객 통화 녹취 1,000개도
[02:08] 읽어내니까요.
[02:09] 그럼 하지 말아야 할 건 뭘까요?
[02:11] 앞에 회사들 누구도 하지 않은
[02:13] 방식입니다.
[02:14] MCP는 AI의 외부 도구를 꽂는
[02:16] 연결 규격인데 AI 비서에 세일즈포스
[02:19] MCP, 지라 MCP, 슬랙 MCP를
[02:21] 하나씩 꽂는 거죠.
[02:22] 세일즈포스 데이터가 궁금하면
[02:24] 세일즈포스 커넥터에 붙이면 될 것
[02:25] 같습니다.
[02:26] 그는 이게 직관에 어긋나지만 잘 안
[02:28] 된다고 말합니다. 이후에 사람이 붙어
[02:30] 설명합니다.
[02:53] [음악]
[03:11] 슬라이드의 나머지 두 줄도 같은
[03:12] 얘기입니다. 질의 언어가
[03:13] 형편없습니다.
[03:15] 세일즈포스는 SOQL이라는 자기만의
[03:17] SQL 방언을 쓰고 지라의 JQL은
[03:19] 방언 축에도 못 낀다고 그는
[03:20] 농담합니다.
[03:22] 슬랙은 검색창에 단어를 치는 게
[03:23] 전부고요.
[03:24] 그리고 시스템이 다 따로라 서로
[03:26] 조인할 수가 없습니다.
[03:27] 반면 웨어하우스의 데이터는 회사
[03:29] 규칙에 맞게 이미 정리되어 있습니다.
[03:31] 웨어하우스는 원래 그러려고 만든
[03:32] 곳입니다.
[04:07] >> 파이브트랜은 몇년째 이렇게 씁니다.
[04:09] [음악] 슬랙에는 데이터 봇이 있고
[04:11] 클라우드를 바로 연결해 묶기도
[04:12] 합니다.
[04:13] 고객 문의에 스스로 답하는 지원
[04:15] 에이전트도 있습니다.
[04:16] 셋 다 같은 MCP 서버를 거쳐 같은
[04:18] 빅쿼리 웨어하우스에 붙습니다.
[04:20] 원래 BI를 위해 만든 데이터 스택이
[04:22] 지금은 자율 지원 에이전트까지 바치고
[04:24] 있습니다.
[04:25] 그는 MCP 자체를 탓한 게 아니라고
[04:27] 짚습니다. MCP는 도구를 잇는
[04:29] 규약일 뿐이고 문제는 그 뒤에 붙은
[04:31] 도구들이었다는 겁니다.
[04:33] 웨어하우스 안에는 10년 동안 조금씩
[04:35] 키워온 거대한 DBT 모델이
[04:36] 있습니다. 여기에 두 가지가 더
[04:38] 필요합니다.
[04:39] 비정형 [목을 가다듬음] 데이터를
[04:40] 끌어들이는 것, 그리고 에이전트에게
[04:42] 데이터베이스 지도를 주는 것.
[04:44] 그럼 에이전트를 데이터베이스에 그냥
[04:46] 붙이고 알아서 둘러보라고 하면
[04:47] 될까요?
[04:48] 그냥 해봤더니 좋은 답이 안 나왔다고
[04:50] 합니다. 반년 전보다는 나아졌지만요.
[05:03] [음악]
[05:23] 그래서 내놓은 게 에이전트
[05:24] 스키마입니다.
[05:25] 그는 세상에서 가장 단순한 표준,
[05:27] 데이터베이스판 에이전트.md라고
[05:29] 소개합니다.
[05:30] 파이브트랜 문서에는 웨어하우스 안에서
[05:32] AI 에이전트가 데이터를 찾아가게
[05:33] 돕는 지도라고 적혀 있습니다.
[05:35] 데이터베이스에 에이전트라는 스키마를
[05:37] 하나 만들고 그 안에 루트라는
[05:39] 테이블을 둡니다.
[05:40] 루트에는 나머지 테이블을 설명하는
[05:42] 마크다운 글이 한 칸씩 들어갑니다.
[05:44] 그 아래 테이블은 회사마다 다릅니다.
[05:46] 이번 데모에서는 테이블 설명, 컬럼
[05:48] 설명, 조인 방법 이렇게 셋입니다.
[05:50] 파이브트랜 실제 운영 데이터베이스에는
[05:52] 로커의 모델 정보를 넣어놨다고
[05:54] 합니다. 그는 에이전트와
[05:55] 데이터베이스가 서로의 장단점을 정확히
[05:57] 뒤집어 놓은 짝이라고 말합니다.
[05:59] 에이전트는 열린 질문을 해석하고 여러
[06:01] 출처를 엮고 결과를 쉬운 말로
[06:03] 설명합니다.
[06:04] 다른 소프트웨어는 못하던 일입니다.
[06:11] 정반대입니다.
[06:24] 그러니 회사 데이터도 그 데이터의
[06:26] 지도도 데이터베이스에 넣어두면
[06:27] 됩니다.
[06:28] 모던 데이터 스택을 쓰는 회사라면
[06:30] 새로 살 것도 없습니다.
[06:32] 하나 남은 건 비정형 데이터입니다.
[06:34] 대시보드는 긴 글을 다룰 수 없어서
[06:36] 분석에서는 보통 제쳐뒀습니다.
[06:38] 이제는 에이전트가 직접 읽습니다.
[06:40] 검색만 되게 만들면 됩니다.
[06:42] 여기서도 그는 따로 벡터
[06:43] 데이터베이스를 살 필요가 없다고
[06:45] 합니다.
[06:46] 주요 데이터 플랫폼이 이미 벡터
[06:47] 인덱스를 내장하고 있어서입니다.
[06:49] 조금 더 나은 전용 제품이 더라도
[06:52] 모든 게 한 데이터베이스에 있어야
[06:53] 의미 검색과 일반 조건을 섞은
[06:55] 하이브리드 쿼리를 쓸 수 있다는
[06:56] 겁니다.
[06:58] 이제 직접 만들어 봅니다. 사내
[07:00] 데이터는 설명이 길어지니 그는 F1
[07:02] 데이터를 골랐습니다.
[07:03] 공개 데이터 포털 오픈 F1에는 랩
[07:06] 기록부터 매 순간 차량 위치를 담은
[07:08] 텔레메트리까지 있습니다.
[07:10] 비정형 데이터도 있습니다. [음악]
[07:11] F1 웹사이트의 규정과 용어 집,
[07:13] 경기 뒤 기자 회견 녹취입니다.
[07:16] 그는 긴 텍스트도 데이터베이스에 그냥
[07:18] 넣으면 된다고 말합니다. 1975년에
[07:20] 오라클을 쓰는 게 아니라면요.
[07:22] 전체 구조는 이렇습니다. 파이브트랜
[07:24] 커넥터 두 개가 오픈 F1 API와
[07:27] 문서를 가져옵니다.
[07:28] 이 커넥터는 그의 말로는 친구
[07:30] 코덱스, 그러니까 AI 코딩
[07:31] 에이전트가 짰습니다.
[07:33] 데이터는 [음악] 빅쿼리에 쌓이고
[07:35] DBT가 정리합니다.
[07:36] 한쪽은 정규화 모델과 에이전트
[07:38] 맥락으로, 다른 쪽은 글을 잘게 나눠
[07:40] 임베딩과 검색 인덱스로 갑니다.
[07:43] 맨 끝에 F1 분석 에이전트는
[07:44] 재미나이로 만들었습니다. 시스템
[07:46] 프롬프트는 아주 짧습니다.
[07:48] 에이전트 루트를 보면 나머지는 다
[07:50] 나온다는 게 거의 전부입니다.
[07:52] 그래서 데이터가 바뀌어도 에이전트가
[07:53] 알아서 따라갑니다.
[07:55] 에이전트가 쓰는 쿼리는 이런
[07:56] 모양입니다. 질문은 2025년 경기
[07:59] 뒤 인터뷰에서 타이어 마모를 말한
[08:00] 대목입니다.
[08:02] 위쪽은 벡터 검색으로 주제를 잡고
[08:04] 아래쪽은 경기 뒤 기자 회견
[08:05] 2025년이라는 조건으로 겁니다.
[08:08] 의미 검색과 조건이 섞인 질문은
[08:09] 흔합니다.
[08:10] 모든 데이터가 한 데이터베이스에
[08:12] 있으니 쿼리 하나로 끝납니다.
[08:14] 표로 보면 세 층입니다.
[08:16] 컬렉터가 가져온 원본, 디비티가
[08:17] 정리한 정규화 층, 그리고 에이전트
[08:19] 층.
[08:20] 에이전트에는 테이블 설명, 컬럼
[08:22] 설명, 조인 방법 이 세 표만
[08:24] 있습니다.
[08:25] 그는 이것만 알려줘도 꽤 멀리 간다고
[08:26] 말합니다.
[08:27] 얼마나 줘야 가장 좋은지는 아직 실험
[08:29] 중이지만 많이 필요하지는 않다고
[08:31] 해요.
[08:32] 걸린 시간은 사람 기준 다섯 시간
[08:33] 정도입니다. 두 시간은 코드를 거의
[08:35] 보지 않고 만들었고 발표를 한번 한
[08:38] 뒤 코드를 열어보고는 구조를 손보는데
[08:39] 세 시간을 더 썼다고 합니다.
[08:41] 파이브트랜, 디비티, 빅쿼리,
[08:43] 제미나이 엔터프라이즈. 어느 것도
[08:45] 독점 기술이 아니고 조합하는 패턴일
[08:47] 뿐이라는 겁니다.
[08:49] 그가 에이전트에게 묻습니다.
[08:51] 올해 가장 많이 발전한 드라이버는
[08:52] 누구야?
[08:53] 에이전트는 먼저 에이전트 스키마를
[08:55] 읽고 정규화 층의 테이블 30개가
[08:57] 무엇인지 파악합니다.
[08:59] 그러고는 되묻습니다. 발전을 어떻게
[09:01] 잴까요? 포인트 증가, 순위 상승,
[09:03] 출발보다 몇 계단 올라왔는지, 평균
[09:05] [음악] 완주 순위.
[09:07] 그는 출발 대비 올라온 순위를
[09:08] 골랐습니다.
[09:09] 이번엔 조인이 줄줄이 붙은 긴 쿼리가
[09:11] 나옵니다. [음악]
[09:12] 사람 분석가가 쓰는 쿼리와 꽤
[09:13] 닮았다고 그는 말합니다.
[09:51] 답을 자세히 보면 2026년 시즌
[09:54] 랜스 스트롤이 여섯 경기에서 평균
[09:56] 3.5 계단을 끌어올렸고 세르히오
[09:58] 페레스가 [음악] 뒤를 이었습니다.
[10:00] 표 맨 위 선수는 한 경기만
[10:01] 뛰었습니다. 그래서 에이전트는 꾸준히
[10:03] 뛴 선수 가운데서 골랐다는 단서를
[10:05] 붙였습니다.
[10:06] 이번 시즌 가장 어려운 코너도
[10:07] 물었습니다. 에이전트는 기자 회견
[10:09] 녹취를 근거로 모나코, 몬트리올,
[10:12] 바르셀로나의 골랐습니다. 표에는
[10:14] 그렇게 말한 선수와 원문 녹취
[10:15] 링크까지 붙었고 객관적 순위가 아니라
[10:17] 선수들의 말이라는 단서도 달았습니다.
[10:20] 가장 잘생긴 드라이버도 물었답니다.
[10:22] 처음엔 답을 거부하다가 한참 조르니
[10:24] 샤를 르클레르라고 했다고요.
[10:26] 그는 이 방식이 모델이 똑똑해질수록
[10:28] 더 잘 통한다고 말합니다.
[10:30] 정교하게 꾸민 맥락 도구로 모델을
[10:32] 묶어두는 대신 모델에게 판단을 맡기기
[10:34] 때문입니다.
[10:49] [음악]
[11:06] 처음에 질문으로 돌아가보죠. 세일즈
[11:08] 팀장이 AI에게 전환율을 올릴
[11:10] 아이디어 세 개를 묻습니다.
[11:12] 좋은 답이 나오려면 세일즈포스,
[11:14] 지라, 슬랙을 하나씩 꽂을 게 아니라
[11:16] 데이터 팀이 정리해 둔 웨어하우스와
[11:18] 그 지도가 있어야 합니다.
[11:20] 정리하면 셋입니다. 원천 시스템마다
[11:22] MCP를 꽂지 말고 이미 있는
[11:24] 웨어하우스에 붙인다. 데이터베이스
[11:26] 안에 A 전체 스키마로 지도를
[11:28] 넣는다. 비정형 데이터도 같은
[11:30] 데이터베이스에서 벡터 인덱스로
[11:32] 찾는다.
[11:33] 대시보드를 만들던 데이터 팀의 일이
[11:35] 이제 AI에게 맥락을 주는 일로
[11:37] 바뀌고 있습니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 무캡션 여섯 곳(약 2분 52초 — 영상의 25%))

[00:00] Have you connected Salesforce, Jira, and
[00:02] Slack just to ask AI about your company
[00:04] data?
[00:05] The CEO of data company Fivetran calls
[00:07] this an anti-pattern. It seems like a
[00:09] good idea, but he says it actually leads
[00:10] to failure.
[00:11] Yet Ramp, Stripe, DoorDash, and even
[00:13] OpenAI and Anthropic have taken a
[00:15] different path to build internal data
[00:17] agents.
[00:18] So, where should you provide the company
[00:20] context to the AI? The answer was
[00:22] already within the company.
[00:24] The speaker is George Fraser. He is the
[00:26] CEO of Fivetran, which consolidates data
[00:27] from across the company into one place.
[00:29] This year, they became one with dbt Labs
[00:31] , a maker of data transformation tools,
[00:32] and he has done this work for over 10
[00:34] years.
[00:35] The sentence he uses on his first slide
[00:36] is as follows. Business Intelligence is
[00:39] dead. Context is everything.
[00:41] AI is now good at writing SQL and
[00:43] drawing charts. He expects that since AI
[00:45] creates dashboards that humans used to
[00:47] make, and does so quickly, short-lived,
[00:48] disposable dashboards will increase.
[00:50] That is why he says the new job of the
[00:52] data team is to provide context to the
[00:54] AI.
[00:55] Let's say a sales manager asks Claude or
[00:57] ChatGPT like this. Give me three ideas
[00:59] to increase pipeline conversion rates.
[01:01] He suggests that you should actually
[01:02] encourage these kinds of open questions
[01:04] .
[01:04] The question is whether the AI can
[01:06] provide a solid, well-founded answer.
[01:08] Over the past six months, the same
[01:09] pattern has begun to appear in leading
[01:11] companies.
[01:12] The corporate card company Ramp has been
[01:14] building an agentic data analyst since
[01:15] last year.
[01:16] They attached it to data they cleaned
[01:17] with dbt and stored in Snowflake.
[01:19] Stripe did the same thing with an agent
[01:21] named Kai, and DoorDash with one named
[01:22] Vera. Both attached AI to their
[01:24] organized, internal company data.
[01:26] AI research labs are the same. Both
[01:28] OpenAI and Anthropic built internal data
[01:30] agents and shared their methods on their
[01:32] blogs.
[01:33] These companies use the exact same data
[01:35] stack for AI that they used to create
[01:36] reports for people.
[01:38] They collect data from business systems
[01:39] into a warehouse, and where they used to
[01:41] attach BI tools, they now also attach AI
[01:43] agents.
[01:44] AI is essentially a new guest in the
[01:45] data stack.
[01:46] Why does this work so well?
[01:48] He says that AI is much more like humans
[01:50] than we think.
[01:51] Data that is good for humans to use is
[01:52] also good for AI to use.
[01:54] You must collect data from various
[01:55] systems into one database to perform
[01:57] joins across those systems.
[01:58] And you must model it for the company.
[02:00] Modeling is the work of presenting messy
[02:02] raw data in a simple way.
[02:04] There is also something new. It is
[02:05] unstructured data.
[02:06] Because AI can read through 1,000
[02:08] customer call recordings.
[02:10] Then what should you not do?
[02:11] It is the method that none of those
[02:12] aforementioned companies used.
[02:14] MCP is a connection standard for
[02:16] plugging in external AI tools, like
[02:18] plugging a Salesforce MCP, Jira MCP, and
[02:20] Slack MCP into an AI assistant.
[02:22] You might think that if you want
[02:23] Salesforce data, you just connect it to
[02:25] the Salesforce connector.
[02:26] He says this is counterintuitive, but it
[02:28] doesn't actually work well. Later, a
[02:30] person adds an explanation.
[03:11] The remaining two lines on the slide say
[03:12] the same thing. The query languages are
[03:14] terrible.
[03:15] He jokes that Salesforce uses its own
[03:17] SQL dialect called SOQL, and Jira’s JQL
[03:19] doesn't even qualify as a dialect.
[03:22] For Slack, all you can do is type words
[03:23] into a search bar.
[03:24] And because the systems are all separate
[03:26] , you can't join them together. On the
[03:27] other hand, warehouse data is already
[03:29] organized according to company rules.
[03:30] Warehouses were originally built for
[03:33] that purpose.
[04:07] >> Fivetran has been using it this way for
[04:09] years.
[04:09] There is a data bot in Slack, and they
[04:11] also connect and bundle the cloud
[04:12] directly.
[04:13] There is also a support agent that
[04:14] answers customer inquiries on its own.
[04:16] All three connect to the same BigQuery
[04:18] warehouse via the same MCP server.
[04:20] The data stack originally built for BI
[04:22] is now even supporting autonomous
[04:24] support agents.
[04:25] He points out that he isn't blaming MCP
[04:27] itself.
[04:28] MCP is just a protocol for connecting
[04:30] tools, and the problem was the tools
[04:31] attached behind it.
[04:33] Inside the warehouse is a massive dbt
[04:35] model that has been growing bit by bit
[04:36] for 10 years.
[04:37] Two more things are needed here.
[04:40] Pulling in unstructured data, and giving
[04:41] the agent a map of the database.
[04:44] So, could we just attach an agent to the
[04:46] database and let it look around on its
[04:47] own?
[04:48] He says they tried it, but it didn't
[04:49] produce good answers. Although it has
[04:51] improved compared to half a year ago.
[05:23] That is why they introduced the Agent
[05:24] Schema.
[05:25] He introduces it as the simplest
[05:27] standard in the world, an agent.md for
[05:29] databases.
[05:30] Fivetran's documentation describes it as
[05:32] a map that helps AI agents navigate data
[05:34] within a warehouse.
[05:35] You create a schema called "agent" in
[05:37] the database and place a table called "
[05:38] root" inside it.
[05:40] The "root" table contains Markdown text
[05:41] in each cell explaining the remaining
[05:43] tables.
[05:44] The tables underneath that vary from
[05:45] company to company.
[05:46] In this demo, there are three: table
[05:48] descriptions, column descriptions, and
[05:49] join methods.
[05:50] He says Fivetran has put Looker model
[05:52] information into their actual production
[05:54] database.
[05:55] He says agents and databases are
[05:56] partners whose strengths and weaknesses
[05:58] are exactly inverted.
[05:59] Agents interpret open-ended questions,
[06:01] weave together multiple sources, and
[06:02] explain results in plain language.
[06:04] This is something other software
[06:05] couldn't do.
[06:11] It's the exact opposite.
[06:24] So, you just need to keep both company
[06:25] data and the map of that data inside the
[06:27] database.
[06:28] If your company uses a modern data stack
[06:30] , there's nothing new to buy.
[06:32] The only thing left is unstructured data
[06:33] .
[06:34] Dashboards couldn't handle long text, so
[06:36] they were usually left out of analysis.
[06:38] Now, agents read them directly. You just
[06:40] need to make them searchable.
[06:42] He says there's no need to buy a
[06:43] separate vector database here either.
[06:46] That's because major data platforms
[06:47] already have built-in vector indexes.
[06:50] Even if a dedicated product is slightly
[06:51] better, everything must be in one
[06:53] database to use hybrid queries that mix
[06:55] semantic search with standard conditions
[06:57] .
[06:58] Now, let's build it ourselves.
[06:59] Since internal data requires too much
[07:01] explanation, he chose F1 data.
[07:03] The public data portal, Open F1,
[07:05] contains everything from lap records to
[07:07] telemetry showing vehicle positions at
[07:08] every moment.
[07:10] There is also unstructured data. These
[07:11] include rules and glossaries from the F1
[07:13] website and transcripts of post-race
[07:14] press conferences.
[07:16] He says you can just put long text into
[07:18] the database.
[07:19] That is, unless you're using Oracle in
[07:21] 1975.
[07:22] The overall structure is like this.
[07:24] Two Fivetran connectors fetch the Open
[07:26] F1 API data and documents.
[07:28] According to him, these connectors were
[07:30] written by his friend Codex, an AI
[07:32] coding agent.
[07:33] The data is stored in BigQuery and
[07:35] organized by dbt.
[07:36] One side goes to normalized models and
[07:38] agent context, while the other splits
[07:40] the text to create embeddings and search
[07:41] indexes.
[07:43] The F1 analysis agent at the very end
[07:45] was built with Gemini.
[07:46] The system prompt is very short.
[07:48] It basically just says that everything
[07:49] else can be found by looking at the
[07:51] agent's route.
[07:52] So, even if the data changes, the agent
[07:53] follows along automatically.
[07:55] The query the agent uses looks like this
[07:57] .
[07:57] The question is about the part where
[07:59] tire wear was mentioned in a 2025
[08:00] post-race interview.
[08:02] The top part captures the topic via
[08:03] vector search, while the bottom applies
[08:05] conditions for post-race interviews in
[08:07] 2025.
[08:08] Questions mixing semantic search and
[08:09] conditions are common.
[08:11] Since all data is in one database, a
[08:12] single query does it all.
[08:14] Looking at the chart, there are three
[08:15] layers. The raw data from the collector
[08:17] , the normalized layer organized by dbt
[08:19] , and the agent layer.
[08:20] The agent only has three tables: table
[08:22] descriptions, column descriptions, and
[08:23] join methods.
[08:25] He says you can go quite far just by
[08:26] providing this.
[08:27] He's still experimenting to find the
[08:29] optimal amount to provide, but he says
[08:30] it doesn't need much.
[08:32] It took about five hours for a human to
[08:34] complete.
[08:34] He spent two hours building it without
[08:36] barely looking at the code, and after a
[08:38] presentation, he spent three more hours
[08:39] refining the structure.
[08:42] Fivetran, dbt, BigQuery, and Gemini
[08:44] Enterprise.
[08:45] None of these are proprietary
[08:46] technologies; they are just patterns of
[08:47] combination.
[08:49] He asks the agent.
[08:51] Who is the driver who has improved the
[08:52] most this year?
[08:54] The agent first reads the agent schema
[08:55] and identifies what the 30 tables in the
[08:57] normalized layer are.
[08:59] Then it asks back. How should we measure
[09:01] progress? Point increases, rank gains,
[09:03] how many spots moved up from the start,
[09:04] and average finishing position.
[09:07] He chose the rank gained relative to the
[09:08] starting position.
[09:09] This time, a long query with a string of
[09:11] joins appears.
[09:12] He says it looks quite similar to
[09:13] queries written by human analysts.
[09:52] Looking closely at the answer, Lance
[09:54] Stroll moved up an average of 3.5 spots
[09:56] in six races during the 2026 season,
[09:58] followed by Sergio Perez.
[10:00] The driver at the top of the table had
[10:01] only raced once.
[10:02] So, the agent added a caveat that it
[10:03] selected from drivers who competed
[10:05] consistently.
[10:06] He also asked about the most difficult
[10:07] corner this season.
[10:09] Based on press conference transcripts,
[10:10] the agent selected Monaco, Montreal, and
[10:12] Barcelona.
[10:14] The table included the drivers who said
[10:15] so and links to the original transcripts
[10:17] , noting that it was based on drivers '
[10:18] words, not an objective ranking.
[10:20] He even asked who the most handsome
[10:21] driver is. It refused at first, but
[10:23] after some prodding, it said Charles
[10:25] Leclerc.
[10:26] He says this approach works better as
[10:28] models get smarter.
[10:30] This is because instead of tying the
[10:32] model down with elaborate context tools
[10:33] , it leaves the judgment to the model.
[11:06] Let’s return to the initial question.
[11:08] A sales manager asks AI for three ideas
[11:10] to increase conversion rates.
[11:13] To get a good answer, you shouldn't plug
[11:14] in Salesforce, Jira, and Slack one by
[11:16] one; you need a warehouse and a map
[11:17] organized by the data team.
[11:20] To summarize, there are three points.
[11:21] Don't attach an MCP to every source
[11:23] system; connect it to an existing
[11:25] warehouse.
[11:26] Insert a map of the entire schema into
[11:27] the database.
[11:29] Find unstructured data in the same
[11:31] database using a vector index.
[11:33] The work of data teams, once focused on
[11:35] creating dashboards, is now shifting to
[11:36] providing context to AI.
