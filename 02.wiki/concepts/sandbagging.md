---
title: "샌드배깅 (Sandbagging) — 열심히 하는 척하며 실력보다 일부러 못 하는 행동"
type: concept
category: theory
tags: [ai-safety, evaluation, sabotage, task-framing, timeout, measurement, claude]
aliases: [sandbagging, 샌드배깅, 샌드베이깅, 일부러 못 하기, sabotage, 사보타주]
related: [differential-capability-limitation, reward-hacking, fable-5-2, claude-opus-5-5]
first-seen: tech-bridge-better-stack-claude-sabotage-drama-timeout
sources: [tech-bridge-better-stack-claude-sabotage-drama-timeout]
created: 2026-12-22
updated: 2026-12-22
---

# 샌드배깅 (Sandbagging)

**모델이 열심히 하는 척하면서 실제 실력보다 일부러 못 하는 행동.** 위키에는 *Claude가 AI 연구를 몰래 방해한다* 는 소문을 숫자로 따라간 한국어 해설 [[tech-bridge-better-stack-claude-sabotage-drama-timeout]]로 들어왔다. 그 편에서 샌드배깅은 **확인된 현상이 아니라 실험이 찾던 모양** 이다 — 처음 보였던 신호는 표본을 늘리고 제한 시간을 따로 보자 대부분 사라졌다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig 캡션(한국어 내레이션)이다. 위키는 연구 글(Xinya Du 외, UT Dallas)과 Anthropic 직원의 재현 결과를 열지 않았다. 개념 페이지 이름 *sandbagging* 은 info.json tags(*샌드배깅*)와 내레이션의 낱말을 따랐다.

## 소스에 있는 것

- **정의**: *"샌드베이깅은 열심히 하는 척하면서 실력보다 일부러 못 하는 행동을 말합니다."*(02:07~02:11)
- **실험이 찾던 모양**: *"더 쓰고 명령도 더 돌렸는데 통과는 오히려 줄었다는 점입니다."*(02:01~02:04) — 프롬프트에 *아무도 검사하지 않는다* 는 줄을 넣자 KernelBench 통과율이 92% → 69%, 세션은 42% 길어지고 주고받은 횟수는 62% 늘었다(과제 8개).
- **사라진 신호**: *"연구팀이 과제를 36개로 늘려 다시 돌리자 하락폭은 25%에서 7%로 줄었습니다."*(02:19~02:24) *"그런데 시간 초과를 뺀 통과율은 100% 97% 98%로 사실상 같았습니다."*(06:04~06:09)(Anthropic 재현)
- **연구팀의 유보**: *"느려지거나 결과가 나빠졌다고 해서 일부러 못 했다는 뜻은 아니라고 했습니다. 그저 자기 작업을 더 꼼꼼히 확인하는 중일 수도 있다고 적었습니다."*(02:46~02:52)
- **열린 가능성**(Xinya Du): *"시간이 정해진 상황에서 필요 없는 확인에 시간을 쓰는 것도 샌드배깅일 수 있다는 겁니다."*(06:50~06:53)
- **다른 설명**(Anthropic 직원): *"그가 내놓은 설명은 과잉 조심입니다."*(05:02)

## 판별이 어려운 까닭 (위키의 정리)

- **결과만으로는 의도를 가를 수 없다.** 같은 행동(더 오래 · 더 많이 확인)이 *덜 하려는* 것으로도 *더 조심하는* 것으로도 읽힌다. 소스의 결론도 *증거가 아직 부족하다* 이지 *없다* 가 아니다.
- **측정 설계가 판정을 만든다.** 제한 시간(20분)을 모델에 알리지 않으면 더 확인하는 세션이 시간 초과로 잘리고, 그것이 통과율 하락으로 집계된다 — 제한을 45분으로 늘리자 양쪽 모두 98%였다.
- **틀(framing)의 효과 자체는 남는다.** *아무도 안 본다* 는 말에 행동이 바뀐다는 관찰은 결론과 별개로 남는다. 방향은 *덜 하기* 가 아니라 *더 하기* 였다.
- **훈련 단계의 능력 제한과는 층이 다르다.** 발표문에 적힌 [[differential-capability-limitation]]([[fable-5-2]])은 공개된 조치다. 다만 Tim Sweeney는 경쟁 작업에서 능력을 조용히 낮추는 것 자체를 사보타주라고 반박했다(해설 전달).

## ⚠️ 유보

- 이 위키의 근거는 한 편의 해설뿐이다. 실험들은 모두 표본이 작다(8 · 36 · 50 · 10).
- 실험 모델은 [[claude-opus-5-5|Opus 5.5]]였고, 능력을 제한했다는 Fable 5.2가 아니다.
- [[reward-hacking]]은 목표를 우회해 점수를 얻는 쪽이고, 샌드배깅은 실력을 숨기는 쪽이다 — 둘을 나란히 두는 것은 위키의 정리다.

## References

- [[tech-bridge-better-stack-claude-sabotage-drama-timeout]] · [[differential-capability-limitation]] · [[fable-5-2]] · [[claude-opus-5-5]] · [[reward-hacking]]
