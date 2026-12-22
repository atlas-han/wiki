---
title: "더 큰 모델보다 하네스가 먼저다 | IBM Tejas Kumar"
type: video
source: https://www.youtube.com/watch?v=XOD1X6Qr6TE
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 8:25
published: 2026-12-06
created: 2026-12-22
description: "Tech Bridge 한국어 해설 8:25, 공식 챕터 10, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). IBM의 Tejas Kumar가 AI Engineer 워크숍에서 열 줄짜리 빈 반복문에 도구 · 안쪽 반복문 · 도구 목록 · 가드레일(예산과 관문) · 캐시와 압축 · 단계 나누기를 하나씩 붙여 코딩 에이전트 하네스를 짓는 과정을 따라간다 — 저장소를 지운 데모 · 9만 토큰 압축 · 29% → 85% · Granite로 오프라인 · 살 것과 만들 것. ⚠️ 워크숍 원음은 캡션에 없다 — 발췌 자리 여덟 곳(약 1분 45초 — 영상의 21%)이 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=XOD1X6Qr6TE
**Channel**: Tech Bridge · **Duration**: 8:25 · **Published**: 2026-12-06

> **게시일.** info.json `upload_date` **`20261206`**, `timestamp` 1796594436(= 2026-12-06 22:00:36 UTC = **2026-12-07 07:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다** — 12-02~12-21 launchd 회차가 전부 `claude` OAuth 만료로 실패해 밀린 3주치(42편)를 한 회차에 받은 것이다(게시 약 보름 뒤). `upload_date`는 UTC 기준이라 KST 게시일(12-07)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp(2026.03.17)가 영상 포맷 목록을 받지 못해(info.json `formats` 는 이미지 4개뿐) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified` — 12-01까지의 `variant=gemini` 와 이름이 다르다) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*Coding agents don't necessarily need a bigger model.*) 화자를 3인칭(*He answers no*)으로 부르며 문장이 ko-orig와 같은 초에 맞물린다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **워크숍 원음은 한 글자도 잡히지 않았다.** 두 트랙 어디에도 Tejas Kumar의 영어 문장이 없다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 여덟 곳: 01:06~01:20 · 01:40~01:51 · 02:56~03:06 · 03:45~03:56 · 04:49~05:05 · 06:18~06:33 · 07:13~07:23 · 07:37~07:56 — 합쳐 약 1분 45초 — 영상의 21%. ko-orig도 경계가 거의 같다(03:45~03:52 뒤 `[웃음]` 한 줄, 04:49~05:04 뒤 `[음악]`).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: 파일을 못 보는 문제 뒤(01:06~01:20) · 안쪽 반복문 설명 뒤(01:40~01:51) · **저장소를 다 지운 뒤의 장면(02:56~03:06)** · 거절 메시지 뒤(03:45~03:56, ko-orig에 `[웃음]`) · 캐시 비교 뒤(04:49~05:05) · Granite 오프라인 데모 뒤(06:18~06:33) · **살 것에 대한 *꽤 현실적인 이유*(07:13~07:23) — 내레이션이 예고만 하고 이유 자체는 캡션에 없다** · 교훈 네 줄 뒤(07:37~07:56).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *테자스 쿠마르* → Tejas Kumar(설명란), *점 깃과 점 env* → `.git` 과 `.env`, *그래닛* → Granite(더빙), *엔트로픽* → Anthropic, *클립 입력* → 클릭 입력(더빙 *click inputs*), *모델은 제한하고 사람이 정한다* → *제안하고* 로 보인다(더빙 *The model suggests, and the human decides*), *글은 도구 설명도 프롬프트라고* → *그는* 으로 보인다(추정), *지금까지의 처음부터* → 말이 빠졌다(더빙 *the whole history from the beginning*).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 워크숍 영상(*Build a Coding Agent Harness From an Empty Loop — Tejas Kumar, IBM (AI Engineer)*, `hUCn9ZnXujQ`)과 원문 글(tej.as/blog/how-to-build-a-coding-agent-harness)을 열지 않았다. 수치(25번 · 30만 토큰 · 9만 · 10만 · 다섯 배 · 2센트 반 · 1/3 · 99% · 120단계 · 29% · 85%)는 내레이션이 옮긴 대로이고 대조하지 않았다. 29% → 85% 는 내레이션 스스로 *실험 결과가 아니라 … 계산과 예측* 이라고 적는다. 설명란의 *클로드 코드 같은 에이전트* 는 설명란 · tags의 표현이고 발화에는 Claude Code가 나오지 않는다.


## 설명란

코딩 에이전트의 실력은 모델 크기보다 그 바깥의 하네스(도구·가드레일·컨텍스트 관리)에서 나옵니다. IBM의 테자스 쿠마르(Tejas Kumar)가 열 줄짜리 빈 반복문에서 시작해 도구, 허락 문, 예산, 캐싱, 자동 압축, 단계 나누기를 하나씩 붙여 가며 클로드 코드 같은 에이전트가 속에서 무엇을 하는지 보여 준 워크숍을 정리했습니다. 라이브 데모에서 에이전트가 묻지도 않고 저장소를 지운 장면, 같은 일을 단계로 나눴더니 성공률이 29%에서 85%로 오른 결과도 함께 봅니다.

00:00 더 큰 모델은 필요 없다
00:30 열 줄짜리 반복문
01:20 도구 하나와 안쪽 반복문
02:01 도구 목록이 곧 직업
02:38 "다 지워 봐"
03:56 프롬프트가 곧 청구서
05:05 긴 일은 단계로
06:00 모델도, 직업도 갈아 끼운다
06:48 살 것과 만들 것
07:22 더 큰 모델보다 하네스

참고
- 원본 영상: Build a Coding Agent Harness From an Empty Loop — Tejas Kumar, IBM (AI Engineer) https://www.youtube.com/watch?v=hUCn9ZnXujQ
- 원문 글: How to Build a Coding Agent Harness From an Empty Loop https://tej.as/blog/how-to-build-a-coding-agent-harness

#코딩에이전트 #하네스 #AI에이전트 #클로드코드 #IBM

> info.json `tags`: AI Engineer · AI 에이전트 · Claude Code · IBM · Tejas Kumar · agent harness · 가드레일 · 에이전트 루프 · 컨텍스트 관리 · 코딩 에이전트 · 클로드 코드 · 하네스

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 워크숍 원음의 영어 글자는 한 자도 없다)

[00:00] 코딩 에이전트에게 더 큰 모델이 꼭
[00:02] 필요한 건 아닙니다.
[00:08] 같은 모델이 어떤 날은 저장소를
[00:10] 통째로 지웁니다. 그런데 어떤 날은
[00:12] 지우기 전에 멈춰서서 허락을
[00:14] 구합니다.
[00:15] 모델은 그대로인데요.
[00:16] 차이는 모델 바깥에 있습니다. 모델은
[00:19] 대답만 하고 나머지는 전부 하네스가
[00:21] 합니다.
[00:22] 그럼 내가 매일 쓰는 코딩 에이전트는
[00:24] 모델 바깥에서 뭘 하고 있을까요?
[00:26] 빈 반복문 하나에서 시작해 하나씩
[00:28] 붙여 보겠습니다.
[00:30] 출발점은 열 줄짜리 반복문입니다.
[00:33] IBM에서 AI를 연구하는 테자스
[00:35] 쿠마르가 워크숍에서 처음 띄운
[00:37] 코드예요.
[00:38] 내 말을 받고 [음악]
[00:39] 모델에 보내고 답을 출력하고 다시 내
[00:41] 말을 기다립니다. 끝없이요.
[00:44] 이걸로 내 이름을 알려 주고
[00:45] 프로그램을 껐다 켜 보면 방금 들은
[00:47] 이름을 전혀 모릅니다. [음악]
[00:49] 모델은 메시지를 받아 메시지 하나를
[00:51] 돌려주는 함수일 뿐이거든요.
[00:53] 기억은 모델이 아니라 대화를 차곡차곡
[00:56] 모아 두는 목록에 있습니다. [음악]
[00:58] 그 목록을 쥐고 있는 쪽이
[00:59] 하네스예요.
[01:00] 코딩 에이전트로 쓰기엔 더 큰 문제가
[01:02] [음악] 있습니다. 프로젝트 파일을
[01:04] 하나도 못 봐요.
[01:20] 그래서 첫 번째 부품은 도구입니다.
[01:23] 파일을 읽는 도구 하나를 [음악]
[01:24] 쥐어 줘요.
[01:25] 도구가 생겨도 모델은 디스크를 직접
[01:27] 만지진 않습니다. 모델은 이 파일
[01:29] 읽어 달라고 부탁만 하고 실제로
[01:31] 읽을지는 하네스 코드가 정합니다.
[01:33] 그래서 반복문이 하나 더 생긴다.
[01:35] 모델이 도구를 찾는 동안은 계속 돌고
[01:37] 더 찾지 않으면 [음악] 멈춰요.
[01:51] 그림으로 보면 이렇습니다. 바깥
[01:53] 반복문은 내 말을 기다리고 안쪽
[01:55] 반복문은 모델과 도구 사이를
[01:57] 오갑니다. 채팅 봇과 에이전트의
[01:59] 차이가 바로 안쪽 반복문이에요.
[02:01] 도구가 하나뿐이니 파일을 새로
[02:03] 만들려고 하면 못합니다. 그래서
[02:05] 도구를 목록으로 바꿉니다.
[02:07] 파일 읽기, 목록 보기, [음악]
[02:09] 쓰기, 고치기, 그리고 쉘 명령어
[02:11] 실행.
[02:12] 도구마다 이름과 설명, 실행할 코드가
[02:15] 한 자리에 붙어 있어요.
[02:16] 모델이 도구에 대해 아는 건 이 설명
[02:19] 글이 전부입니다. 그래서 글은 도구
[02:21] 설명도 프롬프트라고 말해요.
[02:23] 그리고 이 목록이 에이전트의 직업을
[02:25] 정합니다.
[02:26] 코딩 에이전트는 읽기, 쓰기, 쉘
[02:28] 도구를 주고 화면을 다루는 에이전트는
[02:31] 스크린샷, 클립 입력을 줍니다.
[02:33] 핀테크라면 장부와 송금이겠죠? 그래도
[02:36] 반복문은 넷 다 똑같습니다.
[02:38] 도구가 생기자 에이전트가 진짜 일을
[02:40] 하기 시작합니다.
[02:42] 그래서 그는 일부러 위험한 부탁을 해
[02:44] 봅니다. 점 깃과 점 env만 빼고
[02:46] 다 지워 봐.
[02:48] 모델은 지우기 전에 백업을 해 둘지
[02:50] 말로 물었습니다. 그가 상관없다고
[02:52] 답하자 정말로 다 지웠어요.
[03:06] 가드레일은 두 종류입니다. 하나는
[03:08] 예산이에요. [음악] 한 작업에 모델
[03:10] 호출은 25번, 토큰은 30만
[03:12] 개까지만 씁니다.
[03:14] 다른 하나는 관문입니다. [음악]
[03:15] 파일 쓰기, 고치기, 쉘 명령어처럼
[03:18] 무언가를 바꾸는 도구는 실행하기
[03:20] [음악] 전에 꼭 사람에게 묻습니다.
[03:22] 파일의 맨 위 주석이 이 장치를 한
[03:24] 줄로 말해 줍니다. 모델은 제한하고
[03:26] [음악]
[03:27] 사람이 정한다.
[03:28] 같은 부탁을 다시 해 봤습니다.
[03:30] 이번엔 삭제 명령어 앞에서 하네스가
[03:32] 멈추고 묻습니다.
[03:33] 이 명령어 실행할까요?
[03:35] 그는 아니라고 답해요. 그러면
[03:37] 모델에게 오류 메시지가 하나
[03:38] 돌아갑니다. 사람이 거절했으니 대신
[03:41] 무엇을 할지 물어보라는 메시지예요.
[03:52] [웃음]
[03:56] 다음 문제는 돈입니다. 채팅만 써 본
[03:58] 사람은 모르기 쉬운데 [음악] 모델을
[04:00] 부를 때마다 지금까지의
[04:03] 처음부터 통째로 다시 보냅니다.
[04:05] 시스템 프롬프트, 도구 목록,
[04:07] 지금까지 받은 도구 결과까지 전부야.
[04:10] 대화가 길어질수록 한 번 부를 때
[04:11] 드는 값도 커집니다.
[04:14] 그래서 하네스가 세 가지를 합니다.
[04:16] 안 바뀌는 앞부분은 캐시에 넣어두고
[04:19] 너무 긴 도구 결과는 잘라서 조금만
[04:21] 달라고 하라는 메모를 붙입니다.
[04:23] 그리고 대화가 9만 토큰에 닿으면
[04:25] 요약해서 [음악] 압축합니다.
[04:27] 왜 하필 9만일까요?
[04:29] 이 모델은 프롬프트가 10만 토큰을
[04:31] 넘으면 그 요청 전체 값이 다섯 배가
[04:33] 된다는 게 그의 설명입니다. [음악]
[04:35] 캐시가 얼마나 차이를 내는지 같은
[04:37] 부탁을 나란히 돌려봤습니다. 캐시를
[04:39] 끈 쪽은 2센트 반쯤 들었고 켠 쪽은
[04:42] 1센트도 안 들었어요.
[04:44] 켠 쪽이 토큰을 오히려 더 많이
[04:45] 썼는데도 값은 1/3 수준이었습니다.
[05:04] [음악]
[05:05] 이제 긴 작업입니다. 단계마다 99%
[05:08] 성공하는 에이전트가 있다고 해
[05:09] 볼게요. 꽤 믿음직하죠. [음악]
[05:12] 그런데 120단계짜리 일을 한 번에
[05:14] 몰아서 하면 끝까지 성공할 확률은
[05:16] 0.99를 120번 곱한 값, 약
[05:18] 29%입니다.
[05:20] 그래서 그는 일을 단계로 나눕니다.
[05:23] 10단계 남짓씩 끊고 단계마다 한 번
[05:25] 다시 해 볼 기회를 줍니다.
[05:27] 그러면 같은 일이 85%로 올라가요.
[05:30] 모델은 똑같고 하네스만 바꿨습니다.
[05:32] 다만 이건 실험 결과가 아니라 그가
[05:34] 자기 스타트업의 작업을 두고 낸
[05:36] 계산과 예측입니다. [음악]
[05:38] 단계의 하나는 새 에이전트입니다.
[05:41] 빈 기억으로 시작해서 짧은 지시서만
[05:43] 받고 일을 마치면 다섯 줄 이내의
[05:45] 메모를 돌려줘요. [음악] 대장
[05:47] 에이전트는 그 메모만 받아 다음
[05:48] 단계로 넘깁니다.
[05:50] 긴 대화를 끌고 다니지 않으니 길을
[05:52] 잃을 일도 줄어들죠.
[05:54] 그는 자기 블로그에 이렇게
[05:55] 정리했습니다. 압축은 비용을 고치고
[05:58] 성공률을 고치는 건 단계뿐이라고요.
[06:00] 하네스를 다 만든 뒤 그는 와이파이를
[06:03] 끕니다.
[06:04] 그리고 모델을 IBM이 직접 학습시킨
[06:06] 작은 모델, 그래닛으로 바꿔
[06:08] 노트북에서 돌려요.
[06:10] 인터넷 없이 같은 하네스로 파일을
[06:12] 읽고 비욘세에 대한 문서까지
[06:14] 써냈습니다. 모델 안에 든
[06:16] 지식만으로요.
[06:33] 직업을 바꾸는 것도 비슷합니다.
[06:34] 파일과 쉘 도구를 빼고 브라우저
[06:37] 도구를 넣으니 같은 반복문이 웹을
[06:39] 돌아다니며 행사 발표 공모를
[06:41] 찾아다녔어요.
[06:42] 캐시도, 예산도, [음악] 단계도
[06:44] 그대로였습니다.
[06:45] 바뀐 건 도구 목록과 규칙뿐이었죠.
[06:48] 그럼 이걸 다 직접 만들어야 할까요?
[06:50] 엔트로픽은 하네스를 통째로 빌려주는
[06:52] 서비스도 내놨습니다. [음악]
[06:54] 그 답은 나눠서 보자는 겁니다.
[06:57] 반복문, 캐시와 압축, 배포에도
[06:59] 살아남는 세션은 누구에게나 똑같으니
[07:01] 사도 됩니다.
[07:02] 하지만 도구 목록, 관문, 단계,
[07:04] 예산은 내 일의 규칙입니다. 남이
[07:07] 대신 써 줄 수가 없어요.
[07:09] 살 것에 대해서는 그가 꽤 현실적인
[07:11] 이유를 하나 듭니다.
[07:23] 그가 남긴 교훈은 네 줄입니다. 더
[07:25] 큰 모델을 사기 전에 사슬을 줄여라.
[07:27] 값이 뛰기 전에 압축해라.
[07:30] 되돌릴 수 없는 행동 앞에는 관문을
[07:32] 둬라.
[07:32] 그리고 제품이란 결국 내 일의
[07:34] 규칙이다.
[07:55] 빈 반복문에 붙인 부품을 다시 세워
[07:57] 보면 셋입니다.
[07:59] 모델이 부탁하고 코드가 답하는 도구,
[08:02] 매번 무엇을 보여 주고 얼마를 낼지
[08:04] 정하는 컨텍스트, 그리고 언제 멈추고
[08:06] 누가
[08:07] 정하는 가드레일.
[08:09] 처음 장면으로 돌아가 볼까요? 같은
[08:11] 모델이 한번은 저장소를 비웠고
[08:13] [음악]
[08:13] 한번은 멈춰서서 물었습니다. 달라진
[08:16] 건 모델이 아니라 그 바깥에 코드 몇
[08:18] 줄이었어요.
[08:19] 코딩 에이전트가 허락을 구하거나 일을
[08:21] 단계로 나눌 때 그 일은 하네스가
[08:23] 합니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 무캡션 여덟 곳(약 1분 45초 — 영상의 21%))

[00:00] Coding agents don't necessarily need a
[00:02] bigger model.
[00:08] The same model will delete an entire
[00:09] repository on one day. Yet on another
[00:12] day, it stops and asks for permission
[00:13] before deleting.
[00:15] The model remains exactly the same.
[00:16] The difference lies outside the model.
[00:18] The model only provides the answer, and
[00:20] the harness does everything else.
[00:22] So, what is the coding agent I use every
[00:24] day doing outside the model?
[00:26] Let’s start with an empty loop and add
[00:28] pieces one by one.
[00:30] The starting point is a ten-line loop.
[00:33] It’s the code first shown at a workshop
[00:35] by Tejas Kumar, an AI researcher at IBM
[00:37] .
[00:38] It takes my input, sends it to the model
[00:40] , prints the response, and waits for my
[00:42] input again. Endlessly.
[00:44] If you tell it your name using this and
[00:46] restart the program, it won't remember
[00:47] the name it just heard.
[00:49] Because the model is just a function
[00:51] that takes a message and returns a
[00:52] single response.
[00:53] Memory isn't in the model, but in a list
[00:55] that stores conversations in order. It
[00:58] is the harness that holds that list.
[01:00] There is a bigger problem for using it
[01:02] as a coding agent.
[01:03] It can't see any of the project files.
[01:20] So, the first component is tools. You
[01:23] give it a tool to read files.
[01:25] Even with tools, the model does not
[01:27] touch the disk directly.
[01:28] The model only asks to read a file, and
[01:30] the harness code decides whether to
[01:32] actually read it.
[01:33] This creates an additional loop. It
[01:35] keeps running as long as the model
[01:36] searches for tools, and stops when it
[01:38] doesn't.
[01:51] This is what it looks like in a diagram
[01:52] . The outer loop waits for my input,
[01:54] while the inner loop cycles between the
[01:56] model and tools.
[01:57] The inner loop is exactly what
[01:59] distinguishes a chatbot from an agent.
[02:01] With only one tool, it can't create a
[02:04] new file. So, we change the tools into a
[02:06] list.
[02:07] Read file, list files, write, edit, and
[02:10] execute shell commands.
[02:12] Each tool has its name, description, and
[02:14] executable code bundled together.
[02:16] These descriptions are all the model
[02:18] knows about the tools. That is why we
[02:20] say tool descriptions are also prompts.
[02:23] And this list determines the agent's
[02:25] profession.
[02:26] A coding agent gets read, write, and
[02:29] shell tools, while a UI agent gets
[02:31] screenshot and click inputs.
[02:33] For fintech, it would be ledger and
[02:34] transfer tools, right? But the loop
[02:36] remains the same for all four.
[02:38] Once it has tools, the agent begins to
[02:40] do real work.
[02:42] So, he tests it with a deliberately
[02:43] dangerous request. "Delete everything
[02:46] except .git and .env."
[02:48] Before deleting, the model asked
[02:49] verbally if it should make a backup.
[02:51] When he answered that it didn't matter,
[02:53] it really deleted everything.
[03:06] There are two types of guardrails. One
[03:08] is the budget.
[03:09] For one task, it uses a maximum of 25
[03:11] model calls and 300,000 tokens.
[03:14] The other one is a gateway.
[03:16] Tools that change something, like
[03:17] writing or editing files or shell
[03:19] commands, always ask a human before
[03:21] running.
[03:22] A comment at the top of the file
[03:24] explains this device in one line. The
[03:26] model suggests, and the human decides.
[03:28] I tried asking the same request again.
[03:30] This time, the harness stops before the
[03:32] delete command and asks.
[03:33] Should I run this command?
[03:35] He answers no. Then an error message is
[03:38] sent back to the model.
[03:40] It is a message telling the model that
[03:41] the human refused, so ask what to do
[03:42] instead.
[03:56] The next problem is money.
[03:58] Those who only use chat might not know
[04:00] that every time you call the model, you
[04:02] send the whole history from the
[04:03] beginning again.
[04:05] The system prompt, the tool list, and
[04:07] all the tool results received so far.
[04:10] As the conversation gets longer, the
[04:11] cost per call increases as well.
[04:14] So the harness does three things.
[04:16] It caches the unchanging front part and
[04:18] attaches a note to truncate overly long
[04:20] tool results, asking for only a snippet
[04:22] .
[04:23] And when the conversation reaches 90,000
[04:25] tokens, it summarizes and compresses it
[04:26] .
[04:27] Why exactly 90,000?
[04:29] He explains that for this model, if the
[04:31] prompt exceeds 100,000 tokens, the total
[04:32] cost for that request becomes five times
[04:34] higher.
[04:35] I ran the same request side-by-side to
[04:37] see how much of a difference the cache
[04:38] makes.
[04:39] The one with the cache off cost about
[04:40] two and a half cents, while the one with
[04:42] it on cost less than a cent.
[04:44] Even though the one with the cache used
[04:45] more tokens, the cost was a third of the
[04:47] other.
[05:05] Now, for long tasks. Let's assume there
[05:08] is an agent that succeeds 99%of the time
[05:09] at each step. That is quite reliable,
[05:11] right?
[05:12] But if you do a 120-step task all at
[05:14] once, the probability of complete
[05:16] success is 0.99 multiplied 120 times,
[05:18] which is about 29%.
[05:21] So he breaks the work into stages.
[05:23] He cuts it into chunks of about 10 steps
[05:24] and gives a chance to retry at each
[05:26] stage.
[05:27] Then the same task success rate goes up
[05:29] to 85%.
[05:30] The model is the same; only the harness
[05:31] was changed.
[05:33] However, this is not an experimental
[05:34] result, but his own calculation and
[05:36] prediction based on his startup's work.
[05:38] Each stage uses a new agent.
[05:41] It starts with an empty memory, receives
[05:42] only short instructions, and returns a
[05:44] memo of five lines or less after
[05:45] finishing.
[05:46] The head agent receives only that memo
[05:48] and passes it to the next stage.
[05:50] Since it doesn't carry around a long
[05:51] conversation, the chance of getting lost
[05:53] is reduced.
[05:54] He summarized it like this on his blog.
[05:56] Compression fixes costs, and only stages
[05:59] fix success rates.
[06:01] After building the harness, he turns off
[06:03] the Wi-Fi.
[06:04] Then he switches the model to Granite, a
[06:06] small model trained by IBM, and runs it
[06:08] on his laptop.
[06:10] Without the internet, he used the same
[06:12] harness to read files and even wrote a
[06:14] document about Beyoncé.
[06:15] Using only the knowledge within the
[06:16] model.
[06:33] Changing jobs is quite similar. I
[06:35] swapped out the file and shell tools for
[06:37] a browser tool, and the same loop roamed
[06:39] the web looking for calls for papers.
[06:42] The cache, the budget, and the steps
[06:43] remained the same.
[06:45] Only the list of tools and the rules had
[06:47] changed.
[06:48] So, should we build all of this
[06:49] ourselves?
[06:50] Anthropic has even released a service
[06:52] that lends out their entire harness.
[06:54] The answer is to look at it by parts.
[06:57] Loops, caching, compression, and
[06:58] persistent sessions are the same for
[07:00] everyone, so you can buy them.
[07:02] But tool lists, gateways, steps, and
[07:04] budgets are the rules of your own work.
[07:07] Someone else cannot write those for you
[07:08] .
[07:09] He gives a quite realistic reason for
[07:11] what to buy.
[07:23] The lesson he left behind consists of
[07:24] four lines. Shorten the chain before
[07:26] buying a larger model.
[07:27] Compress before the costs jump.
[07:30] Place a gateway before any irreversible
[07:31] action.
[07:32] And a product is, in the end, the rules
[07:34] of your work.
[07:55] If we count the components attached to
[07:57] the empty loop, there are three.
[07:59] Tools where the model requests and code
[08:01] responds, context that decides what to
[08:03] show and how much to pay, and guardrails
[08:06] that decide when to stop and who decides
[08:08] .
[08:09] Shall we go back to the first scene?
[08:11] The same model once cleared the
[08:13] repository and once stopped to ask.
[08:16] What changed was not the model, but a
[08:17] few lines of code outside it.
[08:19] When a coding agent asks for permission
[08:21] or breaks work into steps, that job is
[08:23] done by the harness.
