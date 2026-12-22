---
title: Jarred Sumner
type: entity
category: person
tags: [engineer, javascript, bun, founder]
aliases: [재러드 섬너]
sources: [anthropic-dynamic-workflows, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code, tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]
links:
  - https://github.com/Jarred-Sumner
created: 2026-05-30
updated: 2026-12-22
---

# Jarred Sumner

[[bun|Bun]]의 제작자. 본 위키에는 [[claude-code|Claude Code]]의 [[dynamic-workflows|dynamic workflows]] 발표([[anthropic-dynamic-workflows]]) 사례로 처음 등장.

## 위키에서 알려진 사실

- [[dynamic-workflows]]를 사용해 [[bun|Bun]]을 **Zig → Rust**로 포팅: 기존 테스트 **99.8% 통과**, 약 **75만 줄 Rust**, 첫 커밋부터 머지까지 **11일**. (프로덕션 투입 전 단계)
- 이 포팅을 dynamic workflows의 *대표 스케일 사례*로 Anthropic이 인용. Jarred 본인이 추후 별도 글을 쓸 예정이라고 언급됨.

## 미해결 사항

- 경력·소속(Oven, Bun 개발사) 등 기본 프로필 — 별도 소스 ingest 필요
- Bun 프로젝트 전반·Zig→Rust 결정의 배경

## References

- [[anthropic-dynamic-workflows]]

## 2026-12-01 — AI Engineer Code Summit 발표: 46일 · 1,474만 줄 · Bun의 AOT 컴파일러 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- **소속**: *"주인공은 제러드 서머. 자바스크립트 런타임 번을 만든 사람이고 지금은 엔트로픽에서 일합니다."*(00:29~00:32)[=Jarred Sumner · Bun · Anthropic] — 위 *미해결* 의 소속 항목에 대한 첫 진술이다(내레이션 · 설명란 표기, 합류 시점은 소스에 없다).
- 화자의 연표: *"그가 보여준 연표입니다. 2021년엔 코드 한 줄 자동 완성, 2023년엔 테스트 몇 개 쓰기."*(00:40~00:44) *"올해 여름엔 번 전체를 러스트로 다시 쓰게 했고 이번 가을엔 자바스크립트 컴파일러를 통째로 맡겼습니다."*(00:46~00:50)[=Bun · Rust]
- **이번 프로젝트**: *"46일 동안 더한 줄이 1474만, 지운 줄이 1016만입니다."*(00:04~00:08) *"점 하나가 에이전트 하나입니다. 모두 28,547개가 이 일을 나눠 맡았습니다."*(00:10~00:14) 결과는 [[claude-code|Claude Code]]의 시작 430ms → 194ms · 메모리 158MB → 36MB(내레이션 전달).
- **가장 먼저 정한 원칙**: *"그가 가장 먼저 정한 원칙입니다. 처음부터 테스트할 수 있게 설계하라. 모델이 속일 수 없는 방식으로."*(03:03~03:09) → [[model-proof-tests]]
- **46일 동안 한 일**: *"46일 동안 보낸 메시지는 약 5,500개. 가장 많이 친 말은 컨티뉴, 계속 이었습니다."*(08:57~09:01)[=continue] *"그다음은 하우즈, 어떻게 돼가냐. 노트북이 꺼졌으니 이어서 해달라는 말도 있습니다."*(09:03~09:07)[=how's] ⚠️ 그가 친 다른 말들(09:10~09:50)은 무캡션. 돌아온 내레이션: *"너는 전혀 야심차지 않다. 너 자신을 충분히 믿지 않는 거다."*(09:50~09:52)
- 질문이 설계를 바꿨다: *"그의 질문이 컴파일러를 바꿨습니다. 왜 바이트 코드로 하냐는 질문이 두 번째 컴파일러를, 매크로 어셈블러를 쓰면 안 되냐는 질문이 다섯 번째 컴파일러를 나왔습니다."*(09:57~10:04)[=낳았습니다] 슬라이드: *"슬라이드 아래에는 이렇게 적었습니다. 클로드는 이게 있어야 하는지 묻지 않는다."*(10:06~10:09)
- **교훈 여섯 줄**: *"그가 남긴 교훈은 여섯 줄입니다. 테스트할 수 있게 먼저 설계하라. 그 테스트를 테스트하라. 재지 않는 것은 나빠진다. 테스트는 나쁜 설계를 잡지 못한다. 고쳐쓰기보다 다시 써라. 그리고 야심차게."*(10:43~10:52)

Zig → Rust 포팅에 대해서는 이 편이 *11일* 과 *"건너뛴 테스트도, 지운 테스트도 없었습니다."*(01:40~01:41) 를 전한다 — 위의 *99.8% 통과* 와 나란히 둘 것(통과율은 이 편에 없다). ⚠️ 포팅 시점을 내레이션은 *올 여름* 이라 하나 위키의 첫 기록은 2026-05-30이다.

## 2026-12-22 — Boris Cherny가 든 *좋은 질문* 의 예 ([[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]])

한국어 해설(내레이션 + 영어 원음 발췌 열두 곳이 두 트랙 모두에 영어로 잡힘, 무캡션 구간 없음 — 발췌의 화자는 캡션에 표시되지 않아 내레이션이 이름을 댄 곳만 그 사람으로 적었다). Lex Fridman #507의 해설에서 [[boris-cherny|Boris Cherny]]가 좋은 질문을 하는 엔지니어의 예로 그를 든다.

- 원음(Boris Cherny): *"And, you know, like I'm looking. At like an engineer, like Jared that works on []and, he's asking he has Claude do all this completely insane stuff for the runtime that that we run on."*(02:18~02:28) *"So like I I wouldn't be able to ask any of these questions, but but he can."*(02:29~02:33) ⚠️ *works on []and* 의 빈칸은 ASR 그대로 — 문맥상 Bun.
- 내레이션: *"제레드 서브는 자바스크립트 런타임 번을 만든 사람입니다."*(02:33~02:36)[=Jarred Sumner · Bun] *"좋은 질문은 그 분야 전문 지식이라는 바닥 위에서 나옵니다."*(02:36~02:41)
- *the runtime that we run on* 은 12-01 소스의 Bun AOT 컴파일러 이야기와 닿는다 — 어떤 *insane stuff* 인지는 발췌에 없다.
