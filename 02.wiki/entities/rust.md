---
title: Rust
type: entity
category: tool
tags: [language, systems, type-system, borrow-checker, coding-agents]
sources: [tech-bridge-ambitious-software-agent-era, tech-bridge-theo-coding-is-gardening, tech-bridge-claude-fable-5-2-announcement, tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code, tech-bridge-theo-prompts-should-feel-delusional, tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]
created: 2026-09-14
updated: 2026-12-23
---

# Rust

시스템 프로그래밍 언어. 이 위키에는 오래전부터 **다른 페이지의 배경**으로 있었지만([[actix-web]]·[[tokio]]·[[serde]]·[[bun]]의 Zig→Rust 재작성·[[goose]]의 MCP Rust SDK), **언어 자체가 논점이 된 첫 소스는 [[tech-bridge-ambitious-software-agent-era]]** 다.

## 2021년의 선택 근거 ([[jonathan-kelley]] 진술)

> **2021년 당시 Rust는 여전히 틈새 언어**였지만 생태계는 자라고 있었고 툴링도 나아지고 있었으며, **네이티브 성능 · 견고한 타입 시스템 · 간단한 크로스 컴파일**이라는 셋이 저를 완전히 사로잡았습니다.

## 이 위키의 논점 — 어려움의 부호가 바뀌었다

Rust의 대표적 진입 장벽은 **빌림 검사기(borrow checker)** 와 타입 시스템이다. [[tech-bridge-ambitious-software-agent-era]]의 주장은 **그 장벽이 에이전트 시대에 자산이 된다**는 것이다.

> **Rust는 쓰기가 더 어렵기 때문에** — 다행히도 — **코딩 에이전트가 개발의 부담을 대신 져 줍니다. 예외 상황을 처리하고, 빌림 검사기와 싸워 주며, Rust 앱을 쓰는 인지 부담에서 여러분을 구해 줍니다. 우리가 줄이려고 싸웠던 그 학습 곡선이 이제는 기능이 되었습니다.**

→ [[learning-curve-as-feature]]

**강제의 층이 CI가 아니라 컴파일러**라는 점에서 이 위키의 [[verifiable-goals]]·[[hard-vs-soft-enforcement]]와 같은 계열이고, **가장 강한 형태**다 — 09-12 [[tech-bridge-lauren-tan-trusting-agents|Lauren Tan]]이 *"PR에 댓글로 강제하고 있다면 코드 스멜"* 이라며 린트와 CI로 내렸던 것을, 여기서는 **타입 시스템이 이미 하고 있다.**

전제 하나가 붙는다 — **컴파일러가 빨리 답해야 한다.** 그래서 같은 팀이 [[subsecond|Subsecond]](100ms 핫 리로드)를 만들었다고 읽을 수 있다.

> ⚠️ **경계가 그어지지 않았다.** 컴파일러가 잡지 못하는 결함(설계 오류·잘못된 추상·성능 회귀)에는 같은 논리가 성립하지 않는데 소스는 그 경계를 논의하지 않는다.

## 소스가 말하는 부수 효과

- **모든 Rust 프로젝트가 서로 닮아서** 개발자가 새 프로젝트에 뛰어들기 쉽다.
- *"코딩 에이전트가 **Rust를 정말 잘하게 됐다**"* — 화자가 지목한 **지난 6개월의 변화**.

> ⚠️ *"Rust를 정말 잘하게 됐다"* 에 벤치마크나 근거가 없다. 자기 관찰이다.

## 자막 주의

*borrow checker* 가 ko 자막에서 **"빌림 검사기"**, 같은 영상 설명란에서 **"대여 검사기"** 로 **서로 다르게** 옮겨진다. 검색 시 참고.

## References

- [[tech-bridge-ambitious-software-agent-era]] · [[dioxus]] · [[jonathan-kelley]] · [[blitz]] · [[subsecond]]
- 개념: [[learning-curve-as-feature]] · [[verifiable-goals]] · [[hard-vs-soft-enforcement]]
- 생태계 관련: [[actix-web]] · [[tokio]] · [[serde]] · [[bun]] · [[goose]]

## 같은 결론, 다른 이유 — Theo의 TypeScript → Rust (2026-11-11 · [[tech-bridge-theo-coding-is-gardening]])

[[theo|Theo]]는 세 명짜리 팀을 *"조금 더 빠르게 하려고 타입스크립트를 러스트로 다쓰고 있습니다."*(03:28~03:30)[=다시 쓰고] Twitch 시절엔 600~800명이 쓰는 도구라도 다시 쓰는 건 본전이 안 맞았다(해설 전달). 바뀐 계산의 이유는 이 페이지의 *학습 곡선이 자산* 이 아니라 **마찰**이다 — *"마찰은 사람보다 에이전트를 훨씬 세게 막습니다."*(03:34~03:36) → [[agent-friction-multiplier]](신규)

[[fable-5-2|Fable 5.2]] 발표문(해설 전달, [[tech-bridge-claude-fable-5-2-announcement]])에도 Python 핵심 서비스를 Rust로 옮겨 시작 속도가 약 26배 빨라진 사례가 있다(04:20~04:25). ⚠️ 두 소스 모두 재작성의 **품질 · 버그**는 말하지 않는다.

## 2026-11-28 — 써 본 사람이 거의 없는 팀이 Rust를 고른 이유 ([[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]])

[[anthropic|Anthropic]]이 메시지 API의 핵심 층을 Python에서 Rust로 옮긴 사례([[katelyn-lesse|Katelyn Lesse]] 인터뷰의 한국어 해설, 내레이션 전달).

- 출발은 성능이 아니라 **CPU 부족** 이다: *"결국 한 엔지니어가 말을 꺼냈습니다. 완전히 다른 걸 해 보자고. 러스트를 써 보자고요."*(01:18~01:21)
- 사람 쪽 조건은 불리했다: *"그런데 팀에는 러스트를 많이 써 본 사람이 거의 없었습니다."*(01:23~01:24) 그 전의 절충은 Go였다 — *"사실 엔트로픽은 작년부터 새 서비스를 고 언어로 만들고 있었습니다. 효율과 개발 경험 사이의 절충이었습니다."*(01:24~01:30) *"그때는 모델이 언어 차이를 다 메워 줄 만큼은 아니어서 사람이 다루기 편한 언어가 여전히 중요했습니다."*(01:32~01:36)
- 바뀐 것: *"그런데 올해 모델이 좋아지면서 계산이 바뀌었습니다. 구현 세부는 모델이 더 맡을 수 있게 됐으니까요."*(01:38~01:41)
- **컴파일 시점 검사가 에이전트 코드의 신뢰 근거가 된다**: *"컴파일할 때 잡아내는 검사가 아주 많습니다. 사람이 손으로 짤 때는 이게 답답한 장벽이었지만 에이전트가 짤 때는 오히려 믿을 근거가 됩니다."*(01:49~01:57)
- 엔지니어의 Rust 이해: *"케이틀린은 75대 25라고 답합니다. 75는 모델이 짜고 문법은 몰라도 되는 부분, 25는 궁금해서 모델에게 물어보며 배우는 부분입니다."*(02:06~02:14) *"클로드가 코드를 짜주는 게 절반, 무슨 코드인지 가르쳐 주는 게 나머지 절반이라고 했습니다."*(02:15~02:19)
- 결과로 불린 수치: *"파이썬으로 된 핵심 층을 러스트로 옮기는 데 걸린 시간은 다섯에서 여섯 달. 핵심 팀은 몇 명 뿐이었습니다."*(00:10~00:14) *"CPU 사용량은 평균 1/3 정도로 줄었습니다."*(06:13~06:15) ⚠️ 1/3이 무엇의 CPU인지, 앞 문맥이 무캡션이라 이 재작성의 결과라고 단정할 수 없다.

[[tech-bridge-ambitious-software-agent-era]]가 Rust를 *대담한 소프트웨어* 의 언어로 읽은 것과 같은 방향의 근거가 운영 사례로 붙었다 — 사람이 다루기 편한가보다 **기계가 검증해 주는가** 가 언어 선택의 기준으로 올라온다. ⚠️ 사례 하나, 자기 보고. → [[shadow-traffic-verification]]

## 2026-12-01 — 다시 쓰자는 흔한 답과, Claude Code에는 쓰지 않은 까닭 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- *"느린 프로그램을 빠르게 하려면 보통 러스트로 다시 쓰자고 합니다."*(01:24~01:26)
- *"실제로 번 팀은 올 여름 번을 지그에서 러스트로 11일 만에 옮겼습니다."*(01:26~01:30)[=Bun · Zig · Rust]
- 그런데 Claude Code는 Rust로 옮기지 않았다: *"클라우드 코드의 테스트는 다릅니다. 소스 코드를 직접 불러와서 러스트로 옮기면 테스트부터 다시 써야 합니다."*(01:44~01:48)[=Claude Code]
- 대신 고른 길은 언어를 그대로 두고 **컴파일러를 바꾸는 것** 이었다(Bun의 AOT JavaScript 컴파일러) — *"자바스크립트 그대로 번호로 컴파일한 쪽이 4.2초, 고로 옮긴 쪽이 4.8초입니다."*(02:40~02:44)[=Bun으로] 는 TypeScript 팀이 컴파일러를 Go로 옮긴 것과 견준 수치다. ⚠️ 측정 조건은 캡션에 없다.

재작성의 가부를 **테스트가 어디에 붙어 있느냐** 가 갈랐다는 설명이다 → [[model-proof-tests]] · [[legacy-code-modernization]].

## 2026-12-22 — TypeScript 검사기의 Rust 이전: *기존 Go 버전의 1/3 남짓* ([[tech-bridge-theo-prompts-should-feel-delusional]])

위 11-11 절과 같은 사람([[theo|Theo]])의 같은 작업으로 보이는 대목이 *미친 프롬프트* 의 사례로 다시 나온다(한국어 해설(내레이션 + Theo의 영어 원음 발췌 아홉 곳 약 3분 21초 — 영상의 39%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 영상 `DkNUoPbqdQ4` · PR 원문 미열람)): *"타입스크립트 검사기를 어스로 옮기는 일도 같았습니다."*(03:55~03:59)[=Rust로] *"크기는 절반, 속도는 경쟁자보다 빠르게 될 때까지 멈추지 말라고 했죠."*(03:59~04:03) *"결과물은 기존 고 버전 크기의 1/3 남짓까지 줄었다고 합니다."*(04:03~04:08)[=Go 버전] ⚠️ *기존 Go 버전* 이 무엇인지(공식 TypeScript Go 포트인지)는 캡션에 없고 위키는 정하지 않았다. 11-11 절과 같은 작업인지도 확인하지 않았다.

## 2026-12-23 — 아는 사람 없는 팀의 이전, 그리고 반대 방향의 사례 ([[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 11-28 절의 Python → Rust 이전이 [[katelyn-lesse|Katelyn Lesse]]의 원음으로 확인된다: *"we chose Rust despite not having anyone on our team who had"*(00:50~00:54) … *"done any Rust work."*(00:56~00:57)
- 고른 기준(내레이션): *"먼저 사람이 읽을 수 있는 언어여야 해서 러스트를 골랐다고 말합니다."*(01:49~01:54)
- 결과(내레이션): CPU 70% · 메모리 80% · 첫 답까지의 시간 20% 감소. 11-28 절의 *평균 1/3 정도* 와 크기가 맞는다.
- **반대 방향**: [[claude-code|Claude Code]]의 Rust 부품은 TypeScript로 옮긴 뒤 더 빨라졌다. 통념은 *"there's just no way TypeScript will be faster."*(05:22~05:24) 였지만 병목이 언어가 아니라 두 언어의 경계였다. → [[zero-cost-language-migration]](신규)
