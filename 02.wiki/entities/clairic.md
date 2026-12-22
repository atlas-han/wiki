---
title: "Clairic (Cloudflare 값 추출 모델)"
type: entity
category: model
tags: [cloudflare, system-1-model, extraction-model, typed-output, json, confidence-score, workers-ai]
aliases: [Clairic, 클리어릭]
links: []
sources: [tech-bridge-michelle-chen-cloudflare-neolab-system-1]
created: 2026-12-22
updated: 2026-12-22
---

# Clairic

[[cloudflare|Cloudflare]]가 [[clef|Clef]] 3주 뒤에 내놓았다는 두 번째 [[system-1-model|System 1 모델]]. 보기를 미리 늘어놓을 수 없는 답 — 숫자 · 날짜 · ID — 을 제멋대로인 글에서 뽑아 **타입이 정해진 JSON** 으로, 답마다 확신도 점수를 붙여 돌려준다. 위키에는 [[michelle-chen|Michelle Chen]]의 발표 해설 [[tech-bridge-michelle-chen-cloudflare-neolab-system-1]]로 들어왔다.

> ⚠️ **해설 전달이다.** 인용은 전부 한국어 내레이션(ko-orig)이고 ASR은 *클리어릭 · 클리어링 · 클러릭* 으로 갈려 적는다(설명란 표기 *Clairic* 으로 판독). 위키는 원본 발표와 문서를 열지 않았다.

## 소스에 있는 것 (2026-12-22 · [[tech-bridge-michelle-chen-cloudflare-neolab-system-1]])

- 왜: *"송장 총액은 얼마인지, 이게 어느 PR 얘기인지, 언제 배송되는지. 답이 보기 중 하나가 아니라 숫자, 날짜, 아이디인 질문들입니다."*(05:16~05:22)
- *"그래서 3주 뒤 두 번째 모델 클리어릭이 나옵니다."*(05:27~05:28) *"3주 동안 내놓은 모델이 모두 네 개였다고 하죠."*(05:30~05:31) ⚠️ 나머지 모델은 캡션에 없다.
- **무엇을 받나**: *"클리어릭은 보기를 미리 늘어놓을 수 없는 답을 받습니다."*(05:32~05:34) *"송장 번호를 뽑아내고 금액을 계산하고 비슷한 뇌물로 집값을 어림하고 내일 값을 예측합니다."*(05:35~05:40)[=매물로 보인다] *"답마다 확신도 점수가 붙고요."*(05:41)
- **출력**: *"세상의 입력은 깔끔한 제이슨으로 오지 않습니다."*(05:44~05:45)[=JSON] *"클리어릭은 그런 글에서 값을 뽑아 타입이 정해진 제이슨으로 돌려줍니다. 에이전트가 바로 쓸 수 있는 모양으로요."*(05:50~05:55)
- 예: *"그리고 송장 번호, 만기일 총액을 달라고 하면 타입에 맞는 값이나 빈 값이 확신도 함께 돌아옵니다."*(06:04~06:07)
- **데모에서의 자리**: *"클리어링이 질문에서 PR 번호 같은 인자를 뽑고 평범한 코드가 그 도구들을 부릅니다."*(07:05~07:09) *"로그도 클리어링이 읽고 필요한 필드 여섯 개만 넘깁니다."*(07:10~07:12)
- 쓰임새: *"웹페이지에서 가격과 날짜를 뽑고 고객 메일 한 통에서 주문 번호와 파손 내용, 결제 금액을 뽑아냅니다."*(08:29~08:36)

## 위키의 읽기

- [[system-1-model]]의 인터페이스(choice · score · Boolean)에 **추출(typed extraction)** 을 더하는 갈래다. *빈 값이 확신도와 함께* 돌아온다는 대목은 모르면 비워 두는 설계로 읽힌다(추정 — 동작 방식은 캡션에 없다).

## References

- [[tech-bridge-michelle-chen-cloudflare-neolab-system-1]]
- [[clef]] · [[system-1-model]] · [[cloudflare]] · [[michelle-chen]]
