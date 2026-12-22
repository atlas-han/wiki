---
title: "미쳐 보이는 프롬프트 (Delusional Prompts) — 말도 안 되는 일을 시키되, 되돌릴 수 있고 잴 수 있게"
type: concept
category: pattern
tags: [prompting, ambition, verification, measurement, reversibility, exploratory-pr, slop-as-evidence, theo, lauren-tan]
aliases: [Your prompts should feel delusional, 프롬프트는 조금 미쳐 보여야 한다, delusional prompting, 미친 프롬프트]
related: [verifiable-goals, action-reversibility, ai-slop, production-trace-eval-flywheel, agent-verification-skill, ambitious-software, restate-in-own-words]
first-seen: tech-bridge-theo-prompts-should-feel-delusional
sources: [tech-bridge-theo-prompts-should-feel-delusional]
created: 2026-12-22
updated: 2026-12-22
---

# 미쳐 보이는 프롬프트 (Delusional Prompts)

사람 팀이라면 몇 달 걸리고 동료에게 말하면 농담으로 들릴 일을 **에이전트에게 진지하게 시키는** 프롬프트 습관. 이름은 [[lauren-tan|Lauren Tan]]의 트윗(*프롬프트는 조금 미쳐 보여야 한다*)에서 왔고, [[theo|Theo]]가 영상 *Your prompts should feel delusional* 에서 자기 실제 작업으로 풀었다. 위키에는 한국어 해설 [[tech-bridge-theo-prompts-should-feel-delusional]]로 들어왔다.

> **인용 출처.** 한국어는 ko-orig 내레이션, 영어는 ko-orig에 잡힌 Theo의 원음이다(이 편은 원음이 캡션에 있다). 위키는 원본 영상(`DkNUoPbqdQ4`) · PR 원문 · 트윗을 열지 않았다.

## 소스에 있는 것

- 주장(원음): *"I want to encourage you guys to try and make your agents do things that shouldn't be possible."*(00:04~00:08)
- 예시 넷(트윗): *"이 앱을 100배 빠르게."*(00:34~00:36) *"코드 절반을 지우되 아무것도 깨뜨리지 말 것. 지금까지 고친 버그를 전부 테스트로 만들 것. 코드의 숨은 규칙을 모두 찾아 증명하거나 반례를 찾을 것."*(00:37~00:46)
- 해설의 답: *"답부터 말하면 됩니다."*(00:21~00:23) *"조건만 갖추면요."*(00:24)

## 조건 셋 (해설의 정리)

*"첫째, 되돌릴 수 있는 곳부터 크게 시킵니다. 둘째, AI가 스스로 돌려보고 잴 수 있는 잣대를 줍니다. 셋째, 거대한 결과물은 버리지 말고 작게 다시 뽑는 증거로 씁니다."*(07:37~07:50)

1. **되돌릴 수 있는 곳부터** — 첫 사례가 테스트 정리였던 까닭: *"none of these things will affect users."*(01:46~01:48) *"And if you do something like this and it causes problems, you can revert, learn."*(01:55~01:57) 결과는 *"26,000개 가운데 만 천 개."*(01:32) → [[action-reversibility]]
2. **스스로 잴 잣대** — *"it's really important that you have your project set up so that your agents have everything they need to verify the work."*(02:09~02:13) *"And I often start these types of delusional explorations with finding a way to measure the thing, because the agent will gladly work indefinitely on crazy things as long as there's some end goal that it can validate against."*(04:51~05:02) 잣대가 틀리면 멈춘다 — Fable은 30%에서 *불가능* 을 말했는데 그 까닭을 *"나는 앱을 처음 켤 때만 잰다."*(04:35~04:38) 고 답했다. → [[verifiable-goals]]
3. **거대한 결과물은 증거로** — Gemini 계열 모델이 12시간 만에 낸 36,000줄 PR은 머지하지 않았다: *"Because the PR was exploratory. It was to see what could be done. And now I have a reference point that I can throw other agents at."*(05:11~05:19) 그것을 Fable에게 주자 *"한 시간 뒤 페이블이 내놓은 PR은 300줄 남짓."*(05:36~05:38) *"It's only useless if you don't have the right systems to get value out of it."*(06:18~06:21) → [[ai-slop]]

## 왜 AI는 스스로 과감하지 않나

- *"the data they're trained on is from a world before most of this was possible."*(06:36~06:39) *"Now that agents can maintain them overnight, things are quite different."*(06:44~06:47)
- 그래서 프롬프트에 넣는 말: *"그래서 타우는 프롬프트에 일부러 이런 말을 넣습니다. 더 과감하게. 우리만의 걸 만들 수 있다. 바다를 끓이는 걸 두려워하지 마라."*(06:48~06:54)[=Theo]

## 미쳤지만 멀쩡한 — 브레이크

AI가 Theo의 프롬프트 기록을 읽고 매긴 점수는 *"결과는 10점 만점에 7.5. 자정이 넘으면 9.2까지 올라갔습니다."*(01:08~01:13) 10점이 아닌 이유로 Theo가 읽는 진단서(추정): *"Right before pitching something unhinged, I almost always ask, how insane is this? Am I crazy for thinking this?"*(07:11~07:16) *"And when the agent shows you real trade-offs, I actually back off and cut scope."*(07:21~07:25) — 크게 던지되 에이전트가 보여 주는 맞바꿈에 물러선다.

## 위키의 읽기

- 이 패턴의 핵심은 *미친* 쪽이 아니라 **조건 셋** 이다. 셋 다 실패의 비용을 낮추는 장치라, 큰 지시의 위험을 프롬프트 문구가 아니라 환경(되돌림 · 측정 · 머지 여부)이 떠안는다.
- 셋째 조건은 [[ai-slop]]을 막을 대상이 아니라 **탐색 비용** 으로 다룬다 — 가능하다는 증명을 싸게 얻고, 머지할 것은 다른 에이전트가 작게 다시 뽑는다.
- 크게 시킬수록 의도가 어긋났을 때의 손실도 크다. 같은 Lauren Tan이 다른 대담에서 꼽은 [[restate-in-own-words]](맡기기 전에 되읽게 하기)와 짝으로 놓을 만하다(위키의 읽기).
- [[ambitious-software]]가 *무엇을 만들 것인가* 의 야심이라면, 이것은 *에이전트에게 무엇을 시킬 것인가* 의 야심이다.

## ⚠️ 유보

- 한 개발자의 사례 넷이다. 실패한 미친 프롬프트가 얼마나 되는지는 캡션에 없다(*enough of your absurd prompts actually shipped* 라는 말이 있을 뿐).
- 모델 비교(Opus 8% · Fable 30% · Neo 86%)의 버전 · 조건은 캡션에 없다.

## References

- [[tech-bridge-theo-prompts-should-feel-delusional]] · [[theo]] · [[lauren-tan]] · [[verifiable-goals]] · [[action-reversibility]] · [[ai-slop]]
