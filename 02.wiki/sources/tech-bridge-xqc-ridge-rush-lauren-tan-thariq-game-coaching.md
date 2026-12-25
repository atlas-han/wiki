---
title: "Tech Bridge — 코딩 모르는 스트리머가 최고의 개발자들에게 훈수 받으면 게임을 만들 수 있을까? (한국어 해설, xQc · Lauren Tan · Thariq)"
type: source
tags: [xqc, lauren-tan, thariq-shihipar, codex, openai, ridge-rush, unreal-engine, vibe-coding, ai-game-development, prompting, prototyping, subagents, video-feedback, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=U56ebMCwhLc
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 xQc 방송의 통화 `a-r0b7G6d6I` · `9Ua34HrWjXc` (위키 미열람)
date-published: 2026-12-24
ingested: 2026-12-25
created: 2026-12-25
updated: 2026-12-25
---

# Tech Bridge — 코딩 모르는 스트리머가 최고의 개발자들에게 훈수 받으면 게임을 만들 수 있을까?

[[tech-bridge|Tech Bridge]]의 **9:51 한국어 해설, 공식 챕터 8.** 코딩을 모르는 게임 스트리머 [[xqc|xQc]](신규)가 방송 중에 [[lauren-tan|Lauren Tan]]과 [[thariq-shihipar|Thariq Shihipar]]의 조언을 들으며 [[codex|Codex]]로 3D 레이싱 게임 *Ridge Rush*(이름은 설명란)를 만든다. 첫 버전은 잘 달렸지만 재미가 없었다. 두 번째 주문이 달라진 지점은 코드가 아니라 **언제 넘어지고 언제 지는가** 였다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 방송 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. 무캡션 구간은 없고 발췌는 약 3분 5초(31%)다.
>
> ⚠️ **2차 전달이다.** 위키는 원본 방송을 열지 않았다. 화자 표시가 없어 내레이션의 소개로 정했다.

## 1. 레벨 0 (00:00~00:27)

- xQc: *"I know literally nothing."*(00:07~00:08) *"you're talking about like a level zero."*(00:10~00:11)
- 해설의 질문: *"잘 돌아가긴 해도 재미가 없다면 뭐라고 고치시겠어요?"*(00:16~00:21)

## 2. 뭐라고 말할지 모를 때 (00:27~01:38)

- 처음 만들던 것은 공포 게임이었다. 분위기는 났지만 플레이어에게 무엇을 시킬지 정하지 못했다.
- Lauren: 모르는 것부터 AI에게 털어놓고, 원하는 분위기는 이미지로 보인다(내레이션). 용어를 모르면 그것도 묻는다: *"hey, I don't know the terminology for graphics. Tell me, and then it will tell you what they mean."*(00:55~01:00)
- 무엇을 만들지 모르겠으면 몇 가지를 만들게 하고, 해 본 뒤 고른다(내레이션). → [[prototype-wide-then-one-deep]](신규)

## 3. 물리를 넣기 전에 (01:38~03:08)

- AI가 물리 효과도 잘 만드느냐는 물음에 Thariq는 쓸 자리부터 따진다: *"we have to figure out how to make physics part of the the game loop, right?"*(01:51~01:54)
- xQc가 고른 것은 언덕을 오르내리는 레이싱이다. 첫 주문은 *"when I accelerate, I do a wheelie, right? And when I uh brake, I do a stoppie pretty much, right?"*(02:56~03:03) — 조작은 있고, 왜 어려운지는 없다.

## 4. 셋이 나눠 만든 첫 버전 (03:08~04:33)

- 서브에이전트를 최대한 많이 불러 달라고 했고, Codex는 셋에게 맡겼다: *"하나는 차의 움직임을 계산하고 하나는 트럭의 생김새를 만들고 나머지는 협곡을 만듭니다."*(03:17~03:21) 합치고 돌려 보는 일은 지시한 AI의 몫이다.
- 추론 강도: *"타릭은 울트라까지는 과하다며 한 단계 낮은 엑스트라 하이를 권합니다."*(03:35~03:39) → [[reasoning-effort-levels]]
- 결과는 매끄러웠다. *"I thought this would be like a jank fest."*(04:22) *"this is playable."*(04:31) 그러나 기대한 *몇 미터마다의 언덕* 이 없었다: *"you have a hill every like every couple meters, right?"*(04:11~04:15)

## 5. 다시 쓴 주문 (04:33~06:10)

- 조언(화자 미특정, 챕터 제목은 *로렌의 조언*): *"explain to it why what it built does not match what you want."*(04:52~04:57)
- 첫 주문에 빠진 것: *"그런데 정작 그 앞바퀴를 왜 들어야 하는지, 어느 순간에 차가 넘어져야 하는지는 빠져 있었죠."*(05:09~05:15)
- 두 번째 주문: *"the hills are abrupt. They're very frequent."*(05:27~05:29) *"the player has to wheelie not too much, not to flip, but has to have enough speed to go up the hill."*(05:33~05:38)
- 실패 조건(지붕이 땅에 닿으면 처음부터), 동전과 업그레이드, 빠듯한 연료, 미끄러운 진흙, 공중제비 점수를 붙였다. → [[failure-condition-brief]](신규)

## 6. 다시 달려 보니 (06:10~07:08)

- 언덕이 이어지고 동전 · 연료 · 묘기 점수가 보이며, 뒤집히면 판정이 뜬다.
- 남은 불만은 손맛이다. 앞부분이 자연스럽게 까딱이지 않는다. Codex는 고친 뒤 자동 주행 시험을 통과했다고 보고했고, 해설은 되묻는다: *"그런데 이 말만 듣고 운전하는 맛까지 좋아졌다고 할 수 있을까요?"*(07:04~07:07)

## 7. 말 대신 보여 주기 (07:08~08:36)

- Lauren: 게임 안에 설정창을 넣어 중력 같은 값을 그 자리에서 바꿔 본다(내레이션).
- Thariq: *"record yourself playing the game and point at things and be like, Hey, this is what I like. this is what I don't like"*(07:35~07:41) → [[viewpoint-bug-report]]
- 그림 · 대본 · 참고 자료 · 시험 버전을 한곳에 모아 새 대화가 먼저 읽게 한다(내레이션).
- 스웜은 갈래를 벌릴 때 쓴다(화자 미특정): *"if you swarm everything that can actually slow you down."*(08:23~08:25) *"swarmed a few different prototypes"*(08:31) → [[agent-swarm]]

## 8. 마지막 질문 (08:36~09:51)

- *"Is it fun? Always ask yourself this question."*(09:02~09:04)(화자 미특정)
- 결말은 열려 있다: *"마지막으로 고친 차가 얼마나 자연스럽게 움직이는지는 확인할 수 없어요."*(09:15~09:18)
- 해설의 맺음: *"가장 자세히 설명한 건 코드가 아니었어요. 언덕 앞에서 어느 순간에 발을 떼야 재밌는지였죠."*(09:31~09:36)

## 위키의 읽기

- 두 주문의 차이는 길이가 아니라 종류다. 첫 주문은 **조작** 을, 둘째는 **긴장과 실패** 를 적었다.
- 자동 주행 시험은 *돌아간다* 를 확인하지 *재미있다* 를 확인하지 않는다. 뒤의 것은 사람이 달려 봐야 한다.
- 첫 버전은 부품별로 나눈 병렬이었고, 두 사람이 권한 것은 **갈래별** 병렬이다. 같은 서브에이전트라도 얻는 것이 다르다.

## ⚠️ 유보

- 방송 편집본의 해설이라 걸린 시간 · 비용 · 실패한 시도는 캡션에 없다.
- 두 조언자가 옆에 있었다. 혼자였을 때의 결과는 알 수 없다.
- Thariq는 해설에서 *오픈 AI의 타리크* 로 소개된다. 11-30 절의 합류 소식과 맞는다.

## 등장 인물 · 조직 · 개념

- 인물: [[xqc]](신규) · [[lauren-tan]] · [[thariq-shihipar]]
- 제품: [[codex]] · [[grokbot]](Lauren의 소속 소개로 언급) · Unreal Engine 5 · Hill Climb Racing(참고 게임)
- 개념: [[failure-condition-brief]](신규) · [[prototype-wide-then-one-deep]](신규) · [[viewpoint-bug-report]] · [[agent-swarm]] · [[adjective-verb-steering]] · [[reasoning-effort-levels]]

## References

- 영상: https://www.youtube.com/watch?v=U56ebMCwhLc (raw: `01.raw/articles/2026-12-24_코딩 모르는 스트리머가 최고의 개발자들에게 훈수 받으면 게임을 만들 수 있을까?.md`)
- 설명란 링크(위키 미열람): 원본 `a-r0b7G6d6I` · xQc Gaming 방송 `9Ua34HrWjXc`
