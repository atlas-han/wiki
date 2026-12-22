---
title: "에이전트가 LLM에 묻는 일, 상당수는 과하다 | Michelle Chen"
type: video
source: https://www.youtube.com/watch?v=mV5A1KlUKng
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:06
published: 2026-12-03
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:06, 공식 챕터 8, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Cloudflare Workers AI 그룹 PM Michelle Chen의 AI Engineer Code Summit 발표(Why Cloudflare Became a Neolab)를 따라간다 — CDN에서 개발 플랫폼으로 · '모델은 작아진다'는 2023년 가설과 빗나감 · 거대 모델 서빙으로 선회 · 동풍(TypeSafe의 System 1 모델) · 2주 만에 만든 Clef · 값을 뽑는 Clairic · 빨간불 CI 데모(비용 72% · LLM 토큰 94% 감소) · 틀린 게 아니라 일렀다. ⚠️ 발표 원음의 글자는 캡션에 없다 — 발췌 자리 다섯 곳(약 1분 51초 — 영상의 20%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=mV5A1KlUKng
**Channel**: Tech Bridge · **Duration**: 9:06 · **Published**: 2026-12-03

> **게시일.** info.json `upload_date` **`20261203`**, `timestamp` 1796288421(= 2026-12-03 09:00:21 UTC = **2026-12-03 18:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다** — 12-02~12-21 launchd 회차가 전부 `claude` OAuth 만료로 실패해 3주 밀린 backlog(42편)의 하나다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp(2026.03.17)가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified` — 앞선 회차들의 `variant=gemini`와 이름이 다르다) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*Is this urgent? Even to ask this simple question, an agent calls an LLM.*) 화자를 3인칭(*Michelle Chen also admits*)으로 부르며 같은 줄이 두 번씩 찍힌 구간이 있다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **발표 원음은 한 글자도 잡히지 않았다.** 두 트랙 어디에도 Michelle Chen의 영어 문장이 없다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 다섯 곳: 02:48~03:20 · 03:38~03:51 · 04:16~04:42 · 07:18~07:53 · 08:39~08:45 — 합쳐 약 1분 51초 — 영상의 20%. ko-orig는 02:48~03:20 사이에 `[음악]` 표시가 세 번 끼어 경계가 셋으로 갈린다(일곱 곳).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: **System 1 모델 설명 뒤의 발췌(02:48~03:20)** · System 1 / System 2 이름 설명 뒤(03:38~03:51) · **정말 할지 고민한 일주일의 내용(04:16~04:42)** — 설명란의 *주말 48시간 학습* 이전 사정 · **데모 실행 화면(07:18~07:53)** · 사용 사례 뒤(08:39~08:45).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *클라우드 플레어* → Cloudflare, *미셸 첸 · 미셸 체* → Michelle Chen(설명란), *워커스 AI* → Workers AI(설명란), *워커스 · 듀러블 오브젝트* → Workers · Durable Objects, *챗 GPT* → ChatGPT, *키미 · GLM · 딥시크* → Kimi · GLM · DeepSeek, *타입세이프* → TypeSafe(위키 [[typesafe-ai]]), *재비 · 잽* → **Jev 로 판독**(위키 [[jev]] — TypeSafe의 System 1 모델. 더빙은 *Xabi*, 설명란은 이름을 적지 않는다), *클랩* → Clef(설명란 · 블로그 링크 *clef-decision-models*, 더빙 *Clap*), *클리어릭 · 클리어링 · 클러릭* → Clairic(설명란, 더빙 *Claric · Clear-Rig*), *클레버 플래시* → Clef Flash 로 보인다(추정 — 더빙 *Clever-Flash*, 설명란에 없음), *제이슨* → JSON, *그런 다 마지막 칸* → 그런데 마지막 칸, *다 가져졌습니다* → 다 갖춰졌습니다(더빙 *had everything*), *출발 이틀* → 주말 이틀(설명란 *주말 48시간*), *비슷한 뇌물로* → 비슷한 매물로(추정, 더빙 *similar examples*).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *같은 결정을 LLaMA와 맞붙이면*(05:02) · *LLaMA에 보내기엔 과하죠*(05:22~05:25) — 문맥상 *LLM* 으로 읽히나 캡션과 더빙 둘 다 *LLaMA* 다. 비교 상대로 이름이 나온 것은 *GLM 5.3* 이다. ② *75억 파라미터가 최전선이던 모델*(01:33~01:37) — 더빙도 *7.5 billion*. 어느 모델인지는 캡션에 없다. ③ *3주 동안 내놓은 모델이 모두 네 개*(05:30~05:31) — 나머지 둘이 무엇인지는 캡션에 없다(Clef Flash가 그중 하나일 수 있다 — 추정).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(*Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare*, `cYcYfM9Mvwo`)와 Cloudflare 블로그 *Introducing Clef* 를 열지 않았다. 수치(72% · 94% · 0.25초 · 6초 · 20배 · 83% · 31,000 → 1,900 토큰 · 도구 40 → 10 · 로그 8,000 토큰 · 필드 여섯 개)와 날짜(9월 15일 · 9월 26~27일 · 10월 1일 · 2026년 3월)는 내레이션이 옮긴 대로이고 대조하지 않았다. *AI Engineer Code Summit* 이라는 행사 이름은 설명란에만 있다.


## 설명란

"이거 급한 일이야?" 이런 질문 하나에도 에이전트는 LLM을 부르고, 몇 초와 LLM 요금을 다 냅니다.

클라우드플레어 Workers AI를 맡은 Michelle Chen의 AI Engineer Code Summit 발표를 정리했습니다. "모델은 작아진다"는 2023년 가설이 빗나가 거대 모델 서빙으로 돌아섰던 CDN 회사가, 시스템 원(결정) 모델이 나오자 주말 48시간 학습으로 Clef를 만들고 값을 뽑는 Clairic까지 내놓은 이야기입니다. 빨간불 CI를 분류하는 데모에서는 같은 답을 내면서 비용이 72%, LLM 토큰이 94% 줄었습니다.

타임라인
0:00 인트로
0:26 네트워크 회사의 출발점
1:09 모델은 작아진다는 가설
2:14 동풍이 불다
3:59 2주 만에 만든 Clef
5:26 값을 뽑는 Clairic
6:28 데모: 빨간불 CI 분류
8:19 틀린 게 아니라 일렀다

참고
- 원본 발표: Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare (AI Engineer) https://www.youtube.com/watch?v=cYcYfM9Mvwo
- Introducing Clef (Cloudflare 블로그): https://blog.cloudflare.com/clef-decision-models/

#Cloudflare #LLM #AI에이전트 #Clef #Clairic #AIEngineer

> info.json `tags`: AI Engineer · AI 에이전트 · Clairic · Clef · Cloudflare · LLM · Michelle Chen · System One · Workers AI · 클라우드플레어

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 발표 원음의 글자는 한 자도 없다 — 발췌 자리 다섯 곳(약 1분 51초 — 영상의 20%)은 무캡션)

[00:00] 이거 급한 일이야? 이 한마디를 물을
[00:02] 때도 에이전트는 LLM을 부릅니다.
[00:05] 급한 일인가, 어느 팀일인가, 총액은
[00:07] 얼마인가. 답은 예, 아니오나 숫자
[00:09] 하나인데 몇 초를 기다리고 LLM
[00:11] 요금을 다 냅니다.
[00:12] 클라우드 플레어가 이런 일을 작은
[00:14] 모델에 넘겨 봤습니다. 답은
[00:15] 같았습니다. 그런데 비용은 72%,
[00:18] LLM 토큰은 94% 줄었습니다.
[00:20] 그 작은 모델은 CDN 회사가 주말
[00:22] 이틀 만에 직접 학습시킨 겁니다. 왜
[00:24] 그렇게까지 했을까요?
[00:26] 발표자는 클라우드 플레어의 그룹 PM
[00:28] 미셸 첸입니다. 자기 네트워크에서
[00:30] AI 모델을 돌려주는 서비스 워커스
[00:32] AI를 맡고 있습니다.
[00:34] 발표 제목은 클라우드 플레어는 왜
[00:36] 네오랩이 됐나. 네오랩은 모델을 직접
[00:38] 학습하는 새 AI 연구소를 부르는
[00:40] 말입니다. 클라우드 플레어의 출발점은
[00:42] CDN입니다. 요청이 지구 반대편
[00:44] 서버까지 가지 않도록 사용자 가까운
[00:46] 곳에 사본을 두고 대신 내 주는
[00:47] 서비스죠.
[00:49] 슬라이드 마지막 줄이 이 회사가 늘
[00:50] 따지는 기준입니다. CDN은 사용자
[00:52] 와의 거리 만큼만 빠르다. 클라우드
[00:54] 플레어는 전 세계에 깔린 이 컴퓨터로
[00:56] 뭘 더 할 수 있을지 묻습니다.
[00:58] 2017년에는 서버리스 함수인
[01:00] 워커스를 이어서 상태를 가진 듀러블
[01:02] 오브젝트와 컨테이너를 내놓습니다.
[01:04] 저장소까지 붙이면서 사용자 가까이에서
[01:06] 코드와 데이터가 함께 도는 개발
[01:07] 플랫폼이 됐습니다.
[01:09] 그리고 2023년 챗 GPT가
[01:11] 터집니다. 클라우드 플레어는 네트워크
[01:13] 곳곳에 GPU를 넣고 워커스 AI를
[01:15] 시작합니다. 중앙 데이터 센터 한
[01:17] 곳이 아니라 사용자 가까이 흩어진
[01:20] GPU입니다. 이때 세운 가설이 이
[01:22] 한 줄입니다. 모델은 작아진다.
[01:24] 모델이 작아지면 계산은 금방 끝나니
[01:26] 결국 사용자 와의 거리가 속도를 가를
[01:28] 거라는 계산이었죠. 거리라면 클라우드
[01:30] 플레어가 제일 자신 있는 분야였고요.
[01:33] 결과는 정반대였습니다. 75억
[01:35] 파라미터가 최전선이던 모델이 지금은
[01:37] 2조 8천억 개까지 커졌습니다.
[01:39] 데이터를 더 넣고 파라미터를 늘릴
[01:41] 수록 모델이 똑똑해졌으니까요.
[01:43] 그러자 네트워크 거리는 점점 덜
[01:45] 중요해졌습니다. 그래서 방향을
[01:46] 틉니다. 2026년 3월부터 키미,
[01:49] GLM, 딥시크 같은 조 단위 거대
[01:52] 모델을 서버리스로 서빙하기
[01:53] 시작합니다.
[01:54] 미셸 첸도 꽤 늦은 결정이었다고
[01:56] 인정합니다. 인프라 이야기와는 안
[01:58] 맞았지만 개발 플랫폼에는 맞았다는
[02:00] 거죠.
[02:00] 그렇게 2026년 에이전트에 필요한
[02:03] 게 다 가져졌습니다. 인프라,
[02:05] 컴퓨트, 저장소, 그리고 거대 모델.
[02:07] 이른 바 에이전트 클라우드입니다.
[02:09] 그런 다 마지막 칸이 비어
[02:11] 있었습니다. 늘 한 조각이 빠진
[02:12] 느낌이었다고 합니다.
[02:14] 여기서 그녀는 중국 속담 하나를
[02:16] 꺼냅니다. 모든 준비가 끝났는데
[02:18] 동풍만 없다.
[02:19] 바람이 언제 어디서 올지는 모르지만
[02:22] 불면 바로 움직여야 한다는 뜻으로요.
[02:24] 그 바람은 2026년 9월에
[02:26] 불었습니다.
[02:27] 타입세이프라는 회사가 재비라는 모델을
[02:29] 내놓으며 시스템 1 모델이라는 개념을
[02:31] 들고 나왔죠.
[02:32] LLM은 답을 한 토큰씩 써
[02:34] 내려갑니다. 그래서 몇 초가 걸리죠.
[02:36] 시스템 1 모델은 입력을 딱 한 번
[02:38] 훑고 미리 정한 답마다 확률을
[02:40] 매깁니다.
[02:41] 급한 가에는 예의 확률, 어느
[02:43] 팀인가에는 팀마다 확률.
[02:45] 걸리는 시간은 밀리초 단위입니다.
[02:57] [음악]
[03:06] [음악]
[03:11] [음악]
[03:20] 그래서 일을 나눕니다. 결정하고
[03:22] 분류하고 뽑아내는 일은 작고 빠른
[03:24] 시스템 1 모델에, 글을 쓰고
[03:26] 추론하고 계획하는 일은 거대 LLM,
[03:28] 시스템 2에.
[03:30] 사람이 직관으로 빨리 판단하는 쪽과
[03:32] 천천히 따져보는 쪽을 부르는 이름에서
[03:33] 나왔습니다. 하나는 밀리초, 하나는
[03:36] 초 단위로 움직입니다.
[03:51] 모델이 작으면 계산은 순식간에 끝나고
[03:54] 다시 네트워크 거리가 속도를
[03:55] 가릅니다. 사용자 가까이 GPU를
[03:57] 깔아둔 회사에 유리한 구조죠.
[03:59] 문제는 재비 공개되지 않은 모델이라는
[04:01] 점이었습니다. 클라우드 플레어가 자기
[04:03] 네트워크에 올려 돌릴 수 없었죠.
[04:05] 그래서 직접 만들기로 합니다. 날짜를
[04:07] 보면 이렇습니다. 9월 15일에 잽이
[04:10] 나오고 4일 뒤에 첫 실험, 그리고
[04:12] 정말 할지 일주일 후 고민합니다.
[04:42] 9월 26일과 27일 출발 이틀
[04:44] 학습, 그리고 10월 1일에 출시.
[04:46] 잽이 나오고 2주 남짓 만입니다.
[04:48] 그렇게 나온 모델이 클랩입니다. 쓰는
[04:50] 법은 API 한 번 호출해요. 상황을
[04:52] 적고 질문을 붙입니다. 이 요청을
[04:54] 급한가? 어느 팀이 맡아야 하나?
[04:57] 그러면 급할 확률과 팀별 확률이
[04:58] 돌아옵니다. 가중치도 아파치
[05:00] 라이선스로 공개했습니다.
[05:02] 같은 결정을 LLaMA와 맞붙이면
[05:03] 이렇습니다. 클랩은 0.25초,
[05:05] GLM 5.3은 6초가 넘습니다.
[05:08] 20배 빠르고 입력 토큰 100만
[05:09] 개당 값은 83% 쌉니다. 출력
[05:12] 토큰에는 아예 돈을 받지 않고요.
[05:14] 그런데 과한 건 결정만이
[05:15] 아니었습니다.
[05:16] 송장 총액은 얼마인지, 이게 어느
[05:18] PR 얘기인지, 언제 배송되는지.
[05:20] 답이 보기 중 하나가 아니라 숫자,
[05:22] 날짜, 아이디인 질문들입니다. 이것도
[05:25] LLaMA에 보내기엔 과하죠.
[05:27] 그래서 3주 뒤 두 번째 모델
[05:28] 클리어릭이 나옵니다.
[05:30] 3주 동안 내놓은 모델이 모두 네
[05:31] 개였다고 하죠.
[05:32] 클리어릭은 보기를 미리 늘어놓을 수
[05:34] 없는 답을 받습니다.
[05:35] 송장 번호를 뽑아내고 금액을 계산하고
[05:38] 비슷한 뇌물로 집값을 어림하고 내일
[05:40] 값을 예측합니다.
[05:41] 답마다 확신도 점수가 붙고요.
[05:44] 세상의 입력은 깔끔한 제이슨으로 오지
[05:45] 않습니다.
[05:46] 메일, 트윗, 슬랙 메시지처럼 제
[05:48] 멋대로죠.
[05:50] 클리어릭은 그런 글에서 값을 뽑아
[05:52] 타입이 정해진 제이슨으로 돌려줍니다.
[05:54] 에이전트가 바로 쓸 수 있는
[05:55] 모양으로요.
[05:56] 코드도 단순합니다. 인보이스 번호,
[05:58] 발행일, 30일 안에 지급, 팔레트
[06:00] 네 개, 배송비까지 적힌 문장을
[06:02] 그대로 넣습니다.
[06:04] 그리고 송장 번호, 만기일 총액을
[06:05] 달라고 하면 타입에 맞는 값이나 빈
[06:07] 값이 확신도 함께 돌아옵니다.
[06:10] 이제야 칸이 다 찼습니다. 인프라,
[06:12] 컴퓨트, 저장소, 거대 모델, 그리고
[06:14] 비어 있던 마지막 칸에 클랩과
[06:16] 클리어링.
[06:17] 모델이 직접 만드는 네오랩이 된
[06:19] 거죠.
[06:20] 미셸 체는 네오랩이 된다는 건 없는
[06:22] 걸 직접 만들 수 있다는 뜻이라고
[06:23] 말합니다.
[06:24] 필요한 모델이 공개되지 않았다고 손
[06:26] 놓고 기다리지 않아도 된다는 거죠.
[06:28] 그럼 실제로 얼마나 차이가 날까요?
[06:30] 데모 과제는 CI가 빨간 불인 PR
[06:32] 하나입니다.
[06:33] 왜 실패했는지 다시 돌릴지, 코드를
[06:35] 고칠지 묻습니다.
[06:36] 에이전트가 쓸 수 있는 도구는
[06:38] 40개, 빨간 작업은 두 개인데
[06:40] 하나는 진짜 버그, 하나는 가끔
[06:41] 실패하는 테스트입니다.
[06:43] 보통의 에이전트는 매 단계를 거대
[06:45] LLM이 정합니다.
[06:46] PR을 가져오고 생각하고 실패한
[06:48] 작업을 보고 또 생각하고 로그를 읽고
[06:50] 또 생각합니다.
[06:52] 그렇게 LLM과 다섯 번 반복하고
[06:54] 매번 도구 설명 40개를 통째로
[06:55] 보내고 날것의 로그 8,000 토큰을
[06:57] 문맥에 밀어 넣습니다.
[06:59] 같은 에이전트에 시스템 1을 붙이면
[07:01] 이렇게 됩니다.
[07:02] 먼저 클레버 플래시가 도구 40개 중
[07:04] 필요한 열 개만 고릅니다.
[07:05] 클리어링이 질문에서 PR 번호 같은
[07:07] 인자를 뽑고 평범한 코드가 그
[07:09] 도구들을 부릅니다.
[07:10] 로그도 클리어링이 읽고 필요한 필드
[07:12] 여섯 개만 넘깁니다.
[07:14] LLM은 마지막에 딱 한 번 판단만
[07:16] 합니다.
[07:52] 현장 와이파이 탓에 숫자는 흔들렸지만
[07:54] 열 번씩 돌린 중간 값이 슬라이드에
[07:56] 있습니다. 거의 두 배 빠르고 비용은
[07:58] 72% 줄었습니다.
[08:00] LLM 호출은 다섯 번에서 한
[08:02] 번으로, LLM 토큰은
[08:03] 31,000개에서 1,900개로
[08:05] 줄었습니다. 94% 감소입니다.
[08:08] 다만 LLM을 버리자는 얘기는
[08:09] 아닙니다. 시스템 원과 시스템 2가
[08:11] 같이 일합니다.
[08:13] LLM은 정말 생각이 필요한 일에
[08:14] 쓰고 아낀 시간과 계산으로 더 많은
[08:17] 일을 동시에 돌리라는 거죠.
[08:19] 사람들은 벌써 이걸로 여러 가지를
[08:20] 만들고 있다고 합니다. 파란 칸은
[08:22] 클랩입니다.
[08:23] 위험한 도구 호출을 실행 전에 막고
[08:25] 수상한 가입 메일에 점수를 매기고
[08:27] 코드 변경을 분류해 자동 승인합니다.
[08:29] 초록 칸은 클러릭입니다. 웹페이지에서
[08:32] 가격과 날짜를 뽑고 고객 메일 한
[08:34] 통에서 주문 번호와 파손 내용, 결제
[08:36] 금액을 뽑아냅니다.
[08:44] 클라우드 플레어는 작은 모델에
[08:46] 걸었다가 빗나갔고 거대 모델로
[08:48] 돌아섰다가 바람이 바뀌자 작은 모델을
[08:50] 직접 만들었습니다.
[08:51] 틀린 게 아니라 일렀던 셈이죠.
[08:53] 지금 에이전트의 모든 단계에 LLM을
[08:56] 부르고 있다면 그 중 몇 단계는 예,
[08:58] 아니오나 숫자 하나를 묻는 질문일지
[09:00] 모릅니다. 그 질문은 LLM한테
[09:02] 묻기엔 과합니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용(*Xabi* · *Clap* · *Claric* 등 고유명사 표기 대조). 같은 줄이 두 번씩 찍힌 구간이 있다)

[00:00] Is this urgent? Even to ask this simple
[00:02] question, an agent calls an LLM.
[00:05] Is it urgent, which team is it for, what
[00:06] is the total amount? The answer is just
[00:08] a yes, no, or a number, yet we wait
[00:10] seconds and pay the full LLM fee.
[00:12] Cloudflare tried offloading these tasks
[00:14] to a smaller model. The answers were the
[00:16] same. But costs dropped by 72%, and LLM
[00:18] tokens by 94%.
[00:20] That small model was trained in-house by
[00:22] the CDN company in just two days over a
[00:23] weekend.
[00:24] Why go to such lengths?
[00:26] The speaker is Michelle Chen, Group PM
[00:28] at Cloudflare.
[00:30] She leads Workers AI, a service that
[00:32] runs AI models on their network.
[00:34] The talk is titled: Why Cloudflare
[00:35] became a Neo-Lab. "Neo-Lab" refers to
[00:37] their new AI research lab that trains
[00:39] models from scratch.
[00:40] Cloudflare started as a CDN.
[00:43] It’s a service that stores copies near
[00:45] users so requests don’t have to travel
[00:46] halfway around the globe.
[00:49] The last line of the slide is the
[00:50] standard this company always lives by. A
[00:51] CDN is only as fast as its distance from
[00:53] the user.
[00:54] Cloudflare asked what else they could do
[00:56] with this network of computers spread
[00:57] worldwide.
[00:58] In 2017, they launched the serverless
[01:00] function Workers, followed by stateful
[01:01] Durable Objects and containers.
[01:04] By adding storage, it became a dev
[01:05] platform where code and data run right
[01:07] next to the user.
[01:09] Then, in 2023, ChatGPT exploded.
[01:12] Cloudflare placed GPUs throughout their
[01:14] network and launched Workers AI.
[01:16] Not in one central data center, but via
[01:19] GPUs scattered close to users. The
[01:21] hypothesis they established then was
[01:22] this single line. Models will get
[01:23] smaller.
[01:24] They calculated that if models were
[01:25] small, computation would be instant,
[01:27] making physical distance the deciding
[01:28] factor for speed. And distance was the
[01:30] area Cloudflare was most confident in.
[01:33] The results were the complete opposite.
[01:34] Models that were at the forefront with
[01:36] 7.5 billion parameters have now grown to
[01:38] 2.8 trillion.
[01:39] Because adding more data and parameters
[01:41] made the models smarter.
[01:43] As a result, network distance became
[01:44] less and less important.
[01:46] So, they changed course. From March 2026
[01:48] , they began serving trillion-parameter
[01:50] giant models like Kimi, GLM, and
[01:52] DeepSeek serverlessly.
[01:54] Michelle Chen admits it was a rather
[01:56] late decision. It didn't fit their
[01:57] infrastructure narrative, but it did fit
[01:59] the developer platform.
[02:01] By 2026, they finally had everything
[02:03] needed for agents.
[02:04] Infrastructure, compute, storage, and
[02:06] giant models. The so-called "Agent Cloud
[02:08] ."
[02:09] Yet, the final slot remained empty.
[02:12] They always felt like one piece was
[02:13] missing.
[02:14] Here, she brings up a Chinese proverb.
[02:17] Everything is ready, except for the east
[02:18] wind.
[02:19] It means you don't know when or where
[02:21] the wind will blow, but when it does,
[02:22] you must move immediately.
[02:24] That wind blew in September 2026.
[02:27] A company called TypeSafe released a
[02:29] model named Xabi and introduced the
[02:30] concept of a System 1 model.
[02:32] LLMs write out their answers one token
[02:34] at a time. So, it takes several seconds
[02:35] .
[02:36] A System 1 model scans the input once
[02:38] and assigns a probability to each
[02:39] predetermined answer.
[02:41] Probabilities for "Is it urgent?", or
[02:42] for each team regarding "Which team is
[02:44] it?".
[02:45] The time it takes is in the millisecond
[02:46] range.
[03:20] So, they divide the work. Deciding,
[03:22] classifying, and extracting are for the
[03:24] small, fast System 1 model, while
[03:26] writing, reasoning, and planning are for
[03:28] the giant LLM, the System 2.
[03:30] The name comes from how humans use
[03:31] intuition for quick judgments versus
[03:32] taking time to think things through.
[03:34] One works in milliseconds, the other in
[03:36] seconds.
[03:51] When a model is small, computation is
[03:53] instant, and network distance becomes
[03:54] the deciding factor for speed. It’s a
[03:56] structure that favors companies that
[03:57] have GPUs deployed close to the user.
[03:59] The problem was that Xabi was a
[04:01] closed-source model.
[04:02] Cloudflare couldn't host and run it on
[04:04] their own network.
[04:05] So, they decided to build their own. If
[04:07] you look at the dates, it goes like this
[04:08] . Xabi is released on September 15, the
[04:10] first experiment is 4 days later, and a
[04:12] week after that, they consider if they
[04:13] should really do it.
[04:42] Two days of training between September
[04:44] 26 and 27, and the launch on October 1.
[04:46] It’s just over two weeks since Xabi came
[04:47] out.
[04:48] The model that emerged from that is Clap
[04:49] . You use it by making a single API call
[04:51] . You write down the situation and
[04:53] attach the question. "Is this request
[04:54] urgent?""Which team should handle it?"
[04:57] Then, it returns the probability of
[04:58] urgency and the probability for each
[04:58] team. They also released the weights
[05:00] under an Apache license.
[05:02] When you pit the same decision against
[05:03] LLaMA, it looks like this. Clap takes
[05:05] 0.25 seconds, while GLM 5.3 takes over 6
[05:07] seconds.
[05:08] It is 20 times faster, and the cost per
[05:10] million input tokens is 83%cheaper. And
[05:11] they don't even charge for output tokens
[05:13] at all.
[05:14] But it wasn't just decisions that were
[05:15] being handled.
[05:16] What is the invoice total, which PR is
[05:18] this about, when will it be shipped?
[05:21] These are questions where the answer
[05:22] isn't one of the options, but a number,
[05:23] a date, or an ID. This, too, is overkill
[05:25] to send to LLaMA.
[05:27] So, three weeks later, the second model
[05:28] , Claric, is released.
[05:30] They say they released a total of four
[05:31] models in those three weeks.
[05:32] Claric handles answers where the options
[05:34] cannot be laid out in advance.
[05:36] It extracts invoice numbers, calculates
[05:37] amounts, estimates house prices with
[05:39] similar examples, and predicts
[05:40] tomorrow's prices.
[05:41] It even attaches a confidence score to
[05:42] every answer.
[05:44] Real-world input doesn't come in neat
[05:45] JSON format.
[05:47] Emails, tweets, and Slack messages are
[05:48] all over the place.
[05:50] Clear-Rig extracts values from such text
[05:52] and returns them as typed JSON.
[05:54] In a format that agents can use right
[05:55] away.
[05:56] The code is simple, too.
[05:58] You input a sentence with an invoice
[06:00] number, date, 30-day payment term, four
[06:01] pallets, and shipping fees.
[06:04] And when you ask for the invoice number
[06:05] , due date, and total, it returns the
[06:07] typed values along with a confidence
[06:09] score.
[06:10] Now the grid is finally full.
[06:11] Infrastructure, compute, storage, large
[06:13] models, and in the last empty slot, Clap
[06:16] and Clear-Rig.
[06:17] It has become a Neo-Lab where models
[06:18] build things themselves.
[06:20] Michelle Chen says becoming a Neo-Lab
[06:21] means you can build what doesn't exist
[06:23] yourself.
[06:24] It means you don't have to sit idle just
[06:25] because a needed model hasn't been
[06:27] released.
[06:28] So, how much of a difference does it
[06:29] actually make?
[06:30] The demo task is a PR with a red CI
[06:32] light.
[06:33] It asks whether to retry, fix the code,
[06:35] or investigate why it failed.
[06:37] The agent has 40 tools and two red tasks
[06:39] ; one is a real bug, one is a flaky test
[06:42] .
[06:43] Usually, an agent has a large LLM decide
[06:45] every single step.
[06:46] It fetches the PR, thinks, looks at the
[06:48] failed job, thinks again, reads logs,
[06:50] and thinks some more.
[06:52] It repeats this five times with the LLM
[06:54] , sending all 40 tool descriptions each
[06:55] time and shoving 8,000 tokens of raw
[06:57] logs into the context.
[06:59] If you attach System 1 to the same agent
[07:00] , this happens.
[07:02] First, Clever-Flash picks only the ten
[07:04] necessary tools out of forty.
[07:06] Clear-Rig extracts arguments like the PR
[07:08] number, and simple code calls those
[07:09] tools.
[07:10] Clear-Rig also reads the logs and passes
[07:12] only the six necessary fields.
[07:14] The LLM makes a decision only once at
[07:16] the end.
[07:53] The numbers fluctuated due to event
[07:54] Wi-Fi, but the median values from ten
[07:55] runs are on the slide.
[07:57] It is nearly twice as fast, and costs
[07:59] have dropped by 72%.
[08:01] LLM calls dropped from five to one, and
[08:03] LLM tokens decreased from 31,000 to
[08:04] 1,900.
[08:06] That’s a 94%reduction.
[08:08] However, this doesn't mean we should
[08:09] abandon LLMs. System 1 and System 2 work
[08:11] together.
[08:13] Use the LLM for tasks that require real
[08:15] thought, and use the saved time and
[08:16] compute to run more tasks simultaneously
[08:18] .
[08:19] People say they are already building
[08:20] various things with this. The blue box
[08:22] is Clap.
[08:23] It blocks dangerous tool calls before
[08:25] execution, scores suspicious signup
[08:27] emails, and categorizes code changes for
[08:28] auto-approval.
[08:29] The green box is Clear-Rig. It extracts
[08:32] prices and dates from web pages, and
[08:33] pulls order numbers, damage details, and
[08:35] payment amounts from customer emails.
[08:44] Cloudflare bet on small models and
[08:46] missed, turned to large models, then
[08:48] built their own small models when the
[08:50] winds shifted.
[08:51] They weren't wrong; they were just early
[08:53] .
[08:54] If you are calling an LLM at every step
[08:56] of an agent now, some of those steps
[08:58] might just be asking for a yes, no, or a
[09:00] single number.
[09:01] Those questions are overkill for an LLM
[09:03] .
