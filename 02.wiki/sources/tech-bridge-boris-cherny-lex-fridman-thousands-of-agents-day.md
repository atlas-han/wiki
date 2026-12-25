---
title: "Tech Bridge — 앤트로픽 엔지니어의 하루, 수천 개의 에이전트가 대신 일한다 (한국어 해설, Lex Fridman Podcast #507 · Boris Cherny · Katelyn Lesse)"
type: source
tags: [boris-cherny, katelyn-lesse, lex-fridman, anthropic, claude-code, claude-code-projects, agent-attention, goal-delegation, voice-input, auto-mode, always-on-agents, context-switching, developer-workflow, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=UYMCpV0qRbk
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse) `Ghu6Od2nCuA` (위키 미열람)
date-published: 2026-12-24
ingested: 2026-12-25
created: 2026-12-25
updated: 2026-12-25
---

# Tech Bridge — 앤트로픽 엔지니어의 하루, 수천 개의 에이전트가 대신 일한다

[[tech-bridge|Tech Bridge]]의 **9:28 한국어 해설, 공식 챕터 11.** [[lex-fridman|Lex Fridman]] Podcast #507에서 [[boris-cherny|Boris Cherny]]와 [[katelyn-lesse|Katelyn Lesse]]가 자기 하루를 설명하는 대목이다. 부탁은 넓어졌고, 창 여섯 개를 오가던 일은 [[claude-code-projects|Claude Code 프로젝트]](신규)라는 한 층 위로 올라갔으며, 남은 시간은 사람과 쓴다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 팟캐스트 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. 캡션의 *quad* 는 Claude다. 발췌는 약 4분 20초(46%)이고 08:16~08:25는 두 트랙 모두 캡션이 없다.
>
> ⚠️ **2차 전달이다.** 위키는 원본(`Ghu6Od2nCuA`)과 공식 전사를 열지 않았다. 화자 표시가 없어 내레이션의 소개로 정했다. 집사 로봇 · 접시 돌리기 비유는 해설의 것이다.

## 1. 언제든 수천 개 (00:00~00:24)

- Boris: *"At any moment of the day, I have hundreds, thousands of agents that are out and doing stuff"*(00:06~00:09)

## 2. 목소리와 프로젝트 (00:24~01:22)

- *"So for my coding, probably 90% I do in projects."*(00:37~00:39) *"it's Claude that fans out work to other Claudes. so I don't have to manage my parallel sessions."*(00:49~00:55)
- 나머지는 Slack에서 Claude를 태그한다(내레이션). → [[claude-tag]]
- 둘 다 말로 시킨다. Katelyn은 에어팟을 끼고 걸으며 Claude와 이야기한다(내레이션).

## 3. *테스트 고쳐* 에서 *영원히 건강하게* 로 (01:22~02:14)

- *"the biggest problem in our industry is the exponential."*(01:30~01:34) 모델이 계속 똑똑해져 제품을 만들기 어렵다는 뜻이다.
- *"my prompts used to be fix this test."*(01:43~01:46) → *"now my prompts are things like keep the codebase healthy and keep doing it forever."*(01:47~01:51) → [[goal-level-delegation]]

## 4. 사라진 계획서 (02:14~03:05)

- *"I I don't do planning with quad. I just tell it broadly to do stuff."*(02:26~02:29)
- 예는 이 녹화에 온 길이다. 표를 구해 달라고 하자 Claude가 Slack DM과 캘린더 초대를 찾아 비행기와 호텔을 잡았다: *"It was like one prompt."*(02:57~02:58)

## 5. 먼저 부르는 Claude (03:05~03:52)

- Katelyn: *"It might be Boris's Claude that's trying to get something done and is blocked on me needing to answer something or approve."*(03:17~03:25)
- *"a lot of my interactions these. days are just reacting to the Claudes that are coming to me to get their work done."*(03:27~03:34)

## 6. 잊어버리지 않을까 (03:52~04:20)

- Lex의 질문에 Boris는 계산기와 전화번호를 든다(내레이션): *"그래도 결국은 좋은 쪽이라고 봅니다. 그 시간에 정말 하고 싶은 일을 할 수 있으니까요."*(04:06~04:11) → [[cognitive-offloading]]

## 7. 절반은 사람과 (04:20~05:53)

- Katelyn은 Claude와 이야기하는 시간이 많지 않다고 한다: *"you end up spending more of your time on coordinating, collaborating with other teams."*(04:49~04:53)
- Boris의 하루:

| 시기 | 하루 |
|---|---|
| Claude 이전 | *"coding deeply thinking about some problem probably like 90% of the day."*(05:13~05:18) |
| 코딩을 잘하게 된 뒤 | *"multiplexing a bunch of terminals."*(05:28) |
| 지금 | *"클로드와 이야기하는 시간이 반, 사람과 이야기하는 시간이 반입니다."*(05:47~05:51) |

- 사이를 가른 것으로 해설은 더 긴 자율 작업과 auto mode를 든다.

## 8. 밤을 위해 아껴 두지 않는다 (05:53~06:35)

- 여섯 달 전: *"I try to launch as many quads as I can so they run overnight."*(06:11~06:14) 지금: *"quad is just continuously doing this work."*(06:17~06:19) → [[always-on-agent-architecture]]

## 9. 탭 여섯 개와 TikTok (06:35~08:07)

- *"by the time you start the sixth one, the first one needs your attention and so you go back."*(06:51~06:55)
- ⭐ 만든 사람의 자기 비판: *"I think we Accidentally designed this product experience where it feels like TikTok or something. Your attention is fragmented."*(06:56~07:04) *"it honestly feels bad."*(07:16~07:17)
- 답은 한 층 위다: *"only when it needs your attention will it surface stuff."*(07:44~07:46) *"I'm no longer interacting with the quads under the project."*(07:54~07:58) → [[agent-attention-management]]

## 10. 다섯 명, 프로젝트 10~20개 (08:07~08:44)

- 예전 팀은 한 번에 하나를 좋아했다(내레이션). 지금은 *"10, 20 like projects that are happening at any given time."*(08:30~08:34) ⚠️ 바로 앞이 무캡션이라 문맥의 첫머리는 확인하지 못했다. 화자도 소개되지 않는다.

## 11. 정리 (08:44~09:28)

- *"에이전트가 수천 개로 늘어나도 무엇을 맡길지 정하고 판단하는 건 여전히 사람의 몫입니다."*(09:05~09:11)

## 위키의 읽기

- 9절과 10절은 다른 말을 한다. 프로젝트 층은 **한 사람의 창 바꾸기** 를 줄이지만, 팀은 동시에 도는 프로젝트를 더 늘렸다. 주의가 덜 쪼개지는지는 층 하나를 더한 뒤의 개수에 달려 있다.
- 5절은 새 부담이다. 내 에이전트를 줄여도 **남의 에이전트** 가 승인을 받으러 온다.
- 3절의 *영원히* 에는 완료 조건이 없다. 무엇을 건강이라고 볼지는 캡션에 나오지 않는다.

## ⚠️ 유보

- 도구를 만든 회사 사람들의 자기 사용기다. *90%* · *수천 개* · *반반* 은 말로 한 어림이고 재는 방법이 없다.
- 수천 개를 돌리는 비용은 캡션에 없다. 사내 사용량을 바깥 팀의 기준으로 옮길 수 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[boris-cherny]] · [[katelyn-lesse]] · [[lex-fridman]](진행)
- 조직 · 제품: [[anthropic]] · [[claude-code]] · [[claude-code-projects]](신규) · [[claude-tag]]
- 개념: [[agent-attention-management]] · [[goal-level-delegation]] · [[always-on-agent-architecture]] · [[cognitive-offloading]] · [[agent-topologies]]

## References

- 영상: https://www.youtube.com/watch?v=UYMCpV0qRbk (raw: `01.raw/articles/2026-12-24_앤트로픽 엔지니어의 하루, 수천 개의 에이전트가 대신 일한다.md`)
- 설명란 링크(위키 미열람): 원본 *Lex Fridman Podcast #507* `Ghu6Od2nCuA` · 공식 전사 lexfridman.com/boris-cherny-katelyn-lesse-transcript
- 같은 대담의 다른 해설: [[tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers]] · [[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]] · [[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]] · [[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]] · [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]] · [[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]]
