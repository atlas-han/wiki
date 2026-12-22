---
title: "에이전트 불평 기록 (Agent Friction Log) — 에이전트에게 불편했던 점을 남기게 하고 다른 에이전트가 고친다"
type: concept
category: pattern
tags: [friction-log, agentic-loop, developer-experience, self-improving-codebase, nightly-agents, automated-checks, kent-c-dodds]
aliases: [friction log, 불평 기록, 불편함 기록, 에이전트에게 불평을 시켜라]
related: [agent-friction-multiplier, risk-proportional-human-review, deterministic-agent-pipeline, agent-trust-curve, codebase-gardening]
first-seen: tech-bridge-kent-c-dodds-closing-the-agentic-loop
sources: [tech-bridge-kent-c-dodds-closing-the-agentic-loop]
created: 2026-12-22
updated: 2026-12-22
---

# 에이전트 불평 기록 (Agent Friction Log)

에이전트가 PR 하나를 끝낼 때마다 **그 일에서 무엇이 발목을 잡았는지** 를 적게 하고, 쌓인 기록을 다른 에이전트가 묶어 고치게 하는 관행. [[kent-c-dodds|Kent C. Dodds]]가 [[ai-engineer|AI Engineer]] Code Summit 발표에서 *가장 힘주어 말한 대목* 으로, 위키에는 한국어 해설 [[tech-bridge-kent-c-dodds-closing-the-agentic-loop]]로 들어왔다. 이름(*friction log*)은 영상 tags · 설명란의 표기이고 내레이션은 *불편함 기록 · 불평 기록* 이라 부른다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig(한국어 내레이션)이다. 화자가 이 대목을 직접 푸는 자리(08:31~09:11)는 무캡션이다. 위키는 원본 발표(`Zo4hSRXD1Ww`)와 Kody 저장소를 열지 않았다 — 기록의 실제 형식은 보지 못했다.

## 소스에 있는 것

- 자리: *"방금 나온 불편함 기록이 이 고리를 닫는 마지막 조각입니다. 그가 발표에서 가장 힘주어 말한 대목이죠."*(08:08~08:12) *"에이전트에게 불평을 시키라는 겁니다."*(08:15~08:16)
- 까닭 — 사람과 에이전트의 차이: *"사람은 일하다 불편하면 투덜대다가 결국 고칩니다."*(08:17~08:19) *"테스트 데이터를 넣는 게 귀찮으면 스크립트를 만들고 상관없는 테스트가 자꾸 깨지면 짜증을 내죠. 에이전트는 시키지 않으면 그러지 않습니다."*(08:19~08:28)
- PR의 마지막 칸: *"실제로 배포됐는지 서버 상태 주소를 찔러 확인하고 일하면서 불편했던 점을 남기고 보고까지 해야 한 바퀴가"*(07:59~08:07)
- 고치는 길 둘: *"PR마다 무엇이 발목을 잡았는지 기록하면 에이전트가 그걸 고칩니다."*(09:10~09:12) *"그리고 리뷰에서 같은 지적이 되풀이되면 아예 자동 검사로 만듭니다."*(09:15~09:18)
- 밤의 순환: *"그가 자는 동안 에이전트들은 하루 종일 불평을 샀습니다."*(09:21~09:24)[=쌓았습니다] *"밤에는 다른 에이전트가 비슷한 것끼리 묶고 고칠 에이전트들을 보냅니다."*(09:25~09:27) *"아침에 일어나면 고친 PR이 잔뜩 와 있죠."*(09:29~09:32)
- 끝나지 않는 일: *"기능을 계속 더하니 이 일은 끝나지 않을 거라고 그는 말합니다."*(09:32~09:35)
- 곁가지로 본 것도 남긴다: *"다른 화면을 고치던 에이전트가 초대 목록에 만료일 대신 오브젝트 오브젝트라고 찍힌 걸 봤습니다."*(09:37~09:43)[=`[object Object]`] *"자기 일과는 상관없었지만 그냥 지나치지 않고 이슈를 남겼고 다른 에이전트가 고쳐 닫았습니다."*(09:45~09:49)
- 맺음에서의 위치: *"좋은 PR, 검증, 작은 폭발 반경 세 기둥으로 믿을 수 있게 만들었고 불평 기록으로 고리를 닫았기 때문입니다."*(12:21~12:28)

## 위키의 읽기

- [[agent-friction-multiplier]]는 사람에게 사소한 마찰이 에이전트에게는 매 실행마다 곱해진다고 본다. 불평 기록은 그 진단의 처방 쪽이다 — 마찰을 사람이 찾아 주지 않고 **겪는 쪽(에이전트)이 보고하게** 한다.
- 고치는 길이 둘로 갈린다: 한 번의 수정(에이전트가 PR로 고침)과 **되풀이되는 지적의 자동 검사화**. 뒤의 것은 리뷰 코멘트를 린트 · 테스트로 굳히는 것으로, [[hard-vs-soft-enforcement]]의 *부드러운 지시 → 단단한 강제* 이동과 같은 방향이다. ⚠️ 이 연결은 위키의 읽기다.
- 사람이 고리에서 빠진 뒤 코드베이스 위생을 누가 맡느냐의 한 답이다 — [[codebase-gardening]]을 밤에 도는 에이전트에게 맡긴 형태.

## ⚠️ 유보

- 한 사람(1인 프로젝트)의 관행이다. 기록의 형식, 묶는 기준, 잘못된 불평을 거르는 법, 비용은 캡션에 없다.
- 화자의 직접 설명(08:31~09:11)이 무캡션이라 위 내용은 내레이션의 요약이다.

## References

- [[tech-bridge-kent-c-dodds-closing-the-agentic-loop]] · [[kent-c-dodds]] · [[agent-friction-multiplier]] · [[deterministic-agent-pipeline]]
