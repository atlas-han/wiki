---
title: Martin Keen
type: entity
category: person
tags: [ibm, explainer, context-engineering, context-failure-modes]
aliases: [Martin Keen]
links:
  - "https://www.youtube.com/@IBMTechnology"
sources: [tech-bridge-context-engineering-four-failure-modes, tech-bridge-ibm-martin-keen-proving-ai-data-provenance, tech-bridge-ibm-eight-ai-predictions-2027]
created: 2026-10-20
updated: 2026-12-26
---

# Martin Keen

[[ibm|IBM Technology]] 채널의 화이트보드 해설자다. 이 위키에는 [[tech-bridge-context-engineering-four-failure-modes]]로 처음 등장한다. 이 편에서 긴 에이전트 실행에서 컨텍스트 창이 망가지는 네 가지 방식과 처방을 정리했다 → [[context-failure-modes]]. ⚠️ **이름과 소속은 설명란 본문에만 있다**(*"IBM Technology의 Martin Keen이 …"*). 자막에는 자기소개도 IBM도 나오지 않는다. 직함은 미상이다.

## 위키에서 알려진 사실

- 창이 백만 토큰 이상으로 커졌어도 모델은 더 긴 작업을 더 잘하지 못한다고 본다. 근거로 이름 없는 연구 하나를 든다: *"a recent study looked at 18 frontier models and it turned out that they all got less reliable as the context window got bigger"*(00:36~00:46). → [[context-rot]]
- 정의: *"Context engineering is deciding what actually goes into this context window at each step of an agent's run."*(01:04~01:12) → [[context-engineering]]
- 메커니즘은 유한한 *"attention budget"*(04:02~04:20)이다.
- 실패 넷(poisoning · distraction · confusion · clash)과 처방 넷(validate · compact · curate · prune)을 짝짓고, *"all four fixes work by throwing something away. An agent can get better at long tasks by holding less."*(09:46~09:59)로 맺는다. → [[context-failure-modes]] · [[long-context-agents]](⚠️ Contradiction)

## ⚠️ 유보

- 이름·소속은 설명란 기준이다. 수치 둘(18개 모델, 46 vs 19 도구)과 네 유형 이름의 출처를 발화하지 않는다. 통합자가 외부에서 확인한 대응 자료는 [[context-failure-modes]]의 ⚠️ 절에 있다.
- 원본(IBM Technology) 게시일과 녹화 시점은 알 수 없다.

## References

- [[tech-bridge-context-engineering-four-failure-modes]] — first-seen
- [[ibm]] · [[context-failure-modes]] · [[context-rot]] · [[context-engineering]]

## 2026-12-22 — 두 번째 편, 이번엔 이름이 내레이션에: 데이터 출처 증명 ([[tech-bridge-ibm-martin-keen-proving-ai-data-provenance]])

한국어 해설(내레이션 전달, Martin Keen의 원음은 캡션에 0 — 발췌 자리 다섯 곳 약 2분 33초, 영상의 32%가 무캡션). 원본은 IBM Technology *Can You Prove What Data Your AI Is Using?*(`j04HOCQgRrA`, 위키 미열람).

- ⭐ 위의 *이름과 소속은 설명란 본문에만 있다* 는 이 편에서 바뀐다 — 내레이션이 직접 부른다: *"IBM의 마틴 키는 그 길을 넷으로 나눕니다."*(00:42~00:44)[=Martin Keen] ASR 표기는 *마틴 키 · 마틴 킴 · 마틴키* 로 흔들리고, 설명란은 *마틴 킨(Martin Keen)* 이다. 직함은 여전히 미상이다.
- 물음: *"마틴 키는 이렇게 묻습니다. AI가 출처를 하나 짚어줘도 수많은 가중치와 학습 데이터를 거친 모델에서 그 출처가 정말 답을 만든 건지 어떻게 아느냐는 거죠."*(00:26~00:36)
- 갈래마다 다른 추적 단위 — 프롬프트 · RAG는 청크까지, 파인 튜닝은 데이터셋까지: *"어떤 데이터셋을 썼는지까지는 말할 수 있지만 마틴 킴 말대로 거기까지가 최선입니다."*(03:05~03:10)
- 다섯 가지: *"마틴 키는 다섯 가지로 답합니다. 가시성, 계보, 거주지, 증거, 그리고 신뢰입니다."*(04:12~04:16) → [[chunk-level-data-provenance]](신규)
- 앞 편([[context-failure-modes]] — 창이 망가지는 방식)에 이어 다시 **컨텍스트 창에 무엇이 들어갔는가** 를 축으로 삼는다. ⚠️ 이 연결은 위키의 읽기다.

## 2026-12-26 — 세 번째 편: 이번엔 예측, 그리고 빗나간 예측 ([[tech-bridge-ibm-eight-ai-predictions-2027]])

한국어 해설(내레이션 + IBM 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 예측이고, 원본 영상은 열지 않았다.

- 맡은 예측은 AI 전용 창구, 일하면서 배우는 AI, 오래 일하는 AI다. 짝꿍 예측의 영상 편집 예도 그의 것으로 소개된다(ASR *라틴이든 얘는*).
- 스스로 매긴 확신이 다르다. 배우는 AI는 *"마틴도 맞을 가능성이 낮다고 인정한 예측입니다."*(04:04~04:07) 오래 일하는 AI는 더 자신 있게 말한다.
- 전에 낸 *무한 메모리* 예측을 두고: *"it was a bit early on that one."*(05:17~05:18)
- 앞의 두 편이 컨텍스트 창 **안** 을 다뤘다면 이번에는 창에 기대지 않는 쪽을 말한다: *"Agents will stop relying on things like memory alone."*(05:09~05:11) → [[continual-learning]]
