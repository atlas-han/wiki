---
title: "비용이 0에 가까운 언어 이전 (Zero-Cost Language Migration) — 언어는 다시 고를 수 있는 도구다"
type: concept
category: pattern
tags: [language-migration, rewrite, rust, typescript, python, profiling, coding-agents, claude-code, anthropic]
aliases: [zero cost migration, 언어 마이그레이션 비용 0, language is just a tool, 언어는 도구]
related: [shadow-traffic-verification, legacy-code-modernization, one-layer-below, learning-curve-as-feature, verifiable-goals, model-proof-tests]
first-seen: tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero
sources: [tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]
created: 2026-12-23
updated: 2026-12-23
---

# 비용이 0에 가까운 언어 이전 (Zero-Cost Language Migration)

에이전트가 코드를 옮기는 비용을 크게 낮추면 프로그래밍 언어는 **한 번 정하면 못 바꾸는 결정에서, 측정 결과에 따라 어느 방향으로든 다시 고르는 도구** 가 된다는 주장. [[boris-cherny|Boris Cherny]]와 [[katelyn-lesse|Katelyn Lesse]]가 Lex Fridman Podcast #507에서 한 말이 한국어 해설 [[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]]로 들어왔다. 이름은 위키가 붙였다.

> ⚠️ **해설 전달이다.** 영어 인용은 팟캐스트 원음 발췌, 한국어 인용은 내레이션이다(모두 ko-orig). 위키는 원본(`Ghu6Od2nCuA`)과 전사를 열지 않았다.

## 방향이 반대인 두 사례

| | Claude API | [[claude-code\|Claude Code]]의 퍼지 파일 검색 |
|---|---|---|
| 방향 | Python → [[rust\|Rust]] | Rust → TypeScript |
| 병목 | 규모에 비해 낮은 효율 | 두 언어 사이의 경계를 오가는 비용 |
| 확인 방법 | 두 시스템의 결과 비교(24% → 99.6%) | 실제 코드로 프로파일링, 원래 Rust보다 빨라질 때까지 |
| 결과 | CPU 70% · 메모리 80% · 첫 답까지의 시간 20% 감소 | *80 or 90% faster*(Boris의 기억) |

- 방법: *"I just had Claude rewrite the Rust code in TypeScript and then I told Claude, just like, keep go optimize it, and like keep going until it's faster than the original Rust."*(04:52~05:00)
- 비용: *"this is also essentially zero zero cost now"*(05:56~05:57)
- 그래서 더 자주 쓴다: *"the migrations are much lower cost and so you use it as a tool even more often"*(04:22~04:25)
- 고르는 주체도 넘어간다: *"I think in the future, Claude is just going to decide this should be this language."*(06:08~06:12) *"It's going to constantly be profiling the codebase and seeing how people actually use it."*(06:13~06:16)

## 위키의 읽기

- **싸진 것은 옮기는 일이고, 같다는 것을 확인하는 일은 남는다.** API 쪽은 일치율을 올리는 데 *"몇 달 동안"*(01:42) 걸렸다. 두 사례 모두 기계가 판정할 수 있는 목표(결과 일치 · 원래보다 빠름)가 있었다. → [[shadow-traffic-verification]] · [[verifiable-goals]]
- [[model-proof-tests]]에 적힌 Bun 팀의 판단과 이어진다. 그쪽은 소스 코드를 직접 불러오는 테스트 때문에 Claude Code를 Rust로 옮기지 않았다. 이전 비용이 0에 가깝다는 말은 **언어에 묶이지 않은 검증 수단이 있을 때** 성립한다고 읽을 수 있다.
- [[legacy-code-modernization]]은 현대화가 새 언어로 번역하는 일이 아니라고 한다. 여기서 싸졌다는 것은 그 번역 부분이다. 아무도 이해하지 못하는 요구사항을 되찾는 비용은 이 소스가 다루지 않는다.

## ⚠️ 유보

- 두 사례 모두 Anthropic의 자기 보고이고 측정 조건이 없다. 결과 수치 중 24% · 99.6% · 70% · 80% · 20%는 내레이션에만 있다.
- 실패한 이전, 이전에 든 토큰 비용, 옮긴 뒤의 결함은 소스에 없다.
- 언어를 Claude가 고른다는 것은 전망(*I think in the future*)이다.

## References

- [[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]] · [[boris-cherny]] · [[katelyn-lesse]] · [[rust]] · [[bun]]
