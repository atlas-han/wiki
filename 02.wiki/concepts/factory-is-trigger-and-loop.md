---
title: "공장은 트리거 하나와 루프 하나 (Factory Is a Trigger and a Loop) — 나쁜 루프는 자동화하지 않는다"
type: concept
category: pattern
tags: [software-factory, automation, triggers, routines, agent-loop, quality-before-throughput, lauren-tan]
aliases: [factory is a trigger and a loop, 공장은 그냥 자동화, A factory is just an automation, 트리거 하나 루프 하나]
related: [software-factory, workshop-before-factory, hard-vs-soft-enforcement, ai-slop]
first-seen: tech-bridge-lauren-tan-dont-build-factory-yet
sources: [tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]
created: 2026-12-22
updated: 2026-12-29
---

# 공장은 트리거 하나와 루프 하나 (Factory Is a Trigger and a Loop)

*소프트웨어 공장* 이라는 말을 걷어내면 남는 것은 **언제 시작할지 정하는 트리거 하나와, 에이전트가 쓰고 확인하고 고치는 루프 하나** 라는 정의. 그러니 공장은 사는 물건이 아니고, 루프가 나쁜 코드를 내고 있다면 트리거를 붙여 자동화하는 것은 나쁜 결과를 더 빨리 쏟아내는 일일 뿐이다. [[lauren-tan|Lauren Tan]]([[grokbot|Grok Bot]])이 [[matt-palmer|Matt Palmer]]와의 대담에서 낸 *hot take* 로, 위키에는 한국어 해설 [[tech-bridge-lauren-tan-dont-build-factory-yet]]로 들어왔다.

> ⚠️ 해설 전달이다. 영어 인용은 ko-orig에 잡힌 대담 원음이고, 발췌의 화자 배정(〔 〕)은 위키의 추정이다.

## 소스에 있는 것

- 〔Lauren Tan〕 *"So I prefer to just call it what for what it is, which is an automation."*(01:34~01:36) *"like we have these things called triggers or routines, right?"*(01:44~01:45)
- 〔Matt Palmer〕 *"So this is a hot take. A factory is just an automation, right?"*(02:02~02:05)
- 트리거와 루프(내레이션): *"알람 시계를 떠올려 보세요. 정한 때가 되면 저절로 울리죠? 이 언제 를 트리거라고 부릅니다."*(02:07~02:11) *"트리거가 울리면 에이전트가 코드를 쓰고 확인하고 문제가 있으면 다시 고칩니다. 이 반복이 루프예요."*(02:11~02:17)
- **나쁜 루프를 자동화하면**: *"Well, all all you've done is you've created a new problem for yourself where you now have to review like a thousand pull requests that are all crap."*(00:05~00:12) — 티셔츠 공장: *"why would you want to automate that?"*(03:46~03:48) *"you think about quality."*(03:56)
- **붙여도 되는 신호**: *"대충 한 번 시켜두고 자리를 떠도 에이전트가 알아서 PR을 머지할 수 있는가? 그게 될 때 비로소 트리거를 붙입니다."*(04:05~04:12)
- **그 전엔 사람이 공장**: *"처음엔 내가 공장입니다."*(09:10) *"손은 많이 가도 이것도 공장이에요."*(09:14~09:17)
- 맺음: 〔Lauren Tan〕 *"if you don't have a good loop, you should fix that, right, before you start automating it."*(11:58~12:02) 〔Matt Palmer〕 *"Factory is a trigger and a loop. You heard it here first."*(12:08~12:09)

## 위키의 읽기

- [[software-factory]]의 여러 입장을 **정의의 크기** 로 다시 줄 세울 수 있다. 공장을 조직 · 플랫폼으로 크게 정의하는 쪽(Factory · Tessl)과, 이 편처럼 *트리거 + 루프* 로 작게 정의하는 쪽. 작게 정의하면 공장 짓기는 쉬워지고, 어려운 것은 전부 루프의 품질로 넘어간다.
- 루프의 품질을 올리는 방법은 같은 편의 뒤집힌 피라미드다 — 고침을 코드 구조 · 린트 · 검증 쪽으로 올린다. → [[hard-vs-soft-enforcement]]
- [[workshop-before-factory]]와 순서가 같다(먼저 손으로, 나중에 자동화). 차이는 이 편이 그 *손으로* 단계마저 공장이라고 부른다는 점이다.

## ⚠️ 유보

- 한 사람의 정의다. *트리거* 와 *루틴* 은 Grok Bot의 기능 이름이기도 해서, 자기 제품의 틀로 공장을 정의한 면이 있다.
- *자리를 떠도 PR을 머지하는가* 라는 신호를 어떻게 재는지는 발췌에 없다.
- 발췌 화자 배정은 위키의 추정이다. 원본 대담(`7_kbBlaCQ9k`) 미열람.

## References

- [[tech-bridge-lauren-tan-dont-build-factory-yet]] · [[lauren-tan]] · [[matt-palmer]] · [[software-factory]] · [[workshop-before-factory]] · [[hard-vs-soft-enforcement]]

## 2026-12-29 — 트리거가 사람에서 봇으로 옮겨 간다 ([[tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]])

한국어 해설(인용은 ko-orig, `원본` 표시는 [[matt-palmer|Matt Palmer]] 영상의 영어 자동 자막). 만든 회사 사람의 시연이다.

- 세 단계를 트리거로 다시 읽으면 사람의 부탁과 정해진 시간, 신고 글, 다른 봇의 호출 순서다. 루프(재현, 수정, 테스트, PR)는 2단계와 3단계가 같다(위키의 읽기).
- 원본도 그렇게 말한다: *"the handoff triggers the exact same workflow on a prod triage bot"*(원본 16:16~16:18)
- 이 페이지의 대담에서 *공장은 트리거와 루프* 라고 맞장구친 사람이 같은 Palmer다. 여기서는 그 정의를 시연한다.
