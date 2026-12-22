---
title: Fivetran
type: entity
category: org
tags: [data-engineering, elt, connectors, data-warehouse, dbt, agents-schema, mcp]
aliases: [Fivetran, 파이브트랜, 파이브트렌]
links:
  - https://fivetran.com/docs/context-layer/agents-schema
  - https://github.com/fivetran/f1-demo
sources: [tech-bridge-george-fraser-dont-connect-everything-warehouse-context]
created: 2026-12-22
updated: 2026-12-22
---

# Fivetran

회사 곳곳의 업무 시스템 데이터를 웨어하우스 한 곳으로 옮겨 주는 데이터 회사. CEO는 [[george-fraser|George Fraser]]. 이 위키에는 그의 발표 해설 [[tech-bridge-george-fraser-dont-connect-everything-warehouse-context]](2026-12-02 업로드)로 들어왔다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 한국어 내레이션(ko-orig)이다. 위키는 Fivetran 문서 · 데모 저장소를 열지 않았다.

## 소스에서 확인되는 것

- **dbt Labs.** *"올해 데이터 정리 도구를 만드는 디비티 랩스와 한 식구가 됐고 이 일만 10년 넘게 해 왔습니다."*(00:29~00:33)[=dbt Labs] ⚠️ 합병의 형태 · 시점은 캡션에 *올해* 뿐이다.
- **사내 사용.** *"파이브트랜은 몇년째 이렇게 씁니다."*(04:07) *"슬랙에는 데이터 봇이 있고 클라우드를 바로 연결해 묶기도 합니다."*(04:09~04:12)[=Claude] *"고객 문의에 스스로 답하는 지원 에이전트도 있습니다."*(04:13~04:15) *"셋 다 같은 MCP 서버를 거쳐 같은 빅쿼리 웨어하우스에 붙습니다."*(04:16~04:18)[=BigQuery]
- **AGENTS 스키마.** *"파이브트랜 문서에는 웨어하우스 안에서 AI 에이전트가 데이터를 찾아가게 돕는 지도라고 적혀 있습니다."*(05:30~05:33) 운영 DB에는 *"로커의 모델 정보를 넣어놨다고 합니다."*(05:52~05:54)[=Looker] → [[warehouse-as-agent-context]]
- **F1 데모.** *"파이브트랜 커넥터 두 개가 오픈 F1 API와 문서를 가져옵니다."*(07:22~07:27)[=OpenF1]

## ⚠️ 유보

- 자사 CEO의 발표다. AGENTS 스키마를 *표준* 이라 부르는 것은 화자의 말이고, 다른 회사의 채택 여부는 캡션에 없다.

## Sources

- [[tech-bridge-george-fraser-dont-connect-everything-warehouse-context]] — CEO 발표 해설(2026-12-02 업로드)
