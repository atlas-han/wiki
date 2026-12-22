---
title: "무게를 받치는 주장부터 확인하기 (Load-Bearing Claim Verification) — 출처는 진짜, 숫자는 가짜"
type: concept
category: pattern
tags: [verification, hallucination, citations, fabricated-numbers, source-checking, ai-literacy, knowledge-work]
aliases: [load-bearing claims, 무게를 받치는 주장, 출처는 진짜 숫자는 가짜, 결정이 기대고 있는 주장]
related: [verification-bottleneck, cross-model-prior-intersection, verification-cost-asymmetry, cognitive-offloading]
first-seen: tech-bridge-bri-kopecki-seven-ai-skills-beyond-tools
sources: [tech-bridge-bri-kopecki-seven-ai-skills-beyond-tools]
created: 2026-12-22
updated: 2026-12-22
---

# 무게를 받치는 주장부터 확인하기 (Load-Bearing Claim Verification)

AI가 만든 결과물을 전부 검증할 수 없을 때 **결정이 기대고 있는 주장 — 숫자 · 이름 · 날짜 · 인용 — 부터** 고르고, AI에게 출처를 묻되 **그 출처는 사람이 직접 연다.** 중요한 일이면 **다른 길로 한 번 더**(사람 · 데이터베이스 · 원본 문서) 확인한다. 출처가 *달려 있다* 는 것과 출처가 그 주장을 *받친다* 는 것은 다른 일이다. [[bri-kopecki|Bri Kopecki]]([[ibm|IBM]])가 꼽은 넷째 기술 *결과물 검증* 의 규칙으로, 위키에는 한국어 해설 [[tech-bridge-bri-kopecki-seven-ai-skills-beyond-tools]]로 들어왔다. ⚠️ 이름 *load-bearing claim verification* 은 위키가 붙인 것이다 — 내레이션의 말은 *무게를 받치는 주장부터 확인하라* 다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig(한국어 내레이션) 캡션이다. 화자 원음은 캡션에 없고, 검증 챕터 첫머리(04:12~04:28)는 무캡션이다. 위키는 원본 영상(`q90cWKfItQU`)을 열지 않았다.

## 사례 — 가격 보고서

- *"고객에게 넘길 보고서에 AI가 지원한 숫자가 숨어있었습니다. 출처까지 그럴듯하게 달고요."*(00:00~00:04)[=지어낸]
- *"경쟁사 가격이 하나 적혀 있었는데 숫자도 구체적이고 출처도 달려 있었어요."*(04:31~04:35) *"브리가 출처를 직접 열어보니 출처는 진짜 있었습니다."*(04:36~04:39) *"그런데 그 숫자는 어디에도 없었죠."*(04:40)

## 규칙

- **고르기**: *"그래서 브리는 무게를 받치는 주장부터 확인하라고 합니다."*(04:43~04:45) *"결정이 기대고 있는 주장 말이에요."*(04:47) *"숫자, 이름, 날짜, 인용처럼 회의에서 틀리게 말하면 창피할 것들이죠."*(04:50~04:54)
- **직접 열기**: *"AI에게 출처를 물어보고 그 출처는 내가 직접 엽니다."*(04:55~04:57)
- **다른 길**: *"중요한 일이라면 다른 길로 한 번 더 확인해요."*(04:59~05:01) *"사람에게 묻거나 데이터베이스를 보거나 원본 문서를 보는 거죠."*(05:02~05:04)
- 맺음의 정리: *"처음에 가짜 숫자를 잡아낸 것도 새 도구가 아니었어요. 출처를 여러 본 습관이었죠."*(08:02~08:07)[=열어 본]

## 다음 단계와의 구분

같은 영상은 검증을 *답 하나* 의 일로 한정하고, 여러 답을 맞춰 하나를 만드는 일은 다음 기술 *종합* 으로 넘긴다: *"그런데 검증은 아직 답 하나를 따지는 일입니다. 브리는 그보다 큰 기술이 있다고 말해요."*(05:06~05:11) 종합의 방법은 다른 모델 두 개 + 같은 모델에 말을 바꿔 두 번 묻는 삼각 측량이다 → [[cross-model-prior-intersection]].

## 위키의 읽기

- [[verification-bottleneck]]은 생성량이 검증 능력을 넘는 문제를 코드 쪽에서 본다. 이 규칙은 같은 문제에 **무엇부터** 로 답한다 — 전부가 아니라 결정을 받치는 것부터. 기준이 *틀렸을 때의 대가*(회의에서 창피할 것)라는 점에서 [[verification-cost-asymmetry]]와도 닿는다. ⚠️ 이 연결은 위키의 읽기다.
- 사례의 실패 유형은 *출처 없음* 이 아니라 **출처는 있는데 그 숫자를 받치지 않음** 이다. *출처를 달라* 는 프롬프트만으로는 막지 못한다는 것이 이 사례의 요점이다.

## ⚠️ 유보

- 사례 하나(가격 보고서)와 화자의 권고다. 측정 · 빈도는 없다.
- 영상은 사무직의 보고서 작성을 다룬다. 코드나 에이전트 출력에 그대로 옮길 수 있는지는 소스가 말하지 않는다.

## References

- [[tech-bridge-bri-kopecki-seven-ai-skills-beyond-tools]] · [[bri-kopecki]] · [[ibm]] · [[cross-model-prior-intersection]] · [[verification-bottleneck]]
