---
title: "머신 트러스트 4층 (Machine Trust Layers) — 모델 · 경계 · 관찰 · 대응, 그리고 권한의 바닥과 천장"
type: concept
category: pattern
tags: [agent-security, trust, least-privilege, observability, incident-response, blast-radius, managed-agents]
aliases: [Machine Trust, 신뢰 4층, 권한의 바닥과 천장, floor and ceiling, calibrated trust, 알맞은 신뢰]
related: [least-privilege-connectors, credential-injection-outside-sandbox, agent-sandboxing, prompt-injection, agent-trust-curve, action-reversibility, verification-bottleneck]
first-seen: tech-bridge-cj-avilla-machine-trust
sources: [tech-bridge-cj-avilla-machine-trust]
created: 2026-12-22
updated: 2026-12-22
---

# 머신 트러스트 4층 (Machine Trust Layers)

**사람이 에이전트의 결과물을 다 볼 수 없게 되면, 믿을지 말지가 아니라 *얼마나* 믿을지를 설계해야 한다 — 그 설계를 네 층(모델 → 경계 → 관찰 → 대응)으로 나누고, 관찰과 대응에서 모은 증거로 경계를 넓히거나 좁힌다.** [[cj-avilla|CJ Avilla]]([[anthropic|Anthropic]])의 AI Engineer Code Summit 발표 *Machine Trust* 의 틀로, 위키에는 한국어 해설 [[tech-bridge-cj-avilla-machine-trust]]로 들어왔다. 페이지 이름은 위키가 발표 제목에서 붙였다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig 캡션(한국어 내레이션)이고 발표 원음은 캡션에 없다(영상의 21% 무캡션). 넷째 층 이름은 캡션에 *테* 로 찍혀 있어 뒤의 *마지막 층은 대응* 으로 읽었다(더빙 *Feedback*).

## 출발점

- *"확인 못 하는 곳에서는 믿을 수밖에 없죠."*(02:19~02:21)
- 신뢰의 정의: *"다칠 수 있어도 못 지켜봐도 맡기는 게 신뢰라는 겁니다."*(01:24~01:27)
- 실패 여섯 가지: *"프롬프트 주입, 키 탈취, 데이터 유출, 선 넘기, 과한 권한, 기록 없음."*(02:46~02:51) — *"모델 바깥에 시스템이 허술해서 생기는 일이죠."*(03:25~03:27)
- 사회의 선례(Lynne Zucker, 1840~1920): 얼굴 → 공통점 → 제도. *"감사인과 규제 기관, 면허 위원회와 보험이 그 신뢰를 받쳐줍니다."*(04:17~04:22)

## 네 층

| 층 | 묻는 것 | 소스의 예 |
|---|---|---|
| 1 모델 | 해낼 실력 · 내 편(정렬) · 오용 방지 | *"능력은 들쭉날쭉합니다."*(04:54) · 프롬프트 주입을 막는 것도 정렬 |
| 2 경계 | 딱 필요한 만큼만 | 필요한 호스트만 열기 · 그 호스트용 좁은 키 · 금고의 키를 출구에서만 주입 |
| 3 관찰 | 선 안에 머무는가 | 자동 모드 · 온라인 검사(실시간 차단) · 오프라인 검사(세션을 정책과 대조) · 추론 훅 · OpenTelemetry |
| 4 대응 | 불이 어디까지 번지나 | 일괄 멈추기 · 키 회수 · 천장 낮추기 |

- 핵심은 되먹임: *"핵심은 오른쪽 화살표입니다. 지켜보고 대응하며 모은 증거로 경계를 넓히거나 좁힙니다."*(04:32~04:37)
- 경계의 원칙(2004년 자동화 연구에서): *"더 큰 신뢰가 아니라 알맞은 신뢰를 설계하라."*(05:19~05:21)

## 바닥과 천장

- *"바닥은 기본 정책입니다. 어떤 에이전트든 갖고 시작하는 최소한이죠."*(06:21~06:25) *"허용할 도메인과 경로, 실행 파일을 YAML 파일 하나에 적습니다."*(06:27~06:29)
- 넓히기: *"어떤 에이전트가 같은 도메인을 계속 요청하면 승인해서 다음부터는 기본으로 넣어줍니다."*(07:01~07:07)
- 거두기: *"깃허브 권한을 줬는데 2주 동안 한 번도 안 썼다면 그 권한을 뺏어서 바닥쪽으로 되돌립니다."*(07:09~07:13)
- 천장을 정하는 방법은 캡션에 없다(06:33~07:01 무캡션). 천장은 오프라인 검사 · 대응 층에서 *낮추는* 대상으로 나온다.

## 위키의 읽기

- [[least-privilege-connectors]]는 *읽기 전용에서 시작해 필요할 때 올린다* 는 한 방향이다. 이 틀은 **안 쓴 권한을 거두는 반대 방향** 과 관찰 증거로 경계를 움직이는 고리를 더해 최소 권한을 **움직이는 값** 으로 만든다.
- 경계 층의 키 처리는 [[credential-injection-outside-sandbox]]와 같은 설계이고, 대응 층의 *불이 어디까지 번질까* 는 [[agent-sandboxing]] · [[action-reversibility]]의 blast radius와 같은 질문이다.
- [[agent-trust-curve]]가 신뢰가 쌓이는 *시간* 을 그린다면, 이 틀은 신뢰를 받치는 *장치* 를 나눈다.

## ⚠️ 유보

- 한 편의 벤더 발표 해설이다. 예시 기능은 Anthropic 제품(Claude Managed Agents · Claude Code 자동 모드)이고 문서와 대조하지 않았다.
- 층 이름(*테*)과 슬라이드 규칙의 *묶기* 는 판독 미정이다.

## References

- [[tech-bridge-cj-avilla-machine-trust]] · [[cj-avilla]] · [[least-privilege-connectors]] · [[credential-injection-outside-sandbox]] · [[agent-sandboxing]] · [[agent-trust-curve]]
