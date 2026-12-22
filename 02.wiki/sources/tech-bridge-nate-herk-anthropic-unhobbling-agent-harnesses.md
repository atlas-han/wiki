---
title: "Tech Bridge — AI에게 검토를 더 시킬수록 돈만 더 든다 | Anthropic (한국어 해설): Unhobbling agent harnesses — 골디락스 존 · 두 번 확인해 · 도구 호출마다 검토 +89% · 시스템 프롬프트 80% 삭제 · 서브에이전트 강제 +55% · 직접 점검 · 너무 작은 예산 · 대문자 강조 · 남길 것 셋"
type: source
tags: [anthropic, unhobbling-agent-harnesses, nate-herk, claude-code, claude-md, harness, prompt-debt, harness-pruning, verification, intermediate-review, completion-criteria, system-prompt, general-tools, subagents, prompt-audit, token-budget, time-budget, handoff-note, caps-emphasis, effort, goldilocks-zone, claude-opus-5-5, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=Vuz8M8-R7-I
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Anthropic 블로그 *Unhobbling agent harnesses*(2026-12-08) · Nate Herk 영상 `QvQciQvf9Zo` (둘 다 위키 미열람)
date-published: 2026-12-11
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — AI에게 검토를 더 시킬수록 돈만 더 든다 (Anthropic · Nate Herk)

[[tech-bridge|Tech Bridge]]의 **10:44 한국어 해설, 공식 챕터 10.** [[anthropic|Anthropic]] 블로그 글 *Unhobbling agent harnesses*(2026-12-08, 설명란 표기)의 실험 수치를 [[nate-herk|Nate Herk]](신규)의 반응 영상 발췌와 함께 따라간다. 줄기는 한 문장이다 — **모델이 똑똑해진 지금, 예전 모델의 실수를 막으려고 덧댄 규칙이 오히려 Claude를 붙잡는다.** 버릴 습관 여섯(두 번 확인 · 단계마다 검토 · 푸는 방법 지정 · 서브에이전트 강제 · 예산 숨기기 · 대문자 강조)마다 Anthropic이 고객 상담 벤치마크에서 잰 비용 수치가 붙고, 남길 것 셋(목표와 이유 · 완료 기준 · 진짜 한도)으로 맺는다. 11-09 [[prompt-debt|프롬프트 부채]]의 Lance Martin 편과 같은 방향의 **Anthropic 공식 글** 이고, 이번엔 문장이 아니라 **하네스 구조** (검토 단계 · 서브에이전트 · 예산)까지 내려간다.

해설의 첫 문장: *"AI가 일할 때마다 검토를 붙였더니 정확도는 그대로인데 비용만 89% 늘었습니다."*(00:00~00:05)

해설의 맺음: *"새 모델이 나올 때마다 내가 써둔 규칙을 한 번씩 덜어내 보세요."*(10:38~10:42)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션이다. **Nate Herk의 발췌 여덟 곳은 두 트랙 모두에 영어 그대로 잡혔다** — 영어 인용은 ko-orig 표기를 썼다. `en-orig`의 내레이션 부분은 영어 더빙의 ASR이라 인용하지 않았다(판독 대조용). ⚠️ 이 회차에도 영상 포맷을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> **무캡션 구간 없음**(4.5초 기준, 두 트랙 모두).
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. 판독하지 못한 자리는 그렇다고 적었다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 Anthropic 블로그 원문과 Nate Herk의 원본 영상(`QvQciQvf9Zo`)을 열지 않았다. 실험 수치는 내레이션이 옮긴 대로이고 대조하지 않았다. 벤치마크의 이름은 캡션에 없다(*고객 상담 창구를 흉내 낸 작은 벤치마크*).

## 1. 훅: 검토를 더 붙였더니 (00:00~00:29)

- *"AI가 일할 때마다 검토를 붙였더니 정확도는 그대로인데 비용만 89% 늘었습니다."*(00:00~00:05) *"클로드를 만든 앤트로픽이 직접 공개한 실험입니다."*(00:05~00:07)
- Nate Herk(원음): *"adding those intermediate steps where it's reviewing after every tool call, look how much this increased the cost. 89%."*(00:12~00:17)<!--k-->
- *"더 꼼꼼히 시키면 더 잘할 거라는 우리 습관이 이제는 돈만 더 들게 한다는 거죠."*(00:18~00:23)

## 2. 모델이 똑똑해지면 규칙은 족쇄가 된다 (00:29~01:47)

- **하네스**: *"클로드 코드 같은 프로그램을 하니스라고 부릅니다."*(00:32~00:34)[=하네스] *"말에 씌우는 마구처럼 모델을 씌워서 일을 시키는 틀이죠."*(00:34~00:38) *"그 안에 우리가 쓴 지시문, 스킬, 도구, 서브 에이전트 규칙이 차곡차곡 쌓입니다."*(00:38~00:45) → [[claude-code]] · [[harness-engineering]]
- 덧댐의 역사: *"에이전트 모델은 자주 실수했습니다. 그래서 우리는 규칙을 하나씩 뒀죠. 두 번 확인해."*(00:48~00:51) ⚠️ 이어지는 *반개마다 검토해*(00:53)는 판독 미정.
- **글의 주장**: *"그런데 앤트로픽 블로그의 새 글은 이 덧댐 상당수가 이제 오히려 클로드를 묶는다고 말합니다."*(00:57~01:01) *"구조를 더하는 것과 클로드가 일하도록 비켜주는 것 사이에서 균형을 잡으라는 거죠."*(01:03~01:08)
- Nate Herk(원음, 농구 비유): *"we cannot be constraining the model. We can't be telling it so much what to do."*(01:11~01:14)<!--k--> *"it'd be better if you just get out of their way and just let them cook"*(01:27~01:29)<!--k-->
- **골디락스 존**: *"앤트로픽은 이걸 골디락스 존으로 설명합니다."*(01:31~01:33) *"구조가 너무 적으면 모델이 헤매고 너무 많으면 모델을 묶습니다."*(01:38~01:40) *"그리고 모델이 좋아질수록 그 알맞은 자리가 구조가 적은 쪽으로 옮겨갑니다."*(01:40~01:46) → [[harness-pruning]]

## 3. '두 번 확인해'의 값 (01:47~03:30)

- *"예전 클로드는 확인도 안 하고 다 했다고 말하곤 했거든요. 그런데 오퍼스 5부터는 시키지 않아도 스스로 확인합니다."*(01:48~01:55)[=Opus 5] *"그래서 앤트로픽은 이런 확인 지우라고 문서에 적었습니다."*(01:57~02:00)
- **실험 — 한 번 더 조회**: *"실험은 고객 상담 창구를 흉내 낸 작은 벤치마크에서 했습니다."*(02:02~02:04) *"환불이나 상담 이관을 할 때마다 주문을 한 번 더 조회하라고 시켰죠."*(02:06~02:08) *"성능은 그대로인데 티켓 하나당 비용은 23% 증가했습니다."*(02:10~02:12)
- **반론 — 검증을 다 빼라는 게 아니다**(Nate Herk 원음): *"I don't think this means we completely remove verification because everyone in their processes has a different definition of good"*(02:25~02:33)<!--k--> *"What they're saying to remove is the intermediate steps."*(02:42~02:44)<!--k--> *"You just kind of run verification at the very, very end before it gets back to the human for the final handoff."*(02:50~02:55)<!--k-->
- 모호한 기준 vs 구체적 기준(원음): *"when you have a vague verification criteria like double check, be sure, make no mistakes, that's where you get this whole loop"*(02:56~03:03)<!--k--> *"But if you have a very specific this means, you know, this is good, stop when you hit this, verify X, Y and Z exactly. I don't think that's going to be wasting a ton of tokens or time."*(03:08~03:17)<!--k--> → [[verifiable-goals]]
- **Anthropic의 정리**: *"끝난 결과물을 분명한 완료 기준으로 검사하고 실패하면 구체적인 이유를 클로드에게 돌려주고 재시도 횟수는 제한하라. 중간 검토 단계는 빼라."*(03:19~03:27)

## 4. 도구를 부를 때마다 검토하면 (03:30~04:12)

- *"두 번째는 단계마다 검토하는 습관입니다. 예전 모델은 긴 작업을 하다 보면 길을 잃었거든요."*(03:31~03:35)
- Anthropic 자신의 이력: *"오퍼스 4.5로 게임 제작 도구를 만들 때는 빌드 단계마다 앱을 시험하는 평가 에이전트를 붙였습니다."*(03:38~03:42) *"오퍼스 4.6에서는 그 평가를 중간에서 빼고 마지막 완성물을 한 번 검사하는 것으로 옮겼고요."*(03:44~03:49) → [[claude-opus-4-5]] · [[claude-opus-4-6]]
- **실험 — 도구 호출마다 검토 모델**: *"클로드가 도구를 부를 때마다 검토 모델이 하나하나 들여다보게 했더니 정확도는 오르지 않고 티켓당 비용이 1.82센트에서 3.4비센트로 뛰었습니다."*(03:51~04:01) *"89%입니다."*(04:01) ⚠️ *3.4비센트* 의 둘째 자리는 판독 미정(더빙 *3.4 cents*).
- 비유: *"솜씨 좋은 요리사 옆에 감독관을 세워두고 칼질 한 번마다 검사받게 하는 셈이죠."*(04:03~04:07) → [[layered-verification-every-loop]]와 긴장한다(아래 *위키의 읽기*).

## 5. 시스템 프롬프트 80%를 지웠다 (04:12~05:35)

- *"세 번째는 푸는 방법까지 정해주는 습관입니다."*(04:13~04:14) *"1번부터 5번까지 정해진 길로만 가라고 하면 클로드는 더 짧은 길이 보여도 빙 돌아갑니다."*(04:14~04:21)
- **Claude Code 시스템 프롬프트**: *"그래서 엔트로픽은 오퍼스와 페이블 파이브 같은 모델에 맞춰 클로드 코드의 시스템 프롬프트를 80% 넘게 지웠습니다."*(04:25~04:30)[=Anthropic · Opus · Fable 5] *"그런데 코딩 평가 점수는 눈에 띄게 떨어지지 않았습니다."*(04:33~04:37) *"판단을 프롬프트에서 클로드에게 넘긴 겁니다."*(04:38~04:40)
- 예 — 주석: *"예를 들어 예전 시스템 프롬프트는 기본적으로 주석을 달지 말라고 했습니다."*(04:40~04:44) *"새 프롬프트는 주변 코드의 주석 밀도와 이름 짓기, 말투에 맞추라고만 합니다."*(04:50~04:53)
- **예 — 페르마의 마지막 정리**: *"페르마의 마지막 정리를 컴퓨터로 검증하는 증명으로 옮기는 작업입니다."*(04:55~04:59) *"처음에는 에이전트들이 자꾸 길을 잃어서 일을 나누고 추적하는 전용 플랫폼을 썼습니다."*(05:01~05:04) *"다음번엔 그 플랫폼 대신 깃과 SQL 데이터베이스 같은 평범한 도구만 주고 어떻게 쓸지는 말하지 않았습니다."*(05:04~05:11) *"그러자 리드 에이전트가 공지, 배정, 메모, 할 일, 끝난 일표를 직접 만들었고 에이전트 1,000명이 거기에 쓰고 읽었습니다."*(05:13~05:20) *"앞선 증명 일부에서 출발한 이 팀은 더 빨리 끝냈고 출력 토큰은 3분의 1만 썼습니다."*(05:22~05:26) → [[ai-formal-verification]]
- 권고: *"그래서 엔트로픽은 한 가지 일만 하는 좁은 도구보다 셸이나 SQL처럼 쓰임새가 넓은 도구를 주라고 합니다."*(05:26~05:33) → [[tools-and-context-over-harness]]

## 6. 서브에이전트를 강제하면 (05:35~06:10)

- *"엔트로픽이 여러 기업 현장에서 보니 스킬로 맥락을 관리하는 에이전트 하나가 미리 짜던 전문가 팀보다 나은 경우가 많았습니다."*(05:42~05:48)
- **실험 — 위임 강제**: *"상단 벤치마크에서 사실 확인을 꼭 전문가 에이전트에게 넘기라고 강제했더니 쓸 수 있게만 둔 경우보다 비용이 55% 늘었습니다."*(05:50~05:56)[=상담] *"전문가가 주문을 조회하고 나서 클로드도 어차피 같은 주문을 또 조회했거든요."*(05:59~06:03)
- 해법: *"언제 위임하면 좋은지 알려주고 판단은 클로드에게 맡기는 거죠."*(06:06~06:08)

## 7. 직접 점검해 봤더니 (06:10~07:28)

- **점검 명령**: *"이 글에는 점검 명령도 함께 나왔습니다."*(06:08~06:10) *"클로드 코드를 업데이트하고 닥터 프롬프트 오디트를 실행하면 됩니다."*(06:13~06:17) ⚠️ 명령 이름은 판독 미정(더빙 *Dr. Prompt Audit*). → [[prompt-debt]]
- **Nate Herk의 결과**(원음): *"My setup is pretty clean. I don't have anything like double check your work."*(06:23~06:25)<!--k--> *"But what it did find is that I force sub agents. So the 55% pattern from the article, three skills always split their work across sub agents. Instead of letting Claude decide."*(06:38~06:47)<!--k-->
- 내레이션: *"500자가 넘는 스킬 설명이 서른세 개. 클로드 엠디에 쌓인 한 줄짜리 교훈이 100개. 매 세션 전부 불러옵니다."*(06:51~06:57)[=CLAUDE.md]
- 원음: *"At the bottom of My Claude MD, I have one line lessons of things that I've told it not to do before"*(07:02~07:06)<!--k--> *"rather than baking it into maybe that skill or having like a deterministic check to make sure that thing doesn't happen again."*(07:08~07:13)<!--k-->
- **Anthropic의 점검 실험**: *"엔트로픽은 안티 패턴 여덟 개를 하나씩 심어두고 이 점검을 돌려봤습니다."*(07:15~07:19) *"티켓당 비용은 평균 23% 줄었고 정확도는 조금 올랐습니다."*(07:20~07:23) *"직접 심은 패턴이라 참고용으로 도라는 단서도 달았습니다."*(07:25~07:27)[=보라는]

## 8. 너무 적게 줘도 문제다 (07:28~08:29)

- *"다섯 번째는 반대 방향입니다. 클로드가 쓸 수 있는 토큰과 시간을 숨기거나 너무 작게 주는 문제입니다."*(07:27~07:33) *"보이지 않는 한도에는 계획을 맞출 수 없고 너무 작은 한도는 일을 일찍 멈추게 합니다."*(07:35~07:39)
- **실험 — 카운트다운**: *"티켓 12개짜리 근무에 토큰 6,000개 예산해 주고 남은 양을 카운트다운으로 보여줬습니다."*(07:41~07:47) *"한도를 강제하지도 않았는데 카운트다운이 줄자 클로드는 일을 멈추고 인계 메모를 썼습니다. 그 메모는 아무도 읽지 않았고요."*(07:48~07:54) *"근무 마지막 다섯 티켓 해결률은 41%."*(07:54~07:56) *"4만 토큰 예산에서는 100%였습니다."*(07:58~08:00)
- 비유: *"퇴근 시간이 다가온다고 손님을 받다 말고 쪽지만 남기고 간 셈이죠."*(08:00~08:04)
- **시간**: *"오퍼스 5.5는 시간을 보여주면 그에 맞춰 일의 속도를 조절합니다."*(08:06~08:11) *"시간 예산이 있으면 서브 에이전트를 더 많이 병렬로 돌려서 더 빨리 끝내기도 하고요."*(08:11~08:15) → [[claude-opus-5-5]]
- 원음: *"But I've never really thought to tell Claude, hey, you know what? I've got 20 minutes. I need this done. Just figure it out."*(08:17~08:22)<!--k-->

## 9. IMPORTANT, MUST, CRITICAL (08:29~09:31)

- *"마지막은 대문자 강조입니다."*(08:30) *"예전 모델은 지시를 잘 안 따라서 이렇게 소리쳐야 했죠."*(08:33~08:36) *"지금 클로드는 시스템 프롬프트를 훨씬 잘 따릅니다."*(08:38~08:40)
- **실험 — 특히 조심해서**: *"특히 조심해서 처리해라는 한 줄을 넣었더니 환불 티켓마다 고객의 환불 이력을 한 번 더 조회했고 비용이 11% 들었습니다."*(08:43~08:50)
- **effort 먼저**: *"얼마나 열심히 일할지는 에포트라는 설정으로 정합니다."*(08:52~08:54) *"결과가 얕아 보이면 지시를 더하기 전에 에포트부터 올리라는 게 엔트로피의 권고입니다."*(08:54~09:00)[=effort · Anthropic] → [[reasoning-effort-levels]]
- 원음(고백): *"I would then add more instructions to that skill. That would be my default go to rather than my default being, Okay, let's just try this task on high."*(09:04~09:11)<!--k-->

## 10. 그럼 무엇을 남기나 (09:31~10:44)

- **남길 것 셋**: *"첫째, 목표와 그 이유."*(09:35~09:37) *"둘째, 다 됐는지 판단할 완료 기준."*(09:38) *"셋째, 진짜 시간과 토큰 한도."*(09:41)
- *"순서가 정말 중요할 때만 단계를 정해주고 남기는 규칙에는 언제, 왜 적용되는지 적으라고 합니다."*(09:44~09:49)
- 원음(덧붙임 — 결정적 과정이면 에이전트가 아니다): *"if their order really, really does matter and the step in the process is super, super deterministic, then maybe you don't need a Full harness agentic loop anyways."*(09:54~10:00)<!--k--> *"Maybe some of the use cases that you're using Claude for, it should just be a Python script"*(10:07~10:10)<!--k-->
- 맺음: *"클로드를 못 믿어서 붙인 장치가 이제는 클로드를 붙잡고 있는 셈입니다."*(10:25~10:30) *"엔트로픽은 이 기준도 모델이 좋아지면 또 바뀐다고 말합니다."*(10:30~10:34) *"바꾸기 전으로 평가를 돌려 점수와 비용을 비교해 보라고요."*(10:35~10:38) *"새 모델이 나올 때마다 내가 써둔 규칙을 한 번씩 덜어내 보세요."*(10:38~10:42)

## 위키의 읽기

- **[[prompt-debt]]의 공식판이자 확장판** 이다. 11-09 Lance Martin 편은 *문장*(과잉 지시 · 모순 규칙 · 낡은 설정)을 다뤘고, 이 편은 같은 논리를 **하네스 구조** 로 넓힌다 — 중간 검토 단계 · 서브에이전트 강제 · 숨긴 예산. 수치가 다르다는 점은 남겨 둔다: 11-09 해설은 *두 번 검증* 한 줄에 티켓당 +48%, 이 편은 *한 번 더 조회* 에 +23%. 같은 실험의 다른 조건인지 다른 실험인지는 캡션으로 알 수 없다. ⚠️ 두 편 모두 벤더 자기 실험의 2차 전달이다.
- **검증을 빼라는 게 아니라 자리를 옮기라는 것** 이다 — 중간에서 끝으로, 모호한 주문(*두 번 확인해*)에서 구체적 완료 기준으로. Nate Herk의 반론이 이 선을 그었고 내레이션은 Anthropic의 정리도 같다고 한다. 이것은 [[verifiable-goals]]가 말해 온 *강한 기준* 과 같은 자리다.
- **[[layered-verification-every-loop]]와의 긴장.** 그 페이지는 Anthropic 자신의 *루프마다 다층 검증*(30k 머지 · 7겹 리뷰)을 다룬다. 이 편은 *도구 호출마다 검토* 가 정확도를 올리지 못하고 비용만 89% 늘렸다고 한다. 둘은 단위가 다르다 — 앞의 것은 **머지 단위**(사람이 받기 전 결과물), 이 편이 빼라는 것은 **작업 안의 중간 단계** 다. ⚠️ 이 구분은 위키의 읽기다.
- **너무 작은 예산의 실패 양식**(카운트다운이 줄자 일을 멈추고 아무도 안 읽는 인계 메모를 남긴다)은 이 위키에 처음 들어온 관찰이다. 한도를 **숨기지 말고 진짜로** 주라는 처방은 [[harness-pruning]]의 *지우기* 와 반대 방향의 균형추다.

## ⚠️ 유보

- 실험은 모두 Anthropic이 자사 모델로 *고객 상담 창구를 흉내 낸 작은 벤치마크* 에서 잰 것이고, 이 편은 그 수치를 내레이션으로 옮긴다. 벤치마크 이름 · 표본 크기 · 반복 횟수는 캡션에 없다.
- 점검 실험(−23%)은 *직접 심은 패턴* 에 대한 것이라 Anthropic 스스로 참고용이라 했다.
- 시스템 프롬프트 80% 삭제 뒤 *코딩 평가 점수는 눈에 띄게 떨어지지 않았다* 는 어떤 평가인지 캡션에 없다.
- 명령 이름(*닥터 프롬프트 오디트*)은 판독하지 못했다.

## 등장 인물 · 조직 · 개념

- 인물: [[nate-herk]](신규)
- 조직 · 제품: [[anthropic]] · [[claude-code]] · [[claude-opus-4-5]] · [[claude-opus-4-6]] · [[claude-opus-5-5]] · Fable 5(발화) · Git · SQL
- 개념: [[prompt-debt]] · [[harness-pruning]] · [[verifiable-goals]] · [[layered-verification-every-loop]] · [[reasoning-effort-levels]] · [[tools-and-context-over-harness]] · [[ai-formal-verification]] · [[harness-engineering]]

## References

- 영상: https://www.youtube.com/watch?v=Vuz8M8-R7-I (raw: `01.raw/articles/2026-12-11_AI에게 검토를 더 시킬수록 돈만 더 든다 Anthropic.md`)
- 설명란 링크(위키 미열람): *Unhobbling agent harnesses* (Anthropic, 2026-12-08) https://claude.dev/blog/unhobbling-agent-harnesses/ · 원본 영상 *Claude Just Released the New Rules of How to Prompt it | Nate Herk* `QvQciQvf9Zo`
- [[tech-bridge]] · [[anthropic]] · [[nate-herk]] · [[prompt-debt]] · [[harness-pruning]]
