---
title: MCP를 스킬의 배포 계층으로 (MCP as Skill Distribution Layer)
type: concept
category: pattern
tags: [mcp, agent-skills, distribution, governance, skills-over-mcp, enterprise-adoption, non-technical-users]
aliases: [skills over MCP, MCP 스킬 배포, 원격 스킬 서버]
related: [model-context-protocol, agent-skills, run-trace-skill-distillation, agent-org-adoption, prompt-injection, agent-governance-layers, deferred-tool-context, mcp-elicitation, connector-skill-plugin-layers]
first-seen: tech-bridge-runlayer-self-improving-skills-mcp
sources: [tech-bridge-runlayer-self-improving-skills-mcp, tech-bridge-matt-pocock-home-repo-pattern, tech-bridge-chase-ai-mcp-2-0-biggest-upgrade, tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to]
created: 2026-10-16
updated: 2026-12-01
---

# MCP를 스킬의 배포 계층으로

**스킬을 각자 로컬에 설치하는 대신 원격 MCP 서버에 두고, 모든 클라이언트가 MCP로 스킬을 검색·수신하게 하는 패턴.** 이렇게 하면 서버가 회사 지식의 source of truth이자 정책을 적용하는 지점이 된다. [[tech-bridge-runlayer-self-improving-skills-mcp]]의 [[rafal-wilinski|Rafal Wilinski]]([[runlayer|Runlayer]]) 발표에서 나왔다.

> *"Skills can be delivering um the knowledge how to do something and tools gives us capabilities. (…) But MCP can be also used as a protocol to deliver the knowledge to deliver the skills. We can use MCP as the distribution layer."* (07:33~07:51)

## 무엇을 푸는가 — 로컬 스킬의 문제 두 가지

| 문제 | en-orig |
|---|---|
| dev-centric | *"they are local first and defcentric[=dev-centric]"*(05:10~05:14) — markdown·JSON·CLI·git. 비개발자는 스킬을 만들지도 나누지도 못한다 |
| 클라이언트 파편화 | *"not every LLM client support skills"*(06:44~06:50) — 마케팅·HR·법무·재무는 *"chat GPT or some other weird LM client"*(07:05~07:09)를 쓴다 |

→ *"MCP as a distribution layer fixes that because it's unified in and works in almost every single client not just developer clients."*(09:03~09:13)

## 구조

- *"you can create a remote MCP server which can become the source of truth across your whole company. Clients can connect to that. They can they can search for the right skills. uh server can enforce the policy and make sure that everyone gets the best version of the skill possible depending on a query and for instance the role that they have assigned."*(07:54~08:14)
- 거버넌스: *"one place to govern and manage what's the knowledge that's getting shared and distributed across your company"*(09:24~09:29)
- 표준화: *"a working group called skills over MCP and while the exact API is not final direction is clear"*(08:28~08:36). *"the official spec is leaning towards MCP resources the support for resources is also mixed. So we are going with tools."*(08:43~08:51)
- 설치 경로의 위험(`npx skills` → *"free prompt injections (…) root permissions and someone else's API key"* 06:04~06:13)을 중앙 서버의 검사로 대체한다 → [[prompt-injection]]

## 이 위키에서의 좌표

- [[tech-bridge-agent-knowledge-four-ways]]: 스킬은 *무엇을 할지*, MCP는 *할 수 있게* 한다. 이 패턴은 여기서 한 걸음 더 나가 **지식 자체도 MCP로 운반한다.**
- [[tech-bridge-ai-native-skills]](QuantumBlack): enablement 층의 *MCP gateway* 와 *skills registry* 를 따로 그린다. 이 패턴은 **둘을 하나로 합친다.**
- [[tech-bridge-tessl-harness-engineering-factory|Tessl]]: 스킬 레지스트리에 사람의 보안·품질 리뷰를 둔다. Runlayer는 자동 검사를 둔다.
- [[deferred-tool-context]] / progressive disclosure: 스킬의 요약만 먼저 보이는 구조(02:17~02:39)를 원격 검색으로 확장한 형태다.

> ⚠️ **Contradiction: MCP는 스킬로 대체되는가.** [[tech-bridge-sdd-full-course|SDD 강좌]]는 "MCP → CLI + 스킬"을 추세로 가르치고, [[tech-bridge-composio-dashboard-is-dead|Composio]]는 스킬을 *"band-aid"* 라고 부른다. Wilinski는 MCP 사망론(*"thank god MCP is finally dead because I'm not interested in dealing with oath"* 07:19~07:23)을 *"everyone missed the point"* 로 기각한다.

## ⚠️ 유보

- 벤더(MCP gateway 보유) 주장이고, 6개월 내부 운영(08:14~08:18)에 대한 측정이 없다.
- skills over MCP 워킹 그룹의 소속·상태는 확인하지 않았다.
- 중앙 서버가 전사에 배포하므로 **잘못된 스킬도 전사로 퍼진다** → [[run-trace-skill-distillation]]의 게이트 문제.

## References

- [[tech-bridge-runlayer-self-improving-skills-mcp]] — first-seen
- [[model-context-protocol]] · [[agent-skills]] · [[prompt-injection]] · [[run-trace-skill-distillation]]

## 어디서부터 배포 인프라인가 — 홈 레포의 상한 (2026-11-16 · [[tech-bridge-matt-pocock-home-repo-pattern]])

[[matt-pocock|Matt Pocock]]의 [[home-repo-pattern|홈 레포 패턴]]은 스킬 배포의 *가벼운 끝* 이다 — 집 저장소 하나에 스킬을 두고 다른 저장소는 경로 한 줄로 가리킨다. 그 글이 스스로 긋는 상한(해설 전달): ~20개 저장소는 포인터 한 줄씩, ~400개는 영역별 파일로 점진적 공개, **수천 개는 스킬을 쓰는 곳이 너무 많아 *스킬 마켓플레이스가 더 맞다*.** 이 페이지의 원격 MCP 배포 · 게이트웨이가 그 마지막 칸에 해당한다(위키의 연결) — 팀 규모와 조직 규모의 경계가 사용자 쪽에서 처음 그어진다.

## 2026-11-27 — 워킹 그룹에서 공개 베타로: 서버가 자기 사용법을 싣는다 ([[tech-bridge-chase-ai-mcp-2-0-biggest-upgrade]])

위 *구조* 절에서 *API는 미확정* 이던 skills over MCP가 [[anthropic|Anthropic]]의 발표 글에 실려 나왔다고 한국어 해설이 전한다(3차 전달 · 발표 글 미열람).

- *"첫 번째는 스킬 오버 MCP입니다."*(02:45) *"이제 MCP 서버가 도구와 함께 스킬을 직접 실어 보냅니다."*(02:49~02:53) *"서버가 클라우드에게 자기 사용법을 가르치는 겁니다."*(02:54~02:56)[=Claude에게]
- 배포의 이점 둘: *"필요할 때만 부르니 컨텍스트를 적게 씁니다."*(03:03~03:05) *"서버가 업데이트되면 스킬도 같이 바뀌어서 사용자가 따로 설치할 것도 없습니다."*(03:07~03:10)
- 상태: *"다만 스킬 오버 MCP는 아직 공개 베타입니다."*(03:25~03:27) *"클라우드와 클라우드 코드의 프로, 맥스, 울트라 요금제에서는 기본으로 켜져 있습니다."*(03:27~03:31)[=Claude와 Claude Code]
- 데모(GitHub MCP): 슬래시 명령에 스킬이 뜬다 — *"이슈 작성, 릴리스 준비, 코드 베이스 탐색. 원래 MCP 서버에는 없던 것들입니다."*(06:36~06:40)

위키의 읽기: **운반되는 스킬의 주인이 다르다.** Runlayer의 패턴은 *회사* 가 자기 스킬을 원격 서버에 모아 전사에 나눠 주는 것이고(source of truth · 역할별 정책), 이 편이 전하는 것은 *서버 제공자*(Shopify · HubSpot · Atlassian · GitHub)가 자기 서버의 사용법을 함께 싣는 것이다. 첫째 구멍(*"우리 팀은 이 일을 이런 순서로 한다는 요령은 담을 곳이 없었습니다."*(01:49~01:53))을 해설은 이것으로 막았다고 하지만, *우리 팀의* 요령은 벤더가 실어 보내는 스킬에 들어 있지 않다 — 그 자리는 여전히 Runlayer식 배포나 로컬 스킬의 몫이다. ⚠️ 규격이 resources 쪽인지 tools 쪽인지(위 10-13의 쟁점)는 이 편에 없다.

## 2026-12-01 — 둘째 해설: 회사의 절차도 같은 길로, 그리고 변경 기록이 남지 않는 지시 ([[tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to]])

[[rob-shocks|Rob Shocks]]의 영상을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발췌 자리 여섯 곳 약 2분 4초 — 영상의 24%가 무캡션. 원본 영상 · Anthropic 글 · 문서는 미열람).

**무엇이 풀렸나.** 지금까지는 도구와 스킬의 배포 경로가 달랐다 — *"회사는 MCP 서버를 주고 스킬 파일은 사용자가 깃허브에서 찾아 복사해 넣어야 했습니다."*(02:28~02:32) 이제는 *"스킬은 서버와 함께 업데이트되고 클로드는 필요할 때만 스킬을 불러옵니다."*(03:01~03:05)[=Claude는] (Anthropic 원문의 내용이라고 내레이션이 전한다.) Claude Code에서는 *"서버에서 온 스킬은 서버 이름 콜론 스킬 이름으로 슬래시 메뉴에 뜹니다."*(01:51~01:55)

**위 11-27 절의 물음에 대한 답.** 그 절은 벤더가 싣는 사용법에 *우리 팀의* 요령은 없다고 적었다. 이 편은 같은 장치를 회사 쪽이 쓰는 경우를 따로 든다.

- *"배포 방법, 기획서 쓰는 법, 환불 처리 같은 팀의 진짜 절차를 사내 MCP 서버의 스킬로 둘 수 있습니다."*(06:31~06:36)
- *"서버에서 한번 고치면 팀원 모두가 어떤 AI를 쓰든 새 절차를 받습니다."*(06:37~06:41)
- *"롭은 팀이 매주 되풀이하는 일 하나를 골라 첫 사내 서버와 스킬로 만들어 보라고 제안합니다."*(06:42~06:46)

위 *구조* 절의 Runlayer 패턴(전사 스킬의 source of truth)이 Anthropic 쪽 기능 위에서 다시 말해진 셈이다. ⚠️ 역할별 정책 같은 Runlayer의 세부는 이 편에 없다.

**형식 전쟁을 비켜 간다.** *"스킬 롭 MCP는 이 싸움을 비켜 갑니다. 폴더 형식을 맞추는 대신 스킬을 서버에서 선을 타고 바로 보내니까요."*(05:34~05:39)[=Skills over MCP는] → [[connector-skill-plugin-layers]]

**⚠️ 유보 절에 더할 것 — 지시의 변경 기록.** *"원격 서버가 이제 내 AI가 따를 지시를 보냅니다. 회사 쪽에서 지시를 받아도 내 저장소에는 확인할 변경 기록이 남지 않습니다."*(06:52~06:58) 서버를 고치면 스킬이 따라 바뀐다는 이 패턴의 장점이 그대로 위험이다. 해설이 든 장치는 넷이다: 위험한 작업 전의 확인([[mcp-elicitation]] — ASR은 *릴리스 스테이션*, 판독 추정) · 셸 명령을 불러오는 순간 거부할 수 있는 훅 · *"관리자는 서버를 한 번에 승인할 수 있습니다."*(07:12~07:14) · *"클라우드 코드 문서를 보면 자동 모드가 아닐 때는 서버 스킬을 처음 쓸 때 이 버전을 허용할지 묻고 서버가 스킬을 바꾸면 다시 묻습니다."*(07:15~07:22)[=Claude Code 문서] 전부 쓰는 순간의 문턱이고, 바뀐 내용을 나중에 대조할 기록은 열거에 없다(위키의 읽기). 맺음도 그쪽이다: *"편한 만큼 누가 언제 그 지시를 바꾸는지도 봐야 합니다."*(08:18~08:19) *"롭의 결론도 그렇습니다. 팀 전체에 풀기 전에 먼저 혼자 충분히 시험해 보라는 겁니다."*(08:21~08:25)

⚠️ Rob이 걱정하게 된 *겪은 일*(07:30~07:47)은 무캡션이라 사례는 적지 못했다.
