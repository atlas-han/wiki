---
title: "Clef (Cloudflare 결정 모델)"
type: entity
category: model
tags: [cloudflare, system-1-model, decision-model, classifier, open-weights, apache-license, workers-ai]
aliases: [Clef, 클랩, Clef Flash]
links:
  - https://blog.cloudflare.com/clef-decision-models/
sources: [tech-bridge-michelle-chen-cloudflare-neolab-system-1]
created: 2026-12-22
updated: 2026-12-22
---

# Clef

[[cloudflare|Cloudflare]]가 직접 학습해 2026-10-01에 내놓았다는 **결정용 [[system-1-model|System 1 모델]]**. 상황과 질문을 API 한 번에 넣으면 미리 정한 답마다 확률(*급할 확률 · 팀별 확률*)을 돌려준다. 가중치는 Apache 라이선스로 공개했다고 한다. 위키에는 [[michelle-chen|Michelle Chen]]의 발표 해설 [[tech-bridge-michelle-chen-cloudflare-neolab-system-1]]로 들어왔다. 짝을 이루는 값 추출 모델은 [[clairic|Clairic]].

> ⚠️ **해설 전달이다.** 인용은 전부 한국어 내레이션(ko-orig)이고 ASR은 *클랩* 으로 적는다(설명란 · 블로그 링크 *clef-decision-models* 로 판독). 위키는 Cloudflare 블로그 *Introducing Clef* 와 원본 발표를 열지 않았다. 수치는 Cloudflare 자신의 측정을 내레이션이 옮긴 것이다.

## 소스에 있는 것 (2026-12-22 · [[tech-bridge-michelle-chen-cloudflare-neolab-system-1]])

- 동기: [[typesafe-ai|TypeSafe]]의 [[jev|Jev]]가 범주를 열었으나 — *"문제는 재비 공개되지 않은 모델이라는 점이었습니다. 클라우드 플레어가 자기 네트워크에 올려 돌릴 수 없었죠."*(03:59~04:03)[=Jev 로 판독]
- **일정**: *"9월 15일에 잽이 나오고 4일 뒤에 첫 실험, 그리고 정말 할지 일주일 후 고민합니다."*(04:07~04:12) *"9월 26일과 27일 출발 이틀 학습, 그리고 10월 1일에 출시. 잽이 나오고 2주 남짓 만입니다."*(04:42~04:46)[=주말 이틀 — 설명란 *주말 48시간 학습*]
- **쓰는 법**: *"그렇게 나온 모델이 클랩입니다. 쓰는 법은 API 한 번 호출해요. 상황을 적고 질문을 붙입니다."*(04:48~04:52) *"그러면 급할 확률과 팀별 확률이 돌아옵니다. 가중치도 아파치 라이선스로 공개했습니다."*(04:57~05:00)
- **비교**: *"같은 결정을 LLaMA와 맞붙이면 이렇습니다. 클랩은 0.25초, GLM 5.3은 6초가 넘습니다."*(05:02~05:05) *"20배 빠르고 입력 토큰 100만 개당 값은 83% 쌉니다. 출력 토큰에는 아예 돈을 받지 않고요."*(05:08~05:12) ⚠️ *LLaMA* 는 판독 미정(*LLM* 으로 읽힐 만하다).
- **데모의 도구 고르기**: *"먼저 클레버 플래시가 도구 40개 중 필요한 열 개만 고릅니다."*(07:02~07:04) ⚠️ *클레버 플래시* 를 Clef Flash로 읽은 것은 추정이다(더빙 *Clever-Flash*).
- **쓰임새**: *"위험한 도구 호출을 실행 전에 막고 수상한 가입 메일에 점수를 매기고 코드 변경을 분류해 자동 승인합니다."*(08:23~08:27)

## 위키의 읽기

- [[system-1-model]]이 *Jev 외의 사례는 없다* 고 적어 온 범주의 **두 번째 모델** 이고, **가중치가 공개된 첫 사례** 다(소스의 말 기준). Jev가 [[cloudflare|Cloudflare]] 네트워크에 올릴 수 없었던 것이 바로 만든 까닭이라는 점에서, 공개 가중치는 이 모델의 존재 이유와 붙어 있다.
- 쓰임새의 *위험한 도구 호출을 실행 전에 막고* 는 [[system-1-model]]의 *안전 게이트* 자리와 같다.

## References

- [[tech-bridge-michelle-chen-cloudflare-neolab-system-1]] · *Introducing Clef* (blog.cloudflare.com/clef-decision-models, 미열람)
- [[clairic]] · [[system-1-model]] · [[jev]] · [[cloudflare]] · [[michelle-chen]]
