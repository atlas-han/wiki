---
title: "작업 녹화 채용 (Work-Recording Hiring) — 면접 대신 일하는 화면을 본다"
type: concept
category: pattern
tags: [hiring, work-sample, screen-recording, ranking-agent, paid-trial, agent-era-skills]
aliases: [작업 녹화 채용, 영상 채용, work sample hiring, screen recording hiring]
related: [agent-change-evidence, agent-manager-analogy, ai-jobs-impact, ai-engineering-skills-map, curiosity-maxing, one-layer-below]
first-seen: tech-bridge-ryan-carson-managing-20-agents
sources: [tech-bridge-ryan-carson-managing-20-agents, tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code, tech-bridge-vb-junior-hired-irrefutable-proof, tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]
created: 2026-11-17
updated: 2026-12-22
---

# 작업 녹화 채용 (Work-Recording Hiring)

**사전 면접 · 화상 통화 없이 지원자가 에이전트와 일하는 화면 녹화와 그 결과물만으로 뽑는 방식.** [[ryan-carson|Ryan Carson]]이 [[untangle|Untangle]]에서 쓰는 절차로, [[tech-bridge-ryan-carson-managing-20-agents]](2026-11-16 한국어 해설)에서 왔다. 그가 에이전트의 작업을 *영상으로 확인* 하는 것과 같은 원리를 사람에게 옮긴 것이다. ⚠️ 원 글 · 발표 미열람, 해설 전달.

## 절차 (해설 전달)

| 단계 | 내용 |
|---|---|
| 1. 작업 녹화 | 지원자가 자기가 관리하는 앱에 새 기능을 넣는 과정을 화면 전체로, 45분쯤, 편집 없이. **무급** — *문을 열고 들어오는 값* |
| 2. 순위 | **랭킹 에이전트** 가 영상과 대본을 보고 순위를 매긴다(8월 글에서는 사람이 보고 추렸고 10월 발표에서 에이전트로 넘어갔다) |
| 3. 유급 과제 | 상위 5명. 코딩 에이전트 계정을 받아 실제 코드베이스에서 PR 하나를 머지 직전까지. 고정 보수 · 16시간 · 비밀 유지 계약 · 작업 화면 전부 녹화 |
| 4. 통화 | 최종 후보에게 처음 건다 |

*"보는 건 작업과 결과물뿐입니다."*(06:12)

## 무엇을 보나

- **말.** 웅얼거리거나 생각을 소리 내어 말하지 않는 지원자는 무슨 생각으로 작업하는지 알기 어려웠다고 한다 — 에이전트에게 지시하고 결과를 판단하는 과정이 곧 평가 대상이다.
- 지난 채용에서는 유급 과제 16시간 분량의 영상을 Carson이 전부 직접 봤다 — 고역이었지만 사람을 파악하는 데는 좋았다고.

## 위키의 읽기

- 에이전트 시대의 실력이 *코드를 쓰는 손* 이 아니라 *에이전트를 굴리는 과정* 에 있다면, 그 과정을 직접 보는 것이 가장 짧은 평가라는 논리다. [[agent-change-evidence]]가 에이전트에게 *코드 + 믿어도 되는 이유* 를 요구하듯, 지원자에게도 결과물과 그 과정의 기록을 요구한다.
- ⚠️ **1단계가 무급이다** — 45분 녹화를 지원 비용으로 지원자에게 넘긴다. 순위를 에이전트가 매긴다는 점(편향 · 이의 제기 절차)도 소스는 다루지 않는다.
- ⚠️ 한 회사 · 한 창업자의 방식이고 채용 결과(재직 · 성과)를 비교한 수치는 없다. *"모두가 이렇게 뽑게 될 거라는 게 그의 주장입니다."*(07:39~07:40)는 주장으로만 기록한다.

## References

- [[tech-bridge-ryan-carson-managing-20-agents]] · [[ryan-carson]]
- 채용 방식 글 https://x.com/ryancarson/status/2090551925552959536 (설명란, 위키 미열람)

## 2026-11-28 — 다른 회사의 다른 답: 코딩 면접을 에이전트 면접으로 ([[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]])

[[anthropic|Anthropic]]의 채용 변화([[katelyn-lesse|Katelyn Lesse]] 인터뷰의 한국어 해설, 내레이션 전달). 면접 자체를 없앤 [[ryan-carson|Ryan Carson]]의 방식과 달리 **면접은 두고 손코딩 자리만 바꿨다.**

- *"엔트로픽은 제품과 플랫폼 조직 전반에서 코딩 면접을 단계적으로 없앴습니다."*(08:34~08:39)
- *"대신 코딩 에이전트를 쓰는 면접을 시험하고 있습니다. 에이전트가 짠 코드나 설계를 리뷰하거나 에이전트로 직접 만들어 보는 식입니다."*(09:02~09:08)
- *"설계 면접과 지난 프로젝트를 묻는 면접은 그대로입니다. 바뀐 건 손코딩을 보던 자리 하나입니다."*(09:09~09:12)
- 레벨 기준도 흔들린다고 한다: *"예전에 2년 걸린 프로젝트를 이끌었다면 그 자체로 복잡한 일을 했다는 증거였습니다. 그런데 2년 짜리로 보이던 이번 이전은 다섯에서 여섯 달에 끝났습니다."*(09:15~09:25)

공통점은 *손으로 코드를 치는 능력* 을 보던 자리가 *에이전트와 일한 결과를 보는* 자리로 바뀐다는 것. ⚠️ **없앤 이유(08:42~09:02)는 무캡션** 이라 두 회사의 근거를 견줄 수 없다. 에이전트 면접은 *시험하고 있습니다* — 확정된 절차가 아니다.

## 2026-12-22 — 지원자 쪽의 답: 만든 것의 더미 (OpenAI VB) ([[tech-bridge-vb-junior-hired-irrefutable-proof]])

이 페이지가 *회사가 일하는 화면을 본다* 쪽이라면, [[vaibhav-srivastav|VB]](OpenAI 개발자 경험 팀)는 같은 질문에 **지원자 쪽** 에서 답한다 — 연차 대신 반박할 수 없는 증거, 그 증거는 n = 1 제품의 포트폴리오다.

- 원음: *"Like if you can show with like an irrefutable sort of like proof that you have the skill set to get any task thrown at you today"*(01:17~01:24) *"It's just stuff that is built for n equals one"*(01:50~01:52)
- 내레이션: *"이게 오늘의 그 하나입니다. 몇 년 일했느냐가 아니라 무엇이든 해낼 수 있다는 반박할 수 없는 증거."*(01:33~01:38)

→ [[curiosity-maxing]]. ⚠️ 이 짝짓기는 위키의 읽기다. 이 편은 채용 절차(면접 · 과제)를 말하지 않는다.

## 2026-12-22 — Anthropic: 코딩 면접을 없애고 Claude와 고치고 만들고 설명하게 한다 ([[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]])

한국어 해설(내레이션 + 영어 원음 발췌 열두 곳이 두 트랙 모두에 영어로 잡힘, 무캡션 구간 없음 — 발췌의 화자는 캡션에 표시되지 않아 내레이션이 이름을 댄 곳만 그 사람으로 적었다). [[katelyn-lesse|Katelyn Lesse]] · [[boris-cherny|Boris Cherny]]의 Lex Fridman #507.

- *"앤스로픽은 이제 개발자를 뽑을 때 코딩 면접을 보지 않습니다."*(00:00~00:02)[=Anthropic] 원음(화자 미표시): *"We have phased out coding interviews."*(00:11)
- 원음(Katelyn Lesse): *"Some system and you work with Claude to like fix issues in it, or maybe you're starting from scratch and you're using Claude to build something interesting and ambitious, and you're able to explain why it works the way it works and what it's able to do."*(00:53~01:03)
- 해설: *"결과물만 내는 게 아니라 이해했는지까지 보는 거죠."*(01:18~01:19)
- 누구를 뽑나(화자 미표시): *"But we hire the versions of those people who are like, I'm going to be AGI piled and I'm going to work in the way that we work today."*(03:10~03:20)[=AGI-pilled] — 반대로 *"그래서 5년 전 방식 그대로 ID를 열고 직접 코드부터 짜겠다는 사람은 뽑지 않는다고 합니다."*(02:46~02:51)[=IDE]
- 이 페이지의 *작업 녹화* 와 같은 방향(일하는 모습을 본다)이지만, 여기서는 **설명** 이 시험의 끝에 붙는다. ⚠️ 본인 표현으로 *몇 가지 면접을 실험 중* 이다.
