---
title: "Tech Bridge — 구글이 직접 밝힌 2027년 개발자의 본업, 코딩이 아니라 판단이다 (한국어 해설, Google Cloud Tech · Philip Kiely)"
type: source
tags: [google-cloud, predictions-2027, judgment, ai-slop, no-ai-slop-manifesto, philip-kiely, code-review, harness, antigravity, gemini-4, async-agents, on-device-ai, hybrid-ai, non-developers, korean-narration, video]
source-url: https://www.youtube.com/watch?v=89kS_KIToiM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Google Cloud Tech 영상(`osjUnYNjDwE`)
date-published: 2026-12-26
ingested: 2026-12-27
created: 2026-12-27
updated: 2026-12-27
---

# Tech Bridge — 구글이 직접 밝힌 2027년 개발자의 본업, 코딩이 아니라 판단이다

[[tech-bridge|Tech Bridge]]의 **9:00 한국어 해설, 공식 챕터 10.** [[google-cloud|Google Cloud]] 공식 영상이 꼽은 2027년 예측 다섯 가지를 따라간다. 가운데에는 [[no-ai-slop-manifesto|안티 슬롭 선언]]을 편집한 [[philip-kiely|Philip Kiely]](신규)와의 대화가 있다.

> **트랙과 인용.** 인용은 모두 ko-orig(`variant=unified`)다. 한국어는 내레이션, 영어는 원본 영상의 원음 발췌(약 39%)다. 무캡션 구간은 없다.
>
> ⚠️ **화자 표시가 없다.** 내레이션이 이름을 댄 사람은 Philip Kiely와 진행자 루크뿐이다. 이름을 모르는 발췌는 *원음* 이라고만 적는다. 원본 영상은 열지 않았다.
>
> **선언문은 원문을 열었다**(https://www.slopmanifesto.com/, 2026-12-27). 대조 결과는 [[no-ai-slop-manifesto]]에 적었다.

## 예측 1. 본업은 판단 (00:23~04:29)

- 원음: *"As agents write more of the code, our value shifts to deciding what's worth building, what good looks like, and what's ready to merge."*(00:38~00:45)
- 선언문의 슬롭 정의와 비대칭을 옮긴다. 천 줄을 만드는 비용은 0에 가까워지는데 검토 비용은 그대로다.
- 선언문의 초안은 AI가 썼다. 원음: *"he did admit to me that the first draft was written by Claude"*(01:36~01:39) ⚠️ 내레이션은 말한 사람이 Kiely라고 한다. 그렇다면 *he* 는 다른 사람인데 누구인지는 나오지 않는다.

### 다 읽어야 하나

- Kiely의 답은 아니오다. 간단한 웹사이트라면 *"I don't need to look at anything."*(02:09~02:11) 띄워 보고 괜찮으면 내보낸다. 성능이나 안정성이 치명적인 것을 만들 때는 *"you need a much, much deeper understanding of what's going on under the hood."*(02:31~02:35)
- ⭐ 해설의 정리: *"얼마나 꼼꼼히 볼지는 누가 썼느냐가 아니라 틀렸을 때 얼마나 큰일이 나느냐로 정하는 겁니다."*(02:44~02:48) → [[risk-proportional-human-review]]
- 과정이 아니라 결과를 보고, 이것이 내가 원하던 것인지 묻는다. 슬롭을 막는 도구를 묻자 그는 프로그램 이름을 대지 않았다(내레이션).

### 뒤집힌 규칙

- 원음: 오랫동안은 모델이 미묘한 버그를 낼 테니 사람이 훑어야 한다고 했다. *"Now, it's the opposite."*(03:54~03:55) 이제는 모델이 *"the entire history of human written software"*(03:59~04:01)를 훑어 운영체제와 네트워크 코드의 취약점을 찾는다. → [[automated-code-review]]
- 그래서 선언문에는 AI를 어디에 쓰고 쓰지 말라는 목록이 없다고 해설은 설명한다: *"오늘 정한 규칙이 금방 낡아버니까요."*(04:22~04:23)

## 예측 2. 새 모델보다 도구와 맥락 (04:29~05:56)

- 원음: [[gemini-4|Gemini 4]] Neon을 최소한의 래퍼에 넣으면 *"it scores 12.8%."*(04:44) 같은 모델을 [[antigravity|Antigravity]]에서 돌리면 *"the score triples to 39% on the same bench."*(04:53~04:58)
- 차이는 셋이다(내레이션). 어떤 맥락을 주는지, 어떤 도구를 쥐여 주는지, 얼마나 촘촘하게 검증을 되풀이하는지.
- 원음: *"And a better harness doesn't mean a bigger one."*(05:37~05:39) → [[harness-engineering]]
- ⚠️ *"구글이 자기네 제품으로 재서 발표한 점수라는 점은 감안해야 합니다."*(05:22~05:24) 벤치마크의 이름은 자막에서 판독되지 않는다(*Swissy sweep*).

## 예측 3. 일을 통째로 맡기기 (05:56~06:55)

- 원음: *"more than half of routine work like upgrades, security patches, and migrations will show up as finished PRs just waiting for review."*(06:08~06:16)
- 해설의 비유는 택배다. 옆자리에서 길을 알려 주는 대신 주소를 정확히 적는다. 사람에게 남는 일은 합칠지 돌려보낼지 고르는 것이다. → [[cloud-agent-delegation]]

## 예측 4. 휴대폰 안의 작은 AI (06:55~07:51)

- 원음: *"on-device and small models will handle the simple, frequent stuff like sorting, routing, and yes or no checks"*(07:02~07:10) 추론이 필요하면 큰 모델을 부른다. 이점은 속도, 개인정보, 비용이다. → [[system-1-model]]
- 큰 모델끼리도 나눈다: *"안티그래비티에서는 네온이 계획을 세우고 더 빠른 하이드로젠이 실행을 맡을 수 있어요."*(07:42~07:46) → [[model-mixing-economics]]

## 예측 5. 비개발자가 더 많은 코드를 낸다 (07:51~08:24)

- 진행자 루크의 원음: *"I think 2027 will be the year where more code is shipped by non-developers than developers."*(08:00~08:06) → [[non-engineer-software-majority]]
- *"구글의 공식 전망이 아니라 루크 개인의 예측입니다."*(08:18~08:19)

## 맺음 (08:24~09:00)

- *"맡기기 전에 원하는 결과를 한 문장으로 적고 받은 뒤에 이게 정말 원하던 건지 묻는 거예요."*(08:42~08:46)

## 위키의 읽기

- 다섯 예측은 하나로 모인다. 코드를 누가 쓰든(1 · 5), 얼마나 오래 혼자 돌든(3), 어느 모델이 맡든(4) 사람이 정할 것은 **무엇을, 어디까지면 됐는지** 다. 2번만 결이 다른데, 이것은 판단이 아니라 환경에 투자하라는 말이다.
- 하루 먼저 들어온 [[tech-bridge-ibm-eight-ai-predictions-2027|IBM의 예측 여덟]]과 두 곳이 겹친다. 작은 모델과 큰 모델의 분담, 오래 혼자 일하는 에이전트다. 판매자가 다른데 방향이 같다는 정도의 신호로만 본다.

## ⚠️ 유보

- 예측이고 맞았는지 볼 기준이 없다. *절반 넘는 일상 작업* 의 근거도 나오지 않는다.
- 12.8%와 39%의 비교에서 시도 횟수 · 비용 · effort는 알 수 없다. 자사 하네스가 이기는 자사 측정이다.

## 등장 인물 · 조직 · 개념

- 인물: [[philip-kiely]](신규). 진행자 루크와 Smitha는 성이 나오지 않아 페이지를 만들지 않았다.
- 조직 · 제품: [[google-cloud]] · [[antigravity]] · [[gemini-4]]
- 개념: [[no-ai-slop-manifesto]] · [[ai-slop]] · [[risk-proportional-human-review]] · [[harness-engineering]] · [[automated-code-review]] · [[model-mixing-economics]] · [[non-engineer-software-majority]] · [[cloud-agent-delegation]] · [[system-1-model]]

## References

- 영상: https://www.youtube.com/watch?v=89kS_KIToiM (raw: `01.raw/articles/2026-12-26_구글이 직접 밝힌 2027년 개발자의 본업, 코딩이 아니라 판단이다.md`)
- 선언문(2026-12-27 열람): *No AI Slop: A Manifesto* — https://www.slopmanifesto.com/
- 설명란 링크(위키 미열람): 원본 영상 `osjUnYNjDwE`
- 이어 읽기: [[tech-bridge-dex-horthy-twelve-rules-no-slop-factory]] · [[tech-bridge-yk-sugi-google-ai-code-review-watermelon]] · [[tech-bridge-ibm-eight-ai-predictions-2027]]
