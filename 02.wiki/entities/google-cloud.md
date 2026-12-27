---
title: Google Cloud
type: entity
category: org
tags: [google, cloud, database, mcp, platform, security]
aliases: [GCP, Google Cloud 데이터베이스]
links:
  - https://cloud.google.com/
sources: [tech-bridge-build-time-vs-runtime-tools, tech-bridge-lopopolo-agent-harness, tech-bridge-human-is-async-api, tech-bridge-yk-sugi-google-ai-code-review-watermelon, tech-bridge-google-cloud-five-developer-predictions-2027]
created: 2026-09-11
updated: 2026-12-27
---

# Google Cloud

Google의 클라우드 플랫폼 조직. 이 위키에는 [[tech-bridge-build-time-vs-runtime-tools]]의 **데이터베이스 팀 발표**로 처음 등장한다 — [[averi-kitsch|Averi Kitsch]]와 [[prerna-kakkar|Prerna Kakkar]]. [[google-deepmind]]에 이어 **두 번째 Google 조직 페이지**이며, DeepMind가 *연구·소비자 에이전트* 축이었다면 이쪽은 **인프라·플랫폼** 축이다.

> ⚠️ 이 페이지의 내용은 전부 **당사자 진술**이다. 수치 독립 확인 없음.

## 위키에서 알려진 사실

- **[[mcp-toolbox-for-databases|MCP Toolbox for Databases]]** — 오픈소스 자체 관리형 데이터베이스 MCP 서버. GitHub 별 약 15.7k, 기여자 132+, 데이터베이스 40+ (자기 진술).
- **Google managed MCP** — Toolbox의 호스팅·완전 관리형 버전. *"거버넌스가 되고, 검색이 단순하며"*, **Model Armor**로 접근 관리·신원 제어. 관리형 MCP + Toolbox 합산 **월 도구 호출 2천만 건**(자기 진술).
- 자사 에이전트·하네스로 **Gemini CLI**, **Antigravity**(화자는 *"Antigravity CLI"*)를 언급한다. 함께 언급된 *"Cloud Code"* 는 Google *Cloud Code*인지 [[claude-code|Claude Code]]인지 **판정 불가**.
- 발표자가 밝힌 조직 관심사: **데이터베이스를 에이전트 앞에서 지키는 것** — [[confused-deputy-attack]]·[[lethal-trifecta]]·[[agent-identity-separation]]·[[secure-tool-evolution]]·[[bound-parameters]]가 그 산출물이다.
- 고객 1위 요청은 **읽기 전용 제한**이라고 밝힌다.
- **eval bench** — 에이전트·MCP·스킬 평가 프레임워크(Prerna 리드). 내용 미상.

> **Google에서의 MCP 역사**를 다루겠다고 예고했으나(00:56~01:01) 실제 발표에는 Toolbox 소개만 있고 역사 서술은 없다.

## 이 위키에서의 자리

이 위키의 조직 축에서 **클라우드 플랫폼 벤더**는 처음이다 — [[amazon]]은 *도입 조직*(사내 파일럿)으로, [[nvidia]]는 *하드웨어* 로 들어왔다. Google Cloud는 **에이전트가 데이터베이스에 닿는 길 자체를 파는** 자리에 있고, 그래서 발표의 구조가 *자사 도구가 없는 세계 vs 있는 세계* 다.

[[composio]]가 *지식 노동에는 거버넌스 primitive가 없다* 고 팔고, [[promptql]]이 *회사 지식의 접근 제어* 를 판다면, Google Cloud는 **데이터베이스 접근의 거버넌스**를 판다 — 셋 다 [[agent-governance-layers]]의 ①층(결정론적 접근 제어)을 서로 다른 자리에서 제품화한 것이다.

## References

- [[tech-bridge-build-time-vs-runtime-tools]] · [[mcp-toolbox-for-databases]] · [[averi-kitsch]] · [[prerna-kakkar]]
- 관련: [[google-deepmind]] · [[model-context-protocol]]

## 에이전트에게 줄 "큰 컴퓨터" (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

[[ryan-lopopolo|Ryan Lopopolo]]가 **Google Cloud에서 클라우드를 운영하는 에이전트**를 만든다고 밝힌다.

> 구글 클라우드는 **매우 복잡한 시스템들이 밀집된, 아주 넓고 깊은 공간**이라고 생각합니다. 본질적으로 그것은 **매우 큰 컴퓨터**입니다. 그리고 **[에이전트]가 성공하려면 컴퓨터를 줘야 한다는 것도 중요한 부분이죠.** (17:30~17:46)

같은 에피소드가 Google 쪽 에이전트 스택을 한꺼번에 소개한다 — 하네스 [[antigravity|Antigravity]](`/boost`), 지식 [[google-skills|Google Skills]](Google Cloud 스킬 포함), 모델 Gemini 3.8 Flash, 프레임워크 **ADK**(Agent Development Kit, 빌리의 데모). → [[model-harness-knowledge-stack]]. 위 09-11의 *"Antigravity CLI"* 언급은 이제 [[antigravity]] 페이지로 이어진다.

⚠️ **당사자 진술이고 수치 없음.** 그리고 **클라우드 전체를 에이전트에게 맡기는 목표에 권한·폭발 반경·감사 이야기가 없다** — 위 09-11 데이터베이스 팀 발표가 *빌드 타임 vs 런타임 도구* 를 구분했던 것과 대조된다.

## ADK + Temporal — 외부 벤더의 통합 데모 (2026-10-10 · [[tech-bridge-human-is-async-api]])

[[temporal|Temporal]] 직원의 데모에서 customer·fleet 에이전트가 **ADK** 위에서 돈다 — *"ADK is a um solution that Google is providing to help you orchestrate agents or multiple agents"*(01:03~01:11). 통합 방식: 모델을 *"temporal model class"* 로, 도구를 *"activity tool"* 로 감싸고 worker에 *"the Google ADK plugin"*(10:12~10:44); ADK 프레임워크 자체는 durable workflow 안에서 돈다(06:28~06:30). → [[durable-execution]] · [[human-as-async-api]]. ⚠️ Google이 아니라 **통합 벤더 쪽 진술**. `en`·ko 자막은 ADK를 **"80K"** 로(01:01~01:03), 06:29의 *ADK framework* 를 **"LangChain"** 으로 옮겼다.

## 2026-12-22 — 공식 영상: AI가 만든 코드를 리뷰하는 여섯 단계 ([[tech-bridge-yk-sugi-google-ai-code-review-watermelon]])

Google Cloud Tech 채널의 *How to review AI-generated code (6-Step Guide)*(`otF2zoef_b4`, 위키 미열람)의 한국어 해설, 화자 [[yk-sugi|YK Sugi]]. 한국어 해설(원본 영상의 영어 원음이 ko-orig에 그대로 잡힌 편 — 무캡션 0, 영어 인용은 원음 ASR 그대로).

- *"구글 클라우드가 공식 영상에서 직접 내놓은 답은 수박 썰기입니다."*(00:09~00:12) → [[watermelon-slicing-review]]
- 여섯 칼: 원샷 자동 리뷰(Gemini) · 대화형 리뷰([[antigravity|Antigravity]]) · TESTING.md · 구조 그림 · 영상 · 자동 화면 검사([[gemini-4|Gemini 4]] Hydrogen · Carbon) · PR 오디오.
- 단서: *"구글 내부 앱 기준이고 결과는 달라질 수 있다는 단서가 붙어 있습니다."*(06:19~06:22)

위의 데이터베이스 · MCP 쪽 소스에 **개발자 워크플로(코드 리뷰) 안내** 가 더해진다. 시연은 전부 Google 도구다.

## 2026-12-27 — 공식 영상: 2027년 예측 다섯 가지 ([[tech-bridge-google-cloud-five-developer-predictions-2027]])

한국어 해설(내레이션 + Google Cloud Tech 영상의 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 원본 영상은 열지 않았다.

- 본업은 판단, 새 모델보다 도구와 맥락, 일을 통째로 맡기기, 휴대폰 안의 작은 AI, 비개발자가 더 많은 코드를 낸다. 마지막은 *"구글의 공식 전망이 아니라 루크 개인의 예측입니다."*(08:18~08:19)
- 원음: 일상 작업의 절반 넘게가 *"finished PRs just waiting for review."*(06:14~06:16) 로 올 것이라고 한다. ⚠️ 근거는 나오지 않는다.
- 손님은 [[no-ai-slop-manifesto|안티 슬롭 선언]]을 편집한 [[philip-kiely|Philip Kiely]](신규)다.
