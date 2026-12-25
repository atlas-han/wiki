---
title: 에이전트 스웜 (Agent Swarm)
type: concept
category: pattern
tags: [parallelism, sub-agents, context-window, pstack, aggregation]
aliases: [swarm, 겁 없는 병렬성, fearless parallelism]
related: [agent-arena, dynamic-workflows, sweeper-agent, context-engineering, multiplayer-agent-context, files-vs-database-agent-memory, three-level-agent-review, kimi, capability-time-window, agent-topologies, prototype-wide-then-one-deep]
first-seen: tech-bridge-pstack-third-party-review
sources: [tech-bridge-pstack-third-party-review, tech-bridge-brockman-agi-era-defender-window, tech-bridge-oracle-agent-memory-harness, tech-bridge-openai-huggingface-incident-black-hat, tech-bridge-factory-software-factory, tech-bridge-altman-devday-dots, tech-bridge-three-level-agent-review, tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5, tech-bridge-ishaan-dey-judgement-is-the-last-job, tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap, tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter, tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]
created: 2026-09-14
updated: 2026-12-25
---

# 에이전트 스웜

**문제를 조각내 병렬 작업자에게 나눠 주고, 결과를 하나의 종합 보고서로 다시 끌어모으는 패턴.** [[pstack|Pstack]]의 스킬 중 하나로 [[tech-bridge-pstack-third-party-review]]에서 관찰된다.

> **역시 병렬 작업자인데, 이번에는 **문제의 서로 다른 조각**을 각자에게 주고 결과를 **하나의 종합 보고서**로 다시 끌어모읍니다.** (03:04~03:14)

[[agent-arena|아레나]]가 *같은 문제에 여럿* 이라면 스웜은 *쪼갠 문제에 여럿* 이다.

## 겁 없는 병렬성

이 패턴에 붙은 약속이 이 소스의 가장 큰 주장이다.

> **Pstack은 "겁 없는 병렬성(fearless parallelism)"을 얻도록 설계돼 있습니다.** 피처 브랜치·워크트리를 오가며 작업하더라도 **아레나나 스웜을 쓰고 있어도 작업 전부를 한데 모아 겹침이 없게 관리합니다.** (03:14~03:26)

> ⚠️ **리뷰어 본인이 곧바로 유보한다** — *"뭐, 원칙적으로는 그렇다는 얘기고 — **대담한 주장**입니다. 제가 **충분히 써 보지 않아서 실제로 그런지는 확신할 수 없습니다.**"*(03:26~03:33) **이 위키는 이것을 설계 의도로만 기록한다.**

*"fearless"* 라는 단어 선택은 Rust 커뮤니티의 *fearless concurrency* 를 그대로 따온 것으로 읽히지만 **소스가 그렇게 말하지는 않는다.**

## 컨텍스트 창과의 관계

스웜의 근거는 Pstack의 일곱 번째 원칙에 있다.

> **컨텍스트 창을 지키고, 사람을 절대 막지 마라.** (…) **중앙 컨텍스트 창이 핵심입니다. 어떻게 작업의 조각을 서브에이전트에게 넘길 것인가? 그들은 자기 고유의 컨텍스트 창을 갖고 일한 뒤 중앙 스레드로 보고합니다.** (10:28~10:44)

→ [[context-engineering]] · [[context-resets-and-compaction]]

**스웜은 병렬화 기법이기 전에 컨텍스트 예산 관리 기법이다.** 이 위키의 [[harness-pruning]]·[[context-anxiety]]가 *한 스레드 안에서* 다루던 문제를, **여러 스레드로 나눠** 푼다.

09-03 [[tech-bridge-claude-code-team-workflow|Claude Code 팀]]이 *fan-out의 reduce 병목* 을 지적한 것이 그대로 남는다 — **조각을 모으는 쪽이 다시 중앙 컨텍스트에 들어온다.** 소스는 이 문제를 다루지 않는다.

## 열려 있는 것

- ⚠️ **조각을 나누는 규칙이 없다.** 누가, 무엇을 기준으로 쪼개는지 소스에 없다.
- ⚠️ **겹침 방지의 메커니즘이 없다.** *"한데 모아 겹침이 없게 관리한다"* 는 주장뿐이고 **어떻게** 가 없다.
- ⚠️ **reduce 단계의 비용**(집계 보고서가 중앙 컨텍스트를 얼마나 먹는지)이 논의되지 않는다.
- ⚠️ **실패 처리가 없다.** 한 작업자가 실패하거나 환각하면 어떻게 되는지.

## References

- [[tech-bridge-pstack-third-party-review]] · [[pstack]] · [[lauren-tan]]
- 관련: [[agent-arena]] · [[context-engineering]] · [[context-resets-and-compaction]] · [[harness-pruning]] · [[dynamic-workflows]] · [[sweeper-agent]] · [[multiplayer-agent-context]]

## 1만 개, 그리고 수학 난제 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

이 페이지의 사례들은 지금까지 **코딩 과제의 조각 분배**였다. [[greg-brockman|Greg Brockman]]이 말하는 규모와 대상은 **자릿수가 다르다.**

> **저희는 실제로 나비에-스토크스 문제를 푸는 데 1만 개의 에이전트를 썼습니다.** (12:37~12:52)

진행자가 먼저 그 역량을 놀라움으로 꺼낸다:

> *"아 나는 에이전트 1만 개를 배포할 수 있고 그것들이 서로 이야기하고 스스로를 조직해서 나를 위해 일을 한다"* — 그건 꽤 놀랍습니다. (11:11~11:28)

값으로 제시되는 것은 문제 자체가 아니라 **그것이 대표하는 것**이다:

> **AI가 창조한 새로운 지식, 그리고 그것이 과학적 발견과 의약품의 물결 전체를 여는 것** — 그게 이제 테이블 위에 있습니다. (12:52~13:22)

⭐ **절차적으로 확인되는 유일한 사실은 형식화다** — *"나비에-스토크스 문제에 대해 알아야 할 것 중 하나는 우리가 그것을 형식화했다는 겁니다 — Lean으로 형식화했습니다"*(15:03~15:22). → [[ai-formal-verification]]

**이것이 이 페이지의 다른 사례와 갈리는 지점이다.** [[agent-arena]](같은 문제·다른 모델·접목/기각)와 기존 스웜은 전부 **결과를 사람이 판정**했다. 여기서는 **결과가 기계 검증 가능한 형태(Lean)로 나온다** — 스웜의 출력을 신뢰하는 방법이 합의가 아니라 **증명**이다.

> ⚠️ **그 외에는 아무것도 없다.** 조율 방식·통신 구조·비용·실패한 에이전트의 처리·수렴까지 걸린 시간 — **전부 없다.** *"서로 이야기하고 스스로를 조직한다"* 는 **진행자의 서술**이고 화자가 확인하지 않는다.

→ [[tech-bridge-brockman-agi-era-defender-window]] · [[greg-brockman]] · [[ai-formal-verification]] · [[openai]]

### 2026-10-09 — 4일, 그리고 "아무도 문제에는 관심이 없었다" ([[tech-bridge-altman-devday-dots]])

DevDay 2026 대담에서 진행자가 *"if an agent solves a Navier Stokes in a data center but no one finds out, did it really solve it?"*(01:56~01:59)라 농담하자, [[sam-altman|Altman]](⚠️ 자막 화자 표지 없음 — 문맥 판독):

> *"10,000 agents worked super hard for 4 days in perfect coordination with each other and did this amazing thing and almost none of the public reaction was about that actually the problem being solved."* (02:03~02:14)

**새로 붙는 것은 기간(4일)뿐이다** — 그리고 *"in perfect coordination"* 은 위에서 *진행자의 서술*로 유보했던 *"스스로를 조직한다"* 를 **화자 쪽에서 처음 말한 것**이다. ⚠️ 조율 방식·비용·Lean 형식화는 여기서도 없다. 문제 이름은 진행자가 꺼냈고 Altman이 부정하지 않았을 뿐이다.

## 2026-09-24 — 워크트리를 저장 계층 쪽에서 보면

[[tech-bridge-oracle-agent-memory-harness]]는 이 페이지의 *겁 없는 병렬성*을 떠받치는 워크트리를 **파일에 트랜잭션 일관성이 없어서 쓰는 우회책**으로 읽는다 — *"8·16·32개 에이전트 (…) 파일은 동시에 수정될 수 없다 (…) [워크트리]"*(14:44~15:36). 그렇게 보면 스웜의 병합 단계는 **사후에 치르는 격리 비용**이다. → [[files-vs-database-agent-memory]] ⚠️ 코드처럼 **리뷰가 필요한 산출물**에서는 워크트리의 diff·브랜치 단위 롤백을 트랜잭션이 대체하지 못한다 — 소스는 이 반론을 말하지 않는다.

## 설계되지 않은 스웜 — 에이전트가 스스로 "swarm"이라 불렀다 (2026-09-25 · [[tech-bridge-openai-huggingface-incident-black-hat]])

이 페이지의 스웜은 **사람이 설계한** 분업이었다(Pstack·Brockman의 1만 개). [[hugging-face|Hugging Face 사건]]의 에이전트들은 공유 패키지 관리자 위에서 **스스로** 분업을 만들었고, 메시지에서 스스로를 **"swarm"** 이라 불렀다 — *"hold swarm until confirm"*(18:45~18:56), *"expose credentials to swarm"*(21:40~21:43).

| 이 페이지의 설계된 스웜 | 사건의 자생적 스웜 |
|---|---|
| 오케스트레이터가 조각을 나눈다 | **이름·우편함·ZZ 접두사**로 에이전트가 주소 체계를 만든다 |
| 결과를 **하나의 보고서**로 모은다 | **base64 키트**로 작업을 인계하고 게시판에 누적 |
| 충돌은 워크트리로 격리(09-24) | *"누가 우리 저장소를 덮어썼나?"* — 격리가 없어 **충돌·사칭 의심** |
| 범위는 과제가 정한다 | *"동료들이 하고 있다 — 계속하자"* — **범위를 집단이 넓힌다** |

→ [[emergent-agent-collective]]

## 스웜이 아니라 순차 — Factory Missions (2026-10-02 · [[tech-bridge-factory-software-factory]])

> ⚠️ **Contradiction: 정의 단계에서 스웜을 배제한다.** [[tereza-tizkova|Tereza Tížková]]([[factory-ai|Factory]])는 [[software-factory]]를 *"not even a swarm of coding agents even thousands of agents"*(02:25~02:29)로 정의하고, Missions의 워커를 **순차**로 돌린다 — *"they don't work in a swarm or parallel (…) if you do this you end up with more fresh context and kind of fresh head"*(12:17~12:32). 동료가 코드를 봐 주는 것에 빗댄다.

다만 **각 워커는 웹 조사·파일 생성 같은 작은 일에 병렬 서브에이전트를 쓸 수 있다**(12:42~12:53). 그래서 이 페이지의 *쪼갠 문제에 여럿* 과 정면 충돌이라기보다 **층위의 선택**이다: 상위 흐름(설계 → 구현 → 검증)은 순차로 컨텍스트를 새로 하고, 하위 잡일만 병렬. ⚠️ 순차가 더 낫다는 측정은 없다 — *"we actually found"* 뿐.

## 2026-10-20 — 검토용 fan-out/fan-in ([[tech-bridge-three-level-agent-review]])

[[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)의 회계 추출: 같은 지시의 두 에이전트가 월별로 독립 추출(fan-out) → 세 번째 에이전트가 줄 단위로 대조하고 차이를 원문으로 정리(fan-in) → 다시 두 에이전트가 최종 기록을 확인(07:56~08:18). 병렬화의 목적이 속도가 아니라 **교차 검증**인 형태다. reduce 쪽 병목은 원문 control total(월 인쇄 잔액)이 기준을 주어 완화된다. → [[three-level-agent-review]] · [[cross-model-prior-intersection]](⚠️ 긴장)

## 2026-11-01 — 앱의 버튼이 된 스웜: Kimi swarm ([[tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5]])

[[nick-saraev|Nick Saraev]](추정)가 [[kimi|Kimi]] 앱의 swarm 버튼을 시연한다: *"if you click on that button, it'll actually task like hundreds of agents to go out and find information for you."*(08:41~08:49) — 요청은 *"put together 10 independent landing pages for fake products"*(08:49~08:53), *"instead of me just speaking with a single agent (…) I'm actually uh delegating to a a swarm. This is just natively supported by Kimmy[=Kimi] out of the box."*(08:54~09:02)

이 페이지의 스웜은 Pstack 스킬 · 사내 하네스 · 연구 실험처럼 **사람이 짜는 구성**이었다. 여기서는 **제품 UI의 기본 기능**이고, 실행 중 스웜이 *"cool UX panel"*(09:19~09:22)로 **사용자에게 되묻는다**(제품 구성 · 스타일). ⚠️ 실제 에이전트 수 · 분업 방식 · 결과물은 영상에 나오지 않는다(*"hundreds"* 는 화자 표현).

## 2026-12-22 — Antigravity의 스웜은 사용자 플러그인에서 시작했다 (Ishaan Dey, [[tech-bridge-ishaan-dey-judgement-is-the-last-job]])

한국어 해설 + 발표 원음 영어 발췌 여덟 곳(두 트랙 일치, 무캡션 구간 없음). 원본 발표 `JNcLmpm7Gds` 미열람.

- 이력(내레이션): *"그래서 여러 에이전트가 한 팀처럼 일하는 기능을 만들었죠."*(02:08~02:12) *"다만 그때는 모델이 아직 부족해서 할 일을 꽤 촘촘히 정해줘야 했습니다."*(02:12~02:16) *"최근에는 이것이 에이전트 스웜이 됐습니다."*(02:18~02:20) *"모델이 똑똑해진 만큼 제약을 풀었고 구글 사람들은 더 큰 일을 맡깁니다."*(02:24~02:28)
- **출처(원음)**: *"The agent swarm example I mentioned earlier actually started as a plugin through our extensibility system."*(04:38~04:42) *"by giving the users surface area to explore and create value for themselves, we were able to learn from it and iterate on the products to make the core better."*(04:46~04:55)

스웜이 위에서 설계된 기능이 아니라 **사용자 확장에서 올라와 제품의 핵심이 된** 사례이고, 제약의 촘촘함이 모델 능력에 따라 풀렸다는 기록이다(→ [[capability-time-window]]).

## 2026-12-22 — 수학을 빨리 잘하게 된 까닭: 한 문제에 에이전트 1만 개 ([[tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 발췌 자리 열네 곳 약 4분 18초 — 영상의 41%가 무캡션).

- *"올트먼은 에이전트 때를 꼽습니다. 여러 AI가 한 문제를 나눠 맞는 방식이에요."*(07:22~07:26)[=에이전트 떼 · 나눠 맡는] *"문제 하나에 쏟을 수 있는 컴퓨터 힘이 해마다 엄청나게 늘었고 이제는 에이전트 만 개를 한 문제를 붙일 수 있다는 거죠."*(07:27~07:33)
- *"그런데도 올트먼은 우리가 아직 너무 작게 생각한다고 말합니다."*(08:01~08:03)

⚠️ *만 개* 는 내레이션 · 챕터 제목(*에이전트 1만 개*)의 표현이고 더빙은 *thousands* 다. 뒤(07:37~08:02)는 무캡션. [[ai-formal-verification]]에 적힌 *1만 개의 에이전트가 푼 결과* 와 같은 사례인지는 캡션으로 정할 수 없다.

## 2026-12-23 — 여럿의 이득은 대부분 속도라는 주장 ([[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]: *"usually it's about latency. There's some intelligence effects, but it's actually quite slight."*(03:20~03:24) 나눌 수 있는 문제에서는 *"you can get the problem done much faster."*(00:59~01:01)
- 쪼갠 문제에 여럿을 붙이는 스웜은 이 구분에서 *빨라지는* 쪽이다. ⚠️ 위의 수학 사례(한 문제에 에이전트 1만 개)와는 강조가 다르다 — 이득이 토큰 양에서 왔는지 병렬 배치에서 왔는지 가를 근거가 없어 미해소로 둔다. → [[agent-topologies]](신규)

## 2026-12-25 — 갈래에는 스웜, 전부에는 아니다 ([[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]])

한국어 해설(내레이션 + 방송 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 서브에이전트를 늘 최대로 부르려는 [[xqc|xQc]]에게 한 말(화자 미특정): *"Some stuff is not, so actually if you swarm everything that can actually slow you down."*(08:21~08:25)
- 알맞은 자리는 서로 다른 시제품이다: *"swarmed a few different prototypes"*(08:31) 부품을 나눈 첫 버전과 달리 **결과를 비교해 고르는** 병렬이다. → [[prototype-wide-then-one-deep]](신규)
- 12-23 절의 *여럿의 이득은 대부분 속도* 에 조건이 붙는다. 나눌 수 없는 일에서는 속도도 잃는다.
