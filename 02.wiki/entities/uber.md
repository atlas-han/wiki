---
title: Uber
type: entity
category: org
tags: [ride-hailing, mobile, monorepo, debugging-agent, platform-engineering]
aliases: [우버, Uber Technologies]
links:
  - https://www.uber.com
sources: [tech-bridge-uber-debug-assist, tech-bridge-stigg-ai-companies-building-banks, tech-bridge-kimchi-cost-per-task-harness, tech-bridge-factory-bug-report-to-production, tech-bridge-claude-fable-5-2-announcement, tech-bridge-owain-lewis-deleted-all-claude-code-skills, tech-bridge-uber-cto-ai-adoption-mandate-failed]
created: 2026-10-09
updated: 2026-12-22
---

# Uber

차량 호출·배달(Uber Eats) 회사. 이 위키에는 [[tech-bridge-uber-debug-assist]]에서 **사내 디버깅 에이전트 [[debug-assist|Debug Assist]]를 운영하는 엔지니어링 조직**으로 처음 등장한다. 화자는 [[kriti-dangi|Kriti Dangi]].

> ⚠️ 아래는 전부 **화자의 자기 진술**이다. 이 위키는 원 자료를 확인하지 않았다.

## 소스에 나온 Uber 엔지니어링 (자막 근거)

- **버그 유입 도구 둘** — *Wisdom*(사내 직원·베타 테스터의 인앱 수동 신고, 로그·스크린샷·메타데이터 자동 첨부, 00:26~01:42) · *Healthline*(크래시·행·성능 저하를 자동 수집하는 앱 품질 분석 도구, 스택 트레이스·크래시 덤프 포함, 01:46~02:33)
- **규모** — 연 약 5만 건이 엔지니어에게 배정, 90% 고객 영향, 페이지 12,000건(02:37~02:50) · 해결에 평균 약 28일(04:22~04:28)
- **코드베이스** — 여러 **모노레포**에 많은 팀이 기여(03:49~04:01), *"billions and billions of lines of code"*(12:48~12:50, ⚠️ 수사) · 앱 하나에 활성 기능 플래그 *"at least tens of thousands"*(13:28~13:31) · 모듈 예: Rider · Driver · Uber Eats(26:41~26:45)
- **에이전트 플랫폼** — 에이전트 약 8개 · 모노레포 5개 · 단일 Python 코드베이스(PEX)(16:23~16:37) · 사내 스킬 마켓플레이스 플러그인 약 3,000개(17:09~17:16) · 시뮬레이터·에뮬레이터 전담 인프라 팀(23:02~23:11) → [[harness-as-platform]]

## 제3자가 말하는 AI 예산 소진 (2026-10-12 · [[tech-bridge-stigg-ai-companies-building-banks]] · [[tech-bridge-kimchi-cost-per-task-harness]])

두 벤더 발표가 Uber의 AI 사용 예산 소진을 든다 — ⚠️ 둘 다 출처 미제시, Uber 자신의 진술이 아니다.

- [[tech-bridge-kimchi-cost-per-task-harness]](Laura, [[cast-ai|Cast AI]]): Uber CTO가 *"in the last four months (…) used the entire budget of anthropic for the entire year"*(00:58~01:06).
- [[tech-bridge-stigg-ai-companies-building-banks]]([[dor-sasson|Dor Sasson]], [[stigg|Stigg]]): *"Uber saying they're basically torched down their entire uh AI usage consumption budget for the year in just a few weeks into the year."*(03:53~04:04)

> ⚠️ **Contradiction: 넉 달 대 몇 주.** 공급자도 한쪽만 말한다(Anthropic). 같은 보도의 다른 기억일 수 있으나 판정하지 않는다. → [[overspending-underusing-loop]]

## References

- [[tech-bridge-uber-debug-assist]] — first-seen
- [[debug-assist]] · [[kriti-dangi]]
- [[tech-bridge-stigg-ai-companies-building-banks]] · [[tech-bridge-kimchi-cost-per-task-harness]] — AI 예산 소진(제3자 주장)

## 세 번째 판본 — "by April" 헤드라인 (2026-10-17 · [[tech-bridge-factory-bug-report-to-production]])

[[davis-palmie|Davis Palmie]]([[factory-ai|Factory]]): *"We've all seen the headlines about Uber's CTO blowing through the year's AI budget by April"*(02:45~02:50). 기간은 Kimchi 편의 *"in the last four months"* 와 맞고(1~4월), Stigg 편의 *"just a few weeks into the year"* 와는 여전히 어긋난다. ⚠️ 출처 미제시(*"headlines"*), CTO 이름 미발화. 세 판본 모두 벤더 발표 안의 제3자 주장이다.

## Fable 5.2 사전 사용 — 보안 감사에 리뷰 에이전트 170개 (2026-11-11 · [[tech-bridge-claude-fable-5-2-announcement]])

[[fable-5-2|Fable 5.2]] 발표문(해설 전달)에 Uber 엔지니어의 말이 있다. *"10시간 넘는 보안 감사를 맡겼더니 리뷰 에이전트 170개 정도를 내보내고 보고서와 수정 요청까지 들고 돌아왔다고 전합니다."*(04:40~04:47) ⚠️ 엔지니어 이름 · 감사 대상은 해설에 없다.

## 2026-12-22 — 스킬 평가 방식의 출처로 (Owain Lewis · [[tech-bridge-owain-lewis-deleted-all-claude-code-skills]])

한국어 해설(내레이션 + 원음 발췌 네 곳 약 55초가 두 트랙에 영어로 잡힘, 무캡션 구간 없음).

- *"루이스가 우버의 스킬 평가 방식에서 가져온 아이디어가 있습니다."*(07:04~07:06)[=Uber] — 원음: *"So basically run a task once, do it without the skill, and then compare it with running it with the skill and see if there's actually a benefit or see which output you prefer."*(07:08~07:16)

⚠️ Uber의 평가 방식 원문 · 출처는 캡션 · 설명란에 없다. → [[skill-evals]]

## 2026-12-22 — CTO 본인의 인터뷰: 지시는 통하지 않았다, 일 하나를 짝지어 고쳤다 ([[tech-bridge-uber-cto-ai-adoption-mandate-failed]])

12-20 업로드(12-21 07:00 KST). CTO [[praveen-neppalli-naga|Praveen Neppalli Naga]](신규)의 인터뷰 *Running agents across Uber*(진행 [[boris-cherny|Boris Cherny]])의 한국어 해설(내레이션 + 인터뷰 영어 원음 발췌 여덟 곳 약 3분 — 영상의 32%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 인터뷰 `H7RaHot-U7s` 미열람). 위 절들의 Uber 이야기가 벤더 · 엔지니어의 말이었다면 이번엔 **경영진 본인의 원음** 이다.

- 재무 업무: *"What used to be like 15 hours, they were able to automate to get done in a matter of like 30 minutes."*(00:55~01:01) — 해설은 *그 일 하나* 라고 한정한다: *"우버 재무팀의 모든 업무를 이 시간에 끝냈다는 얘기는 아닙니다."*(01:05~01:09)
- 맥락 그래프(GPS 위치 정보 → 요금 · 배차): *"But then we're starting to realize that graph is becoming our core entity."*(02:14~02:18)
- **4월 예산 소진 — 네 번째 판본**: *"우버가 4월에 예산을 다 써버렸다는 얘기가 인터뷰에서 나옵니다."*(03:59~04:01) *"맡겨 놓으면 에이전트가 스스로 계획을 세우고 여러 번 작업하죠. 거기에 드는 비용은 애초에 계산에 넣지 않았다는 겁니다."*(04:10~04:16) 위 10-12 · 10-17 절의 제3자 판본과 달리 **Uber 쪽 인터뷰에서 나온 이야기** 로 전해진다. ⚠️ 이 대목은 내레이션이고 원음은 이어지는 *spend tiers* 대목이다: *"we said spend tiers but people have misunderstood as spend caps. Like there's no cap, it's tiers."*(04:24~04:31)
- 규모(진행자의 숫자): *"일주일에 코드 변경한 65,000건."*(05:22)[=변경안] *"그 중 90%를 AI가 검토한다고 하는데요."*(05:25~05:28) 병목은 배포 쪽: *"it's not going to scale for the volume of agentic diffs that's going to follow."*(05:54~05:58)
- 지역 버그 재현 에이전트와 사내 코딩 에이전트 **Minion**: *"And then they built a tool called Minion, which is our our agent which does the coding and planning and stuff, which is automatically able to go fix that bug and then send the diff to an engineer."*(08:12~08:23) ⚠️ 재현 에이전트가 위의 [[debug-assist|Debug Assist]]와 같은 것인지는 캡션에 없다.
- 인도 해커톤에서 나온 사내 비서: *"now that's our biggest AI assistant in the company."*(07:18~07:21)
