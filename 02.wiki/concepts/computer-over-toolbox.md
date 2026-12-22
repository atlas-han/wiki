---
title: "도구 상자 대신 컴퓨터 (Computer over Toolbox) — 전용 도구 대신 bash와 파일 시스템을 주고 과제당 토큰을 잰다"
type: concept
category: pattern
tags: [harness, bash, tool-count, token-efficiency, cost-per-task, command-batching, code-mode, coding-agent, google-deepmind]
aliases: [도구 상자 대신 컴퓨터, bash 하나, bash-only harness, give the model a computer, I deleted 90% of my harness, 정확도 말고 토큰]
related: [harness-pruning, tools-and-context-over-harness, agent-harness-design, model-context-protocol]
first-seen: tech-bridge-philipp-schmid-deleted-90-percent-harness
sources: [tech-bridge-philipp-schmid-deleted-90-percent-harness]
created: 2026-12-22
updated: 2026-12-22
---

# 도구 상자 대신 컴퓨터 (Computer over Toolbox)

코딩 에이전트에게 파일 읽기 · 고치기 · 검색 · 할 일 목록 같은 **전용 도구 상자** 대신 **bash와 파일 시스템, 즉 컴퓨터 한 대** 를 주는 하네스 설계. 똑똑한 모델은 도구를 하나씩 꺼내 쓰는 대신 스크립트를 짜서 명령을 묶고, 그래서 점수는 같아도 **과제당 토큰** 이 줄어든다. [[google-deepmind|Google DeepMind]]의 [[philipp-schmid|Philipp Schmid]] 발표가 한국어 해설 [[tech-bridge-philipp-schmid-deleted-90-percent-harness]]로 들어왔다. 이름은 해설의 한 줄 *"도구 상자를 주면 도구를 하나씩 꺼내 쓰고 컴퓨터를 주면 프로그램을 짭니다."*(06:15~06:18)에서 위키가 붙였다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig 캡션(한국어 내레이션)이다. 발표 원음은 캡션에 없고(약 1분 39초 — 영상의 19% 무캡션), 위키는 원본 발표(`AnUH-wLTizU`)를 열지 않았다.

## 소스에 있는 것

- **왜 되는가 — 모델은 채점만 보고 배운다**: *"어떤 도구를 쓰라고는 아무도 알려주지 않습니다."*(00:47~00:49) 같은 정답을 파일 도구로 열 번 오가며 풀든 bash 스크립트 하나로 풀든 *"그런데 채점기 눈에는 둘 다 똑같은 정답입니다."*(01:18~01:19)(읽는 토큰 약 6만 대 7천)
- **나머지 기능은 명령과 파일로**: 오래 걸리는 작업은 뒤로 돌리고 로그를 읽는다 · bash로 자기 자신을 불러 서브에이전트를 대신한다 · *"할 일 목록 도구 대신 노트 파일 하나면 되는 거죠."*(03:08~03:10)
- **설명문도 준다**: 시스템 프롬프트 12,400 토큰 → 574 토큰(내레이션 *20배 넘게*).
- **숫자**

| 비교 | 결과(내레이션이 옮긴 값) |
|---|---|
| 같은 모델 · 같은 과제, 도구 여덟 개 대 bash만 | 모델 호출 47번 대 18번 · 토큰 420만 대 170만 · 둘 다 통과 |
| 350개 넘는 과제, 하네스 넷 | 점수 비슷 · 과제당 bash + 이미지 보기 2.33달러 대 파일 도구 여덟 개 4.68달러 · 캐시 적중률도 bash + 이미지 보기가 가장 높음 |
| bash 하나만 | *오히려 비쌌습니다* — 최종형은 bash + 이미지 보기 |
| Gemini 3.5 Flash | 도구 수에 거의 반응 없음 — bash만 줘도 하나씩 읽고 고침, 한 번에 묶는 명령 1.3~1.8개 |
| Gemini 4 Carbon | bash만 주면 Python 스크립트 하나로 네 파일 수정 · 묶는 명령 2.2~3.7개 · 최대 세 배 적은 토큰 |
| 모델만 바꿈 / 하네스만 바꿈 | 토큰 34% / 39% |

- **조건**: *"도구 상자를 주면 도구를 하나씩 꺼내 쓰고 컴퓨터를 주면 프로그램을 짭니다. 똑똑한 모델일수록 그렇습니다."*(06:15~06:20)
- **잴 것**: *"셋째, 정확도만 보지 말고 문제 하나를 푸는 데 드는 토큰을 잰다."*(08:19~08:21) *"그래서 점수로는 티가 안 나고 청구서에서만 티가 납니다."*(07:12~07:17)
- **다음**: Code Mode — bash 대신 TypeScript · Python 코드를 쓰게 하면 정해진 형식의 결과를 돌려주는 [[model-context-protocol|MCP]]가 돌아오고, 코드 층에서 실행되는 명령을 지켜보고 막을 수 있다.

## 위키의 읽기

- [[harness-pruning]]의 실험판이다 — *지운다* 를 점수 대신 과제당 비용으로 정당화한다.
- **반례 둘이 처방의 범위를 정한다**: bash 하나만은 비쌌고(이미지는 bash로 볼 수 없다), 약한 모델은 도구 수에 반응하지 않았다. 즉 *도구를 줄여라* 가 아니라 *명령을 묶어 프로그램을 짤 수 있는 모델에게는 컴퓨터를 줘라* 다.
- [[tools-and-context-over-harness]]의 *하네스는 고정* 과는 처방의 단위가 반대다(새 모델마다 다시 짓고 한 겹을 지워 본다).

## ⚠️ 유보

- 한 발표자의 실험이고 Google 모델끼리의 비교다. 과제 구성 · 점수 · 반복 횟수는 캡션에 없다(점수 결과 자리 04:26~05:01 무캡션).
- 보안 · 격리(깨끗한 새 셸)의 구체 구성은 캡션에 없다.

## References

- [[tech-bridge-philipp-schmid-deleted-90-percent-harness]] · [[philipp-schmid]] · [[harness-pruning]] · [[tools-and-context-over-harness]] · [[gemini-4]]
