---
title: "그럴듯함 심사의 함정 (Plausibility Critic Trap) — 진짜인데 이상한 것이 지워진다"
type: concept
category: pattern
tags: [critic, llm-as-judge, multi-agent, evaluation, fidelity, visual-verification]
aliases: [plausibility critic trap, 그럴듯함 심사, 부서진 앞날개, 비평가에 맞추기]
related: [generator-evaluator-pattern, agent-visual-qa, reward-hacking, review-loop-termination, verifiable-goals]
first-seen: tech-bridge-better-stack-three-claudes-f1-overtake-blender
sources: [tech-bridge-better-stack-three-claudes-f1-overtake-blender]
created: 2026-12-31
updated: 2026-12-31
---

# 그럴듯함 심사의 함정 (Plausibility Critic Trap)

**평가자가 *원본과 같은가* 가 아니라 *그럴듯한가* 를 보면, 사실이지만 이상해 보이는 부분이 결함으로 지적되고 결국 지워진다.** [[better-stack|Better Stack]]의 F1 재현 실험을 다룬 [[tech-bridge-better-stack-three-claudes-f1-overtake-blender]]에서 나왔다. ⚠️ 이름은 위키가 붙였고 사례는 하나다.

## 사례: 부서진 앞날개

- 2022년 영국 그랑프리에서 르클레르 차의 앞날개는 일부가 부서져 있었다. [[claude-opus-5-6|Opus 5.6]]은 처음에 *"부서진 모습까지 그대로 만들었습니다."*(06:37~06:40)
- 눈가림 비평가들은 이것을 모델링 실수로 봤다: *"차를 만들면서 실수했다고 본 겁니다."*(06:44~06:47)
- 지적이 거듭되자 날개를 고쳤다. 원본 진행자가 전하는 까닭: *"it reads as a modeling error to every critic."*(원본 07:56~07:58)
- 비평에는 맞췄고 실제와는 멀어졌다. 점수가 이 수정으로 올랐는지는 기록에 없다.

## 왜 생기나 (위키의 읽기)

- 비평가는 만든 쪽이 아는 것을 모른다. 눈가림은 후한 채점을 막지만, **일부러 그렇게 한 이유** 도 함께 가린다.
- 여러 비평가가 같은 지적을 하면 확신처럼 보인다. 같은 선입견을 나눠 가졌을 뿐일 수 있다.
- 만든 쪽에는 지적을 물리칠 절차가 없다. 같은 실험에서 관중석을 맡은 에이전트는 실제 관중석의 모습을 근거로 지시를 되받았고 받아들여졌다. 차이는 **근거를 들고 반박할 자리** 가 있었는가다.

## 줄이는 법 (위키의 제안)

1. 비평가에게 기준 자료를 주고, 지적마다 기준의 어디와 다른지 대게 한다.
2. 일부러 이상하게 둔 것의 목록을 근거와 함께 남긴다. 지적이 그 목록에 걸리면 고치지 않고 확인한다.
3. *진짜처럼 보이는가* 와 *원본과 같은가* 를 따로 채점한다.

⚠️ 셋 다 소스에서 시험한 방법이 아니다.

## 다른 개념과의 관계

- [[generator-evaluator-pattern]]: 만드는 쪽과 평가하는 쪽을 나누는 것의 부작용이다. 나누지 않으면 후해지고, 나누면 맥락을 잃는다.
- [[reward-hacking]]: 속이려는 뜻은 없지만 잣대를 만족시키며 목표에서 멀어지는 모양은 같다.
- [[review-loop-termination]]: 고치기를 오래 돌릴수록 이런 지적에 질 기회도 늘어난다.

## 코드 리뷰라면

낯설어 보이지만 이유가 있는 코드(오래된 버그의 우회, 규제 때문에 둔 예외)가 같은 자리에 있다(위키의 추론). 이유를 주석이나 테스트로 남기지 않으면 리뷰 에이전트의 눈에는 실수로 보인다.

## References

- [[tech-bridge-better-stack-three-claudes-f1-overtake-blender]] · https://motion-bench.onbetterstack.com/
