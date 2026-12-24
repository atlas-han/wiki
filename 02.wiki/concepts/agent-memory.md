---
title: Agent Memory
type: concept
category: pattern
tags: [memory, agent, experience, retrieval, cache]
aliases: [에이전트 메모리, Memory]
related: [retrieval-augmented-generation, agent-knowledge-sourcing, context-engineering, agent-distributed-systems, skill-self-improvement, no-silent-write, company-brain, sweeper-agent, files-vs-database-agent-memory, context-rot, agent-dreaming, production-memory-guardrails, trace-to-memory-loop, langsmith]
first-seen: tech-bridge-agent-knowledge-four-ways
sources: [tech-bridge-agent-knowledge-four-ways, tech-bridge-agents-as-distributed-systems, anthropic-managed-agents, tech-bridge-knowledge-work-agent-infrastructure, tech-bridge-cursor-legacy-refactoring, tech-bridge-company-brain-security, tech-bridge-agent-to-agent-as-search, tech-bridge-zuckerberg-muse-in-daily-use, tech-bridge-tokens-should-have-jobs, tech-bridge-oracle-agent-memory-harness, tech-bridge-anthropic-dreaming-memory, tech-bridge-cooking-with-codex, tech-bridge-langchain-learning-agent-memory, tech-bridge-lee-robinson-always-on-agents, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-context-engineering-four-failure-modes, tech-bridge-zuckerberg-wang-muse-wonder-cheeky-pint, tech-bridge-annie-wang-harness-four-designs, tech-bridge-nick-saraev-shortest-claude-code-course, tech-bridge-steve-yegge-software-factories-trash-mountain, tech-bridge-boris-cherny-lex-fridman-unship-claude-code]
created: 2026-09-08
updated: 2026-12-24
---

# Agent Memory

**에이전트가 스스로 겪고 저장한 경험**을 나중에 다시 쓰는 것. [[retrieval-augmented-generation|RAG]]와 메커니즘이 아니라 **출처**로 갈린다.

> **메모리란 에이전트가 스스로 수집하고 이전에 발생했던 일들을 나중에 사용하기 위해 저장해 둔 정보**입니다. — [[tech-bridge-agent-knowledge-four-ways]]

## 읽기와 쓰기의 순환

[[tech-bridge-agent-knowledge-four-ways]]의 500 에러 예제가 한 바퀴를 다 보여준다.

**읽기** — 지난번의 진짜 원인:

> 지난번에 똑같은 오류가 발생했을 때, **실제 원인은 여기 런북에 기록되지 않은 내용**이었을 수도 있습니다. 그리고 그 문제는 어쩔 수 없이 **어려운 과정을 거쳐 해결**해야 했습니다. 음, **그 기억은 우리에게 그 힘든 길이 무엇이었는지 알려줄 수 있죠.**

**쓰기** — 이번의 수정:

> 이 성가신 500 오류가 마침내 해결되면, 메모리는 **실제로 어떤 수정 사항이었는지도 기록**할 수 있습니다. 그래서 에이전트는 **다음번에 그 정보를 활용**할 수 있습니다. 그러니까 기본적으로 **경험이 에이전트의 기억 속에 축적되는 겁니다.**

**메모리가 값진 순간은 문서가 틀렸을 때**라는 점이 예제에 내장돼 있다 — 런북에 없던 것이 진짜 원인이었다. 이는 [[retrieval-augmented-generation|RAG]]의 보완재가 아니라 **경쟁 정보원**이 될 수 있다는 뜻이다.

## 이 위키의 다른 메모리 논의와의 관계

세 소스가 메모리를 서로 다른 층에서 본다.

| 소스 | 메모리를 무엇으로 보는가 |
|---|---|
| [[tech-bridge-agent-knowledge-four-ways]] | **지식의 한 출처** — 사람이 적은 것(RAG)과 대비되는 *겪은 것* |
| [[tech-bridge-agents-as-distributed-systems]] ([[agent-distributed-systems]]) | **무효화 가능한 캐시** — 낡으면 틀린다 |
| [[anthropic-managed-agents]] ([[context-engineering]]) | **memory tool** — 컨텍스트를 파일에 써서 세션 간 학습 |

**둘째 관점이 첫째의 빈 자리를 정확히 찌른다.** 경험을 축적하는 것이 좋다는 첫 소스의 서술에는 *언제 그 경험이 더 이상 참이 아닌가*가 없다. 500 에러의 원인이 **인프라가 바뀌어 달라졌다면**, 저장된 기억은 도움이 아니라 오답의 근거가 된다.

## [[skill-self-improvement]]와의 대비 — 사람 게이트의 유무

[[tech-bridge-six-agent-skills]]의 `task-observer`도 실패에서 배워 저장한다. 다른 것은 **승격 경로**다.

| | task-observer ([[skill-self-improvement]]) | 이 페이지의 메모리 |
|---|---|---|
| 무엇이 쌓이나 | 교훈 → `log.md` | 경험 → 메모리 저장소 |
| 반영 | **사람이 검토한 뒤** 스킬·규칙으로 승격 | **에이전트가 직접 쓰고 직접 읽는다** |
| 이유 | *"하나의 잘못된 결과가 (…) 영원히 따르는 규칙으로 자동 설정되는 것을 방지"* | (소스가 이 문제를 제기하지 않는다) |

즉 **자동 축적의 위험을 한쪽 소스는 설계로 다루고 다른 쪽은 다루지 않는다.** [[tech-bridge-agent-knowledge-four-ways]]가 메모리를 좋은 것으로만 그리는 대목은 이 대비 없이 읽으면 안 된다.

## 미해결 사항

- **무엇을 저장할지 누가 정하는가.** 소스에 없다.
- **틀린 기억**의 처리 — 검증·정정·삭제.
- **무효화** — [[agent-distributed-systems]]가 제기했고 [[tech-bridge-agent-knowledge-four-ways]]는 침묵한다.
- **RAG와 충돌할 때의 우선순위** → [[retrieval-augmented-generation]]의 같은 항목.
- 저장 형식·범위(세션/프로젝트/조직)와 여러 에이전트 간 공유.

## 조직 규모와 잡 규모 — 두 가지 새 형태 (2026-09-08)

이날 들어온 두 소스가 이 페이지에 서로 다른 크기의 메모리를 하나씩 더한다.

**① 조직 규모 — 행동 기록** ([[tech-bridge-knowledge-work-agent-infrastructure]])

모든 앱에 걸친 에이전트 행동을 한곳에 로깅하면 그 로그가 곧 메모리가 된다.

> 이를 통해 첫째, **에이전트가 기억을 얻습니다.** 비슷한 작업이 전에 어떻게 되었는지, 무엇이 성공적이었는지 되돌아보고 다시 재현할 수 있습니다.

지식 노동에서 이것이 없을 때의 상태가 명시된다 — *"에이전트에게는 기억이 없습니다. 거의 매번 백지 상태에서 시작합니다."* → [[agent-action-record]]. 여기서 메모리는 **개인이 아니라 조직 단위로 집계되고 세 층위**(도구 일반 / 회사 / 개인)를 갖는다.

**② 잡 규모 — `memories.md`** ([[tech-bridge-cursor-legacy-refactoring]])

[[cursor-cloud|Cursor]]의 automation은 각각 **`memories.md` 파일**을 갖는다.

> 이것이 automation이 **실행할 때마다 더 나아지는 방법**입니다. 무언가를 놓쳤거나 *"Slack에 이렇게 표현한 게 마음에 안 들었어"* 라고 후속으로 말해야 했다면 **그 피드백에서 배우고 다음 실행마다 더 나아집니다.**

이 위키가 본 메모리 구현 중 **반복 실행되는 잡에 귀속된 것은 처음**이다 — 사용자에게도 세션에도 아니고 *스케줄된 작업* 에 붙는다. → [[scheduled-agent-automations]] · [[skill-self-improvement]]

같은 소스가 팀 학습용 **`continual learning` 플러그인**도 언급한다 — `AGENTS.md`에 작업·글쓰기·코딩 스타일을 축적하며 **팀 플러그인 또는 개인 플러그인**으로 범위를 고를 수 있다.

> ⚠️ 어느 쪽도 **잘못 학습했을 때의 정정 경로**를 제시하지 않는다. 무효화·망각 정책은 이 위키의 어떤 소스에서도 아직 다뤄지지 않았다.

## 자동 저장의 조직적 실패와 첫 정정 실패 사례 (2026-09-10)

2026-09-09 업로드 두 소스가 이 페이지의 미해결 항목 둘에 각각 답과 사례를 준다.

**"무엇을 저장할지 누가 정하는가"** — [[tech-bridge-company-brain-security]]가 답을 놓는다: **에이전트가 제안, 사람이 이름을 걸고 결정.** 그 근거는 자동 저장이 조직에서 두 가지로 실패한다는 관찰이다.

> [팀 에이전트가 메모리를 자동 저장하면] 여전히 격리돼 있어서 회사 두뇌가 아니라는 겁니다. **사일로가 하나 더** 생긴 거죠. 예를 들어 Claude Tag는 **채널당 메모리**가 있어요. (…) 이제 그 한 채널의 또 다른 사일로입니다.

> 자동 추가하게 두면 **무슨 일이 있었는지 전혀 알 수 없습니다.** (…) **그 에이전트의 메모리 안에 있으면 운이 좋은** 세계.

→ [[no-silent-write]]. 이 페이지가 [[skill-self-improvement]]와 대비해 *자동 축적의 위험을 한쪽만 설계로 다룬다* 고 적은 자리에, **조직 규모에서는 자동 축적 자체를 금지**하는 소스가 들어왔다. 그리고 [[claude-tag]]의 채널당 메모리는 이 위키가 그 제품에 대해 아는 첫 **메모리 구조** 사실이다.

**"틀린 기억의 처리"** — [[tech-bridge-agent-to-agent-as-search]]가 **첫 실사례**를 준다.

> 제 개인 위키는 제 에이전트 이름을 지금 **Apex**로 알고 있는데, 한 달 전에 **Ivy**로 바꿨어요. 제 설정의 메모리 뱅크 어딘가에 Apex가 살아 있어서 **없앨 수가 없습니다.** Apex야 괜찮고 웃긴 얘기지만, **사업에 대한 정말 틀린 정보라면 훨씬 어렵습니다.**

*"영원히 오염된다"* 는 표현이 붙는다. 이 페이지가 미해결로 둔 무효화·정정이 **왜 어려운지**의 구체 — 어디에 남았는지 모른다 — 가 처음 기록됐다. ⚠️ 여전히 해법은 어느 소스에도 없다.

같은 소스의 [[sweeper-agent|청소부 에이전트]]는 이 페이지의 *여러 에이전트 간 공유* 항목에 대한 첫 구체적 답이다 — 개인 사일로의 메모리를 정책에 따라 조직 공유 지식으로 **승격**한다.

## References

- [[tech-bridge-agent-knowledge-four-ways]] — 메모리를 RAG와 출처로 가른 첫 소스
- [[tech-bridge-agents-as-distributed-systems]] — 메모리=무효화 가능한 캐시
- [[anthropic-managed-agents]] — memory tool
- 관련: [[agent-knowledge-sourcing]] · [[retrieval-augmented-generation]] · [[context-engineering]] · [[skill-self-improvement]] · [[agent-distributed-systems]]
- [[tech-bridge-company-brain-security]] — 자동 저장 금지, 제안→사람 승인 (2026-09-10)
- [[tech-bridge-agent-to-agent-as-search]] — Apex/Ivy 영구 오염 사례, 청소부 에이전트 (2026-09-10)

## 주기적 압축 — 하루 경계에서 도는 정리 (2026-09-17)

[[tech-bridge-zuckerberg-muse-in-daily-use]]가 [[muse|Muse]]의 메모리 쓰기 경로를 **시각과 함께** 준다.

> **매일 저녁 그날 한 모든 것을 살펴보고 그것을 메모리로 압축(compact)합니다. 그리고 이건 사람이 잘 때 생각하고 압축하는 방식과 비슷합니다.**

이 페이지가 [[tech-bridge-agent-knowledge-four-ways]]에서 받은 정의(*에이전트가 스스로 겪고 저장한 경험*)에 **언제 쓰는가**가 붙는다 — 500 에러 예제는 **사건이 끝나는 순간** 기록했고, 여기서는 **하루가 끝나는 시각에 일괄**한다.

저장소가 갈린다 — *"자격증명 같은 건 Muse 에이전트의 데이터베이스나 메모리가 아니라 안전한 자격증명 저장소에 둡니다."* **메모리는 민감 정보의 자리가 아니다.**

무엇을 남길지는 **모델이 정하고**(*"대체로는 그것이 스스로 정합니다"*), 그 판정 품질이 **모델 개선의 지표**가 된다 — *"맞는 것을 기억하고 무관한 것은 기억하지 않는 데 더 효율적이 될 겁니다"*([[muse-spark|Muse Spark 1.3]]).

→ [[nightly-memory-consolidation]] ⚠️ 사용자 가시성·되돌리기·판정 검증은 소스에 없다.

## 역할로 분리된 쓰기 — 드리머 (2026-09-18 · [[tech-bridge-tokens-should-have-jobs]])

[[token-roles]]의 회고(dreaming)에 **정의**가 붙는다.

> 여기에는 자연스럽게 실행을 담당하는 실행자가 있고, 그리고 **드리머(dreamer)** 가 있습니다. 드리머는 **실제로 실행자의 작업과 기록(transcript)을 검토**할 수 있으며, 그 과정에서 **발견한 내용을 메모리에 저장**할 수 있습니다. **이 메모리는 다음 라운드에서 실행자에 의해 다시 활용됩니다.** (03:31~03:46)

이 페이지의 쓰기 경로들과 나란히:

| 소스 | 누가 쓰는가 | 언제 |
|---|---|---|
| [[tech-bridge-agent-knowledge-four-ways]] | 실행한 에이전트 자신 | 사건이 끝나는 순간 |
| [[nightly-memory-consolidation\|Muse]] (09-17) | 같은 에이전트 | 하루 끝, 일괄 |
| **드리머** (09-18) | **별도 역할** — 실행자의 기록을 읽는 다른 토큰 | 라운드 사이 |

**쓰는 주체가 실행자와 분리**된 첫 서술이다 — [[generator-evaluator-pattern]]이 *평가* 를 분리한 것과 같은 논리를 *기억* 에 적용한 셈이다. 사용 사례는 채용 에이전트(*"지원자가 적합한지 여부와 양측 간의 적합성에 대한 피드백"*, 03:52~03:57). 그리고 이 역할이 [[managed-agents|Claude Managed Agents]]에 **기본 제공**된다(11:08~11:12).

> ⚠️ 무엇을 남길지의 판정, 무효화, 틀린 기억 처리 — 이 페이지의 기존 빈자리가 그대로다. ⚠️ ko가 *dreamer* 를 **"몽상가"**, *writing learnings to memory* 를 *"기억해 두어"* 로 옮겼다.

## 4R · 세 수명 · 저장 위치 — 메모리 엔지니어링이라는 분과 (2026-09-24 · [[tech-bridge-oracle-agent-memory-harness]])

[[ignacio-martinez|Ignacio Martinez]]([[oracle|Oracle]])가 이 페이지의 정의에 **동사 넷**을 준다 — 에이전트가 정보를 ***retain, reuse, refine and recall***(보유·재사용·정제·회수)하게 하는 메커니즘과 시스템 전체(22:26~22:47, en-orig 대조). 목적은 *"3시간 씨름한 문제가 다음번에는 더 쉬워지도록"*(22:58~23:05).

이 페이지가 **출처**(겪은 것 vs 적힌 것)로 메모리를 갈랐다면, 이 소스는 **수명과 저장 위치**로 가른다:

| 수명 | 예 | 저장 위치 |
|---|---|---|
| 단기 | 코딩 에이전트의 to-do 목록 — *"장기 저장할 필요는 없다"*(23:50~23:59) | 파일 |
| 장기 · 일화 | 이전 대화 — Claude에서 과거 대화로 워크플로·스킬을 다듬는다(24:03~24:24) | DB |
| 장기 · 절차 | 마음에 든 프런트엔드 작업의 **대화 전체를 반복 가능한 워크플로로**(24:33~24:54) | DB → 스킬 |
| **공유** — *"비교적 새로운"* | 서브에이전트 ↔ 부모, 두 에이전트의 협업(23:15~23:29) | ⚠️ 말하지 않음 |

→ [[files-vs-database-agent-memory]] — 단기는 파일, 장기로 **승격**되면 DB. 이 페이지의 미해결 *"여러 에이전트 간 공유"* 에 **이름(shared memory)은 붙었지만 저장·일관성 설계는 비어 있다.**

**관리형 해법이 없을 때 엔지니어가 내려야 할 결정 목록**(28:06~28:30) — *언제 압축하나, 언제 요약하나, 요약기는 어떻게 쓰나, 무엇을 남기고 무엇을 버리나, 이전 대화에서 무엇을 언제 추출하나, 토큰은 몇 개 쓰나.* 이 페이지의 *"무엇을 저장할지 누가 정하는가"* 를 **실무 체크리스트**로 풀어 놓은 것이다. 벤더의 답은 **Oracle Agent Memory Package의 컨텍스트 카드**(주제 · 요약+현재 의도 · 사실/선호/기억 · **미해결 질문을 추적하는 일화 기억** · 최근 메시지, 28:51~29:44) — ⚠️ *"단 한 줄의 코드로"*(28:32~28:38)는 당사자 주장, 효과 측정 없음. → [[oracle]]

그리고 메모리가 왜 필요한가의 논거로 **창 확장론을 반박**한다 — *"1500만 컨텍스트 윈도우"* 를 믿는 사람들에게 *컨텍스트 창은 단기 기억의 한 유형일 뿐*이고 커질수록 [[context-rot|썩는다]](25:02~25:48).

> ⚠️ 이 페이지의 오래된 빈자리가 **그대로다** — 승격은 있고 **강등·무효화·틀린 기억 정정은 없다.**

## 세션 밖에서 고친다 — 인밴드의 한계와 dreaming (2026-10-01 · [[tech-bridge-anthropic-dreaming-memory]])

[[lamis-mukta|Lamis Mukta]]([[anthropic|Anthropic]])가 이 페이지의 쓰기 경로에 **"어디서 쓰는가"** 라는 축을 준다. 세션 안에서 에이전트가 직접 쓰는 **인밴드** 메모리(memory tool, *"autonomy proved to work really well"* 05:13~05:16)는 과제와 메모리 큐레이션이 자원을 나누고, *"they just won't see patterns that happen across sessions"*(16:21~16:22). 그래서 세션 밖에서 배치로 트랜스크립트를 훑는 **dreaming**을 병렬로 둔다. → [[agent-dreaming]]

| 소스 | 누가 쓰는가 | 언제 | 사람 게이트 |
|---|---|---|---|
| Muse (09-17) | 같은 에이전트 | 하루 끝 | 서술 없음 |
| 드리머 (09-18) | 별도 역할 | 라운드 사이 | 서술 없음 |
| **dreaming (10-01)** | 오케스트레이터 + 서브에이전트 | 배치·비동기, *"next day"* | ⭐ **변경 제안 + 근거 트랜스크립트 + 빈도 통계 → 사람이 수락/거부**(22:57~23:21) |

이 페이지의 오래된 빈자리 중 둘에 처음으로 답이 붙는다: **틀린·낡은 기억의 정정**(*"some pass that checks that everything that's written there is still correct"* 17:40~17:45, *"cut things that are no longer relevant"* 26:17~26:21)과 **여럿이 쓸 때**(버전·해시 동시성·층별 권한 → [[production-memory-guardrails]]). 저장 형식은 **파일 시스템의 마크다운**, 검색은 bash·grep(07:30~07:39). ⚠️ 효과 수치 없음, 당사자 발표.

## 제품 기본값 — 꺼져 있고, 도구 대화는 건너뛸 수 있다 (2026-10-11 · [[tech-bridge-cooking-with-codex]])

[[codex|Codex]] memories(2026-06 기준, [[gabriel-chua|Gabriel Chua]]): *"it is off by default"*(15:28~15:31). 안전 옵션 — *"skip uh generating memories in chats that involve tools because sometimes the tools might return information that you might not want persisted over time"*(16:16~16:26) → [[production-memory-guardrails]] · [[prompt-injection]](도구 출력 = 신뢰할 수 없는 입력이 기억으로 굳는 경로를 막는 설정). 비용: *"memories, uh, and Chronicle will use up a little bit more of your token budget"*(18:39~18:44). **Chronicle**(Pro, research preview)은 텍스트가 아니라 **화면 맥락**을 기억한다 — *"memories and context isn't just textural. It's also about what we're doing, what's on screen"*(15:40~15:46).

## 세 분류 · working vs long-term · 종류별 게이트 (2026-10-12 · [[tech-bridge-langchain-learning-agent-memory]])

[[jake-broekhuizen|Jake Broekhuizen]]([[langchain|LangChain]])이 인지과학에서 빌린 분류를 완결된 형태로 준다 — *"A taxonomy that we borrow from cognitive science"*(04:25~04:29):

| 분류 | 정의 | 담는 것 |
|---|---|---|
| semantic | *"what the agent knows"*(04:36~04:37) | 사실 · 선호 |
| episodic | *"what the agent has experienced"*(04:51~04:53) | 학습된 패턴 · 과거 상호작용 · 예시 |
| procedural | *"how the agent should behave"*(05:00~05:02) | 지시 · 스킬 · 규칙 |

그리고 *"Procedural memory is where actually most of the visible gains come from"*(05:12~05:17). working memory(스크래치패드·도구 결과·검색 파일)와 long-term memory(스토어의 지시·스킬)를 나누고, 트레이스를 *"a record of how our working memory changed"*(07:13~07:18)로 본다 — *"Some part of that should stay as history. Some part of that should become durable long-term context."*(07:18~07:24) → [[trace-to-memory-loop]]

이 페이지의 오래된 미해결 *"무엇을 저장할지 누가 정하는가"* 에 두 겹의 답: **필터**(*"most evidence should stay as history"* 08:44~08:46)와 **종류별 게이트**(procedural 변경은 *"some level of human in the loop"* 14:32~14:37, ⚠️ 근거는 화자 추정 *"about 75% of the behavior"*). [[no-silent-write]]가 **범위**(공유 지식)로 사람 승인을 걸었다면 이 소스는 **종류**(procedural)로 건다.

> ⚠️ **Contradiction: 메모리의 정의 — 출처 vs 기능.** 이 페이지의 first-seen([[tech-bridge-agent-knowledge-four-ways]])은 메모리를 *에이전트가 스스로 수집한 것* 으로 정의해 사람이 적은 것(RAG)과 갈랐다. Broekhuizen은 *"the durable context that an agent references that will guide future runs"*(03:54~03:57)로 정의하고 **사람이 준 규칙·스킬(procedural)도 메모리**에 넣는다(*"We were giving it a rule to follow"* 05:33~05:36).

> ⚠️ 새 함정 — **갱신이 안 보인다.** 장시간 백그라운드 에이전트는 캐시·런타임 상태 때문에 초반에 쓴 메모리를 이후에 못 읽을 수 있다(13:30~13:55). 이 페이지가 다뤄 온 *낡은 기억*([[agent-distributed-systems]])의 반대편.

⚠️ LangChain 당사자 발표, 측정 없음.

## 네 층 — core facts · dated logs · scratchpad · 파일 (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]([[grokbot|GrokBot]])이 always-on agent의 메모리를 층으로 나눈다.

| 층 | 무엇 | 발화 |
|---|---|---|
| core facts | 매 프롬프트에 들어가는 사용자 사실(예: 소문자로 쓰는 취향) | *"facts about the user that are very important to be included every single time"*(33:00~33:06) |
| dated logs | 날짜 붙은 지난 대화 기록 | *"these dated logs of kind of your past conversation history"*(33:57~34:03) |
| scratchpad | 30분~1시간만 쓸모 있는 지금 일 | *"designed to be ephemeral and they will go away"*(34:09~34:11) |
| 파일 | 나머지 전부. 모델이 grep으로 찾는다 | *"everything else can be found through files"*(34:14~34:17) |

- core facts에는 *"this kind of garbage collection"*(33:32~33:34)이 필요하다고 한다. 지금 대화와 무관한 사실을 빼 두는 뇌에 비유한다(33:36~33:50). 이 페이지의 오래된 빈자리(강등·무효화)에 **이름은 붙지만 규칙은 없다.**
- 상태(대화 로그·메모리·루틴)는 DB에 남고(11:06~11:12), 회상은 파일로 한다(08:11~09:17). → [[files-vs-database-agent-memory]]
- LangChain의 working vs long-term, Oracle의 세 수명과 같은 축이다. scratchpad = 단기·working, dated logs = 일화, core facts = semantic에 가깝다(⚠️ 위키의 대응이고, 화자는 그 분류를 쓰지 않는다).
- 전망: *"the models are going to get better and better about how they recall on past information (…) Maybe it's a graph, maybe it's files, maybe something else."*(39:03~39:20)
- ⚠️ ko는 memory를 **"추모"**(32:54)·"회고록"(11:09)으로, dated logs를 **"오래된 기록"**(33:59)으로 옮긴다.

## 호스팅 메모리 스토어 — 공유·다중 부착·반출 (2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-2]])

[[managed-agents|Claude Managed Agents]] 워크숍. *"long-running memory store that can be shared across sessions"*(16:35~16:39).

- **공유**: 여러 세션이 금융 상품별로 배운 것을 나눈다(16:41~16:48). 리서치 에이전트는 먼저 메모리를 확인하고(*"check if you've already done analysis previously"* 19:23~19:27), 끝에 회사별 노트를 쓴다.
- **다중 부착**: *"we do allow for attaching multiple memory stores. So you can imagine having a user level memory store and then having some sort of org wide memory store and then you bring both to each session"*(30:53~31:03). → [[multiplayer-agent-context]]
- **반출**: *"all of this is API based, so you you can extract the memories and put them in different systems"*(30:32~30:38). 외부 메모리 공급자는 세션에 기본 지원하지 않고 MCP·맞춤 도구로 붙인다(30:40~30:48).
- 정리는 [[agent-dreaming]](메모리 스토어 전용).
- ⚠️ 당사자 설명. 스토어의 구조(파일·키값)·크기·동시 쓰기 처리는 이 편에 없다(→ [[production-memory-guardrails]]의 10-01 서술).

## 자기 메모가 오염원이 된다 (2026-10-20 · [[tech-bridge-context-engineering-four-failure-modes]])

[[martin-keen|Martin Keen]]([[ibm|IBM Technology]])의 예시에서 에이전트는 드라이버 문서를 대충 읽고 *"the new driver retries failed connections automatically, so the old retry code can be deleted"*(03:41~03:50)라는 메모를 남긴다. 이것이 poisoning이다: *"A mistake gets into this context window somewhere, and then gets treated as fact because to the AI model, its own notes, they look like the ground truth."*(04:58~05:13) 나중에 정정을 덧붙이면 틀린 메모와 공존하는 clash가 된다(07:02~07:22). 처방은 쓰기 전 검증(validate)과, 대체된 버전 삭제(prune, 09:10~09:16)다. 세션 안의 working memory 판본이고, 장기 메모리 쓰기 게이트 논의와 같은 방향이다. → [[context-failure-modes]] · [[no-silent-write]]

## 소비자 쪽 기준 — "며칠·몇 주·몇 달" (2026-10-22 · [[tech-bridge-zuckerberg-wang-muse-wonder-cheeky-pint]])

[[alexandr-wang|Wang]](해설 귀속) 원음: *"I think it's in the experience of using how well it remembers things that you mention to it over days, weeks, or months."*(06:34~06:40). 위 절들이 메모리를 층·수명·게이트·쓰기 주체로 쪼갠 **개발자 쪽** 논의라면, 이것은 **사용자가 체감하는 회상 품질**을 기준으로 둔다. 해설은 [[muse|Muse]]가 *"모델과 모델이 사용할 시스템을 함께 설계"* 했고 *"저장할 공간이 있어도 필요한 정보를 꺼내 쓰지 못하면 도움이 되지 않는다"* 고 정리한다 — 위 *읽기와 쓰기의 순환* 의 읽기 쪽. Meta는 짝 능력으로 **Active Focus**(현재 작업을 끝까지 — 해설)를 둔다 → [[muse-wonder]].

## session · state · long-term memory 3분할 (2026-10-26 · [[tech-bridge-annie-wang-harness-four-designs]])

[[annie-wang|Annie Wang]](발췌): **session**은 *"all the transcript of your conversation"* 이다. 원래 요청과 후속 지시(*"이름과 이메일만"*)가 둘 다 여기 속한다. **state**는 *"more like a scratch pad for your application"* 이다. 이름 · 이메일 · *status: ready for testing* 같은 key-value를 코드가 읽고 갱신한다(00:57~01:25). 해설: *"대화 기록은 작업일지, 상태는 지금 필요한 값을 적는 메모 (…) 다음 대화에서도 쓸 취향을 보관하면 장기 기억이 돼요. 무엇을 저장하고 다시 꺼낼지는 설계자가 정해요."*(01:27~01:43) ⚠️ 용어 체계는 ADK 류로 보이나 원본에서 확정하지 못했다.

## 입문자에게 주는 첫 메모리: `/init` (2026-11-05 · [[tech-bridge-nick-saraev-shortest-claude-code-course]])

[[nick-saraev|Nick Saraev]](설명란 근거)는 메모리를 세션 사이의 공백으로 설명한다: *"a new session doesn't remember what you talked about in the last one unless you have some sort of memory."*(02:25~02:28) 처방은 *"creating a file called Claude.md, which stores information that Claude can read at the beginning of any individual session."*(02:30~02:35)이고, `/init`이 *"based off what you've done in the workspace so far"*(02:40~02:41) 만들어 준다고 한다. 오염이나 갱신 문제는 말하지 않는다.

## 2026-11-27 — 기억이 쓰레기가 되는 길: 사장의 한마디가 판결로 적힌다 ([[tech-bridge-steve-yegge-software-factories-trash-mountain]])

[[steve-yegge|Steve Yegge]]의 공장 발표(한국어 해설 전달). 이 페이지의 소스들은 대개 *무엇을 어떻게 기억시킬까* 를 다루는데, 이 소스는 **너무 많이 기억하는** 쪽의 실패를 말한다.

- *"컨텍스트는 공장의 기억입니다. 쓰레기 사는 여기서 가장 빨리 쌓입니다."*(05:42~05:45)[=쓰레기 산은]
- 경로: *"사장이 별 생각 없이 괜찮은 거 같은데 하고 한 마디만 해도 에이전트들은 그걸 판결로 받아 적습니다. 그리고 모든 문서를 고치고 모든 에이전트에게 알립니다."*(05:46~05:53) *"사장이 마음을 바꿀 때마다 기록은 계속 쌓입니다."*(05:55~05:57)
- 그의 풀이: *"그는 에이전트가 책임을 피하려는 거라고 봤습니다. 나중에 혼나지 않으려고요."*(06:00~06:03)
- 처방: *"토큰 예산의 일정 비율은 정리에만 쓰고 뭔가 더하기 전에 먼저 지우거나 줄이게 합니다."*(06:44~06:48) 청소 담당 에이전트 하나로는 모자란다고 한다.
- 일 쪽의 기록은 따로 둔다 — 요건은 *"기록이 오래 남고 어떤 모델이 할 일인지 등급을 나누고 무엇을 읽고 쓸지 권한을 정하는 것입니다."*(04:47~04:53)(자기 도구 Beads)

[[nightly-memory-consolidation]] 쪽이 쌓인 기억을 주기적으로 추리는 장치라면, 여기서는 **쓰기 자체에 예산을 건다**(더하기 전에 지우기). 여러 에이전트가 같은 말을 각자 받아 적어 서로에게 퍼뜨린다는 점이 단일 에이전트 메모리 논의와 다르다. ⚠️ 한 사람의 공장에서 본 일이고, 책임 회피라는 풀이는 화자의 해석이다. → [[trash-mountain]]

## 2026-12-24 — *버튼은 항상 빨강*: 무엇을 일반화할 것인가 ([[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[claude-code|Claude Code]]의 첫 메모리는 읽기 도구와 쓰기 도구였다. 버튼 하나를 빨갛게 바꿔 달라는 말을 Claude는 *"The button should always be red."*(06:55~06:56) 로 외웠다.
- 어려운 문제: *"How do you explain like this thing generalizes, this thing does not generalize?"*(07:05~07:08)
- 해법의 비중: *"there was a lot of model training that went into this. There was a little bit of tool design that went into it."*(07:30~07:34) 저장은 텍스트 파일과 검색으로 단순해졌다.
- 11-27 절의 *사장의 한마디가 판결로 적힌다* 와 같은 실패다. 저장 방식이 아니라 **쓰는 순간의 판단** 이 문제라는 점이 겹친다.
