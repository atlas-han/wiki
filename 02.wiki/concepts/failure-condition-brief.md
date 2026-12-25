---
title: "실패 조건까지 적는 주문 (Failure-Condition Brief) — 조작이 아니라 언제 넘어지는가"
type: concept
category: technique
tags: [prompting, ai-game-development, requirements, feedback, vibe-coding, game-design, codex]
aliases: [failure-condition brief, 넘어지는 조건 적기, 왜 다른지 설명하기]
related: [adjective-verb-steering, goal-level-delegation, viewpoint-bug-report, verifiable-goals, prototype-wide-then-one-deep, non-engineer-software-majority]
first-seen: tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching
sources: [tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]
created: 2026-12-25
updated: 2026-12-25
---

# 실패 조건까지 적는 주문 (Failure-Condition Brief)

**잘 돌아가지만 원하던 느낌이 아닌 결과를 고칠 때, 기능 목록을 늘리는 대신 *왜 다른가* 와 *언제 실패해야 하는가* 를 적는 방법.** [[xqc|xQc]](신규)가 [[codex|Codex]]로 레이싱 게임을 만든 과정의 해설 [[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]]에서 가져왔다. ⚠️ 이름은 위키가 붙였다.

> *"explain to it why what it built does not match what you want."*(04:52~04:57)(화자 미특정)

## 두 주문

| | 첫 주문 | 둘째 주문 |
|---|---|---|
| 적은 것 | 조작: *"when I accelerate, I do a wheelie, right?"*(02:56~02:59) | 긴장: *"the player has to wheelie not too much, not to flip, but has to have enough speed to go up the hill."*(05:33~05:38) |
| 지형 | 없음 | *"the hills are abrupt. They're very frequent."*(05:27~05:29) |
| 실패 | 없음 | 지붕이 땅에 닿으면 처음부터 · 빠듯한 연료 |
| 결과 | 넓고 평평한 길을 매끄럽게 달리는 차 | 언덕이 이어지고 뒤집히면 판정이 뜨는 게임 |

첫 주문도 참고 게임의 이름은 댔다. 이름만으로는 그 게임의 **어느 점** 이 중요한지 전해지지 않았다.

## 왜 실패 조건인가

실패 조건은 서로 당기는 두 힘을 드러낸다. 느리면 못 오르고, 밟으면 뒤집힌다. 느낌을 형용사로 말하는 대신 **규칙** 으로 바꾸므로 에이전트가 구현하고 시험할 수 있다(위키의 읽기).

## 그래도 남는 것

- 뒤집힘 판정은 확인됐지만 차의 손맛은 말로 다 옮기지 못했다. 자동 시험 통과에 대해 해설은 *"이 말만 듣고 운전하는 맛까지 좋아졌다고 할 수 있을까요?"*(07:04~07:07) 라고 묻는다.
- 그 자리는 게임 안의 조절판과 플레이 녹화가 맡는다. → [[viewpoint-bug-report]]

## 위키에서의 좌표

- [[adjective-verb-steering]]은 느낌을 **어휘** 로, 이 방법은 **조건** 으로 옮긴다.
- [[verifiable-goals]]의 완료 조건을 뒤집은 모양이다. 무엇이 되면 끝인가 대신 무엇이 되면 지는가를 적는다.
- [[goal-level-delegation]]과는 방향이 다르다. 그쪽은 목표만 넓게 주고, 여기서는 취향이 걸린 부분을 자세히 적는다. 정답이 바깥에 없고 말하는 사람 머릿속에 있을 때는 넓은 한마디로 모자란다(위키의 읽기).

## ⚠️ 유보

- 게임 하나, 주문 두 번의 사례다. 두 주문은 길이도 달라서 실패 조건만의 효과를 떼어 낼 수 없다.
- 마지막 수정의 결과는 영상에 나오지 않는다.

## References

- [[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]] · [[xqc]] · [[lauren-tan]] · [[thariq-shihipar]] · [[codex]]
