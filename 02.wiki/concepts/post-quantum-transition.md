---
title: "포스트 퀀텀 암호 전환 (Post-Quantum Transition) — AI가 수학을 잘하게 되자 자물쇠부터 바꾼다"
type: concept
category: pattern
tags: [cryptography, post-quantum-cryptography, ai-math, security, migration, defender-first, sam-altman, ben-horowitz]
aliases: [post-quantum cryptography, PQC, 포스트 퀀텀 암호, 양자내성암호]
related: [ai-formal-verification, ai-vulnerability-discovery, intelligence-cap-agreement, action-reversibility]
first-seen: tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap
sources: [tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap, tech-bridge-jeff-crume-cybersecurity-trends-2027]
created: 2026-12-22
updated: 2027-01-02
---

# 포스트 퀀텀 암호 전환 (Post-Quantum Transition)

지금 쓰는 암호를 **앞으로 나올 양자 컴퓨터로도 쉽게 못 열게 만든 새 암호(포스트 퀀텀 암호)** 로 서둘러 옮기자는 움직임. 위키에는 [[sam-altman|Sam Altman]]의 [[a16z]] 대담 해설 [[tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]]로 들어왔고, 이 소스에서 전환의 까닭은 양자 컴퓨터가 아니라 **AI가 수학을 잘하게 된 속도** 다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig(한국어 내레이션)다. 대담 원음은 캡션에 없고, **지금 당장 위험하냐에 대한 Altman의 답(02:40~03:08)은 무캡션** 이다. 위키는 설명란이 링크한 OpenAI 글 *Joint statement on transition to post-quantum cryptography*(2026-12-02)를 열지 않았다 — 서명사 · 일정 · 알고리즘은 확인하지 않았다.

## 소스에 있는 것

- 공동 성명: *"실제로 오픈 AI는 구글, 애플, 엔트로피 같은 회사들과 함께 암호를 서둘러 바꾸자는 성명을 냈습니다."*(00:13~00:21)[=Anthropic] *"미국 정부 지침대로 새 암호로 최대한 빨리 옮기자는 내용이죠."*(02:21~02:25)
- 정의(내레이션): *"이 새 암호를 포스트 퀀텀 암호라고 부릅니다. 앞으로 나올 양자 컴퓨터로도 쉽게 못 열게 만든 새 자물쇠죠."*(02:27~02:33)
- **왜 수학이 암호와 이어지나**: *"암호는 아주 어려운 수학 문제를 만든 자물쇠라서 그렇습니다."*(01:47~01:49) *"자물쇠의 안전이 사람 머리의 한계에 기대고 있었던 셈입니다. 그 한계를 AI가 넘기 시작했고요."*(02:11~02:15)
- 속도: *"문제는 AI가 수학을 잘하게 된 속도입니다."*(00:40~00:42) — 사람은 쓸 일이 없던 25만 쪽짜리 증명, 길어도 되고 못생겨도 되는 기계의 증명(→ [[ai-formal-verification]]).
- **순서가 거꾸로 되면**: *"자물쇠를 바꾸는 데는 오래 걸립니다."*(03:07) *"옛 자물쇠가 먼저 다 열리고 새 자물쇠는 아직 못 달았다면 곤란하다는 거죠."*(03:13~03:17)
- 정부의 몫: *"누가 언제 무엇을 붙이는 정부가 정할 일이라고 올트먼은 덧붙였습니다."*(03:18~03:21) ⚠️ 앞부분 판독 미정.
- 긴급도: *"올트먼의 답은 그럴 수 있고 그래서 지금 바꾸기 시작해야 한다는 겁니다. 당장 큰 일이 난 건 아니지만요."*(09:55~10:02)
- **방어 먼저**: *"호로위치는 순서를 이렇게 정리합니다. 먼저도 안전한 걸 만들고 깨는 연구는 그 다음에."*(10:03~10:08)[=Horowitz]
- 카나리아: *"호로위츠는 암호를 탄광의 카나리아라고 불렀습니다."*(03:23~03:26) — 더 큰 문제(기계의 시간과 사람의 시간)를 먼저 알려 주는 신호. 오용의 예로서는 *"암호가 바로 그런 지루한 위험입니다."*(07:11)

## 위키의 읽기

- 포스트 퀀텀 암호는 원래 **양자 컴퓨터** 를 상대로 만든 것인데, 이 소스는 전환을 서두를 까닭으로 **AI의 수학 능력** 을 든다. 같은 처방을 다른 위협에 쓰는 셈이다. ⚠️ AI가 포스트 퀀텀 암호의 수학 문제에도 강해질지는 소스가 다루지 않는다.
- [[ai-vulnerability-discovery]]가 *AI가 코드의 구멍을 찾는다* 였다면, 이것은 *AI가 수학의 자물쇠를 연다* 는 한 단계 아래의 걱정이다. 둘 다 처방은 **방어 쪽이 먼저 움직인다** 이다.
- 전환에 오래 걸린다는 점에서 [[action-reversibility]]의 *한 방향 문* 과 닮았다 — 옛 자물쇠가 열린 뒤에는 되돌릴 수 없다(이미 새어 나간 암호문). ⚠️ 위키의 연결이다.

## ⚠️ 유보

- 지금 당장 위험한가에 대한 Altman의 직접 답은 무캡션이다. *당장 큰 일이 난 건 아니다* 는 내레이션의 요약이다.
- 어떤 암호가 어느 정도로 위험한지, 어떤 AI 결과가 근거인지는 캡션에 없다.

## References

- [[tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]] · [[sam-altman]] · [[ben-horowitz]] · [[ai-formal-verification]] · [[intelligence-cap-agreement]]

## 2027-01-02 — 지금 훔쳐 나중에 여는 공격과 갈아 끼우는 암호 ([[tech-bridge-jeff-crume-cybersecurity-trends-2027]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 IBM Technology 영상의 영어 자동 자막, 그 밖의 표시는 웹 원문).

12-22의 소스가 서두를 까닭으로 AI의 수학 능력을 들었다면, [[jeff-crume|Jeff Crume]]은 오래된 까닭 하나를 더한다. **오늘 복사해 두면 나중에 열 수 있다**(harvest now, decrypt later).

- *"이미 가져간 복사본은 되찾을 수 없습니다."*(07:38~07:39) 그래서 오래 지켜야 할 자료일수록 급하다.
- 두 까닭은 만난다. 양자 컴퓨터는 더 많은 답을 넣어 보게 하고, AI는 다 넣어 보지 않는 길을 찾을지도 모른다.
- **암호 민첩성(crypto agility)**: 새 암호도 깨질 수 있으니 프로그램을 그대로 두고 암호만 바꿀 수 있게 만든다.
- NIST는 2024년에 첫 표준 셋을 냈다. 담당자의 말: *"We encourage organizations to begin their transition to these standards immediately"*(NIST) 새 알고리즘이 퍼지는 데 10~20년이 걸릴 수 있다고도 적는다.
