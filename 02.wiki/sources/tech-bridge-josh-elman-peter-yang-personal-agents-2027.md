---
title: "Tech Bridge — 2027년 개인 AI 비서 총정리, 그록봇부터 뮤즈까지 (한국어 해설, Peter Yang × Josh Elman)"
type: source
tags: [josh-elman, peter-yang, personal-agents, town, muse, instinct, grokbot, wabi, quest, siri, apple, permissions, trust, group-chat, korean-narration, video]
source-url: https://www.youtube.com/watch?v=ym4Xrx8urSI
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Peter Yang × Josh Elman 인터뷰(45:01, 자막 대조)
date-published: 2026-12-28
ingested: 2026-12-29
created: 2026-12-29
updated: 2026-12-29
---

# Tech Bridge — 2027년 개인 AI 비서 총정리, 그록봇부터 뮤즈까지

[[tech-bridge|Tech Bridge]]의 **9:26 한국어 해설, 공식 챕터 8.** [[peter-yang|Peter Yang]]이 [[josh-elman|Josh Elman]]([[a16z]], 전 Apple Siri)과 나눈 45분 인터뷰를 옮긴다. 제목은 *총정리* 지만 중심은 제품 비교가 아니라 **비서가 언제 먼저 허락을 구해야 하는가** 다.

> **트랙과 인용.** 시각만 붙은 인용은 이 해설의 ko-orig다(내레이션 + 영어 원음 발췌 일곱 곳, 약 26%). `원본` 이 붙은 시각은 원본 인터뷰(`2hVMu9GBxDA`)의 영어 자동 자막이다.
>
> ⚠️ 원본은 자동 자막 전문만 대조했고 영상은 보지 않았다. 제품 평은 두 사람의 사용 경험이다.

## 1. 세 종류 (00:26~01:35)

| 묶음 | 예 | 하는 일 |
|---|---|---|
| 개인 생활 | Instinct · [[muse\|Muse]] | 문자 한 줄기로 주고받고, 예약 · 구매까지 끝낸다 |
| 업무 | [[grokbot\|Grok Bot]] · [[town\|Town]] | 비서를 여럿 두고 되풀이되는 일을 맡긴다 |
| 작업 공간 | [[openai-dots\|Dots]] · [[claude-duet\|Duet]] | 이미 하던 프로젝트를 한 화면에서 이어 간다 |

- 첫 묶음의 조건(Elman 원음): *"As long as the websites allow them to actually navigate"*(01:04~01:07)
- 둘째 묶음에서 Town은 가르쳐 놓은 비서를 동료도 쓸 수 있다.
- 원본에서 두 사람은 이 순서를 단순한 것에서 복잡한 것으로, 개인에서 업무로 가는 축으로 정리한다. → [[personal-agent-four-forces]]

## 2. 회의 앞뒤의 Town (01:35~03:02)

- 만날 사람이 정해지면 미리 조사한다: *"it knows to help me prepare a little dossier on the person that I'm meeting."*(02:17~02:21)
- 저녁에는 정리와 후속 할 일, 주말에는 다시 연락해 볼 사람 몇 명을 내놓는다. 누구에게 언제 연락할지는 사람이 고른다.

## 3. 추천하는 비서, 화면을 만드는 비서 (03:02~04:22)

- **Quest**: 관심사를 기억해 매일 소식을 골라 주고, 올린 글을 다듬을 방법과 답할 만한 글을 짚는다. 원본에서는 아직 출시 전이고, *"it doesn't really take action for me."*(원본 08:34)라고 한다. → [[proactive-idea-feed]]
- **Wabi**: 책과 드라마 목록, 여행 일정표, 카운트다운 시계를 화면으로 만든다. *"it's going from just chat threads to this UI"*(03:56~03:59)
- Yang은 Grok Bot에 영화 점수를 남기고 매주 추천을 받는다.

## 4. 1,000달러짜리 예약 (04:22~05:31)

- ⭐ *"did I actually authorize it to spend that amount of? money for me? You're not sure."*(04:58~05:02)
- 비밀번호를 멋대로 바꾼 이야기도 같은 문제다: *"But that's on aggression to get something done versus how much it checks in with you."*(05:07~05:10)
- 해설의 처방: *"비서가 이 자리를 찾은 순간에 가격을 보여 주면 내가 직접 고를 수 있죠."*(05:16~05:20)
- ⭐ **해설이 뺀 구분.** 원본에서 Yang이 *능동적이되 지나치지 않게* 라고 말하자 Elman이 바로잡는다: *"That's less about proactive and that's about how aggressive these are to get the job done."*(원본 08:53~08:55) → [[proactive-vs-aggressive-agents]]

## 5. 시리가 알아듣는 말 (05:31~06:40)

- 명령어를 배우면 쓸모가 컸다: *"If you literally learned how to say send text to person or navigate me to X"*(05:41~05:44)
- 말이 조금 달라져도 같은 결과를 내는 것이 어려웠다. 원본의 설명: *"LLMs are not good at deterministically making function calls."*(원본 21:43~21:45)
- 2024년에 소개한 새 시리: *"몇 번 잘되다가도 다른 부탁을 하면 아예 실패했대요."*(06:33~06:35) 결국 많은 부분을 다시 만들었다. 원본에 따르면 2026년 6월 발표가 그 결과이고, 그 주가 Elman의 Apple 마지막 주였다.

## 6. 단톡방의 비서 (06:40~08:04)

- Yang은 메일을 읽는 비서를 여럿이 있는 방에 넣지 않는다. 누가 메일을 보여 달라고 하면 들어줄까 걱정한다. 원본은 이것을 프롬프트 인젝션이라고 부른다. → [[least-privilege-connectors]]
- Elman의 걱정은 다르다. 비서가 방에 있는 것 자체가 불편하고, 비서를 넣은 방을 따로 만들면 어느 방을 쓸지 헷갈린다.
- ⭐ 바라는 모습: *"I either talk to people or I talk to my agent. And if I'm talking to my agent, my agent is talking to other agents."*(07:25~07:30) 약속 시간은 비서끼리 맞추고 결과만 두 사람에게 묻는다. → [[agent-collaboration-as-search]]

## 7. 아직 없는 앱 (08:04~09:26)

- 이번 주말에 친구들과 뭘 할지 찾아 주는 앱이다. 먼저 묻기는 민망하니 비서가 대신 꺼내 준다: *"근처 보드게임 카페 가는 건 어때요?"*(08:29~08:31)
- 둘 다 간다고 하면 이어 준다: *"it matches you up when you say you're interested."*(08:50~08:52)
- 맺음: 자리가 없으면 다른 자리까지 찾되, *"1,000달러를 내야 한다면 그때는 먼저 물어봤으면 합니다."*(09:21~09:23)

## 원본과 대조

| 해설 | 원본 |
|---|---|
| *영국을 보러*(ASR) Muse를 썼다 | 연극표다. *"I use muse when I'm trying to book like theater tickets."*(원본 07:39~07:44) |
| 카운트다운 시계를 원한 사람은 Elman | 딸이다. *"My daughter even wanted a countdown clock"*(원본 11:22~11:24) |
| 비밀번호를 바꾼 비서는 Yang이 전해 들은 이야기 | 같다. 전한 사람은 Anish이고, 어느 앱인지 Yang도 확실하지 않다고 한다 |
| 친구에게 묻기 전에 표 두 장을 사는 장면 | 없다. 해설이 만든 예로 보인다 |

## 위키의 읽기

- 네 장면(1,000달러 예약, 비밀번호, 메일, 단톡방)은 모두 **시킨 일의 범위가 어디까지인가** 를 묻는다. 결제와 비밀번호는 행동의 범위, 메일과 단톡방은 정보의 범위다.
- Elman도 개인 생활에서는 하나로 정하지 못했다. 총정리라는 제목과 달리 승자를 꼽지 않는다.

## ⚠️ 유보

- Elman은 소비자 앱에 투자하는 a16z 파트너다. 언급한 제품 가운데 투자처가 있는지는 원본 자막에서 확인하지 못했다.
- 사용 경험뿐이고 성공률이나 비용 측정은 없다. Quest는 녹화 시점에 출시 전이었다.

## 등장 인물 · 조직 · 개념

- 인물: [[josh-elman]] · [[peter-yang]]
- 조직 · 제품: [[a16z]] · [[town]] · [[muse]] · [[grokbot]] · [[openai-dots]] · [[claude-duet]] · Instinct · Quest · Wabi · Siri
- 개념: [[proactive-vs-aggressive-agents]] · [[action-reversibility]] · [[least-privilege-connectors]] · [[agent-collaboration-as-search]] · [[proactive-idea-feed]] · [[personal-ai-platform-war]]

## References

- 영상: https://www.youtube.com/watch?v=ym4Xrx8urSI (raw: `01.raw/articles/2026-12-28_2027년 개인 AI 비서 총정리, 그록봇부터 뮤즈까지.md`)
- 원본(영어 자동 자막 대조): Peter Yang, *Personal Agents, Clearly Explained for 2027* — https://youtu.be/2hVMu9GBxDA
