---
title: Sol (OpenAI)
type: entity
category: model
tags: [openai, model-family, pricing, everyday-model, gpt-6-2]
aliases: [Sol, GPT-6.2 Sol, GPT 6.2 Sol, GPT-5.6 Sol, 솔, Soul]
links: []
sources: [tech-bridge-gpt-6-2-astra-launch-day-reactions, tech-bridge-theo-dont-use-gpt-6-2-for-code-review]
created: 2026-11-19
updated: 2026-12-22
---

# Sol (OpenAI)

[[openai|OpenAI]]의 **일상 업무용 모델 등급.** [[openai-astra|Astra]](더 비싸고 큰 등급)와 짝을 이룬다. 2026-11-17 **GPT-6.2 Sol** 이 GPT-6.2 Astra와 함께 나왔다고 [[tech-bridge-gpt-6-2-astra-launch-day-reactions]](한국어 해설, ⚠️ 발표 글 미열람)가 전한다. 슬러그의 `openai-` 는 [[openai-astra]] · [[openai-terra]]와 맞춘 것이다.

> ⚠️ 이 이름은 앞서 위키에 **조각으로만** 있었다 — [[sam-altman|Altman]]의 *Soul*(09-06, 등급명 · ASR), *GPT-5.6 Soul*(09-10), 리뷰어의 *distilled Astra or Soul*(10-30), *GPT-5.6 Sol* · *GPT-6.x Sol*(11-15, 판독 추정 · 태그 `GPT-6.1 Sol`). 설명란 · tags가 **Sol** 로 적은 것은 11-15와 이 소스다. *Soul* 표기들이 같은 등급을 가리킨다는 것은 위키의 추정이다.

## 소스에서 확인되는 것 (해설 전달)

- **자리** — 11월 17일 OpenAI가 낸 모델 둘 가운데 *일상 업무용*. Astra는 *가장 어려운 프로젝트를 맡는* 쪽.
- **가격** — *"솔은 2달러와 10달러로 이전 가격 그대로입니다."*(00:54~00:56) 입력 / 출력 100만 토큰당. *이전 가격 그대로* 이므로 6.2 이전에도 Sol이 같은 값에 있었다.
- **사내 기본 모델** — *"오픈 AI는 직원 다수가 솔을 기본 모델로 쓴다고 적었습니다."*(07:46~07:48)
- **Astra와의 차이** — 코딩 벤치마크 Frontier Code에서 Astra와 0.5점 차이(07:50~07:52). ⚠️ 비용 비는 ASR *1점* 으로 판독 불가(영어 더빙 ASR은 *1/10th*, 토큰 가격으로는 $2 대 $8).
- **3D** — 사람이 결과물만 보고 고르는 3D 평가에서 Astra 1등, [[fable-5-2|Fable 5.2]] 다음에 Sol이 바짝 붙어 있다(06:03~06:10).
- **Hacker News의 질문** — *"아스트라가 솔보다 눈에 튀게 나은 작업을 아직 못 찾았다. 차이를 느끼는 분 있느냐고요?"*(07:58~08:01)[=띄게]
- [[theo|Theo]]의 예측에도 나온다 — 출시 며칠 뒤 *Sol이 사실 Astra보다 낫지 않냐* 는 글이 돌 것이라고.
- 발표 글의 약점(*작업을 막은 장애물을 사용자에게 말하지 않는 경우가 더 많았다*)은 *새 모델들* — Sol도 포함해 적은 것으로 읽힌다.

## 위키에서의 좌표

- [[cost-vs-score-frontier]]의 읽기로는 비싼 등급과 점수가 거의 같고 값이 낮은 모델이 꼭짓점이다 — 해설이 직접 써 볼 사람에게 권하는 확인도 *"같은 일을 소게 시켰을 때 정말 차이가 나는지"*(08:46~08:48)[=Sol에게] 다.
- Anthropic 쪽의 *대부분의 일은 Opus 5.5에서 시작하고 Fable은 큰일에*([[fable-5-2]])와 같은 구도다 — 다만 그쪽은 벤더의 권고이고, 이쪽은 벤더가 *직원 다수가 쓴다* 고만 적었다.

## 미해결

- Sol의 벤치마크 절대값 · 컨텍스트 · 속도, 6.2 이전 판의 이름과 출시 시기.
- [[openai-terra|GPT 6.1 Terra]]($1 / $5, 화자 정정값)와의 관계 — 같은 계열의 더 작은 등급인지 말하지 않는다.
- *Soul* 로 적힌 앞선 발화들이 이 모델인지.

## References

- [[tech-bridge-gpt-6-2-astra-launch-day-reactions]]
- 관련: [[openai]] · [[openai-astra]] · [[openai-terra]] · [[cost-vs-score-frontier]] · [[demo-collaboration-gap]]

## 2026-12-22 — 리뷰어로서의 GPT-6.2 Sol: 1등 점수와 *그럴듯한 지적* ([[tech-bridge-theo-dont-use-gpt-6-2-for-code-review]])

[[theo|Theo]]의 영상 해설. 한국어 해설(내레이션 + Theo의 영어 원음 발췌 일곱 곳, 무캡션 구간 없음. 원본 영상 `z2m8RI1upl4` 미열람). 원음은 *Soul* 로 적힌다(설명란 · 내레이션은 Sol).

- 점수: *"GPT 6.2 아스트라와 솔이 나란히 1, 2등, 바로 아래 페이벌 5.21은 [음악] 20점 넘게 벌어집니다."*(01:48~01:55) 값: *"같은 벤치를 쏘렐은 26달러, 오퍼스는 50달러, 페이블은 187달러가 들었어요."*(01:57~02:02)[=Sol · Opus · Fable]
- 과잉(원음): *"62 Soul and Max made 171 citations compared to Fable 52's 78."*(02:39~02:42)
- 비율: *"쏘렐은 맞는 지적 20개에 그럴듯한 지적이 10개 따라붙습니다. 페이블은 24개 중에 단 하나였고요."*(03:10~03:16)
- 비용: *"그중 400달러 남짓이 코드를 고친 내역 몫이고 나머지는 거의 다 소레 리뷰에서 나왔습니다."*(04:36~04:41)[=Sol의 리뷰]
- 되돌림: *"태와 함께 일하는 줄리어스도 6.2 모델을 완전히 내려놓고 리뷰는 이전 버전인 [음악] 6.1 솔로 돌아갔다고 합니다."*(06:01~06:07)

→ [[plausible-review-findings]](신규) ⚠️ Theo 한 사람의 경험과 자기 eval 보드다. 위 11-19 절(입력 $2 / 출력 $10)과 다른 축 — 같은 값싼 모델이 리뷰 루프에서는 가장 비싼 선택이 됐다.
