---
title: Afterlight
type: entity
category: product
tags: [openai, browser-game, gpt-6-3-astra, codex, global-illumination, demo]
aliases: [애프터라이트, Piscine des Ormes]
links:
  - "https://afterlight-piscine-des-ormes.openai.chatgpt.site/"
  - "https://developers.openai.com/ko-KR/blog/building-afterlight-with-astra"
sources: [tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]
created: 2026-12-24
updated: 2026-12-24
---

# Afterlight

**[[openai|OpenAI]]가 공개한 1인칭 브라우저 게임.** 물이 거의 빠진 버려진 수영장을 걸어 다닌다. [[codex|Codex]]에서 [[openai-astra|GPT-6.3 Astra]]로 만들었고, 한국어 해설 [[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]]로 위키에 들어왔다.

> ⚠️ 해설 전달이다. 인용은 한국어 내레이션(ko-orig)이고, 위키는 게임과 OpenAI 블로그를 열지 않았다. 별칭 *Piscine des Ormes* 는 게임 주소에서 옮겼다.

## 만들어진 순서

1. 첫 요청은 수영장이 아니라 버려진 건물과 빛이었다. *"첫 요청을 보내고 28분 뒤 아스트라가 링크를 보냈습니다."*(01:17~01:21)
2. 돌아다니다 물 뺀 수영장으로 바꿨다. persistent mode라 작업 도중에 말을 걸었다.
3. 첫 수영장 뒤로 물놀이 수영장과 대리석 수영장이 이어졌다.

## 빛과 재질을 나눈 방법

| 무엇 | 방법 |
|---|---|
| 고정된 햇빛 | 최대 다섯 번 튕김, 점마다 경로 768개를 평균 내 라이트맵으로 저장(베이킹) |
| 손전등 | 한 번 튕기는 양만 어림해 움직일 때마다 계산 |
| 타일 | 그림에는 색 · 실금 · 물때만, 틈 · 광택 · 반사는 코드 |
| 물웅덩이 | 수면 아래 대칭 자리의 가상 카메라로 방을 다시 그림 |
| 떠다니는 튜브 | 방의 빛은 미리, 움직이는 그림자만 따로 |

G 키로 반사광을, F 키로 손전등을 켜고 끈다.

## 왜 위키에 두나

결함을 고친 과정이 [[viewpoint-bug-report]](신규)의 사례다. 깜빡임을 잡은 비교 검사가 남아 *"나중에 방을 더 만들었을 때도 비슷한 깜빡임을 찾아냈습니다."*(08:30~08:32)

## ⚠️ 유보

- 모델 회사의 시연작이다. 전체 작업 시간 · 비용 · 사람이 고친 양은 캡션에 없다.
- 쓰인 라이브러리는 내레이션에 나오지 않는다. 영상 tags에 *Three.js* 가 있을 뿐이다.

## References

- [[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]] · [[openai-astra]] · [[codex]] · [[viewpoint-bug-report]]
