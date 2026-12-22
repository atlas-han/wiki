---
title: Design System as Agent Context
type: concept
category: pattern
tags: [design-system, context-engineering, constraints, slop, brand]
related: [structured-brand-context, ai-slop, atomic-design, llm-coding-guidelines, no-one-shot-design, adjective-verb-steering, product-polish-patterns, codebase-gardening]
first-seen: tech-bridge-one-designer-plus-ai
sources: [tech-bridge-one-designer-plus-ai, tech-bridge-railway-polished-internal-tools, tech-bridge-lucas-meijer-agent-prepares-your-evaluation]
created: 2026-09-15
updated: 2026-12-22
---

# Design System as Agent Context

**디자인 시스템은 사람들 사이의 합의이기 전에, 모델의 출력 공간을 좁히는 장치다.**

[[tech-bridge-one-designer-plus-ai]]에서 [[vincent-wendy|Vincent Wendy]]가 기초를 먼저 세우는 이유를 **에이전트 쪽에서** 댄다.

> **Claude든 다른 어떤 LLM이든 아무 폰트 크기나 던지기를 좋아합니다. 우리가 정의해 두지 않으면 그냥 [[ai-slop|슬롭]]을 내놓습니다.** (06:17~06:28)

그래서 에이전트에게 주는 지시가 짧아진다 — *"우리는 이 데스크톱 타이포그래피, 이 모바일 타이포그래피를 쓴다"* 한 줄이면 된다.

## 무엇이 새로운가

[[structured-brand-context]]([[taste-labs|Taste Labs]]의 Brand API, 2026-09-12)는 **브랜드를 기계가 읽을 수 있는 형식으로 새로 만들자**는 제안이었다. 이 페이지는 다르다 — **이미 있던 디자인 시스템이 그 역할을 겸한다.** 새 산출물이 아니라 **원래 하던 일의 산출물이 그대로 컨텍스트가 된다.**

코드 쪽의 대응물은 [[llm-coding-guidelines]]다. **`CLAUDE.md`가 코드에 하는 일을 디자인 시스템이 디자인에 한다.**

## 슬롭 논의에서의 자리

이 위키의 [[ai-slop]] 축이 셋이 됐다.

| 소스 | 슬롭을 어떻게 다루나 |
|---|---|
| [[taste-labs]] | **측정한다** — 슬롭 = 결정의 부재, [[slop-probes|프로브]]로 잰다 |
| [[impeccable]] | **조향한다** — 원샷은 안 되고 [[adjective-verb-steering|형용사·동사]]로 고도를 낮춘다 |
| **이 페이지** | **예방한다** — 정의해 두지 않은 자리에서 슬롭이 나온다 |

셋은 경쟁하지 않는다. **정의 → 조향 → 측정** 순서로 붙는다.

> ⚠️ 어떤 항목까지 정의해야 충분한지, 정의가 과하면 무엇을 잃는지는 **소스에 없다.** 화자가 드는 항목은 타이포그래피·색상·컴포넌트·간격·폰트 크기뿐이다.

## 디자인 시스템 대신 살아 있는 페이지 (2026-10-19 · [[tech-bridge-railway-polished-internal-tools]])

[[mahmoud-abdelwahab|Mahmoud Abdelwahab]](⚠️ 이름 추정)은 별도 문서 대신 **이미 잘 만든 페이지**를 기준으로 지정한다.

> *"telling the agent explicitly to use existing pages as references. When it comes to the UI, the data fetching and how it works, and how the thing is overall structured, and that made it possible for me to essentially define what good looks like once and then just reuse it for more features."* (09:38~09:58)

- 범위가 넓다: 시각(UI)만이 아니라 *"the data fetching"*·구조까지. 같은 개념(CRUD 목록)을 공유하는 화면은 *"pretty much identical"*(10:39~10:42)이어야 한다.
- 강제력은 없다: *"Sometimes it just doesn't follow it. I don't know if models like get dumber"*(10:06~10:11). 그래도 *"my success rate is higher"*(10:13~10:16)라고 한다(⚠️ 수치 없음). → [[hard-vs-soft-enforcement]]
- 새 문서가 아니라 **원래 있던 코드가 그대로 컨텍스트가 된다**는 점에서 [[codebase-gardening]]과 이어진다.

## References

- [[tech-bridge-one-designer-plus-ai]] · [[vincent-wendy]] · [[atomic-design]] · [[ai-slop]]

## 2026-12-22 — 같은 버튼을 네 번 고치지 않으려고: 부품 목록에서만 고르게 (Lucas Meijer · [[tech-bridge-lucas-meijer-agent-prepares-your-evaluation]])

한국어 해설(내레이션 전달, 무캡션 구간 없음).

- *"네 번째쯤 되면 자기한테 좀 실망한다고 합니다."*(06:05~06:07) *"그래서 버튼이나 팝업처럼 앱에서 자주 쓰는 부품을 한 곳에 모았습니다."*(06:07~06:11) *"컴퓨터와 휴대폰에서 모두 보기 좋게 미리 다듬어 둡니다."*(06:11~06:14) *"이제 AI한테 버튼이 필요하면 이 목록 안에서만 골라 쓰라고 합니다."*(06:16~06:19)

이 페이지가 브랜드 · 슬롭 쪽에서 본 디자인 시스템을, 개인 개발자가 **같은 수정 요청을 반복하지 않으려고** 만든 사례다. ⚠️ 목록의 형식(컴포넌트 라이브러리인지 문서인지)은 캡션에 없다.
