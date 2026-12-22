---
title: Context Engineering
type: concept
category: technique
tags: [llm, context-window, agent, prompting]
related: [context-resets-and-compaction, context-anxiety, agent-harness-design, harness-engineering, agi-definition, agent-org-adoption, agent-knowledge-sourcing, long-context-agents, retrieval-augmented-generation, agent-memory, agent-collaboration-as-search, company-brain, shift-left-interventions, tools-and-context-over-harness, token-minimization-trap, context-rot, toolbox-pattern, agent-dreaming, production-memory-guardrails, prompt-caching, context-failure-modes, warehouse-as-agent-context]
first-seen: anthropic-managed-agents
sources: [anthropic-managed-agents, anthropic-harness-design-long-running-apps, tech-bridge-harness-engineering, tech-bridge-multimodal-commerce-agent, tech-bridge-jensen-huang-g20-agi, tech-bridge-altman-g20-economic-boom, tech-bridge-agent-knowledge-four-ways, tech-bridge-minimax-m3-long-context, tech-bridge-agent-to-agent-as-search, tech-bridge-company-brain-security, tech-bridge-graft-code-knowledge-graph, tech-bridge-voice-agent-failure-modes, tech-bridge-vercel-eve-filesystem-agent, tech-bridge-lopopolo-agent-harness, tech-bridge-tokenmaxxing-to-valuemaxxing, tech-bridge-oracle-agent-memory-harness, tech-bridge-llamaindex-document-context-layer, tech-bridge-anthropic-dreaming-memory, tech-bridge-factory-software-factory, tech-bridge-five-concepts-coding-with-ai-agents, tech-bridge-lee-robinson-always-on-agents, tech-bridge-context-engineering-four-failure-modes, tech-bridge-grace-ableidinger-vibe-vs-agentic-coding, tech-bridge-george-fraser-dont-connect-everything-warehouse-context]
created: 2026-05-25
updated: 2026-12-22
---

# Context Engineering

LLM의 context window에 무엇을 넣고, 어떤 순서로 배치하고, 언제 다시 fetch하고, 어떻게 transform할지에 대한 설계 영역. [[anthropic|Anthropic]]은 별도 글 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)를 보유. 본 위키에서는 [[anthropic-managed-agents]]와 [[anthropic-harness-design-long-running-apps]] 안에서 언급.

## 주요 기법 (Anthropic 글 인용)

- **Compaction** — 진행 중 context를 요약해 길이를 줄임 ([[context-resets-and-compaction]])
- **Context trimming** — 오래된 tool 결과·thinking block 등을 선택적으로 제거
- **Memory tool** — context를 파일에 써서 세션 간 학습
- **Context reset** — 깨끗한 새 agent로 handoff
- **Session as external context object** — context를 window *밖*에 두고 슬라이스로 가져옴 ([[anthropic-managed-agents]] 패턴)

> It is difficult to know which tokens the future turns will need. ... Prior work has explored ways to address this by storing context as an object that lives *outside* the context window.

## Prompt cache 친화적 조직

Managed Agents 모델에서 fetched event를 transform하는 한 가지 목적은 **prompt cache hit율**을 최대화하는 context 배치. [[transcript-classifier]]의 stage 1→stage 2 디자인도 동일 원리 — stage 2는 stage 1과 거의 동일 prompt로 cache hit.

→ 기법 모음은 [[prompt-caching]](2026-10-18 신설).

## Generator-Evaluator 관점

[[anthropic-harness-design-long-running-apps]]에서 sprint construct가 사라진 후, **자동 compaction**이 [[claude-agent-sdk|Agent SDK]] 차원에서 context growth를 처리하는 것으로 충분해짐. → context engineering의 *어디까지를 harness가 담당하고 어디부터 SDK·플랫폼이 담당하는가*가 빠르게 이동 중.

## Harness engineering으로의 진화 (2026 프레이밍)

[[tech-bridge-harness-engineering]] 영상은 context engineering을 *"2025년의 화두"* 로 두고, 2026년의 [[harness-engineering|harness engineering]]을 그 **직접적 진화**로 제시한다. 단일 세션 수준에서는 둘이 거의 같은 질문(올바른 컨텍스트 생태계)을 공유하지만, harness engineering이 더하는 것은 **control**(루프·다중 세션 오케스트레이션·sub-agent)과 **mindset 리프레임**(*every mistake becomes a rule*). 즉 *어디까지가 context engineering이고 어디부터가 harness engineering인가*의 경계는, 위 [Generator-Evaluator 관점](#generator-evaluator-관점)에서 본 *harness ↔ SDK/플랫폼* 경계 이동과 마찬가지로 빠르게 움직이는 중.

## 컨텍스트를 신뢰 등급별 슬롯으로 나누기 (2026-09-04)

[[tech-bridge-multimodal-commerce-agent]]의 **working state**는 컨텍스트를 통짜 텍스트가 아니라 **필드별로 나눈 상태**로 다룬다 ([[fuzzy-intent-discovery]]).

| 슬롯 | 성격 | 갱신 |
|---|---|---|
| **hard constraint** | 쿼리에서 그대로 뽑힌 확정 조건 | 고정 |
| **soft constraint** + **confidence score** | 이미지 등에서 추론한 선호 | 대화 중 계속 갱신 |
| **real-time variable** | 재고 등 | **믿지 않고 매번 재조회** |

두 가지가 이 위키에 새롭다. 첫째, **추론된 항목에 자기 확신도가 함께 저장된다** — 그래서 "신뢰도를 올리는 것"이 에이전트의 행동 목표가 될 수 있다. 둘째, **믿으면 안 되는 필드가 명시적으로 구분된다** — *"오래된 정보라면 아무 의미가 없기 때문"*.

[[agent-distributed-systems]]가 *"에이전트 메모리는 무효화 가능한 캐시"* 라고 한 것과 같은 문제를 **상태 스키마 층위**에서 다룬 형태다. 컨텍스트를 "무엇을 넣을까"가 아니라 **"각 항목을 얼마나 믿을까"** 로 묻는다.

## 조직 규모의 맥락 — 온보딩 비유 (2026-09-06 · [[tech-bridge-jensen-huang-g20-agi]])

이 페이지는 지금까지 **한 세션의 context window**를 다뤘다. [[jensen-huang|Jensen Huang]]은 같은 문제를 **회사 규모**에서 말한다.

> 이러한 아이들이 우리 회사에 들어오게 될 때, 우리는 **여전히 그들에게 적절한 맥락(context)을 제공하는 데 상당한 투자**를 해야 합니다. (…) 당신은 MIT 박사 학위를 가진 신입 졸업생을 온보딩하는 데 쏟는 에너지처럼, 그들에게 **맥락, 목적, 관련성, 접근성** 등 모든 것을 제공하는 데 모든 에너지를 쏟을 것입니다.

넷 중 둘(맥락·접근성)은 이 페이지의 어휘로 곧장 번역된다 — *무엇을 넣을 것인가*와 *어디에 접근할 수 있는가*([[model-context-protocol]]·[[brain-hands-decoupling]]의 자격 증명 주입). 나머지 둘(**목적·관련성**)은 이 위키에서 [[intent-md]]·[[agent-skills]]·[[agent-org-adoption]]이 다루는 층이다. Huang의 주장은 이 넷이 **AGI 이후에도 남는 일**이라는 것이고, 그래서 이 페이지의 *"harness ↔ SDK/플랫폼 경계가 이동한다"* 는 관찰에 한 단서가 붙는다 — 세션 층의 맥락 관리는 플랫폼으로 내려가도, **조직 층의 맥락 제공**은 내려갈 곳이 없다.

⚠️ 인프라 판매자의 발언이며, "남는다"는 주장의 근거는 온보딩 비유 하나다.

## 공급 경계 — 맥락은 판매자가 줄 수 없다 (2026-09-07 · [[tech-bridge-altman-g20-economic-boom]])

이 페이지는 맥락을 **세션 안의 문제**로 다뤘고, [[jensen-huang]]이 그것을 **조직의 온보딩 문제**로 키웠다. G20에서 [[sam-altman]]이 세 번째 위치를 놓는다 — **모델 제공자가 할 수 없는 일**이라는 선언이다.

> **세계에서 가장 똑똑한 사람들이 우리 동네로 이사 와서 저를 위해 일하겠다고 해도, 서로 모른다면** — 세상에서 가장 똑똑한 사람들이 모여 저녁 식사를 하는데 제대로 대화를 나눌 수 없다면 그다지 즐거운 저녁 식사가 아니잖아요. **그렇다면 우리는 맥락에 대해 어떻게 생각해야 할까요?**

> 그건 **우리 쪽에서 나올 일도 아니고, 나와서도 안 된다**고 생각합니다. **저희는 이 엔진을 제공할 것입니다.** (…) 설령 그렇다 하더라도 **우리가 잘 해낼 거라고는 생각하지 않지만** (…)

세 소스가 같은 층을 세 위치에서 가리킨다:

| 층위 | 소스 | 맥락은 누구의 일인가 |
|---|---|---|
| 세션 | 이 페이지의 기존 논의 | 하네스 설계자 |
| 조직 | [[tech-bridge-jensen-huang-g20-agi]] | *"기업이 하는 일이고, 리더가 하는 일"* |
| **공급 경계** | [[tech-bridge-altman-g20-economic-boom]] | **고객 쪽 — 판매자는 못 한다** |

[[agent-org-adoption]]·[[agent-skills]]가 다뤄온 *"조직 지식을 에이전트에 넣는 일"* 이 왜 고객에게 남는지에 대한 **공급자 본인의 답**이다.

⚠️ 이 선 긋기는 책임의 배분이기도 하다 — 결과가 나쁠 때 맥락 부족은 고객의 몫이 된다. 소스는 그 함의를 다루지 않는다.


## 쏟아붓기의 세 가지 실패 양상 (2026-09-08 · [[tech-bridge-agent-knowledge-four-ways]])

이 페이지는 *무엇을 넣을까*와 *어떻게 줄일까*를 다뤄 왔다. [[tech-bridge-agent-knowledge-four-ways]]는 **다 넣으면 왜 안 되는지**를 세 갈래로 나눈다.

> 이 컨텍스트 창에 **여러 개의 런북**을 저장할 수도 있고, **대시보드**도 여러 개 전달할 수 있으며, **고객 이력**도 조금 넣어둘 수 있습니다. (…) 하지만 (…) **상당히 비효율적**일 수 있습니다. 왜냐하면 AI 에이전트가 **길을 잃거나 막다른 길로 들어서거나**, **특정 결제 페이지의 실제 작동 방식을 제대로 반영하지 못하는 일반적인 방식으로 동작할 가능성**이 크기 때문입니다.

| 실패 | 이 위키가 다뤄온 자리 |
|---|---|
| **길을 잃는다** | [[harness-pruning]] · [[self-harness]] — 하니스 문제 |
| **막다른 길** | 같음 (탐색 budget 과소비 → [[glm-5]]·[[minimax-m2-5]]의 하니스 edit 사례) |
| **일반론으로 후퇴한다** | **지식 조달 문제 — 이 소스가 새로 여는 축** |

세 번째가 새롭다. 일반론으로 후퇴하는 것은 컨텍스트가 *모자라서*가 아니라 **이 시스템에만 해당하는 지식이 아예 조달되지 않아서**다. 그래서 처방이 *더 넣기*나 *줄이기*가 아니라 **경로를 나누기**가 된다 → [[agent-knowledge-sourcing]] ([[agent-skills]] / [[model-context-protocol]] / [[retrieval-augmented-generation]] / [[agent-memory]]).

⚠️ *"비효율적"* 이라는 판단에 **측정이 붙어 있지 않다.** 이 위키의 정량 근거는 다른 소스에 있다 — [[trusted-throughput]](토큰=LOC), [[agentic-sites]](1~2초 예산).

## 늘리는 쪽의 처방 (2026-09-08 · [[tech-bridge-minimax-m3-long-context]])

지금까지 이 페이지가 모은 답은 전부 **줄이는** 쪽이었다 — compaction · trimming · reset · 외부 객체화. [[tech-bridge-minimax-m3-long-context]]는 같은 압력에 **모델 층에서 늘리는** 답을 낸다: 100만 토큰 + [[sparse-attention|MSA]].

논거가 이 페이지의 전제와 같다 — **에이전트의 컨텍스트 소비는 사람의 것과 종류가 다르다.**

> 이제 **에이전트가 전체 환경과 상호 작용하고 모든 도구 응답을 받고 여러 라운드를 거치는 상황**에서는 **짧은 컨텍스트로는 복잡한 작업을 수행하기에 충분하지 않습니다.**

같은 관찰에서 네 갈래가 나온 셈이다 — **줄인다**(이 페이지) · **믿을 것만 믿는다**(위 신뢰 등급 슬롯) · **캐시로 본다**([[agent-distributed-systems]]) · **늘린다**([[long-context-agents]]).

이 페이지가 *"harness ↔ SDK/플랫폼 경계가 이동한다"* 고 적어 둔 것에 층이 하나 더 붙는다 — **그 아래 모델 자체.** 컨텍스트가 충분히 길면 하니스의 compaction 층이 얇아지고, 이는 [[harness-pruning]]의 *"모델이 좋아지면 하네스를 지운다"* 가 컨텍스트 축에서 실현되는 형태다.

⚠️ **소스는 compaction 계열을 언급조차 하지 않는다.** 이 대비는 위키가 놓는 것이고, 소스에는 **길이의 비용에 대한 논의도 없다.**

## 채울 수 없는 것 — 프라이버시라는 상한 (2026-09-10 · [[tech-bridge-agent-to-agent-as-search]])

이 페이지는 *무엇을 어떻게 채우는가* 를 다뤄 왔다. [[jean-denis-greze]]는 정의를 한 문장으로 압축한 뒤 — *"도구 호출 직전에 컨텍스트 창이 올바른 정보를 갖고 있게 하는 것. 여기에는 사람이 없다. 중요한 그 한 번의 LLM 호출이 올바른 컨텍스트를 갖는 것뿐."* — **채울 수 없는 것이 왜 있는가**를 문제로 세운다: *"무한한 컨텍스트 창이 있더라도, 프라이버시와 보안 때문에"* 세상의 모든 컨텍스트를 줄 수 없다. 위 [[tech-bridge-minimax-m3-long-context|늘리는 쪽의 처방]]이 닿지 않는 상한이다. → [[agent-collaboration-as-search]]

같은 날 [[tech-bridge-company-brain-security]]는 그 상한 아래에서의 조직 컨텍스트 형태를 준다 — **마크다운 파일 + 파일별 스코프**, 에이전트는 사용자 클레임으로 읽는다. 위 [[tech-bridge-jensen-huang-g20-agi|온보딩 비유]]가 *조직 맥락을 에이전트에게 준다* 고 했다면, 이것은 *누구에게 어느 부분을 주는가* 다. → [[company-brain]]

## LLM 바깥에서 재현되다 — STT의 키워드 부스팅 (2026-09-19)

[[tech-bridge-voice-agent-failure-modes]]에서 이 페이지의 논리가 **다른 종류의 모델에서 독립적으로 재발견**된다. 전사(STT) 엔진에도 컨텍스트가 있고, 다 밀어 넣으면 성능이 떨어진다.

> **통화가 진행되는 동안 [전체 상태에] 키워드를 계속 유지하지 말라는 뜻입니다. 정확도를 높이려면 해당 답변이 필요하다고 생각될 때 동적으로 추가하기만 하면 됩니다.** … 왜냐하면 **전사 엔진의 컨텍스트에 키워드를 너무 많이 넣으면 엔진이 다시 [환각]을 일으키기 시작하거든요.** (16:04~16:41)

| | LLM 컨텍스트 | **STT 키워드 부스팅** |
|---|---|---|
| 다 넣으면 | 성능 저하·[[context-anxiety\|불안]] | **환각** |
| 해법 | 지금 필요한 것만 | **통화 상태별로** |

→ [[dynamic-keyword-boosting]]. 여기서는 *지금 하는 일* 이 명확하다 — 에이전트가 방금 전화번호를 물었으면 숫자를, 이름을 물었으면 명부를 부스팅한다. [[push-vs-pull-context-retrieval]]의 축이 **상태 기계가 push하는 형태**로 나타난다.

같은 소스가 **반대 방향의 처방**도 낸다. 프롬프트를 조정하는 대신 **작업을 쪼개라**는 것이다:

> **프롬프트를 잔뜩 넣고 매번 몇 글자씩 바꿔가면서 … LLM이 마법처럼 … 따르기 시작할 거라고 기대하는 대신에요.** … **그 비결은 기본적으로 에이전트가 특정 시점에 수행하는 작업의 맥락을 에이전트가 겪고 있는 구체적인 상태로 나누는 데 있습니다.** (21:12~21:54)

→ [[typed-field-collection]] · [[field-level-unit-test-evals]]

**같은 날 [[tech-bridge-vercel-eve-filesystem-agent|Vercel 편]]은 세 번째 방향으로 간다** — 컨텍스트를 고르지도 쪼개지도 않고 **파일 시스템에 통째로 부어 놓고 에이전트가 찾게** 한다([[file-system-agent]]). 셋을 나란히 두면 컨텍스트 조달의 세 태도가 된다: **고른다 / 쪼갠다 / 펼쳐 놓고 찾게 한다.**

## References

- [[anthropic-managed-agents]]
- [[anthropic-harness-design-long-running-apps]]
- [[tech-bridge-harness-engineering]]
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [[tech-bridge-jensen-huang-g20-agi]] — 온보딩 비유 (Jensen Huang, 2026-09-06)
- [[tech-bridge-agent-knowledge-four-ways]] — 쏟아붓기의 세 실패 양상 (2026-09-08)
- [[tech-bridge-minimax-m3-long-context]] — 늘리는 쪽의 처방 · [[long-context-agents]] (2026-09-08)
- [[tech-bridge-agent-to-agent-as-search]] — 프라이버시 상한 · [[agent-collaboration-as-search]] (2026-09-10)
- [[tech-bridge-company-brain-security]] — 스코프 있는 조직 컨텍스트 · [[company-brain]] (2026-09-10)

## 밀어 넣기에서 발견하게 하기로 — 게으른 프롬프터 (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

> 나는 **엄청나게 게으른 프롬프터가 되고 싶다.** 왜냐하면 제가 **모델이 스스로 기반을 다지는 데 필요한 도구와 맥락을 제공하는 작업을 완료했다면, 프롬프트에 그 내용을 미리 입력할 필요가 없기 때문입니다.** — [[ryan-lopopolo]] (04:24~04:38)

**컨텍스트를 프롬프트에 앞세워 넣는 것(frontload)을 스펙트럼의 가장 오른쪽**에 두고, 모델이 **문서 코퍼스를 도구로 탐색해 스스로 발견**하게 하는 쪽을 왼쪽에 둔다(06:24~06:46). → [[shift-left-interventions]]. 그리고 **에이전트가 읽을 문서의 형식**까지 설계한다 — 링크를 문단 끝 앵커로 빼 *"컨텍스트를 효율적으로"* 유지하고, 그 위치를 테스트로 강제(08:10~08:49; 진행자가 lost-in-the-middle과 연결).

⭐ 맺음의 한 줄이 이 페이지의 존재 이유를 요약한다 — *"[에이전트]들은 고객이 생각하는 '좋은 것'에 맞춰 **마지막 단계까지 적응하기 위해 항상 맥락을 필요로 합니다**"*(18:44~18:50). 모델이 좋아져도 **내가 원하는 것**은 모델이 알 수 없다(03:47~03:56). → [[tools-and-context-over-harness]]

## 잘라내기의 실패 — 토큰 최소화 (2026-09-24 · [[tech-bridge-tokenmaxxing-to-valuemaxxing]])

이 페이지는 *줄이는* 기법(compaction·trimming·reset)을 모아 왔고, IBM 편([[tech-bridge-agent-knowledge-four-ways]])은 *다 쏟아붓기* 의 실패를 세 갈래로 나눴다. 같은 IBM 계열 해설이 이번엔 **비용 때문에 잘라내기**의 실패를 말한다:

> 하지만 그들은 계속해서 [잘라내며] **작업 설명, 도메인 [제약], [아키텍처] 컨텍스트** 같은 중요한 정보를 삭제하기 시작합니다. (03:42~03:52)

빼도 되는 것(**[지나치게 큰] 도구 카탈로그 · 시대에 뒤떨어진 맥락**)과 빼면 안 되는 것의 구분이 요점이다 → [[token-minimization-trap]]. 그리고 개발자 역량의 첫 항목이 **"좋은 [컨텍스트] 위생"**(06:30~06:31), 시스템 효과성의 첫 항목이 **컨텍스트 관리**(05:32~05:36)다 — 이 페이지의 주제가 **비용 규율의 언어**로 번역된 자리. ⚠️ 소스는 compaction처럼 **정보를 보존하며 줄이는** 기법과 **삭제**를 구분하지 않는다.

## 매 반복마다 조립한다 — 툴박스와 context rot (2026-09-24 · [[tech-bridge-oracle-agent-memory-harness]])

[[ignacio-martinez|Ignacio Martinez]]([[oracle|Oracle]])는 컨텍스트 엔지니어링을 **하네스 7계층의 마지막 층**(34:10~34:14)으로 두고, 목표를 한 문장으로 준다 — *"컨텍스트 창을 가능한 한 최소화해서 풀고 있는 과제가 관련성을 유지하도록"*(11:49~11:59, en-orig 대조; ⚠️ ko는 *"가능한 한 많은 맥락을 제공하십시오"* 로 **정반대**).

두 가지를 이 페이지에 더한다.

- **왜 작게** — [[context-rot]]: 창에 많이 넣을수록 항목당 주의가 희석되고(25:34~25:48), 어텐션 행렬은 n²로 커진다(26:35~26:57). 09-08의 [[long-context-agents|늘리는 쪽의 처방]]과 정면으로 갈린다(→ [[context-rot]]의 ⚠️ Contradiction).
- **어떻게 작게** — [[toolbox-pattern]]: 도구·스킬을 벡터 인덱스에 두고 **에이전트 루프의 매 반복마다** 필요한 것만 retrieve해 넣고, 필요 없으면 *"일시적으로"* 뺀다(34:34~35:08). 09-23 Lopopolo의 *"작업 분류 → 동적 컨텍스트"*([[agent-loop-size]])가 **무엇을** 동적으로 고르는지였다면, 이것은 **어떤 메커니즘으로**(검색 인덱스) 고르는지다.

이 위키의 조달 태도 셋(고른다 / 쪼갠다 / 펼쳐 놓고 찾게 한다, 09-19)에 넣으면 툴박스는 **"고른다"를 매 턴 다시 하는 것**이다 — 한 번 조립한 컨텍스트를 들고 가지 않는다.

## 2026-09-29 — "컨텍스트가 스택 위로 올라갔다"

[[jerry-liu|Jerry Liu]]([[tech-bridge-llamaindex-document-context-layer]])의 관찰: 생성형 AI의 *"first two and a half years"* 에는 컨텍스트 창을 넘치지 않게 관리하는 것이 화두였지만, compaction·long context가 발전하면서 *"more and more of the conversation is actually how do you just hook up the right MCP servers and skills and tasks to the agent"*(03:15~03:21) — *"context is moving up the stack"*(02:55~02:57). 이 페이지의 **창 안 관리**(compaction·trimming) 축에서 **창 밖 조달**([[model-context-protocol|MCP]]·[[agent-skills|스킬]]·문서 파싱) 축으로의 이동이다 → [[document-context-layer]]. ⚠️ ko는 *two and a half* 를 **"1년 반"** 으로 옮겼다(03:01).

## 2026-10-01 — Anthropic 응용 AI 팀의 1년 회고 ([[tech-bridge-anthropic-dreaming-memory]])

[[lamis-mukta|Lamis Mukta]]의 논거: *"the intelligence alone is not going to compound because they need this context"*(02:18~02:22), 그 컨텍스트는 *"often kind of orthogonal to the model intelligence"*(02:26~02:30)라 새 모델도 조직에서 무엇이 필요한지 모른다 — 그래서 컨텍스트 엔지니어링은 모델이 좋아져도 *"multiplying the intelligence"*(02:46~02:51). 지난 1년의 네 정거장:

| 정거장 | 남은 교훈 | 드러난 한계 |
|---|---|---|
| CLAUDE.md | 사람이 읽고 사람·에이전트가 같이 쓰는 마크다운 — *"kind of unreasonably effective"*(03:39~03:40) | 세션 시작 주입 → *"context bloat"*(04:14~04:16) |
| memory tool | 언제 읽고 쓸지 에이전트가 정하는 **인밴드** 자율 | 자원 분할·세션 간 가시성 없음(15:37~16:41) |
| 스킬 | progressive disclosure — 책장에서 필요한 책만 꺼낸다(06:16~06:48) | 무엇이 스킬이 될지 아직 사람이 정한다(06:54~07:07) |
| 메모리 = 파일 시스템 | 전용 도구 대신 bash·grep 검색 — 검색이 progressive disclosure를 닮는다(07:47~07:49) | 프로덕션의 동시성·권한 → [[production-memory-guardrails]] |

그 위에 세션 밖의 [[agent-dreaming|dreaming]]. 요약의 첫 줄은 *"do the simple thing that works. Context management uh makes such a huge difference to your agent performance"*(24:55~25:02). 위 09-29 Jerry Liu의 *"컨텍스트가 스택 위로 올라갔다"* 와 같은 방향 — 창 관리에서 **지식·메모리 관리**로. ⚠️ ko는 24:56에서 *context management* 를 **"경영진 맥락"** 으로 옮겼다.

## 2026-10-02 — 도구 정의도 컨텍스트다: deferred context engine

[[tech-bridge-factory-software-factory]]의 [[tereza-tizkova|Tereza Tížková]]([[factory-ai|Factory]])는 소프트웨어 팩토리의 *"elephant in the room, context with agents"*(15:07~15:10)로 **도구 bloat**를 든다 — 수백 개 도구의 스키마·파라미터·긴 설명이 창을 채워 잘못된 도구 선택과 압축을 부른다. 처방은 도구에 적용한 progressive disclosure → [[deferred-tool-context]] (신규). 같은 발표의 *always improving* 축은 컨텍스트의 다른 두 층도 다룬다 — 코드베이스 자체(→ [[agent-readiness]])와 관찰로만 배우는 암묵지(plugins·AutoWiki). ⚠️ *"50% of tokens or more"* 는 벤더 수치.

## 2026-10-17 — 자원 한계로서의 컨텍스트, 그리고 넓은 외연 ([[tech-bridge-five-concepts-coding-with-ai-agents]])

[[cedric-clyburn|Cedric Clyburn]]([[ibm|IBM Technology]]): *"context management is the idea of understanding the resource limitations of an AI model's context window and all of those extra components that are being added in addition to your code base (…) such as tools or skills, or MCP servers to provide external data to the model. So, that's context engineering"*(04:02~04:26). 이어 skills·automations(cron·이벤트 트리거)·sub-agents를 모두 *"contextual engineering capabilities"*(07:03~07:07)로 묶는다. **automations까지 context engineering에 넣는 넓은 외연**이다(다른 소스와의 비교는 통합자가 확인). ⚠️ ko는 *context engineering* 을 "공학 … 맥락"(04:24~04:26)으로 쪼갠다.

## 2026-10-18 — "context engineering is also known as harness engineering" ([[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]: *"Okay, context engineering is also known as harness engineering. Like I feel like it's kind of the same thing. They've evolved over time, but basically what are some tips and tricks we can do to minimize the amount of context that's being used in these harnesses?"*(27:26~27:42) 그가 드는 기법은 prompt caching(정적 접두·섹션 해시·cache warming), 긴 출력은 파일로, 비싼 일은 서브에이전트로, *"always gardening and trimming"*(29:39~29:44), 캐시가 따뜻할 때 compaction이다. → [[prompt-caching]] · [[context-resets-and-compaction]]

> ⚠️ 긴장: [[harness-engineering]]은 하네스를 context engineering보다 넓은 우산(프로세스·오케스트레이션까지)으로 기록한다. Robinson의 용례는 **컨텍스트 최소화**에 한정된다. 같은 말을 다른 넓이로 쓴다.

## 2026-10-20 — 창이 망가지는 네 가지 방식 ([[tech-bridge-context-engineering-four-failure-modes]])

IBM 계열의 세 번째 컨텍스트 편이다. [[martin-keen|Martin Keen]](⚠️ 이름은 설명란에만)의 정의는 **시간축**을 넣는다: *"Context engineering is deciding what actually goes into this context window at each step of an agent's run."*(01:04~01:12) 한 번 조립하고 끝나는 것이 아니라 **매 단계**의 결정이다(Oracle 편의 "매 반복마다 조립한다"와 같은 방향).

실패 넷(poisoning · distraction · confusion · clash)과 처방 넷(validate · compact · curate · prune)은 → [[context-failure-modes]]. 결론은 *"all four fixes work by throwing something away"*(09:46~09:54)다.

⚠️ 축을 섞지 않는다. 09-08 [[tech-bridge-agent-knowledge-four-ways]]의 *쏟아붓기의 세 가지 실패 양상*은 **지식 조달** 축(무엇을 가져와 넣을까)이고, 이번 넷은 **창 위생** 축(한 실행 안에서 창이 어떻게 망가지나)이다. 09-23 [[token-minimization-trap]]은 반대로 **잘라내기**의 실패다. 세 분류의 대조표는 [[context-failure-modes]]에 있다.

## 2026-11-25 — *많은* 컨텍스트가 아니라 *걸러 낸* 컨텍스트 ([[tech-bridge-grace-ableidinger-vibe-vs-agentic-coding]])

IBM Technology 영상([[grace-ableidinger|Grace Ableidinger]])의 한국어 해설. ⚠️ **컨텍스트가 많으면 왜 안 되는지에 대한 화자의 설명(05:08~05:33)은 무캡션** 이라 결론과 방법만 남아 있다.

- 정의: *"컨텍스트는 모델이 답을 낼 때 기대는 정보입니다. 코딩 에이전트라면 파일, 테스트, 문서 그리고 내가 쓴 프롬프트까지요."*(04:57~05:05)
- 결론: *"그래서 목표는 많은 컨텍스트가 아니라 걸러낸 컨텍스트입니다. 판서의 깔때기처럼요."*(05:33~05:37)
- 방법 둘: *"하나는 에이전트의 작업 흐름에 사람이 확인하는 단계를 더 넣는 것. 다른 하나는 앞에서 본 서브 에이전트입니다."*(05:38~05:44)
- 서브에이전트의 몫: 코드베이스 구석을 파고든 뒤 짧은 요약만 들고 돌아와 *"메인 에이전트는 수많은 파일에 묻히지 않고 계획과 지위에만 집중합니다."*(05:50~05:54)[=지휘]
- IBM 글(ASR 추정 판독): *"에이전트는 강력하지만 독심술사는 아니다. 성공 기준을 분명히 정하고 최신 코드와 설계 문서를 건네라고요."*(05:57~06:03)

해설은 화자가 **사람의 분별력** 을 컨텍스트로 설명한다고 옮긴다 — 무엇을 넣을지 고르는 일이 사람의 몫이라는 뜻으로 읽힌다(위키의 읽기). → [[vibe-vs-agentic-coding]](신규)

## 2026-12-22 — 맥락을 데이터 팀이 맡는다: 웨어하우스 안의 지도 ([[tech-bridge-george-fraser-dont-connect-everything-warehouse-context]])

[[george-fraser|George Fraser]]([[fivetran|Fivetran]])의 발표를 따라가는 한국어 해설(내레이션 전달, 발표 원음 인용 0 — 발췌 자리 여섯 곳 약 2분 52초 — 영상의 25%가 무캡션. 원본 발표 `sMkeP2FQWbc` · Fivetran 문서는 미열람).

- **팀의 일로서의 맥락**: *"그래서 데이터 팀의 새 일은 AI의 맥락을 이어 주는 것이라고 말합니다."*(00:49~00:53) 맺음: *"대시보드를 만들던 데이터 팀의 일이 이제 AI에게 맥락을 주는 일로 바뀌고 있습니다."*(11:33~11:37)
- **지도는 데이터 옆에**: *"그러니 회사 데이터도 그 데이터의 지도도 데이터베이스에 넣어두면 됩니다."*(06:24~06:27) 시스템 프롬프트는 *"에이전트 루트를 보면 나머지는 다 나온다는 게 거의 전부입니다. 그래서 데이터가 바뀌어도 에이전트가 알아서 따라갑니다."*(07:48~07:53)
- **양**: *"얼마나 줘야 가장 좋은지는 아직 실험 중이지만 많이 필요하지는 않다고 해요."*(08:27~08:31)

이 위키의 컨텍스트 엔지니어링 소스들이 대개 하네스 · 세션 안의 일을 다뤘다면, 이 편은 그 일을 **조직의 한 팀(데이터 팀)과 기존 인프라(웨어하우스)** 에 맡긴다. → [[warehouse-as-agent-context]]
