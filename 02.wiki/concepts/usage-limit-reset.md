---
title: "사용량 한도 리셋 (Usage Limit Reset) — 이번 주만 채우고 다음 주는 그대로"
type: concept
category: pattern
tags: [usage-limits, pricing, subscription, codex, chatgpt, compensation, product-operations]
aliases: [usage limit reset, 한도 리셋, 리셋권, banked reset, global reset]
related: [hidden-harness-calls, bring-your-own-subscription, compute-constrained-growth, reserve-then-settle]
first-seen: tech-bridge-openai-tibo-why-usage-limits-keep-resetting
sources: [tech-bridge-openai-tibo-why-usage-limits-keep-resetting, tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]
created: 2027-01-01
updated: 2027-01-02
---

# 사용량 한도 리셋 (Usage Limit Reset)

**구독의 사용량 한도를 정해진 날보다 먼저 100%로 되돌리는 운영 수단. 한도 자체를 늘리지는 않는다.** [[openai|OpenAI]]가 [[codex|Codex]]와 ChatGPT에서 쓰는 방식을 다룬 [[tech-bridge-openai-tibo-why-usage-limits-keep-resetting]]에서 정리했다. ⚠️ 한 회사의 사례이고 규칙은 2027-01-01에 읽은 도움말 기준이다.

## 두 가지 리셋

| | 자동(global) | 보관(banked) |
|---|---|---|
| 언제 채워지나 | 회사가 정한 때 | 내가 쓸 때 |
| 누구에게 값진가 | 마침 한도가 바닥난 사람 | 나중에 몰아 쓸 사람 |
| 조건 | 행사마다 대상이 다름 | 남은 양 80% 미만. 만료 48시간 전부터는 100%만 아니면 됨 |
| 기록 | 내역에 남지 않음 | 받음 · 씀이 내역에 남음 |

둘째 줄은 해설의 예를 위키가 정리한 것이다. 둘은 더해지지 않는다: *"The two resets do not add together to give you 200% of your allowance."*(도움말)

## 같은 리셋, 다른 값

*"왼쪽은 [콧방귀] 한도가 거의 다 찼습니다. 오른쪽은 한도가 바닥났습니다."*(01:11~01:14) 버튼 하나로 둘 다 100%가 되지만 얻는 양은 다르다. 방금 일을 끝낸 사람은 거의 얻는 것이 없다. 보관하는 리셋권은 이 차이를 사용자가 고르게 해 준다.

## 차는 날도 옮긴다

리셋은 남은 양과 함께 **다음에 차는 날** 도 바꾼다. 도움말의 예에서 금요일에 끝날 주를 화요일에 리셋하면 다음은 그다음 화요일이다. 그래서 얻는 것은 한 주치가 통째로가 아니라 **앞당겨진 날수** 에 가깝다. 금요일에 찰 것을 목요일에 채우면 하루를 앞당긴 셈이다(위키의 계산).

## 세 가지 쓰임

1. **선물**: 연휴에 그냥 준다.
2. **내기**: 기능을 못 내면 준다. 사용자는 기능보다 리셋을 골랐다.
3. **보상**: 제품이 한도를 잘못 썼을 때 돌려준다. 고친 뒤에도 이미 쓴 양은 저절로 돌아오지 않는다.

보상으로 쓸 때의 약점은 정밀하지 않다는 것이다. 피해가 큰 사람과 없는 사람이 똑같이 100%가 된다. 리셋권이 고장 났을 때는 그 시간에 쓴 사람만 골라 돌려줬다.

## 한도를 늘리는 것과의 차이

*"이번 주 한도를 다시 채우는 것과 매주 한도를 늘리는 건 다음 주에 차이가 납니다."*(10:40~10:45) 회사는 되풀이할 의무 없이 줄 수 있다. 도움말도 *"with no guaranteed availability or schedule"*(도움말)라고 적는다. 사용자에게는 다음을 기대할 근거가 없는 혜택이다.

## 다른 개념과의 관계

- [[hidden-harness-calls]]: 6월의 보상은 사용자가 부르지 않은 호출에서 시작됐다.
- [[bring-your-own-subscription]]: 한 구독의 한도를 여러 제품이 나눠 쓸수록 리셋 한 번의 범위도 넓어진다(위키의 추론).

## References

- [[tech-bridge-openai-tibo-why-usage-limits-keep-resetting]] · [[tibo-sottiaux]]
- https://help.openai.com/en/articles/20001498-how-resets-work-in-codex

## 2027-01-02 — 사라질 한도가 만든 게임 ([[tech-bridge-himanshu-kattelu-why-everyone-makes-the-same-ai-game]])

한국어 해설(시각만 붙은 인용은 ko-orig, `글` 표시는 Himanshu Kattelu의 블로그 원문).

어제의 소스가 한도를 채워 주는 쪽을 다뤘다면 이번 글은 **채워진 한도가 어디로 갔는가** 를 본다.

- *"Subscription usage expires if you don’t use it, and a browser game is an easy thing to spend it on"*(글)
- 서핑 게임의 설명에는 크리스마스에 두 배로 받은 토큰을 다 태워야 했다고 적혀 있다.
- Anthropic도 12월 21일부터 1월 3일까지 일부 요금제의 사용량을 두 배로 늘렸다(글). 이 페이지의 *한 회사의 사례* 에 둘째 회사가 더해진다. 다만 리셋이 아니라 한시적 증량이다.

⚠️ 한도가 유행의 큰 까닭이라는 것은 Kattelu의 추정이다. 해설도 *"확인된 사실은 아니고 그의 생각입니다."*(05:12~05:14) 라고 선을 긋는다.
