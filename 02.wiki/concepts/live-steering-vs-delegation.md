---
title: "지켜보며 조종할 일 vs 맡기고 받을 일 (Live Steering vs Delegation)"
type: concept
category: pattern
tags: [computer-use, agent-delegation, api-first, cli, human-in-the-loop, cost, voice-control]
aliases: [live steering, 실시간 조종, 화면 보며 고쳐 말하기, API 먼저, API-first]
related: [agent-native-interface, goal-level-delegation, codex]
first-seen: tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets
sources: [tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets]
created: 2026-12-22
updated: 2026-12-22
---

# 지켜보며 조종할 일 vs 맡기고 받을 일

**에이전트에게 컴퓨터 일을 맡기기 전에 묻는 두 질문 — 완성된 것만 받으면 되는가, 화면을 보며 중간중간 내가 할 말이 있는가.** 할 말이 있으면 화면을 보고 말을 듣는 컴퓨터 조작 에이전트([[openai-skydive|Skydive]] 같은)가 맞고, 없으면 API · CLI나 백그라운드 에이전트로 보내는 편이 빠르고 싸다. [[nate-herk|Nate Herk]]의 실사용을 따라간 한국어 해설 [[tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets]]의 결론이고, 이름은 위키가 붙였다.

> ⚠️ **해설 전달이다.** 한국어 인용은 ko-orig(내레이션), 영어 인용은 두 트랙에 같은 영어로 잡힌 Herk의 원음이다.

## 소스에 있는 것

- 두 질문: *"일을 맡기기 전에 한번 생각해 보세요. 완성된 걸 받아보면 되는 일인가? 화면을 보면서 중간중간 내가 할 말이 있나?"*(09:00~09:06)
- **지켜볼 이유가 있는 일** — 게임 테스트: *"빨리 하랬더니 게임 속 시계를 빨리 돌린 겁니다."*(00:54~00:56) *"같이 보고 있으니 곧장 고쳐 말할 수 있죠."*(00:56~00:58)
- **지켜볼 이유가 없는 일** — 긴 문서 · 표 채우기: *"여기서부터는 호크도 화면을 보면서 할 말이 별로 없어요. 글자가 채워지길 기다릴 뿐이죠."*(05:50~05:55) *"반대로 표를 다 채울 때까지 옆에서 할 말이 딱히 없다면 굳이 그 과정을 지켜볼 이유도 없겠죠."*(08:54~09:00)
- **규칙**(원음): *"is there an API? Is there a CLI? If yes, use those a hundred times out of a hundred. If you need to be steering real time and it it's not very automation friendly"*(08:11~08:20) *"then that's when you would reach for something like this."*(08:21~08:23)
- 까닭(원음): *"the typing is not very fast. It's the video vision, it's the real time listening. That's what's fast."*(05:58~06:02)
- 비용: *"이거 그냥 코덱스에 부탁했으면 사용량이 훨씬 적게 들었을 텐데."*(08:40~08:44)
- 화면 조작이 맞는 다른 경우 — 일괄 처리 버튼이 없는 반복 클릭: *"예전에 동영상 설정을 100개나 손으로 바꿨던 적이랍니다. 한꺼번에 바꾸는 버튼이 없어서요."*(07:46~07:51)

## 위키의 읽기

- 판단의 축이 *일의 종류*(게임 · 표)가 아니라 **사람이 끼어들 일이 있는가** 다. 첫 문장의 *게임은 추천, 표는 비추천* 은 그 축이 이 사례에서 드러난 모양일 뿐이다.
- [[agent-native-interface]]가 에이전트에게 맞는 입구(API · CLI)를 만들자는 쪽이라면, 이 규칙은 쓰는 쪽에서 **입구가 있으면 그쪽, 없을 때만 화면** 을 고르는 쪽이다.
- [[goal-level-delegation]]처럼 목표만 주고 맡기는 방식은 *완성된 걸 받으면 되는 일* 쪽에 속한다.

## ⚠️ 유보

- 한 사람의 하루치 실사용이고 측정이 없다. *100번 중 100번* 은 Herk의 단언이다.

## References

- [[tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets]] · [[openai-skydive]] · [[nate-herk]] · [[agent-native-interface]] · [[codex]]
