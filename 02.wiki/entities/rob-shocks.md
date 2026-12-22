---
title: Rob Shocks
type: entity
category: person
tags: [creator, grokbot, claude-code, cursor, software-factory, orchestration]
aliases: [Rob Shocks, 롭 쇼크스]
links: []
sources: [tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-rob-shocks-orca-review-vs-records, tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to, tech-bridge-rob-shocks-how-hackers-get-into-your-app]
created: 2026-11-03
updated: 2026-12-22
---

# Rob Shocks

AI 코딩 워크플로를 다루는 영어 해설 영상 제작자. 이 위키에는 [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]](2026-11-02 업로드)로 처음 등장한다. 그 영상에서 [[grokbot|GrokBot]]을 코딩하지 않는 **매니저**로 두고 코드 작성은 [[claude-code|Claude Code]] · [[cursor-cloud|Cursor Cloud]] agents에 넘기는 자기 구성을 보여 준다.

## 귀속의 근거

- **이름은 설명란에만 있다** — *"Rob Shocks가 Claude Code와 클라우드 코딩 에이전트에 일을 맡기고 결과를 검증하는 구성을 소개합니다"*. 발화와 info.json `tags`에는 이름이 없다. 원본 채널명과 원본 링크도 없다.
- 발화로 확인되는 것은 **1인칭 채널 화법**뿐이다: *"for my own factory, I have bots set up for each area of my company"*(07:00~07:05), *"I use very same setup for this channel"*(08:48~08:52), *"You can also see that in my last video."*(06:30~06:33).
- 목소리 동일성은 확인하지 않았다.

## 위키에서 알려진 것 (자기 진술)

- 메인 에이전트 이름은 **Chief**이고 봇끼리 그룹 채팅을 한다. 봇마다 연결 권한을 좁게 둔다(07:13~07:25).
- 실행 환경은 Mac의 컨테이너, VPS, 별도 PC다. Claude Code는 headless로, 모델을 지정해 띄운다(02:46~02:53 · 08:42~08:48).
- 채널 영상의 화면 자료도 같은 구성으로 만든다. *"when I'm having Opus 5.5 helping with visuals"*(08:50~08:53) → [[claude-opus-5-5]]
- 백로그는 Notion에 두고, RICE 점수와 blast radius 점수로 분류한다(09:27~09:50).
- 태도: GrokBot이 자격 증명을 저장하는 것, 메모리와 스킬이 보이지 않는 것이 불편하다고 말한다(07:26~07:41). 그래도 *"experiment on the edge of what's possible just so I can share it with you guys"*(07:48~07:50).
- 다른 사람의 사례를 많이 옮긴다. [[lauren-tan|Lauren Tan]](두 번), Anthropic, Alan Wells, Theo, Docker 등이 그 예다. 출처는 대부분 말하지 않는다.

## 미해결 — 이 위키의 화자 미상 두 편과 같은 사람인가

자기 언급 두 개가 이 위키에 이미 있는 영상의 주제와 겹친다.

| 발화 | 겹치는 위키 소스 | 그 소스의 화자 기록 |
|---|---|---|
| *"I covered a lot of that in Entropic's SDLC in a video while back"*(00:34~00:38) | [[tech-bridge-ai-native-sdlc]](09-04, Anthropic AI-Native SDLC 해설) | [[switch-dimension|Switch Dimension]] 강사, 이름 없음 |
| *"some of her skills we covered on Pystack in another video previously"*(03:31~03:34) | [[tech-bridge-pstack-third-party-review]](09-13) | [[molten-base|Molten Base]] 제작자, 이름 없음, 강의 운영, *"Theo"* 를 언급 |

> ⚠️ **같은 사람일 가능성만 있다.** 주제가 겹친다는 것 말고 다른 근거는 없다. Switch Dimension의 저장소 이름 `molten-os-core`와 Molten Base는 이름이 비슷하지만, 이것도 같은 사람이라는 증거는 아니다. 같은 주제를 다룬 다른 영상일 수도 있다. 이 위키는 두 페이지의 화자 기록을 고치지 않는다.

## References

- [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]] · [[manager-bot-coding-agent-split]] · [[grokbot]] · [[lauren-tan]]

## 2026-11-18 — 두 번째 소스: Orca 리뷰, 그리고 처음 발화된 이름 ([[tech-bridge-rob-shocks-orca-review-vs-records]])

Tech Bridge가 그의 리뷰 영상(설명란 원본 링크 `73DrNNvEKH0`, 위키 미열람)을 공식 기록과 맞춰 본다. **위 *귀속의 근거* 가 달라진다** — 이번에는 내레이션이 이름을 말한다: *"리뷰한 사람은 롭 쇼크스입니다. 에이전트 개발 환경을 두루 써보고 영상으로 남겨온 유튜버입니다."*(00:59~01:02) 설명란 · tags · 원본 링크도 있다.

- 주장(해설이 받아 말한 것): [[claude-code|Claude Code]]를 돌리는 기본 도구를 [[orca|Orca]]로 바꿨다. 두 달 전에는 모자랐던 도구가 지금은 기본값이 됐다.
- 해설의 대조 결과: 채팅 모드를 *새 기능* 이라 한 것은 기록과 다르다(릴리스 기록에 6월 말부터) · 브라우저 확장과 비밀번호 대목은 날짜가 맞다(11월 5일 · 13일 릴리스, 리뷰는 그 하루 뒤) · *지연이 사라졌다* 는 표현은 *"쇼크스의 말처럼 지연이 사라진 건 아닙니다. 타자를 칠 때 느껴지지 않을 뿐입니다."*(06:05~06:08) 로 고쳐진다.
- ⚠️ **그의 원음 발췌 여덟 곳은 전부 무캡션** 이라 본인 발화는 인용할 수 없다. 영어 더빙 ASR은 이름을 *Rob Shouksmith* 로 적는다 — 근거로 쓰지 않는다.
- 11-03 편의 *매니저 봇 + 코딩 에이전트* 구성과 이 리뷰의 관계(같은 작업대 위에서 도는지)는 말하지 않는다.

## 2026-12-01 — 셋째 소스: Skills over MCP, 걱정하는 쪽에 선 리뷰어 ([[tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to]])

Tech Bridge가 그의 영상(설명란 원본 링크 `eQparZNB1g4`, 위키 미열람)을 Anthropic 글 · 문서와 함께 옮긴다. 이름은 내레이션 · 제목 · 설명란 · tags에 다 있다: *"실제로 어떻게 보이는지 롭 쇼크스의 데모를 보겠습니다. 가짜 회사 에크미의 MCP 서버입니다."*(01:12~01:16)[=Rob Shocks · Acme]

- **구분**: *"롭의 설명은 짧습니다. 도구는 AI에게 무엇을 할 수 있는지 알려주고 스킬은 그걸 어떻게 잘하는지 알려줍니다."*(02:06~02:11)
- **꼽는 효과 셋**: *"롭이 꽂는 효과는 셋입니다. AI는 토큰을 덜 쓰고 일을 더 빨리 끝냅니다."*(03:21~03:25)[=꼽는] *"회사는 AI가 문제를 미리 정해둔 길대로 풀게 할 수 있습니다. 이른 바 해피 패스입니다."*(03:25~03:30)
- **MCP 사망론에 대해**: *"롭도 그 불만은 맞았다고 인정합니다. 모든 도구 설명을 맥락에 쏟아부으면 지저분하고 AI가 헷갈리기도 했으니까요."*(03:38~03:44) — 불만을 인정한 뒤 바뀐 것 셋(코드 모드 · 점진적 공개 · 툴 서치)을 든다.
- **틀**: *"커넥터는 AI에게 손을 주고 스킬은 그 손을 쓰는 요령을 줍니다."*(04:42~04:44) *"플러그인은 둘을 묶어 회사가 찾고 설치하고 관리하게 해주는 배포층입니다."*(04:46~04:50) → [[connector-skill-plugin-layers]]
- **유보 둘**: 앱스토어라는 말에 — *"하지만 롭은 아직 이르다고 선을 긋습니다. 수익 배분도, 등록 조건도, 인증 절차도 공개된 게 없습니다."*(05:00~05:05) 형식에 — *"롭이 가장 짜증난다고 한 부분이 있습니다. AI마다 플러그인 형식이 다르다는 겁니다."*(05:10~05:14)
- **조언**: 소프트웨어 회사에 *"사이드바에 챗봇을 또 붙이느라 몇 달을 쓰지 말라는 게 롭의 조언입니다."*(06:01~06:04), 사내 개발자에 *"롭은 팀이 매주 되풀이하는 일 하나를 골라 첫 사내 서버와 스킬로 만들어 보라고 제안합니다."*(06:42~06:46), 관리자에 *"셋째는 관리자. 롭은 여기서만큼은 건강한 의심이 필요하다고 말합니다."*(06:47~06:50)
- **맺음**: *"롭의 결론도 그렇습니다. 팀 전체에 풀기 전에 먼저 혼자 충분히 시험해 보라는 겁니다."*(08:21~08:25)

위 11-18 절에서는 Tech Bridge가 그의 리뷰를 공식 기록과 맞춰 고쳤다. 이 편에서는 그가 떠도는 말(*앱스토어* · *만 개*)을 고치고 새 기능에 *건강한 의심* 을 거는 쪽이다 — 두 편 모두 내레이션 전달이라 그의 어조를 직접 견줄 수는 없다.

- ⚠️ **그의 원음은 이번에도 한 마디도 캡션에 없다**(발췌 자리 여섯 곳 약 2분 4초 — 영상의 24% 무캡션). 영어 더빙 ASR은 이름을 *Rob Shockley* 로 적는다(11-18 편의 더빙은 *Rob Shouksmith* 였다) — 근거로 쓰지 않는다.
- ⚠️ **걱정의 근거가 비어 있다**: *"그래도 롭은 걱정된다고 합니다. 앞으로는 더 많은 검사가 필요할 거라고요. 그가 겪은 일 때문입니다."*(07:23~07:26) 그 일이 나오는 자리(07:30~07:47)가 무캡션이다. 설명란이 그의 말로 적은 *"사용자의 AI가 쓸 MCP 서버와 스킬을 만들라"* 도 캡션에는 없다(06:07~06:29 무캡션).

## 2026-12-22 — 넷째 소스: 앱을 집 한 채에 빗댄 보안 아홉 문 ([[tech-bridge-rob-shocks-how-hackers-get-into-your-app]])

한국어 해설(내레이션 전달, 원본 영상의 소리는 캡션에 0 — 발췌 자리로 보이는 여덟 곳 약 3분 5초 — 영상의 32%가 무캡션). 원본은 *How Hackers Will Get Into Your App (And Tools to Stop Them)*(`TpQQXLCioDg`, 위키 미열람) — 이름은 이번에도 설명란과 내레이션에만 있다.

- 소개: *"영상을 만든 롭쇼크스는 앱을 집 한 채에 빗댑니다."*(00:31~00:34)[=Rob Shocks] *"문마다 실제로 있었던 사고 하나와 막는 도구 하나를 짝지어 보여 줍니다."*(00:42~00:46)
- 결론: *"해커가 에이전트로 구멍을 찾는다면 나도 같은 에이전트로 먼저 찾으면 됩니다."*(07:43~07:48)
- 점검 3단계(Gitleaks로 기록 전체 · 머지 전 편집기의 보안 리뷰 · Cloudflare 보안 감사 스킬)와 경계: *"단 이런 도구는 내 앱이나 정검 허가를 받은 대상에만 씁니다."*(08:44~08:47)[=점검]
- 맺음: *"키는 지운 걸로 끝내지 말고 기록까지 뒤지고 검사는 화면이 아니라 서버에서 하고 점검은 에이전트에게 맡기되 이유는 내가 이해하는 겁니다."*(09:18~09:25)

앞선 Skills over MCP 편에서 *걱정하는 쪽* 에 섰던 것과 같은 방향이다 — 이번엔 걱정을 문 아홉 개의 점검표로 만들었다. 새 개념 [[row-level-security]]가 이 편에서 나왔다. ⚠️ 본인의 영어 문장은 캡션에 한 글자도 없다.
