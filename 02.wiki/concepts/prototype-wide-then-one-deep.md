---
title: "여럿을 작게, 하나를 끝까지, 그다음 넓히기 (Prototype Wide, Then One Deep)"
type: concept
category: pattern
tags: [prototyping, ai-game-development, vertical-slice, parallel-agents, taste, scaling, product-development]
aliases: [prototype wide then one deep, 고르기 전에 여러 개 만들기, 나무 오리 하나 먼저]
related: [agent-swarm, shaping-the-build, disposable-vs-durable-software, taste-vs-judgment, agent-visual-qa, failure-condition-brief]
first-seen: tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town
sources: [tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town, tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]
created: 2026-12-25
updated: 2026-12-25
---

# 여럿을 작게, 하나를 끝까지, 그다음 넓히기

**고르기 전에 작은 버전을 여러 개 만들어 직접 써 보고, 고른 것 안에서는 대표 하나를 완성해 방법을 찾은 뒤 나머지로 넓히는 순서.** [[openai|OpenAI]]의 게임 두 편을 다룬 해설 [[tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town]]이 *오늘부터 따라 할 수 있는 순서* 로 정리했다. ⚠️ 이름은 위키가 붙였다.

> *"고르기 전에 작게 여러 개 만들어 보고 하나를 끝까지 완성해 본 다음"*(07:59~08:03)

## 세 걸음

| 걸음 | [[bite-size-town|Bite Size Town]]에서 | 답하는 질문 |
|---|---|---|
| 여럿을 작게 | 게임 잼 한 주, 수십 개 | 재미있는가 |
| 하나를 끝까지 | 속까지 부서지는 나무 오리 | 어떻게 만드는가 |
| 넓히기 | 물건 약 600개 | 같은 방법이 다른 물건에도 통하는가 |

첫 걸음은 만드는 값이 내려가서 가능해졌다. 원음은 아이디어를 버리고 *"have to lock into one"*(01:20~01:21) 하지 않아도 된다고 말한다. 둘째 걸음은 값이 내려가도 남는다. 방법이 없는 채로 600개를 만들면 같은 잘못이 600번 되풀이된다(위키의 추론).

## 만든 것이 말을 대신한다

*"it wasn't until we had that concept art or that early prototype where the rest of the room started saying, okay, I understand it."*(01:48~01:54) 시제품은 고르는 도구이면서 설득하는 도구다.

## 두 번째 소스 — 같은 날의 xQc 편

[[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]]에서도 조언자들은 무엇을 만들지 모르면 몇 가지를 만들게 해 고르라고 했다. 서브에이전트를 쓸 자리도 여기다: *"Prototyping you can you can swarm because yeah they can it's it's parallelizable."*(08:17~08:21) 다만 *"if you swarm everything that can actually slow you down."*(08:23~08:25) → [[agent-swarm]]

## 위키에서의 좌표

- [[disposable-vs-durable-software]]: 첫 걸음의 수십 개는 버릴 것으로 만든다.
- [[shaping-the-build]]: 단계마다 묻는 질문이 다르다는 점이 같다.
- [[taste-vs-judgment]]: 고르는 일은 써 본 사람이 한다. *"이거 진짜 재미있나?"*(08:10~08:12)

## ⚠️ 유보

- 모델 회사의 시연에서 뽑은 순서다. 이 순서를 따르지 않은 팀과 비교한 결과는 없다.
- 600개가 모두 오리만큼 완성됐는지는 알 수 없다. 해설도 깨무는 재미가 물건마다 달랐다고 한다.
- 게임은 써 보면 바로 판단이 선다. 재미처럼 빨리 드러나는 기준이 없는 제품에서는 첫 걸음이 덜 가려낸다(위키의 추론).

## References

- [[tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town]] · [[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]] · [[bite-size-town]] · [[critterz]]
