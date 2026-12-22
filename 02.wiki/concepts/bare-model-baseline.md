---
title: "맨손 기준선 (Bare Model Baseline) — 새 모델로 옮길 때 스킬을 다 지우고 맨손으로 먼저 시켜 본다"
type: concept
category: pattern
tags: [agent-skills, model-migration, instructions, ablation, stale-instructions, instruction-conflict, owain-lewis]
aliases: [맨손 기준선, 스킬 전부 지우기, start from fresh, 맨손으로 먼저]
related: [agent-skills, skill-evals, deterministic-agent-pipeline, goal-level-delegation, hard-vs-soft-enforcement, context-rot]
first-seen: tech-bridge-owain-lewis-deleted-all-claude-code-skills
sources: [tech-bridge-owain-lewis-deleted-all-claude-code-skills]
created: 2026-12-22
updated: 2026-12-22
---

# 맨손 기준선 (Bare Model Baseline)

새 모델 · 새 개발 환경으로 옮길 때 **예전 스킬과 지시를 옮겨 가지 않고 맨손으로 먼저 시켜 본 뒤, 꼭 필요한 것이 보일 때만 하나씩 다시 넣는** 방식. [[owain-lewis|Owain Lewis]]가 [[antigravity|Antigravity]]로 옮기며 스킬을 전부 지운 이야기의 한국어 해설 [[tech-bridge-owain-lewis-deleted-all-claude-code-skills]]로 위키에 들어왔다. 이름은 위키가 붙였다(원음은 *start from fresh*, 내레이션은 *맨손으로 한번 시켜봅니다*).

> ⚠️ **해설 전달이다.** 한국어 인용은 ko-orig(내레이션)이고 영어 인용은 두 트랙에 잡힌 원음이다(en-orig 대조). 위키는 원본 영상(`xFBAekrNIPs`)과 인용된 연구 · 실험 글을 열지 않았다.

## 소스에 있는 것

- 원음: *"I moved on to gravity recently and I decided just to remove all of my skills completely and start from fresh."*(00:03~00:07)[=Antigravity]
- **왜 맨손인가**: *"처음부터 다 챙겨주면 새 모델이 혼자 어디까지 하는지 알 길이 없어요."*(04:00~04:03) *"일단 맨손으로 한번 시켜봅니다. 그러다 꼭 필요한 게 보이면 그때 하나씩 다시 넣는 거예요."*(04:04~04:10)
- **이미 아는 일은 가르치지 않는다**: *"루이스가 요즘 코딩 모델은 이 기능을 이미 잘 씁니다."*(01:59~02:02)(git worktree) *"오히려 알려줘야 할 건 우리 팀이 그 폴더를 어디에 두기로 했는지 같은 사정이겠죠."*(02:10~02:13)
- 근거 — 마이크로매니지먼트: *"As models get more capable and as people get more capable, this is a terrible way to to basically manage things in general because you're constraining the creativity of that person or that model"*(02:24~02:32)
- **쌓인 지시의 문제 둘** — 충돌: *"한쪽을 충실하게 따르면 다른 쪽 규칙을 어기게 됩니다."*(01:01~01:03) 낡음: *"예전에 쓰던 파일은 이제 없어요. 그런데 안내서엔 아직도 그 파일을 보라는 얘기가 남아 있었습니다."*(01:20~01:24)
- **스킬이 있어도 안 읽는다**: *"실험에 쓴 스킬 아흔여덟 개 가운데 아흔두 개에선 통계적으로 의미 있는 차이를 찾지 못했습니다."*(02:51~02:55)(SWE-Skills-Bench) *"그런데 스킬을 써 보라고 따로 일러주지 않았을 때 평가 사례의 56%에서 AI는 그 스킬을 한 번도 열지 않았어요."*(03:23~03:31)([[vercel|Vercel]])
- **지운 자리에 남긴 것**: *"루이스가 그 자리에 남긴 건 워크플로우 MD라는 문서 한 장입니다."*(04:18~04:21)[=workflow.md] 그리고 반복 검사를 묶은 단일 스크립트.
- **다시 넣는 기준**: *"매번 빠짐없이 돌려야 할 검사는 코드로 묶어두세요. 그리고 같은 일을 시켜봤을 때 내 마음에 드는 결과를 꾸준히 내주는 스킬이라면 그건 남길 이유가 있습니다."*(08:55~09:05) *"처음에 스킬을 전부 지웠다는 사람한테도 다시 쓸 만한 스킬이 있었네요."*(08:38~08:43)

## 위키의 읽기

- **기준선을 먼저 재는** 절차다. [[skill-evals]]가 *스킬 있이 · 없이 비교* 를 스킬 하나의 평가법으로 다뤘다면, 이것은 그 비교의 출발점을 **전체 스킬 집합이 0인 상태** 로 두는 것 — 모델이 바뀔 때마다 기준선이 바뀌므로 옮겨 갈 때가 다시 재기 좋은 때다.
- 지운 스킬이 가던 곳이 셋으로 갈린다: 모델이 이미 아는 것(버림) · 매번 같은 절차(스크립트, [[deterministic-agent-pipeline]] · [[hard-vs-soft-enforcement]]) · 결과의 결이 달라지는 것(비교해서 이기면 다시 넣음). ⚠️ 이 분류는 위키의 정리다.
- 지시가 쌓이면 충돌하고 낡는다는 관찰은 [[context-rot]]의 *컨텍스트에 넣을수록 나빠진다* 와 닿지만, 여기서 문제는 길이가 아니라 **서로 어긋나는 내용** 이다.

## ⚠️ 유보

- 한 사람의 개인 환경 경험이다. 스킬을 지운 뒤 결과가 나아졌다는 측정은 소스에 없다.
- 팀 규칙처럼 모델이 알 수 없는 *사정* 은 맨손으로 시작해도 결국 넣어야 한다 — 소스도 그렇게 말한다.

## References

- [[tech-bridge-owain-lewis-deleted-all-claude-code-skills]] · [[owain-lewis]] · [[agent-skills]] · [[skill-evals]]
