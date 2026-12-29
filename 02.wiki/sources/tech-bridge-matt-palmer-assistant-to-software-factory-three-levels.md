---
title: "Tech Bridge — AI 비서 하나로 시작해 개발팀을 만드는 3단계 (한국어 해설, Matt Palmer의 *From Assistant to Software Factory*)"
type: source
tags: [matt-palmer, grokbot, grok-build, software-factory, bug-triage, team-bot, cloud-agents, context-pollution, slack, datadog, human-approval, korean-narration, video]
source-url: https://www.youtube.com/watch?v=sTbu1-fGKuo
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Matt Palmer, *From Assistant to Software Factory - 3 levels*(17:58, 자막 대조)
date-published: 2026-12-28
ingested: 2026-12-29
created: 2026-12-29
updated: 2026-12-29
---

# Tech Bridge — AI 비서 하나로 시작해 개발팀을 만드는 3단계

[[tech-bridge|Tech Bridge]]의 **9:39 한국어 해설, 공식 챕터 8.** [[matt-palmer|Matt Palmer]]가 [[grokbot|Grok Bot]]을 비서, 일 하나를 맡은 봇, 서로 부르는 봇 팀의 세 단계로 키우는 과정을 옮긴다. 해설은 두 봇이 일을 나눴는데도 **왜 사람을 불렀는가** 로 시작해 그 답으로 끝난다.

> **트랙과 인용.** 시각만 붙은 인용은 이 해설의 ko-orig다(내레이션 + 영어 원음 발췌 일곱 곳, 약 27%). `원본` 이 붙은 시각은 원본 영상(`nxi9M5jVTs0`)의 영어 자동 자막이다.
>
> ⚠️ 원본은 자동 자막 전문만 대조했고 화면은 보지 않았다. 대화창의 문구는 해설이 읽어 준 것이다. 만든 회사 사람의 제품 시연이다.

## 1단계 — 비서 (00:23~01:37)

- 출시일이 바뀌면 초대장, 대화방, 일정표를 모두 고쳐야 한다. 새 날짜를 한 번만 알려 준다: *"it can keep all of these things in sync"*(01:03~01:05)
- 달력, 대화방, Notion을 먼저 연결해야 한다.
- 날짜가 아직 없으면 매일 대화방을 살피게 한다. → [[scheduled-agent-automations]]

## 2단계 — 일 하나를 맡은 봇 (01:37~06:55)

- 신고가 들어오면 시작한다. 예는 할인 코드를 넣으면 결제가 멈추는 오류다.
- 스킬의 순서: *"Read a bug report, note the error, note an endpoint, note feature flags that changed, and then reproduce it, make a small change, run tests, open a PR"*(02:13~02:20)
- 봇을 만드는 까닭: *"what I want to do is remove myself from that loop."*(02:30~02:33)
- **팀 봇**: *"You're creating separate instances of this bot that have shared context and memory."*(03:27~03:31) 누구나 쓰지만 고치는 것은 만든 사람이다.
- Datadog을 연결하고 Slack에 초대한다. 봇은 원인을 찾은 뒤 묻는다: *"Do you want me to kick off a cloud agent to fix this thing?"*(04:33~04:35)

### 왜 둘로 나누나 (04:46~06:01)

- ⭐ *"Often if we pollute context in a coding agent, we get sub optimal results."*(05:14~05:18)
- Grok Bot이 기록에서 관련된 것만 골라 Grok Build에 넘긴다. → [[manager-bot-coding-agent-split]]
- 원본의 비유는 지원 엔지니어와 선임 엔지니어다: *"hand off a very refined set of context"*(원본 13:12~13:14)

### 고친 코드는 누가 확인하나 (06:01~06:55)

- 클라우드 에이전트가 환경을 띄워 고치고, 검증하고, PR을 연다. 해설은 가게에 바로 반영됐다는 뜻이 아니라고 덧붙인다.

## 3단계 — 봇이 봇을 부른다 (06:55~09:39)

- 손님 글 다섯 개를 고객 지원 봇이 오류, 요청, 칭찬으로 나누고, 오류에는 담당 봇을 부른다: *"this bot can call our prod triage bot on errors."*(07:44~07:47)
- 팀마다 자기 봇을 관리한다: *"두 팀이 같은 봇의 설정을 번갈아 고칠 필요가 없어요."*(08:19~08:24) → [[agent-identity-separation]]
- ⭐ 그런데 답장 끝에 Palmer의 이름이 있다. *"화면에 나온 설정에선 봇이 쓴 글만으로는 코드를 고치는 AI를 실행할 수 없대요."*(08:53~08:58) *"여기선 코드를 고치는 AI를 사람의 계정으로 실행해야 합니다."*(08:58~09:02)
- 남는 일: *"시작을 허락하고 고친 코드를 살펴보는 일은 남았습니다."*(09:23~09:25)

## 원본과 대조

> ⚠️ Contradiction: 3단계의 끝이 다르게 들린다. 원본에서 Palmer는 *"the handoff triggers the exact same workflow on a prod triage bot and it kicks off a cloud agent to go fix that bug."*(원본 16:16~16:22)라고 말하고 허락을 기다리는 대목은 말하지 않는다. 해설은 화면의 설정을 읽어 사람의 허락이 필요하다고 전한다. 위키는 화면을 보지 않아 어느 쪽이 실제 동작인지 정하지 않는다.

- **소프트웨어 공장.** 원본은 2단계의 끝을 이렇게 부른다: *"This is the start to a software factory"*(원본 14:26) 뜻은 *"taking yourself out of the loop, letting agents do more on your behalf, and then reviewing that code."*(원본 14:19~14:24)이다. 해설 본문에는 *공장* 이라는 말이 나오지 않는다. → [[software-factory]]
- **Grok Build의 옛 이름.** *"Build, by contrast, formerly Cursor, right? Is a coding harness."*(원본 04:10~04:12) → [[grokbot]]
- **가벼운 하네스와 무거운 하네스.** 원본은 Bot이 더 빨리 돌고 빨리 뜬다는 점도 나누는 까닭으로 든다. 해설은 맥락 오염만 옮겼다.
- 한 시간이 걸리던 일정 변경, 스킬, 팀 봇의 설명은 원본과 같다.

## 위키의 읽기

- 세 단계는 자율성의 단계라기보다 **시작 신호의 단계** 다. 사람이 말한다 → 신고가 올라온다 → 다른 봇이 부른다. 코드를 고치는 2단계와 3단계에서는 끝의 검토가 사람에게 남는다.
- 해설이 짚은 허락은 봇이 봇을 부르는 구조에서 중요한 자리다. 손님 글이 그대로 코드 수정으로 이어지면 외부의 글이 실행 권한을 얻는다. 사람 계정을 요구하는 설정은 그 길을 끊는다.

## ⚠️ 유보

- 가게와 손님 글은 시연용이다(원본에서 *theoretical feedback widget*). 고친 비율, 비용, 오진은 나오지 않는다.
- 비교 대상이 자사 제품 둘뿐이다. 원본은 다른 코딩 도구도 붙일 수 있다고 한다.

## 등장 인물 · 조직 · 개념

- 인물: [[matt-palmer]]
- 제품: [[grokbot]] · Grok Build · Slack · Datadog · Notion
- 개념: [[manager-bot-coding-agent-split]] · [[persistent-agent-teams]] · [[software-factory]] · [[factory-is-trigger-and-loop]] · [[scheduled-agent-automations]] · [[agent-identity-separation]]

## References

- 영상: https://www.youtube.com/watch?v=sTbu1-fGKuo (raw: `01.raw/articles/2026-12-28_AI 비서 하나로 시작해 개발팀을 만드는 3단계.md`)
- 원본(영어 자동 자막 대조): Matt Palmer, *From Assistant to Software Factory - 3 levels* — https://youtu.be/nxi9M5jVTs0
