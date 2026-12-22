---
title: "웨어하우스를 에이전트의 맥락으로 (Warehouse as Agent Context) — 원천 시스템마다 MCP를 꽂지 말고, 정리된 웨어하우스와 그 안의 지도에 붙인다"
type: concept
category: pattern
tags: [data-warehouse, data-team, dbt, mcp, anti-pattern, agents-schema, vector-index, hybrid-query, unstructured-data, context-engineering, george-fraser]
aliases: [warehouse as agent context, AGENTS schema, AGENTS 스키마, 에이전트 스키마, agents schema, 데이터베이스판 AGENTS.md, data team provides context]
related: [model-context-protocol, context-engineering, mcp-toolbox-for-databases, tools-and-context-over-harness, share-data-and-prompt-not-app, home-repo-pattern, sutton-bitter-lesson]
first-seen: tech-bridge-george-fraser-dont-connect-everything-warehouse-context
sources: [tech-bridge-george-fraser-dont-connect-everything-warehouse-context]
created: 2026-12-22
updated: 2026-12-22
---

# 웨어하우스를 에이전트의 맥락으로 (Warehouse as Agent Context)

AI에게 회사 데이터를 묻게 할 때 **업무 시스템(Salesforce · Jira · Slack …)마다 MCP를 하나씩 꽂지 말고**, 데이터 팀이 이미 정리해 둔 **웨어하우스 + dbt 모델** 에 붙이고 **데이터베이스 안에 지도(AGENTS 스키마)** 를 넣으라는 처방. [[fivetran|Fivetran]] CEO [[george-fraser|George Fraser]]의 발표 해설 [[tech-bridge-george-fraser-dont-connect-everything-warehouse-context]]로 들어왔다. 이름은 위키가 붙였다(화자의 말은 *데이터 팀의 새 일은 AI의 맥락을 이어 주는 것*).

> ⚠️ **해설 전달 · 당사자 발표다.** 아래 인용은 전부 한국어 내레이션(ko-orig)이다. 위키는 원본 발표(`sMkeP2FQWbc`) · Fivetran 문서 *Agents Schema* 를 열지 않았다.

## 안티패턴: 원천 시스템마다 MCP

- *"MCP는 AI의 외부 도구를 꽂는 연결 규격인데 AI 비서에 세일즈포스 MCP, 지라 MCP, 슬랙 MCP를 하나씩 꽂는 거죠."*(02:14~02:21) *"그는 이게 직관에 어긋나지만 잘 안 된다고 말합니다."*(02:26~02:28)
- 까닭(캡션에 남은 둘): *"슬라이드의 나머지 두 줄도 같은 얘기입니다. 질의 언어가 형편없습니다."*(03:11~03:13) *"그리고 시스템이 다 따로라 서로 조인할 수가 없습니다."*(03:24~03:26) ⚠️ 첫 번째 까닭(02:33~03:11)은 무캡션이다.
- 탓할 곳: *"MCP는 도구를 잇는 규약일 뿐이고 문제는 그 뒤에 붙은 도구들이었다는 겁니다."*(04:27~04:31)

## 처방

1. **이미 있는 웨어하우스에 붙인다.** *"반면 웨어하우스의 데이터는 회사 규칙에 맞게 이미 정리되어 있습니다. 웨어하우스는 원래 그러려고 만든 곳입니다."*(03:27~03:32) 근거: *"사람이 쓰기 좋은 데이터가 AI에게도 쓰기 좋습니다."*(01:50~01:52)
2. **데이터베이스 안에 지도를 넣는다 — AGENTS 스키마.** *"그는 세상에서 가장 단순한 표준, 데이터베이스판 에이전트.md라고 소개합니다."*(05:25~05:29)[=AGENTS.md] *"데이터베이스에 에이전트라는 스키마를 하나 만들고 그 안에 루트라는 테이블을 둡니다."*(05:35~05:39) *"루트에는 나머지 테이블을 설명하는 마크다운 글이 한 칸씩 들어갑니다."*(05:40~05:42) 데모의 하위 표는 *"테이블 설명, 컬럼 설명, 조인 방법 이렇게 셋입니다."*(05:46~05:48)
3. **비정형 데이터도 같은 DB에.** *"여기서도 그는 따로 벡터 데이터베이스를 살 필요가 없다고 합니다. 주요 데이터 플랫폼이 이미 벡터 인덱스를 내장하고 있어서입니다."*(06:42~06:47) *"모든 게 한 데이터베이스에 있어야 의미 검색과 일반 조건을 섞은 하이브리드 쿼리를 쓸 수 있다는 겁니다."*(06:52~06:56)

## 데모에서 보인 것

- 짧은 시스템 프롬프트: *"에이전트 루트를 보면 나머지는 다 나온다는 게 거의 전부입니다. 그래서 데이터가 바뀌어도 에이전트가 알아서 따라갑니다."*(07:48~07:53)
- 지도를 먼저 읽는 에이전트: *"에이전트는 먼저 에이전트 스키마를 읽고 정규화 층의 테이블 30개가 무엇인지 파악합니다."*(08:53~08:57) 그리고 *"그러고는 되묻습니다. 발전을 어떻게 잴까요?"*(08:59~09:01)
- 양: *"얼마나 줘야 가장 좋은지는 아직 실험 중이지만 많이 필요하지는 않다고 해요."*(08:27~08:31)
- 근거 표시: *"표에는 그렇게 말한 선수와 원문 녹취 링크까지 붙었고 객관적 순위가 아니라 선수들의 말이라는 단서도 달았습니다."*(10:12~10:17)
- 모델 쪽 가정: *"정교하게 꾸민 맥락 도구로 모델을 묶어두는 대신 모델에게 판단을 맡기기 때문입니다."*(10:30~10:34)

## 위키의 읽기

- MCP를 버리라는 말이 아니다 — Fivetran 자신도 MCP 서버 하나를 거친다. 문제는 **MCP 뒤에 무엇이 있느냐** 이고, 이 점에서 [[mcp-toolbox-for-databases]](DB 앞 MCP 서버에 가드레일)와 같은 쪽을 본다. → [[model-context-protocol]]
- 루트 → 설명 표로 내려가는 지도는 [[home-repo-pattern]]의 포인터 → 영역 파일 같은 **점진적 공개** 와 모양이 같다. 지도를 데이터 옆(DB 안)에 두어 데이터와 함께 바뀌게 한다는 점이 다르다.
- *모델이 똑똑해질수록 더 잘 통한다* 는 [[sutton-bitter-lesson]] · [[tools-and-context-over-harness]] 쪽의 입장이다. [[share-data-and-prompt-not-app]]이 *데이터* 를 핵심으로 본 것을 조직의 데이터 스택으로 옮긴 꼴이기도 하다.
- ⚠️ 위 연결은 위키의 읽기다.

## ⚠️ 유보

- 처방의 근거는 앞서가는 회사들(Ramp · Stripe · DoorDash · OpenAI · Anthropic)이 *같은 패턴* 을 보인다는 관찰과 F1 데모 하나다. 비교 평가(원천 MCP 방식 대 웨어하우스 방식의 정답률 등)는 캡션에 없다.
- 웨어하우스 · dbt 모델이 이미 잘 갖춰진 *모던 데이터 스택* 회사를 전제한다(*새로 살 것도 없습니다*). 그렇지 않은 조직에 대한 말은 없다.
- 당사자(커넥터 회사)의 처방이다.

## Sources

- [[tech-bridge-george-fraser-dont-connect-everything-warehouse-context]] — 첫 소스(2026-12-02 업로드)
