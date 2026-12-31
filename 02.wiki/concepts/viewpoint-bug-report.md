---
title: "시점 붙은 버그 보고 (Viewpoint Bug Report) — 이상한 곳의 화면과 '어디서 어느 쪽을 보며' 한마디"
type: concept
category: technique
tags: [visual-debugging, bug-report, screenshot, reproduction, regression-test, agent-feedback, ai-game-development, codex]
aliases: [viewpoint bug report, 같은 자리에 서서 보게 하기, 화면과 한마디]
related: [agent-visual-qa, agent-verification-skill, agent-drivable-app, verifiable-goals, failure-condition-brief]
first-seen: tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game
sources: [tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game, tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching, tech-bridge-better-stack-three-claudes-f1-overtake-blender]
created: 2026-12-24
updated: 2026-12-31
---

# 시점 붙은 버그 보고 (Viewpoint Bug Report)

**눈으로만 보이는 결함을 에이전트에게 알릴 때, 화면에 *어디서 어느 쪽을 보고 있었는지* 를 붙여 에이전트가 같은 자리에 설 수 있게 하는 방법.** OpenAI의 브라우저 게임 [[afterlight|Afterlight]] 제작기를 다룬 한국어 해설 [[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]]의 마무리 조언이다. ⚠️ 이름은 위키가 붙였다.

> *"직접 걷다가 이상한 곳이 보이면 그 화면에 어디서 어느 쪽을 보며 한 마디만 보태 보세요. 그래야 AI도 같은 자리에 서서 문제를 보고 고친 뒤에 똑같이 걸어보며 확인할 수 있습니다."*(10:03~10:17)

## 두 사례

- **네모나게 사라진 반사.** 화면 속 난방기가 위치의 단서였다. [[openai-astra|Astra]]는 난방기를 찾아 같은 방향에서 바닥을 봤고, 겹친 두 면을 찾아 고친 뒤 세 위치에서 확인했다.
- **복도의 깜빡임.** 한 장의 사진에는 깜빡임이 찍히지 않는다. *"그래도 어느 문인지는 사진에 나옵니다. 들락날락한다는 말은 그 문을 오가 보라는 얘기죠."*(07:49~07:55) Astra는 문턱 앞뒤에 카메라를 놓고 두 장을 비교했다.

화면은 **자리** 를, 말은 **동작** 을 준다. 둘째 사례는 화면만으로는 모자란 경우다.

## 고리

1. 일찍 걸어 들어갈 수 있는 버전을 받는다.
2. 이상한 자리에서 화면과 한마디를 보낸다.
3. 에이전트가 같은 시점을 재현한다.
4. 고친 뒤 같은 시점과 주변 시점에서 확인한다.
5. 비교를 검사로 남긴다. 이 사례에서는 새 방의 비슷한 깜빡임도 그 검사가 찾았다.

순서는 위키가 정리했다.

## 위키에서의 좌표

- [[agent-visual-qa]]는 에이전트가 산출물을 보고 빠진 것을 찾는 일이고, 여기서는 **사람이 찾고 에이전트가 재현** 한다.
- [[agent-drivable-app]]의 손잡이(원하는 순간으로 데려가기)가 있어야 3번이 된다.
- [[agent-verification-skill]]의 *돌려서 확인* 에 시작 위치를 더한 것이다.

## ⚠️ 유보

- 한 프로젝트의 사례이고 모델 회사의 시연이다. 화면만 보냈을 때와 비교한 결과는 없다.
- 카메라를 코드로 옮길 수 있는 3D 장면이라 재현이 쉬웠다. 웹 앱이라면 주소 · 화면 크기 · 로그인 상태가 같은 역할을 할 것이다(위키의 추론).

## References

- [[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]] · [[afterlight]] · [[openai-astra]] · [[codex]]

## 2026-12-25 — 화면 한 장에서 플레이 녹화로 ([[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]])

한국어 해설(내레이션 + 방송 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[thariq-shihipar|Thariq]]: *"record yourself playing the game and point at things and be like, Hey, this is what I like. this is what I don't like"*(07:35~07:41)
- 이 페이지의 둘째 사례(깜빡임)는 화면 한 장으로 모자라 말을 보탰다. 녹화는 **자리와 동작을 함께** 준다. 대신 에이전트가 영상을 읽을 수 있어야 하고, 어느 순간인지는 여전히 사람이 가리킨다. ⚠️ 권한 방법이고, xQc가 실제로 써 본 결과는 영상에 없다.

## 2026-12-31 — 한마디로 충분했던 경우: 차의 방향 ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

- 사람의 한마디는 차의 방향을 고치라는 것이었다. Opus 5는 *"50분 만에 원인을 찾았습니다."*(04:41~04:43) 원인은 시작 14분 뒤에 쓴 코드 한 줄이었다.
- 이 페이지의 사례들과 달리 시점이 필요 없었다. 결함이 모든 차, 모든 순간에 있었기 때문이다. 자리를 붙이는 일은 **한곳에서만 보이는 결함** 에 값이 있다(위키의 읽기).
- 고친 뒤 스스로 다시 검사해, 고치다가 만든 결함(바퀴가 최대 361mm 뜸)도 찾았다(결과 사이트).
