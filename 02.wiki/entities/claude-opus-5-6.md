---
title: Claude Opus 5.6
type: entity
category: model
tags: [anthropic, claude, opus, vision, computer-use, coding]
aliases: [Opus 5.6, 오퍼스 5.6, 오푸스 5.6]
links:
  - https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
sources: [tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6, tech-bridge-theo-anthropic-blocks-pretraining-research, tech-bridge-better-stack-three-claudes-f1-overtake-blender, tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]
created: 2026-12-26
updated: 2027-01-02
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

## 2026-12-30 — LLM 사전학습 연구가 막힌다 ([[tech-bridge-theo-anthropic-blocks-pretraining-research]])

한국어 해설(인용은 ko-orig, `원본` 표시는 Theo 영상의 영어 자동 자막, `글` 표시는 Anthropic의 2026-12-18 글 원문).

- LLM의 사전학습 데이터, 토크나이저, 모델 구조, 옵티마이저, 스케일링 작업을 부탁하면 이전 모델로 바뀐다. 앱에서는 자동이고, *"프로그램에 클로드를 넣어 쓰는 개발자는 이 기능을 직접 켜야 해요."*(00:50~00:54)
- 일반 코딩과 LLM이 아닌 머신러닝은 대상이 아니다. 강화학습과 커널 작업도 이번에는 대부분 막지 않는다(글).
- 오탐 사례: 역계산이 되는 프로그래밍 언어, GPT-2 재현. Theo는 컴파일러의 바이트코드 최적화에서 한 번 막혔다. ⚠️ 비율은 없다.
- 막히면 *"안내문부터 읽어 보세요. 이전 모델로 바꿔서 하던 일을 계속하면 됩니다."*(08:17~08:21)
- 글의 목표는 이 분야에서 [[claude-opus-5-5|Opus 5.5]]를 크게 넘지 않게 하는 것이다. → [[differential-capability-limitation]]

## 2026-12-31 — 제3자의 3D 재현 시험: 재고, 되받고, 비평에 졌다 ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

이 페이지가 벤더 자료뿐이던 데에 제3자의 시험 하나가 더해졌다. 결과 사이트는 출시일을 2026-12-21, 가격을 백만 토큰당 입력 $4 · 출력 $20으로 적는다.

- 지도에서 경주로를, 실제 영상에서 차마다의 경로를 구한 뒤 일을 아홉 갈래로 나눴다. 하위 에이전트는 모두 84개, 비용은 403달러다.
- 하위 에이전트의 반박을 받아들였다: *"You were right and my instruction was wrong."*(결과 사이트) 이번에는 근거(실제 관중석)가 있는 반대였다. 위의 *근거 없이 멈출 때* 와 짝이 된다.
- 비평가에 밀려 실제로 부서져 있던 날개를 멀쩡하게 고쳤다. → [[plausibility-critic-trap]](신규)
- 스스로의 평가는 낮다: *"tonight’s film will be a strong CG recreation, not one that passes as real."*(결과 사이트) 진행자는 그 평가가 가혹하다고 본다.

## 2027-01-02 — 이름 짓기에서 보인 치우침 ([[tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]])

한국어 해설(시각만 붙은 인용은 ko-orig, `글` 표시는 Himanshu Kattelu의 블로그 원문).

Tech Bridge의 자체 시험이다. 새 대화로 스무 번씩 물었을 때 던전 게임은 네 번 *엠버딥* 이었고, 좀비 게임은 스무 번 모두 *데드탭 라이징* 이었다(ASR 표기, 영어 이름은 미확인).

⚠️ 질문 문장과 설정은 공개되지 않았고 해설도 작은 시험이라고 밝힌다. 이 모델만의 성질도 아니다. GPT-6.3 Astra의 좀비 게임 이름도 모두 같은 낱말로 시작했다. → [[default-convergence]](신규)
