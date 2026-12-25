---
title: "에이전트 토폴로지 (Agent Topologies) — 여럿을 붙이면 대개 빨라질 뿐, 언제 똑똑해지는가"
type: concept
category: pattern
tags: [multi-agent, agent-topologies, parallelism, latency, context-window, token-economics, orchestration, claude-code, anthropic]
aliases: [agent topologies, agent topology, 에이전트 배치도, 멀티 에이전트는 속도다, 에이전트 몇 개]
related: [agent-swarm, dynamic-workflows, token-roles, subagent-folding, fork-subagent, context-engineering, sutton-bitter-lesson]
first-seen: tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter
sources: [tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter, tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]
created: 2026-12-23
updated: 2026-12-25
---

# 에이전트 토폴로지 (Agent Topologies)

**토큰이 생산적으로 쓰이도록 에이전트를 어떻게 배치할지 정하는 일.** [[boris-cherny|Boris Cherny]]가 Lex Fridman Podcast #507에서 Anthropic이 이 영역을 부르는 이름으로 말했고, 한국어 해설 [[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]]로 들어왔다. 함께 나온 주장이 이 페이지의 중심이다 — 에이전트를 늘려 얻는 것은 대부분 **속도** 이고 지능 이득은 작다.

> ⚠️ **해설 전달이다.** 영어 인용은 팟캐스트 원음 발췌, 한국어 인용은 내레이션이다(모두 ko-orig). 위키는 원본(`Ghu6Od2nCuA`)과 전사를 열지 않았다.

> *"How do you lay out the agents such that tokens are used productively?"*(02:24~02:26)

## 몇 개를 붙일까

| 문제 | 여럿을 붙이면 | 소스의 예 |
|---|---|---|
| 작고 나눌 수 없음 | 나아지지 않는다 | 코드 한 줄 쓰기 |
| 나눌 수 있음 | **빨라진다**, 품질은 같을 수 있다 | COBOL → Java 이전 |
| 컨텍스트 하나에 안 들어감 | **똑똑해질 수 있다** | 질병 치료(의학 · 유전체 전문 에이전트) |
| 그 밖 | 복잡해지고 더 나빠질 수 있다 | — |

표는 위키가 정리했다. 근거가 되는 말:

- *"the difference might not even be in the quality of the result. It might just be in the speed."*(01:02~01:05)
- *"you could never fit all of the context that you would need to end to end solve that problem in one context window up front."*(05:35~05:42)
- *"you're adding complication that you don't really need"*(06:01~06:04)

## 지능 이득은 어디서 오나

1. **더 많은 토큰**: *"typically the thing it comes from is just throwing more tokens at the problem."*(02:13~02:16) 그래서 하나에게 더 시켜도 비슷하다 — *"you say like keep going, keep going, try harder. It'll be roughly the same result."*(03:29~03:32)
2. **분리된 컨텍스트 창**: *"they can think about the problem more independently without being influenced by other agents"*(03:11~03:15)

크기는 *"There's some intelligence effects, but it's actually quite slight."*(03:20~03:24)

## 누가 배치하나

사람이 역할을 미리 적어 두던 방식(프런트엔드 엔지니어 · 디자이너 · PM 에이전트)에서 Claude가 그때그때 꾸리는 쪽으로 옮겨 갔다: *"You just want to have Claude set up the agents it needs in the moment."*(08:03~08:06) → [[dynamic-workflows]] · [[sutton-bitter-lesson]]

## 위키에서의 좌표

- [[token-roles]]는 같은 토큰 예산 안에서 **역할** 을 나누고, 이 페이지는 **개수와 배치** 를 다룬다.
- [[subagent-folding]]의 *결과가 나아질 때만 복잡도를 더하라* 와 같은 방향이다.
- [[agent-swarm]]의 수학 사례(한 문제에 에이전트 1만 개)는 많은 에이전트로 어려운 문제를 푼 경우다. ⚠️ 이 편의 *quite slight* 와 긴장이 있지만, 이득이 토큰 양에서 왔는지 병렬 배치에서 왔는지 갈라 볼 근거가 두 소스에 없다. 미해소.

## ⚠️ 유보

- *from what we've seen* 이상의 평가 근거는 캡션에 없다. *probably most problems* 라는 한정이 붙어 있다.
- 어떤 배치(나란히 · 중첩 · 그물)가 어떤 문제에 맞는지는 소스가 *문제마다 다르다* 고만 한다.

## References

- [[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]] · [[boris-cherny]] · [[katelyn-lesse]] · [[claude-code]]

## 2026-12-25 — 프로젝트: 한 층 위의 Claude 하나 ([[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[claude-code-projects|Claude Code 프로젝트]](신규)의 모양: *"quad will start other quads that will do this work. The other quads will talk to each other. They'll talk to the project"*(07:35~07:42)
- 같은 대담에서 여럿의 이득을 대부분 속도라고 한 [[boris-cherny|Boris Cherny]]가 여기서 얻는 것은 셋째 이득, **사람이 창을 덜 바꾸는 것** 이다(위키의 읽기).
