---
title: Lovable
type: entity
category: org
tags: [app-builder, vibe-coding, no-code, parallel-agents, model-routing, design-defaults, startup]
aliases: [Lovable, 러버블]
links:
  - https://www.youtube.com/watch?v=BSh9_j5MtOA
sources: [tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app]
created: 2026-12-22
updated: 2026-12-22
---

# Lovable

말로 설명하면 앱을 만들어 주는 AI 앱 빌더(회사 · 제품). 이 위키에는 공동창업자 겸 CTO [[fabian-hedin|Fabian Hedin]]의 [[latent-space|Latent Space]] × Syntax 인터뷰 한국어 해설 [[tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app]](2026-12-16 업로드)로 처음 들어왔다.

> ⚠️ **해설 전달이다.** 회사의 위치 · 규모 · 설립 연도는 캡션에 없다. 아래는 내레이션(ko-orig)과 인터뷰 원음 발췌(en-orig)다. 위키는 원본 인터뷰(`BSh9_j5MtOA`)와 전문을 열지 않았다.

## 소스에서 확인되는 것

- 처음 꿈: *"러버블 공동 창업자 파비안 헤딘이 처음 꿈꾼 건 자기가 평생 마지막으로 만들 소프트웨어였습니다."*(00:42~00:48) 출발은 *"And when we started it it honestly didn't quite work."*(00:54~00:56)
- 첫 구조: *"만들고 싶은 걸 적어 보내면 AI가 긴 답장을 써 줍니다. 러버블은 거기서 코드만 골라내서 옆 창에 띄웠어요."*(01:12~01:18)
- 서비스를 안으로: *"그래서 러버블은 사용자가 가입하러 나가던 서비스들을 하나씩 안으로 들어옵니다. 앱을 인터넷에 올리고 메일을 보내고 돈을 받는 일까지요."*(01:53~01:59)[=들여옵니다]
- 옛 설명서 문제: *"러버블은 이런 오류를 발견하면 같은 상황이 왔을 때 최신 사용법을 AI한테 건네줍니다."*(02:26~02:30)
- 지금의 구조: *"we can, we can fork the agents, we can fork the computers, we can run things in parallel."*(02:59~03:05) — 에이전트와 함께 **컴퓨터(작업 공간)도 포크** 한다. → [[fork-subagent]]
- 만든 뒤: *"러버블이 앱을 만들어 준 뒤에도 사람들이 어디를 누르는지 볼 수 있게 하고 여러 버전을 나눠 보여주는 기능까지 붙인 이유가 여기 있습니다."*(04:55~05:01) → [[outcome-engineering]]
- 디자인 기본값: *"we've had our design team kind of go in and, uh, run. like big eval sets of uh of initial generations and kind of be opinionated in uh in the initial direction if the user is not."*(05:54~06:06) → [[ai-slop]]
- 라우팅: *"we we have our own routing model where we'll uh look at the request that that you're sending us"*(06:42~06:45) — 버튼 색 같은 일은 파인튜닝한 오픈 모델로, 애매하면 제일 좋은 모델로. → [[automatic-model-routing]]
- 규모의 비용: *"But if you do that and you multiply it by a million per day, like we start caring."*(07:40~07:43) — 그래서 한 개발자가 코드를 조립해 주는 도구를 [[rust|Rust]]로 다시 만들었다(도구 이름은 캡션에 없음).
- 교훈: *"And we ended up. Kind of over investing into this system."*(08:26~08:28) — 다음 세대 모델을 겨냥해 짓다 과투자했다. → [[capability-time-window]]

## References

- [[tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app]] · [[fabian-hedin]] · [[latent-space]]
