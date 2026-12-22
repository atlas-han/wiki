---
title: "네 말로 다시 말해 봐 (Restate in Your Own Words) — 맡기기 전에 에이전트가 목표를 되읽게 하는 한 문장 스킬"
type: concept
category: pattern
tags: [agent-skills, intent, delegation, long-running-agents, read-back, pstack, lauren-tan]
aliases: [Restate in your own words, 네 말로 다시 말해 봐, 되읽기 스킬, read-back]
related: [fuzzy-intent-discovery, intent-alignment, agent-skills, pstack, goal-level-delegation]
first-seen: tech-bridge-lauren-tan-restate-in-own-words-skills
sources: [tech-bridge-lauren-tan-restate-in-own-words-skills]
created: 2026-12-22
updated: 2026-12-22
---

# 네 말로 다시 말해 봐 (Restate in Your Own Words)

일을 맡기기 전에 에이전트에게 **사용자의 목표와 풀려는 문제를 자기 말로 다시 말하게** 하는 한 줄짜리 스킬. [[lauren-tan|Lauren Tan]]이 *가장 아끼는 스킬* 로 꼽았다고 전해지고, 공개 스킬 묶음 [[pstack]]에 파일로 들어 있다. 위키에는 한국어 해설 [[tech-bridge-lauren-tan-restate-in-own-words-skills]]로 들어왔다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig(한국어 내레이션) 캡션이다. 대담 원음은 캡션에 없고, 본인이 이 스킬을 설명하는 자리(00:41~01:00)는 무캡션이다. 위키는 원본 대담(Latent Space `wyM8cSv85hk`)과 pstack 저장소의 파일을 열지 않았다 — 파일 이름과 원문 문구는 모른다.

## 소스에 있는 것

- 한 문장: *"그 한 문장은 이겁니다."*(00:24) *"네 말로 다시 말해 봐."*(00:24~00:26)
- 파일: *"그록봇을 만드는 로렌타니 공개한 스킬 묶음, 피스택에 들어있는 파일입니다."*(00:28~00:31)[=Lauren Tan이 · pstack] *"본문은 딱 한 줄이죠."*(00:33) *"사용자의 목표가 뭔지, 어떤 문제를 풀려는지 네 말로 다시 말해 보라는 겁니다."*(00:35~00:39)
- 비유(내레이션): *"점원이 주문을 받고 김치찌개 하나 덜 맵게 해 맞으시죠? 하고 되읽어줍니다."*(01:00~01:04) *"요리를 시작하기 전에 잘못 들은 걸 잡는 거죠. 이 스킬이 하는 일이 딱 그겁니다."*(01:06~01:10)
- **왜 지금인가 — 오래 혼자 도는 에이전트**: *"요즘 에이전트는 몇 시간, 길게는 며칠씩 혼자 일합니다."*(01:38~01:41) *"출발할 때 방향이 조금만 틀어져도 며칠 뒤에는 엉뚱한 곳에 가 있겠죠."*(01:47~01:49) *"그래서 보내기 전에 먼저 대화합니다."*(01:51) *"내가 미처 생각 못 한 점을 에이전트가 짚어주면 더 좋고요."*(01:53~01:55)
- 진행자도 같은 쪽: *"진행자 스위스도 이걸 코딩 에이전트에 관한 최고의 팁으로 꼽았습니다."*(01:41~01:45)[=swyx]
- 해설의 맺음: *"오늘 에이전트에게 일을 맡길 때 한 문장만 먼저 붙여 보세요. 네 말로 다시 말해 봐."*(09:05~09:08)

## 위키의 읽기

- **질문이 아니라 되읽기다.** [[fuzzy-intent-discovery]]는 에이전트가 모호한 의도를 *물어서* 좁히는 쪽이다. 이 스킬은 에이전트가 **자기 이해를 먼저 내놓고** 사람이 틀린 곳을 잡는다 — 점원의 주문 확인처럼 확인의 부담이 사람 쪽 *읽기* 로 옮겨 간다.
- **스킬을 줄이는 같은 편 안에서 남은 하나다.** 같은 소스는 스킬을 짧게 쓰고(원칙 > 버그 목록), 부를 때만 쓰고, 모델이 좋아지면 지우라고 한다([[agent-skills]] · [[harness-pruning]]). 그 와중에 *가장 아끼는* 것으로 꼽힌 것이 모델의 실력을 메우는 지시가 아니라 **의도를 맞추는 절차** 라는 점이 눈에 띈다 — 모델이 좋아져도 사람이 무엇을 원하는지는 모델이 혼자 알 수 없기 때문이라고 읽힌다. ⚠️ 이 까닭은 위키의 읽기이고 소스가 직접 말하지 않는다.
- 맡기는 단위가 길수록 값이 커진다는 논거(몇 시간 · 며칠)는 [[goal-level-delegation]]과 짝이다 — 목표만 주고 맡기려면 그 목표가 맞게 전달됐는지 먼저 확인해야 한다. → [[intent-alignment]]

## ⚠️ 유보

- 효과를 잰 수치는 없다. *가장 아끼는* 은 본인의 선호로 전해질 뿐이다.
- 이 스킬도 다른 pstack 스킬처럼 *부를 때만* 쓰는 설정이 붙어 있는지는 캡션에 없다(59개 중 58개에 붙어 있다고만 한다).
- 해설의 정리 문장(08:55~08:57)은 *자기 말로 될 게 할 것* 으로 뭉개져 판독하지 못했다.

## References

- [[tech-bridge-lauren-tan-restate-in-own-words-skills]] · [[lauren-tan]] · [[pstack]] · [[fuzzy-intent-discovery]] · [[intent-alignment]] · [[agent-skills]]
