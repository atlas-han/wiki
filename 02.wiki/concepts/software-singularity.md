---
title: "소프트웨어 특이점 (Software Singularity) — 계획보다 만들기가 빠른 시점"
type: concept
category: theory
tags: [software-singularity, roadmap, planning, friction, transaction-cost, future-of-software, problem-definition, anthropic]
aliases: [software singularity, 소프트웨어 특이점, faster to build than to plan, 마찰, 로드맵 폐기]
related: [non-engineer-software-majority, verification-bottleneck, outcome-engineering, goal-level-delegation, features-vs-futures]
first-seen: tech-bridge-boris-cherny-software-singularity-what-is-left
sources: [tech-bridge-boris-cherny-software-singularity-what-is-left]
links:
  - https://borischerny.com/ai/2026/12/21/software-singularity.html
created: 2026-12-27
updated: 2026-12-27
---

# 소프트웨어 특이점

**소프트웨어를 만드는 속도가 다음에 무엇을 만들지 정하는 속도를 앞지르는 시점.** [[boris-cherny|Boris Cherny]]가 2026-12-21 글에서 붙인 이름이고, 한국어 해설 [[tech-bridge-boris-cherny-software-singularity-what-is-left]]로 들어왔다.

> *"the point at which software becomes faster to build than to plan."* (원문)

> **근거.** 시각이 붙은 인용은 해설의 내레이션, *원문* 은 2026-12-27에 연 블로그 글이다. ⚠️ 수치는 모두 [[anthropic|Anthropic]] 직원의 자기 보고다.

## 관찰

Claude Code 팀은 6개월 로드맵을 세웠다. 첫 번째는 4~6개월, 다음은 2~3개월, 그다음은 한 달에 끝났다. *"결국 이 팀은 장기 개발 계획을 짜는 일을 접었습니다."*(00:51~00:53) 지금은 목표와 접근 방식만 함께 정하고 방법은 개인과 작은 팀에 맡긴다.

## 설명: 마찰

사람이 원하는 것과 기계가 그것을 하는 것 사이의 수고를 *마찰* 이라 부른다(원문은 경제학의 거래 비용에 빗댄다). 원문은 기계어, 고급 언어, 프롬프트의 세 시대로 나누고 두 번의 전환에서 마찰이 각각 약 10분의 1로 줄었다고 본다(*an order of magnitude*). 언어별 코드의 양은 불완전한 대리 지표라고 밝힌다.

## 남는 일

- 원문: 대부분의 일은 코딩이 아니라 무엇을 만들지 또렷이 말하는 것이다. 제품 문제, 큰 설계, 가정을 확인하는 절차가 그것이다. → [[outcome-engineering]]
- 해설: *"누가 어떤 어려움을 겪는지 알아내고 그게 해결됐는지 확인할 방법까지 정하는 능력입니다."*(08:47~08:51)

## 어디까지인가

- 여러 팀의 조율이 필요하거나 많은 사용자에게 영향을 주는 변경은 여전히 오래 걸린다. 원문은 느려지는 까닭을 대개 엔지니어링 밖의 조율과 절차에서 찾는다.
- 일반적인 특이점과 다르다. *"AI가 인간보다 똑똑해져야만 오는 순간은 아니라는 얘깁니다."*(08:25~08:27) 원문은 Good · Vinge · Kurzweil · Hanson의 개념보다 좁다고 적는다. [[tech-bridge-elon-musk-tim-pool-already-in-singularity|Elon Musk의 *이미 특이점*]]과는 낱말만 같다(위키의 구분).

## 위키에서의 좌표

- [[verification-bottleneck]]은 만들기 **뒤** 가 막힌다고 하고, 이 개념은 만들기 **앞** 이 막힌다고 한다. 둘은 함께 성립할 수 있다.
- [[features-vs-futures]]는 빨리 만들수록 미래의 선택지를 태운다고 경고한다. 계획을 접은 팀이 그 비용을 어떻게 치르는지는 글에 없다.
- [[non-engineer-software-majority]]는 같은 마찰의 감소를 누가 만드는가 쪽에서 본 예측이다.

## ⚠️ 유보

- 사례는 AI 도구를 만드는 한 팀이다. 10~100배라는 생산성은 본인의 추산이다.
- 계획이 짧아진 것이 만드는 속도 때문인지, 모델 능력을 예측하기 어려워서인지는 갈라 보지 않는다. 해설은 둘을 함께 든다.

## References

- [[tech-bridge-boris-cherny-software-singularity-what-is-left]] · [[boris-cherny]] · [[claude-code]]
- 원문(2026-12-27 열람): *We are entering the software singularity* — https://borischerny.com/ai/2026/12/21/software-singularity.html
