---
title: 회사 두뇌 (Company Brain)
type: concept
category: pattern
tags: [company-brain, wiki, shared-context, access-control, knowledge-base, coding-agent]
aliases: [company brain, 사내 두뇌, 사내 AI 지식 베이스]
related: [llm-wiki-pattern, agent-memory, agent-knowledge-sourcing, no-silent-write, named-human-accountability, credential-injection-outside-sandbox, multiplayer-agent-context, knowledge-work-agent-gap, sweeper-agent, codebase-gardening]
first-seen: tech-bridge-company-brain-security
sources: [tech-bridge-company-brain-security, tech-bridge-agent-to-agent-as-search, tech-bridge-vercel-eve-filesystem-agent, tech-bridge-lauren-tan-2000-prs, tech-bridge-conductor-orchestras-not-factories, tech-bridge-lauren-tan-pocock-podcast-full, tech-bridge-unblocked-context-engine-structured-queries, tech-bridge-atlassian-build-your-own-sdlc, tech-bridge-garry-tan-agents-two-years, tech-bridge-uber-cto-ai-adoption-mandate-failed]
created: 2026-09-10
updated: 2026-12-22
---

# 회사 두뇌

**조직의 공유 컨텍스트를 서로 링크하는 마크다운 파일로 두고, 데이터·도구 접근 제어 규칙과 함께 코딩 에이전트에게 주는 것.** [[tanmai-gopal]]([[promptql]])의 정의이며, 이 위키의 [[llm-wiki-pattern]]을 **조직 규모로 옮긴 형태**다.

> 회사 두뇌란 — **마크다운 파일 묶음에 넣을 공유 컨텍스트**, 그리고 **접근하려는 여러 데이터와 도구에 대한 접근 제어 규칙**을 **코딩 에이전트에게 준 것**입니다. — [[tech-bridge-company-brain-security]]

## 정의에서 배제된 것

정의만큼 **아닌 것**이 명시된다.

| 아니다 | 이다 |
|---|---|
| LLM에 끌어다 넣어 도구 호출을 하게 하는 지식 | 코딩 에이전트가 읽을 **파일** |
| 범용 AI | *"당신이 던지는 어떤 문제든 푸는 **코딩 에이전트**"* |
| 회사를 위한 거대한 지식 그래프를 만들고 나서 보호하는 것 — *"작동한 적 없고 앞으로도 안 된다"* | 각 사람이 **자기 몫을 키우는** 것 |

근거는 제품 관찰이다 — *"Claude Code가 모든 것에 쓰인다. Claude Cowork도, Codex 앱도 같은 아키텍처."* 즉 [[tech-bridge-knowledge-work-agent-infrastructure|Composio 편]]이 *코딩 에이전트는 인프라 덕에 된다* 고 진단한 자리에서, 이 개념은 **그 에이전트를 그대로 쓰고 회사 지식을 그것의 입력 형식(마크다운)에 맞추자**는 처방이다.

## 키우는 것이지 만드는 것이 아니다

> 100년 된 조직의 회사 두뇌는 만들 수 없어요. **자기 가족 것도 겨우 만들까 말까**인데. (…) **회사에서 일의 일부를 하는 각 사람이 회사 두뇌의 자기 몫을 소유하고 만드는** 것입니다.

→ 이것이 [[agent-org-adoption]]의 *"에이전트 우선 재설계는 가장 흔한 실수"* 와 같은 결의 진술이다 — 2년짜리 프로젝트가 아니라 **셀프 서비스 누적**.

## 건강의 지표 — 일일 업데이트 수

이 위키가 본 **지식 베이스 건강의 첫 정량 지표** 제안이다.

> 잘 작동하는 회사 두뇌의 **일일 업데이트 수**를 그래프로 그리면 — 하강할까요, 안정적일까요, 꾸준히 증가할까요? **공유 스킬 저장소의 커밋 히스토리**가 어떤 모양일지 생각해 보세요.

발표자의 자사 2개월 데이터는 **완만한 상승**이었고, 해석은 *"작동하기 시작하는 시스템이 있으면 사람들이 훨씬 더 많이 가르친다"* + *"어떤 학습도 완벽하지 않으니 각각의 일정한 비율이 더해진다"*. 하강은 *첫날 열정 뒤 방치*, 안정은 *자동 학습이 열정에 따라 오르내림*.

⚠️ 자사·2개월·수치 없음·화자 유보. 그리고 **업데이트 수는 품질을 재지 않는다** — 같은 날 [[tech-bridge-agent-to-agent-as-search|Greze 편]]이 말한 *영구 오염* 은 이 지표에 잡히지 않는다.

## 세 구성 요소

[[tech-bridge-company-brain-security]]가 채택한 셋째 선택지의 요소:

1. **서로 링크하는 마크다운** — 폴더에 사일로화하지 않는다.
2. **파일별 읽기/쓰기 스코프** — 재무·개인 등. 에이전트는 **그 사용자의 클레임으로** 읽는다 → [[credential-injection-outside-sandbox]].
3. **자동 추가 금지** — 에이전트는 스코프와 함께 **제안**만, 사람이 **이름을 걸고** 수락/거부 → [[no-silent-write]] · [[named-human-accountability]].

그리고 두 사용 사례 — **개인**(남의 지식이 내 에이전트로) / **멀티플레이어**(여러 사람이 공유 컨텍스트로, 서로 다른 권한으로) → [[multiplayer-agent-context]].

## [[llm-wiki-pattern]]과의 차이

| | [[karpathy-llm-wiki-gist|Karpathy LLM Wiki]] | 회사 두뇌 |
|---|---|---|
| 규모 | 개인 | 조직(자사 5,000페이지) |
| 쓰는 주체 | LLM이 위키를 전담 관리, 사람은 큐레이션 | **사람이 승인**, 에이전트는 제안 |
| 접근 제어 | 없음 | **파일별 스코프**, 사용자 클레임으로 읽기 |
| 저자 표기 | 없음 | **모든 변경에 사람 이름** |
| 건강 지표 | lint(모순·고아) | **일일 업데이트 수** |

즉 개인 위키에서 조직 위키로 갈 때 더해지는 것은 **누가 볼 수 있는가**와 **누가 책임지는가**다.

## 같은 날의 이웃 개념

[[tech-bridge-agent-to-agent-as-search|Greze 편]]의 **공유 사일로**(전략 3)가 같은 물건을 다른 이름으로 부른다 — *"회사 안에 데이터가 쌓이는 새 장소, 모든 에이전트가 접근"*. 그리고 그것을 채우는 방식으로 [[sweeper-agent]]를 제안한다 — 회사 두뇌의 **입력 파이프라인** 후보다. 두 소스는 서로를 모른다.

## ⚠️ 미해결

- 스코프의 정의·충돌·운영 주체.
- 5,000페이지에서의 **검색·lint** — 언급 없음. (SRE 사례의 *"페이지 이름 접두사가 조회 문제를 일으킨다"* 가 유일한 운영 힌트다.)
- **틀린 항목의 정정** — 사람이 승인한 사실이 나중에 틀리면? Greze 편의 Apex/Ivy가 그 실패 형태다.
- 당사자 진술 — 발표자는 이것을 파는 회사의 창업자다.

## 같은 방향, 다른 형식 — 에이전트가 grep하는 회사 지식 (2026-09-19)

[[tech-bridge-vercel-eve-filesystem-agent]]가 이 페이지와 **서로를 모른 채 같은 결론**에 닿는다 — 조직에서 에이전트를 쓸모 있게 만드는 것은 모델이 아니라 **조직이 쌓은 맥락**이다. [[vercel|Vercel]]은 기성 수직 에이전트 스타트업들을 테스트한 뒤 이렇게 결론짓는다:

> **우리 에이전트를 진정으로 돋보이게 하는 것은 매우 구체적인 회사 지식을 활용하는 것**이라는 사실을 알게 되었습니다. … **어떤 데이터를 언제 쿼리해야 하는지, 어떤 요소들이 서로 어떻게 연결되는지** … (15:02~15:37)

→ [[company-knowledge-moat]]

**형식이 다르다:**

| | **company-brain** ([[promptql\|PromptQL]], 09-10) | [[company-knowledge-moat]] ([[vercel\|Vercel]], 09-19) |
|---|---|---|
| 지식의 형태 | **사람이 읽는 위키** (5,000페이지) | **에이전트가 grep하는 시맨틱 레이어** |
| 갱신 | 에이전트 제안 → **사람 승인**([[named-human-accountability]]) | 질의 증류([[query-to-skill-distillation]]) |
| 접근 제어 | 파일별 스코프 | ⚠️ **없음 — 소스가 다루지 않는다** |
| 목적 | 조직의 기억 | 에이전트의 성능 |

세 번째 행이 이 대조의 핵심이다. 이 페이지가 개인 위키에서 조직 위키로 갈 때 더해지는 것으로 꼽은 두 가지(*누가 볼 수 있는가* · *누가 책임지는가*)가 **Vercel 편에는 둘 다 없다** — 시맨틱 레이어 전체를 샌드박스에 붓고 [[no-silent-write]]에 해당하는 게이트도 두지 않는다.

## YC의 Straylight (2026-11-07 · [[tech-bridge-garry-tan-agents-two-years]])

[[garry-tan|Garry Tan]]: *"We now have an internal AI agent, for instance, named Straylight"*(00:56~00:59) 범위는 *"every founder we've ever backed, anyone who's ever emailed us, like all the applications."*(01:10~01:14)이다. 투자사가 외부인의 지원서 · 메일까지 회사 두뇌에 넣는 사례다. ⚠️ 접근 통제 · 동의 · 보존 정책은 말하지 않아, 이 페이지의 접근 제어 절과 비교할 수 없다.

## References

- [[tech-bridge-company-brain-security]] (first-seen) · [[tanmai-gopal]] · [[promptql]]
- [[tech-bridge-agent-to-agent-as-search]] — 공유 사일로·청소부 AI
- 관련: [[llm-wiki-pattern]] · [[agent-memory]] · [[agent-knowledge-sourcing]] · [[knowledge-work-agent-gap]]

## ⚠️ 실무자의 반론 — "그렇게 정교한 게 필요 없다" (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

[[lauren-tan]]이 [[grokbot|GrokBot]]을 *바깥 루프*(Slack·Datadog·[[sentry|Sentry]]·PlanetScale 커넥터로 정보를 모아 스스로 결정)로 소개한 직후:

> **어떤 사람들은 이걸 회사 두뇌라고 부르는데**, 저는 개인적으로 **그렇게 정교한 게 필요하다고 생각하지 않습니다.** **에이전트는 도구를 정말 잘 쓰니까요.** 이 도구들을 GrokBot에 연결하고 GrokBot이 cloud agent를 자동으로 띄우게 하면, **인프라에 많이 투자할 필요가 정말 없다**는 걸 알게 될 겁니다. (33:05~33:36)

이 페이지에 **처음 붙는 반대 입장**이다. 이 페이지의 소스들이 *조직 지식을 어디에 쌓고 누가 보고 누가 책임지나* 를 물었다면, 이 화자는 **쌓지 말고 필요할 때 도구로 가져오라**는 쪽이다([[agent-knowledge-sourcing]] 라우팅 표의 *"바깥에서 실제로 조회"* 행 — MCP·커넥터 쪽). 그리고 같은 발표에서 **축적은 다른 곳에 한다** — *"코드베이스가 최고의 기억 형태"*(→ [[codebase-gardening]]).

> ⚠️ **근거는 단언뿐**이고, 이 페이지가 다룬 **권한·기밀·책임**(누가 볼 수 있는가, 잘못 가져왔을 때 누가 책임지나)에는 답하지 않는다. 화자는 **커넥터 제품을 만드는 쪽**이다. ⚠️ ko 자막은 *"어떤 사람들은 이걸 회사 두뇌라고 부른다"* 를 **"이곳이 바로 회사의 두뇌입니다"** 로 옮겨 **반론이 동의처럼** 읽힌다.

## 세 번째 형식 — 원천 기록을 전부 DB에, 에이전트엔 SQL (2026-10-02 · [[tech-bridge-conductor-orchestras-not-factories]])

[[conductor|Conductor]]의 사내 에이전트 **CIA(Conductor Internal Agent)** 는 *"the centralized database of everything that's happening in the organization"*(07:16~07:21)이다. Slack 새 메시지를 집어 *"save it to a Postgress[=Postgres] uh uh table"*(07:28~07:31), Discord의 사용자 버그 요청도 같게, 회의는 녹음해 넣는다(07:31~07:40). 이름은 *"feed the beast"* — *"you want them to have as much information and as much context as they can have about the way you guys specifically work"*(07:48~07:53). 처방: *"just put everything in a database and then give your agent a SQL tool and let it handle uh uh handle the rest"*(08:05~08:13).

| | PromptQL (09-10) | Vercel (09-19) | **Conductor CIA (10-02)** |
|---|---|---|---|
| 담는 것 | 사람이 다듬은 지식 | 에이전트용 시맨틱 레이어 | **원천 기록 그대로**(메시지·버그 요청·회의 녹음) |
| 형식 | 링크된 마크다운 | grep 가능한 파일 | **Postgres 테이블 + SQL 도구** |
| 쓰기 | 에이전트 제안 → 사람 승인 | 질의 증류 | **자동 수집** |

> ⚠️ **Contradiction: 자동 추가 금지 vs 전부 자동 수집.** 이 페이지의 셋째 구성 요소(*자동 추가 금지* → [[no-silent-write]])와 CIA는 정반대로 보인다. 다만 같은 발표에서 화자는 큐레이션 문서(docs·CLAUDE.md·스킬)를 **[[slop-free-zone]]** 으로 따로 엄격히 다루고, Slack은 *"we also assume that anything written in Slack is slop free"*(06:02~06:05)로 둔다 — **원천 기록은 자동, 다듬은 지식은 사람**이라는 분업으로 읽힌다(⚠️ 위키의 정리, 화자가 명시하지 않음). CIA의 **접근 권한·민감 정보** 처리는 발화되지 않는다 — 이 페이지가 중시한 *누가 볼 수 있는가*가 빈칸이다. 근거로 든 트윗(08:01)은 원문이 자막에 없다.

## 실무자 반론의 원형 — "company brain, or a context graph" (2026-10-10 · [[tech-bridge-lauren-tan-pocock-podcast-full]])

[[lauren-tan|Lauren Tan]]의 09-25 강연(*"그렇게 정교한 게 필요 없다"*, 위 절)과 같은 입장을 대담에서 더 길게: *"a lot of people talk about this idea of a company brain, right? Or a context graph. I feel like those terms are unnecessarily complex uh or even abstract. To me, it's just about um how do I take information that my agent needs that I would otherwise have to go and pass it myself and just teach it how to do it, right? And that removes me from the equation."*(37:13~37:41) ⚠️ 당사자 진술(화자는 커넥터 제품 쪽 사람이다).

- 반론의 대상이 **context graph** 까지 넓어졌다. 대안은 *"Grabbot[=GrokBot] that have connectors (…) a lot of people call them personal agents"*(40:00~40:09)와 루틴 구독 — 정보 저장소가 아니라 **가져오는 법을 가르치는 것**. 원칙은 Netflix의 *"context not control"*(40:36~40:39).
- ⚠️ 이 페이지가 다룬 **권한·기밀·책임** 질문에는 이번에도 답하지 않는다.

## 네 번째 형식 — 과제별로 조립해 건네는 컨텍스트 엔진 (2026-10-15 · [[tech-bridge-unblocked-context-engine-structured-queries]])

[[unblocked|Unblocked]]는 같은 문제를 **[[context-engine|컨텍스트 엔진]]** 이라는 제품 범주로 푼다 — *"it takes all of that institutional knowledge and it pulls it in"*(01:25~01:29), 에이전트가 호출하면 *"task-specific context bundle"*(03:02~03:04)을 돌려준다.

| | PromptQL (09-10) | Vercel (09-19) | Conductor CIA (10-02) | **Unblocked (10-15)** |
|---|---|---|---|---|
| 담는 것 | 사람이 다듬은 지식 | 시맨틱 레이어 | 원천 기록 그대로 | **원천 시스템**(코드·Notion·PR·Slack) |
| 에이전트에게 | 링크된 마크다운 | grep 가능한 파일 | SQL 도구 | **과제별 묶음 + 검증된 NL 쿼리** |
| 권한 | 접근 제어 규칙 | — | 미발화 | *"permissions-aware"*(01:48) 주장, tenant 주입(14:03~14:12) |

⚠️ CIA의 *"give your agent a SQL tool and let it handle the rest"* 와 달리 Unblocked는 **원시 쿼리를 에이전트에게 맡기지 않고** 검증·주입 층을 둔다([[nl-to-structured-query-scaffolding]]). 벤더 데모이며 묶음 조립 방법은 공개되지 않았다.

## 오래된 문서의 처리 — 최신 우선 + 사람의 검증 표시 (2026-10-17 · [[tech-bridge-atlassian-build-your-own-sdlc]])

**오래된 문서의 처리 — 최신 우선 + 사람의 검증 표시.** 10~15년 쓴 조직의 낡은 문서를 지워야 하느냐는 질문에 [[atlassian|Atlassian]] 응답자는 *"we tend to favor like more recent results"*(35:41~35:43)라고 답했고, 오래됐어도 기준인 문서에는 Confluence **verified badge**를 단다(35:55~36:05)고 했다. 권위를 자동으로 매기는 것은 위험하다고 봤다(*"automatically end up being authoritative which is weird"* 21:26~21:32). [[shane-wolf|Shane Wolf]]는 문서가 *"out of date and inaccurate"* 해도 **결정의 이유**는 가치 있다고 본다(48:15~48:41).

## 2026-12-22 — 실무 쪽 찬성: *graph is becoming our core entity* — Uber CTO ([[tech-bridge-uber-cto-ai-adoption-mandate-failed]])

[[uber|Uber]] CTO [[praveen-neppalli-naga|Praveen Neppalli Naga]]의 원음(한국어 해설(내레이션 + 인터뷰 영어 원음 발췌 여덟 곳 약 3분 — 영상의 32%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 인터뷰 `H7RaHot-U7s` 미열람)): *"It has to go figure out where the data is and do a lot of work. But then we realized we'll build a contextual graph where it can give enough information and interestingly that helped a lot."*(02:00~02:10) *"It's able to do it really fast with less tokens and get the results faster for us."*(02:11~02:14) *"But then we're starting to realize that graph is becoming our core entity."*(02:14~02:18) 사내 비서도 그 위에 섰다: *"We built our own AI assistant that uses the context graph and all the infrastructure we built, which is really helping non-engineering community also."*(07:04~07:13)

해설의 풀이: *"이렇게 어떤 정보가 어디서 나와서 어느 일에 쓰이는지 관계를 선으로 이어 놓은 게 방금 들으신 맥락 그래프입니다."*(02:39~02:47) ⚠️ 그래프의 실제 구성은 원음에 없다. 위 10-10 절의 [[lauren-tan|Lauren Tan]] 반론(*company brain이나 context graph는 필요 없다*)과 반대쪽 실무 사례다 — 근거는 토큰 · 시간 절약이라는 CTO의 말뿐이고 수치는 없다.
