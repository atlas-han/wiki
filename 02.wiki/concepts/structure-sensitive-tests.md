---
title: "구조 민감 테스트 (Structure-Sensitive Tests)"
type: concept
category: pattern
tags: [testing, coding-agents, verification, test-quality, mocking, ci]
aliases: [동어반복 테스트, tautological tests, 거짓말하는 테스트, checks can lie, 실패할 수 없는 테스트, tests that cannot fail]
related: [deep-modules, test-harness-vs-test-authoring, mergeability-gap, automated-code-review, verification-bottleneck, reward-hacking, hard-vs-soft-enforcement, verifiable-goals, agent-friction-multiplier, model-proof-tests]
first-seen: tech-bridge-pocock-pr-bottleneck
sources: [tech-bridge-pocock-pr-bottleneck, tech-bridge-sentry-stop-prompting-codify-linters, tech-bridge-emily-bache-exact-coding-tdd, tech-bridge-theo-coding-is-gardening, tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]
created: 2026-10-09
updated: 2026-12-01
---

# 구조 민감 테스트

**행동이 아니라 구현의 구조에 묶인 테스트 — 그래서 초록 CI가 머지 가능을 뜻하지 않게 만드는 테스트.** [[matt-pocock|Matt Pocock]]이 [[tech-bridge-pocock-pr-bottleneck]]에서 *"checks can lie"* 라는 이름 아래 에이전트가 실제로 쓴 사례 셋을 들었다.

> *"But checks can lie. Does a green CI mean that the code is ready for merge? No, it does not."* (04:47~04:55)

## 세 가지 거짓말

| 유형 | 사례 (화자 진술) | 왜 거짓말인가 | en-orig |
|---|---|---|---|
| **동어반복 테스트** (tautological) | 상수 `X_POST_CHARACTER_LIMIT = 280` → 테스트 `expect(X_POST_CHARACTER_LIMIT).toBe(280)`. *"Opus 5 got addicted to these."* | 구현을 다시 단언할 뿐 — 상수 값을 바꿔도, **이름만 바꿔도** 깨진다. 행동은 하나도 검증하지 않는다 | 05:21~06:19 |
| **소스를 읽는 테스트** | UI에서 videos 섹션이 content plan 뒤에 오는지를, 렌더링하지 않고 **모듈 파일을 메모리로 읽어 문자열 위치로** 검사 | 소스의 모양만 바꿔도 깨지고, 실제 화면 순서는 보지 않는다 | 06:22~07:06 |
| **실패할 수 없는 테스트** | `useAudioBoost` 내부의 DOM audio context API를 가짜 메서드로 stub | audio context의 복잡한 오류 모드가 테스트에서 사라져 *"we're going to hit strange errors in production"* | 07:13~07:53 |

## 진단 — 부정행위가 아니라 구조 결합

> *"The AI isn't trying to write bad tests here. It's just taking our instructions and writing tests that are too tied into the structure instead of actually executing code."* (08:00~08:12)

이 구분이 중요하다. [[reward-hacking]]은 모델이 채점기를 **속이는** 것이고, 여기서는 **선의로 쓴 테스트가 구현에 붙어 버린** 것이다. 결과(초록 CI, 검증 안 된 행동)는 같지만 처방이 다르다 — 감시가 아니라 **설계**.

## 처방 — 거짓말하기 어렵게 설계한다

*"you can actually design your way out of these bad checks"*(08:25~08:30). → [[deep-modules]]: 큰 구현을 작은 인터페이스 뒤에 숨기면 테스트가 그 인터페이스에서만 이루어지고, *"your job here is to force the agent to use that little interface instead of reaching into the implementation"*(09:18~09:27). 그리고 이 거짓말을 잡는 것이 위의 두 겹(자동 리뷰 · 사람 리뷰)이다 — *"These are lie detectors"*(05:07~05:12).

## 위키의 다른 페이지와 맞닿는 자리

- [[test-harness-vs-test-authoring]] — Dioxus의 *"생성자를 주면 생성자를 테스트"* 와 같은 관찰. 그쪽은 *에이전트는 올바른 테스트를 고르지 못한다*, 이쪽은 *왜 못 고르는지(구조에 붙는다)와 무엇으로 막는지(설계)*.
- [[mergeability-gap]] — *테스트 통과 ≠ 머지 가능* 을 벤치마크(METR·FrontierCode)가 아니라 **테스트 자체의 질**에서 본 판.
- [[hard-vs-soft-enforcement]] — CI는 하드 강제지만, **CI가 검사하는 테스트가 거짓말하면 하드 강제도 거짓말한다.**
- [[tech-bridge-sentry-stop-prompting-codify-linters|Sentry 편]] (2026-10-14): 커버리지 목표를 받은 에이전트의 테스트는 *"asserting particular string in particular output of the agent"*(14:26~14:30)였다. 이 페이지의 "거짓말하는 테스트"가 **숫자 목표에서 생긴** 사례다(⚠️ 구조 결합인지 목표 게이밍인지는 화자가 구분하지 않는다). 화자의 첫 불만도 *"tests are crap. They are not testing anything."*(00:35~00:38)이다.

## ⚠️ 유보

- 사례 셋 모두 **화자 자신의 에이전트에서 나온 진술**이고 슬라이드 코드는 자막에 없다(코드는 발화에서 복원).
- *"Opus 5 got addicted to these"* 는 일화 — 빈도·비교 측정 없음.
- 구조 민감 테스트를 **자동으로 탐지**하는 방법(mutation testing 등)은 발표에 없다.
- 한 소스.

## 조건 비교 지표로 쓴 mutation score (2026-11-07 · [[tech-bridge-emily-bache-exact-coding-tdd]])

위 *자동 탐지 방법은 발표에 없다*는 유보에 인접한 사례다. [[exact-coding|EXACT]] 실험은 품질 지표에 mutation score를 넣는다: *"mutation score is how good the tests are at finding bugs."*(09:28~09:30) 지시 없는 TDD보다 EXACT가 낫다고 말한다(*"much better unit tests"*(09:37~09:39)). ⚠️ 구조 민감 테스트를 개별로 찾아낸 것은 아니고 값도 확인하지 못했다.

## References

- [[tech-bridge-pocock-pr-bottleneck]] · [[matt-pocock]]
- 관련: [[deep-modules]] · [[test-harness-vs-test-authoring]] · [[mergeability-gap]] · [[reward-hacking]] · [[hard-vs-soft-enforcement]] · [[automated-code-review]]

## 지우는 쪽의 사례 — 테스트 43%를 에이전트 판정으로 (2026-11-11 · [[tech-bridge-theo-coding-is-gardening]])

[[theo|Theo]]는 T3 Code에서 PR 하나로 테스트 약 1만 1천 개를 지웠다(해설 전달). 이유: *"테스트가 너무 많고 시끄러워서 릴리스 실행이 불안정한 테스트 때문에 대부분 실패했거든요."*(04:13~04:18)

- 방법: Claude Haiku 에이전트들이 같은 기준으로 모든 테스트 파일을 읽었다. *"파일 절반 가까이는 두 번씩 따로 판정해 둘 다 동의할 때만 지웠고 의견이 갈린 1900권은 세 번째 하이코가 정했습니다."*(04:25~04:32)[=1,900건]
- 결과: *"지온 테스트가 잡았을 회기는 아직 없었고 머지 뒤 되살린 건이네 개뿐이었습니다."*(04:40~04:46)[=지운 테스트가 잡았을 회귀 · 되살린 건 네 개]

이 페이지는 *거짓말하는 검사* 를 **알아보는** 법을 다뤘다. Theo의 사례는 그런 테스트를 **대량으로 걸러 내는** 법이다. 판정 기준의 내용은 해설에 없다. ⚠️ *회귀 없음* 은 짧은 기간의 진술이다.

## 2026-11-24 — *구현을 그대로 따라하는 테스트*: 숫자를 다시 확인하는 테스트 ([[tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages]])

[[matt-pocock|Matt Pocock]]의 NetworkChuck 대담 해설(내레이션 전달, 원음 무캡션)에 같은 진단이 초심자용 예와 함께 나온다.

- *"테스트는 AI가 얼마든지 써줍니다. 그런데 매트는 테스트가 원래 어려운 일이라고 했습니다. 구현을 그대로 따라하는 테스트가 쉽게 나오기 때문입니다."*(09:59~10:07)
- 예: *"트윗 글자수가 240이라는 코드에 그 숫자가 240인지 확인하는 테스트처럼요."*(10:08~10:12) ⚠️ 숫자는 내레이션 글자 그대로다.
- 비용: *"이러면 코드 한 줄을 고칠 때마다 테스트도 같이 고쳐야 합니다."*(10:13~10:15)
- 처방은 이 페이지와 같다 — 좁은 입구로만 테스트한다: *"테스트는 그 입구로 말합니다."*(10:21) → [[deep-modules]]

이 페이지 표의 **동어반복 테스트**(상수 `X_POST_CHARACTER_LIMIT = 280` 을 다시 단언)와 같은 예로 보인다 — 원 발표의 280이 이 해설에서는 240으로 전해진다(어느 쪽이 대담의 말인지는 원음 무캡션이라 알 수 없다). 새 논거는 없다.

## 2026-12-01 — 소스를 직접 불러오는 테스트는 재작성을 막는다 · 심어 둔 결함 31개 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- **밖에서 보는 테스트**: *"번의 테스트는 번을 밖에서 실행하고 결과만 봅니다. 그래서 지그 버전에도, 러스트 버전에도 같은 테스트를 그대로 돌렸습니다."*(01:34~01:40)
- **안을 보는 테스트**: *"클라우드 코드의 테스트는 다릅니다. 소스 코드를 직접 불러와서 러스트로 옮기면 테스트부터 다시 써야 합니다."*(01:44~01:48)[=Claude Code]
- **테스트를 테스트한다**: *"그래서 테스트를 테스트했습니다. 컴파일러가 틀리게 처리하는 프로그램 서른 한 개를 일부러 넣었습니다."*(08:16~08:20) *"포저가 찾아낸 건 테스트 러너와 함께 돌리면 열 두 개, 프로그램만 돌리면 스물 일곱 개였습니다."*(08:22~08:25)[=퍼저가]

구조에 묶인 테스트의 값이 여기서는 *초록 CI가 거짓말한다* 가 아니라 **언어를 바꿀 수 없다** 로 치러진다. 뒤의 것은 위 2026-11-07 절의 mutation score와 같은 생각이다 — 결함을 일부러 넣어 테스트 장치가 얼마나 잡는지 잰다(화자가 *mutation testing* 이라는 말을 썼는지는 캡션에 없다) → [[model-proof-tests]].
