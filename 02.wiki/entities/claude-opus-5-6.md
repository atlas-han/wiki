---
title: Claude Opus 5.6
type: entity
category: model
tags: [anthropic, claude, opus, vision, computer-use, coding]
aliases: [Opus 5.6, 오퍼스 5.6, 오푸스 5.6]
links:
  - https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
sources: [tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6]
created: 2026-12-26
updated: 2026-12-26
---

# Claude Opus 5.6

[[anthropic|Anthropic]]의 Claude Opus 계열 모델로 [[claude-opus-5-5|Opus 5.5]]의 다음 판이다. 위키에는 [[addy-osmani|Addy Osmani]]의 사용법 글을 옮긴 한국어 해설 [[tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6]]로 들어왔다.

> ⚠️ **벤더 자료뿐이다.** 해설과 원문(claude.dev, 2026-12-21, 2026-12-26 열람)만 봤고 출시 글과 시스템 카드는 열지 않았다. 출시일 · 가격 · 컨텍스트 길이는 적지 않는다. 원문은 *"We just launched Opus 5.6!"* 이라고만 한다.

## Opus 5.5와의 비교 (원문으로 확인한 값)

| 과제 | Opus 5.6 | Opus 5.5 |
|---|---|---|
| 체스 엔진 맞대결 100판 | 98승 2무 | 0승 |
| 가상 항구, 약 네 시간 뒤 내린 컨테이너(360개 중) | 360 | 89 |
| 사진 한 장으로 배운 물건 인식 | 50% | 28% |
| Python-Markdown의 가장 큰 병목 찾기 | 5/5 | 2/5 |
| 구멍을 키운 회로 기판, 검사 70가지 전부 통과 | 3/5 → 한 번 더 고쳐 4/5 | 0/5 |
| 144조각 퍼즐을 마우스로 완성 | 5/5 | 0/5 |
| 300조각 퍼즐에서 맞춘 조각 | 300 | 28 |

⚠️ 과제마다 effort가 다르고(medium · high · max) 반복이 적다. 회로 기판은 원래 검사로는 2/5였다.

## 성격

- 시키지 않은 접근을 찾는다: *"그 시합 기록으로 작은 신경망을 훈련시켰습니다."*(00:56~00:58)
- **더 많이 확인해서 더 오래 걸린다**: *"5.6은 스스로 확인을 더 많이 해서 5.5보다 오래 걸리는 일이 많아요."*(06:23~06:27) → [[layered-verification-every-loop]]
- 화면 작업에서는 오래 계획한 뒤 움직인다. 퍼즐에서 거의 6분 동안 한 조각도 맞추지 않았다.
- 다른 에이전트의 반대에 근거 없이 멈출 때가 있다(원문).

## 어디에 쓰나

- *"도면이나 화면, 마우스 쓰는 일, 그리고 점수를 매길 수 있는 문제는 5.6부터 써보세요."*(07:32~07:37)
- 많은 에이전트를 지휘하거나 며칠씩 혼자 도는 일은 여전히 [[fable-5-2|Fable 5.2]]다. 로봇 축구 맞대결에서는 5.6이 Fable 5.2를 144경기 중 112번 이겼다.
- effort는 기본값인 medium에서 시작한다. 단계가 모델 사이에 대응하지 않아 5.5에서 쓰던 값은 다시 시험한다(원문). → [[reasoning-effort-levels]]

## References

- [[tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6]] · [[claude-opus-5-5]] · [[fable-5-2]] · [[addy-osmani]] · [[verifiable-goals]]
