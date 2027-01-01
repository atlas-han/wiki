---
title: Claude Duet
type: entity
category: product
tags: [anthropic, claude, proactive-assistant, always-on-agents, personal-agent, approval-gate, secondhand-claims]
aliases: [Duet, 클로드 듀엣]
links: []
sources: [tech-bridge-claude-duet-proactive-assistant, tech-bridge-pickle-korea-us-ai-assistant-apps, tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]
created: 2026-10-24
updated: 2027-01-01
---

# Claude Duet

[[anthropic|Anthropic]]의 **선제형(proactive) 개인 비서**. 사용자가 묻기 전에 연결한 앱에서 지금 봐야 할 일을 골라 아침 요약·알림을 보내고, 답장이나 업무 초안을 준비한다. 이 위키에는 [[tech-bridge-claude-duet-proactive-assistant]](2026-10-23 업로드 해설)로 처음 들어왔다.

> ⚠️ **모든 서술이 2차다** — Tech Bridge 해설(개발사 소개·공식 도움말·리뷰를 전언)과 화자 미상 발췌. 공식 자료를 확인하지 않았다.

## 위키에서 알려진 사실

| 항목 | 내용 | 근거 |
|---|---|---|
| 판단 모델 | *"op 5.5 … a model that's going to decide what needs [?] with you first"* → [[claude-opus-5-5]] (판독) | 발췌 ① |
| 실행 위치 | 클라우드 컴퓨터 — 기기를 꺼도 계속 | 해설 02:13~02:21 |
| 확인 주기 | 연결 계정을 *"every few hours instead of non-stop"* — 쉬지 않으면 한도를 빨리 소진 | 발췌 ④ |
| 승인 게이트 | 메시지 보내기 · 결제 · 문서 서명 · 삭제 전에 할 일을 보여 주고 승인 대기 | 발췌 ④ · 해설 |
| 승인 불가 | 주식 거래 · 계좌 간 송금 | 해설 03:14~03:17 |
| 비밀 | 비밀번호·로그인 토큰을 직접 보지 않음, 카드 번호·신분증 등 공유 거부 검사 | 발췌 ⑤ |
| 이어 쓰기 | 기존 Claude의 기억·스킬·연결 앱, 주제별 채널 | 해설(공식 도움말 전언) |
| 한도 | 기존 Claude와 사용량 한도 공유, 정기 확인도 사용량을 씀 | 챕터명 · 해설 04:20~04:34 |
| 제공 범위 | 미국 유료 요금제 대기 명단 시험 버전 | 해설 05:44~05:50 |

- 초기 사례(발췌 ②, 개발사 소개): *Boris*가 산책 중 할 일 목록을 Duet과 말로 정리, 부동산 중개인의 잘못된 날짜 일정을 묻지 않아도 짚어 줌.
- 초기 리뷰(해설 전언): 선제 알림이 아쉬웠다 — 알림 설정 탓일 수 있다는 유보 포함.

## 위키에서의 좌표

- 같은 범주: [[grokbot]] · [[openai-dots]] · [[muse]] → 구조는 [[always-on-agent-architecture]]
- 승인 설계: [[action-reversibility]] · [[no-silent-write]]
- 주의: [[agent-attention-management]]

## References

- [[tech-bridge-claude-duet-proactive-assistant]] · [[anthropic]] · [[claude-opus-5-5]] · [[claude-code]]

## 2026-12-30 — 한국 주간 이용자 6위, 여섯 앱 중 혼자 줄었다 ([[tech-bridge-pickle-korea-us-ai-assistant-apps]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 숫자는 설명란의 기사와 조사 원문을 열어 대조했다.

- 12-21~27 한국 주간 이용자 315,455명, 조사한 비서 앱 6종 중 6위다. 전주보다 9.6% 줄었고 나머지 다섯은 모두 늘었다(와이즈앱 · 리테일 추정, 연합뉴스).
- 해설은 *"약 32만 명이 썼어요."*(03:51~03:54)라고만 하고 감소는 말하지 않는다. ko ASR은 이름을 *클로바더블* 로 적었다.
- ⚠️ 모바일 앱만 센 값이다. 웹이나 데스크톱에서 쓰는 사람은 들어 있지 않을 수 있다.

## 2027-01-01 — 제품 책임자가 직접 쓰는 법, 그리고 정식 출시 ([[tech-bridge-karan-ahuja-ten-ways-i-use-claude-duet]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Peter Yang 영상의 영어 자동 자막). ⚠️ 제품 책임자의 자기 진술이고 잰 값은 없다.

신원이 확인된 내부 사람의 진술은 이 페이지에서 처음이다. 제품 책임자 [[karan-ahuja|Karan Ahuja]](신규)가 화면을 보이며 말했다.

- **제공 범위가 바뀌었다**: 위 표의 *미국 유료 요금제 대기 명단* 은 10월의 상태다. 12월에 정식 출시했다: *"So we launched in 150 countries"*(원본 05:35~05:37)
- **구조**: everything 채널의 비서실장 에이전트 하나가 중심이고, 일마다 채널을 나눈다. 중심은 다른 채널의 일도 안다.
- **보내기**: 기본값은 초안까지다. *"By default, Claude Duet will never send anything on on your behalf."*(원본 26:40~26:43) 사용자가 정해 둔 규칙이 있으면 따른다. 위 표의 승인 게이트와 맞는다.
- **연결**: 커넥터와 플러그인 15,000개(원본). 몇 시간마다 스스로 깨어나 살핀다.
- **Claude Projects와의 구분**: 깊이 팔 때는 Projects, 여럿을 엮을 때는 Duet. 합칠지는 정하지 않았다(원본).
- **아직 안 되는 것**: 채널에 동료나 가족을 함께 들이는 일. 식당 열두 곳의 사장이 요청했고, 다음에 다루겠다고 한다(원본).
