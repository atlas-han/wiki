---
title: "Tech Bridge — OpenAI가 사용량 한도를 계속 리셋해 주는 이유 (한국어 해설, Tibo의 리셋)"
type: source
tags: [openai, codex, chatgpt, usage-limits, usage-reset, tibo-sottiaux, pricing, background-usage, incident, korean-narration, video]
source-url: https://www.youtube.com/watch?v=2_Lasw90ZsM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Tibo Sottiaux의 X 글 네 편(공개 미리보기 대조) · OpenAI 도움말 두 편(원문 대조)
date-published: 2026-12-31
ingested: 2027-01-01
created: 2027-01-01
updated: 2027-01-01
---

# Tech Bridge — OpenAI가 사용량 한도를 계속 리셋해 주는 이유

[[tech-bridge|Tech Bridge]]의 **11:50 한국어 해설, 공식 챕터 5.** [[openai|OpenAI]]의 [[tibo-sottiaux|Tibo]]가 [[codex|Codex]]와 ChatGPT의 사용량 한도를 거듭 채워 준 까닭을 묻는다. 답은 하나가 아니다. **연휴에는 선물, 10월에는 약속, 6월에는 보상** 이었다.

> **트랙과 인용.** 시각만 붙은 인용은 이 해설의 ko-orig다. `도움말` 은 OpenAI 지원 문서, `X 글` 은 Tibo의 글이다(2027-01-01 열람).
>
> ⚠️ X 글은 공개 미리보기로 읽었고 네 편 가운데 둘(6월 29일 · 10월 7일)은 뒤가 잘려 있다. 6월 사건의 자세한 원인은 해설의 전달이다.

## 1. 선물: 연휴의 리셋 (00:26~05:04)

- 하루에 두 번 채워 줄 거라면 한 번은 아껴 쓰게 해 달라는 답글이 달렸다. 방금 채운 사람에게는 리셋이 거의 쓸모없기 때문이다.
- Tibo의 답: *"How about I reset every single day for a few days."*(X 글)
- 리셋은 두 가지다. → [[usage-limit-reset]](신규)
  - **자동 리셋**: OpenAI가 정한 때에 바로 적용된다.
  - **보관하는 리셋권**: 받을 때는 그대로이고 내가 쓸 때 채워진다.
- *전체 리셋* 이라는 이름과 달리 행사마다 대상이 다르다. 도움말: *"“Global” does not mean every account or every usage limit."*(도움말)
- 12월부터 Plus · Pro · Business에서는 ChatGPT와 Codex가 한도를 함께 쓴다. 그래서 Codex 공지를 ChatGPT 사용자도 기다린다. Instant의 글 대화는 이 한도에서 빠지지 않는다.

## 2. 약속: 28일의 내기 (05:04~07:02)

- 10월의 약속: *"each day we’ll either ship one thing that is a clear improvement and relevant for most codex/work users or ship a full reset."*(X 글)
- 둘째 날 네 가지를 내놓았는데도 투표는 리셋을 골랐다: *"the vote is clear and the community demands a reset."*(X 글)
- 해설이 세는 리셋은 여섯째, 여덟째, 열째, 17일째, 18일째와 그 뒤의 이틀이다.
- 까닭에 대한 해설의 풀이: *"같은 기능도 누구에겐 꼭 필요하고 누구에겐 쓸 일이 없습니다."*(05:31~05:33)

## 3. 보상: 너무 빨리 줄어든 한도 (07:02~10:36)

6월 말, 평소처럼 썼는데 한도가 빨리 닳는다는 신고를 조사했다. *"There wasn't one central issue"*(X 글) 두 종류가 섞여 있었다.

| 실제로 더 쓴 것 | 표시만 틀린 것 |
|---|---|
| 다음 할 일 제안을 두 번씩 만듦 | 한도에 걸려 거절된 요청도 그래프에 찍힘(사용량은 빼지 않음) |
| 제안이 실패하면 너무 자주 다시 시도 | 자동 검토가 쓴 양이 GPT 5.4라는 이름 아래 나옴 |
| 자동 코드 검사가 잦아짐 | |
| 하위 에이전트에 일을 더 많이 맡김 | |

- ⭐ *"그동안 사용자는 새로 부탁한 게 없었습니다."*(07:55~07:57) → [[hidden-harness-calls]]
- 고친 것: 중복 제안, 재시도 횟수, 그래프의 거절된 요청, 자동 검토의 별도 표시. 예전 기록의 이름은 그대로 뒀다.
- 고쳐도 이미 쓴 양은 돌아오지 않으므로 전체 리셋에 더해 리셋권을 하나씩 줬다.
- 리셋권 자체가 고장 난 때도 있었다. 그때는 그 시간에 쓴 사람에게만 하나씩 더 줬다.

## 4. 왜 한도를 늘리지 않나 (10:36~11:50)

- *"다음 주에 주어지는 양은 원래대로 100입니다."*(10:55~10:58) 리셋은 이번 주만 바꾼다.
- 도움말도 같다: *"They do not permanently increase your plan’s limits or add usage credits."*(도움말)
- 남는 서버를 푼 것이라는 추측에 해설은 반대 근거를 든다. Tibo는 예상보다 일이 많이 몰렸다고 했다.
- 12월 30일, 당분간 이번이 마지막이라고 알렸다(해설 전달).

## 원문과 대조

| 해설 | 원문 |
|---|---|
| 남은 양이 80%보다 적어야 리셋권을 쓴다. 사라지기 이틀 전부터는 조금만 썼어도 된다 | 일치한다(*less than 80% remaining*, *last 48 hours*) |
| 컴퓨터에서 사용량 설정을 연다 | 모바일 앱에서는 할 수 없다. CLI의 `/usage` 로도 된다 |
| 없음 | ⭐ 리셋은 **다음에 차는 날도 옮긴다.** 금요일에 찰 한도를 화요일에 리셋하면 다음은 그다음 화요일이다 |
| 없음 | 남은 양이 10% 이하면 Codex가 대신 리셋권을 쓰게 허락할 수 있다 |
| 문제가 생긴 시간에 리셋권을 쓴 사람에게 하나 더 줬다 | 고객 지원은 무료 리셋을 다시 주지 않는다. *"We do not provide credits, refunds, or other compensation for these free benefits."*(도움말) 보상은 규칙이 아니라 그때의 결정이었다(위키의 읽기) |
| 10월에는 투표 결과에 따라 약속을 지켰다 | 처음 글의 약속에는 투표가 없다. 기능 하나를 내면 리셋은 없어도 됐다 |

## 위키의 읽기

- 세 까닭은 성격이 다르다. 선물은 없어도 되고, 약속은 지켜야 하고, 보상은 빚이다. 같은 버튼으로 처리하니 사용자에게는 구별되지 않고, 다음 리셋을 기대하게 된다.
- 6월 사건에서 사용자가 스스로 원인을 찾기는 어려웠다. 실제로 더 쓴 것과 표시가 틀린 것이 겹쳤고, 표시는 고른 적 없는 모델의 이름을 가리켰다.

## ⚠️ 유보

- 리셋의 비용, 대상 계정 수, 투표 참여자 수는 어디에도 없다.
- 일이 예상보다 몰렸다는 말과 12월 30일 공지, 오후 4시의 글은 설명란에 링크가 없어 대조하지 못했다.
- 설명란의 The Pragmatic Engineer 인터뷰(자막 대조)에서 리셋은 진행자의 소개말에만 나온다. 까닭은 그 대담에 없다.

## 등장 인물 · 조직 · 개념

- 인물 · 조직 · 제품: [[tibo-sottiaux]](신규) · [[openai]] · [[codex]]
- 개념: [[usage-limit-reset]](신규) · [[hidden-harness-calls]]

## References

- 영상: https://www.youtube.com/watch?v=2_Lasw90ZsM (raw: `01.raw/articles/2026-12-31_OpenAI가 사용량 한도를 계속 리셋해 주는 이유.md`)
- 도움말(2027-01-01 열람): https://help.openai.com/en/articles/20001498-how-resets-work-in-codex · https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits
- X 글(미리보기): https://x.com/thsottiaux/status/2071740419030053227 · https://x.com/thsottiaux/status/2106845241357824205 · https://x.com/thsottiaux/status/2107676072871600470 · https://x.com/thsottiaux/status/2136713824992731588
- 인터뷰: The Pragmatic Engineer, *Building Codex with Tibo Sottiaux*, 2026-09-09 — https://www.youtube.com/watch?v=sLSTM9znQNs
