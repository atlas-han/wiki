---
title: Nate Herk
type: entity
category: person
tags: [youtuber, ai-automation, claude-code, claude-md, prompting, harness]
aliases: [Nate Herk, 네이트 허크, 네이트 워크 (ASR), Nate Walk (ASR)]
links:
  - https://www.youtube.com/watch?v=QvQciQvf9Zo
sources: [tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses, tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets, tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious]
created: 2026-12-22
updated: 2026-12-28
---

# Nate Herk

AI 도구를 다루는 유튜버. 이 위키에는 [[anthropic|Anthropic]] 블로그 글 *Unhobbling agent harnesses* 를 읽고 자기 [[claude-code|Claude Code]] 설정을 점검한 영상의 한국어 해설 [[tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses]](2026-12-11 업로드)로 처음 들어왔다: *"이 글을 읽은 유튜버 네이트 워크는 그렇지 않다고 봅니다."*(02:20~02:22)[=Nate Herk — 설명란 · tags]

> ⚠️ **해설 전달이다.** 이 편은 그의 영어 원음 발췌 여덟 곳이 캡션(ko-orig · en-orig 모두)에 남아 있어 아래 영어 인용은 본인의 말이다(ko-orig 표기). 위키는 원본 영상(`QvQciQvf9Zo`, *Claude Just Released the New Rules of How to Prompt it*)을 열지 않았다. 소속 · 하는 일은 캡션에 *유튜버* 말고는 없다.

## 소스에서 확인되는 것

- **검증을 다 빼라는 게 아니다.** *"I don't think this means we completely remove verification because everyone in their processes has a different definition of good"*(02:25~02:33)<!--k--> *"What they're saying to remove is the intermediate steps."*(02:42~02:44)<!--k-->
- **모호한 기준이 낭비를 만든다.** *"But if you have a very specific this means, you know, this is good, stop when you hit this, verify X, Y and Z exactly. I don't think that's going to be wasting a ton of tokens or time."*(03:08~03:17)<!--k--> → [[verifiable-goals]]
- **자기 설정 점검 결과.** *"But what it did find is that I force sub agents. So the 55% pattern from the article, three skills always split their work across sub agents. Instead of letting Claude decide."*(06:38~06:47)<!--k--> 그리고 CLAUDE.md 끝의 한 줄 교훈들: *"rather than baking it into maybe that skill or having like a deterministic check to make sure that thing doesn't happen again."*(07:08~07:13)<!--k--> → [[prompt-debt]]
- **effort 대신 지시를 더해 왔다는 고백.** *"I would then add more instructions to that skill. That would be my default go to rather than my default being, Okay, let's just try this task on high."*(09:04~09:11)<!--k--> → [[reasoning-effort-levels]]
- **결정적 과정이면 에이전트가 아니다.** *"Maybe some of the use cases that you're using Claude for, it should just be a Python script"*(10:07~10:10)<!--k-->

## References

- [[tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses]] · [[anthropic]] · [[prompt-debt]] · [[harness-pruning]]

## 2026-12-22 — ChatGPT Skydive 실사용: *게임은 추천, 표는 비추천* ([[tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets]])

한국어 해설(9:08, 무캡션 없음 — 본인의 영어 원음 여섯 자리가 두 트랙에 같은 영어로 잡혔다). [[openai-skydive|Skydive]](신규)로 맥을 말로 조작해 도시 건설 게임을 만들고([[codex|Codex]] 병행) 최근 영상 다섯 편의 성적을 구글 시트로 정리했다.

- 게임 테스트를 재촉하며: *"Can you go faster? Like test features faster, click around, try things, just move a lot quicker than this."*(00:36~00:41)
- 두 갈래 일을 놓치지 않는 것에 감탄: *"It feels like you're literally Just talking to a human."*(03:11~03:12)
- 느림의 진단: *"But look how slow this is. Like truthfully, the typing is not very fast."*(05:57~05:58)
- 규칙: *"is there an API? Is there a CLI? If yes, use those a hundred times out of a hundred."*(08:11~08:15) → [[live-steering-vs-delegation]](신규)
- 스스로 깨달음(내레이션): *"이거 그냥 코덱스에 부탁했으면 사용량이 훨씬 적게 들었을 텐데."*(08:40~08:44)
- 커뮤니티: *"허크의 커뮤니티엔 초보자들이 일주일 동안 매일 과제를 하는 과정이 있어요."*(05:08~05:12)

⚠️ 설명란에 원본 영상 링크가 없다.

## 2026-12-28 — Felix Rieseberg를 인터뷰하다 ([[tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious]])

한국어 해설(내레이션 + 인터뷰의 영어 원음 발췌, 인용은 모두 ko-orig). 인터뷰는 열지 않았고 [[felix-rieseberg|Felix Rieseberg]]의 블로그 글(2026-10-13)은 원문을 열었다.

- [[felix-rieseberg|Felix Rieseberg]]와의 인터뷰(`WAgDpy3XecM`)가 바탕이다. 화면을 0.2초 안에 띄우라는 목표와 앱이 꺼지지 않게 맡기는 법을 묻는다. → [[directions-of-ambition]](신규)
- 본인의 고민도 나온다. 자기가 좋아할 영상 편집을 어떻게 설명할지 막막했다고 한다(내레이션). 답은 같은 결과물을 서로 점수를 가리고 채점해 보라는 것이었다. → [[taste-encoded-evals]]
