---
title: AI가 여는 형식 검증
type: concept
category: technique
tags: [formal-verification, lean, proof, security, navier-stokes, verifiable-code]
related: [executable-standards, verifiable-goals, defense-factory, agent-swarm, verification-bottleneck, ai-vulnerability-discovery, agent-verification-skill, reward-hacking, post-quantum-transition, property-based-testing, agent-drivable-app]
first-seen: tech-bridge-brockman-agi-era-defender-window
sources: [tech-bridge-brockman-agi-era-defender-window, tech-bridge-altman-benioff-dreamforce, tech-bridge-lauren-tan-2000-prs, tech-bridge-altman-devday-dots, tech-bridge-kent-beck-craft-augmented-development, tech-bridge-lex-fridman-mathematicians-advice-ai-era, tech-bridge-lauren-tan-all-code-is-slop, tech-bridge-zechner-ronacher-verification-is-overrated, tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap, tech-bridge-addy-osmani-testing-for-coding-agents, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]
created: 2026-09-20
updated: 2026-12-22
---

# AI가 여는 형식 검증

**형식 검증(formal verification)이 실패한 이유가 사람에게 다루기 어려웠기 때문이라면, 정리 증명을 하는 모델이 그 제약을 푼다는 주장.** [[greg-brockman|Greg Brockman]]과 진행자가 [[tech-bridge-brockman-agi-era-defender-window]]에서 주고받는다.

> 예를 들어 **AI로 가능해지는, 모든 소프트웨어를 형식적으로 검증한다(formally verifying)는 아이디어**도 있죠. — 네, 그건 늘 우리가 가졌던 꿈이었습니다. **형식 언어들이 있었지만 결코 제대로 뜨지 못했죠.** — 맞습니다, 그건 **사람에게는 그냥 다루기 어렵기(intractable) 때문**입니다. **그런데 우리에겐 이 미친 수학 문제들을 푸는 AI들이 있습니다.** (14:47~15:03)

**진단이 명확하다** — 형식 검증은 **틀려서가 아니라 인간의 처리량 때문에** 실패했다.

## 근거 — 이미 한 번 했다

> **나비에-스토크스 문제에 대해 알아야 할 것 중 하나는 우리가 그것을 형식화했다는 겁니다 — Lean으로 형식화했습니다.** — **그럼 AI들이 검증 가능한 코드를 쓸 수 있겠군요.** — **쓸 수 있습니다.** (15:03~15:22)

**주장이 아니라 사례에 붙어 있다는 것이 이 개념의 값이다.** 1만 개의 에이전트가 푼 결과가 **Lean 형식화**로 남았다(→ [[agent-swarm]]).

> ⚠️ **그러나 "형식화했다"와 "AI가 검증 가능한 코드를 쓸 수 있다"는 다른 주장이고, 후자는 *"쓸 수 있습니다"* 한 마디가 전부다.** 사례·규모·실패율·검증된 코드의 종류가 **전혀 없다.** 수학 정리의 형식화에서 **일반 소프트웨어의 명세 작성**으로 가는 간극을 소스가 다루지 않는다.

## 이 위키에서의 좌표

| 페이지 | 검증을 누가 쓰고 누가 확인하나 |
|---|---|
| [[executable-standards]] | **사람**이 실행 가능한 형태로 규범을 적는다 |
| [[verifiable-goals]] | **사람**이 검증 가능한 목표를 정의한다 |
| **이 페이지** | **기계가 쓰고 기계가 확인한다** |

**이 위키가 검증을 다뤄 온 방식의 마지막 칸이다.** [[verification-bottleneck]]은 *사람의 검증 처리량이 병목* 이라고 했고, [[embedded-external-evaluators]](09-16)는 그 병목을 **의도한 제어 장치**로 삼자고 했다. **이 페이지는 그 병목 자체를 제거하려 한다** — 그리고 그것이 [[embedded-external-evaluators]]와 **정면으로 반대 방향**이다.

[[defense-factory]]의 마지막 단계(validate)가 자동일 수 있는 근거이기도 하다.

## ⚠️ 유보

- **"쓸 수 있습니다" 외에 아무 증거가 없다.**
- **명세를 누가 쓰는가**가 다뤄지지 않는다 — 형식 검증의 고전적 난점은 증명이 아니라 **무엇을 증명할지 적는 것**인데, 소스가 이 문제를 언급조차 하지 않는다.
- **비용**(형식화에 드는 컴퓨트)이 없다.

## References

- [[tech-bridge-brockman-agi-era-defender-window]] — first-seen
- [[greg-brockman]] · [[openai]]
- 관련: [[executable-standards]] · [[verifiable-goals]] · [[defense-factory]] · [[agent-swarm]] · [[verification-bottleneck]] · [[embedded-external-evaluators]] · [[ai-vulnerability-discovery]]

## CEO의 서술 — "7대 난제 중 하나" (2026-09-23 · [[tech-bridge-altman-benioff-dreamforce]])

[[sam-altman|Altman]]: *"올여름, 저희는 수학에서 가장 풀리지 않은 7대 난제 중 하나를 증명할 수 있는 모델을 개발했습니다"*(13:38~13:47), 그리고 서두에서 *"밀레니엄 프라이즈 문제까지 증명할 수 있는 모델"*(02:30). **나비에-스토크스(밀레니엄 문제 중 하나)에 대한 09-20 [[greg-brockman|Brockman]]의 서술과 같은 사건으로 보인다** — ⚠️ Altman은 **어느 문제인지 말하지 않고 Lean 형식화도 언급하지 않는다.** 이 위키는 같은 사건으로 **추정만** 한다.

**2026-10-09 보강 ([[tech-bridge-altman-devday-dots]]).** DevDay 대담에서 진행자가 **나비에-스토크스를 이름으로** 꺼내고(01:56~01:59), Altman(⚠️ 문맥 판독)이 *"10,000 agents worked super hard for 4 days"* 로 받는다(02:03~02:09) — 09-20 Brockman의 *1만 개 에이전트·나비에-스토크스* 와 09-23 Altman의 *"7대 난제 중 하나"* 가 **한 대화 안에서 이어졌다.** 같은 사건이라는 추정이 강해졌지만 ⚠️ **Altman이 직접 문제 이름을 말한 것은 아니고, Lean 형식화는 여전히 Brockman 편에만 있다.**

## 실무자의 위치 — "스펙트럼의 먼 끝, 여전히 열린 문제" (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

[[lauren-tan]]이 에이전트 검증을 **스펙트럼**으로 놓으며:

> **반대쪽 끝은 훨씬 훨씬 어렵고 여전히 열린 문제**인데, **형식 검증**입니다. **형식 기법이나 Lean, TLA+ 같은 언어**에 기대서 **비즈니스 로직 불변식이 항상 참인지 확인**하고 (…) 하지만 **형식 기법을 돌릴 능력이 없더라도 — 실제로 그런 사람은 아주 적습니다 — 검증 스킬만으로도 아주 멀리 갈 수 있습니다.** (07:44~08:37)

이 페이지의 CEO 서술(Brockman·Altman — *모델이 형식 검증의 제약을 푼다*)과 **온도가 다르다.** 앞의 둘이 **수학 난제의 증명**을 말했다면, 이쪽은 **애플리케이션의 비즈니스 불변식**을 말하고, 결론은 **"아직 없어도 된다"** 다. 싼 쪽 끝은 [[agent-verification-skill]]. ⚠️ 한 문단의 언급이고 사례·도구 경험은 없다.

## 써 본 사람의 두 한계 — 원샷성과 명세–구현 간극 (2026-10-09 · [[tech-bridge-kent-beck-craft-augmented-development]])

[[kent-beck|Kent Beck]](정확성 증명 과목 조교 출신)은 1년 전 Lean을 지니(AI)와 써 봤다(37:31~37:46). 이 페이지의 *"사람에게 다루기 어려워서 실패했다"* 진단과 달리, AI를 붙여도 남는 **구조적 한계 두 가지**를 든다.

1. **원샷성** — *"it's still feels like a oneshot process"*(37:54~38:00). 요소 하나를 바꾸면 되감아야 하고 *"even if it's faster because I have the genie helping, it's still a drag on my ability to change"*(38:16~38:27).
2. **명세–구현 간극** — *"there's still a gap between this mathematical model and implementation"*(38:40~38:45), *"I don't know how to how to bridge that"*(39:07~39:11), *"hasn't been fully bridged"*(40:15~40:19).

대신 *"low defect densities with a combination of examples, automated tests, carefully chosen, and foolproofing uh of the design"*(40:25~40:38) — 단 지니는 *"doesn't want to foolproof the design"*(40:51~40:55).

> ⚠️ **Contradiction(관점).** Brockman 쪽(처리량 문제 → AI가 푼다) vs Beck(구조 문제 → AI로도 남는다). Lauren Tan의 *"여전히 열린 문제"* 와 같은 편. 청중 질문(36:46)에 대한 즉답이며 사례·측정은 없다.

## 받는 쪽의 반응 — 수학자들의 *긴급 방송* (2026-11-16 · [[tech-bridge-lex-fridman-mathematicians-advice-ai-era]])

이 페이지의 Navier-Stokes 줄기는 지금까지 *주장하는 쪽*(OpenAI · Altman)의 진술이었다. [[lex-fridman|Lex Fridman]] Podcast #503 해설은 받는 쪽을 처음 준다: 지난 몇 주 새 기계가 나비에-스토크스 방정식 · Unique Games 추측 · 다른 결과 수백 개를 *풀었다고 주장* 했고, 방송도 *풀었다가 아니라 주장했다* 고 표현한다. Lex가 읽은 Terence Tao의 글은 *끔찍하다* 로 시작한다 — 대학원생 · 박사후 연구원이 몇 년씩 파던 문제들이 발표 한 번에 흩어졌다. [[ankur-moitra|Moitra]]: 성공의 공식이 창 밖으로 던져졌다. ⚠️ 위 OpenAI 주장과 같은 사건인지 해설은 밝히지 않는다(추정). 전사본 미열람.

## 제품 팀이 실제로 쓰기 시작했다 — TLA+ · Lean, *아직 실험 중* (2026-11-17 · [[tech-bridge-lauren-tan-all-code-is-slop]])

09-26에 *스펙트럼의 먼 끝, 여전히 열린 문제* 라고 하던 [[lauren-tan|Lauren Tan]]이 11월 발표(한국어 해설)에서는 쓰는 자리를 말한다: 여러 기기에 걸친 알림 같은 주요 흐름은 **TLA+로 모델 검사**, 직접 만든 가상화 라이브러리의 알고리즘은 **Lean으로 증명**(화면이 깜빡이거나 떨리지 않는지). 버그를 꽤 찾았지만 *"아직 실험 중이라고 선을 긋습니다"*(08:03~08:05). ⚠️ 해설 전달이고 찾은 버그의 수 · 종류는 없다.

## 2026-11-21 — 증명해 본 사람의 회고: *하고 나서 왜 했나 싶었다* ([[tech-bridge-zechner-ronacher-verification-is-overrated]])

[[armin-ronacher|Armin Ronacher]]가 [[pi-coding-agent|Pi]]의 일부를 Lean으로 증명해 본 경험(한국어 해설의 전달, ASR *린이라는 증명도 고로*).

- *"린이라는 증명도 고로 파이의 일부를 증명했는데 하고 나서 왜 했나 싶었다고요."*(07:42~07:46)[=Lean이라는 증명 도구로]
- 이유: *"결국 에이전트가 참고할 산출물이 하나 더 늘었을 뿐 에이전트를 근본적으로 묶지는 못했다는 겁니다."*(07:47~07:51)
- 같은 자리에서 [[mario-zechner|Mario Zechner]]가 짚은 단위의 문제: *"순수 함수 하나는 쉽게 검증한다. 하지만 모듈 하나하나가 검증됐다고 그 조합까지 검증된 건 아니다."*(07:55~07:59)

위 [[lauren-tan|Lauren Tan]] 절의 *아직 실험 중* 보다 한 걸음 더 비관적인 실무자 보고다. ⚠️ 무엇을 증명했는지는 *파이의 일부* 뿐이고 Ronacher의 원음은 캡션에 없다. 사례 하나.

## 2026-12-22 — 같은 능력의 다른 면: 길어도 되고 못생겨도 되는 증명, 그리고 암호 ([[tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 발췌 자리 열네 곳 약 4분 18초 — 영상의 41%가 무캡션).

- *"올트먼은 린이라는 걸 예로 듭니다. 린은 증명이 맞는지 컴퓨터가 한 줄씩 검사해 주는 언어예요."*(01:17~01:22)[=Lean] ⚠️ 예의 내용(01:25~01:33)은 무캡션.
- *"사람은 25만 쪽 짜리 증명을 쓸 일이 없었다고요."*(01:13~01:15)(Horowitz) *"사람의 증명은 짧고 아름다워야 했지만 기계에게는 그런 제약이 없고요. 길어도 되고 못생겨도 됩니다."*(01:36~01:40) *"맞기만 하면 되니까요."*(01:42)
- 그 결과: *"자물쇠의 안전이 사람 머리의 한계에 기대고 있었던 셈입니다. 그 한계를 AI가 넘기 시작했고요."*(02:11~02:15) → [[post-quantum-transition]](신규)

이 페이지가 다뤄 온 *검사기가 맞는지 확인해 주니 길고 못생긴 증명도 된다* 는 흐름이, 여기서는 **어려운 수학 문제에 기대던 암호** 를 흔드는 쪽으로 이어진다. ⚠️ 25만 쪽 증명이 무엇인지는 캡션에 없다.

## 2026-12-20 — 두 번 청구와 TLA+: *검사를 통과한 건 설계까지* ([[tech-bridge-addy-osmani-testing-for-coding-agents]])

[[addy-osmani|Addy Osmani]]의 X 글 *Testing for coding agents* 의 한국어 해설(내레이션 전달, 글 미열람). 결제 일을 나눠 맡은 직원 비유 — 시간이 지나면 다른 직원이 넘겨받게 했는데 첫 직원이 그냥 느렸던 경우.

- *"일어나는 순서가 문제니까요. 그래서 코드를 짜기 전에 주문서를 주고받는 규칙을 먼저 적습니다. 이때 쓰는 언어가 TLA+입니다."*(06:19~06:28)
- *"이렇게 적어놓은 설계안에서 가능한 순서를 검사 도구가 하나하나 따져봅니다. 돈을 두 번 받는 순서가 나오면 알려주죠."*(06:29~06:35) 고침: 주문서마다 번호, 예전 번호를 들고 오면 거절.
- **한계**: *"다만 검사를 통과한 건 설계까지입니다. 실제 프로그램이 그 번호를 제대로 확인하는지는 따로 검사해야 합니다. 애초에 설계에 빠진 규칙이 있을 수도 있고요."*(06:47~06:54)
- **범위**: *"오스만도 대부분의 앱에 이 정도까진 필요하진 않다고 합니다."*(06:54~06:58) *"결제처럼 한 번 잘못되면 대가가 큰 곳에서 고려할 만하죠."*(06:59~07:01)

11-17(Lauren Tan — 실험 중) · 11-21(Zechner · Ronacher — 하고 나서 왜 했나)에 이어 세 번째 실무자 쪽 서술이고, 셋 다 **좁은 곳에만** 쓰라는 쪽이다. 이 판본은 *설계와 구현 사이의 간극* 을 명시한다. ⚠️ 모델이 TLA+ 명세를 쓰는지 사람이 쓰는지는 캡션에 없다.

## 2026-12-22 — 36판이 놓친 3초 버그를 TLA+ 18줄이 찾다 ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

[[addy-osmani|Addy Osmani]]의 X 글 해설. 한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- 버그: *"49만 점을 넘겼는데 최고 기록은 0점이 된 겁니다."*(03:55~03:59) *"그 3초 사이에 일시 정지를 누르고 다시 시작하면 점수는 저장되기 전에 사라집니다."*(04:05~04:09)
- 왜 실행으로 못 찾았나: *"기계는 조급해하지 않거든요. 축하 장면을 못 참고 재시작을 누르는 건 사람입니다."*(04:13~04:16)
- TLA+: *"일이 벌어질 수 있는 순서를 하나도 빼놓지 않고 따져봅니다."*(04:21~04:22) *"배우기 어려워 엄두를 못 내던 도구인데 이제는 클로드에게 써달라고 하면 됩니다."*(04:25~04:28) *"18줄짜리 모형에 규칙을 하나 넣었습니다. 끝낸 판은 반드시 기록된다."*(04:30~04:34) *"규칙은 네 단계만에 깨졌습니다."*(04:35)
- 단서: *"다만 검사한 건 진짜 코드가 아니라 모형입니다. 그래서 그는 규칙을 직접 읽고 실제로 재현해 보이라고 요구합니다."*(04:41~04:48)

모형 검사를 **실행 기반 검증이 못 닿는 순서 버그** 에 쓰고, 결과를 브라우저 재현으로 다시 확인한다. 사람의 몫은 규칙(불변식)을 읽는 것이다. 가벼운 대안으로 속성 테스트를 든다 → [[property-based-testing]]
