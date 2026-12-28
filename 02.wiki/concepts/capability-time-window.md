---
title: "능력의 시간 창 (Capability Time Window) — 지금 되는 것 · 곧 될 것 · 나중에 될 것 가운데 '곧 될 것'을 겨냥해 짓고, 예전 가정을 의심해 기반부터 다시 짓는다"
type: concept
category: pattern
tags: [product-strategy, model-capability, obsolescence, prior-assumptions, rebuild, harness, antigravity, google-deepmind]
aliases: [capability time window, right time window, 지금 / 곧 / 나중, 곧 될 것, 더하지 말고 다시 지어라, challenge your prior assumptions]
related: [harness-pruning, sutton-bitter-lesson, agent-swarm, jagged-capability-frontier, taste-vs-judgment]
first-seen: tech-bridge-ishaan-dey-judgement-is-the-last-job
sources: [tech-bridge-ishaan-dey-judgement-is-the-last-job, tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app, tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]
created: 2026-12-22
updated: 2026-12-28
---

# 능력의 시간 창 (Capability Time Window)

**모델 능력의 시간축을 *지금 되는 것 · 곧 될 것 · 나중에 될 것* 셋으로 나누고, 제품은 가운데(곧 될 것)를 겨냥해 지으며, 모델이 똑똑해질 때마다 예전에 내린 설계 결정을 의심해 기반부터 다시 지으라는 주장.** [[google-deepmind|Google DeepMind]]의 [[ishaan-dey|Ishaan Dey]]가 [[antigravity|Google Antigravity]]를 만들며 얻은 교훈으로 [[ai-engineer|AI Engineer]] Code Summit 발표 *Judgement Is the Last Job* 에서 말했다. 위키에는 한국어 해설 [[tech-bridge-ishaan-dey-judgement-is-the-last-job]](2026-12-09 업로드)로 들어왔다. 페이지 이름은 위키가 붙였다 — 원음의 말은 *the right time window* 다.

> **원음이 캡션에 있다.** 아래 영어 인용은 발표 원음 발췌(ko-orig · en-orig 일치)이고 한국어 인용은 내레이션(ko-orig)이다. 위키는 원본 발표(`JNcLmpm7Gds`)를 열지 않았다.

## 원음

- *"The decision we made in the past can easily become obsolete as intelligence grows, and you need to challenge your prior assumptions."*(03:16~03:23)
- *"If we separate the timeline of what we can achieve into three clear parts:"*(03:25~03:26) *"if you build too far in the past, it'll be obsolete; if you build too far for the future, it could be visionary but impractical."*(03:29~03:35)
- *"It's important for us to ideate quickly and work towards building in the right time window"*(03:36~03:41) ⚠️ 문장 끝(*to create the most out.*)이 잘려 있다.
- 앞머리: *"because being ambitious does not always mean adding more."*(02:34~02:37)

## 내레이션의 정리와 사례

- *"지금 되는 것, 곧 될 것, 나중에 될 것. 그가 노리는 가는 가운데 곧 될 것입니다."*(03:44~03:48)[=노리는 건] *"예전 가정을 의심하고 기반부터 다시 지워라."*(03:50~03:55)[=다시 지어라]
- 두 질문(교훈 1): *"지금 되는 건 뭘까? 거의 될 것 같은 건 뭘까?"*(02:02~02:04)
- **사례 — 대기열을 걷어냈다.** *"1년 전 AI 도구는 차례대로 주고받는 방식이었습니다."*(02:38~02:40) *"그래서 지시를 줄 세워두는 대기열이 있었습니다."*(02:45~02:48) *"모델이 한꺼번에 다 알아듣지 못하니 조금씩 떠먹여 주는 게 맞았습니다."*(02:48~02:52) → *"그래서 줄 세우기를 걷어내고 사용자가 원하는 걸 바로 건넵니다."*(03:06~03:08) *"지금 할지 일꾼 에이전트들에게 나눠 맡길지는 에이전트가 정합니다."*(03:10~03:12)
- **사례 — 스웜의 제약을 풀었다.** *"다만 그때는 모델이 아직 부족해서 할 일을 꽤 촘촘히 정해줘야 했습니다."*(02:12~02:16) *"모델이 똑똑해진 만큼 제약을 풀었고 구글 사람들은 더 큰 일을 맡깁니다."*(02:24~02:28) → [[agent-swarm]]

## 위키의 읽기

- 이 위키의 [[harness-pruning]]은 모델이 좋아지면 하네스의 장치를 걷어내라는 쪽이다. 이 페이지는 그 앞단 — **무엇을 언제 지을지** — 를 시간축으로 말한다. 너무 과거를 겨냥하면 곧 걷어낼 것을 짓고, 너무 미래를 겨냥하면 아직 안 되는 것을 짓는다.
- [[sutton-bitter-lesson|Bitter Lesson]]이 *일반적 방법이 결국 이긴다* 는 연구 쪽 관찰이라면, 이것은 그 관찰을 받아들인 제품 팀의 작업 규칙이다 ⚠️ 위키의 연결 — 화자는 Sutton을 말하지 않는다.
- *곧 될 것* 을 어떻게 아는지(어떤 신호로 판정하는지)는 소스에 없다. 화자의 팀은 DeepMind가 최신 모델을 만들면 그 모델로 제품을 만드는 위치라(*딥마인드가 최신 모델을 만들면 안티그래비티는 그 모델로 제품을 만듭니다*) 이 판정이 다른 팀보다 쉬울 수 있다.

## ⚠️ 유보

- 한 팀의 교훈이고 해설을 거쳤다. *곧 될 것* 의 판정 기준 · 실패 사례는 캡션에 없다.

## References

- [[tech-bridge-ishaan-dey-judgement-is-the-last-job]] · [[ishaan-dey]] · [[antigravity]] · [[harness-pruning]] · [[agent-swarm]]

## 2026-12-16 — 반대쪽 경험담: 다음 세대 모델을 겨냥하다 과투자했다 (Fabian Hedin · [[tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app]])

한국어 해설(내레이션 + 인터뷰 영어 원음 발췌 열 곳, 무캡션 없음 — 영어 인용은 en-orig의 원음 자리, ko-orig도 같은 영어를 잡았다).

- *"we wanted to build for for the future where we wanted to um um kind of build A system that, uh, would be able to leverage the next generation of models on."*(08:16~08:25) *"And we ended up. Kind of over investing into this system."*(08:26~08:28)
- 지금의 조언: *"I've kind of gone around given the advice of like, hey, build for what works today because there's so much value in being able to kind of capture the intelligence of these models"*(08:32~08:41) ⚠️ 발췌는 *applying them to some* 에서 끊긴다.
- 내레이션: *"정작 눈앞에 있던 일은 코드 한 줄 못 쓰는 사람도 자기 아이디어를 화면에 띄워 보게 하는 거였습니다."*(08:48~08:54)
- 이 페이지의 *곧 될 것을 겨냥해 짓는다* 와 긴장한다. ⚠️ 겨냥하는 기간이 다를 수 있고(이 편은 Lovable *초기* 의 경험), 두 주장을 하나로 정리하지 않았다.

## 2026-12-28 — 사용자 쪽의 시간 창: 안 되면 한두 달 뒤에 다시 ([[tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[boris-cherny|Boris Cherny]]의 X 글이고 위키는 열지 않았다.

- 이 페이지는 제품을 만드는 사람의 시간 창을 다룬다. 여기서는 **쓰는 사람** 이 처음 배운 방식에 머무는 것이 문제다. 모델은 몇 달마다 달라진다.
- 크기를 바꾼다: *"버그 하나 대신 사용자 의견을 지켜보면서 버그마다 고치고 확인하게 하고요."*(08:14~08:19)
- 실패의 유효 기간도 짧다: *"한두 달 뒤에 다시 시켜 보라고 합니다."*(08:28~08:30) 못 한 일의 목록을 버리지 말고 다시 시험할 거리로 두라는 말로 읽힌다(위키의 읽기).
