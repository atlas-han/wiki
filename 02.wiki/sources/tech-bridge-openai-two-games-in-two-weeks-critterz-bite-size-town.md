---
title: "Tech Bridge — OpenAI가 공개한 2주 만에 게임 두 편 만든 방법 (한국어 해설, CRITTERZ · Bite Size Town)"
type: source
tags: [openai, gpt-ada, codex, critterz, bite-size-town, character-studio, epic-games, ai-game-development, prototyping, destruction, animation, reasoning-time, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=1N6N2eBncek
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 OpenAI 공식 글과 영상 *The future of game development* `Fe1KhJWR-UI` (위키 미열람)
date-published: 2026-12-24
ingested: 2026-12-25
created: 2026-12-25
updated: 2026-12-25
---

# Tech Bridge — OpenAI가 공개한 2주 만에 게임 두 편 만든 방법

[[tech-bridge|Tech Bridge]]의 **8:29 한국어 해설, 공식 챕터 8.** [[openai|OpenAI]]가 2주 동안 게임 두 편을 만든 과정이다. 하나는 스테이플러가 집까지 갉아먹는 [[bite-size-town|Bite Size Town]](신규), 다른 하나는 애니메이션 영화의 섬을 뛰어다니는 [[critterz|CRITTERZ]](신규) 게임이다. 모델은 일부 기업과 연구 기관에만 열린 [[gpt-ada|GPT-Ada]](신규)다. 따라 할 수 있는 것은 모델이 아니라 순서라는 것이 해설의 결론이다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 OpenAI 영상의 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. 무캡션 구간은 없고 발췌는 약 2분 15초(27%)다.
>
> ⚠️ **2차 전달이다.** 위키는 OpenAI 글과 영상을 열지 않았다. 화자는 두 곳만 이름이 나온다 — *조지 추루가*(Epic Games)와 *닉 클레벨로프*(영화 제작). 로마자 표기는 확인하지 못했다.

## 1. 고르기 전에 여러 개 (00:25~02:24)

- Bite Size Town은 스토리 · 캐릭터 · 장르 없이 시작했다. 재미를 확인하는 데 몇 주씩 걸리던 후보 둘을 *"이번에는 오후 한 나절 만에 둘 다 직접 플레이해 볼 수 있었습니다."*(00:57~01:01)
- 첫 주는 게임 잼처럼 보냈다. 조지 추루가: *"we can actually do a bunch in parallel and really see whether an idea is good or bad."*(01:21~01:26)
- 맛보기 버전은 설득에도 쓰였다(화자 미특정): *"it wasn't until we had that concept art or that early prototype where the rest of the room started saying, okay, I understand it."*(01:48~01:54)
- 수십 개를 만든 끝에 골랐다. → [[prototype-wide-then-one-deep]](신규)

## 2. 나무 오리 하나, 그다음 600개 (02:24~04:08)

- 뭐든 깨물 수 있으면 뭐든 부서져야 하고, 속도 보여야 한다. *"AI는 오리를 큰 조각 16개와 작은 파편 37개로 나눠 만들었습니다."*(02:48~02:53) 나뭇결이 조각 사이에서 이어지고, 조각마다 보이지 않는 단순한 충돌 상자를 씌웠다.
- 시간: 아티스트라면 일주일이 걸릴 수 있는 것이 네 시간. 해설의 단서: *"다만 이건 오픈 AI가 스스로 비교한 숫자예요. 다른 곳에서 확인해 준 결과는 아닙니다."*(03:25~03:29)
- *"오리로 방법을 찾은 다음에는 나머지 물건 약 600개로 넓혔습니다."*(03:29~03:33)
- 재미는 고르지 않았다. 경첩 하나로 움직이는 시계가 유독 잘됐다: *"you find things that end up being fun and and artistically better."*(03:57~04:01)

## 3. 영화 속 섬 (04:08~05:48)

- 출발점은 반대다. 영화의 장소가 먼저 있었다: *"was designed by human artists first."*(04:25~04:27)
- 영화 장면을 모델에 넘긴다: *"it understands a lot of what's going on in that video, which we can then translate into the game world."*(04:31~04:36) 모델은 주인공 스카이의 걸음에서 박자와 몸짓을 익히고 영화에 없던 동작도 만들었다(내레이션).
- 게임보다 도구를 먼저 만들었다. 캐릭터의 표정과 털을 보는 Character Studio: *"we built this tool from scratch in Codex."*(05:05~05:07) 다른 하나는 입체 지도에 캐릭터 · 대사 · 경로를 놓는 도구다. *"이 지도를 넘기고 한 시간 뒤 팀은 지도에 그린 모험을 직접 플레이하고 있었다고 합니다."*(05:22~05:26)

## 4. 게임이 영화를 바꾸다 (05:48~06:31)

- 영화에서 빠졌던 동굴을 게임에서 다시 본 닉 클레벨로프: *"We have to put that back in the movie."*(06:15) *"it's kind of like feeding each other in this crazy way."*(06:19~06:21)

## 5. 시간을 더 주면 (06:31~07:12)

- 같은 캐릭터를 맡기고 생각하는 시간만 바꿨다: *"왼쪽은 3분 44초, 오른쪽은 12시간 걸린 결과예요."*(06:40~06:42) 오래 걸린 쪽은 우주선 안까지 꾸몄다.
- 그러나 *"한 시간짜리와 12시간짜리는 얼핏 보면 꽤 비슷하거든요."*(06:57~07:02) → [[reasoning-effort-levels]]
- 공개된 프롬프트에서 따라 할 것: *"참고 그림과 결과를 비교해서 가장 크게 어긋난 것부터 고치라고 시켰거든요."*(07:06~07:10) → [[agent-visual-qa]]

## 6. 사람이 한 일과 한계 (07:12~07:53)

- 섬의 모습은 사람이 먼저 그렸고, 오리가 부서지는 모양도 함께 다듬었으며, 수십 개에서 고른 것도 직접 해 본 사람이다(내레이션).
- *"게임도 아직은 연구용 맛보기입니다."*(07:41) 컴퓨터에 따라 CRITTERZ가 실행되지 않을 수도 있다.

## 7. 따라 할 순서 (07:53~08:29)

- *"고르기 전에 작게 여러 개 만들어 보고 하나를 끝까지 완성해 본 다음"*(07:59~08:03) 나머지로 넓힌다.
- *"만드는 시간이 줄어들수록 사람한테 남는 질문은 하나입니다. 이거 진짜 재미있나?"*(08:08~08:12)

## 위키의 읽기

- 넓힘이 두 번 나온다. 앞의 넓힘은 **아이디어** 를, 뒤의 넓힘은 **물건** 을 늘린다. 사이에 *하나를 끝까지* 가 있어서 600개가 같은 방법을 물려받았다.
- 두 편의 출발점이 다르다. Bite Size Town의 컨셉트 그림은 ChatGPT로, CRITTERZ의 섬은 사람 아티스트가 먼저 그렸다. *AI가 게임을 만들었다* 로 묶으면 이 차이가 사라진다.
- 같은 날 올라온 [[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]]도 *Is it fun?* 으로 끝난다. 조건은 다르지만 사람에게 남는 질문이 같다.

## ⚠️ 유보

- 모델 회사가 자기 모델로 만든 시연이다. 팀 인원 · 비용 · 버린 결과의 양은 캡션에 없고, *일주일 대 네 시간* 은 자체 비교다.
- 2주가 전문가의 도움을 포함한 시간이라는 점을 함께 읽어야 한다. *"이 팀은 에픽게임즈 전문가들한테 조명과 물리까지 물어가며 만들었어요."*(01:30~01:35)
- 12시간의 내역(순수 추론인지, 도구 실행을 포함한 작업 시간인지)은 캡션에서 가르지 못한다.

## 등장 인물 · 조직 · 개념

- 인물: 조지 추루가(Epic Games) · 닉 클레벨로프(영화 제작) — 로마자 표기 미확인, 페이지 없음
- 조직 · 제품 · 모델: [[openai]] · [[codex]] · [[gpt-ada]](신규) · [[critterz]](신규) · [[bite-size-town]](신규) · Epic Games
- 개념: [[prototype-wide-then-one-deep]](신규) · [[agent-visual-qa]] · [[reasoning-effort-levels]]

## References

- 영상: https://www.youtube.com/watch?v=1N6N2eBncek (raw: `01.raw/articles/2026-12-24_OpenAI가 공개한 2주 만에 게임 두 편 만든 방법.md`)
- 설명란 링크(위키 미열람): https://openai.com/ko-KR/index/next-generation-game-development/ · 원본 영상 *The future of game development* `Fe1KhJWR-UI`
- 이어 읽기: [[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]] · [[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]]
