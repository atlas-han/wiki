---
title: "AI가 써 볼 수 있는 앱 (Agent-Drivable App) — 클로드가 직접 쓸 수 있게 앱을 만들어라"
type: concept
category: pattern
tags: [verification, deterministic-replay, seed, test-fixtures, autopilot, headless, agent-qa, claude-code, addy-osmani]
aliases: [클로드가 직접 쓸 수 있게 앱을 만들어라, AI에게 숟가락을 쥐여 줘라, 맛을 볼 수 있는 요리사, agent-usable app]
related: [agent-verification-skill, verifiable-goals, agent-visual-qa, property-based-testing, ai-formal-verification, viewpoint-bug-report]
first-seen: tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps
sources: [tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]
created: 2026-12-22
updated: 2026-12-24
---

# AI가 써 볼 수 있는 앱 (Agent-Drivable App)

에이전트가 만든 것을 **스스로 켜고, 원하는 순간으로 데려가고, 같은 상황을 다시 만들어 확인할 수 있게** 앱 쪽에 손잡이를 먼저 만들어 두라는 원칙. [[addy-osmani|Addy Osmani]]([[anthropic|Anthropic]])가 X 글 *How I use Claude Code to build apps* 에서 *딱 하나만 가져간다면* 으로 꼽은 조언이고, 위키에는 한국어 해설 [[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]]로 들어왔다. ⚠️ 영어 이름은 위키가 붙였다 — 소스의 말은 *클로드가 직접 쓸 수 있게 앱을 만들어라* 와 챕터 제목 *AI가 써 볼 수 있는 앱* 이다.

> ⚠️ 해설 전달이다. 인용은 전부 ko-orig 내레이션이고, 원문 X 글은 위키 미열람.

## 소스에 있는 것

- 조언: *"딱 하나만 가져간다면 이거라고 그가 콕 집은 조언입니다. 클로드가 직접 쓸 수 있게 앱을 만들어라."*(01:41~01:47)
- 비유: *"요리사에게 국을 끓이라면서 맛은 못 보게 하면 어떨까요?"*(01:48~01:50) *"만든 앱을 켜볼 수 없는 AI가 딱 그렇습니다."*(01:56~01:58)
- **숟가락 셋**(스노보드 게임):
  - 재현되는 우연 — *"정해둔 시앗값을 넣으면 똑같은 판이 또 나옵니다."*(02:04~02:07)[=시드값]
  - 한 칸씩 넘기는 시계 — *"둘째는 한 칸씩 넘길 수 있는 시계."*(02:07~02:09)
  - 자동 조정 — *"셋째는 경쟁 선수에게서 옮겨온 자동 조정입니다."*(02:10~02:13) *"선수를 바로 그 앞에 세워놓고 아무 순간에나 멈출 수 있거든요."*(02:16~02:22) ⚠️ 원문 낱말은 확인하지 못했다(더빙 *auto-adjust*).
- **화면 없이 돌리기**: *"게다가 화면을 그리지 않고도 탈 수 있습니다."*(02:23~02:24) *"곱하면 서른여섯 판입니다. 한 시간 어치 스노보드를 클로드는 10초 쯤에 끝냈습니다."*(02:26~02:33)
- **보통 앱의 숟가락**: *"미리 채워둔 데이터베이스, 테스트용 계정, 구석진 화면으로 바로 가는 링크가 숟가락입니다. 다음 기능보다 이것부터 만들게 하세요."*(02:34~02:42) *"앞으로 하는 작업마다 덕을 봅니다."*(02:42~02:44)
- **얻은 것**: *"그런데 위쪽 화살표만 꾹 누르고 있어도 둘이 이겼습니다."*(02:59~03:04) — 사람이 놀다가 찾았을 허점을 전수 실행이 찾았다. *"그 메시지가 사라진 겁니다."*(03:12~03:14)
- **못 얻은 것**: 축하 장면 3초 사이의 재시작 버그는 36판으로 안 나왔다 — *"기계는 조급해하지 않거든요."*(04:13) → [[ai-formal-verification]]

## 위키의 읽기

- 이 손잡이들이 있어야 그 위의 장치가 선다: 확인 순서를 적는 [[agent-verification-skill|verify 스킬]], *질 수 있게 되면* 걸 수 있는 [[verifiable-goals|/goal]], 전수 실행. 즉 **검증 가능성은 앱의 기능** 이고 다음 기능보다 먼저 만든다는 우선순위 주장이다.
- [[agent-visual-qa]]가 에이전트에게 *눈* 을 주는 쪽이라면, 이것은 앱에 *되감기 · 일시 정지 · 순간이동* 을 주는 쪽이다 — 화면을 그리지 않고도 돈다.
- 결정론(시드 · 한 칸 시계)은 [[property-based-testing]]의 반례 재현과도 같은 바탕이다(위키의 읽기).

## ⚠️ 유보

- 게임 한 편의 사례다. 보통 앱의 숟가락 셋(DB · 계정 · 딥링크)은 예시로만 나오고 사례는 없다.
- 36판 · 10초는 측정 조건이 캡션에 없다.
- 위키가 붙인 영어 이름이다.

## References

- [[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]] · [[addy-osmani]] · [[agent-verification-skill]] · [[verifiable-goals]] · [[ai-formal-verification]] · [[property-based-testing]]

## 2026-12-24 — 카메라를 옮길 수 있어야 재현된다 ([[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]])

한국어 해설(내레이션, 인용은 ko-orig). ⚠️ 2차 전달 — 바탕인 OpenAI 블로그는 열지 않았다.

- [[afterlight|Afterlight]] 사례에서 에이전트는 사람이 보낸 화면의 자리로 카메라를 옮겨 결함을 다시 만들었다: *"그래야 AI도 같은 자리에 서서 문제를 보고 고친 뒤에 똑같이 걸어보며 확인할 수 있습니다."*(10:10~10:17)
- 이 페이지의 시드 · 한 칸씩 시계가 **시간** 의 손잡이라면 이것은 **위치** 의 손잡이다(위키의 읽기). → [[viewpoint-bug-report]](신규)
