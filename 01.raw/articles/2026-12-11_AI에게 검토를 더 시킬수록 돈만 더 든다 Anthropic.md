---
title: "AI에게 검토를 더 시킬수록 돈만 더 든다 | Anthropic"
type: video
source: https://www.youtube.com/watch?v=Vuz8M8-R7-I
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 10:44
published: 2026-12-11
created: 2026-12-22
description: "Tech Bridge 한국어 해설 10:44, 공식 챕터 10, 한국어 내레이션 + Nate Herk 영상의 영어 원음 발췌(ko-orig · en-orig 모두에 영어로 잡힘) + 영어 더빙 ASR(en-orig의 내레이션 부분 — 인용하지 않음). Anthropic 블로그 글 *Unhobbling agent harnesses*(2026-12-08, 설명란)의 실험 수치를 Nate Herk의 반응 영상과 함께 따라간다 — 도구 호출마다 검토 +89% · 두 번 확인해 +23% · 시스템 프롬프트 80% 삭제 · 서브에이전트 강제 +55% · 프롬프트 점검으로 −23% · 토큰 예산 카운트다운과 인계 메모(41% / 100%) · 대문자 강조 +11% · 남길 것 셋. 무캡션 구간 없음."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=Vuz8M8-R7-I
**Channel**: Tech Bridge · **Duration**: 10:44 · **Published**: 2026-12-11

> **게시일.** info.json `upload_date` **`20261211`**, `timestamp` 1797026436(= 2026-12-11 22:00:36 UTC = **2026-12-12 07:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다** — 12-02 ~ 12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주치가 밀렸고, 이 편은 게시 열흘 뒤에 들어왔다. `upload_date`는 UTC 기준이라 KST 게시일(12-12)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp(2026.03.17)가 영상 포맷을 받지 못해(info.json `formats`는 이미지 4개뿐) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 내레이션 부분이 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*When we added a review step to every task the AI performed, accuracy remained the same, but costs increased by 89%.*) Anthropic을 *Antropic* 으로 적는다.
> ⭐ **발췌 원음이 영어 그대로 두 트랙에 잡혔다.** Nate Herk 영상의 발췌 여덟 곳(00:10~00:17 · 01:09~01:31 · 02:23~03:18 · 06:21~06:50 · 06:58~07:15 · 08:17~08:30 · 09:02~09:31 · 09:51~10:21, `>>` 표시 뒤)이 ko-orig에 영어로 들어 있고 en-orig에도 같은 자리에 거의 같은 영어가 있다 — 두 트랙이 같은 원음을 따로 받아 적은 것으로 보인다. **영어 인용은 ko-orig 표기를 썼다**(`<!--k-->` 표시). 한국어 인용은 전부 ko-orig다. en-orig의 내레이션 부분은 인용하지 않았고 판독 대조용으로만 썼다. 429 없음(`--sleep-subtitles 6`).
>
> **무캡션 구간.** 4.5초 기준(`[음악]` 표시만 있는 줄은 빈 것으로 셈) **두 트랙 모두 없다.** 영상 전체가 내레이션이나 원음으로 채워져 있다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *앤트로픽 · 엔트로픽 · 엔트로피* → Anthropic(설명란), *네이트 워크 · 네트워크* → Nate Herk(설명란 · tags — 더빙도 *Nate Walk · The network*), *하니스* → 하네스(harness), *오퍼스 5 · 오퍼스 4.5 · 4.6 · 5.5* → Claude Opus 5 · 4.5 · 4.6 · 5.5, *페이블 파이브* → Fable 5(더빙 *Fable*), *클로드 엠디 · claw.md* → CLAUDE.md, *산단 · 상단 벤치마크* → 상담 벤치마크로 보인다(*고객 상담 창구를 흉내 낸 작은 벤치마크* 02:02~02:06), *3.4비센트* → 3.4x센트(더빙 *3.4 cents* — 1.82센트의 189%면 약 3.44센트, 계산은 위키), *임포턴트 · 머스트 · 크리티컬* → IMPORTANT · MUST · CRITICAL(챕터 제목), *에포트* → effort, *Opus 55* → Opus 5.5, *도라는* → 보라는.
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *닥터 프롬프트 오디트*(06:14~06:17) — 명령 이름. 더빙은 *Dr. Prompt Audit*. `/doctor` 의 하위 기능인지 별도 명령인지 캡션으로는 알 수 없다(11-09 소스의 `/claude-api prompt-audit` 과 같은 것인지도 미확인). ② *반개마다 검토해*(00:53) — *단계마다* 쪽으로 보이나 정하지 않았다. ③ *고정 규칙도 여럿 탐게요*(04:30~04:33) — *뺐고요* 쪽으로 보인다. ④ 원음 첫 낱말 *Dad, now be careful*(02:23) — 두 트랙 모두 *Dad* 로 적었다(*But now* 쯤으로 보인다).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 Anthropic 블로그 원문 *Unhobbling agent harnesses*(claude.dev/blog, 2026-12-08 — 설명란 표기)와 Nate Herk의 원본 영상(*Claude Just Released the New Rules of How to Prompt it*, `QvQciQvf9Zo`)을 열지 않았다. 실험 수치(+89% · 1.82 → 3.4x센트 · +23% · 80% 삭제 · 1,000 에이전트 · 출력 토큰 3분의 1 · +55% · −23% · 6,000 / 40,000 토큰 · 41% / 100% · +11%)는 내레이션이 옮긴 대로이고 원문과 대조하지 않았다. 벤치마크의 이름은 캡션에 없다.


## 설명란

AI에게 "두 번 확인해", "단계마다 검토해", "반드시"라고 써 두셨나요? 앤트로픽이 직접 실험해 보니, 도구를 부를 때마다 검토 모델을 붙였더니 정확도는 그대로인데 비용만 89% 늘었습니다. 모델이 똑똑해진 지금, 예전에 덧댄 규칙이 오히려 Claude를 붙잡는다는 앤트로픽 블로그 글을 원문 실험 수치로 정리했습니다. 확인 의식, 매 단계 검토, 서브에이전트 강제, 너무 작은 토큰 예산, 대문자 강조까지, 그리고 한 유튜버가 자기 Claude Code 설정을 직접 점검해 본 결과도 함께 봅니다.

00:00 훅: 검토를 더 붙였더니
00:29 모델이 똑똑해지면 규칙은 족쇄가 된다
01:47 '두 번 확인해'의 값
03:30 도구를 부를 때마다 검토하면
04:12 시스템 프롬프트 80%를 지웠다
05:35 서브에이전트를 강제하면
06:10 직접 점검해 봤더니
07:28 너무 적게 줘도 문제다
08:29 IMPORTANT, MUST, CRITICAL
09:31 그럼 무엇을 남기나

원문: Unhobbling agent harnesses (Anthropic, 2026-12-08)
https://claude.dev/blog/unhobbling-agent-harnesses/
원본 영상: Claude Just Released the New Rules of How to Prompt it | Nate Herk
https://www.youtube.com/watch?v=QvQciQvf9Zo

#Claude #ClaudeCode #앤트로픽 #프롬프트 #AI에이전트

> info.json `tags`: AI 에이전트 · Anthropic · CLAUDE.md · Claude · Claude Code · Nate Herk · Unhobbling agent harnesses · 앤트로픽 · 프롬프트 · 하니스

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). Nate Herk 영상의 발췌 여덟 곳은 영어 원음 그대로 잡혔다(영어 인용은 이 트랙 표기))

[00:00] AI가 일할 때마다 검토를 붙였더니
[00:02] 정확도는 그대로인데 비용만 89%
[00:05] 늘었습니다. 클로드를 만든 앤트로픽이
[00:07] 직접 공개한 실험입니다.
[00:10] >> And it's able to
[00:10] figure out how to
[00:11] get there. And
[00:12] adding those
[00:13] intermediate steps
[00:14] where it's reviewing
[00:14] after every tool
[00:15] call, look how much
[00:16] this increased the
[00:17] cost. 89%.
[00:18] >> 더 꼼꼼히 시키면 더 잘할 거라는
[00:20] 우리 습관이 이제는 돈만 더 들게
[00:23] 한다는 거죠.
[00:24] 그럼 내 설정에 써 둔 두 번
[00:26] 확인해. 반드시 같은 말은 어떻게
[00:28] 해야 할까요? 그런 말이 덜 필요해진
[00:30] 건 [음악] 모델이 똑똑해졌기
[00:32] 때문입니다. 클로드 코드 같은
[00:34] 프로그램을 하니스라고 부릅니다. 말에
[00:36] 씌우는 마구처럼 모델을 씌워서
[00:38] [음악] 일을 시키는 틀이죠. 그
[00:40] 안에 우리가 쓴 지시문, 스킬,
[00:42] 도구, 서브 에이전트 규칙이 차곡차곡
[00:45] 쌓입니다.
[00:48] 에이전트 모델은 [음악] 자주
[00:49] 실수했습니다. 그래서 우리는 규칙을
[00:51] 하나씩 뒀죠. 두 번 확인해.
[00:53] [음악] 반개마다 검토해. 이
[00:55] 순서대로 해.
[00:57] 그런데 앤트로픽 블로그의 새 글은 이
[00:59] 덧댐 상당수가 이제 오히려 [음악]
[01:01] 클로드를 묶는다고 말합니다.
[01:03] 구조를 더하는 것과 클로드가 일하도록
[01:06] 비켜주는 것 사이에서 균형을 잡으라는
[01:08] 거죠.
[01:09] >> And basically what
[01:10] that means is that
[01:11] we cannot be
[01:12] constraining the
[01:12] model. We can't be
[01:13] telling it so much
[01:14] what to do. It's
[01:15] like if you had an
[01:16] amazing athlete,
[01:17] like let's just call
[01:17] it a prodigy
[01:18] basketball player,
[01:19] and you're
[01:20] constantly, you know
[01:21] Feeding into his or
[01:22] her ears like, Hey,
[01:23] do this, do this,
[01:24] make that pass,
[01:24] shoot there. Like
[01:25] you're telling them
[01:26] exactly what to do,
[01:27] it'd be better if
[01:28] you just get out of
[01:29] their way and just
[01:29] let them cook
[01:31] essentially.
[01:31] >> 앤트로픽은 이걸 골디락스 존으로
[01:33] 설명합니다. 너무 뜨겁지도 차갑지도
[01:36] 않은 딱 [음악] 알맞은 자리요.
[01:38] 구조가 너무 적으면 모델이 헤매고
[01:40] 너무 많으면 모델을 묶습니다. 그리고
[01:42] [음악] 모델이 좋아질수록 그 알맞은
[01:44] 자리가 구조가 적은 쪽으로
[01:46] 옮겨갑니다. 첫 번째 습관은 두 번
[01:48] 확인해입니다. [음악] 예전 클로드는
[01:51] 확인도 안 하고 다 했다고 말하곤
[01:52] 했거든요. 그런데 오퍼스 5부터는
[01:55] 시키지 않아도 스스로 확인합니다.
[01:57] 그래서 앤트로픽은 이런 확인 지우라고
[02:00] 문서에 적었습니다. [음악]
[02:02] 실험은 고객 상담 창구를 흉내 낸
[02:04] 작은 벤치마크에서 했습니다. [음악]
[02:06] 환불이나 상담 이관을 할 때마다
[02:08] 주문을 한 번 더 조회하라고 시켰죠.
[02:10] 성능은 그대로인데 [음악] 티켓
[02:12] 하나당 비용은 23% 증가했습니다.
[02:15] 필요 없는 조회만 늘었습니다. 그럼
[02:18] 검증을 다 빼라는 뜻일까요? [음악]
[02:20] 이 글을 읽은 유튜버 네이트 워크는
[02:22] 그렇지 않다고 봅니다.
[02:23] >> Dad, now be careful
[02:25] here because I don't
[02:26] think this means we
[02:27] completely remove
[02:29] verification because
[02:30] everyone in their
[02:31] processes has a
[02:32] different definition
[02:33] of good, right? A
[02:34] different good
[02:35] criteria, different
[02:35] standard quality or
[02:37] quality standard. So
[02:38] you shouldn't be
[02:39] removing that sort
[02:40] of verification and
[02:41] like what does 100%
[02:42] look like? What
[02:43] they're saying to
[02:43] remove is the
[02:44] intermediate steps.
[02:46] If you've got a 10
[02:46] step process and you
[02:47] previously had it
[02:48] checking its work at
[02:49] every single step,
[02:50] you don't need that
[02:50] anymore. You just
[02:51] kind of run
[02:52] verification at the
[02:52] very, very end
[02:53] before it gets back
[02:54] to the human for the
[02:55] final handoff.
[02:56] And I think when you
[02:57] have a vague
[02:58] verification
[02:59] criteria like double
[03:00] check, be sure, make
[03:01] no mistakes, that's
[03:03] where you get this
[03:03] whole loop of like,
[03:04] oh, I'm going to
[03:04] spend extra tokens,
[03:05] I'm going to spend
[03:06] more tool calls and
[03:07] I'm just going to
[03:07] waste your time and
[03:08] money.
[03:08] But if you have a
[03:09] very specific this
[03:10] means, you know,
[03:11] this is good, stop
[03:12] when you hit this,
[03:13] verify X, Y and Z
[03:14] exactly. I don't
[03:16] think that's going
[03:16] to be wasting a ton
[03:17] of tokens or time.
[03:18] >> 엔트로픽의 [음악]
[03:19] 정리도 같습니다. 끝난 결과물을
[03:21] 분명한 완료 기준으로 검사하고
[03:23] 실패하면 구체적인 이유를 클로드에게
[03:26] 돌려주고 재시도 횟수는 [음악]
[03:27] 제한하라. 중간 검토 단계는 빼라.
[03:31] 두 번째는 단계마다 검토하는
[03:32] 습관입니다. 예전 모델은 긴 작업을
[03:35] 하다 보면 길을 잃었거든요.
[03:37] 엔트로픽도 [음악]
[03:38] 오퍼스 4.5로 게임 제작 도구를
[03:40] 만들 때는 빌드 단계마다 앱을
[03:42] 시험하는 평가 에이전트를 붙였습니다.
[03:44] 오퍼스 4.6에서는 그 평가를
[03:46] 중간에서 빼고 마지막 완성물을 한 번
[03:49] 검사하는 것으로 옮겼고요. 산단
[03:51] 벤치마크에서 클로드가 도구를 부를
[03:53] 때마다 검토 모델이 하나하나
[03:54] 들여다보게 했더니 정확도는 오르지
[03:57] 않고 티켓당 [음악]
[03:58] 비용이 1.82센트에서 3.4비센트로
[04:01] 뛰었습니다. 89%입니다. [음악]
[04:03] 솜씨 좋은 요리사 옆에 감독관을
[04:05] 세워두고 칼질 한 번마다 검사받게
[04:07] 하는 셈이죠. 음식 맛은 같은데
[04:09] 시간과 인건비만 두 배 가까이 드는
[04:11] 겁니다.
[04:13] 세 번째는 [음악] 푸는 방법까지
[04:14] 정해주는 습관입니다. 1번부터
[04:17] 5번까지 정해진 길로만 가라고 하면
[04:19] 클로드는 더 짧은 길이 보여도 빙
[04:21] 돌아갑니다.
[04:24] [음악]
[04:25] 그래서 엔트로픽은 오퍼스와 페이블
[04:27] 파이브 같은 모델에 맞춰 클로드
[04:29] 코드의 시스템 프롬프트를 [음악]
[04:30] 80% 넘게 지웠습니다. 고정 규칙도
[04:33] 여럿 탐게요. 그런데 코딩 평가
[04:35] 점수는 눈에 띄게 떨어지지
[04:37] 않았습니다. [음악]
[04:38] 판단을 프롬프트에서 클로드에게 넘긴
[04:40] 겁니다. 예를 들어 예전 시스템
[04:42] 프롬프트는 기본적으로 주석을 달지
[04:44] 말라고 했습니다. 하지만 주석을
[04:47] 꼼꼼히 다는 코드 베이스라면 틀린
[04:49] 규칙이죠.
[04:50] 새 프롬프트는 [음악] 주변 코드의
[04:51] 주석 밀도와 이름 짓기, 말투에
[04:53] 맞추라고만 합니다. [음악] 더 큰
[04:55] 예도 있습니다. 페르마의 마지막
[04:57] 정리를 컴퓨터로 검증하는 증명으로
[04:59] 옮기는 작업입니다.
[05:01] 처음에는 에이전트들이 자꾸 길을
[05:03] 잃어서 [음악] 일을 나누고 추적하는
[05:04] 전용 플랫폼을 썼습니다. 다음번엔 그
[05:07] 플랫폼 대신 깃과 SQL 데이터베이스
[05:10] 같은 평범한 도구만 주고 어떻게
[05:11] [음악] 쓸지는 말하지 않았습니다.
[05:13] 그러자 리드 에이전트가 공지, 배정,
[05:16] 메모, 할 일, 끝난 일표를 직접
[05:19] 만들었고 에이전트 1,000명이
[05:20] 거기에 쓰고 읽었습니다.
[05:22] 앞선 증명 일부에서 출발한 이 팀은
[05:24] [음악] 더 빨리 끝냈고 출력 토큰은
[05:26] 3분의 1만 썼습니다. 그래서
[05:29] 엔트로픽은 한 가지 일만 하는 좁은
[05:31] 도구보다 셸이나 [음악] SQL처럼
[05:33] 쓰임새가 넓은 도구를 주라고 합니다.
[05:35] 네 번째는 서브 에이전트를 억지로
[05:37] 쓰게 하는 습관입니다. 서브
[05:39] 에이전트는 큰 일을 맡은 에이전트가
[05:40] 부리는 [음악] 보조 에이전트예요.
[05:42] 엔트로픽이 여러 기업 현장에서 보니
[05:45] 스킬로 맥락을 관리하는 에이전트
[05:46] 하나가 [음악] 미리 짜던 전문가
[05:48] 팀보다 나은 경우가 많았습니다.
[05:50] 상단 벤치마크에서 사실 확인을 꼭
[05:53] 전문가 에이전트에게 넘기라고
[05:54] 강제했더니 쓸 [음악] 수 있게만 둔
[05:56] 경우보다 비용이 55% 늘었습니다.
[05:59] 전문가가 주문을 조회하고 나서
[06:01] 클로드도 어차피 같은 주문을 또
[06:03] 조회했거든요.
[06:04] 해법을 위임을 막는 게 아닙니다.
[06:06] 언제 위임하면 좋은지 알려주고 판단은
[06:08] 클로드에게 맡기는 거죠. [음악] 이
[06:10] 글에는 점검 명령도 함께 나왔습니다.
[06:13] 클로드 코드를 업데이트하고 [음악]
[06:14] 닥터 프롬프트 오디트를 실행하면
[06:17] 됩니다.
[06:17] 네트워크는 이걸 자기 클로드 코드
[06:19] 설정에 바로 돌려봤습니다.
[06:21] >> And so far this is
[06:23] good. My setup is
[06:23] pretty clean. I
[06:24] don't have anything
[06:25] like double check
[06:25] your work. It's not
[06:26] very vague. I don't
[06:27] have think Step by
[06:28] step instructions.
[06:29] I'm not shouting at
[06:29] them. I'm not saying
[06:30] must. never, always,
[06:31] or important in all
[06:33] caps. I'll get into
[06:34] that in a Sec. And
[06:35] every path and skill
[06:36] in my claw.md points
[06:37] to something that
[06:38] actually still.
[06:38] exists. But what it
[06:39] did find is that I
[06:41] force sub agents. So
[06:42] the 55% pattern from
[06:43] the article, three
[06:44] skills always split
[06:45] their work across
[06:46] sub agents. Instead
[06:46] of letting Claude
[06:47] decide. So that's
[06:48] something else I'll
[06:48] talk about in a sec.
[06:50] >> 목록은 [음악] 더 있습니다.
[06:51] 500자가 넘는 스킬 설명이 서른세
[06:53] 개. 클로드 엠디에 쌓인 한 줄짜리
[06:55] [음악] 교훈이 100개. 매 세션
[06:57] 전부 불러옵니다.
[06:58] >> The next one is that
[06:59] one off lessons
[07:00] loaded every session
[07:00] and this is a
[07:01] problem.
[07:02] At the bottom of My
[07:02] Claude MD, I have
[07:03] one line lessons of
[07:04] things that I've
[07:05] told it not to do
[07:06] before, and it. Just
[07:07] bakes them in as a
[07:07] little instruction,
[07:08] rather than baking
[07:09] it into maybe that
[07:10] skill or having like
[07:11] a deterministic
[07:11] check to make sure
[07:12] that thing doesn't
[07:13] happen again. So,
[07:13] this is something I
[07:14] also do need to
[07:14] clean up.
[07:15] >> 엔트로픽은 안티 패턴 여덟 개를
[07:17] 하나씩 심어두고 이 점검을
[07:19] 돌려봤습니다. [음악]
[07:20] 티켓당 비용은 평균 23% 줄었고
[07:23] 정확도는 조금 올랐습니다.
[07:25] 직접 심은 패턴이라 참고용으로 도라는
[07:27] 단서도 달았습니다. 다섯 번째는 반대
[07:30] 방향입니다. 클로드가 쓸 수 있는
[07:32] 토큰과 시간을 숨기거나 너무 [음악]
[07:33] 작게 주는 문제입니다.
[07:35] 보이지 않는 한도에는 계획을 맞출 수
[07:37] 없고 너무 작은 한도는 일을 일찍
[07:39] 멈추게 합니다. 상단 [음악]
[07:41] 벤치마크에서 티켓 12개짜리 근무에
[07:43] 토큰 6,000개 예산해 주고
[07:45] [음악] 남은 양을 카운트다운으로
[07:47] 보여줬습니다.
[07:48] 한도를 강제하지도 않았는데
[07:50] 카운트다운이 줄자 클로드는 일을
[07:51] 멈추고 인계 메모를 썼습니다. 그
[07:54] 메모는 아무도 읽지 않았고요. 근무
[07:56] 마지막 다섯 티켓 해결률은 41%.
[07:58] [음악] 4만 토큰 예산에서는
[08:00] 100%였습니다. 퇴근 시간이
[08:02] 다가온다고 손님을 받다 말고 쪽지만
[08:04] 남기고 간 셈이죠. [음악] 시간도
[08:06] 같습니다. 오퍼스 5.5는 시간을
[08:09] 보여주면 그에 맞춰 일의 속도를
[08:11] 조절합니다. 시간 예산이 있으면 서브
[08:13] 에이전트를 더 많이 병렬로 돌려서 더
[08:15] 빨리 끝내기도 [음악] 하고요.
[08:17] >> But I've never
[08:18] really thought to
[08:18] tell Claude, hey,
[08:20] you know what? I've
[08:20] got 20 minutes. I
[08:21] need this done. Just
[08:22] figure it out. Or
[08:23] I've only got 50,000
[08:24] tokens left this
[08:25] month. Figure [음악]
[08:26] it out. That is
[08:27] something that I'm
[08:28] excited to try and
[08:28] see how that works.
[08:30] >> 마지막은 대문자 강조입니다.
[08:32] 임포턴트, [음악] 머스트,
[08:33] 크리티컬. 예전 모델은 지시를 잘 안
[08:36] 따라서 이렇게 소리쳐야 했죠.
[08:37] [음악]
[08:38] 지금 클로드는 시스템 프롬프트를 훨씬
[08:40] 잘 따릅니다.
[08:41] 상단 벤치마크에 모든 티켓을 [음악]
[08:43] 특히 조심해서 처리해라는 한 줄을
[08:45] 넣었더니 환불 티켓마다 고객의 환불
[08:48] 이력을 한 번 더 조회했고 비용이
[08:49] [음악]
[08:50] 11% 들었습니다.
[08:52] 얼마나 열심히 일할지는 에포트라는
[08:54] 설정으로 정합니다. 결과가 얕아
[08:56] 보이면 지시를 더하기 전에 에포트부터
[08:59] 올리라는 게 엔트로피의 [음악]
[09:00] 권고입니다.
[09:02] >> Because normally,
[09:02] let's say I'm
[09:02] running Opus 55 on
[09:03] medium and I don't
[09:04] like the output, I
[09:05] would then add more
[09:06] instructions to that
[09:07] skill. That would be
[09:08] my default go to
[09:09] rather than my
[09:10] default being, Okay,
[09:11] let's just try this
[09:11] task [음악] on high.
[09:12] And I think there's
[09:13] a trade off to do
[09:14] there, right? Like
[09:14] it's worth running
[09:15] both a couple times
[09:16] to see which one's
[09:17] more expensive,
[09:18] which outputs do I
[09:18] like better because,
[09:19] obviously, we're in
[09:20] the game of
[09:22] balancing, you know.
[09:23] Speed, cost, and
[09:24] quality, and that
[09:25] middle ground that
[09:25] works for us. But I
[09:27] usually don't reach
[09:28] for effort; but
[09:29] usually, what I
[09:29] reach for first is
[09:30] adding instruction.
[09:31] >> 그럼 지시를 다 지우면 될까요?
[09:33] 엔트로피기 남기라고 하는 건 세
[09:35] 가지입니다. [음악] 첫째, 목표와
[09:37] 그 이유.
[09:38] 둘째, 다 됐는지 판단할 완료 기준.
[09:41] 셋째, 진짜 시간과 토큰 한도.
[09:44] 순서가 정말 중요할 때만 단계를
[09:46] 정해주고 남기는 규칙에는 언제, 왜
[09:49] 적용되는지 적으라고 합니다. [음악]
[09:51] >> Avoid prescribing
[09:52] steps unless their
[09:52] order completely
[09:54] matters. And if
[09:54] their order really,
[09:55] really does matter
[09:56] and the step in the
[09:56] process is super,
[09:57] super deterministic,
[09:58] then maybe you don't
[09:59] need a Full harness
[10:00] agentic loop
[10:00] anyways. Maybe you
[10:01] need more of an
[10:02] automation that runs
[10:03] on a few scripts or
[10:03] a few pre-determined
[10:05] tool calls. So that
[10:06] is one other thing
[10:07] too, right? Maybe
[10:08] some of the use
[10:08] cases that you're
[10:09] using Claude for, it
[10:10] should just be a
[10:10] Python script that
[10:11] you build out and
[10:11] then you say, hey.
[10:12] Claude, run that
[10:13] Python script or
[10:13] something like that.
[10:15] You don't need tons.
[10:16] Of autonomy for a
[10:17] process if it's
[10:18] very, very
[10:19] predictable and the
[10:20] [음악] same.
[10:21] >> 처음 숙제로 돌아가 볼까요? 검토
[10:23] 하나를 더 붙였을 뿐인데 비용이
[10:25] 89% 늘었습니다. 클로드를 못
[10:28] 믿어서 붙인 장치가 이제는 클로드를
[10:30] 붙잡고 있는 셈입니다. 엔트로픽은 이
[10:32] 기준도 모델이 좋아지면 또 바뀐다고
[10:34] 말합니다.
[10:35] 바꾸기 전으로 평가를 돌려 점수와
[10:38] 비용을 비교해 보라고요. [음악] 새
[10:39] 모델이 나올 때마다 내가 써둔 규칙을
[10:42] 한 번씩 덜어내 보세요.

## 트랜스크립트 — en-orig (내레이션 부분은 영어 더빙 ASR — 인용하지 않음, 판독 대조용. 발췌 여덟 곳의 영어 원음은 이 트랙에도 거의 같게 있다. 무캡션 구간 없음)

[00:00] When we added a review step to every
[00:02] task the AI performed, accuracy remained
[00:04] the same, but costs increased by 89%.
[00:06] This is an experiment personally
[00:08] disclosed by Antropic, the creator of
[00:09] Claude.
[00:10] >> And it's able to figure out how to get
[00:11] there. And adding those intermediate
[00:13] steps where it's reviewing after every
[00:15] tool call, look how much this increased
[00:17] the cost. 89%. This means that
[00:20] >> our habit of assuming that making things
[00:20] more meticulous will lead to better
[00:21] performance is now only costing us more
[00:22] .
[00:24] So, how should we handle phrases like "
[00:25] check twice" or "must check" that we
[00:27] wrote in our settings?
[00:29] Such phrases have become less necessary
[00:31] because models have become smarter.
[00:33] Programs like the Claude code are called
[00:35] a "harness."
[00:36] It is a framework that "puts on" the
[00:37] model to make it perform tasks, much
[00:39] like a harness placed on a horse. Inside
[00:41] , the instructions, skills, tools, and
[00:43] sub-agent rules we wrote accumulate one
[00:45] by one.
[00:48] Agent models often made mistakes. So, we
[00:50] established rules one by one: "Check
[00:53] twice.""Review every half."
[00:55] "Do it in this order."
[00:57] However, a new post on the Antropic blog
[00:59] states that much of this "adding" now
[01:01] actually binds Claude.
[01:03] It
[01:08] suggests striking a balance between
[01:09] adding structure and stepping aside to
[01:09] let Claude do the work.
[01:09] >> And basically, what that means is that
[01:11] we cannot be constraining the model. We
[01:13] can't be telling it so much what to do.
[01:15] It's like if you had an amazing athlete
[01:17] , like, let's just call it a prodigy
[01:19] basketball player, and you're constantly
[01:21] , you know, feeding into their ears like
[01:22] , "Hey, do this, do this, make that pass
[01:24] , shoot there." Like you're telling them
[01:27] exactly what to do, it would be better
[01:28] if you just get out of their way and
[01:30] just let them cook essentially.
[01:32] >> Antropic explains this using the "
[01:33] Goldilocks Zone"—a spot that is just
[01:35] right—neither too hot nor too cold.
[01:38] If there is too little structure, the
[01:40] model wanders; if there is too much, it
[01:41] binds the model.
[01:43] And as the model improves, that ideal
[01:45] spot shifts toward having less structure
[01:47] . The first habit is double-checking.
[01:50] In the past, Claude used to claim he had
[01:52] done everything without even verifying
[01:53] it. However, starting with Opus 5, it
[01:55] verifies things on its own without being
[01:57] told to. That is why Antropic wrote in
[01:59] the documentation to "remove this
[02:01] verification." The experiment was
[02:06] conducted on a small benchmark that
[02:06] mimicked a customer service center. We
[02:12] instructed the system to check the order
[02:12] one more time every time a refund or a
[02:12] referral was made. Performance remained
[02:13] the same, but the cost per ticket
[02:13] increased by 23%.
[02:15] Only unnecessary checks increased. Does
[02:18] that mean we should remove all
[02:19] verification?
[02:20] YouTuber Nate Walk, who read this, does
[02:22] not think so. "
[02:24] >> Dad, now be careful here because I don't
[02:26] think this means we completely remove
[02:28] verification because everyone in their
[02:31] processes has a different definition of
[02:33] good, right? A different good criteria,
[02:35] a different standard quality or quality
[02:37] standard. So you shouldn't be removing
[02:39] that sort of verification and like what
[02:42] does 100%look like? What they're saying
[02:44] to remove is the intermediate steps. If
[02:46] you've got a 10-step process and you
[02:47] previously had it checking its work at
[02:49] every single step, you don't need that
[02:50] anymore." You just kind of run
[02:52] verification at the very end before it
[02:54] gets back to the human for the final
[02:55] handoff.
[02:57] And I think when you have vague
[02:58] verification criteria like "double check
[03:00] , be sure, make no mistakes," that's
[03:01] where you get this whole loop of, "Oh,
[03:03] I'm going to spend extra tokens, I'm
[03:05] going to spend more tool calls, I'm just
[03:06] going to waste your time and money."
[03:09] But if you have a very specific meaning
[03:11] —you know, this is good—stop when you
[03:13] hit this, verify X, Y, and Z exactly.
[03:15] I don't think that's going to be wasting
[03:17] tons of tokens or time. Entropic's
[03:19] >> theorem is the same.
[03:20] Inspect the finished result based on
[03:22] clear completion criteria, return the
[03:24] specific reason to Claude if it fails,
[03:26] and limit the number of retries.
[03:28] Eliminate intermediate review stages.
[03:31] The second is the habit of reviewing at
[03:33] every stage. Older models would get lost
[03:36] during long tasks. When Entropic built
[03:38] the game creation tool with Opus 4.5,
[03:40] they also attached an evaluation agent
[03:42] to test the app at every build stage.
[03:44] In Opus 4.6, the evaluation was removed
[03:46] during the intermediate stages and
[03:48] shifted to a single inspection of the
[03:50] final product. In the Sandan benchmark,
[03:52] when the review model was made to
[03:54] examine each item individually every
[03:56] time Claude invoked a tool, accuracy did
[03:58] not improve, but the cost per ticket
[04:01] jumped from 1.82 cents to 3.4 cents—89%
[04:03] .
[04:04] It is like placing a supervisor next to
[04:05] a skilled chef and having them inspect
[04:07] every single knife stroke. The taste of
[04:09] the food is the same, but the time and
[04:10] labor costs nearly double.
[04:13] The third factor is the habit of
[04:14] predetermining the solution method. If
[04:16] told to follow only the fixed path from
[04:18] step 1 to step 5, Claude will take the
[04:20] long way around even if a shorter path
[04:21] is visible.
[04:26] Therefore, Entropy removed over 80%of
[04:27] the system prompts in Claude's code to
[04:29] align with models like Opus and Fable
[04:31] Five.
[04:32] They also explored several fixed rules.
[04:34] However, the coding evaluation scores
[04:36] did not drop noticeably.
[04:38] The decision-making was shifted from the
[04:40] prompts to Claude. For example, the old
[04:42] system prompts basically instructed
[04:44] against adding comments. However, this
[04:46] is the wrong rule if the codebase is
[04:48] meticulously commented.
[04:50] The new prompt simply tells you to match
[04:52] the comment density, naming conventions
[04:53] , and tone of the surrounding code.
[04:55] There is an even larger example: the
[04:57] task of converting Fermat's Last Theorem
[04:59] into a computer-verified proof.
[05:01] Initially, agents kept getting lost, so
[05:03] a dedicated platform was used to divide
[05:05] and track work. The next time, instead
[05:07] of that platform, they were given
[05:09] ordinary tools like Git and SQL
[05:10] databases without being told how to use
[05:12] them.
[05:14] Consequently, the lead agent personally
[05:16] created announcements, assignments,
[05:17] memos, tasks, and completion lists, and
[05:19] 1,000 agents wrote and read on them.
[05:23] Starting from a portion of the proof,
[05:25] this team finished faster and used only
[05:26] one-third of the output tokens.
[05:28] Therefore, Entropic advises providing
[05:30] broad-purpose tools like shells or SQL
[05:32] rather than narrow tools that perform
[05:34] only one task.
[05:35] The fourth point is the habit of forcing
[05:37] the use of sub-agents. Sub-agents are
[05:39] assistant agents managed by agents
[05:41] handling major tasks. Entropic observed
[05:43] across various corporate sites that a
[05:45] single agent managing context through
[05:47] skills was often more effective than a
[05:48] pre-arranged team of experts.
[05:51] In the top benchmark, when we enforced
[05:53] that fact-checking must be handed over
[05:54] to expert agents, costs increased by 55
[05:56] %compared to the case where it was
[05:58] simply left available. This is because
[06:00] Claude looked up the same orders again
[06:01] anyway after the expert had already
[06:03] checked them.
[06:04] The solution is not to block delegation
[06:06] . It is to tell them when it is best to
[06:08] delegate and leave the decision to
[06:10] Claude. This post also includes a
[06:11] verification command. You just need to
[06:14] update the Claude code and run Dr.
[06:16] Prompt Audit.
[06:17] The network ran this directly on their
[06:20] own Claude code configuration.
[06:21] >> And so far this is good. My setup is
[06:23] pretty clean. I don't have anything like
[06:25] double check your work. It's not very
[06:26] vague. I don't have think step-by-step
[06:28] instructions. I'm not shouting at them.
[06:30] I'm not saying must. never, always, or
[06:32] important in all caps. I'll get into
[06:34] that in a Sec. And every path and skill
[06:36] in my claw.md points to something that
[06:37] actually still exists.
[06:39] But what it did find is that I force sub
[06:41] agents. So, regarding the 55%pattern
[06:43] from the article, three skills always
[06:45] split their work across sub-agents.
[06:46] Instead of letting Claude decide. So
[06:48] that's something else I'll talk about in
[06:49] a sec. There is
[06:50] >> more to the list. Thirty-three skill
[06:52] descriptions exceeding 500 characters.
[06:53] One hundred one-line lessons accumulated
[06:55] in Claude MD.
[06:56] Loading every session.
[06:58] >> The next one is that one off-lesson
[06:59] loaded every session, and this is a
[07:01] problem.
[07:02] At the bottom of My Claude MD, I have
[07:03] one-line lessons of things that I've
[07:05] told it not to do before, and it. It
[07:07] just bakes them in as a little
[07:08] instruction, rather than baking it into
[07:09] maybe that skill or having it like a
[07:11] deterministic check to make sure that
[07:12] thing doesn't happen again.
[07:14] So, this is something I also do need to
[07:14] clean up.
[07:15] >> Entropic planted eight anti-patterns one
[07:16] by one
[07:18] and ran this check. The cost per ticket
[07:20] decreased by an average of 23%,
[07:23] and accuracy increased slightly. Since
[07:25] these are patterns I planted myself, I
[07:26] also added a disclaimer that they are
[07:28] for reference purposes only. The fifth
[07:29] point is the opposite direction. It is
[07:31] the problem of hiding the tokens and
[07:32] time available to Claude or giving him
[07:34] too little.
[07:35] Unseen limits prevent him from sticking
[07:37] to his plan, and limits that are too
[07:39] small cause him to stop working early.
[07:41] In the top benchmark, we budgeted 6,000
[07:43] tokens for a shift with 12 tickets and
[07:45] displayed a countdown for the remaining
[07:46] amount.
[07:48] Even though we didn't enforce the limit
[07:50] , as soon as the countdown ended, Claude
[07:52] stopped working and wrote a handover
[07:53] note. No one read that note, though. The
[07:56] resolution rate for the last five
[07:57] tickets of the shift was 41%.
[07:59] With a 40,000 token budget, it was 100%
[08:01] . It is essentially like stopping in the
[08:03] middle of serving customers just because
[08:04] quitting time was approaching, leaving
[08:05] only a note, and walking away. The same
[08:06] applies to time. Opus 5.5 adjusts the
[08:08] speed of work accordingly if you show it
[08:11] the time. If there is a time budget, it
[08:13] runs more sub-agents in parallel to
[08:15] finish faster.
[08:17] >> But I've never really thought to tell
[08:19] Claude, hey, you know what? I've got 20
[08:21] minutes. I need this done. Just figure
[08:22] it out. Or I've only got 50,000 tokens
[08:25] left this month. Figure it out. That is
[08:27] something that I'm excited to try and
[08:28] see how that works.
[08:30] >> The last part is capitalized emphasis.
[08:32] Important, Must, Critical. Older models
[08:35] didn't follow instructions well, so I
[08:37] had to shout like this. Now, Claude
[08:38] follows system prompts much better.
[08:41] When I added a single line to the top
[08:43] benchmark saying "handle all tickets
[08:45] with special care," it checked the
[08:46] customer's refund history one more time
[08:48] for every refund ticket, and the cost
[08:50] increased by 11%.
[08:52] How hard it works is determined by a
[08:54] setting called "Port." Entropy
[09:00] recommends raising the Port first before
[09:01] adding instructions if the results look
[09:02] shallow.
[09:02] >> Because normally, let's say I'm running
[09:03] Opus 55 on medium and I don't like the
[09:05] output, I would then add more
[09:06] instructions to that skill. That would
[09:08] be my default go-to rather than my
[09:10] default being. Okay, let's just try this
[09:12] task on high. And I think there's a
[09:13] trade-off to do there, right? Like it's
[09:15] worth running both a couple of times to
[09:17] see which one's more expensive, which
[09:18] outputs better, I like it better because
[09:20] , obviously, we're in the game of
[09:22] balancing, you know. Speed, cost, and
[09:24] quality, and that middle ground that
[09:25] works for us.
[09:27] But I usually don't reach for effort;
[09:28] but usually, what I reach for first is
[09:30] adding instruction.
[09:31] >> So, should I just delete all the
[09:32] instructions? There are three things to
[09:34] keep regarding entropy. First, the goal
[09:37] and the reason.
[09:38] Second, the completion criteria to judge
[09:40] if it's done. Third, the actual time and
[09:43] token limit.
[09:46] They say to define steps only when the
[09:47] order is truly important, and to write
[09:48] down when and why they apply in the
[09:49] rules for keeping. Avoid prescribing
[09:51] steps unless their order completely
[09:52] matters.
[09:54] >> And if their order really, really does
[09:56] matter and the step in the process is
[09:57] super, super deterministic, then maybe
[09:59] you don't need a full harness agentic
[10:00] loop anyway.
[10:01] Maybe you need more of an automation
[10:03] that runs on a few scripts or a few
[10:04] pre-determined tool calls.
[10:06] So that is one other thing too, right?
[10:08] Maybe for some of the use cases that
[10:09] you're using Claude for, it should just
[10:10] be a Python script that you build out
[10:12] and then you say, "Hey, Claude, run that
[10:13] Python script or something like that."
[10:16] You don't need tons of autonomy for a
[10:17] process if it's very, very predictable
[10:18] and the same. Shall we
[10:20] >> go back to the first assignment?
[10:24] The cost increased by 89%just by adding
[10:25] one more review. The device you added
[10:25] because you didn't trust Claude
[10:29] is now effectively holding him back.
[10:33] Entropic says that even this criterion
[10:33] changes again as the model improves.
[10:35] It suggests reverting the evaluation to
[10:37] before the change and comparing the
[10:38] scores and costs. Every time a new model
[10:40] comes out, try removing a rule I wrote
[10:42] down one by one.
