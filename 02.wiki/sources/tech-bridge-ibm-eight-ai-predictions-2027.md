---
title: "Tech Bridge — IBM이 직접 공개한 2027년 AI 변화 8가지 (한국어 해설, Martin Keen · Aaron Baughman)"
type: source
tags: [ibm, martin-keen, aaron-baughman, predictions, ai-native, agent-native-interface, mcp, system-1-system-2, continual-learning, catastrophic-forgetting, long-running-agents, reliability, ai-scientist, agent-identity, ai-pairing, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=NTIkfN7UErM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 IBM 영상 `2esNdX4-djY` (Martin Keen, Aaron Baughman, 위키 미열람)
date-published: 2026-12-25
ingested: 2026-12-26
created: 2026-12-26
updated: 2026-12-26
---

# Tech Bridge — IBM이 직접 공개한 2027년 AI 변화 8가지

[[tech-bridge|Tech Bridge]]의 **9:42 한국어 해설, 공식 챕터 10.** [[ibm|IBM]]의 [[martin-keen|Martin Keen]]과 [[aaron-baughman|Aaron Baughman]](신규)이 뽑은 2027년 예측 여덟 가지를 비유로 푼다. 가운데 있는 것은 곱셈 하나다. 단계마다 99% 성공해도 100단계를 끝까지 성공할 확률은 약 37%다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 IBM 영상의 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. 무캡션 구간은 없고 발췌는 약 2분 20초(24%)다.
>
> ⚠️ **예측이고 2차 전달이다.** 위키는 원본 영상을 열지 않았다. 화자 표시가 없어 내레이션의 소개로 정했다. 초인종 · 식당 · 수첩 · 징검다리 비유가 원본의 것인지 해설의 것인지 가르지 못한다.

| # | 예측 | 말한 사람 |
|---|---|---|
| 1 | AI를 가운데 놓고 새로 짓는 소프트웨어 | Baughman |
| 2 | AI 전용 창구가 있는 웹 | Keen |
| 3 | 시스템 1과 시스템 2를 나눠 쓰는 AI | Baughman |
| 4 | 일하면서 배우는 AI | Keen |
| 5 | 오래 일하는 AI | Keen |
| 6 | 스스로 실험하는 AI 과학자 | Baughman |
| 7 | AI 신분증과 자격증 | Baughman |
| 8 | 코딩 밖으로 나온 AI 짝꿍 | Keen(내레이션이 예를 든 사람으로 부름) |

## 1. AI로 지은 소프트웨어 (00:31~01:34)

- Baughman: *"this year a lot of teams are just placing a chat widget around legacy software"*(00:40~00:45) *"this is really not going to cut it."*(00:50~00:51)
- AI 네이티브는 순서가 반대다. 모델을 가운데 놓고 생각 · 검색 · 실행을 맡은 에이전트들과 지휘자를 둘레에 두며, 사람은 흐름을 지켜본다(내레이션). → [[agent-swarm]]

## 2. AI가 손님인 웹 (01:34~03:05)

- Keen: *"more and more website traffic and app traffic today comes from a second type of user, which is not human."*(02:03~02:09)
- 전용 창구가 할 일 넷(내레이션): 할 수 있는 일을 AI가 읽게 설명 · 정해진 방식으로 연결 · 어떤 AI가 누구를 대신해 왔는지 확인 · 허락한 일만 하게 하기. *"MCP라는 공통 규격이 이 두 가지를 맡을 수 있습니다."*(02:43~02:46)(앞의 둘) → [[agent-native-interface]]
- 권한의 예: *"비행기 예약은 되지만 취소는 안 되는 식이죠."*(02:52~02:54)

## 3. 뇌를 닮은 AI (03:05~04:06)

- Baughman: *"today's massive models, they rely on brute force compute."*(03:10~03:13) 뇌는 같은 일을 20W로 한다는 비교다.
- *"쉬운 판단은 한 번에 점수를 매기는 가벼운 모델이 맞습니다."*(03:46~03:48) 어려운 문제는 여러 단계로 따지는 큰 모델이 맡고, 둘 사이는 스위치가 아니라 연속이다. → [[system-1-model]]

## 4. 일하며 배우는 AI (04:06~05:20)

- *"마틴도 맞을 가능성이 낮다고 인정한 예측입니다."*(04:04~04:07)
- 지금은 배운 것을 수첩에 적는다: *"수첩만 두꺼워질 뿐 머리는 그대로입니다."*(04:22~04:24) 기대하는 것은 과정을 기록하고, 채점하고, *"잘한 기록만 골라 모델을 조금 더 훈련합니다."*(04:37~04:40) → [[continual-learning]]
- 위험은 파국적 망각이다. 며칠마다 사용자 반응으로 다시 훈련하는 도구가 이미 있다고 한다(이름은 안 나옴).
- 전에 빗나간 예측도 짚는다: *"didn't you predict infinite memory a couple years ago?"*(05:13~05:16) *"it was a bit early on that one."*(05:17~05:18)

## 5. 오래 일하는 AI (05:20~06:53)

- Keen: *"if you have a hundred of them in a task, then that whole task is probably only going to succeed statistically around 37% of the time."*(05:55~06:03)
- *"한 단계 성공률을 99.9%로 올리면 100단계 성공률은 90%로 뜁니다."*(06:16~06:22) → [[chain-length-reliability]]
- 줄이는 길은 셋이다(내레이션). 모델의 실수가 줄고, 자기 실수를 고치는 훈련을 받고, 하네스가 중간 저장과 대화 정리를 돕는다.
- *"AI가 혼자 해내는 일의 길이가 몇 달마다 두 배씩 늘고 있다고 합니다."*(06:39~06:43) ⚠️ 출처는 나오지 않는다.
- *"what would you do with an agent that can run all by itself for a week?"*(06:47~06:51)

## 6. AI 과학자 (06:53~07:31)

- 문제를 정하고, 실험을 설계하고, 모의 실험을 돌려 가설을 고친다(내레이션). *"시험관이나 세포로 하는 진짜 실험에는 그 몇 개만 보냅니다."*(07:18~07:21)
- ⚠️ 구체적인 사례나 결과는 없다.

## 7. AI 신분증과 자격증 (07:31~08:14)

- 회사 한 곳의 AI 신분이 수만 개 규모로 늘고 있다(내레이션). *"지금은 직원 열쇠를 빌려 쓰는 것과 비슷합니다."*(07:47~07:49)
- 신분증은 주인 · 도구 · 허용된 일을 말한다. 실력은 따로다: *"실제 업무를 잘 해낸 기록으로 기술 자격증을 줍니다."*(08:04~08:07) → [[agent-identity-separation]] · [[agent-trust-curve]]

## 8. 코딩 밖의 AI 짝꿍 (08:14~09:05)

- *"in 2027, we will see that AI pairing relationship come to far more software based role."*(08:32~08:41)
- 예는 영상 편집이다. 한 번에 뽑아내는 생성이 아니라 *"내가 편집하던 프로젝트를 AI가 그대로 이어받습니다."*(08:47~08:51) 사람은 언제든 같은 파일로 돌아온다. → [[assistance-vs-automation]]

## 9. 맺음 (09:05~09:42)

- *"그래서 잘 맡기는 것만큼 중간에 확인할 자리를 정해두는 일이 중요합니다."*(09:26~09:31)

## 위키의 읽기

- 여덟 가운데 다섯(2 · 3 · 4 · 5 · 7)은 이 위키에 이미 페이지가 있는 주제다. 새 발견이라기보다 **흩어진 흐름을 한 해의 예측으로 묶은 목록** 으로 읽는 편이 맞다.
- 5번이 나머지를 끌고 간다. 오래 혼자 일할수록 누구의 AI인지(7), 어디로 들어오는지(2), 사람이 돌아올 자리가 어디인지(8)가 필요해진다. 해설의 맺음도 같은 방향이다.
- 37%와 90%는 산수로 맞다(0.99¹⁰⁰ ≈ 0.366, 0.999¹⁰⁰ ≈ 0.905, 위키 계산). 단계의 실패가 서로 독립이고 되돌릴 수 없다는 가정이 들어 있다.

## ⚠️ 유보

- 모두 예측이고 측정이 없다. 어느 예측이 맞았는지 볼 기준도 나오지 않는다.
- IBM은 에이전트 플랫폼과 거버넌스를 파는 회사다. 7번 같은 예측은 자사 사업과 겹친다(위키의 읽기).

## 등장 인물 · 조직 · 개념

- 인물: [[martin-keen]] · [[aaron-baughman]](신규)
- 조직: [[ibm]]
- 개념: [[chain-length-reliability]] · [[agent-native-interface]] · [[system-1-model]] · [[continual-learning]] · [[agent-identity-separation]] · [[agent-trust-curve]] · [[assistance-vs-automation]] · [[model-context-protocol]]

## References

- 영상: https://www.youtube.com/watch?v=NTIkfN7UErM (raw: `01.raw/articles/2026-12-25_IBM이 직접 공개한 2027년 AI 변화 8가지.md`)
- 설명란 링크(위키 미열람): 원본 영상 `2esNdX4-djY`
- 이어 읽기: [[tech-bridge-tejas-kumar-harness-before-bigger-model]] · [[tech-bridge-ibm-martin-keen-proving-ai-data-provenance]]
