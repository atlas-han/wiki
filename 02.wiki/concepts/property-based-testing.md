---
title: "속성 기반 테스트 (Property-Based Testing) — 지켜야 할 규칙을 주면 도구가 입력을 만들고 반례를 줄인다"
type: concept
category: technique
tags: [testing, property-based-testing, invariants, shrinking, fuzzing, coding-agents, edge-cases]
aliases: [property-based testing, 속성 기반 테스트, PBT, 불변식 테스트]
related: [agent-runnable-tests, model-proof-tests, ai-formal-verification]
first-seen: tech-bridge-addy-osmani-testing-for-coding-agents
sources: [tech-bridge-addy-osmani-testing-for-coding-agents, tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]
created: 2026-12-22
updated: 2026-12-22
---

# 속성 기반 테스트 (Property-Based Testing)

예시 입력과 기대값을 하나하나 적는 대신 **어떤 입력에서도 꼭 지켜야 할 규칙(속성)** 을 적어 두면, 검사 도구가 입력을 이리저리 만들어 규칙을 깨는 경우를 찾고, 찾으면 **그 실수를 재현하는 가장 간단한 경우까지 줄여** 보여 준다. 위키에는 [[addy-osmani|Addy Osmani]]의 X 글 *Testing for coding agents* 의 한국어 해설 [[tech-bridge-addy-osmani-testing-for-coding-agents]]로 들어왔다 — 코딩 에이전트와 쓸 때의 까닭과 함정이 함께 나온다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig(한국어 내레이션)가 글을 옮기고 풀어 쓴 말이다. 도구 이름(Hypothesis · fast-check 등)은 캡션에 없다. 위키는 원문 X 글을 열지 않았다.

## 소스의 예 — 빈 장바구니에 쿠폰

- 떠올리지 못한 경우: *"아예 물건을 하나도 담지 않고 쿠폰부터 쓰는 손님도 있을 수 있습니다."*(04:44~04:48)
- 규칙: *"이럴 땐 꼭 지켜야 할 규칙을 적어봅니다. 결제 금액은 절대 마이너스가 될 수 없다."*(04:51~04:56) *"이 규칙을 검사 도구에 넣어주면 도구가 직접 이런저런 장바구니를 만들어서 쿠폰을 적용해 봅니다."*(04:56~05:03) *"이걸 속성 기반 테스트라고 합니다."*(05:05)
- 에이전트와 쓸 때의 까닭: *"어떤 문제가 나올지 AI도 미리 모르니까 정해진 답만 써 놓긴 어렵겠죠."*(05:07~05:11)
- **줄이기**: *"잘못된 계산을 발견하면 그 실수를 다시 볼 수 있는 가장 간단한 경우까지 줄여줍니다."*(05:11~05:17) *"빈 장바구니에 1센트짜리 쿠폰 한 장. 이것만 있으면 AI도 같은 오류를 볼 수 있습니다."*(05:18~05:25)

## 함정 — 규칙 하나는 뚫린다

- *"그런데 뭘 사든 결제 금액을 무조건 0으로 돌려줘도 이 검사를 통과합니다."*(05:25~05:30) *"공짜로 다 퍼줘도 마이너스는 아니니까요."*(05:31~05:33)
- 둘째 규칙: *"쿠폰이 없을 때는 물건마다 가격에 수량을 곱해서 모두 더한 값과 결제 금액이 같아야 한다는 겁니다."*(05:38~05:43)
- 고르는 사람: *"AI한테 이런 규칙을 몇 가지 제안해 달라고 해도 좋습니다. 그중 우리 가게에 맞는 걸 고르는 건 사장님 몫이죠."*(05:45~05:51)

## 위키의 읽기

- *0원으로 돌려줘도 통과* 는 에이전트가 테스트를 맞추려 할 때 실제로 갈 수 있는 길이다 — 규칙이 **하한만** 막으면 퇴화한 구현이 통과한다. 규칙을 *정확성을 고정하는 것* 과 *경계를 막는 것* 으로 짝지어 적는 습관이 요점이다. [[model-proof-tests]]가 말하는 *정답이 따로 있는* 테스트(퍼저 · 기존 구현과 비교)와 같은 계열이고, 줄이기(shrinking)는 [[agent-runnable-tests]]의 *어긋난 값을 말하는 실패* 를 입력 쪽에서 해 준다. ⚠️ 이 연결은 위키의 읽기다.
- 같은 글은 순서 문제(두 번 청구)에는 이것 대신 설계를 [[ai-formal-verification|TLA+]]로 적어 검사하라고 한다 — 입력 공간이 아니라 **일어나는 순서** 가 문제일 때다.

## ⚠️ 유보

- 이 위키의 첫 소스이고 예시 하나다. 도구 · 설정 · 비용은 캡션에 없다.

## References

- [[tech-bridge-addy-osmani-testing-for-coding-agents]] · [[addy-osmani]] · [[agent-runnable-tests]] · [[model-proof-tests]]

## 2026-12-22 — 에이전트가 다 눌러볼 수 없으니 규칙만 정한다 ([[tech-bridge-lauren-tan-dont-build-factory-yet]])

[[lauren-tan|Lauren Tan]] × [[matt-palmer|Matt Palmer]] 대담 해설(한국어 내레이션 부분). 대담 원음 발췌가 ko-orig에 잡혀 있으나 이 대목은 내레이션이다.

- *"그래도 에이전트가 모든 경우를 다 눌러볼 수는 없습니다. 그래서 속성 기반 테스트를 했습니다."*(06:50~06:53)
- *"글자를 넣으면 무조건 글자가 나와야 한다 같은 규칙만 정해두면 수천, 수백만 개의 입력을 알아서 던져봅니다."*(06:55~07:02)
- 화면 쪽: *"NTCs의 본바디라는 도구는 이걸 화면에서 합니다. 아무데나 누르고 마구 치고 단축키를 전부 눌러봅니다."*(07:03~07:08) ⚠️ 도구 이름은 판독하지 못했다.

에이전트 퍼징(VM에서 프로덕션 빌드를 두드리기)의 빈틈을 메우는 자리로 놓였다 — 〔Lauren Tan〕 *"But I've been thinking like given enough tokens, all bugs are shallow."*(07:20~07:22) ⚠️ *했습니다* 의 주어(누가 했는지)는 캡션에 없다. → [[agent-visual-qa]]

## 2026-12-22 — TLA+가 부담스러우면: 안 깨질 것 같은 문장 하나 ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

[[addy-osmani|Addy Osmani]]의 X 글 해설. 한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- *"이게 부담스러우면 절대 안 깨질 것 같은 문장을 하나 적고 입력을 수천 개 만들어 깨보게 하면 됩니다. 속성 테스트라고 부르는 방법입니다."*(04:49~04:56)

모형 검사(TLA+ — *끝낸 판은 반드시 기록된다*)의 **가벼운 대체** 로 놓였다. 같은 규칙 한 문장을 모형 대신 실제 코드에 수천 개 입력으로 던지는 셈이다(위키의 읽기). → [[ai-formal-verification]]

## 2026-12-21 — 엔지니어가 정하는 것: 엣지 케이스 · 불변식 · 시스템의 성질 (Boris Cherny · [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 무캡션 없음 — 영어 인용은 en-orig의 원음 자리, ko-orig도 같은 영어를 잡았다. 화자 표시는 없어 문맥으로 정했다).

- *"So the engineers are more specifying the different edge cases"*(08:04~08:06) *"what are the edge cases that should be considered, what are the invariants"*(08:10~08:14) — 맞장구 *"Yeah, like the properties."*(08:15)
- *"Like we've gone up another level."*(08:17) *"Then we went to like source code and then we went to agents and now we're thinking about what are the properties of the system the agent should build."*(08:19~08:26)
- 해설: *"시스템이 꼭 지켜야 할 조건을 지키는지만 확인되면 한 줄씩 읽을 필요가 없니까요."*(07:53~07:57)[=없으니까요]
- ⚠️ 이 편은 테스트 기법을 말하지 않는다 — *invariants · properties* 라는 낱말이 겹쳐 이 페이지에 붙였다(위키의 판단).
