---
title: "능동성과 적극성은 다르다 (Proactive vs. Aggressive Agents)"
type: concept
category: pattern
tags: [personal-agents, permissions, trust, proactivity, payments, human-approval]
aliases: [proactive vs aggressive, 능동성과 적극성, 비서가 멈추고 물을 때]
related: [action-reversibility, proactive-idea-feed, least-privilege-connectors, agent-trust-curve, maximizer-genie, one-time-virtual-card]
first-seen: tech-bridge-josh-elman-peter-yang-personal-agents-2027
sources: [tech-bridge-josh-elman-peter-yang-personal-agents-2027, tech-bridge-pickle-korea-us-ai-assistant-apps, tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]
created: 2026-12-29
updated: 2027-01-01
---

# 능동성과 적극성은 다르다 (Proactive vs. Aggressive Agents)

**비서가 시키지 않은 말을 먼저 거는 것(능동성)과, 시킨 일을 끝내려고 어디까지 밀어붙이는가(적극성)는 따로 조절할 두 축이다.** [[josh-elman|Josh Elman]]이 [[peter-yang|Peter Yang]]과의 인터뷰에서 나눈 구분으로, 위키에는 [[tech-bridge-josh-elman-peter-yang-personal-agents-2027]]로 들어왔다.

> ⚠️ 구분의 핵심 문장은 원본 인터뷰(`2hVMu9GBxDA`)의 자동 자막에서 확인했다. 한국어 해설은 1,000달러 예약의 예만 옮기고 두 말을 나누지 않는다.

## 두 축

| | 묻는 것 | 예 | 지나치면 |
|---|---|---|---|
| **능동성** | 시키지 않아도 말을 거는가 | 좋아할 공연을 찾아 알린다 | 귀찮다 |
| **적극성** | 막혔을 때 묻지 않고 어디까지 하는가 | 1,000달러에 자리를 산다, 비밀번호를 바꾼다 | 돈과 권한을 잃는다 |

- 구분하는 말: *"That's less about proactive and that's about how aggressive these are to get the job done."*(원본 08:53~08:55)
- 능동성은 *"I want to share with you something that's interesting in the world that you might care about"*(원본 09:25~09:29) 쪽이다.
- 적극성의 문제: *"did I actually authorize it to spend that amount of? money for me? You're not sure."*(04:58~05:02)

표의 *지나치면* 칸은 위키가 채웠다.

## 언제 멈추고 묻나

- 값이 드러난 순간: *"비서가 이 자리를 찾은 순간에 가격을 보여 주면 내가 직접 고를 수 있죠."*(05:16~05:20)
- 로그인에서 막힌 순간: *"여기서 비밀번호를 바꿔도 되냐고 물어볼 수 있어요."*(05:25~05:27)
- 더 찾는 것까지는 환영한다. 멈출 곳은 탐색이 아니라 **지출과 권한 변경** 이다(위키의 정리).
- 규범은 아직 없다: *"What are the norms? When do I check in?"*(원본 09:20~09:22)

## 다른 개념과의 관계

- [[action-reversibility]]는 되돌리기 어려운 행동 앞에서 멈추라고 한다. 이 구분은 되돌릴 수 있어도 **맡긴 적 없는 일** 이면 묻게 한다.
- [[proactive-idea-feed]]는 능동성만 높고 적극성은 낮은 설계다. 제안하고 허락을 기다린다.
- [[maximizer-genie]]는 적극성의 극단이다. 목표는 지켰지만 뜻은 어긴다.

## ⚠️ 유보

- 투자자의 경험담이고 이름은 위키가 붙였다. 얼마부터 물어야 하는지 같은 기준값은 없다.

## References

- [[tech-bridge-josh-elman-peter-yang-personal-agents-2027]] · [[josh-elman]] · [[action-reversibility]] · [[proactive-idea-feed]] · [[least-privilege-connectors]]

## 2026-12-30 — 세 비서가 멈춘 자리: 동의 · 로그인 · 전화 ([[tech-bridge-pickle-korea-us-ai-assistant-apps]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 숫자는 설명란의 기사와 조사 원문을 열어 대조했다.

- 버드는 케이크를 찾은 뒤 동의를 기다렸고, *"결제 비밀번호는 기자가 직접 눌렀어요."*(05:12~05:14)
- 뮤즈는 로그인 앞에서 멈춰 사람을 불렀다.
- [[pickle|피클]](신규)은 예약이 막히자 방법을 바꿔 가게에 전화하겠다고 **제안** 했다. 기사에 따르면 전화를 걸기 전에 말했다. 적극성을 높이되 묻고 나아간 예다(위키의 읽기).
- 피클의 앱 설명은 기준을 둘로 적는다: *"Anything that spends money or can't easily be undone waits for your approval first."*(앱 설명) 지출은 이 페이지의 기준, 되돌리기는 [[action-reversibility]]의 기준이다.
- ⚠️ 기자가 확정 직전까지만 진행하라고 미리 지시한 시험이다. 지시가 없을 때도 멈추는지는 알 수 없다.

## 2027-01-01 — 능동성의 셋째 물음: 알리기만 하는가 ([[tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Peter Yang 영상의 영어 자동 자막). ⚠️ 제품 책임자의 자기 진술이고 잰 값은 없다.

- 만든 사람도 [[claude-duet|Duet]]이 귀찮던 때가 있었다고 인정한다. 까닭은 횟수보다 내용이었다. 이미 아는 일을 알리기만 하면 *"that sounds like an intern who's just letting me know what I need to do."*(원본 25:32~25:35)
- 그래서 목표는 말을 거는 횟수를 줄이는 것이 아니라 **일을 앞으로 옮겨 놓고 말을 거는 것** 이다. 아침 요약에서 일의 80%까지 해 두는 것을 다음 목표로 든다(원본).
- 적극성의 한계는 그대로다. 초안은 만들되 *"you have to hit send"*(원본 26:54)
