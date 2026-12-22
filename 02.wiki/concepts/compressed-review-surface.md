---
title: 압축된 리뷰 표면 (Compressed Review Surface)
type: concept
category: pattern
tags: [code-review, verification, diagrams, declarative-code, architecture, human-in-the-loop, ai-slop]
aliases: [compressed review surface, reviewable surface, 리뷰 표면, 검토 접점]
related: [verification-bottleneck, deep-modules, agent-state-machine, risk-proportional-human-review, cognitive-debt, read-fluency-for-agent-output, architecture-as-remaining-art, ai-slop, hard-vs-soft-enforcement, workshop-before-factory, watermelon-slicing-review]
first-seen: tech-bridge-g2i-generation-cheap-evaluation-expensive
sources: [tech-bridge-g2i-generation-cheap-evaluation-expensive, tech-bridge-armin-ronacher-workshop-before-software-factory, tech-bridge-yk-sugi-google-ai-code-review-watermelon]
created: 2026-10-16
updated: 2026-12-22
---

# 압축된 리뷰 표면 (Compressed Review Surface)

**에이전트가 구현 세부를 수천 줄씩 만들어 내는 상황에서, 사람이 검토하는 면을 구현이 아니라 구조(서비스 경계·데이터 흐름·상태 전이·실패 모드)로 압축하자는 원칙이다.** 다이어그램과 선언적 코드로 주 흐름을 리뷰 면에 남기고 구현은 "잎"으로 밀어낸다. [[gabriel-martinez|Gabriel Martinez]]([[g2i|G2i]])가 [[tech-bridge-g2i-generation-cheap-evaluation-expensive]]에서 제시했다.

> *"When a agents can generate thousands of lines of implementation detail, humans need a compressed review surface, service boundaries, data flows, state transitions, and failure modes."* (12:31~12:42)

> *"We can leave the main process or workflow as the reviewable surface with implementation details pushed to the leaves. That is why I vouch for declarative code and architecture patterns that create layers humans can actually reason about."* (12:47~12:57)

## 전제: 모든 줄을 읽는 것이 아니라 논리를 이해한다

- *"I'm not saying every line of code needs to be personally read, blessed, and understood in isolation. That has never really been the standard."*(03:06~03:13)
- *"But the logic has to be understood. The main flows, the boundaries, the data model, and product behaviors have to be understood."*(03:19~03:25)
- 다이어그램은 *"not as decorative documentation after the fact, but as a way of making systems legible"*(12:23~12:30)이다.

## 같은 처방 묶음

화자는 리뷰 표면을 관례와 한 묶음으로 둔다. *"conventions, standards, documented flows, small reviewable surfaces, and clear ownership boundaries and definitions of done. The more obvious the path, the less room there is for slop to hide."*(13:46~13:58) 관례는 리뷰어가 의도를 역설계하는 비용을 줄인다(*"reverse-engineer not just the code, but the intent behind it"* 13:35~13:41).

## 위키의 다른 페이지와

- [[verification-bottleneck]]의 답 가운데 **리뷰할 면 자체를 줄이는** 쪽이다. 리뷰를 자동화하는 쪽([[automated-code-review]])과 다르다.
- [[deep-modules]]: 복잡함을 단순한 인터페이스 뒤로 숨기는 일이 리뷰 쪽에서는 "구현을 잎으로" 보내는 일이 된다.
- [[agent-state-machine]]: Khourshid의 명시적 상태·전이는 화자가 꼽은 리뷰 면(*state transitions*)의 구체적인 형태다.
- [[risk-proportional-human-review]]: 그쪽은 리뷰 범위를 위험도로 가르고, 이쪽은 층(구조와 구현)으로 가른다.
- [[cognitive-debt]] · [[read-fluency-for-agent-output]]: 사람의 이해를 보존하는 쪽이다.

## ⚠️ 유보

- 화자가 예시 다이어그램이나 선언적 코드를 보여 주는 대목은 자막에 없다(화면은 확인하지 않았다). 효과 측정도 없다.
- 구현이 리뷰 면(다이어그램)과 어긋날 때 어떻게 탐지하는지는 발화되지 않는다. diagram-code drift 문제는 열려 있다([[tech-bridge-sentry-stop-prompting-codify-linters|Sentry 편]]의 OpenAPI drift와 비교할 자리).

## References

- [[tech-bridge-g2i-generation-cheap-evaluation-expensive]]

## 구조가 아니라 요약으로 줄인다 — 70% 지점에서 끼어들기 (2026-11-26 · [[tech-bridge-armin-ronacher-workshop-before-software-factory]])

[[armin-ronacher|Armin Ronacher]]의 Code Summit 발표 해설에 리뷰 면을 줄이는 **다른 방식** 이 나온다(해설 전달 · 원음 무캡션). 위 본문이 *무엇을* 리뷰 면에 남길지(구조 · 선언적 코드)를 말한다면 이쪽은 *언제 · 무엇을 읽을지* 다.

- 전제는 같다: *"그 자신도 커밋이 폭발적으로 늘면서 코드를 다 읽을 수 없게 됐습니다."*(06:48~06:50)
- 방법: *"작업의 70% 쯤 검증으로 넘어가기 직전에 끼어드는 겁니다. 코드를 한 줄씩 읽는 대신 요약을 읽고 방향을 판단합니다."*(07:25~07:31)
- 목적: *"공방의 셋째 조건, 이해하는 만큼만 달리기를 지키는 장치입니다."*(07:32~07:34) → [[workshop-before-factory]](신규) · [[cognitive-debt]]

⚠️ 방법의 설명(06:56~07:25)은 무캡션이다 — 요약을 에이전트가 쓰는지, 어떤 형식인지, *70%* 를 어떻게 아는지, 요약이 틀렸을 때를 어떻게 잡는지는 모른다. 위 본문의 처방과 달리 요약은 코드에서 떨어진 산출물이라 코드와 어긋날 수 있다는 점은 위키의 메모다(소스에 없다).

## 2026-12-22 — 리뷰 시점에 만드는 압축 면: 구조 그림 사이트 · TESTING.md · 파일당 한 줄 ([[tech-bridge-yk-sugi-google-ai-code-review-watermelon]])

[[yk-sugi|YK Sugi]]의 Google Cloud 공식 영상 해설. 한국어 해설(원본 영상의 영어 원음이 ko-orig에 그대로 잡힌 편 — 무캡션 0, 영어 인용은 원음 ASR 그대로). 이 페이지의 *구조로 압축된 검토 면* 을 설계가 아니라 **리뷰할 때 에이전트에게 만들게 하는 산출물** 로 얻는 사례다.

- 구조: *"래포 워크스루라는 스킬을 깔고 이 PR 전체를 구조 그림 웹사이트와 영상으로 바꿔달라고 부탁합니다."*(04:50~04:56)[=repo walkthrough, 추정] *"만들어진 사이트에서는 PR이 층층이 나뉘어 보이고 맨 위층에는 사람이 읽는 설명서와 에이전트가 읽는 설명서가 있습니다."*(05:07~05:13)
- 테스트: *"the idea is it's a summary of how everything has been tested and how to test everything yourself."*(04:08~04:14)(TESTING.md)
- 목차: *"파일마다 딱 한 문장으로 요약해 줄래요? 그러면 24개 파일이 한 줄씩 정리되어 돌아옵니다."*(02:51~02:55)

→ [[watermelon-slicing-review]]. ⚠️ 이 압축 면들은 PR 자체가 만든 것이라 **PR이 틀렸을 때 압축 면도 같이 틀릴 수 있다** — 소스는 이 문제를 다루지 않는다(위키의 읽기).
