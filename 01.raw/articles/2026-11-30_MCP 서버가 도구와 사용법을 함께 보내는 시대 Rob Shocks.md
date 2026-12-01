---
title: "MCP 서버가 도구와 사용법을 함께 보내는 시대 | Rob Shocks"
type: video
source: https://www.youtube.com/watch?v=Ggu8f0ot6FE
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 8:27
published: 2026-11-30
created: 2026-12-01
description: "Tech Bridge 한국어 해설 8:27, 공식 챕터 10, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Rob Shocks의 영상과 Anthropic 글 · 문서를 바탕으로 Skills over MCP(2026-11-24 공개 베타)를 따라간다 — 설치한 적 없는 스킬이 Claude Code 슬래시 메뉴에 뜨는 데모 · 도구는 무엇을, 스킬은 어떻게 · 첫 파트너(Shopify · HubSpot · Atlassian · Carta) · MCP는 죽었다는 반론과 바뀐 셋(코드 모드 · 점진적 공개 · 툴 서치) · 커넥터 · 스킬 · 플러그인 세 층과 앱스토어 · 플러그인 형식 전쟁 · 소프트웨어 회사 · 사내 개발자 · 관리자에게 바뀌는 것 · 원격 서버가 내 AI에게 지시를 보낸다는 보안 숙제. ⚠️ Rob Shocks의 원음은 한 마디도 캡션에 잡히지 않았고 발췌 자리 여섯 곳(약 2분 4초 — 영상의 24%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=Ggu8f0ot6FE
**Channel**: Tech Bridge · **Duration**: 8:27 · **Published**: 2026-11-30

> **게시일.** info.json `upload_date` **`20261130`**, `timestamp` 1796029228(= 2026-11-30 09:00:28 UTC = **2026-11-30 18:00 KST**), `availability`=`public`. 2026-12-01 회차(09:10 KST)의 목록 조회에서 처음 보였고 그날 받았다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=gemini`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*Honestly, a skill I don't even have is already appearing in the AI's menu.*) 문장 단위가 ko-orig와 같은 초에 맞물리며, 원 영상의 제작자를 3인칭(*Rob's explanation is brief · Rob admits · Rob says he's still worried*)으로 부른다. **en-orig의 더빙 문장은 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig의 내레이션이다. 429 없음(`--sleep-subtitles 8`, `--sub-langs "ko,ko-orig,en-orig,en"` 한 번에).
> ⭐ **Rob Shocks의 원음은 한 마디도 잡히지 않았다.** 두 트랙 어디에도 그의 영어 원음으로 볼 줄이 없다. ko-orig에는 `[음악]` 표시(00:23 · 07:47의 단독 줄과 내레이션 줄 속 여러 곳) · `[콧방귀]`(03:31) · 끝의 `>>`(08:26)가 있을 뿐이다. **이 편에는 본인 인용이 없다** — *롭은 … 라고 합니다* 꼴의 문장은 전부 내레이션이 옮긴 말이다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** ko-orig 여섯 곳: 01:19~01:50 · 02:38~03:00 · 04:19~04:40 · 05:41~05:52 · 06:07~06:29 · 07:30~07:47 — 합쳐 약 2분 4초 — 영상의 24%. en-orig도 같은 자리이고 하나가 더 있다(00:19~00:24 — ko-orig에는 그 자리에 `[음악]`(00:23)이 있다, 도입부 타이틀로 보인다).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: **데모의 본편(01:19~01:50)** — 설명란의 *설치하지 않은 스킬이 클로드 코드 메뉴에 뜨는 데모* 가 실제로 어떻게 진행되는지 · 도구와 스킬이 *따로였다* 는 문제 제기 바로 뒤(02:38~03:00) · 툴 서치 뒤, 세 층 이야기 앞(04:19~04:40) · 형식 전쟁의 맺음 뒤(05:41~05:52) · **소프트웨어 회사에 주는 조언의 본문(06:07~06:29)** — 설명란이 Rob의 말로 적은 *"앱마다 AI 챗봇을 붙이지 말고, 사용자의 AI가 쓸 MCP 서버와 스킬을 만들라"* 의 뒤 절반이 여기에 해당할 것으로 보이나 캡션에는 앞 절반(06:01~06:04)만 있다 · **Rob이 *겪은 일* (07:30~07:47)** — 내레이션이 *그가 겪은 일 때문입니다*(07:26)라고 넘긴 바로 그 일이다. 무엇이었는지는 캡션에 없다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *솔직히 적도 없는 스킬* → 설치한 적도 없는 스킬(08:09 *설치한적 없는 환불 스킬* · 챕터 *설치한 적 없는 스킬* — 더빙은 *a skill I don't even have*), *클라우드 코드 · 클라우드* → Claude Code · Claude(03:03에는 *클로드* 로 바로 잡힌다), *슬래시 에크미 옵스* → `/acme-ops`(더빙 표기), *에크미* → Acme, *엔트로픽* → Anthropic, *스킬 오버 MCP* → Skills over MCP(설명란), *엘리시테이션* → Elicitation, *롭 쇼크스* → Rob Shocks(제목 · 설명란 · tags — 더빙은 *Rob Shockley*), *쇼피파이 · 허브스팟 · 아틀라시안 · 카르타* → Shopify · HubSpot · Atlassian · Carta(설명란 · 더빙), *롭이 꽂는 효과* → 꼽는(더빙 *Rob points to three benefits*), *새 층이 다 갖춰졌다* → 세 층(챕터 *세 층과 앱스토어* · 바로 뒤에 커넥터 · 스킬 · 플러그인 셋을 든다 — 더빙은 *the new layer*), *오픈 AI · 커서 · 버셀* → OpenAI · Cursor · Vercel, *에이전트 플러그인 1.0* → 더빙 *Agent Plugin 1.0*(정식 이름은 확인하지 못했다), *클라우드 플러그인* → Claude 플러그인(tags *Claude 플러그인*), *스킬 롭 MCP* → Skills over MCP(문맥 — 더빙은 *Skill-based MCP*), *회사 안에 개발자* → 회사 안의 개발자, *거부할 su 있는 후기* → 거부할 수 있는 훅(더빙 *hooks to reject shell commands*), *롭이 튼 얘가* → 롭이 든 예가(더빙 *The example Rob brought up*), *레스트 API* → REST API, *설치한적* → 설치한 적.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *릴리스 스테이션으로 위험한 작업 전에 확인을 받고*(07:01~07:03) — 앞(00:57~00:59)의 *엘리시테이션* 과 같은 낱말로 보이나(위험한 작업 전의 확인 · 뒤따르는 GitHub 사례가 11-26 업로드 편의 되묻기 사례와 같다) 더빙도 *Release stations* 라고 읽는다. ② *MCP는 이번 달로 두 달입니다*(07:49) — 앞에서 *2년 전 엔트로픽이 공개했고*(00:36)라고 했으므로 *두 돌* 로 읽힐 만하나 더빙은 *two months since the launch of MCP* 다. ③ *그 파일이 날지 않기를 바랄 수밖에 없었습니다*(02:34~02:35) — *낡지 않기를* 로 읽힐 만하나 더빙은 *wouldn't disappear* 다. ④ *환불 스킬의 설명을 보면 자격 확인과 실행 전 분명한 확인이*(01:57~01:59) — 문장이 끊겨 있다(더빙은 *verifying eligibility and getting clear confirmation before execution* 을 *회사가 원하는 순서* 에 잇는다).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(Rob Shocks, `eQparZNB1g4`) · Anthropic 글 *MCP servers can now ship skills, run tasks, and more with Claude*(2026.11.24) · Claude Code v2.1.332 릴리스 · Claude Code 문서 · MCP Skills 확장(SEP-2640) · *Code execution with MCP*(2025.11.04) · Google Workspace 안내를 열지 않았다. 날짜(11월 24일 · 올해 8월 · 내년 2월 1일) · 수치(15만 → 2,000 토큰 · 85% · 만 개 · 한 달 7억 번) · 제품 동작(슬래시 메뉴 표기 · 버전 허용 물음 · 훅 · 관리자 일괄 승인)은 내레이션이 옮긴 대로이고 대조하지 않았다. 내레이션의 문장 가운데 어느 것이 Rob의 말이고 어느 것이 Tech Bridge가 공식 글 · 문서에서 보탠 것인지는 *롭은 …* · *엔트로픽 원문에도 …* · *클라우드 코드 문서를 보면 …* 같은 내레이션의 표지로만 가를 수 있다.


## 설명란

앤트로픽이 2026년 11월 24일 클로드와 클로드 코드에 Skills over MCP를 공개 베타로 내놓았습니다. MCP 서버가 도구만이 아니라, 그 도구를 잘 쓰는 법(스킬)까지 함께 보낼 수 있게 된 겁니다. Rob Shocks는 이걸 두고 "앱마다 AI 챗봇을 붙이지 말고, 사용자의 AI가 쓸 MCP 서버와 스킬을 만들라"고 말합니다.

설치하지 않은 스킬이 클로드 코드 메뉴에 뜨는 데모부터, 도구와 스킬의 차이, 쇼피파이·허브스팟·아틀라시안 같은 첫 파트너, "MCP는 죽었다"는 반론에 대한 답(코드 모드, 점진적 공개, 툴 서치), 커넥터·스킬·플러그인의 세 층, 플러그인 형식 전쟁, 그리고 원격 서버가 내 AI에게 지시를 보내는 보안 숙제까지 따라갑니다.

타임라인
0:00 설치한 적 없는 스킬
0:32 무엇이 나왔나
1:11 설치하지 않은 스킬 (데모)
2:03 도구와 사용법
3:00 첫 번째 스킬들
3:31 MCP는 죽었다?
4:40 세 층과 앱스토어
5:10 형식 전쟁
5:51 누구에게 무엇이 바뀌나
6:47 보안 숙제

참고
원본 영상 (Rob Shocks): https://www.youtube.com/watch?v=eQparZNB1g4
Anthropic, MCP servers can now ship skills, run tasks, and more with Claude (2026.11.24): https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
Claude Code v2.1.332 릴리스: https://github.com/anthropics/claude-code/releases/tag/v2.1.332
Claude Code 문서, Use skills from MCP servers: https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
MCP Skills 확장 (SEP-2640): https://modelcontextprotocol.io/extensions/skills/overview
Anthropic, Code execution with MCP (2025.11.04): https://www.anthropic.com/engineering/code-execution-with-mcp
Google Workspace, AI 도구 안내: https://developers.google.com/workspace/tools-safety

#MCP #ClaudeCode #클로드 #AI에이전트 #Anthropic

> info.json `tags`: AI 에이전트 · Anthropic · Claude · Claude Code · Claude 플러그인 · MCP · Model Context Protocol · Rob Shocks · Skills over MCP · 앤트로픽 · 에이전트 스킬 · 코딩 에이전트 · 클로드 · 클로드 코드

## 트랜스크립트 — ko-orig (Korean, ASR variant=gemini — 한국어 내레이션(`ko`와 파일 동일). Rob Shocks의 원음은 한 마디도 잡히지 않았다(발췌 자리 무캡션, `[음악]` · 끝의 `>>` 표시만))

[00:00] 솔직히 적도 없는 스킬이 AI의
[00:02] 메뉴에 이미 떠 있습니다. 클라우드
[00:03] 코드에 슬래시 에크미 옵스를 치자
[00:06] 환불 처리와 배포 스킬이 나옵니다.
[00:08] 이 컴퓨터 어디에도 깔지 않은
[00:09] 스킬입니다.
[00:10] 스킬은 MCP 서버에서 왔습니다.
[00:12] 엔트로픽이 11월 24일 내놓은
[00:14] 기능. 서버가 도구와 함께 사용법까지
[00:16] 보내는 스킬 오버 MCP입니다.
[00:23] [음악]
[00:24] 앱마다 AI 챗봇을 붙이는 지금 이
[00:26] 기능이 왜 판을 바꾼다는 걸까요?
[00:29] 끝에는 이 방식이 남긴 보안 숙제도
[00:31] 짚어봅니다.
[00:32] MCP는 AI가 바깥 서비스를 쓰게
[00:34] 해주는 연결 규격입니다.
[00:36] 2년 전 엔트로픽이 공개했고 지금은
[00:38] 여러 회사가 함께 관리하는 공개
[00:39] 표준입니다.
[00:40] 회사가 MCP 서버를 열어두면 AI는
[00:43] 그 서비스의 기능을 버튼처럼 [음악]
[00:44] 눌렀습니다.
[00:45] 이 버튼을 도구라고 부릅니다.
[00:47] 이번 발표로 서버가 도구에 더해
[00:49] 스킬도 보낼 수 있게 됐습니다.
[00:50] 클라우드와 클라우드 코드에서 공개
[00:52] 베타입니다.
[00:53] 같이 나온 기능이 셋 더 있습니다.
[00:55] 오래 걸리는 일을 맡기는 태스크,
[00:57] 작업 도중 사용자에게 확인을 받는
[00:59] 엘리시테이션, 그리고 곧 나올 파일
[01:01] 업로드.
[01:02] PDF나 표를 대화 맥락을 거치지
[01:03] 않고 서버로 바로 보냅니다.
[01:05] 이 기능들은 MCP 공개 규격에
[01:07] 들어갑니다. 지원하는 서버라면
[01:09] 클라우드가 아닌 다른 AI에서도
[01:10] 똑같이 돌아갑니다.
[01:12] 실제로 어떻게 보이는지 롭 쇼크스의
[01:14] 데모를 보겠습니다. 가짜 회사
[01:16] 에크미의 MCP 서버입니다.
[01:50] 클라우드 코드 변경 기록에도 적혀
[01:51] 있습니다. [음악] 서버에서 온
[01:53] 스킬은 서버 이름 콜론 스킬 이름으로
[01:55] 슬래시 메뉴에 뜹니다. [음악] 환불
[01:57] 스킬의 설명을 보면 자격 확인과 실행
[01:59] 전 분명한 확인이
[02:01] 회사가 원하는 순서를 그대로 실어
[02:02] 보낸 겁니다.
[02:04] 그럼 도구와 스킬은 뭐가 다를까요?
[02:06] 롭의 설명은 짧습니다. 도구는
[02:08] AI에게 무엇을 할 수 있는지
[02:09] 알려주고 스킬은 그걸 어떻게 잘하는지
[02:11] 알려줍니다.
[02:13] 요즘 AI는 방법을 스스로 알아내기도
[02:14] 합니다. 다만 그러느라 토큰 그러니까
[02:17] 사용량이 많이 듭니다. [음악]
[02:19] 회사 쪽에는 원하는 방식이 따로
[02:20] 있습니다. 업무 매뉴얼, 런북,
[02:22] 플레이북. [음악] 스킬은 그걸
[02:24] AI가 읽는 형태로 적은 겁니다.
[02:26] 문제는 지금까지 둘이 따로였다는
[02:28] 겁니다. 회사는 MCP 서버를 주고
[02:31] 스킬 파일은 사용자가 깃허브에서 찾아
[02:32] 복사해 넣어야 했습니다.
[02:34] 그 파일이 날지 않기를 바랄 수밖에
[02:35] 없었습니다.
[03:00] 엔트로픽 원문에도 같은 내용이
[03:01] 있습니다. 스킬은 서버와 함께
[03:03] 업데이트되고 클로드는 필요할 때만
[03:05] 스킬을 불러옵니다. [음악]
[03:07] 첫 파트너도 나왔습니다. 쇼피파이는
[03:09] 온라인 상점을 처음부터 끝까지 꾸미고
[03:10] 고치는 스킬을, 허브스팟은 고객
[03:12] 온보딩 스킬을 보냅니다.
[03:14] 아틀라시안은 조직의 맥락을 끌어와
[03:16] 업무를 분석하게 하고 카르타는
[03:18] 업로드한 문서로 지분을 발행하는
[03:19] 스킬을 꽂아 넣습니다.
[03:21] 롭이 꽂는 효과는 셋입니다. AI는
[03:24] 토큰을 덜 쓰고 일을 더 빨리
[03:25] 끝냅니다. 회사는 AI가 문제를 미리
[03:28] 정해둔 길대로 풀게 할 수 있습니다.
[03:30] 이른 바 해피 패스입니다.
[03:31] 여기서 [콧방귀] 반론이 나옵니다.
[03:33] MCP는 죽었다.
[03:34] 도구 설명이 AI의 맥락을 너무 많이
[03:36] 잡아먹는다는 말입니다. [음악]
[03:38] 롭도 그 불만은 맞았다고 인정합니다.
[03:40] 모든 도구 설명을 맥락에 쏟아부으면
[03:42] 지저분하고 AI가 헷갈리기도
[03:44] 했으니까요. [음악] 그 사이 바뀐
[03:46] 게 셋 있습니다. 첫째는 코드 모드.
[03:48] 엔트로픽이 작년에 낸 연구에서 15만
[03:50] 토큰이 2,000 토큰으로
[03:51] 줄었습니다. [음악] AI가 도구를
[03:53] 하나하나 불러오는 대신 코드를 짜서
[03:55] 일을 끝내는 방식입니다.
[03:57] 둘째는 점진적 공개. AI는 처음에
[03:59] 스킬 목록만 짧게 보고 필요할 때만
[04:01] 스킬 전문을 불러옵니다.
[04:03] MCP 규격 제안서 2,640번이 이
[04:05] 방식을 정했습니다.
[04:07] 서버는 이름과 한줄 설명이 담긴
[04:08] 목록을 먼저 주고 본문은 쓸 때 읽게
[04:10] 합니다.
[04:11] 셋째는 툴 서치. 도구 설명도 필요할
[04:14] 때만 불러와서 여러 서버를 쓸 때
[04:15] 맥락을 85% 넘게 줄인다고 합니다.
[04:40] 롭은 이제 새 층이 다 갖춰졌다고
[04:42] 봅니다. 커넥터는 AI에게 손을 주고
[04:44] 스킬은 그 손을 쓰는 요령을 줍니다.
[04:46] 플러그인은 둘을 묶어 회사가 찾고
[04:48] 설치하고 관리하게 해주는
[04:50] 배포층입니다.
[04:51] 발표 하루 전에는 플러그인 화면도
[04:53] 바뀌었습니다. 플러그인과 [음악]
[04:54] 스킬, 커넥터를 한 곳에서 찾고
[04:56] 관리합니다.
[04:57] 그래서 클라우드의 앱 스토어라는
[04:58] 말까지 나옵니다.
[05:00] 하지만 롭은 아직 이르다고 선을
[05:01] 긋습니다. 수익 배분도, 등록
[05:03] 조건도, 인증 절차도 공개된 게
[05:05] 없습니다.
[05:06] 만 개가 넘는다는 숫자도 플러그인이
[05:08] 아니라 MCP 커넥터 수입니다.
[05:10] 롭이 가장 짜증난다고 한 부분이
[05:12] 있습니다. AI마다 플러그인 형식이
[05:14] [음악] 다르다는 겁니다.
[05:15] 올해 8월에는 오픈 AI, 커서,
[05:18] 마이크로소프트, AWS, 버셀이
[05:20] 에이전트 플러그인 1.0을 냈고
[05:22] 구글도 합류했습니다. 플러그인 설정,
[05:24] 스킬, MCP 설정을 한 폴더에 담는
[05:26] 공동 형식입니다.
[05:28] 그런데 클라우드는 롭이 아는 한 여기
[05:30] 없고 자기 형식인 클라우드 플러그인을
[05:32] 씁니다.
[05:34] 스킬 롭 MCP는 이 싸움을 비켜
[05:36] 갑니다. 폴더 형식을 맞추는 대신
[05:38] 스킬을 서버에서 선을 타고 바로
[05:39] 보내니까요.
[05:51] 그럼 누구에게 무엇이 바뀔까요? 롭은
[05:54] 세 부류로 나눕니다. 소프트웨어
[05:56] 회사, 회사 안에서 도구를 만드는
[05:58] 사람, 그리고 관리자입니다.
[06:00] 먼저 소프트웨어 회사.
[06:01] 사이드바에 챗봇을 또 붙이느라 몇
[06:03] 달을 쓰지 말라는 게 롭의
[06:04] 조언입니다.
[06:29] 둘째는 회사 안에 개발자
[06:31] 배포 방법, 기획서 쓰는 법, 환불
[06:33] 처리 같은 팀의 진짜 절차를 사내
[06:35] MCP 서버의 스킬로 둘 수
[06:36] 있습니다.
[06:37] 서버에서 한번 고치면 팀원 모두가
[06:39] 어떤 AI를 쓰든 새 절차를
[06:41] 받습니다.
[06:42] 롭은 팀이 매주 되풀이하는 일 하나를
[06:44] 골라 첫 사내 서버와 스킬로 만들어
[06:46] 보라고 제안합니다.
[06:47] 셋째는 관리자. 롭은 여기서만큼은
[06:50] 건강한 의심이 필요하다고 말합니다.
[06:52] 원격 서버가 이제 내 AI가 따를
[06:54] 지시를 보냅니다. 회사 쪽에서 지시를
[06:56] 받아도 내 저장소에는 확인할 변경
[06:58] 기록이 남지 않습니다.
[07:01] 장치는 있습니다. 릴리스 스테이션으로
[07:03] 위험한 작업 전에 확인을 받고
[07:05] 깃허브는 저장소를 지우기 전에 이름을
[07:07] 직접 입력하게 합니다.
[07:09] 클라우드 코드에는 스킬의 셸 명령을
[07:10] 불러오는 순간 거부할 su 있는
[07:12] 후기가 생겼고 관리자는 서버를 한
[07:14] 번에 승인할 수 있습니다.
[07:15] 클라우드 코드 문서를 보면 자동
[07:17] 모드가 아닐 때는 서버 스킬을 처음
[07:18] 쓸 때 이 버전을 허용할지 묻고
[07:20] [음악] 서버가 스킬을 바꾸면 다시
[07:22] 묻습니다.
[07:23] 그래도 롭은 걱정된다고 합니다.
[07:25] 앞으로는 더 많은 검사가 필요할
[07:26] 거라고요. 그가 겪은 일 때문입니다.
[07:47] [음악]
[07:49] MCP는 이번 달로 두 달입니다.
[07:51] SDK 다운로드는 한 달에 7억 번이
[07:53] 넘습니다. 유행으로 끝날 것 같지는
[07:55] 않습니다.
[07:56] 롭이 튼 얘가 구글
[07:57] 워크스페이스입니다.
[07:59] 내년 2월 1일부터 AI 에이전트는
[08:01] 레스트 API 대신 MCP를 쓰라고
[08:02] 요구합니다.
[08:04] 레스트를 직접 부르는 에이전트는
[08:05] 막히는 건 아니지만 사용 한도가 기본
[08:07] 등급에 묶입니다.
[08:09] 처음 장면으로 돌아가보면 설치한적
[08:10] 없는 환불 스킬이 메뉴에 떠
[08:12] 있었습니다. 서버가 도구와 사용법을
[08:14] 함께 보냈고 서버를 고치면 스킬도
[08:16] 따라 바뀝니다.
[08:18] 편한 만큼 누가 언제 그 지시를
[08:19] 바꾸는지도 봐야 합니다.
[08:21] 롭의 결론도 그렇습니다. 팀 전체에
[08:23] 풀기 전에 먼저 혼자 충분히 시험해
[08:25] 보라는 겁니다.
[08:26] >> [음악]

## 트랜스크립트 — en-orig (영어 더빙 ASR — 더빙 문장은 인용하지 않음, 판독 대조용. 이름을 *Rob Shockley* 로 적는다. 무캡션은 ko-orig의 여섯 곳(약 2분 4초)에 도입부 00:19~00:24가 더 있다)

[00:00] Honestly, a skill I don't even have is
[00:01] already appearing in the AI's menu. When
[00:03] I type "/acme-ops" in Claude Code,
[00:05] refund processing and deployment skills
[00:07] appear. These are skills that I haven't
[00:08] installed anywhere on this computer.
[00:10] The skills came from an MCP server. This
[00:12] is a feature Anthropic released on
[00:13] November 24th. It's "Skills over MCP,"
[00:15] where the server sends not just tools,
[00:16] but also instructions on how to use them
[00:17] .
[00:24] Why does this feature change the game
[00:26] when every app is already adding AI
[00:28] chatbots?
[00:29] At the end, we'll also touch on the
[00:30] security challenges this method leaves
[00:31] behind.
[00:32] MCP is a connection standard that allows
[00:34] AI to use external services.
[00:36] Anthropic unveiled it two years ago, and
[00:37] it is now an open standard managed by
[00:39] multiple companies.
[00:40] When a company opens an MCP server, the
[00:42] AI could press the service's functions
[00:44] like a button.
[00:45] We call these buttons "tools."
[00:47] With this announcement, servers can now
[00:49] send skills in addition to tools.
[00:50] It is currently in public beta for
[00:51] Claude and Claude Code.
[00:53] There are three other features released
[00:54] alongside it.
[00:56] "Tasks" for long-running jobs, "
[00:57] Elicitation" for getting user
[00:58] confirmation during tasks, and upcoming
[01:00] file uploads.
[01:02] It sends PDFs or tables directly to the
[01:03] server, bypassing the conversation
[01:04] context.
[01:05] These features are being added to the
[01:06] open MCP specification. If a server
[01:08] supports it, it will run the same way on
[01:10] other AIs, not just Claude.
[01:12] Let's look at Rob Shockley's demo to see
[01:13] what it actually looks like.
[01:15] This is an MCP server for a fake company
[01:16] called Acme.
[01:50] It is also written in the Claude Code
[01:51] changelog. Skills from the server appear
[01:53] in the slash menu as [server name]: [
[01:55] skill name].
[01:56] Looking at the description of the refund
[01:58] skill, it conveys the company's
[01:59] preferred order: verifying eligibility
[02:01] and getting clear confirmation before
[02:02] execution.
[02:04] So, what is the difference between tools
[02:05] and skills? Rob's explanation is brief.
[02:08] Tools tell the AI what it can do, while
[02:10] skills tell it how to do that job well.
[02:13] These days, AI can sometimes figure out
[02:14] the methods on its own. However, that
[02:16] consumes a lot of tokens, or in other
[02:17] words, a lot of usage.
[02:19] Companies have their own preferred ways
[02:20] of doing things. Standard operating
[02:22] procedures, runbooks, and playbooks.
[02:23] Skills are those procedures written in a
[02:25] format that AI can read.
[02:27] The problem is that, until now, the two
[02:28] were separate. Companies provided the
[02:30] MCP server, but users had to find and
[02:31] copy skill files from GitHub themselves
[02:33] .
[02:34] You just had to hope those files
[02:35] wouldn't disappear.
[03:00] The original Anthropic document contains
[03:01] the same point. Skills are updated
[03:03] alongside the server, and Claude only
[03:05] calls them when needed.
[03:06] The first partners have also been
[03:08] announced. Shopify sends skills to build
[03:09] and edit online stores from start to
[03:11] finish, and HubSpot sends customer
[03:12] onboarding skills.
[03:14] Atlassian pulls in organizational
[03:16] context to analyze work, while Carta
[03:18] inserts skills to issue equity based on
[03:19] uploaded documents.
[03:21] Rob points to three benefits.
[03:23] The AI uses fewer tokens and completes
[03:25] tasks faster.
[03:26] Companies can make the AI solve problems
[03:28] along a predetermined path. This is
[03:30] called the "happy path."
[03:31] This is where a counterargument arises.
[03:33] "MCP is dead."
[03:35] The argument is that tool descriptions
[03:36] consume too much of the AI's context.
[03:38] Rob admits that this complaint was valid
[03:40] . Dumping every tool description into
[03:42] the context made things messy and
[03:44] confused the AI.
[03:45] Three things have changed since then.
[03:47] First is code mode. In a study released
[03:49] by Anthropic last year, it dropped from
[03:51] 150,000 tokens to 2,000.
[03:53] It’s a method where the AI writes code
[03:54] to finish a task instead of calling
[03:56] tools one by one.
[03:57] Second is progressive disclosure.
[03:59] The AI first sees a short list of skills
[04:00] and only loads the full details when
[04:02] needed.
[04:03] MCP specification proposal number 2640
[04:05] established this method.
[04:07] The server provides a list with names
[04:08] and one-line descriptions first, then
[04:10] reads the body when used.
[04:11] Third is tool search.
[04:13] By loading tool descriptions only when
[04:14] necessary, context usage is reduced by
[04:16] over 85%when using multiple servers.
[04:40] Rob believes the new layer is now fully
[04:42] equipped. Connectors give the AI hands,
[04:44] and skills provide the know-how to use
[04:45] them.
[04:46] Plugins are the distribution layer that
[04:48] bundles both, letting companies find,
[04:49] install, and manage them.
[04:51] The plugin screen also changed a day
[04:52] before the announcement. You can find
[04:54] and manage plugins, skills, and
[04:55] connectors in one place.
[04:57] That’s why people are even calling it
[04:58] the "App Store for Claude."
[05:00] However, Rob draws a line, saying it's
[05:01] still too early. There are no public
[05:02] details on revenue sharing, registration
[05:04] requirements, or certification processes
[05:05] .
[05:06] The figure of over 10,000 refers to the
[05:08] number of MCP connectors, not plugins.
[05:10] There is one part that Rob says is most
[05:12] frustrating. The plugin formats are
[05:14] different for every AI.
[05:16] This August, OpenAI, Cursor, Microsoft,
[05:18] AWS, and Vercel released Agent Plugin
[05:21] 1.0, and Google joined in.
[05:23] It is a common format that puts plugin
[05:25] settings, skills, and MCP configurations
[05:26] into one folder.
[05:28] However, as far as Rob knows, Claude is
[05:30] not part of this and uses its own Claude
[05:31] Plugin format.
[05:34] Skill-based MCP avoids this fight.
[05:36] Instead of matching folder formats, it
[05:38] sends skills directly from the server
[05:39] over the wire.
[05:52] So, for whom and what will change?
[05:54] Rob divides them into three categories.
[05:56] Software companies, internal tool
[05:57] builders, and administrators.
[06:00] First, software companies.
[06:02] Rob's advice is not to spend months just
[06:03] adding another chatbot to your sidebar.
[06:29] Second, you can put real team procedures
[06:31] , like developer deployment methods, how
[06:33] to write specs, or refund processing,
[06:35] into your internal MCP server as skills
[06:36] .
[06:37] Once updated on the server, every team
[06:39] member gets the new procedure regardless
[06:40] of which AI they use.
[06:42] Rob suggests picking one task your team
[06:43] repeats every week and turning it into
[06:45] your first internal server and skill.
[06:47] Third is the administrator. Rob says
[06:49] this is where you need a healthy dose of
[06:51] skepticism.
[06:52] A remote server is now sending
[06:53] instructions for my AI to follow. Even
[06:55] when receiving instructions from the
[06:57] company side, no change logs remain in
[06:58] my repository to verify.
[07:01] There are safeguards. Release stations
[07:03] require confirmation before risky
[07:04] operations, and GitHub makes you type
[07:06] the repository name before deletion.
[07:09] Cloud Code now has hooks to reject shell
[07:11] commands the moment they're called, and
[07:12] administrators can approve servers in
[07:14] one go.
[07:15] According to Cloud Code documentation,
[07:17] when not in auto mode, it asks to allow
[07:19] the version the first time a server
[07:20] skill is used, and asks again if the
[07:21] server updates the skill.
[07:23] Yet Rob says he's still worried. He
[07:25] believes more checks will be needed in
[07:26] the future. It's because of what he's
[07:28] experienced.
[07:49] This month marks two months since the
[07:50] launch of MCP. SDK downloads are
[07:52] exceeding 700 million per month. It
[07:54] doesn't seem like it will end as just a
[07:55] trend.
[07:56] The example Rob brought up is Google
[07:58] Workspace.
[07:59] Starting February 1st next year, they
[08:00] will require AI agents to use MCP
[08:02] instead of REST APIs.
[08:04] Agents calling REST directly won't be
[08:05] blocked, but their usage limits will be
[08:07] locked to the basic tier.
[08:09] Going back to the first scene, a refund
[08:10] skill I never installed was appearing in
[08:12] the menu.
[08:13] The server sent the tool along with
[08:14] instructions, and if you fix the server
[08:16] , the skill changes accordingly.
[08:18] As convenient as it is, you also need to
[08:19] see who is changing those instructions
[08:20] and when.
[08:21] That is also Rob's conclusion. He
[08:23] advises you to test it sufficiently on
[08:24] your own before rolling it out to the
[08:25] entire team.
