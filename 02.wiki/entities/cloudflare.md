---
title: Cloudflare
type: entity
category: org
tags: [cloud-infrastructure, security, glasswing-partner]
sources: [anthropic-project-glasswing-update-2026-05, tech-bridge-brockman-agi-era-defender-window, tech-bridge-armin-ronacher-workshop-before-software-factory, tech-bridge-michelle-chen-cloudflare-neolab-system-1]
links:
  - https://www.cloudflare.com
created: 2026-05-25
updated: 2026-12-22
---

# Cloudflare

미국 기반 클라우드 인프라·보안 회사. CDN, DDoS 방어, Workers 등 운영. 본 위키에서는 [[project-glasswing]] 주요 파트너로 등장.

## 위키에서 알려진 사실

- [[project-glasswing]] 파트너로 [[claude-mythos-preview]] 사용
- 자사 코드베이스에서 **2,000 버그 발견** (그중 400개가 high/critical)
- **버그 발견율 10배 증가** 보고
- false positive 비율이 인간 테스터보다 낮다고 평가
- → [[ai-vulnerability-discovery]] 실증 사례

## 미해결 사항

- 회사 기본 프로필, 제품 라인업, AI 채택 전반 → 별도 소스 ingest 필요

## References

- [[anthropic-project-glasswing-update-2026-05]]

## 에이전트가 직접 조작한 콘솔 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

[[greg-brockman|Greg Brockman]]의 펜테스트 일화에서 **[[codex|Codex]]가 클릭해 다닌 대상**으로 등장한다.

> **45분 동안, 그것이 제 Cloudflare 제어판을 열었습니다. 클릭해 다니면서 헤더를 전부 설정하고, 저를 Cloudflare Pages로 마이그레이션했습니다.** (19:51~20:10)

**이 위키에서 이 회사가 에이전트의 *조작 대상* 으로 나오는 첫 자리**다 — API나 커넥터를 통해서가 아니라 **사람용 웹 콘솔을 그대로 쓴다**는 점이 요지이고, 그래서 이 언급은 [[openai-astra|Astra]]의 컴퓨터 사용 논지에 붙는다.

> ⚠️ 지나가는 언급이다. 제품 자체에 대한 정보는 없고, 권한을 어떻게 줬는지도 소스에 없다.

→ [[tech-bridge-brockman-agi-era-defender-window]] · [[codex]] · [[greg-brockman]]

## 코드 모드의 출처로 한 문장 (2026-11-26 · [[tech-bridge-armin-ronacher-workshop-before-software-factory]])

[[armin-ronacher|Armin Ronacher]]의 Code Summit 발표 해설에서 Cloudflare는 *코드 모드* 라는 생각의 출처로 나온다(한국어 해설 전달 · 원음 무캡션): *"도구 수천 개를 컨텍스트에 밀어 넣는 대신 에이전트가 자바스크립트로 도구 줄을 엮어 한 번에 돌립니다."*(09:21~09:25)[=도구들을] *"클라우드 플레어에서 나온 생각인데 호기심 수준이던 게 이제는 놀랄 만큼 쓸모 있어졌다고 합니다."*(09:27~09:30) → [[deferred-tool-context]](도구 정의를 컨텍스트에 싣지 않는 다른 방법)

⚠️ 내레이션의 한 문장이다. Cloudflare의 어느 글 · 제품인지는 캡션에 없고 위키는 확인하지 않았다. 위키의 다른 소스들이 *코드 모드* 를 낱말로 쓴 적은 있으나([[tech-bridge-bm25-agentic-search]] 등) 출처를 Cloudflare로 든 것은 이 편이 처음이다.

## 2026-12-22 — 작은 모델에 걸었다가, 돌아섰다가, 직접 만들었다: Workers AI와 Clef · Clairic ([[tech-bridge-michelle-chen-cloudflare-neolab-system-1]])

Workers AI 그룹 PM [[michelle-chen|Michelle Chen]]의 AI Engineer Code Summit 발표 *Why Cloudflare Became a Neolab* 해설. 한국어 해설(내레이션 전달, 발표 원음의 글자는 캡션에 0 — 발췌 자리 다섯 곳 약 1분 51초 — 영상의 20%가 무캡션).

- 출발점: *"클라우드 플레어의 출발점은 CDN입니다."*(00:40~00:42) *"CDN은 사용자 와의 거리 만큼만 빠르다."*(00:50~00:52) *"2017년에는 서버리스 함수인 워커스를 이어서 상태를 가진 듀러블 오브젝트와 컨테이너를 내놓습니다."*(00:58~01:02)[=Workers · Durable Objects]
- **2023년의 가설**: *"이때 세운 가설이 이 한 줄입니다. 모델은 작아진다."*(01:20~01:22) — *"결과는 정반대였습니다. 75억 파라미터가 최전선이던 모델이 지금은 2조 8천억 개까지 커졌습니다."*(01:33~01:37)
- 선회: *"2026년 3월부터 키미, GLM, 딥시크 같은 조 단위 거대 모델을 서버리스로 서빙하기 시작합니다."*(01:46~01:53)[=Kimi · GLM · DeepSeek]
- **직접 학습**: [[typesafe-ai|TypeSafe]]의 [[jev|Jev]]를 자기 네트워크에 올릴 수 없자 결정 모델 [[clef|Clef]](9월 26~27일 이틀 학습, 10월 1일 출시, Apache 가중치 공개)와 값 추출 모델 [[clairic|Clairic]](3주 뒤)을 만들었다 — *"3주 동안 내놓은 모델이 모두 네 개였다고 하죠."*(05:30~05:31)
- 데모: *"거의 두 배 빠르고 비용은 72% 줄었습니다."*(07:56~07:58) *"LLM 호출은 다섯 번에서 한 번으로, LLM 토큰은 31,000개에서 1,900개로 줄었습니다. 94% 감소입니다."*(08:00~08:05)
- 정리: *"틀린 게 아니라 일렀던 셈이죠."*(08:51)

위에 적힌 Cloudflare(보안 · 인프라 · Glasswing 파트너)에 **모델을 직접 학습해 내놓는 회사** 라는 면이 더해진다. *모델이 작으면 다시 네트워크 거리가 속도를 가른다* 는 대목은 이 선택이 자기 사업 구조(사용자 가까이 흩어진 GPU)에 유리하다는 것을 스스로 밝힌다. ⚠️ 수치는 회사 자신의 측정이고 원본 발표(`cYcYfM9Mvwo`)와 블로그는 위키 미열람.
