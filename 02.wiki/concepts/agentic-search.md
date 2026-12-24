---
title: 에이전트 검색 (Agentic Search)
type: concept
category: architecture
tags: [retrieval, search, agent-loop, harness, bm25]
aliases: [agentic search, agentic retrieval, 에이전트 검색, 에이전트 기반 검색]
related: [retrieval-augmented-generation, agent-collaboration-as-search, agent-knowledge-sourcing, context-engineering, bm25, llm-as-search-user, corpus-as-filesystem-workspace, ir-evaluation-obsolescence]
first-seen: tech-bridge-bm25-agentic-search
sources: [tech-bridge-bm25-agentic-search, tech-bridge-knowledge-agents-not-coding-agents, tech-bridge-exa-perfect-search-for-agents, tech-bridge-llamaindex-document-context-layer, tech-bridge-sourcegraph-codebase-visibility, tech-bridge-braintrust-agentic-vs-vector-search-eval, tech-bridge-greptile-daksh-gupta-build-review-agent, tech-bridge-boris-cherny-lex-fridman-unship-claude-code]
created: 2026-09-21
updated: 2026-12-24
---

# 에이전트 검색 (Agentic Search)

**에이전트 루프 *안에서* 일어나는 검색.** 사람이 질문하고 결과를 읽는 검색이 아니라, **작업을 수행하던 에이전트가 필요해서 스스로 던지고 스스로 읽고 다시 던지는** 검색.

> 제 정의에 따르면 **에이전트 검색은 본질적으로 에이전트 루프 내부에서의 검색**입니다. 그러니까 에이전트가 코딩을 하거나 심층적인 조사를 하는 등 **어떤 작업을 수행하려고 하는 거죠.** 그리고 그 안에는 **에이전트가 해당 작업을 성공적으로 완료하기 위해 필요한 정보**가 담겨 있죠. — [[jo-bergum]], [[tech-bridge-bm25-agentic-search]] (01:03~01:23)

> 📌 **이 위키가 검색을 독립된 주제로 다루는 첫 페이지다.** 지금까지 검색은 늘 **무언가의 부품**이었다 — [[retrieval-augmented-generation|RAG]]는 [[agent-knowledge-sourcing|지식 조달]] 4갈래 중 하나였고, [[reference-graph-vs-vector-search]]는 코드 인덱싱의 방법론이었고, [[agent-collaboration-as-search]]는 멀티 에이전트를 검색으로 **비유**한 것이었다. 여기서는 **검색을 20년 해 온 사람이 검색 자체를 놓고 말한다.**

## 세 가지 부품

> 훌륭한 에이전트 기반 검색 시스템을 구축하려면 기본적으로 **세 가지**가 필요합니다. (01:28~01:31)

| 부품 | 무엇을 하나 | 이 위키의 페이지 |
|---|---|---|
| **유능한 모델** | 도구를 쓰고 **쿼리를 구성한다** | [[llm-as-search-user]] |
| **하네스** | 검색·탐색 기능을 모델에 **어떻게 노출하는가** — 툴 호출 또는 **코드 모드** | [[agent-harness-design]] · [[corpus-as-filesystem-workspace]] |
| **검색 엔진** | **수십억 개 문서**를 효율적으로 뒤진다 | [[bm25]] · [[hornet]] |

**이 삼분할이 이 위키에 중요한 이유는 책임이 어디로 가는지를 바꾸기 때문이다.** 정확도가 떨어졌을 때 그것이 모델 탓인지, 하네스 탓인지, 엔진 탓인지가 **분리 가능해진다** — [[retrieval-not-reasoning-bottleneck]]이 바로 그 분리를 실험으로 보여 준다.

## 무엇이 달라지는가 — 검색이 한 번이 아니다

> [BrowseComp-Plus] 데이터 세트에서는 이러한 수수께끼 같은 질문 중 하나가 **검색 경로(search trajectory)** 가 됩니다. 모델이 **쿼리를 실행하고, 응답을 받고, 그 응답을 읽고, 쿼리를 재구성하고, 컨텍스트 창을 채우거나 답을 찾을 때까지 이 과정을 계속하기 때문**입니다. (08:02~08:19)

| | 고전적 검색 | 에이전트 검색 |
|---|---|---|
| 단위 | **쿼리 하나 → 순위 목록 하나** | **궤적(trajectory)** — 쿼리 여러 개의 연쇄 |
| 읽는 쪽 | 사람 (파란 링크 10개를 훑는다) | **모델** (읽고 재구성한다) |
| 종료 조건 | 사람이 만족 | **컨텍스트가 차거나 답을 찾거나, 둘 중 먼저** |
| 평가 | nDCG | **작업을 해냈는가** → [[ir-evaluation-obsolescence]] |

## 두 이름이 같은 것을 가리킨다

화자는 *"agentic search 또는 agentic **retrieval**"* 을 나란히 쓰고 **둘을 구분하지 않는다**(00:56~00:58, 17:19~17:22). ⚠️ **ko 자막은 두 단어를 같은 말로 옮겨 이 병렬 자체가 사라진다.** → [[tech-bridge-bm25-agentic-search]]

## 이 위키의 인접 프레이밍과

[[agent-collaboration-as-search]]([[jean-denis-greze|Greze]], 09-10)가 *"대부분의 LLM 시스템은 그냥 검색 문제"* 라고 했을 때 그것은 **멀티 에이전트를 설명하기 위한 재해석**이었다. 여기서는 **같은 문장이 비유가 아니라 직업**이다 — 그리고 [[jo-bergum|Bergum]]은 그 문장에서 멈추지 않고 **엔진·하네스·모델로 쪼갠 다음 어디가 병목인지 측정한다.**

같은 날 [[benjamin-clavie|Clavié]]는 **반대 방향**에서 온다 — 검색 품질이 아니라 **검색의 조직**이 병목이라고 본다([[orchestrator-searcher-split]]). **두 소스를 겹치면 에이전트 검색의 실패가 세 곳에서 날 수 있다**: 엔진이 나쁘거나(품질), 쿼리를 못 쓰거나(하네스), **문제를 안 쪼갰거나**(조직).


## 사람용 엔진이 에이전트에게도 최적일 리 없다 (2026-09-22 추가)

[[will-bryk|Bryk]]([[exa|Exa]])이 같은 결론에 **다른 근거**로 온다 — 정의가 아니라 **워크로드의 모양**이다.

> 이게 사람들이 검색할 때의 모습이에요. **간단한 쿼리**를 검색합니다. **이것이야말로 구글이 만들어진 이유죠.** (…) **하지만 AI 시스템은 완전히 다르잖아요?** 마치 **정보를 게걸스럽게 먹어대는 미친 생물**처럼 보이는데, **인간에게 최적화된 검색 엔진이 AI 시스템에도 최적이라면 정말 말도 안 되는 일일 거예요.** — [[tech-bridge-exa-perfect-search-for-agents]] (09:12~09:30)

그리고 **왜** 다른지에 대해 [[jo-bergum|Bergum]]이 주지 않은 답을 준다 — **목적함수가 다르다.** *"AI 시스템은 SEO를 원하지 않습니다. 광고를 원하지 않아요"*(09:46~10:00). → [[search-as-recommendation-engine]]

### ⚠️ 그런데 이 소스에는 궤적이 없다

**위 표의 핵심 행(*단위 = 궤적*)이 이 소스에는 한 번도 나오지 않는다.** 검색은 **한 방에 끝나는 호출**로 그려지고, 에이전트는 결과를 읽고 재구성하는 주체가 아니라 **답을 받아 가는 소비자**다.

| | [[jo-bergum\|Bergum]] (09-21) | [[will-bryk\|Bryk]] (09-22) |
|---|---|---|
| 에이전트가 하는 일 | 쿼리 → 읽기 → **재구성** → 반복 | **한 번 묻고 받는다** |
| 엔진이 주는 것 | 검사 가능한 결과 | **100 토큰** → [[retrieval-side-context-compression]] |
| 실패의 소재 | 모델·하네스·엔진으로 **분리** | **엔진 품질** |

**이 차이는 제품 모양의 차이로 보인다** — 한쪽은 에이전트가 반복해서 두드리는 **프리미티브**를, 한쪽은 한 번에 답을 주는 **완성된 결과**를 판다. ⚠️ **두 소스 어느 쪽도 이 구분을 말하지 않는다.**

## 도구가 기본적이어도 된다 — RAG 프레임워크 쪽의 동의 (2026-09-29 추가)

[[jerry-liu|Jerry Liu]]([[llamaindex|LlamaIndex]], [[tech-bridge-llamaindex-document-context-layer]])가 [[jo-bergum|Bergum]] 쪽에 선다 — *"the retrieval complexity has started to get baked into the agent layer"*(02:29~02:33), *"Even if the retrieval tools are basic, uh the agent can input the right queries to basically loop upon itself"*(02:48~02:54). 더 나아가 **인덱싱(파싱) 품질이 좀 떨어져도** *"a sufficiently good agent … can always dive deeper into the document"*(15:48~15:53)라고 본다 → [[tiered-document-parsing]]. 위 표의 *궤적* 이 **검색에서 파싱까지** 확장된 것.

⚠️ 위 09-22 절의 대비([[will-bryk|Bryk]] — 엔진이 한 번에 답을 준다)와 나란히 두면, 에이전트를 **재조사자**로 두는 쪽(Bergum·Liu)과 **소비자**로 두는 쪽(Bryk)이 갈린다. Liu는 판매자이고 측정은 없다.

## References

- [[tech-bridge-bm25-agentic-search]] · [[tech-bridge-knowledge-agents-not-coding-agents]] · [[tech-bridge-exa-perfect-search-for-agents]]
- 인물·조직: [[jo-bergum]] · [[hornet]] · [[benjamin-clavie]]
- 하위: [[bm25]] · [[llm-as-search-user]] · [[retrieval-not-reasoning-bottleneck]] · [[context-window-as-floppy-disk]] · [[corpus-as-filesystem-workspace]] · [[ir-evaluation-obsolescence]] · [[which-bm25-problem]]
- 관련: [[retrieval-augmented-generation]] · [[agent-collaboration-as-search]] · [[agent-knowledge-sourcing]] · [[agent-harness-design]] · [[reference-graph-vs-vector-search]]

## 검색 범위 밖의 코드 — 엔터프라이즈 규모 (2026-10-09 · [[tech-bridge-sourcegraph-codebase-visibility]])

[[dan-adler|Dan Adler]]([[sourcegraph|Sourcegraph]])가 코딩 에이전트 쪽에서 같은 전제를 말한다: *"if we know anything about LLMs is that they just love to search. It's like a new hire getting up to speed on the codebase. It's how agents build models of the world."*(07:05~07:15) — 에이전트는 *"GP gp gp gp gp gp[=grep] its way to codebase understanding"*(07:22~07:26).

새로 붙는 축은 **범위**다. 이 페이지의 반복 검색은 *닿을 수 있는 코퍼스* 안에서의 일인데, 수만 저장소는 *"way too much to fit into a context window or even just to clone and GP in real time"*(02:45~02:52) — **검색 루프가 아무리 좋아도 인덱스 밖은 0이다.** *"understanding is a context problem. You can't gp what you literally cannot see."*(07:31~07:36) → [[code-knowledge-graph]] · [[large-scale-code-changes]]

⚠️ 같은 화자가 AGENTS.md류 파일을 *"barely moving the needle"*(07:20~07:22)라 깎는다 — [[code-only-index-blind-spot]]의 Contradiction 참조.

## 코딩 에이전트에서 벡터와 맞붙인 실험 (2026-10-17 · [[tech-bridge-braintrust-agentic-vs-vector-search-eval]])

[[jess-wang|Jess Wang]]([[braintrust|Braintrust]])은 agentic search를 *"works more like a human would"*(10:35~10:37)로 설명한다. *"you give an LLM tools like uh GP find lscat[=grep, find, ls, cat] um bash commands and it basically explores explores your codebase like a human would."*(10:39~10:51) 이 페이지의 *궤적* 정의와 같다. Claude Code는 이것이 기본값이다(*"claude code uses agentic search by default"* 12:17~12:20).

vector search와 같은 하네스에서 비교한 결과는 **정확도 같음, 비용은 agentic이 4분의 1**이었다(14:51~15:01). agentic 쪽의 이점은 *"connective tissue"*(16:04~16:08)로, 함수 이름을 grep하고 전체 함수를 읽고 호출을 따라 다른 파일로 간다(15:44~15:54). 이 페이지의 삼분할(모델·하네스·엔진)로 보면 **모델과 하네스를 고정하고 엔진만 바꾼 실험**이다 → [[reference-graph-vs-vector-search]] · [[eval-experiment-anatomy]]

⚠️ 약 20행, 1회 시행, 약한 vector 구현(화자 인정). 화자가 계기로 든 Cursor 트윗을 *"semantic search also known as agentic search"*(08:54~08:58)라고 소개하지만, 화자 자신의 정의에서 semantic은 벡터 쪽이다. 이 표현을 agentic search의 별칭으로 옮기지 말 것.

## "grep은 부정확하고 비싸다" — 인덱스를 파는 쪽의 반론 (2026-11-04 · [[tech-bridge-greptile-daksh-gupta-build-review-agent]])

[[daksh-gupta|Daksh Gupta]](설명란 근거, [[greptile|Greptile]]): *"people consider GP[=grep] to effectively solved all of codebase context. I actually think that's not true"*(08:38~08:42) *"GP[=grep] is extremely imprecise. And second, it's very expensive."*(08:43~08:46) 코딩 에이전트 트레이스를 보면 *"the vast majority of tokens used by coding agents are all the same. GP[=grep], file read, cache, write for the file contents."*(08:56~09:03) 대안으로 *"slightly more surgical methods of figuring out where you should be reading."*(09:20~09:23)을 말하고, 자사 지식 베이스로 넘어간다.

> ⚠️ **Contradiction(약).** 바로 위 10-17 Braintrust 실험은 grep 계열 agentic search가 벡터 검색과 정확도가 같고 비용이 4분의 1이었다고 했다. 비교 상대가 다르다(저쪽은 벡터 검색, 여기는 사전 구축 지식 베이스). 이 발언에는 측정이 없고, 발표자는 인덱스 쪽 제품을 판다. 저쪽 실험은 약 20행 1회 시행이다. 어느 쪽도 결론이 아니다.

⚠️ GDP를 끌어온 규모 논증(*"a non-trivial percent of GDP growth is GP[=grep], file read, cach[=cache] write."*(09:03~09:06))은 출처 · 수치가 없는 수사다. 토큰 판매자의 *"adverse incentives"*(09:13)도 넌지시 던진 말이고 근거가 없다.

## 2026-12-24 — Claude Code도 벡터 DB에서 grep으로 ([[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]: *"For a while we had RAG, so we had like a vector database"*(08:25~08:27) *"pretty quickly we realize we don't need this. You just have text files and you grep and that's actually enough."*(08:31~08:36)
- 10-17 Braintrust 실험과 같은 방향이고, 11-04 Greptile의 *grep은 부정확하고 비싸다* 와는 긴장이 있다. ⚠️ 이 편에는 비교 지표가 없어 어느 쪽도 가르지 못한다.
