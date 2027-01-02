---
title: AI 슬롭 (AI Slop)
type: concept
category: theory
tags: [ai-slop, design, quality, homogenization, generation, taste]
aliases: [slop, 슬롭, AI slop]
related: [taste-vs-judgment, slop-probes, intentional-out-of-distribution, structured-brand-context, no-one-shot-design, signal-layer, generator-evaluator-pattern, cognitive-offloading, adjective-verb-steering, agent-state-machine, human-provenance-value, slopcodebench, compressed-review-surface, high-agency, no-ai-slop-manifesto, generator-discriminator-gap, plausible-review-findings, delusional-prompts, default-convergence]
first-seen: tech-bridge-taste-labs-measuring-slop
sources: [tech-bridge-taste-labs-measuring-slop, tech-bridge-impeccable-design-steering, tech-bridge-lauren-tan-trusting-agents, tech-bridge-ambitious-software-agent-era, tech-bridge-one-designer-plus-ai, tech-bridge-brockman-agi-era-defender-window, tech-bridge-skill-engineering-dark-arts, tech-bridge-conductor-orchestras-not-factories, tech-bridge-death-of-code-review, tech-bridge-goodbye-slop-state-machines, tech-bridge-hassabis-fry-creativity-future, tech-bridge-sentry-stop-prompting-codify-linters, tech-bridge-horthy-state-of-software-factory, tech-bridge-g2i-generation-cheap-evaluation-expensive, tech-bridge-peter-steinberger-2027-developer, tech-bridge-theo-coding-is-gardening, tech-bridge-lauren-tan-all-code-is-slop, tech-bridge-dex-horthy-twelve-rules-no-slop-factory, tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code, tech-bridge-kent-c-dodds-closing-the-agentic-loop, tech-bridge-theo-dont-use-gpt-6-2-for-code-review, tech-bridge-theo-prompts-should-feel-delusional, tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app, tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]
created: 2026-09-12
updated: 2027-01-02
---

# AI 슬롭

**생성 비용이 0에 가까워지면서 쏟아지는, 반복적이고 맥락에 맞지 않고 의도가 없는 산출물.** 이 위키는 이 말을 [[anthropic-harness-design-long-running-apps]]의 평가 기준(*"AI slop 패턴 페널티"*)과 [[tech-bridge-figma-coding-agents]]의 *"sloppy한 글"* 에서 언급만 해 왔고, 2026-09-11 업로드 두 편([[tech-bridge-taste-labs-measuring-slop]]·[[tech-bridge-impeccable-design-steering]])이 처음으로 **정의**를 준다.

## 왜 정의할 수 있는가 — 훌륭함과의 비대칭

> **무엇이 훌륭한지 정의하기는 때로 어렵지만, 무엇이 슬롭인지 정의하기는 꽤 쉽습니다 — 대부분의 사람이 동의한다는 의미에서.** — [[thais-castello-branco]] (03:06~03:12)

수학에서는 *훌륭함 = 정확함* 이지만 디자인·글쓰기에서는 훌륭함이 *고유함·다름·주의를 끎·정성·진정성* 의 조합이라 전문가도 갈린다. 반면 그 **부재**는 모두가 알아본다 — *"반복, 그리고 영혼 없음(soullessness)의 느낌은 지금 AI를 쓰면서 우리 모두가 느끼는 것."* 이 비대칭이 [[slop-probes|측정]]의 근거다.

## 세 가지 특징 (Taste Labs)

| 특징 | 내용 | 처방 (같은 소스) |
|---|---|---|
| **반복(repetition)** | 같은 것을 수없이 본다 | [[intentional-out-of-distribution\|의도적 분포 이탈]] |
| **적합성 부족(lack of fit)** | *"애완동물 가게 웹사이트와 금융 회사 웹사이트가 수렴해서 똑같아 보인다"* — 특정 맥락·시점·사람에게 옳게 느껴지는 능력의 부재 | [[structured-brand-context\|브랜드를 구조화된 컨텍스트로]] |
| **낮은 의도(low intent)** | 원샷 프롬프트 + *"시스템에 빠진 **의도 해석** 조각"* | 판단·검증 게이트 ([[slop-probes]]) · [[fuzzy-intent-discovery]] |

세 특징 중 둘은 서로 묶인다 — 반복이 있으면 적합성이 없다(정성껏 만들었다면 수렴하지 않았을 것).

## 슬롭은 AI 이전부터 있었다 — AI는 가속기

> AI가 등장하기 전에도 인터넷에서 **일종의 붕괴(collapse)** 가 이미 나타나고 있었습니다 — 더 동질적이 되고, 더 비슷한 색상 팔레트, 더 비슷한 레이아웃. (…) 하지만 AI와 함께 이 반복이 훨씬 더 많이, 그리고 거의 **맥락과 무관하게** 나타났습니다. (06:53~07:22)

⚠️ 근거는 Taste Labs의 *10년치 웹사이트 200만 개 + 합성 AI 사이트* 분석이며 **수치가 없다.** 다만 [[signal-layer]]의 [[lena-hall|Lena Hall]]이 *"AI는 수렴 기계 — 모두가 같은 질문을 하기 때문에 모두에게 똑같은 답을 준다"* 라고 한 것과 독립적으로 같은 관찰이다. 원인의 층이 다르다 — Hall은 *질문의 동일성*, Thais는 *기성 모델이 평균으로 무너지는(collapse with the mean) 경향*.

## 슬롭은 움직이는 표적 (Impeccable)

> **대부분의 프론티어 모델에는 더 이상 보라색 그라데이션이 없습니다.** (…) 하지만 **이것도 슬롭**입니다. **움직이는 표적**일 뿐이에요. — [[paul-bakaus]] (05:09~05:26)

| 시기 | 슬롭의 모습 (Paul의 관찰) |
|---|---|
| ~2022 | **보라색 그라데이션**, 전형적 AI 패턴 |
| 2026 | **"Claude 베이지"** — Instrument Serif 서체, 이탤릭. *"꼭 나쁜 디자인은 아니다. 그냥 전부 그렇게 생겼을 뿐"* |

그리고 세부의 흔적(tell) — **섹션 번호**(*"GPT가 아주 좋아하고 Claude도 좋아한다"*). 이 관찰이 이 위키의 [[generator-evaluator-pattern]]에 직접 걸린다: [[anthropic-harness-design-long-running-apps]]의 originality 기준이 페널티로 명시한 *"purple gradients over white cards"* 는 Paul에 따르면 **이미 낡은 예**다. → **고정된 슬롭 목록은 낡는다.** 채점 기준에 시간 축이 있다는 뜻이고, [[harness-pruning]]이 하네스 기능에 대해 말한 것이 **평가 기준에도** 적용된다. ⚠️ 위키의 정리.

## 슬롭 = 결정의 부재

Paul의 정의는 Thais의 *낮은 의도* 를 한 문장으로 압축한다.

> 빠르게 바이브 코딩된 페이지 — **아무도 아무것도 결정하지 않았습니다.** 그냥 원샷한 거예요. (…) **유능해 보일지 몰라도 완전히 비어 있습니다.** (07:43~07:55)

두 소스가 서로 모른 채 같은 자리에 닿는다 — 슬롭은 **품질이 낮은 것**이 아니라(*"유능해 보일지 몰라도"*, *"꼭 나쁜 디자인은 아니다"*) **의도·결정·맥락이 없는 것**이다. 이것이 [[decision-quality]]([[ibm]])의 *"구현 품질은 쉬워지고 결정 품질이 차별화"* 의 디자인 판이다.

## 비용 구조 — 생성은 0, 안목은 평생

> 갑자기 **생성 비용이 사실상 0으로** 갑니다. 그런데 평균적인 사람은 자기 취향을 갈고닦지 않았죠. (03:35~03:41)

그리고 *"모두가 취향을 갖는 것"* 은 비현실적이니(디자이너는 평생 걸린다) 처방은 **바닥의 기준을 올리는 것**이다 — → [[taste-vs-judgment]]. 이것이 [[cognitive-offloading]]([[andrew-ng]])의 우려와 만나는 자리다 — 생성이 무료가 되면 판단을 기를 동기도 사라진다.

## 처방의 두 층

| 층 | Taste Labs | Impeccable |
|---|---|---|
| 모델 층 | post-training 데이터·환경 (프론티어 랩과) | — |
| **추론 시점** | 창의성 API · Brand API · 프로브 게이트 | 형용사·동사 조향 · **auto 없음** |
| 사람의 자리 | **판단**(*"그 어느 때보다 가치 있다"*) | **조향**(*"결정하는 것이 요점"*) |

둘 다 *"모델만 좋아지면 된다"* 를 거부한다 — Thais: *"모델만 더 좋게 만들고 이걸 무시하면 슬롭은 계속 존재할 것"*, Paul: *"디자인을 원샷하는 도구가 될 일은 결코 없다."* [[sutton-bitter-lesson]]의 반례 표에 **추론 시점의 사용자 상호작용**이라는 축을 더한다.

## ⚠️ 미해결

- **측정치 없음** — 200만 사이트 분석의 수치, 프로브 정확도, Impeccable 전후 비교 모두 없다.
- 두 소스 모두 **당사자**(평가·데이터 판매자 / 도구 제작자)이고 서로를 모른다.
- *슬롭* 이라는 말 자체의 범위 — Thais는 디자인·글쓰기, Paul은 웹 디자인. 코드의 슬롭은 어느 소스도 다루지 않는다.

## "AI 슬롭 이전에 인간 슬롭이 있었다" (2026-09-12 Lauren Tan 편)

[[tech-bridge-lauren-tan-trusting-agents]]가 슬롭을 **AI 고유 현상이 아니라 가드레일 부재의 함수**로 재정의한다.

> **Meta에는 정말 훌륭한 엔지니어가 많지만 — 놀라실 텐데 코드 품질이 그렇게 좋지는 않습니다.** 그래서 저는 자주 농담합니다 — **AI 슬롭 이전에 인간 슬롭이 있었다**고요.

09-12에 세운 *슬롭 = 결정의 부재* 와 **같은 결론에 다른 경로**로 도달한다. 대기업 인프라가 *가장 능력이 부족한 엔지니어* 를 위해 지어졌다는 관찰이 이어지고, 그래서 **그 인프라가 이미 에이전트 친화적**이라는 뒤집기가 나온다. → [[greenfield-vs-brownfield-agent-risk]]

코드베이스 전체가 슬롭이 된 상태에는 이름이 붙는다 — [[organic-architecture]](*"가드레일이 전혀 없어서 에이전트가 가장 편리한 방법으로 풀어 버리고, 시간이 지나면 여러분이 이해하지 못하는 코드베이스가 통제 불능으로 번져 나갑니다"*).

> **ASR 주의**: 이 소스의 en-orig는 *slop* 을 **"sloth"**(나태)로 잘못 듣고 ko가 **"게으름"** 으로 직역한다. 09-12에 기록한 *slop* 의 여섯 갈래에 **일곱 번째**가 추가된다(*"slop artist"* → *"엉성한 사람"* 도 같은 편에 있다).


## 2026-09-15 — 세 번째 축: 예방

[[tech-bridge-one-designer-plus-ai]]의 [[vincent-wendy|Vincent Wendy]]가 슬롭을 **정의의 부재**로 놓는다.

> **Claude든 다른 어떤 LLM이든 아무 폰트 크기나 던지기를 좋아합니다. 우리가 정의해 두지 않으면 그냥 슬롭을 내놓습니다.**

이로써 이 위키의 슬롭 논의가 셋이 된다.

| 소스 | 처방 | 시점 |
|---|---|---|
| [[taste-labs]] | **측정한다** ([[slop-probes]]) | 사후 |
| [[impeccable]] | **조향한다** ([[adjective-verb-steering]]) | 생성 중 |
| [[vincent-wendy]] | **예방한다** ([[design-system-as-agent-context]]) | 생성 전 |

셋은 경쟁하지 않고 **정의 → 조향 → 측정** 순서로 붙는다. Thais의 *"슬롭 = 결정의 부재"* 와 Vincent의 *"정의해 두지 않은 자리에서 슬롭이 나온다"* 는 **같은 명제의 진단과 처방**이다.

> ⚠️ 이 소스의 ko 자막에서 *slop* 이 또 **"기울기"** 로 옮겨졌다 — 2026-09-12에 기록한 여섯 갈래 중 하나가 **다른 소스에서 재발**했다.

## References

- [[tech-bridge-taste-labs-measuring-slop]] (first-seen) · [[thais-castello-branco]] · [[taste-labs]]
- [[tech-bridge-impeccable-design-steering]] · [[paul-bakaus]] · [[impeccable]]
- 관련: [[signal-layer]] · [[generator-evaluator-pattern]] · [[decision-quality]] · [[taste-vs-judgment]]


## 세 번째 정의 — 생산자가 자기 산출물을 부르는 이름 (2026-09-14 추가)

[[tech-bridge-ambitious-software-agent-era]]에서 [[jonathan-kelley|Jonathan Kelley]]가 **자기 팀의 실패**에 이름을 붙인다 — **[[slop-cannon|슬롭 캐논(slop cannon)]]**.

> 팀은 **구독 한도를 소진했고, 수만 줄의 Rust를 쏟아냈고** (…) **"이걸 머지해도 되나"라는 우리 품질 기준을 통과한 코드는 거의 없었습니다.** (…) **우리가 말하는 "슬롭 캐논"이 되기가 너무 쉬웠습니다.**

| 소스 | 슬롭은 무엇인가 | 말하는 자리 |
|---|---|---|
| [[tech-bridge-taste-labs-measuring-slop]] (09-11) | **측정 대상** — 동질화·맥락 무관 반복 | 재는 쪽 |
| [[tech-bridge-lauren-tan-trusting-agents]] (09-12) | **가드레일 부재의 함수** — *"AI 슬롭 이전에 인간 슬롭이 있었다"* | 막는 쪽 |
| [[slop-cannon\|슬롭 캐논]] (09-13) | **숙련 팀이 도구를 잘못 다뤄 만든 자기 산출물** | **만든 쪽** |

**세 번째가 앞의 둘에 더하는 것**: 슬롭은 **실력이나 기준의 부재에서만 오지 않는다.** 이 팀은 *"cracked Rust 엔지니어들"* 이고 5년간 모든 줄을 손으로 썼으며 기준도 명확했다. **그래서 실패의 형태도 다르다** — 나쁜 것이 머지되는 것이 아니라 **아무것도 머지되지 않는다.**

⚠️ **ko 자막이 이 이름을 통째로 지웠다**(*"엉망진창 요리"*). 영상 **설명란은 '슬롭 캐논(Slop Cannon)'이라고 정확히 적는다** — 09-12 *말 방아* 에 이어 **설명란이 자막을 고쳐 주는 두 번째 사례**.

→ [[slop-cannon]] · [[code-is-the-product]] · [[architecture-as-remaining-art]]

## 제작사가 평가 어휘로 쓴 첫 사례 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

이 위키에서 *슬롭* 은 09-12 [[taste-labs]]의 **측정 대상**이거나 09-14 [[jonathan-kelley|Kelley]]의 **불만**이었다 — 즉 **쓰는 쪽의 말**이었다. [[greg-brockman|Greg Brockman]]이 자사 모델의 한계를 설명하며 같은 말을 쓴다:

> 예를 들어 **글쓰기가 그렇습니다. 꽤 괜찮은 글입니다. [슬롭(slop)]이 아닌 건 이번이 처음이에요.** — **하지만 훌륭한 글은 아닙니다.** (38:47~39:00)

**두 가지가 들어온다.** ① **제작사 쪽이 이 단어를 품질 축의 눈금으로 쓴다.** ② *"이번이 처음"* 이라는 표현이 **이전 세대 모델의 글쓰기에 대한 제작사의 자기 평가**다 — 이 위키가 밖에서 관측해 온 것을 안쪽에서 확인해 준 셈이다.

그리고 눈금이 **세 칸**으로 드러난다: **슬롭 → 꽤 괜찮음 → 훌륭함.** 화자는 [[openai-astra|Astra]]를 가운데 칸에 둔다. → [[jagged-capability-frontier]]

> ⚠️ **ko 자막이 이 문장을 파괴한다** — *"경사가 없는 건 이번이 처음이에요"*. en-orig의 *"not sloping"* 자체가 *slop* 의 오인식이고 ko가 그것을 기울기로 읽었다. **한쪽만 읽으면 이 평가가 통째로 사라진다.**
>
> ⚠️ 측정은 없다. 화자 개인의 판단이다.

→ [[tech-bridge-brockman-agi-era-defender-window]] · [[greg-brockman]] · [[openai-astra]] · [[jagged-capability-frontier]]

## 금지 목록은 옆 클러스터로 옮길 뿐 — 제작자의 처방 전환 (2026-09-28 · [[tech-bridge-skill-engineering-dark-arts]])

[[paul-bakaus]]가 09-11 편의 *"슬롭은 움직이는 표적"* 을 다시 말하고(*"slop is a moving target"* 03:58~04:00, 보라색 그라데이션 → *"cloud[Claude] beige"* 04:02~04:06) 이번엔 **원인과 처방**을 붙인다.

- **원인 — 중앙값의 중력.** *"The median is the model's gravity. Even 250 lines of like artis[an]al, crafted, beautiful skill pros[e] cannot change this."*(05:58~06:09) 금지는 *"just relocates the model to the next cluster"*(05:03~05:08) — Inter를 금하면 잠재 공간의 다음 서체로(05:13~05:16). 이 페이지가 09-12에 정리한 *"고정된 슬롭 목록은 낡는다"* 를 제작자가 **메커니즘으로** 확인한다.
- **기본값이 슬롭을 만든다.** 보라색 그라데이션의 기원은 Tailwind의 기본 테마, 그리고 화자 자신이 만든 **jQuery UI의 첫 기본 테마가 주황**이어서 웹이 주황이 됐다 — *"I thought people would modify the theme, but now[no] they didn't"*(05:31~05:56). **슬롭은 AI 이전부터**라는 이 페이지의 09-12 절과 같은 방향의 증언.
- **처방 — 금지 대신 시드.** → [[anti-attractor]] (무작위 시드 · 상위 후보 버리기 · 맥락 없는 서브에이전트 순위)
- **모델별 슬롭 tell.** Gemini의 이미지 hover 애니메이션, Codex의 나쁜 자간·과한 둥근 모서리·hairline border(44:07~44:36) — 슬롭이 **모델마다 다르다**. → [[cross-harness-skill-compilation]]

⚠️ 수치 없음. 슬롭 **판정**은 화자도 모델에게 맡기지 못한다(*"models are particularly bad at evaluating taste"* 56:48~56:53) → [[taste-vs-judgment]].

## 네 번째 축 — "어디서" 막을 것인가 (2026-10-02 · [[tech-bridge-conductor-orchestras-not-factories]])

정의(Taste Labs)·측정·예방(09-15)·제작자의 처방(09-28)에 이어, [[conductor|Conductor]]의 [[charlie-holtz|Charlie Holtz]]가 **구역**을 더한다 → [[slop-free-zone]]. *"a slot[=slop]-free zone is a part of the codebase or a part of the app that requires really strict human review"*(05:05~05:17) — 모든 곳의 슬롭을 막는 게 아니라 **엄격한 곳(migrations·CLAUDE.md·스킬)과 느슨한 곳을 나눈다**: *"quite careful with certain parts of our codebase and then very loose with other parts"*(05:27~05:31).

> ⚠️ 같은 발표가 *"anything written in Slack is slop free. It's it's not written by the AI, it's written by a human"*(06:02~06:07)을 **가정**한다 — 이 페이지의 *"AI 슬롭 이전에 인간 슬롭이 있었다"*(Lauren Tan)와, 사람이 AI 출력을 붙여 넣는 현실 둘 다와 부딪힌다.

## 슬롭 청소의 자동화 — 금요일과 로봇 (2026-10-03 · [[tech-bridge-death-of-code-review]])

[[laurie-voss|Laurie Voss]]가 전한 두 일화(2차 인용):

- [[openai|OpenAI]]의 무인 코딩 프로젝트(2월 글): *"for a while on this project, they had to spend every Friday cleaning up AI slop uh by hand as humans"* → 확장이 안 되자 *"they trained agents to look for AI slop and get rid of the AI slop"*(17:58~18:17). **슬롭 청소가 사람의 정기 업무 → 에이전트 업무로** 옮겨 간 기록.
- [[bun|Bun]] 포팅의 마지막 PR(Zig 코드 전부 삭제)을 *"another robot"* 이 *"this is AI slop. You can't possibly delete all of your code"* 로 플래그(16:09~16:22) — **자동 슬롭 탐지기의 오탐** 사례(정당한 대규모 삭제를 슬롭으로 봤다).

두 번째는 [[automated-code-review]]의 *오탐이 리뷰어를 죽인다* 와 같은 자리다.

## 원인론 — "구조 없는 위임" (2026-10-09 · [[tech-bridge-goodbye-slop-state-machines]])

[[david-khourshid|David Khourshid]](XState): *"So, where does slop in agents come from? In my opinion, it comes from unstructured delegation."*(03:28~03:32) — 판단·구조·구현·취향을 전부 넘기고 *"hoping for the best from the agent"*(04:03~04:05). 모델이 좋아져도 위험은 남는다. 문제의 정의는 *"it works until it doesn't and when it stops working, what can we actually point to to tell the agent this is what you need to fix?"*(04:17~04:27).

- **"슬롭 = 결정의 부재"** 와 같은 방향이지만 처방의 층이 다르다 — 금지 목록·프로브(산출물 쪽)가 아니라 **규칙을 상태·전이로 빼내는 구조**(과정 쪽). → [[agent-state-machine]]
- ⚠️ ko·`en`은 이 영상에서 *slop* 을 **"쓰레기"·"여유분"·"trash"·"junk"** 로 옮겨 제목어가 자막에서 사라졌다.

## 프런티어 연구소 창업자의 정의 — 주의 포획, 그리고 반대편의 프로토타입 (2026-10-13 · [[tech-bridge-hassabis-fry-creativity-future]])

[[demis-hassabis|Demis Hassabis]]: *"there's this notion of AI slop which is just sort of you know kind of um fairly uh creatively mundane or not interesting creatively but it's there to kind of uh uh you know hook an audience for a few seconds and I think we don't really want to be going in that direction ideally although you know it's maybe it's fine as kind of light entertainment"*(13:48~14:12).

- 기존 정의들(평범함·결정의 부재·생산자의 자기 호칭)과 달리 **소비 쪽 목적(몇 초의 주의 포획)** 으로 정의한다 — 소셜 미디어 비판(*"addictive silos"* 18:24~18:28)과 같은 선.
- **전면 배척이 아니다**(*"fine as kind of light entertainment"*). 반대편(*"the other side of the ledger"*)에 대가의 빠른 아이디어 반복과 신진 창작자의 프로토타입·트레일러를 둔다(14:12~15:08).
- ⚠️ ko는 *"we don't really want to be going in that direction"* 을 **"저희도 그 방향으로 나아가고 싶습니다"**(14:06)로 뒤집었다.
- 이 위키의 [[human-provenance-value]]는 slop과 직교하는 축 — 질이 같아도 출처가 의미를 바꾼다.

## 저장소 정책으로 막는다 — 과방어 코드와 쓸모없는 테스트 (2026-10-14 · [[tech-bridge-sentry-stop-prompting-codify-linters]])

[[greg-pstrucha|Greg Pstrucha]]가 사이드 프로젝트에서 본 슬롭은 *"it's overly defensive code. It's uh, tests are crap. They are not testing anything."*(00:32~00:38)이었고, *"every single possible case is try caught by the agent and it's it's just sloppy long long functions"*(12:01~12:10)였다. 위 10-02 절의 "어디서 막을 것인가" 축에서 그의 답은 **linter(결정론)와 저장소 정책 + 정책별 리뷰 서브에이전트 루프**다. → [[hard-vs-soft-enforcement]] · [[automated-code-review]]

⚠️ ko는 *"I do not want a code that's too defensive"* 를 **"지나치게 방어적인 코드를 원합니다"**(11:57)로 뒤집는다.

## 누적으로서의 슬롭 — 벤치마크와 포스트모템 (2026-10-15 · [[tech-bridge-horthy-state-of-software-factory]])

[[dex-horthy|Dex Horthy]]: 슬롭은 한 번의 산출이 아니라 **시간에 걸쳐 쌓이는** 것이고, 모델 개선이 그 속도를 따라잡지 못한다. [[slopcodebench|SlopCodeBench]]는 문제를 *"in bits"* 로 공개하며 기능을 덧붙이게 한다(06:33~06:47) — GPT-5.5 *"14.8%"*(06:57). Anthropic 포스트모템(화자 요약): *"we had a security issue, uh, cuz we had a bunch of like messy code that accumulated over time"*(07:19~07:26). 원인론: *"just trying to get the test to pass without really like rewarding good architecture"*(06:00~06:04) — 학습 단계의 인센티브. 처방 중 하나: Dylan Mulroy의 TypeScript anti-slop 규칙 *"about a hundred"*(11:30~11:42). ⚠️ ko는 slop을 "쓰레기"·"질서 유지"로 옮긴다.

## 코드의 정의 — "생성이 판단을 앞지를 때" (2026-10-15 · [[tech-bridge-g2i-generation-cheap-evaluation-expensive]])

[[gabriel-martinez|Gabriel Martinez]]([[g2i|G2i]], 자칭 *"resident slop warden"*)는 *"Slop is what happens when (…) generation outruns judgment. Slop is not AI-generated code."*(00:29~00:34)라고 정의한다. *"Slop is output that looks finished before the thinking is finished"*(00:43~00:46)라고도 말한다.

- **위험의 위치**: *"The danger is that the engineer never noticed that there was a choice to make."*(01:02~01:06) "슬롭 = 결정의 부재"를 **결정이 있었다는 사실 자체를 보지 못한 것**까지 넓힌다.
- **원인에 조직 인센티브를 더한다**: 리뷰 없이 빨리 머지하는 쪽이 더 생산적으로 보이고(07:19~07:33), 화자 자신도 그 불안 때문에 덜 검토하고 머지했다(07:52~08:05).
- **"AI 이전부터 있었다"**: *"the thing it points at has long been around. Only now it happens at warp speed."*(00:19~00:23)
- 처방: 관례·[[compressed-review-surface|압축된 리뷰 표면]]·작은 변경. *"The more obvious the path, the less room there is for slop to hide."*(13:55~13:58)
- ⚠️ ko는 이 영상에서 slop을 "기울기"(slope)·"엉망진창"·"폐기물"·"과실"·"평범함"으로 옮긴다. 정의 문장의 never 세 개도 긍정문으로 바꾼다(01:06~01:12).

## 받는 쪽의 필터 — "냄새로 걸러낸다" (2026-11-10 · [[tech-bridge-peter-steinberger-2027-developer]])

[[peter-steinberger|Peter Steinberger]]는 코드의 거의 100%를 에이전트에게 맡기면서도 *"AI가 쓴 글은 냄새로 걸러내는 사람"*(00:31~00:32)이다(해설 전달). 매주 쏟아지는 *봐 달라* 메일을 거의 열지 않는 이유:

- *"메일을 직접 쓰지도 않았거나 링크를 눌렀더니 프롬프트 한 번으로 만든 거 같은 웹사이트가 나온다는 겁니다."*(03:34~03:37)
- 반대 기준: *"영어가 서툴러도 괜찮다고 했어요. 오히려 그 사람의 개성이 드러나는게 좋다고."*(03:39~03:42)
- 결론: *"모두에게 쉬워졌으니까 이런저런 기능이 된다는 기본 수준으로는 부족합니다."*(03:45~03:49)

이 페이지의 다른 소스들은 슬롭을 **만드는 쪽**에서 다뤘다. 이 소스는 **받는 쪽**이 슬롭을 신호로 써서 거르는 모습이다. 슬롭은 품질 문제이기 전에 *주의를 줄 가치가 없다는 신호* 가 된다(위키의 읽기). → [[human-provenance-value]] · [[high-agency]]

## 세대 간 슬롭 — 이전 모델의 슬롭이 다음 모델을 막는다 (2026-11-11 · [[tech-bridge-theo-coding-is-gardening]])

[[theo|Theo]]는 T3 Chat의 손으로 짠 동기화 엔진(그만 아는 코드라 팀원들이 늘 그를 기다렸다)을 돌아보며 *"그는 에이전트보다 먼저 슬롭을 쓰고 있었던 겁니다."*(02:37~02:39)라고 말한다(해설 전달). 그리고 한 걸음 더 간다: *"사람이 남긴 슬롭이 팀원을 막았듯 이제는 이전 모델이 남긴 슬롭이 다음 모델을 막는다는 얘기입니다."*(02:51~02:55)

위의 *"AI 슬롭 이전에 인간 슬롭이 있었다"*(Lauren Tan)와 같은 방향이다. 이 소스는 **누가 막히는가**를 바꾼다 — 슬롭의 피해자가 사람 동료에서 **다음 모델**로 옮겨 간다. 처방은 정원 일이다 → [[codebase-gardening]]

## 2026-11-17 — *내 것만 빼고* ([[tech-bridge-lauren-tan-all-code-is-slop]])

[[lauren-tan|Lauren Tan]]의 발표 제목 *All Code Is Slop (Except Mine)*. 첫 슬라이드의 농담: *"우리의 영웅적인 4,000줄짜리 PR, 저들의 야만적인 4,000줄짜리 PR."*(01:04~01:07) — 슬롭 판정이 물건이 아니라 *누구 것이냐* 에 달려 있다는 자기 풍자다. 발표의 답은 판정을 사람 눈에서 검사로 옮기는 것이고, 마지막 슬라이드는 *"모든 코드는 슬롭이다. 당신 것만 빼고."*(11:07~11:09)로 뒤집는다.

## 2026-11-26 — 선언의 정의: 만든 노력보다 읽히는 노력이 클 때 ([[tech-bridge-dex-horthy-twelve-rules-no-slop-factory]])

[[dex-horthy|Dex Horthy]]가 Code Summit 무대에서 공개한 [[no-ai-slop-manifesto|안티 슬롭 선언]](신규)이 슬롭을 정의한다(한국어 내레이션이 옮긴 문구 — 선언문 원문은 위키 미열람).

- ⭐ 정의: *"만드는 데 들인 노력보다 받는 사람에게 이해하라고 요구하는 노력이 더 큰 것."*(09:29~09:32)
- AI 사용 여부가 기준이 아니다: *"AI를 썼다고 다 슬롭은 아닙니다. 품질과 읽는 사람의 경험을 책임지지 않고 AI 출력을 넘길 때 슬롭이 됩니다."*(09:33~09:39)
- 생기는 이유 셋: *"빼기보다 더하기에 쏠린 도구, 사람의 한계를 넘으라고 몰아붙이는 압박, 그리고 복리."*(10:13~10:17) 복리는 이 페이지의 *세대 간 슬롭* 절과 같은 기제다 — *"슬롭이 쌓일수록 다음 에이전트가 그걸 읽고 베낍니다."*(10:19~10:21) 그리고 사람 쪽의 결과: *"그러다 팀은 슬롭과 싸울 의지마저 잃습니다."*(10:23~10:24)
- 언제 나쁜가: *"슬롭이 나쁜 건 결과를 망칠 때입니다. 쓸모 있는 제품, 유지보수할 수 있는 시스템, 서로의 시간을 아끼는 일을 망칠 때요."*(11:35~11:40)
- 반대편 — 규칙 8: *"슬롭도 도구다."*(07:25) *"바이브 코딩이나 프로토타입처럼 사람들이 원하기는 하는지부터 알아봐야 할 땐 대충 만든 코드도 괜찮습니다."*(07:25~07:31)
- 누적의 새 수치: [[slopcodebench|SlopCodeBench]]를 이끄는 Gabe Orlanski의 정리로 전해진 말 — *"슬롭은 사라진 게 아니라 설계 결정으로 자리를 옮겼다."*(04:14~04:16) Horthy 원음(en-orig 단일 트랙): *"the slop is amplifying over time."*(04:48)

위키의 읽기: 이 페이지의 앞선 정의들이 물건의 성질(평균 쏠림 · 누적 · 주의 포획)을 말했다면 이것은 **관계의 정의** 다 — 같은 글 · 같은 PR이 누구에게 어떻게 넘겨지느냐에 따라 슬롭이 되기도 하고 아니기도 하다. 11-17 절의 *내 것만 빼고* 가 풍자한 자리에 기준을 하나 놓은 셈이다. ⚠️ 문구는 전부 내레이션의 한국어 옮김이다.

## 2026-11-29 — 슬롭은 늘 것이다, 기준은 *내가 무엇을 붙잡았느냐* ([[tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead]])

[[jason-liu|Jason Liu]]([[openai|OpenAI]] 개발자 경험 팀)의 [[ai-engineer|AI Engineer]] Code Summit 발표의 한국어 해설(내레이션 전달, 본인 원음 인용 0). 슬롭을 막는 이야기가 아니라 받아들이고 기준을 옮기는 이야기다.

- 물음과 답: *"첫 번째 걱정. AI 때문에 슬롭, 그러니까 대충 찍어낸 결과물이 더 늘어날까요?"*(01:32~01:36) *"의외로 그는 아마 그럴 거라고 답했습니다."*(01:38~01:39)
- 카메라의 비유: *"이제 누구나 카메라를 갖고 있습니다. 사진첩에는 다시 보지 않은 사진이 천 장 좀 쌓여 있죠. 그게 슬롭일 수도 있습니다."*(02:16~02:21)[=천 장쯤]
- 옮겨진 기준: *"슬롭이 늘어나는 건 피할 수 없을지도 모릅니다. 중요한 건 그 안에서 남겨야 할 순간을 내가 붙잡았느냐 입니다."*(02:47~02:52)
- 진짜 위험으로 꼽은 것: *"그가 보는 진짜 위험은 슬롭이 늘어나는 게 아닙니다. 내가 구경꾼으로 남느냐, 참여자가 되느냐입니다."*(03:21~03:26)
- 답: *"그래서 슬롭에 대한 그의 답은 하나입니다. 이 일이 내 것이라고 믿는 것."*(04:17~04:20)
- *보라색*: *"어디선가 한 번쯤 보셨을 보라색 캡들입니다."*(06:52~06:53)[=보라색 앱들] *"언어가 있으면 차별화도 할 수 있습니다. 다들 비슷한 보라색 화면에서 벗어나려면 무엇이 다른지 말로 설명할 수 있어야 한다는 겁니다."*(07:08~07:15)

[[no-ai-slop-manifesto]]가 내보내는 쪽의 규칙을 세운 것과 달리 여기서는 장치가 아니라 태도가 답이다. 비슷한 화면이 나오는 까닭도 모델의 기본값보다 **무엇이 다른지 말하지 못하는 사람** 쪽에 둔다 → [[generator-discriminator-gap]]. ⚠️ 받는 쪽이 치르는 비용은 이 편에서 다뤄지지 않는다. *그게 슬롭일 수도 있습니다* 뒤(02:24~02:47)와 보라색 화면에 대한 말(06:56~07:08)은 무캡션.

## 2026-12-01 — 테스트를 다 통과한 슬롭 — 세 번째 컴파일러와 설계 문서 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- 세 번째 컴파일러: *"세 번째 컴파일러는 하룻밤에 썼습니다. 설계 문서를 쓰고 검토한 다음 에이전트 140개가 파일을 하나씩 맡았습니다."*(05:33~05:38) *"이 세 번째는 타입 검사기를 썼고 시작은 2.2배, 메모리는 3.4배 좋아졌습니다. 숫자는 좋았습니다."*(05:45~05:49) ⚠️ 왜 슬롭이었는지의 앞부분(05:52~06:14)은 무캡션. 돌아온 내레이션: *"프로그램 속 속성 이름을 다 뽑아 아카이브라는 단어를 검색하고 있었던 겁니다. 그 자리에서 12만 7천여 줄이 지워졌습니다."*(06:14~06:20)
- 설계 문서도: *"설계 문서도 문제였습니다. 계획대로라면 마크다운 파일에 7,600개"*(06:22~06:25) *"그는 1,500개도 미친 슬롭이라고 답했습니다."*(06:25~06:28) ⚠️ 무엇의 개수인지 캡션에 없다(더빙은 *bloat* 로 옮긴다).
- 네 번째를 두고: *"다시 썼는데 오히려 더 커졌다고? 코드는 90만 줄이었습니다. 그래서 한 번 더 썼습니다."*(06:51~06:55)
- **테스트는 잡지 못했다**: *"이 실패들 중 슬롭과 느린 빌드는 테스트가 잡지 못했습니다."*(07:10~07:14) *"그래도 슬롭과 느린 빌드는 테스트가 아니라 그가 직접 보고 잡았습니다."*(11:42~11:44)
- 교훈(내레이션이 옮긴 여섯 줄 가운데): *"테스트는 나쁜 설계를 잡지 못한다. 고쳐쓰기보다 다시 써라."*(10:48~10:52)

**숫자가 좋고 테스트가 초록인 슬롭** 의 사례다 — 시작 2.2배 · 메모리 3.4배가 나온 컴파일러를 화자가 보고 버렸다. 처방은 고치기가 아니라 **다시 쓰기** 였고(46일에 다섯 번), 더한 줄 1,474만에 지운 줄 1,016만이 그 흔적이다. 슬롭이라는 판정은 사람이 내렸다 → [[model-proof-tests]].

## 2026-12-22 — 안 읽은 코드는 슬롭인가: 공을 들이지 않아 바른 것과 달라진 것 (Kent C. Dodds · [[tech-bridge-kent-c-dodds-closing-the-agentic-loop]])

한국어 해설(내레이션 전달, 발표 원음의 글자는 캡션에 0 — 발췌 자리 아홉 곳 약 4분 5초 — 영상의 32%가 무캡션).

- *"아무도 안 읽은 코드면 그게 바로 슬롭 아닐까요?"*(06:17~06:19)
- 정의: *"그가 말하는 슬롭은 공을 들이지 않아서 결과가 원래 바른 것과 달라진 것입니다."*(06:19~06:24) ⚠️ 화자가 푸는 자리(06:27~07:00)는 무캡션.
- *"그러니까 슬롭을 막는 건 코드를 읽는 사람의 눈이 아닙니다. 의도를 분명히 전하고 에이전트가 스스로 확인할 수 있게 해 두는 것."*(07:00~07:07)

슬롭을 *사람이 읽지 않음* 이 아니라 **의도와 결과의 어긋남** 으로 정의한다 — 읽지 않아도 의도 전달과 자기 검증이 있으면 슬롭이 아니라는 입장이다.

## 2026-12-22 — 보고하는 쪽의 슬롭: SQLite에 쏟아진 *AI 버그* 리포트 ([[tech-bridge-theo-dont-use-gpt-6-2-for-code-review]])

[[theo|Theo]]의 영상 해설이 한 챕터를 SQLite에 쓴다. 한국어 해설(내레이션 + Theo의 영어 원음 발췌 일곱 곳, 무캡션 구간 없음. 원본 영상 `z2m8RI1upl4` 미열람).

- *"두 달 동안 들어온 버그 리포트가 600건이 넘습니다. 대부분은 사람 프로그래머라면 떠올릴 수 없는 이상한 것들, 이른바 AI 버그였어요."*(06:27~06:32) *"SQLite를 쓰는 데는 아무 영향이 없는 것들이죠."*(06:35~06:37)
- 예: *"마이너스 0과 플러스 0을 구분하지 못한다. 생성열을 4,000개쯤 줄줄이 엮으면 멈춘다. 서기 9,999년 12월에는 월말 날짜 계산이 비어서 나온다."*(06:38~06:47)
- 대응: *"AI가 만든 버그 리포트가 쏟아져서 따라잡으려면 에이전트의 도움을 받아야 했거든요."*(06:21~06:25)

슬롭이 *만든 코드* 가 아니라 **보고 · 지적** 의 형태로 남의 시간을 먹는 판본이다 — 같은 편의 리뷰 루프 폭주([[plausible-review-findings]])와 해설이 잇는다. ⚠️ SQLite 뉴스 페이지는 위키가 열지 않았다.

## 2026-12-22 — 슬롭을 일부러 만들고 버린다: 36,000줄은 *가능하다는 증거* ([[tech-bridge-theo-prompts-should-feel-delusional]])

[[theo|Theo]]의 원음(한국어 해설(내레이션 + Theo의 영어 원음 발췌 아홉 곳 약 3분 21초 — 영상의 39%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 영상 `DkNUoPbqdQ4` · PR 원문 미열람)): *"Because the PR was exploratory. It was to see what could be done."*(05:11~05:15) *"simply proving to your agents that it is possible to get the wins you're looking for helps steer them. towards the place that you want to end up long term."*(06:05~06:13) *"It's only useless if you don't have the right systems to get value out of it."*(06:18~06:21) 해설의 비유: *"AI가 만든 커다란 결과물은 흑더미입니다. 버리는 게 아니라 금이 어디 있는지 알려 주는 증거로 쓰는 겁니다."*(05:52~05:58)[=흙더미]

이 페이지의 다른 절들이 슬롭을 막거나 걸러내는 쪽이라면, 이것은 **머지하지 않을 슬롭을 탐색 비용으로 치르는** 쪽이다 — 36,000줄 PR에서 다른 에이전트가 300줄을 다시 뽑았다. → [[delusional-prompts]]

## 2026-12-16 — 흔해져서 슬롭이 된다, 처방은 의견 있는 기본값 (Fabian Hedin · [[tech-bridge-fabian-hedin-lovable-hundred-agents-picking-good-app]])

한국어 해설(내레이션 + 인터뷰 영어 원음 발췌 열 곳, 무캡션 없음 — 영어 인용은 en-orig의 원음 자리, ko-orig도 같은 영어를 잡았다).

- *"It it, it wasn't slop when it started. But then, when you have so many people doing the same thing, you start recognizing."*(05:41~05:45) *"you start recognizing that there was no kind of effort put into it and therefore it's slop."*(05:45~05:49)
- 처방: *"Um we've put a lot of Effort into the generation of Lovable to to be more opinionated."*(05:50~05:54) 디자인 팀이 첫 시안들을 큰 eval 셋으로 돌려 *사용자가 의견이 없을 때의 방향* 을 정했다.
- 해설의 그림: *"커다란 제목 아래 둥근 버튼이 있고 배경에는 [음악] 보라색이 은은하게 번집니다. 분명 처음 온 가게인데 왠지 낯이 익죠."*(05:24~05:29)
- 이 페이지의 다른 정의들이 생성과 판단의 비율을 본다면, 이 정의는 **흔해짐** 이 슬롭을 만든다고 본다 — 같은 결과물도 처음엔 슬롭이 아니었다. ⚠️ 이 대비는 위키의 읽기다.

## 2027-01-02 — 하나는 멀쩡한데 모아 놓으면 같다 ([[tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]])

한국어 해설(시각만 붙은 인용은 ko-orig, `글` 표시는 Himanshu Kattelu의 블로그 원문).

[[himanshu-kattelu|Himanshu Kattelu]](신규)의 글은 슬롭의 다른 얼굴을 보인다. 게임 하나하나는 돌아가고 화면도 그럴듯하다. 옆에 놓아야 이름과 조작키와 소개 문구가 같다는 것이 보인다. → [[default-convergence]](신규)

- 게임 엔진을 쓰지 않았다는 자랑이 서핑 게임 네 개의 소개에 똑같이 나왔다. 글은 이 말을 게임을 전혀 모르는 사람이나 글을 대신 쓴 AI의 표시로 읽는다.
- 슬롭이 가는 곳도 달라졌다. 예전의 이미지와 영상과 달리 이번 유행은 *"seems to be doing better in “techy” and “professional” feeds."*(글)
- 만든 사람이 내세우는 것은 걸린 시간이다. 유튜버의 반응: *"no one is giving me a reason to actually play the game."*(06:39~06:42)
