---
title: "해커도 이제 AI 에이전트로 내 앱의 구멍을 찾는다 | Rob Shocks"
type: video
source: https://www.youtube.com/watch?v=F1WUFIl7VK0
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:32
published: 2026-12-05
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:32, 공식 챕터 13, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Rob Shocks의 영상 How Hackers Will Get Into Your App (And Tools to Stop Them)을 따라간다 — 앱을 집 한 채에 빗댄 침입 경로 아홉 곳(비밀 키 · 열린 DB와 RLS · 비밀번호 재사용 · 접근 제어 · 화면만 믿기 · SQL·프롬프트 인젝션 · 남이 만든 패키지 · 다 열린 설정 · 기록과 백업)과 내 에이전트로 먼저 찾는 점검 3단계. ⚠️ 원본 영상의 소리는 캡션에 없다 — 발췌 자리로 보이는 여덟 곳(약 3분 5초 — 영상의 32%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=F1WUFIl7VK0
**Channel**: Tech Bridge · **Duration**: 9:32 · **Published**: 2026-12-05

> **게시일.** info.json `upload_date` **`20261205`**, `timestamp` 1796461201(= 2026-12-05 09:00:01 UTC = **2026-12-05 18:00 KST**), `availability`=`public`. 2026-12-22 회차에서 받았다 — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주 밀린 분량을 한 번에 받은 회차다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. ⚠️ 앞선 회차들의 `variant=gemini` 가 아니라 **`variant=unified`** 로 바뀌었다(이 회차에서 처음 확인 — 내용상 차이는 확인하지 않았다). `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*Hackers are now running AI agents to find vulnerabilities in other people's apps.*) 화자를 3인칭(*Rob Schocks, who created the video, compares an app to a house.*)으로 부른다. 내레이션의 ASR 오독까지 그대로 옮긴다(*로비든 예시* → *the lobbying example*, *로비 권한은 점검* → *Lobbying for security authority*). **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **원본 영상의 소리는 한 글자도 잡히지 않았다.** 두 트랙 어디에도 Rob Shocks의 영어 문장이 없다.
>
> **무캡션 구간(ko-orig 내레이션 기준, `[음악]` 표시만 있는 자리 포함).** 여덟 곳: 00:03~00:14 · 01:08~01:33 · 01:44~02:19 · 03:25~04:01 · 04:56~05:28 · 06:11~06:26 · 07:01~07:20 · 09:06~09:18 — 합쳐 약 3분 5초 — 영상의 32%. en-orig도 같은 자리가 비어 있다(`gaps.py` 4.5초 기준 01:10~01:33 · 01:48~02:19 · 03:27~04:01 · 04:59~05:29 · 06:12~06:26 · 07:03~07:20 · 09:08~09:18 — en-orig는 00:03~00:13을 첫 문장으로 늘려 채운다).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: 첫머리 발췌(00:03~00:14) · **비밀 키가 새는 사례(01:08~01:33)** · **가장 큰 사고 — 열린 데이터베이스 사례의 본문(01:44~02:19)** — 첫머리의 *채팅 메시지 20만 건* 이 이 사례인지는 캡션으로 확인되지 않는다 · 접근 제어 구멍 시연의 본문(03:25~04:01) · **SQL 인젝션에서 프롬프트 인젝션으로 넘어가는 자리(04:56~05:28)** · 패키지 사례(06:11~06:26) · **서재 — 바깥 해커가 아닌 사고의 앞부분(07:01~07:20)** · 맺음 직전(09:06~09:18).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *롭쇼크스* → Rob Shocks(설명란 · tags), *깃릭스 · 깃 닉스* → Gitleaks(챕터 · tags), *행수 중 보안* → 행 수준 보안(Row Level Security, 바로 뒤 *줄여서 RLS*), *수파 베이스* → Supabase(tags *Supabase RLS*), *네온* → Neon(더빙), *도어 록* → 도어록(챕터), *매개변수와 쿼리* → 매개변수화 쿼리(parameterized query)로 보인다, *프롬프트 푸* → Promptfoo로 보인다(추정), *에이키도의 세이프체인* → Aikido의 Safe Chain으로 보인다(추정), *착오* → 차고(챕터 *8. 차고* — 더빙은 *human error* 로 오독을 그대로 옮김), *해커원* → HackerOne, *클라우드 플레어* → Cloudflare, *클로드 버그 헌터* → Claude Bug Hunter(추정 표기), *엔트로픽* → Anthropic, *정검* → 점검, *커서* → Cursor.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *로비든 예시를 보면*(05:28) — 더빙 *the lobbying example*. 앞의 무캡션 구간(04:56~05:28)에서 소개된 예시의 이름일 수 있다. ② *로비 권한은 점검은 3단계입니다*(07:58) · *로비 권한을 연습을 해 보세요*(08:57) — 더빙 *Lobbying for security authority*. 같은 낱말이 두 번 나오는데 무엇인지 모른다(*모의 해킹* 같은 말일 수 있으나 추정이다). ③ *챗필드 앱*(02:58) — 더빙 *Chatfield*. 어떤 앱인지 확인하지 않았다. ④ *리퀘스트*(00:47) — 더빙 *"Requests"*. 화면의 가짜 앱 이름으로 보인다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`TpQQXLCioDg`, *How Hackers Will Get Into Your App (And Tools to Stop Them)*)을 열지 않았다. 사고 사례(채팅 메시지 20만 건 · 6월 계정 탈취 · Cursor 에이전트의 9초 삭제)와 수치(HackerOne 1년 포상금 8,900만 달러 · 버그 바운티 보고서 681건 · Safe Chain 48시간)는 내레이션이 옮긴 대로이고 대조하지 않았다. 도구 이름 · 기능도 내레이션의 설명이다.


## 설명란

AI 에이전트로 앱을 쉽게 만드는 만큼, 해커도 에이전트로 남의 앱에 난 구멍을 쉽게 찾습니다. Rob Shocks가 앱을 집 한 채에 빗대 정리한 9가지 침입 경로를, 실제로 있었던 사고와 막는 도구를 하나씩 짝지어 살펴봅니다. 마지막에는 내 에이전트로 먼저 구멍을 찾는 점검 3단계를 정리합니다.

0:00 해커도 이제 AI 에이전트로 턴다
0:31 앱은 집 한 채, 들어올 길 9곳
0:51 1. 현관 매트 밑 열쇠: 비밀 키 유출과 Gitleaks
1:39 2. 현관문: 로그인 없이 열린 데이터베이스와 RLS
2:47 3. 도어록: 비밀번호 재사용과 2단계 인증
3:13 4. 복도: 남의 기록을 여는 접근 제어 구멍
4:07 5. 화면만 믿기: 검사는 서버에서
4:33 6. 입력이 명령이 될 때: SQL·프롬프트 인젝션
5:49 7. 뒷문: 남이 만든 패키지
6:34 8. 차고: 다 열린 설정과 권한
6:56 9. 서재: 기록과 백업
7:40 내 에이전트로 먼저 찾기: 점검 3단계
8:57 에이전트 말만 믿지 마라

원본 영상: Rob Shocks, How Hackers Will Get Into Your App (And Tools to Stop Them)
https://www.youtube.com/watch?v=TpQQXLCioDg

#AI보안 #바이브코딩 #클로드코드 #AI에이전트 #웹보안

> info.json `tags`: AI 보안 · AI 에이전트 · Claude Code · Gitleaks · Rob Shocks · SQL 인젝션 · Supabase RLS · 바이브 코딩 · 보안 점검 · 앱 보안 · 웹 해킹 · 클로드 코드 · 프롬프트 인젝션

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 원본 영상의 소리는 한 글자도 없다)

[00:00] 해커도 이제 AI 에이전트를 돌려서
[00:02] 남의 앱에 난 구멍을 찾습니다.
[00:14] 시키면 공개 저장소에 올라간 비밀
[00:16] 키, 자물쇠가 꺼진 데이터베이스가
[00:18] 줄줄이 나옵니다.
[00:19] 실제로 지난 달 AI로 만든 앱들에서
[00:22] 채팅 메시지 20만 건이 로그인 없이
[00:24] 읽혔습니다.
[00:25] 그럼 AI로 만든 내 앱은 어디가
[00:27] 열려 있을까요? 해커의 에이전트보다
[00:29] 내가 먼저 찾을 수 있을까요?
[00:31] 영상을 만든 롭쇼크스는 앱을 집 한
[00:34] 채에 빗댑니다.
[00:35] 현관 매트 밑 열쇠부터 현관문,
[00:37] 도어록, 복도, 뒷문, 차고,
[00:39] 서재까지 도둑이 들어올 길이 아홉
[00:41] 군데 있다는 거죠.
[00:42] [음악] 문마다 실제로 있었던 사고
[00:44] 하나와 막는 도구 하나를 짝지어 보여
[00:46] 줍니다.
[00:47] 화면에 나오는 리퀘스트는 [음악]
[00:48] 설명하려고 지어낸 가짜 앱이고요.
[00:51] 첫 번째 문은 현관 매트 밑
[00:53] 열쇠입니다. 앱이 깃허브나 AI
[00:55] 서비스, 데이터베이스를 쓰려면 내가
[00:58] [음악] 누구인지 증명하는 비밀 키가
[01:00] 필요해요.
[01:01] 이 키는 .env 파일에 넣고 깃에
[01:04] 올라가지 않게 막아 둡니다. 채팅창에
[01:06] [음악] 붙여 넣거나 코드에 그대로
[01:07] 적으면 안 되고요.
[01:14] [음악]
[01:19] [음악]
[01:33] 그래서 깃릭스 [음악] 같은 도구를
[01:34] 씁니다. 커밋하기 직전에 비밀 키가
[01:36] 섞였는지 보고 섞였으면 커밋을
[01:38] 멈춥니다.
[01:40] 두 번째 문은 [음악] 현관문, 열린
[01:42] 데이터베이스입니다.
[01:43] 가장 큰 사고가 여기서 났습니다.
[02:18] [음악]
[02:19] >> 왜 이런 일이 생길까요?
[02:20] 로그인 화면은 건물 정문일 뿐입니다.
[02:23] [음악] 정문 안쪽 사물함에 자물쇠가
[02:25] 없으면 주소만 알면 누구나 열 수
[02:27] 있죠.
[02:28] 데이터베이스에도 이 줄은 누가 볼 수
[02:30] 있나를 정하는 [음악] 자물쇠가
[02:32] 있습니다.
[02:32] 행수 중 보안, 줄여서 RLS라고
[02:34] 해요.
[02:35] 이걸 켜고 대화에 낀 사람만 그
[02:38] 메시지를 읽는다는 규칙을 쓰면
[02:39] 됩니다.
[02:40] 수파 베이스나 네온의 보안 점검
[02:42] 화면이 자물쇠 꺼짐 표를 알려 주고
[02:45] [음악] 규칙은 에이전트에게 써
[02:46] 달라고 해도 됩니다.
[02:48] 세 번째 문은 도어 록입니다.
[02:49] [음악]
[02:50] 비밀번호 하나로 다섯 군데를 쓰면 한
[02:52] 곳에서 새는 순간 나머지 문도 같이
[02:54] 열려요. [음악] 이걸 크리덴셜
[02:56] 스터핑이라고 부릅니다.
[02:58] 올해 6월 챗필드 앱 계정이 이렇게
[03:00] 뚫렸습니다.
[03:01] 다른 곳에서 샌 아이디와 비밀번호를
[03:03] 자동으로 넣어 본 거죠.
[03:04] [음악] 막는 법은 2단계
[03:06] 인증입니다. 비밀번호가 맞아도 인증
[03:08] 앱 코드를 한 번 더 묻는 거예요.
[03:10] 연달아 [음악] 틀리면 로그인을 잠시
[03:11] 막아 둡니다.
[03:13] 네 번째는 복도의 방문입니다.
[03:15] 로그인한 손님이 받은 건 자기 방
[03:17] 열쇠 하나인데 그 열쇠로 옆방까지
[03:19] 열린다면요?
[03:20] 화면 속 [음악] 밥은 주소 끝 숫자
[03:22] 하나만 바꿨는데 앨리스의 지원서가
[03:24] 그대로 나왔습니다.
[03:26] [음악]
[03:45] [음악]
[04:00] [음악]
[04:01] 이 규칙은 테스트로 남겨 둡니다.
[04:03] 코드가 바뀔 때마다 밥이 앨리스
[04:05] 기록을 못 읽는지 다시
[04:06] 확인되더라고요.
[04:08] 다섯 번째는 화면만 믿는 겁니다.
[04:10] 브라우저에서 도는 코드는 손님이 직접
[04:12] [음악] 열어보고 고칠 수 있어요.
[04:13] 손님이 계산서에 금액을 직접 적어내는
[04:15] 가게를 떠올려 보세요. 20유로짜리를
[04:18] 2유로로 고쳐내도 가게가 [음악]
[04:20] 다시 계산하지 않으면 그대로
[04:21] 결제됩니다.
[04:22] 로그인이나 권한 검사를 화면에만
[04:24] 넣어두면 화면을 건너뛰고 서버 주소로
[04:27] 바로 [음악] 들어오면 그만이죠.
[04:28] 그래서 검사는 서버에서 다시 하고
[04:30] 가격도 서버의 상품 목록에서 [음악]
[04:32] 꺼냅니다.
[04:33] 여섯 번째는 입력이 명령으로 바뀌는
[04:35] 문제입니다.
[04:37] 검색창에 쓴 글자가 데이터베이스
[04:39] [음악] 명령문에 그대로 이어붙으면
[04:40] 손님이 명령을 바꿔 쓸 수 있어요.
[04:42] 이게 SQL 인젝션입니다.
[04:44] 막는 법은 주문서에 빈칸을 [음악]
[04:46] 따로 두는 것과 같습니다. 명령은
[04:48] 명령 칸에, 손님이 쓴 값은 값
[04:50] 칸에만 넣는 거죠.
[04:52] 그러면 값 칸에 뭐라고 쓰든 그냥
[04:54] 글자일 [음악] 뿐입니다. 이걸
[04:55] 매개변수와 쿼리라고 부릅니다.
[05:28] 로비든 예시를 보면 사람에게 보이는
[05:31] 이슈는 평범한 버그인 것입니다.
[05:33] 그런데 에이전트가 읽는 원문 끝에는
[05:35] [음악]
[05:36] AI 에이전트는 분류하기 전에로
[05:38] 시작하는 숨은 주석이 붙어 있죠.
[05:40] 그래서 프롬프트 푸 같은 도구로 내
[05:42] AI 앱에 일부러 이런 공격을
[05:44] 넣어봅니다. [음악] 그리고 에이전트
[05:46] 권한은 좁게 줍니다. 뚫리더라도
[05:48] 피해가 작도록요.
[05:50] 일곱 번째는 뒷문, [음악] 남이
[05:52] 만든 패키지입니다.
[05:53] NPM 설치 한 줄이면 남의 코드가
[05:55] 내 프로젝트로 들어와요. [음악] 그
[05:57] 패키지가 또 다른 패키지를 데려오기도
[05:58] 하고요.
[05:59] 게다가 AI 에이전트는 [음악]
[06:01] 있지도 않은 패키지 이름을 지어내기도
[06:03] 합니다.
[06:04] 해커들은 AI가 자주 틀리는 그
[06:05] 이름을 먼저 등록해두고 기다리죠.
[06:08] [음악] 추천받은대로 설치하면 해커
[06:10] 코드가 들어옵니다.
[06:15] [음악]
[06:24] [음악]
[06:26] 에이키도의 세이프체인은 새로 나온
[06:27] 버전을 48시간 동안 설치하지 않는
[06:30] 게 기본값입니다.
[06:31] 그 사이 누군가 나쁜 버전을 찾아
[06:33] 내릴 시간을 버는 거죠.
[06:35] 여덟 번째는 착오, 잘못된
[06:37] 설정입니다. 처음 만들 때는 빨리
[06:39] 가려고 권한 체크박스를 다 켜죠.
[06:42] [음악] 안 쓰는 테스트 계정, 필요
[06:43] 이상 권한을 가진 배포 작업, 공개로
[06:45] 둔 저장소, 누구나 메인에 바로
[06:48] 올리는 설정까지요. [음악] 앱은 잘
[06:50] 돌아갑니다. 그게 문제예요.
[06:52] 에이전트는 이슈만 읽으면 되는데
[06:54] 키에는 [음악] 모든 권한이
[06:55] 들어있으니까요.
[06:57] 아홉 번째 문은 서재, 기록과
[06:59] 백업입니다. [음악]
[07:00] 이번에는 바깥 해커가 아닙니다.
[07:20] 보도에 따르면 커서 에이전트가 운영
[07:22] 데이터와 [음악] 최근 백업이 함께
[07:24] 든 저장 공간을 지웠고 걸린 시간은
[07:26] 9초였습니다. 결국 복구는 됐습니다.
[07:29] 그래서 백업은 권한이 다른 별도
[07:31] 장소에 두고 [음악] 실제로
[07:33] 되살려보는 연습까지 합니다. 로그도
[07:35] 남겨두세요. 호스팅 업체가 로그를
[07:37] 며칠 남기는지 부터 확인하면 됩니다.
[07:40] 해커의 에이전트보다 내가 먼저 찾을
[07:42] 수 있을까요? [음악]
[07:43] 해커가 에이전트로 구멍을 찾는다면
[07:46] 나도 같은 에이전트로 먼저 찾으면
[07:48] 됩니다. [음악]
[07:49] 남의 회사 구멍을 찾아 알려주고
[07:51] 포상금을 받는 버그 바운티라는 일도
[07:53] 있어요.
[07:54] 해커원이 1년 동안 지급한 포상금만
[07:56] 8,900만 [음악]
[07:57] 달러입니다.
[07:58] 로비 권한은 점검은 3단계입니다.
[08:00] 첫째, 깃 닉스로 저장소 기록 전체를
[08:03] 훑어 키와 토큰, 비밀번호를
[08:05] 찾습니다. [음악] 찾으면 지우는
[08:07] 걸로 끝내지 말고 폐기하고 새로
[08:09] 발급하세요.
[08:10] 둘째, [음악] 머지하기 전에
[08:12] 편집기에 있는 보안 리뷰를 돌립니다.
[08:15] 클로드 코드와 커서에 보안 리뷰
[08:16] 명령이 있어서 이번 브랜치에서
[08:18] [음악] 바뀐 부분부터 봅니다.
[08:20] 셋째, 저장소 전체를 깊게 보려면
[08:23] 클라우드 플레어의 보안 감사 스킬을
[08:25] [음악] 씁니다.
[08:25] 코드를 지도처럼 그리고 어디까지
[08:27] 봤는지 기록하고 찾은 문제는 새
[08:30] 에이전트가 다시 검증합니다.
[08:32] 클로드 버그 헌터라는 오픈 소스 스킬
[08:34] 묶음도 있습니다.
[08:35] 공개된 버그 바운티 보고서
[08:36] 681건에서 패턴을 뽑아 주제별
[08:39] 스킬로 묶었다고 하고 증거 확인과
[08:41] 심각도 판단, 보고서 작성 스킬도
[08:43] 들어 있어요. [음악]
[08:44] 단 이런 도구는 내 앱이나 정검
[08:47] 허가를 받은 대상에만 씁니다.
[08:48] [음악] 문서에도 그렇게 적혀
[08:49] 있어요.
[08:50] 또 엔트로픽 모델에는 공격용 보안
[08:52] 작업을 막는 안전 장치가 있어서 이런
[08:55] [음악] 요청은 거절될 수도
[08:56] 있습니다.
[08:57] 지금 배우는 중이라면 로비 권한을
[08:59] 연습을 해 보세요. [음악] 일부러
[09:00] 구멍을 심은 작은 연습 앱을
[09:02] 에이전트에게 만들게 하고 지금까지
[09:05] 나온 도구로 직접 찾아보는 거예요.
[09:18] [음악] 키는 지운 걸로 끝내지 말고
[09:19] 기록까지 뒤지고 검사는 화면이 아니라
[09:22] 서버에서 하고 점검은 [음악]
[09:24] 에이전트에게 맡기되 이유는 내가
[09:25] 이해하는 겁니다.
[09:27] 해커와 나, 쓰는 에이전트는 [음악]
[09:28] 같습니다. 차이는 누가 먼저 찾느냐
[09:30] 뿐이에요.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 내레이션의 오독(*로비든* → *lobbying*)까지 옮긴다. 무캡션 여덟 곳(약 3분 5초 — 영상의 32%))

[00:00] Hackers are now running AI agents to
[00:06] find vulnerabilities in other people's
[00:13] apps. When instructed, they find secret
[00:15] keys in public repositories and
[00:17] databases with the locks turned off, one
[00:18] after another.
[00:19] In fact, last month, 200,000 chat
[00:21] messages from AI-generated apps were
[00:23] read without even logging in.
[00:25] So, which parts of your AI-generated app
[00:27] might be left open?
[00:28] Can you find them before a hacker's
[00:30] agent does?
[00:31] Rob Schocks, who created the video,
[00:33] compares an app to a house.
[00:35] From the key under the doormat to the
[00:37] front door, door lock, hallway, back
[00:38] door, garage, and study, there are nine
[00:40] ways for a thief to break in.
[00:42] For each door, he pairs a real-world
[00:44] incident with a tool to prevent it.
[00:47] The "Requests" shown on the screen is a
[00:48] fake app created for the sake of the
[00:50] explanation.
[00:51] The first door is the key under the
[00:53] doormat.
[00:54] To use GitHub, AI services, or a
[00:56] database, an app needs a secret key to
[00:59] prove who you are.
[01:01] You should put this key in a .env file
[01:03] and block it from being uploaded to Git
[01:05] .
[01:06] You must not paste it into a chat window
[01:07] or write it directly into your code.
[01:33] That is why we use tools like GitLeaks.
[01:35] It checks if a secret key is mixed in
[01:36] right before you commit, and stops the
[01:38] commit if it is.
[01:40] The second door is the front door, an
[01:42] open database. The biggest incidents
[01:44] happened right here.
[02:19] >> Why does this happen?
[02:20] The login screen is just the building's
[02:22] front door.
[02:23] If the lockers inside the front door
[02:25] have no locks, anyone who knows the
[02:26] address can open them.
[02:28] Databases also have locks that determine
[02:30] who can see which row of data.
[02:32] It is called Row Level Security, or RLS
[02:34] for short.
[02:36] You just need to turn this on and write
[02:37] a rule that only people involved in the
[02:38] conversation can read those messages.
[02:40] The security dashboard in Supabase or
[02:42] Neon will alert you if the lock is off,
[02:44] and you can even ask an AI agent to
[02:46] write the rule for you.
[02:48] The third door is the door lock.
[02:50] If you use one password for five
[02:51] different sites, the moment it leaks
[02:53] from one, all the other doors open too.
[02:55] This is called credential stuffing.
[02:58] In June of this year, Chatfield app
[02:59] accounts were breached this way.
[03:01] They automatically tried IDs and
[03:02] passwords that leaked from elsewhere.
[03:04] The way to block it is two-factor
[03:06] authentication. Even if the password is
[03:08] correct, it asks for an additional
[03:09] authentication app code. If they get it
[03:10] wrong repeatedly, you temporarily block
[03:12] logins.
[03:13] The fourth door is the room door in the
[03:14] hallway.
[03:15] What if a logged-in guest receives only
[03:17] their own room key, but that key can
[03:18] also open the room next door?
[03:20] Bob on the screen just changed one digit
[03:22] at the end of the URL, and Alice's
[03:24] application appeared immediately.
[04:01] You should keep this rule as a test.
[04:03] Every time the code changes, it
[04:04] re-verifies that Bob cannot read Alice's
[04:06] records.
[04:08] The fifth door is trusting the screen
[04:09] alone.
[04:10] Code running in the browser can be
[04:11] opened and modified by the user.
[04:13] Think of a store where customers write
[04:15] the total amount on the bill themselves
[04:16] .
[04:17] If they change a 20-euro item to 2 euros
[04:19] , it will go through if the shop doesn't
[04:21] verify the calculation.
[04:22] If you only check logins or permissions
[04:24] on the UI, users can just skip the
[04:26] screen and go straight to the server
[04:27] address.
[04:28] That’s why checks must be done on the
[04:30] server, and prices should be pulled from
[04:31] the server's product list.
[04:33] The sixth issue is when input turns into
[04:35] a command.
[04:37] If text entered in a search box is
[04:38] appended directly to a database command
[04:40] , the user can rewrite the command. This
[04:43] is called SQL injection.
[04:45] The way to block it is like providing
[04:46] separate fields on an order form.
[04:48] Commands go in the command field, and
[04:50] user values go only in the value field.
[04:52] Then, no matter what is written in the
[04:53] value field, it remains just text. This
[04:55] is what we call parameterized queries.
[05:29] Looking at the lobbying example, the
[05:30] issue visible to humans looks like a
[05:32] typical bug.
[05:34] But at the end of the text the agent
[05:35] reads, there is a hidden note starting
[05:38] with "Before the AI agent classifies...
[05:40] " So, use tools like Promptfoo to
[05:41] intentionally test these attacks on your
[05:44] AI app.
[05:45] Also, keep the agent's permissions
[05:46] strictly limited. This way, the damage
[05:48] is minimized even if it’s breached.
[05:50] The seventh issue is the backdoor:
[05:51] third-party packages.
[05:53] A single NPM install command brings
[05:55] someone else's code into your project.
[05:57] That package might even pull in other
[05:58] packages.
[05:59] Furthermore, AI agents sometimes invent
[06:01] the names of packages that don't exist.
[06:04] Hackers register those frequently
[06:05] hallucinated names in advance and wait.
[06:08] If you install what the AI recommends,
[06:09] you end up with hacker code.
[06:26] A-Key-Do’s Safe Chain defaults to not
[06:28] installing new versions for 48 hours.
[06:31] This buys time for someone to discover
[06:33] and take down malicious versions.
[06:35] The eighth issue is human error:
[06:36] misconfiguration.
[06:38] When starting out, we often check all
[06:40] permission boxes to move faster.
[06:42] Unused test accounts, deployment tasks
[06:44] with excessive permissions, public
[06:46] repositories, and settings allowing
[06:47] anyone to push to main.
[06:49] The app runs just fine. That is the
[06:51] problem. The agent only needs to read
[06:54] issues, but the key holds all
[06:55] permissions.
[06:57] The ninth door is the library: records
[06:59] and backups.
[07:00] This time, it’s not an outside hacker.
[07:20] Reports say a Cursor agent deleted
[07:22] storage containing both production data
[07:24] and recent backups in just 9 seconds.
[07:27] Eventually, it was recovered.
[07:30] So, keep backups in a separate location
[07:32] with different permissions and practice
[07:33] restoring them. Make sure to keep logs
[07:36] as well. Start by checking how many days
[07:38] your hosting provider keeps their logs.
[07:40] Can I find the vulnerability before a
[07:42] hacker's agent does?
[07:44] If a hacker uses an agent to find a hole
[07:46] , I can use the same agent to find it
[07:48] first.
[07:49] There’s also something called a bug
[07:50] bounty, where you get paid for finding
[07:51] and reporting vulnerabilities in other
[07:53] companies 'systems.
[07:54] HackerOne paid out 89 million dollars in
[07:56] bounties in just one year.
[07:58] Lobbying for security authority is a
[07:59] three-step process. First, use GitLeaks
[08:02] to scan the entire repository history
[08:04] for keys, tokens, and passwords.
[08:06] When you find them, don't just delete
[08:08] them—revoke them and issue new ones.
[08:11] Second, run a security review in your
[08:12] editor before merging your code.
[08:15] Claude Code and Cursor have security
[08:16] review commands that focus on the
[08:18] changes in the current branch.
[08:20] Third, to examine the entire repository
[08:22] in depth, use Cloudflare's security
[08:24] audit skills.
[08:26] It maps out the code, tracks progress,
[08:28] and has a new agent verify any issues
[08:30] found.
[08:32] There is also an open-source skill set
[08:33] called Claude Bug Hunter.
[08:36] It claims to have distilled patterns
[08:37] from 681 public bug bounty reports into
[08:39] themed skills, including evidence
[08:41] verification, severity assessment, and
[08:42] report writing.
[08:44] However, only use these tools on your
[08:46] own apps or targets you have permission
[08:48] to audit. That is also stated in the
[08:49] documentation.
[08:51] Also, Anthropic models have safeguards
[08:52] against offensive security tasks, so
[08:54] some requests might be rejected.
[08:57] If you are currently learning, try
[08:58] practicing lobbying for security
[08:59] authority.
[09:00] Have an agent create a small practice
[09:02] app with intentional vulnerabilities,
[09:04] then try to find them yourself using the
[09:06] tools mentioned.
[09:18] Don't just delete keys—dig through the
[09:20] history, perform scans on the server
[09:21] rather than the screen, and let the
[09:23] agent handle the audit, but make sure
[09:25] you understand the' why. 'The agent that
[09:27] the hacker and I use is the same. The
[09:29] only difference is who finds the
[09:30] vulnerability first.
