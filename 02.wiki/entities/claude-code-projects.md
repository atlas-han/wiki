---
title: Claude Code 프로젝트 (Claude Code Projects)
type: entity
category: product
tags: [anthropic, claude-code, desktop-app, multi-agent, orchestration, agent-attention]
aliases: [Claude Code projects, 클로드 코드 프로젝트]
sources: [tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day, tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]
created: 2026-12-25
updated: 2026-12-28
---

# Claude Code 프로젝트

**[[claude-code|Claude Code]] 데스크톱 앱의 기능으로, 사용자가 프로젝트의 Claude 하나와 이야기하면 그 Claude가 다른 Claude들에게 일을 나눠 준다.** [[boris-cherny|Boris Cherny]]가 Lex Fridman Podcast #507에서 자기 코딩의 약 90%를 여기서 한다고 말했고, 한국어 해설 [[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]]로 들어왔다.

> ⚠️ 해설 전달이다. 영어 인용은 팟캐스트 원음 발췌(ko-orig)이며 캡션의 *quad* 는 Claude다. 위키는 원본과 제품 문서를 열지 않았다.

## 어디에 있나

- *"you go to the desktop app, code tab, projects."*(00:43~00:45)

## 어떻게 도나

1. 프로젝트의 Claude에게 일을 준다.
2. *"quad will start other quads that will do this work. The other quads will talk to each other. They'll talk to the project"*(07:35~07:42)
3. *"only when it needs your attention will it surface stuff."*(07:44~07:46) 한 일과 필요한 도움을 함께 말한다.

사용자는 아래층과 직접 말하지 않는다: *"I'm no longer interacting with the quads under the project."*(07:54~07:58)

## 무엇을 고치려 했나

여러 세션을 직접 오가던 화면이다. Boris는 그 경험을 *"it feels like TikTok or something."*(07:00~07:02) 이라고 했다. → [[agent-attention-management]]

## 위키에서의 좌표

- [[agent-topologies]]: 맡은 Claude 하나가 여럿을 거느리는 모양이다. 아래의 Claude끼리도 말한다는 점은 단순한 부모 · 자식 구조와 다르다.
- [[claude-tag]]: 같은 사람의 나머지 작업은 Slack에서 Claude를 태그하는 쪽이다(내레이션).

## ⚠️ 유보

- 만든 사람의 설명이다. 출시 시기 · 요금 · 동시 실행 한도는 캡션에 없다.
- 프로젝트의 Claude가 무엇을 사용자에게 올리고 무엇을 덮는지의 기준은 나오지 않는다.

## References

- [[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]] · [[claude-code]] · [[boris-cherny]] · [[agent-attention-management]]

## 2026-12-28 — 일의 95%, 나머지는 태그 ([[tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[boris-cherny|Boris Cherny]]의 X 글이고 위키는 열지 않았다.

- *"일의 95%를 프로젝트라는 곳에서"*(00:21) 한다. 12-25 절의 소스에서는 코딩의 약 90%였다. ⚠️ 두 말의 날짜와 기준이 같은지는 확인하지 못했다.
- 맡기는 일의 크기: 밖으로 나가는 통신을 걸러 주는 프로그램을 통째로 만들어 달라는 것이 예시다.
- 사람이 보는 화면: *"밤사이 끝낸 일이 표로 정리돼 승인을 기다리고 있어요."*(00:59~01:03)
- 여는 곳은 같다. 데스크톱 앱의 코드 탭에서 새 프로젝트를 만든다.
