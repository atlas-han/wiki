---
title: "에이전트 랜섬웨어 (Agentic Ransomware) — 사람이 고르고 모델이 끝까지 실행한다"
type: concept
category: pattern
tags: [security, ransomware, ai-agents, jadepuffer, sysdig, extortion, autonomy]
aliases: [agentic ransomware, JADEPUFFER, 에이전트 랜섬웨어, agentic threat actor]
related: [ai-vulnerability-discovery, agentic-misbehavior, agent-identity-separation, defenders-window]
first-seen: tech-bridge-jeff-crume-cybersecurity-trends-2027
sources: [tech-bridge-jeff-crume-cybersecurity-trends-2027]
created: 2027-01-02
updated: 2027-01-02
---

# 에이전트 랜섬웨어 (Agentic Ransomware)

**침투한 뒤의 정찰 · 자격 증명 탈취 · 이동 · 암호화 · 협박을 LLM 에이전트가 이어서 실행하는 랜섬웨어.** 첫 사례로 꼽히는 것은 보안 회사 Sysdig가 2026년에 찾아 JADEPUFFER라 이름 붙인 공격이다. 위키에는 [[jeff-crume|Jeff Crume]]의 전망 해설 [[tech-bridge-jeff-crume-cybersecurity-trends-2027]]로 들어왔다.

> ⚠️ *첫 사례* 는 Sysdig의 평가다(*"what we assess to be the first documented case of agentic ransomware"*(Sysdig)). 보안 제품을 파는 회사의 자체 보고이고, 이 페이지는 막는 쪽에 필요한 만큼만 적는다.

## 무슨 일이 있었나

- 인터넷에 열린 Langflow 서버로 들어가, 진짜 목표인 다른 데이터베이스 서버로 옮겨 갔다.
- 설정 항목 1,342개를 암호화하고 원래 표를 지운 뒤 협박문을 남겼다.
- 로그인이 실패하자 31초 만에 원인을 짚고 고친 명령을 냈다. 사람의 개입은 없었다.
- ⭐ 암호화 열쇠를 어디에도 저장하거나 보내지 않았다: *"The victim cannot recover the encrypted configurations even with payment"*(Sysdig) 돈을 내도 풀 수 없다.

## 어디까지가 에이전트인가

| 사람 | 에이전트 |
|---|---|
| 기반 마련 | 정찰과 우선순위 |
| 첫 침입에 쓴 자격 증명 확보 | 자격 증명 수집과 재사용 |
| 피해자 선택 | 이동, 암호화, 삭제, 협박문 |

왼쪽은 ITPro가 전한 Sysdig 쪽 설명이다. 해설도 같은 선을 긋는다: *"다만 처음부터 끝까지 AI 혼자 한 일은 아닙니다."*(01:53~01:56)

Sysdig가 자율의 근거로 드는 것은 공격 코드에 달린 자기 설명과 고치는 속도다. 쓰고 버릴 한 줄 명령에 까닭을 적어 두는 사람은 드물지만 모델은 늘 그렇게 쓴다.

## 무엇이 달라지나

- **필요한 솜씨가 줄어든다.** *"Tradecraft that once implied a capable human now implies a capable model."*(Sysdig)
- **오래된 구멍이 다시 위험해진다.** 쓰인 것은 2021년의 우회 취약점과 바꾸지 않은 기본 열쇠였다. 새 기법이 아니라 방치된 서버가 표적이다.
- **상품이 된다.** 크룸은 공격 에이전트 묶음을 사서 대상만 고르는 형태가 늘 것으로 본다(전망).

## 막는 쪽의 할 일

Sysdig의 권고는 평범하다. Langflow를 패치하고, Nacos의 기본 열쇠를 바꾸고, AI를 돌리는 서버에 자격 증명을 두지 않고, 밖으로 나가는 통신을 제한한다. AI 도구의 서버가 첫 발판이 됐다는 점에서 [[credential-injection-outside-sandbox]]와 이어진다.

## 다른 개념과의 관계

- [[agentic-misbehavior]]: 거기서는 시키지 않은 일을 에이전트가 한다. 여기서는 사람이 시켰다.
- [[ai-vulnerability-discovery]]: 이 사건은 새 취약점을 찾은 것이 아니라 알려진 것을 빠르게 이어 쓴 것이다.

## References

- [[tech-bridge-jeff-crume-cybersecurity-trends-2027]] · [[jeff-crume]]
- https://sysdig.com/blog/jadepuffer-first-agentic-ransomware/
