---
title: "Tech Bridge — 언어를 바꾸는 비용이 0이 됐다, 개발자가 언어에 매달리지 않아도 되는 이유 (한국어 해설, Lex Fridman Podcast #507 · Katelyn Lesse · Boris Cherny)"
type: source
tags: [katelyn-lesse, boris-cherny, lex-fridman, anthropic, claude-code, rust, typescript, python, assembly, language-migration, rewrite, profiling, choke-point, invariants, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=FAKTeeSMiwA
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse) `Ghu6Od2nCuA` (위키 미열람)
date-published: 2026-12-22
ingested: 2026-12-23
created: 2026-12-23
updated: 2026-12-23
---

# Tech Bridge — 언어를 바꾸는 비용이 0이 됐다

[[tech-bridge|Tech Bridge]]의 **8:27 한국어 해설, 공식 챕터 9.** [[lex-fridman|Lex Fridman]] Podcast #507에서 프로그래밍 언어를 갈아타는 이야기를 모았다. 방향이 반대인 두 사례가 축이다 — [[katelyn-lesse|Katelyn Lesse]]의 팀은 Rust를 아는 사람 없이 Claude API를 Python에서 [[rust|Rust]]로 옮겼고, [[boris-cherny|Boris Cherny]]는 [[claude-code|Claude Code]]의 Rust 부품을 TypeScript로 옮겨 더 빠르게 만들었다. 결론은 *언어는 도구* 이고, 고르는 일도 Claude에게 넘어간다는 것이다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 팟캐스트 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. en-orig는 이 편의 발췌 일부를 다듬어 적어 쓰지 않았다. 무캡션 구간은 없고 발췌는 약 3분 50초(45%)다.
>
> ⚠️ **2차 전달이다.** 위키는 원본(`Ghu6Od2nCuA`)과 공식 전사를 열지 않았다. 화자 표시가 없어 내레이션의 소개로 정했다. 기차 바퀴 · 이사 · 세관 · 공구함 · 건물의 문은 해설의 비유다.

## 1. Rust를 아는 사람 0명 (00:27~01:47)

- 이유는 규모와 효율이다: *"In our case the API that's serving Claude is at such a crazy scale and we just had to make that system as efficient as we possibly could."*(00:39~00:49)
- *"And so we chose Rust despite not having anyone on our team who had"*(00:50~00:54) … *"done any Rust work."*(00:56~00:57)
- 서비스 중 교체: *"while the whole world was still being served Claude, we were literally swapping the whole thing out."*(01:06~01:14)
- 해설이 원본 영상의 그림에서 읽은 것: *"원래 파이썬으로 돌아가고 있었습니다."*(01:30) 두 쪽을 비교했더니 *"처음엔 24%만 맞았습니다."*(01:38~01:41) *"몇 달 동안 고친 끝에 99.6%까지 맞춘 거죠."*(01:42~01:45) → [[shadow-traffic-verification]]

## 2. 모르는 언어를 어떻게 관리하나 (01:47~02:48)

- 고른 기준(내레이션): *"먼저 사람이 읽을 수 있는 언어여야 해서 러스트를 골랐다고 말합니다."*(01:49~01:54)
- Lesse: *"picking up another new language isn't insane. You can like relatively quickly figure out some of the gotchas and the ins and the outs."*(02:03~02:09) *"Claude wrote some code and you don't understand it, Claude can explain it to you."*(02:14~02:18)
- 결과(내레이션): *"CPU 사용량은 70%, 메모리는 80% 줄었고 첫 답이 나오기까지 걸리는 시간도 20% 줄었습니다."*(02:28~02:36)

## 3. 다음은 어셈블리? (02:48~03:48)

- 해설: *"원본 그림에서 러스트로 세 줄인 코드가 어셈블리로는 54줄이 됩니다."*(02:56~03:01)
- Lesse: *"we have started to say it on our team in a way that's like becoming less of a joke."*(03:17~03:20) *"we might go a layer deeper in the abstraction stack and go down to assembly and get even more efficient and be okay with the idea that our human team members are not going to be able to like stare at that and know exactly what's going on."*(03:32~03:47)
- 1~2년 뒤를 상상한 말(*"fast forwarding a year or two, or whatever it might be"*(03:24~03:27))이고 계획 발표가 아니다. → [[one-layer-below]]

## 4. 수백 명이 몇 년 걸리던 마이그레이션 (03:48~04:28)

- Boris: *"at a previous big company, I worked on a migration that took, you know, like hundreds of engineers."*(04:03~04:07) *"years later, it's actually still happening."*(04:08~04:09) *"It's like drudgery. Like this is not the fun part."*(04:15~04:17)
- 바뀐 것: *"the migrations are much lower cost and so you use it as a tool even more often"*(04:22~04:25) ⚠️ 회사 이름은 캡션에 없다.

## 5. 거꾸로, Rust를 TypeScript로 (04:28~05:45)

- 구조(내레이션): *"클로드 코드의 몸통은 타입스크립트로 짜여 있고 일부 부품은 러스트로 만들어 붙여 놓았습니다."*(04:30~04:34) *"러스트 부품 안에서는 빨라도 경계를 오가는 데서 시간을 잃었던 거죠."*(04:42~04:47)
- 방법: *"I just had Claude rewrite the Rust code in TypeScript and then I told Claude, just like, keep go optimize it, and like keep going until it's faster than the original Rust."*(04:52~05:00) *"keep like profiling it on real code."*(05:01~05:02)
- 결과: 퍼지 파일 검색(`@` 자동완성)이 *"I think it became also like 80 or 90% faster than Rust code."*(05:13~05:17) *"there's just no way TypeScript will be faster."*(05:22~05:24) 라는 통념이 뒤집힌 사례다.

## 6. 언어는 도구 (05:45~06:38)

- *"this is also essentially zero zero cost now"*(05:56~05:57) — TypeScript → Rust, Python → Rust, *"Bun went from from Zig to Rust."*(06:01~06:02) → [[bun]]
- 다음 단계: *"I think in the future, Claude is just going to decide this should be this language."*(06:08~06:12) *"It's going to constantly be profiling the codebase and seeing how people actually use it."*(06:13~06:16) *"it'll just like migrate it if it needs to."*(06:17~06:19) → [[zero-cost-language-migration]](신규)

## 7. 그럼 좋은 코드는? (06:38~07:49)

- Lesse의 답(내레이션): *"아름다운 코드는 문제를 푸는 가장 단순한 코드라는 겁니다."*(06:47~06:52) *"예외 상황을 다 챙기고 안전하기까지 한 코드요."*(06:52~06:55)
- 보안의 예: *"don't have like sprawling places across your whole codebase where data ultimately gets written to a database."*(07:07~07:13) *"Bring it all into one choke point place where you write to the database, so that you can kind of have these really important invariants that you're solving for at that choke point."*(07:14~07:22)
- 흩어지면: *"you might mess up any given one of those and then your surface area of attack is is larger"*(07:29~07:34)

## 8. 정리 (07:49~08:27)

- *"언어는 클로드가 일에 맞게 골라주는 도구가 되고 개발자에게는 무엇을 얼마나 단순하고 안전하게 만들지 보는 눈이 남습니다."*(08:02~08:10)

## 위키의 읽기

- 두 사례는 *어느 언어가 빠른가* 가 아니라 **어디서 시간을 잃는가** 로 갈린다. API는 언어 자체의 효율이, Claude Code는 언어 사이의 경계가 병목이었다. 그래서 반대 방향의 이전이 모두 이득이 될 수 있었다.
- 비용이 0에 가까워진 것은 **옮기는 일** 이다. 같다는 것을 확인하는 일은 남는다 — API 쪽은 24%에서 99.6%까지 *몇 달* 이 걸렸다. 제목의 *0* 은 Boris의 *essentially zero cost* 에서 왔고 이 검증 기간을 포함한 말인지는 캡션에 없다.
- [[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]](11-28)와 같은 Rust 이전으로 보인다. 그 편의 *CPU 평균 1/3 정도* 는 문맥이 무캡션이라 무엇의 결과인지 단정하지 못했는데, 이 편의 *70% 감소* 와 크기가 맞는다. 팀의 Rust 경험은 그 편이 *거의 없었다*, 이 편은 *anyone* 도 없었다고 한다.
- *사람이 읽을 수 있는 언어여야 해서 Rust* 와 *읽지 못해도 괜찮은 어셈블리* 가 한 사람의 말로 나란히 나온다. 지금의 기준과 1~2년 뒤의 상상이라 모순으로 적지 않는다.

## ⚠️ 유보

- 수치(24% · 99.6% · 70% · 80% · 20% · 54줄)는 내레이션이 결과와 원본 영상의 그림을 옮긴 것이고 원음 발췌에는 없다. 측정 조건도 없다.
- 80~90%는 Boris가 *I think* 를 붙여 말한 기억이고, 한 기능의 사례다.
- 99.6%에서 남은 0.4%를 어떻게 처리했는지는 캡션에 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[katelyn-lesse]] · [[boris-cherny]] · [[lex-fridman]](진행)
- 조직 · 제품 · 도구: [[anthropic]] · [[claude-code]] · [[rust]] · [[bun]]
- 개념: [[zero-cost-language-migration]](신규) · [[shadow-traffic-verification]] · [[legacy-code-modernization]] · [[one-layer-below]]

## References

- 영상: https://www.youtube.com/watch?v=FAKTeeSMiwA (raw: `01.raw/articles/2026-12-22_언어를 바꾸는 비용이 0이 됐다, 개발자가 언어에 매달리지 않아도 되는 이유.md`)
- 설명란 링크(위키 미열람): 원본 *Lex Fridman Podcast #507* `Ghu6Od2nCuA` · 공식 전사 lexfridman.com/boris-cherny-katelyn-lesse-transcript
- 같은 대담의 다른 해설: [[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]] · [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]] · [[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]]
