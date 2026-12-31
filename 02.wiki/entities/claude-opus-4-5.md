---
title: Claude Opus 4.5
type: entity
category: model
tags: [anthropic, claude, opus]
aliases: [Opus 4.5]
sources: [anthropic-harness-design-long-running-apps, anthropic-managed-agents, tech-bridge-company-brain-security, tech-bridge-vercel-eve-filesystem-agent, tech-bridge-horthy-state-of-software-factory, tech-bridge-claude-managed-agents-workshop-1, tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents, tech-bridge-better-stack-three-claudes-f1-overtake-blender]
links: []
created: 2026-05-25
updated: 2026-12-31
---

# Claude Opus 4.5

[[anthropic|Anthropic]] Claude 시리즈의 한 세대 전 플래그십. [[anthropic-harness-design-long-running-apps]] 초기 실험의 메인 coding 모델.

## 알려진 사실

- [[anthropic-harness-design-long-running-apps]] 첫 버전(레트로 게임 메이커)의 generator. Solo 20분 $9 vs full harness 6시간 $200 비교의 그 모델.
- [[claude-sonnet-4-5|Sonnet 4.5]]에서 두드러졌던 [[context-anxiety|context anxiety]]는 Opus 4.5 시점에서 *자체적으로* 사라짐 → [[context-resets-and-compaction|context resets]]을 harness에서 dropped 가능 ([[anthropic-managed-agents]] 인용).
- [[anthropic-harness-design-long-running-apps]] 시점에서는 sprint construct로 work decomposition을 받아야 일관성을 유지 → [[claude-opus-4-6]] 등장 후 제거.
- (2026-09-10) [[tech-bridge-company-brain-security]]의 SRE 사례에서 [[promptql|PromptQL]] 에이전트의 **현재 모델**로 지칭된다 — 엔지니어가 LIKE 쿼리를 쓴 에이전트에게 *"이 멍청아. 이게 Opus 4.5야. 이러지 마"*. ko 자막은 *"작품번호 4.5"* 로 오역. 그 발표의 촬영 시점 앵커 중 하나.

## 위치

- 같은 세대 하위: [[claude-sonnet-4-5]]
- 후속: [[claude-opus-4-6]]

## 외부 증언 (2026-09-19 · [[tech-bridge-vercel-eve-filesystem-agent]])

[[vercel|Vercel]]의 [[andrew-qu|Andrew Qu]]가 이 모델과 [[claude-code|Claude Code]]의 조합을 **자사 에이전트를 세 번 실패한 뒤의 비교 기준**으로 삼는다.

> 그리고 나서 **[[claude-code|클로드 코드]]와 [Opus] 4.5**가 출시되었습니다. 음, 정확히 말하자면 **[Opus] 4.5가 출시되었고, 클로드 코드와 밀접한 관련**이 있는데 … **그들은 파일 시스템 에이전트라는 개념을 새롭게 제시했습니다.** (07:22~07:30)

> **"와, 클로드 코드와 [Opus] 4.5는 우리가 이전에 가지고 있던 것과 비교하면 거의 인공 일반 지능(AGI)이나 다름없네."** … **거의 모든 질문에 막힘없이 답해줬습니다.** (07:38~07:53)

**이 위키가 받은 이 모델에 대한 제3자 평가 중 가장 강한 표현**이고, 동시에 가장 느슨한 것이기도 하다 — *"거의 AGI"* 는 **자사 에이전트와의 상대 비교**이지 절대 평가가 아니다. 화자 자신이 비교 대상을 *"우리가 손으로 키운 에이전트"* 라고 못 박는다.

⚠️ 수치는 *"eval 점수 두 배"* 하나뿐이고 실체가 없다. ⚠️ 화자는 모델의 능력과 [[claude-code|Claude Code]]라는 하네스의 기여를 **가르지 않는다** — 그가 실제로 가져간 것은 모델이 아니라 [[file-system-agent|파일 시스템이라는 설계]]였다. ⚠️ ko 자막이 한 문단에서 *오퍼스*·*오푸스* 두 표기로 갈린다.

- (2026-10-15 · [[tech-bridge-horthy-state-of-software-factory]]) [[dex-horthy|Dex Horthy]]가 **"good enough" 전환점**으로 부른다: *"since uh January when we all picked up Opus 4.5 and decided this stuff was good enough"*(01:51~01:57) — 그 뒤 리뷰 품질 하락·PR당 인시던트 증가를 말한 5월 리포트(⚠️ 미특정, 수치 없음). ko는 이 영상에서도 Opus를 **"작품번호"**(07:36, Opus 4)로 옮긴다.

## References

- [[anthropic-harness-design-long-running-apps]]
- [[anthropic-managed-agents]]
- [[tech-bridge-company-brain-security]] — 제3자 사용 언급 (2026-09-10)

## 2026-12-21 — Claude Code 팀의 전환점으로 꼽힌 모델 ([[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 무캡션 없음 — 영어 인용은 en-orig의 원음 자리, ko-orig도 같은 영어를 잡았다. 화자 표시는 없어 문맥으로 정했다).

- 내레이션: *"전환점은 2025년 말 오퍼스 4.5 모델이 나왔을 때였습니다."*(01:07~01:12)[=Claude Opus 4.5] *"클로드가 90%를 쓰면 나머지 10%는 손으로 다듬었죠."*(01:16~01:20) *"편집기를 한 달 동안 한 번도 열지 않았다는 걸 깨닫습니다."*(01:23~01:24)
- ⚠️ 모델 이름은 내레이션에만 있고 Boris의 원음 발췌에는 없다. 원음의 시점 표현은 *"That happened maybe February of this year, or something."*(01:55~01:57) 이고, 둘의 관계는 녹화 시점을 몰라 정하지 않았다.

## 2026-12-31 — 1년 뒤 같은 과제: 보지 않고 렌더 시간만 줄였다 ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

2026년 12월에 다시 돌린 결과다. 결과 사이트는 출시일을 2025-11-24로 적는다.

- 비평가 둘을 불렀고 둘째가 3점을 준 뒤 다시 부르지 않았다(결과 사이트). 그런데도 중계 수준이라고 스스로 판단했다.
- 그 뒤 그림을 보지 않고 127번을 고치며 *"그림 한 장을 만드는 데 몇 초가 걸리는지만 비교했습니다."*(01:51~01:55)
- 이름 규칙을 잘못 짚어 카메라 여섯 대 중 네 대를 지웠고, 확인용 그림은 열지 않았다. → [[agent-visual-qa]]
- 하위 에이전트는 4개, 비용은 61달러다.
