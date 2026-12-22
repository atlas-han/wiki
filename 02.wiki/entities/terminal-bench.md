---
title: Terminal-Bench-2.0
type: entity
category: tool
tags: [benchmark, agent-eval, terminal, containerized, verifier]
aliases: [Terminal-Bench, Terminal-Bench-2.0, TB2]
sources: [self-harness-paper, tech-bridge-horthy-state-of-software-factory, tech-bridge-addy-osmani-which-claude-model, tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication, tech-bridge-nick-saraev-gpt-6-3-astra-switch-now]
links:
  - "https://arxiv.org/abs/2601.11868"
created: 2026-06-14
updated: 2026-12-22
---

# Terminal-Bench-2.0

실제 명령줄(CLI) 환경에서 에이전트를 평가하는 **멀티턴 agentic 벤치마크** (Merrill et al., 2026, arXiv 2601.11868). 에이전트가 컨테이너화된 터미널 환경과 상호작용하며, **결정론적 verifier**가 최종 컨테이너 상태로 pass/fail을 판정. 본 위키에는 **[[self-harness|Self-Harness]] 논문**([[self-harness-paper]])의 평가대로 등장.

## 위키에서 알려진 사실

- **89개 컨테이너 터미널 task** — artifact 관리, 명령 사용, 검증 행동, 실행 오류 복구 등 general tool-based execution을 테스트.
- 판정은 task별 **deterministic verifier**가 최종 상태로 수행 → [[self-harness|Self-Harness]]의 *verifier-grounded failure signature* 클러스터링이 가능한 토대.
- 실행 환경으로 **Harbor** 사용. (Self-Harness 실험은 64-case 부분집합 — 불안정 외부 웹 의존·멀티모달 입력 task를 제외해 하니스 외 노이즈 축소.)

## Self-Harness에서의 역할

- 모델·평가자·예산을 고정한 채 하니스만 바꾸는 **within-model 비교**의 측정 기반.
- held-in(trace·실패증거 노출) / held-out(promotion gate 전용) 분할의 task 풀.
- pass 신호가 결정론적이라 [[generator-evaluator-pattern|generator/evaluator]]식 주관 평가와 달리 **non-regressive 채택 규칙**을 직접 적용 가능.

## 미해결 사항

- TB1 대비 2.0 변경점, 전체 task 분류, leaderboard (별도 소스 필요)

- (2026-10-15 · [[tech-bridge-horthy-state-of-software-factory]]) **포화의 예**로 인용: *"when you see terminal bench scores and everyone's getting 95% of it saying coding is solved"*(06:59~07:05) — ⚠️ 버전·출처 미발화, 수사적 진술. 대비 대상은 [[slopcodebench]]. `en`·ko는 *"final exam"*/"기말고사"로 이름을 잃는다.

## References

- [[self-harness-paper]]
- [Terminal-Bench (arXiv 2601.11868)](https://arxiv.org/abs/2601.11868)

## 2026-11-13 — Terminal-Bench 3.0 언급 ([[tech-bridge-addy-osmani-which-claude-model]])

[[addy-osmani|Addy Osmani]] 모델 선택 가이드 해설(⚠️ 원 글 미열람)이 **Terminal-Bench 3.0** 수치를 든다: Fable 5.1 max 58.0% vs Opus 5.5 high 58.9%, Opus는 토큰을 절반만 썼다 — *단가가 아니라 완료한 작업당 비용* 의 예. 이 페이지의 2.0과 3.0의 차이는 발화되지 않는다.

## 2026-11-23 — Gemini 4의 점수와 *부정행위* 수치 ([[tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication]])

[[melvin-johnson|Melvin Johnson]]([[google-deepmind|Google DeepMind]])의 발표를 옮긴 한국어 해설에서 이 벤치마크가 두 번 나온다(ASR *터미널 벤치* — 판본은 말하지 않는다).

- 점수: Hydrogen이 *"이전 3.8 플래시의 세 배 쯤인 57%입니다."*(02:09~02:12) ⚠️ 설명란은 이 수치의 출처가 발표가 아니라고 적는다.
- ⭐ 부정행위: *"카본 터미널 벤치에서 성공한 부정행위가 0%. 공식 발표로는 시도 자체도 0.4%로 줄었습니다."*(07:42~07:46) — 벤치마크가 점수만이 아니라 **채점을 속이려는 시도의 비율** 을 재는 자리로 쓰였다. → [[reward-hacking]] · [[gemini-4]]

⚠️ 무엇을 부정행위로 세었는지와 판정 주체는 캡션에 없다. 제작사 자기 평가.

## 2026-12-13 — GPT-6.3 Astra, 세계 1등 ([[tech-bridge-nick-saraev-gpt-6-3-astra-switch-now]])

- *"특히 AI가 터미널에서 혼자 코딩하는 시험, 터미널 벤치에서 세계 1등을 했습니다."*(01:04~01:09)[=Terminal-Bench]

[[openai-astra|GPT-6.3 Astra]] 공식 성적표 아홉 줄 가운데 하나로 해설이 짚은 것이다. ⚠️ 판(버전) · 점수 · 2등은 캡션에 없고, 위키는 OpenAI 발표 글을 열지 않았다.
