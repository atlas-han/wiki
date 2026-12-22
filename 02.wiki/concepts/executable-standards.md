---
title: 실행 가능한 표준 (Executable Standards)
type: concept
category: practice
tags: [guardrails, governance, standards, automation, tribal-knowledge]
aliases: [실행 가능한 가드레일, 문서로서의 표준, executable policy]
related: [decision-quality, behavior-validated-trust, agent-governance-layers, llm-coding-guidelines, trusted-throughput, intent-md, scheduled-agent-automations, codebase-gardening, skill-linting, hard-vs-soft-enforcement]
first-seen: tech-bridge-ai-era-code-quality
sources: [tech-bridge-ai-era-code-quality, tech-bridge-lauren-tan-trusting-agents, tech-bridge-lauren-tan-2000-prs, tech-bridge-sentry-stop-prompting-codify-linters, tech-bridge-atlassian-build-your-own-sdlc, tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]
created: 2026-09-09
updated: 2026-12-22
---

# 실행 가능한 표준

**표준이 문서로 존재하면 낡고 무시된다 — 개발 프로세스 자체에 심어야 강제된다**는 주장.

> 과거에 표준은 종종 **문서의 형태**였습니다. 명명 규칙을 설명하는 위키 페이지, 보안 체크리스트, **모두가 읽겠다고 약속한 코딩 표준 문서.** 하지만 우리 모두 알다시피 **이러한 문서 대부분은 거의 즉시 낡아버렸습니다.** — [[tech-bridge-ai-era-code-quality]]

> **AI 지원 워크플로에서 표준은 그냥 문서로 존재할 수 없습니다. 개발 프로세스 그 자체 안에 존재해야 합니다.**

## 무엇을 심는가

- 보안 요구사항은 **자동으로 강제**
- 아키텍처 가드레일은 **템플릿과 툴링에 인코딩**
- 테스팅 기대치는 **모든 PR의 일부**
- 정적 분석은 **지속적으로 실행**
- **정책은 실행 가능해야 하며 단지 열망에 그쳐서는 안 된다**

## 목표는 강제가 아니라 경로 설계

> 목표는 **개발자에게 표준을 따르라고 상기시키는 것이 아니라, 올바른 길이 그들이 따르기 가장 쉬운 길이 되게 만드는 것입니다.**

그리고 이것이 AI에게 왜 특히 중요한지가 명시된다:

> 기대치가 워크플로에 직접 인코딩되면 **AI는 훨씬 더 효과적이 됩니다. 암묵적인 부족 지식(tribal knowledge)에 의존하는 대신 잘 정의된 경계 안에서 작동하기 때문입니다.**

## 같은 형태의 논증이 세 자리에서 나온다

이 위키가 놓는 연결이다:

| 소스 | 어디에 규칙을 두는가 |
|---|---|
| [[tech-bridge-ai-era-code-quality]] | 문서가 아니라 **개발 프로세스**에 |
| [[tech-bridge-knowledge-work-agent-infrastructure]] | 프롬프트가 아니라 **에이전트 바깥**에 ([[agent-governance-layers]]) |
| [[tech-bridge-cursor-legacy-refactoring]] | 개인 습관이 아니라 **Confluence 템플릿·플러그인·automation**에 |

세 소스 모두 **"사람이 기억하기를 기대하는 규칙은 실패한다"** 는 같은 말을 서로 다른 층위에서 한다.

## [[llm-coding-guidelines]]에 놓이는 반론

이 위키의 [[llm-coding-guidelines]]는 *에이전트에게 줄 가이드라인을 문서로 잘 쓰는 법* 을 모아왔다. 이 소스는 **문서로 된 표준은 즉시 낡는다**고 정면으로 말한다.

> ⚠️ 다만 두 주장이 완전히 배타적이지는 않다 — `AGENTS.md`류는 *문서이면서 도구가 읽는 것* 이라 이 소스의 분류에서 어느 쪽인지 애매하다. **소스가 이 경계를 다루지 않는다.**

## 지속적 실천으로서의 품질

같은 논지의 시간 축 버전이 이어진다 — 품질은 릴리스 직전의 **체크포인트**가 아니라 **지속적 실천**이어야 한다.

> 모든 커밋이 검증을 트리거하고, 모든 PR이 자동 테스트를 실행하고, 모든 배포가 **관측 가능한 신호**를 만들고, 모든 프로덕션 시스템이 **다음 반복을 개선하는 피드백**을 생성해야 합니다.

> 품질은 소프트웨어 전달의 마지막 단계가 아니라 **계획 → 배포 → 운영 전체에 짜여 들어갑니다.**

**거버넌스가 사후 고려가 아니라 워크플로의 일부가 된다**는 진술은 [[trusted-throughput]]이 조직 운영에서 말한 것과 같다 — 가드레일은 속도를 늦추는 것이 아니라 **AI 도입을 안전하게 확장하게 하는 것**이다.

## ⚠️ 미해결

- **가드레일의 비용 미논의** — 모든 커밋 검증·상시 정적 분석의 지연과 비용이 다뤄지지 않는다.
- **표준이 틀렸을 때의 갱신 경로가 없다** — 인코딩된 규칙은 문서보다 고치기 어려울 수 있는데 그 트레이드오프가 언급되지 않는다.

## 개인 실천의 규칙으로 (2026-09-12 Lauren Tan 편)

[[tech-bridge-lauren-tan-trusting-agents]]가 이 개념을 **일상 판정 기준**으로 내린다.

> **최악의 자리는 코드 리뷰 랜드에 갇혀서, 코드베이스의 모든 불변식을 문자 그대로 사람이 코드를 읽으며 "이건 하면 안 됩니다"라고 말해서 강제하는 것**입니다.

> **그걸 해야 할 때마다 코드 스멜, 안티패턴으로 여기고** 이렇게 말해야 합니다 — ***"PR에 댓글을 다는 대신, 이걸 어떻게 하드 규칙으로 바꾸지? 린트 규칙으로? CI 실패로? 아니면 이 문제를 아예 범주적으로 없애 버릴 수는 없나?"***

그리고 이 페이지에 **없던 경고**가 붙는다 — **문서로 심는 것만으로는 여전히 부족하다.** 규칙·스킬·bugbot은 *소프트* 라 에이전트가 잊는다:

> **규칙과 bugbot과 스킬과 스타일 가이드만 있으면, 코드베이스가 완전히 쓰레기처럼 보이는 건 시간문제**입니다.

→ [[hard-vs-soft-enforcement]]

## References

- [[tech-bridge-ai-era-code-quality]] · [[ibm]] · [[agent-governance-layers]]

## 부족 지식을 리뷰 댓글에서 프레임워크로 (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

같은 화자의 녹화 발표가 이 페이지의 방향을 한 문장으로:

> 예전에 **스타일 가이드, 코드 리뷰 과정, 엔지니어가 다른 엔지니어의 작업을 리뷰하며 댓글을 달던 것**에서 그걸 꺼내서, **그 지식을 추출해 프레임워크에, 코드베이스 자체에 인코딩**하는 겁니다. **코드베이스가 기억 역할을 하도록**요. (29:45~30:13)

그리고 **스타일 가이드를 "사람만 강제할 수 있는" 최하위 층**으로 따로 세운다 — *"무엇이 빠졌는지 찾는 출발점"* 으로만 쓰라(18:26~18:34). → [[hard-vs-soft-enforcement]] · [[codebase-gardening]]

## 리뷰 기록 → lint 규칙을 에이전트에게 맡긴다 (2026-10-14 · [[tech-bridge-sentry-stop-prompting-codify-linters]])

Lauren Tan의 "리뷰 댓글에서 꺼내 코드베이스에 인코딩"(위 09-26 절)과 같은 방향의 처방을 [[greg-pstrucha|Greg Pstrucha]]는 **실행 지시**로 준다. *"take your laptop, go to your agent and ask, 'Hey, look at all my past transcripts, look at my GitHub reviews, the feedback from the bots, the feedback from my peers and try to codify which ones of those are actual high-quality linter rules that are deterministic and will be able to capture issues that we otherwise re-prompt all the time.'"*(04:43~05:05)

사례는 Sentry의 Django·DRF 레거시다. OpenAPI 스키마와 실제 동작이 drift하자 endpoint 반환 타입, *extend schema decorator*, 스키마 일치를 lint 규칙으로 만들었다(06:24~07:07). 같은 원리를 스킬 문서에 적용한 것이 [[skill-linting]]이다.

> ⚠️ 에이전트가 뽑은 lint 규칙을 사람이 검토하는지, 오탐을 어떻게 다루는지는 발화되지 않는다. 규칙 수·종류도 없다.

## 느슨한 lint로서의 standards — Markdown, CI 매핑 없음 (2026-10-17 · [[tech-bridge-atlassian-build-your-own-sdlc]])

[[atlassian|Atlassian]]은 팀·조직 기준을 **Markdown standards**로 중앙 관리한다. 저장소를 패턴으로 지정하면 AI reviewer와 AutoDev가 PR에서 위반을 댓글로 단다(데모 *"design token enforcement"* 37:11~38:17). [[andrei-bocan|Andrei Bocan]]은 이를 *"pretty similar to linting to some degree but they're a lot more uh loose uh when you have the uh agents uh enforce them"*(40:54~41:04)이라고 말한다. 강제 경로는 두 갈래다. 새 코드는 리뷰어가 막고(*"going forward"* 41:13~41:18), 기존 코드는 AutoDev가 점진적 PR로 맞춘다(41:20~41:31).

> ⚠️ 청중이 *"Do you have any way to map those to something like a CI check?"*(51:28~51:33)라고 묻자 답은 *"I don't think we can pro we provides that out of box"*(51:58~52:00)였다. 청중은 *"make it a little bit more deterministic"*(52:05~52:07)을 원했다. 이 페이지의 "문서가 아니라 프로세스에" 축으로 보면 **에이전트 리뷰에 심었지만 결정적 게이트는 아니다**.

## 2026-12-22 — 리뷰 코멘트를 세어 린트 규칙으로 (Boris Cherny, [[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]])

한국어 해설(내레이션 + 영어 원음 발췌 열두 곳이 두 트랙 모두에 영어로 잡힘, 무캡션 구간 없음 — 발췌의 화자는 캡션에 표시되지 않아 내레이션이 이름을 댄 곳만 그 사람으로 적었다).

- 원음(Boris Cherny): *"Even before Claude, whenever I reviewed my peers code, what I would do is uh I I kept a spreadsheet where I tallied every single comment that I ever made."*(05:12~05:19) *"And I kind of grouped it by like what kind of issue and then anytime that I commented about the same kind of issue a lot, I automated it and I wrote A lint rule to essentially automatically detect that kind of comment, and just so I, I didn't have to do it."*(05:22~05:32)
- 해설: *"린트 규칙은 정해진 실수를 자동으로 찾아주는 검사기입니다."*(05:35~05:37) *"달라진 건 클로드가 자동화를 아주 잘한다는 점입니다."*(05:41~05:43)
- 이 페이지의 *기준을 실행 가능한 것으로* 의 사람 쪽 출발점 — 반복되는 리뷰 지적을 **세는 것** 이 무엇을 규칙으로 만들지 정하는 방법이다.
