---
title: Bun
type: entity
category: tool
tags: [javascript, runtime, toolkit, rust, zig]
aliases: [번]
sources: [anthropic-dynamic-workflows, tech-bridge-death-of-code-review, tech-bridge-better-stack-claude-code-agent-summary-cost, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code, tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]
links:
  - https://bun.sh
  - https://github.com/oven-sh/bun
created: 2026-05-30
updated: 2026-12-23
---

# Bun

JavaScript/TypeScript 런타임·툴킷. [[jarred-sumner|Jarred Sumner]]이 제작. 본 위키에는 [[claude-code|Claude Code]]의 [[dynamic-workflows|dynamic workflows]] 스케일 사례로 처음 등장 ([[anthropic-dynamic-workflows]]).

## 위키에서 알려진 사실

- 기존 구현이 **Zig**로 작성되어 있었고, [[dynamic-workflows]]를 통해 **Rust로 재작성(port)** 됨:
  - 기존 테스트 suite **99.8% 통과**
  - 약 **75만 줄(750,000 lines)** Rust
  - 첫 커밋 → 머지까지 **11일**
  - 아직 프로덕션 투입 전
- 포팅은 다단계 workflow로 진행 — lifetime 매핑 → 파일별 behavior-identical 포팅(파일당 리뷰어 2명) → fix loop → 야간 최적화 PR. 상세는 [[dynamic-workflows#Bun rewrite — 구체 workflow 사례]] 참조.

## 미해결 사항

- Bun 자체의 기능·포지셔닝(Node.js 대비), Oven 사·생태계 — 별도 소스 ingest 필요
- Zig→Rust 전환의 동기·결과 (Jarred의 후속 글 예정)

## References

- [[anthropic-dynamic-workflows]]
- [bun.sh](https://bun.sh)

## 테스트가 보지 못한 것 — unsafe 블록 13,044개 (2026-10-03 · [[tech-bridge-death-of-code-review]])

[[laurie-voss|Laurie Voss]]가 Zig → Rust 포팅을 **사람 없는 리뷰의 한계 사례**로 든다. 화자 진술(2차 인용):

- Bun은 *"now part of Anthropic"*(02:44~02:46). 게이트는 기존 테스트 스위트, *"99.8% of the test suite passed"*(15:59~16:04) — 위 수치와 같다.
- Zig 코드를 전부 지운 마지막 PR을 *"another robot"* 이 *"this is AI slop"* 으로 플래그(16:09~16:22).
- ⭐ 포팅된 코드에 **unsafe 블록 13,044개**, 비슷한 크기의 사람 Rust 코드는 **약 74개**(16:29~16:46). *"the test suite can certify behavior at the public interface. um it cannot certify 13,000 assertions that the test suite was never designed to look for"*(16:55~17:04). 분석자는 *"Somebody"* — 미발화. ⚠️ 화자는 *"three orders of magnitude"* 라 했으나 13,044/74 ≈ 176배.

> ⚠️ **Contradiction: 규모·기간.** 위 [[anthropic-dynamic-workflows]] 기준은 **Rust 약 75만 줄, 첫 커밋 → 머지 11일**. Voss는 *"over a million lines of Zigg uh to Rust in six days"*(02:46~02:51), *"about a million lines of code by agents in six days"*(15:52~15:56). 줄 수의 기준(Zig 원본 vs Rust 결과)과 기간의 기준(에이전트 작업 vs 머지까지)이 다를 수 있다 — **미확정.**

→ [[mergeability-gap]] · [[syntactically-correct-behaviorally-wrong]]

## Claude Code 프로세스에 거는 preload 스크립트 (2026-11-03 · [[tech-bridge-better-stack-claude-code-agent-summary-cost]])

[[claude-code|Claude Code]] 백그라운드 에이전트 요약을 막는 Flamerix의 우회(설명란 gist, ⚠️ 열어 보지 않음)는 *"a bun preload script which hooks set timeout and blocks the summary timer."*(03:59~04:03) 화자 경고: *"It hooks into every claw code process and the install command curls whatever the latest version is. So, make sure you read it and pin your own copy."*(04:06~04:13) Bun preload가 Claude Code 프로세스에 걸린다는 것은 Claude Code가 Bun 런타임 위에서 돈다는 뜻으로 읽히지만 화자는 그렇게 말하지 않았다(추정) → [[hidden-harness-calls]].

## 2026-12-01 — AOT JavaScript 컴파일러: 에이전트가 46일에 다섯 번 다시 썼다 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- **Claude Code의 런타임**: *"번은 클라우드 코드가 돌아가는 런타임입니다."*(00:34~00:35)[=Claude Code] — 2026-11-03 절에서 *추정* 으로 적어 둔 것(Claude Code가 Bun 위에서 돈다)이 여기서 내레이션의 말로 들어왔다.
- **왜 AOT인가**: *"자바스크립트는 실행하면서 그때그때 코드를 기계어로 바꿉니다. 이거 JIT라고 부릅니다."*(01:00~01:04) *"이 번역에 CPU 시간의 47%가 됩니다. 게다가 코어 16개 중 하나만 씁니다."*(01:07~01:11)[=듭니다] *"그래서 실행 전에 미리 다 바꿔 두자는 겁니다. 이게 AOT, 미리 하는 컴파일입니다."*(01:12~01:15) *"클라우드에서 클라우드 코드 세션이 수없이 돌면 세션마다 같은 코드를 또 번역합니다. 그 낭비를 없애려는 겁니다."*(01:17~01:22)
- **규모**: *"46일 동안 더한 줄이 1474만, 지운 줄이 1016만입니다."*(00:04~00:08) *"점 하나가 에이전트 하나입니다. 모두 28,547개가 이 일을 나눠 맡았습니다."*(00:10~00:14)
- **결과**(내레이션 전달): *"클로드 코드 시작 시간은 430ms에서 194ms로 줄었습니다."*(02:23~02:27) *"메모리는 158MB에서 36MB로 목표였던 30MB에 거의 다 왔습니다."*(02:29~02:34) 벤치마크: *"결과는 자바스크립트 엔진 벤치마크 제스트림 3에서 JIT보다 1.6배, 예순 두개, 한국어 총 쉰 두개가 더 발랐습니다."*(10:10~10:16)[=JetStream 3 · 빨랐습니다] ⚠️ *예순 두개 … 쉰 두개* 는 판독하지 못했다.
- TypeScript 컴파일러와의 비교: *"자바스크립트 그대로 번호로 컴파일한 쪽이 4.2초, 고로 옮긴 쪽이 4.8초입니다."*(02:40~02:44)[=Bun으로] ⚠️ 측정 조건은 캡션에 없다.
- **타입은 힌트일 뿐**: *"숫자라고 적은 자리에 글자 3이 들어오면 노드는 33을 냅니다. 번 컴파일러도 똑같이 33을 내야 합니다."*(02:50~02:57)[=Node] *"타입은 빠르게 만드는 힌트일 뿐 결과는 바꾸지 않습니다."*(02:57~02:59)
- **다섯 번**: *"테스트가 있다고 처음부터 잘 된 건 아닙니다. 46일 동안 컴파일러는 다섯 번 바뀌었습니다."*(05:10~05:13) 첫 번째는 바이트코드(메모리 1,036MB), 세 번째는 에이전트 140개가 하룻밤에 40만 줄(숫자는 좋았으나 슬롭), 네 번째는 프로그램 전체 분석(빌드가 느림), 다섯 번째가 남았다 — *"다섯 번째는 모든 걸 한 번만 훑습니다. 빌드는 79초에서 17초로 줄었고 이번엔 코드도 좋았습니다."*(06:56~07:00) ⚠️ 두 번째는 캡션에 없다.
- **자기 자신으로 짓기**: *"이 컴파일러는 클로드 코드가 만들었고 그 컴파일러로 빌드한 클로드 코드가 다시 컴파일러를 만들었습니다."*(10:17~10:21)
- **한계**: *"명령줄 도구는 노드보다 최대 6.1배 빨랐지만 어글리파이 JS는 오히려 2.5배 느렸습니다."*(10:27~10:31)[=Node · UglifyJS] *"이발처럼 실행 중에 코드를 만드는 기능을 많이 쓰면 느립니다."*(10:33~10:34)[=eval처럼] *"그리고 오브젝트 프로토타입은 고칠 수 없게 막았습니다. 흔한 보안 공격인 프로토타입 오염을 막으려는 선택입니다."*(10:36~10:41)[=Object prototype]

**Zig → Rust 포팅에 대한 새 진술**: *"실제로 번 팀은 올 여름 번을 지그에서 러스트로 11일 만에 옮겼습니다."*(01:26~01:30)[=Bun · Zig · Rust] *"번의 테스트는 번을 밖에서 실행하고 결과만 봅니다. 그래서 지그 버전에도, 러스트 버전에도 같은 테스트를 그대로 돌렸습니다."*(01:34~01:40) *"건너뛴 테스트도, 지운 테스트도 없었습니다."*(01:40~01:41) — 위의 *99.8% 통과* · *11일* 과 나란히 둔다. *건너뛰거나 지운 테스트가 없었다* 는 통과율과 다른 주장이고, 이 편은 통과율을 말하지 않는다. 위 2026-10-03 절의 Voss 지적(테스트가 보지 못한 unsafe 블록)에 대해 이 편은 답하지 않지만, 화자의 교훈에 *테스트는 나쁜 설계를 잡지 못한다* 가 들어 있다 → [[model-proof-tests]].

## 2026-12-23 — 언어 이전이 흔해졌다는 예로 ([[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]가 비용이 거의 들지 않는 이전의 예로 든다: *"Bun went from from Zig to Rust."*(06:01~06:02) → [[zero-cost-language-migration]](신규)
