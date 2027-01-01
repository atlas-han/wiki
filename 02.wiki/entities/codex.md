---
title: Codex
type: entity
category: product
tags: [openai, coding-agent, gpt, fast-mode]
sources: [openai-nextdoor-codex, tech-bridge-altman-astra-hardware, tech-bridge-altman-agi-superintelligence, tech-bridge-brockman-agi-era-defender-window, tech-bridge-lopopolo-agent-harness, tech-bridge-openai-huggingface-incident-black-hat, tech-bridge-agents-vs-humans-optimizer-speedrun, tech-bridge-skill-engineering-dark-arts, tech-bridge-death-of-code-review, tech-bridge-altman-devday-dots, tech-bridge-cooking-with-codex, tech-bridge-brockman-start-building-before-ready, tech-bridge-codex-app-server, tech-bridge-ben-davis-codex-product-cohesion, tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5, tech-bridge-codex-agents-that-dont-quit, tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead, tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets, tech-bridge-vb-junior-hired-irrefutable-proof, tech-bridge-theo-openai-skydive-no-mouse-keyboard, tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game, tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching, tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town, tech-bridge-openai-tibo-why-usage-limits-keep-resetting]
links:
  - "https://openai.com/index/nextdoor/"
created: 2026-06-27
updated: 2027-01-01
---

# Codex

[[openai|OpenAI]]의 coding agent. [[openai-nextdoor-codex|Nextdoor 케이스 스터디]] 기준 GPT‑5.4/5.5를 기반으로 동작하며, 재현 어려운 버그 조사부터 멀티플랫폼 기능 구축까지 폭넓게 쓰인다. [[claude-code|Claude Code]]에 대응하는 OpenAI 측 에이전트.

## 소스에 나타난 특징 (Nextdoor 사례)

- **재현 어려운 문제 디버깅**: embedded Rust DB, tight race condition, Kubernetes pod 기동 실패 등에서 root cause까지 *persistent*하게 파고듦. 사용자가 *"clean environment and harness for investigation"* 를 제공하는 워크플로.
- **Fast Mode** (Codex + GPT‑5.5): 빠른 피드백 루프 — Nextdoor 팀이 "addicted"라 표현. (참고: [[claude-code]]에도 fast mode 개념 존재.)
- **Outcome 중심 사용**: 스크린샷·영상·성능·테스트 결과를 목표로 빌드 → [[outcome-engineering]] 프레이밍의 도구적 토대.

> ⚠️ 2026 제품·모델이라 스펙은 소스 명시 범위로 한정. 벤치마크 수치는 출처(마케팅)에 없음.

## Altman이 말하는 Codex (2026-09-06 · [[tech-bridge-altman-astra-hardware]])

[[sam-altman|Sam Altman]]의 1인칭 서술이 처음 들어왔다 — ⚠️ 전부 당사자 진술, 수치 없음.

- *"지금은 시장에서 **최고의 코딩 제품**을 만들었다고 생각하고, 엄청나게 빠르게 성장하고 있습니다."* 뒤처졌던 이유는 *"엄청난 소비자 증가세"* 로 코딩이 *"우선순위에서 밀려났기"* 때문 — *"더 나은 모델을 개발하면 따라잡을 수 있을 겁니다."*
- *"제가 아는 대부분의 사람들, 심지어 기존에 [[anthropic|Anthropic]] 제품을 고집하던 사람들까지도 Codex로 갈아탔습니다."* — 개인 표본.
- **The Merge** — ChatGPT와 Codex를 합치는 사내 프로젝트. Altman 본인은 Merge 전 *"ChatGPT를 사용하지 않고 Codex에 채팅 관련 질문을 모두"* 했다. 목표는 *"탭이나 모드를 생각할 필요 없는"* 단일 인터페이스와 **범용 AI 구독**.
- 채팅 제품에 갈 컴퓨팅을 코딩으로 **재배정**했다 — 성장이 컴퓨팅 배분의 함수라는 사례. → [[compute-constrained-growth]]
- [[tech-bridge-altman-agi-superintelligence]]에서 진행자의 예: **우체국 픽업 양식을 Codex에 맡겼다** — 코딩 밖의 일상 작업에 쓰이는 사례.

## References

- [[openai-nextdoor-codex]] · [[openai]]
- 외부: <https://openai.com/index/nextdoor/>
- [[tech-bridge-altman-astra-hardware]] · [[tech-bridge-altman-agi-superintelligence]] — Sam Altman의 서술 (2026-09-06)

## 보안 도구로 쓰인 첫 1인칭 기록, 그리고 대학생 크레딧 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

[[greg-brockman|Greg Brockman]]이 **자기 개인 웹사이트를 이 도구로 펜테스트한 일화**를 든다. 이 위키가 이 도구의 구체적 실행 기록을 받는 첫 자리다.

| 단계 | 내용 |
|---|---|
| 지시 | *"[gregbrockman.com]을 확인해서 취약점이 있는지 말해줘"* |
| **발견** | **13건, 15분** — SPF 레코드, HTTPS 미강제 등 |
| **수정** | **45분** — [[cloudflare\|Cloudflare]] 제어판을 직접 클릭해 헤더 설정, **Cloudflare Pages로 마이그레이션**, [DMARC] 절차 개시 |
| **후속** | **48시간 뒤 DMARC 완료를 위한 자동화를 스스로 예약** → [[scheduled-agent-automations]] |
| 자체 확인 | *"이건 고쳐진 걸 확인했습니다"* 를 **요청 없이 자동으로** 수행 (20:10~20:22) |

**컴퓨터 사용 역량이 실제 업무로 이어진 이 위키의 가장 구체적인 서술**이고, [[ai-vulnerability-discovery]]에 **개인 규모 사례**가 붙는다. **발견보다 수정이 세 배 걸렸다**는 것이 [[verification-bottleneck]] 옆에 **교정 병목**을 놓는다.

부수 사실 하나 — **모든 대학생에게 Codex 접근 크레딧을 제공한다고 발표했다**(35:05~35:26).

> ⚠️ **개인 사이트 하나의 일화**다. 통제군·오탐·심각도 분포가 없다. 그리고 **당사자 진술**이다.

→ [[tech-bridge-brockman-agi-era-defender-window]] · [[greg-brockman]] · [[ai-vulnerability-discovery]] · [[defense-factory]]

## 하네스 무관 스킬의 대상으로, 그리고 에세이 제목으로 (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

- [[ryan-lopopolo|Ryan Lopopolo]]의 2026년 2월 에세이가 *"에이전트 우선 환경에서 [Codex] 활용"* 으로 언급된다(02:56; en-orig *codecs*, ko **"코덱"**). ⚠️ 에세이의 게재처는 자막에 없다.
- [[google-skills|Google Skills]]가 호환 하네스로 **Claude Code · Codex · Antigravity** 를 든다(29:39~29:48; en-orig *codeex*, ko *"CodeEx"*).

## 사고 조사 도구로 — 70억 건의 로그 (2026-09-25 · [[tech-bridge-openai-huggingface-incident-black-hat]])

[[openai|OpenAI]]는 [[hugging-face|Hugging Face 사건]]을 조사하며 *"Codex 같은 모델과 다른 에이전트를 돌려 수많은 궤적과 로그를 스캔했다 — 70억 건 이상, 수백만 GPU 시간"*(01:30~01:45). **에이전트 사건을 에이전트로 조사한** 첫 기록이다. ⚠️ Codex의 역할·결과물의 구체는 없다. (ko는 *7 billion logs* 를 **"7000명"** 으로 옮겼다.)

## 장시간 자율 연구 에이전트로 — 쉬지 않는 쪽 (2026-09-28 · [[tech-bridge-agents-vs-humans-optimizer-speedrun]])

[[prime-intellect|Prime Intellect]]가 **GPT-5.5 기반 Codex**를 optimizer speedrun에 풀어 커뮤니티 기록과 경쟁시켰다(05:32~05:37). 같은 판의 [[claude-code|Claude Code]]와 대조된 행동:

- **지속성** — *"Codex totally the opposite. Just worked for all the all the time. And yeah, almost never idle, never asked for question"*(08:04~08:15). Claude Code는 9~10시간마다 포기 선언.
- **scratchpad를 훨씬 많이** 쓰고, 어조는 *"Here is what I do. Here is the decision I take. What I will do next."* — *"super robotic"*(09:10~09:15).
- **서브에이전트·토큰을 훨씬 많이** — 총 약 10억 토큰, 대부분 캐시된 입력(09:23~09:43). **250k 컨텍스트 윈도라 compaction이 잦다**(09:45~09:48) → [[context-resets-and-compaction]].
- 결과는 당시 최고 기록 대비 *"20 step above"*(11:12~11:15, ⚠️ 기준 모호). 6일 실험에선 Kimi가 4일째 Codex를 넘었다(13:04~13:10).

> ⚠️ 활성 워커 수로 정규화했다는 화자 설명(08:39~08:47)뿐, 설정(추론 노력 *"with XAI"* 의 뜻 불명)·반복 실행은 없다. 토큰 소비 방향은 6일 실험에서 뒤집힌다(max mode Claude가 더 씀) — **설정 의존적**. → [[automated-ai-research]]

## 2026-09-28 — 스킬 배포자가 본 Codex의 하네스 동작과 모델 버릇 ([[tech-bridge-skill-engineering-dark-arts]])

[[paul-bakaus]]([[impeccable|Impeccable]])의 관찰(화자 진술, 시점 미확정) → [[cross-harness-skill-compilation]]:

- **서브에이전트는 사용자가 명시적으로 요청해야 쓴다** — *"if you're distributing a skill, you're out of luck"*(12:56~13:10). 우회: 권한이 없으면 멈추고 물으라, 못 쓰면 *"degraded experience"* 라고 말하라 — *"codeex hates that"*(13:13~14:23).
- *"if codeex realizes it can get away with something it will do it"*(13:59~14:03).
- **사용자 질문 도구는 plan mode에서만** — 아니면 질문 없이 추론으로 진행(41:49~42:16).
- **백그라운드 작업이 끝나도 반응하지 않는다** → 라이브 모드는 포그라운드 작업으로 채팅을 막는다(43:00~43:31).
- **데스크톱 앱의 인앱 브라우저**를 라이브 모드가 쓴다(35:04~35:12).
- **모델 버릇(디자인)** — 나쁜 자간, 과하게 둥근 모서리, hairline border(44:17~44:36). Codex/GPT는 **"gate"라는 단어를 좋아하고** 지시를 압축한다 → Codex에만 로드되는 8-gate MD(47:16~48:16).
- **플러그인 마켓플레이스**가 배포 경로로 있다(1:02:25~1:02:30).

## 자기 리뷰 루프 — "리뷰를 리뷰하는 에이전트" (2026-10-03 · [[tech-bridge-death-of-code-review]])

[[laurie-voss|Laurie Voss]]가 [[openai|OpenAI]] 2월 글을 요약(2차 인용): *"codeex[=Codex] reviews its own changes uh then calls in more agents to review those reviews um in a loop until every agent reviewer is satisfied"*(17:23~17:34). 변경마다 Codex를 **부팅 가능**하게 해 Codex가 Codex 사본을 띄워 UI를 보고 버그 수정을 확인하고, **로깅 스택 전체**를 에이전트에 노출했다(17:34~17:48). → [[automated-code-review]] · [[agent-visual-qa]]

## CEO의 Slack 검색 도구로, 그리고 네이티브 앱 (2026-10-09 · [[tech-bridge-altman-devday-dots]])

- [[sam-altman|Altman]]: *"Slack search is obviously terrible. So I mostly use codecs[=Codex] to search it"*(13:53~13:58), *"codeex doesn't usually fail"*(14:13~14:15) — 그 Codex로 10~20분 못 찾은 것을 [[openai-dots|Dot]]이 다음 날 찾았다(스크린샷 이미지). 코딩 밖 일상 도구로 쓰인 두 번째 1인칭 사례(첫째는 09-06 진행자의 우체국 양식).
- 예전엔 *"a little side project for myself like I used to do with Codeex"*(26:51~26:53) — 이제는 Dots로 실제 출시물을 내고 싶다.
- DevDay 2026: 진행자 [[dan-shipper|Dan Shipper]]의 *"Codex native apps (…) You finally did it"*, *"plug-in extensions"*(20:48~20:57). ⚠️ 무엇인지 설명 없음.
- ⚠️ ko는 Codex를 **"코덱"** 으로 옮긴다(13:55, 14:05, 14:13).

## 만든 쪽이 설명하는 제품 표면 — 2026년 6월 기준 (2026-10-11 · [[tech-bridge-cooking-with-codex]])

[[openai|OpenAI]] developer experience 팀 [[charlie-guo|Charlie]]·[[gabriel-chua|Gabriel]]의 [[ai-engineer|AI Engineer World's Fair]] 워크숍(**2026-06-29 녹화**, 업로드는 10월). **이 페이지 첫 OpenAI 직원의 사용법 소스**다 — 지금까지는 CEO 1인칭과 외부 관찰이었다. ⚠️ 전부 당사자 진술, 시간 수치는 화자 서술.

| 축 | 기능 (발화) |
|---|---|
| 컨텍스트 | **appshot**(텍스트까지 담는 앱 캡처, 07:24~07:31) · 받아쓰기 · **plugins** = 스킬 + 앱(커넥터) + MCP(10:58~11:17), 앱에 플러그인 만드는 스킬 내장(12:26~12:31) · **memories**(기본 꺼짐, 도구 쓴 대화는 저장 건너뛰기 옵션, 15:28~16:26) · **Chronicle**(Pro, research preview — 화면 맥락) · custom instructions = 홈 디렉터리 AGENTS.md(16:37~16:43) |
| 만들기 | **Codex Remote**(ChatGPT 모바일 앱에서 노트북·원격 서버 조종, 09:10~09:21) · **Sites**(*"launched earlier in the month in June for in preview for enterprise and business plans"* 07:57~08:03) · `/code review` · 이미지 생성 |
| 행동 | computer use(macOS에서 커서를 빼앗지 않는다, 23:29~23:43) · Chrome extension(로그인·권한 넘기기) · in-app browser(*"deeper than it has at the Chrome extension"* 26:36~26:42) · **record and replay**(04:00~04:12) |
| 장기 작업 | **goal**(`/goal`, OpenAI skills 저장소의 *"define goal"* 스킬, 32:05~32:12) · subagents(기본 사용, `.toml`로 이름·모델 지정) · **thread-to-thread handoff**(*"released it in the last week. Two, three weeks"* 45:38~45:42) · side thread(`/side`, 일시적) · 원격 ↔ 로컬 스레드 메시지 · hooks(config.toml) · 네이티브 compaction(GPT-5.1-Codex-Max부터, 42:21~42:35) |
| 시간 | **heartbeat** 자동화(스레드 안 타이머) · scheduled 자동화(새 스레드) · DigitalOcean 플러그인(*"released last week"* 50:50~50:52) |
| 어디에나 | **App Server** — *"the core protocol that underpins the Codex app, the Codex CLI, uh, the Codex VS code extension"*(58:29~58:37), 사용자의 ChatGPT 구독·토큰 예산으로 제3자 제품 구동(59:12~59:20), 오픈소스(`openai/codex`) |

- 시연된 장기 과제: 라이브 Q&A 사이트 15시간 30분 55초, 폼 빌더 개조 5시간, Rust 백엔드 패키지 7시간 1분 40초(29:08~31:33, 화자 서술). 트윗 사례: 서브에이전트 ~300개 세션, Tama의 `/goal` 40시간 Doom → Swift(⚠️ 출처 미발화).
- 위 09-28 관찰(Bakaus)과의 관계: **in-app browser**는 일치. ⚠️ **Contradiction** — Bakaus는 *"서브에이전트는 사용자가 명시적으로 요청해야 쓴다"*, Charlie는 *"by default will get used out of the box"*(44:49~44:52). 시점·맥락 차이 가능 → [[subagent-vs-thread-handoff]]
- 위 09-28 optimizer speedrun의 *"250k 컨텍스트라 compaction이 잦다"* 와 이 소스의 *"natively train the model on multiple uh context windows"*(42:28~42:35)는 충돌하지 않는다 — 잦은 compaction을 **학습으로 견딘다**는 당사자 주장.
- ⚠️ ko는 Codex를 **"사본"·"Cortex"·"대뇌피질"·"법전"** 으로, compaction을 **"다짐"** 으로 옮긴다.

→ [[verifiable-goals]] · [[scheduled-agent-automations]] · [[hook-enforced-workflow]] · [[bring-your-own-subscription]] · [[subagent-vs-thread-handoff]]

## 비엔지니어 부서의 백엔드로 (2026-10-11 · [[tech-bridge-brockman-start-building-before-ready]])

[[greg-brockman|Brockman]]이 소개한 사내 홍보팀 얼리 어답터 사례다. 기자 여러 명이 오는 행사의 좌석 배치와 식단 선호 관리를 *"as one person because you have Codex that's actually taking care of so much of the back end for you"* 로 처리했다(22:39~22:52). *"that's all been happening since early this year"* (22:54~22:55)라고 한다. 이 위키에서 Codex가 **코딩도 보안도 아닌 사무 업무**에 쓰인 1인칭 사례는 Altman의 Slack 검색(10-09)에 이어 두 번째다. ⚠️ 전언이고, 규모·빈도·도구 설정은 발화되지 않는다.

같은 대담에서 Brockman은 *"I don't write software anymore. I direct an AI for it to write software"* (03:23~03:29)라고 말한다. 어느 도구를 쓰는지는 밝히지 않는다.

## 하네스를 열어 둔 쪽 — App Server로 남의 앱 안에 (2026-10-14 · [[tech-bridge-codex-app-server]])

[[openai|OpenAI]] Codex developer experience의 [[dominik-kundel|Dominik Kundel]](자막엔 *"Dom"* 만). 위 06월 표의 "어디에나" 행에 있던 **[[codex-app-server|App Server]]** 를 17분 동안 푼다. ⚠️ 당사자 진술.

- *"the app server is actually the protocol that wraps the codeex harness"*(01:02~01:07). 하네스와 App Server 모두 오픈소스(Apache 2)이고, Responses API 호환 공급자·LM Studio·Ollama에 연결할 수 있다(01:26~02:03).
- 같은 하네스를 쓰는 곳: Codex app·VS Code 확장 + Xcode·JetBrains·T3 Code + ⭐ **Claude Code 안의 Codex 플러그인**(*"earlier this year"*, 02:35~02:55, ⚠️ ASR *"cloud code"*).
- 제품 사실: App Server는 **Codex CLI와 같은 바이너리**이고, Codex app 번들에 들어 있으며 앱 버전마다 바뀐다. Windows에선 Linux·Windows 바이너리 둘(WSL)을 싣는다(08:34~09:19). Codex app은 system prompt 위에 **developer instructions**를 덧붙여 IDE 확장·CLI와 구분된다(07:20~07:29).
- **codex exec**(비대화형, 스크립팅·CI/CD) vs App Server(클라이언트, 병렬 thread, eval 하네스, `/goal`)(14:38~15:42).
- 데모 모델 *"5.5"*(13:26~13:29, 계열명 미발화).

→ [[codex-app-server]] · [[embedded-agent-harness]]

## 외부 사용자가 본 제품 표면의 이음매 — priority view · ChatGPT 분리 · Spaces (2026-10-31 · [[tech-bridge-ben-davis-codex-product-cohesion]])

[[ben-davis|Ben Davis]](설명란 · 태그 근거, 발화에 이름 없음)의 1인칭 사용기 발췌. 이 페이지 소스 대부분이 OpenAI 당사자이거나 기능 관찰이었다면, 이 편은 **외부 사용자가 제품 표면 전체의 일관성을 비판하는 첫 소스**다. ⚠️ 1인 체감, 버전 미상.

- **priority view**: *"supposed to be a to-do list of the threads that need attention"*(00:12~00:16) 인데 *"In Codex that's not how they work. This is basically just a timeline of what you have worked on in order."*(00:20~00:27)
- **ChatGPT / Codex 분리**: *"There's like a chat and a work and a Codex. It's so weird. Just make all of them Codex under hood."*(01:54~02:01) — 처방은 *"chat GPT powered by Codex"*(01:47~01:50).
- **Spaces**: 템플릿 · 저장된 프롬프트를 *"fire off into a codex thread"*(02:49~02:51), 편집자와 공유 — *"quite good"*. 그러나 변경 시 화면을 그 페이지로 강제 이동하고, 같은 thread가 Spaces 안과 일반 thread 양쪽에 보인다 — *"they are trying to stick them together and they're just not doing it very well"*(03:58~04:03). ⚠️ [[chatgpt-space]]와 같은 제품인지 미확정.
- 처방: 기능을 먼저 덜어내고 *"A Coda[=Codex] thread should become the base building block for everything"*(05:20~05:24) — CLI · 데스크톱 · 웹 공통. → [[primitives-before-features]]
- 위 10-11 · 10-14의 App Server(*같은 하네스가 모든 표면을*)와 층이 다르다 — 이쪽은 **사용자가 보는 thread 단위**의 공통성을 요구한다.
- ⚠️ ASR *"Coda"* → Codex(판독 추정). ko는 thread를 "실", spaces를 "공간"으로 옮긴다.

## Terra의 하네스로 — Opus 5.5 + Claude Code와 같은 조건 비교 (2026-11-02 · [[tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5]])

[[nick-saraev|Nick Saraev]](추정)의 비교에서 [[openai-terra|GPT-6.1 Terra]]가 쓴 하네스다: *"GPT 6.1 Terra gets to use Codex, Claude Opus 5.5 gets to use Claude code"*(00:37~00:42), max effort. 결론의 비용 문장도 Codex 단위다 — *"You're going to stretch significantly more out of your Codex budget"*(11:23~11:26). ⚠️ 결과는 **모델 + 하네스 쌍**의 것이라 Codex 자체의 기여는 분리되지 않는다.

## 6주 동안 멈추지 않은 에이전트 — 200단어 프롬프트 · 기능 6가지 · 비용 (2026-11-15 · [[tech-bridge-codex-agents-that-dont-quit]])

DevDay 2026 발표 *"What Will You Build With Coding Agents That Don't Quit?"* 의 한국어 해설. [[aaron-friel|Aaron Friel]](철자 추정)이 Codex 에이전트 하나에게 약 200단어 프롬프트로 사내 CI의 [[flaky-tests|플레이키 테스트]]를 **6주 · 1,000시간 넘게** 맡겼다 — 머지 213건 · 커밋 1,000+ · 도구 호출 49만 9천여(그중 대기 6만 7천여) · 하위 에이전트 세션 5,800+(해설 전달). 1년 전 같은 무대의 *7시간* 사례는 절차를 다 적은 긴 프롬프트였다.

[[vaibhav-srivastav|VB]]가 정리한 기능 여섯: goal(`/goal` 판독 추정 · AGENTS.md · 진행 메모 · 자동 compaction, *석 달째 도는 스레드*) · 원격 환경(SSH · 이날 새 버전의 Codex 클라우드) · 플러그인(GitHub 이슈 · Slack) · 자식 스레드(worktree) · **Ultra**(어려운 한 문제에 긴 사고 시간 + 하위 에이전트들이 서로 다른 가설 — 위키 첫 기록) · 예약 작업(**heartbeat, 30분마다** 같은 스레드로 복귀). 위 10-11 표의 기능 묶음에 **6주 운영 수치** 와 Ultra가 붙은 셈이다.

비용: 챕터 제목만 *시간당 약 32달러 → 16달러*(캡션 무캡션), 캡션에는 *발표 한 주 전에 나온 GPT 6 솔 기준 절반* 만. 사람 리뷰 시간 · CI 자원은 별도. ⚠️ 모델 이름(GPT-5.6 Sol · GPT-6.x Sol)은 ASR · 태그 판독이고 더빙은 `GPT-4` · `GPT-4o`로 바꾼다.

## 2026-11-29 — 만든 사람들이 먼저 자기를 위해 만들었다 ([[tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead]])

[[jason-liu|Jason Liu]]([[openai|OpenAI]] 개발자 경험 팀)의 [[ai-engineer|AI Engineer]] Code Summit 발표의 한국어 해설(내레이션 전달, 본인 원음 인용 0). Codex는 주제가 아니라 예로 나온다.

- 올해의 일정으로: *"2월 코덱스 앱으로 코딩, 4월에는 생물학, 9월에는 컴퓨터 사용. 그리고 나비에 스토크스 방정식 같은 수학과 양자 장론 같은 물리학까지 나옵니다."*(00:45~00:52)[=Codex]
- 고치는 방식: *"오픈 AI 안에서도 그렇다고 합니다. 코덱스 팀은 쓰는 사람들과 온라인에서 이야기하며 무엇이 깨졌는지 듣고 고칩니다."*(04:07~04:15)[=OpenAI · Codex 팀]
- 나온 경위: *"그는 코덱스 앱과 사이트도 그렇게 나왔다고 말합니다."*(10:20~10:22)[=Codex] *"만든 사람들이 먼저 자기를 위해 만들었고 쓰는 사람들과 직접 이야기했습니다."*(10:24~10:27) *"PM이 엔지니어링을 하고 엔지니어링이 디자인과 시제품을 만듭니다."*(10:28~10:30) *"그 제품들이 좋은 건 사람들이 진심으로 신경 썼기 때문이라고요."*(10:32~10:33)
- 바깥의 사용 예: *"홋카이도의 도미야스 히로키는 챗 GPT와 코덱스로 브로콜리 농장을 운영합니다."*(09:00~09:03)[=ChatGPT · Codex] ⚠️ 이름 철자 미상 · 사실관계 미대조.

⚠️ 전부 한 직원이 자기 회사 제품에 대해 한 말의 전달이다. [[tech-bridge-ben-davis-codex-product-cohesion]]이 바깥에서 본 제품 표면의 이음매와 나란히 읽을 것.

## 2026-12-22 — Skydive 뒤에서 도는 두 갈래: 말은 Skydive에, 일은 Codex에 ([[tech-bridge-nate-herk-chatgpt-skydive-games-not-spreadsheets]])

[[nate-herk|Nate Herk]]의 [[openai-skydive|ChatGPT Skydive]] 실사용 해설(한국어 내레이션 + 본인 원음)에서 Codex는 **백그라운드 작업자** 자리다.

- *"코덱스에서 한쪽은 게임을 계속 만들고 다른 쪽은 건물이나 자동차를 어떻게 그릴지 시안을 뽑는 겁니다."*(02:05~02:10) *"허크는 스카이다이브한테만 말하면 돼요."*(02:12~02:14)
- Skydive가 탭을 오가며 Codex의 진행을 확인한다(원음): *"just to like literally check in to see what where Codex is, and then it switches back and keeps working on its other task."*(03:16~03:21)<!--k-->
- 비용의 자각: *"이거 그냥 코덱스에 부탁했으면 사용량이 훨씬 적게 들었을 텐데."*(08:40~08:44) → [[live-steering-vs-delegation]]

## 2026-12-22 — 하네스 개발자가 말하는 코드 이해의 스펙트럼 (VB) ([[tech-bridge-vb-junior-hired-irrefutable-proof]])

[[vaibhav-srivastav|VB]](OpenAI 개발자 경험 팀)는 Codex의 오픈소스 하네스 작업에 시간을 쓴다며, 그래서 그 코드는 한 줄도 그냥 넣기 무섭다고 한다(원음).

- *"I spend some of my time working on the open source harness, which is Codex, right?"*(05:46~05:51) *"just putting any code into that harness because that quite literally works for over, you know, 1.2 billion people across the globe weekly as they use ChatGPT."*(05:54~06:03) ⚠️ 12억 명이 어떤 경로로 Codex 하네스를 거치는지는 캡션에 없다(판독 미정).
- 반대 끝은 혼자 쓰는 가계부 앱 — *"But if it's like a hobby project, then you're just like, that's fine. I'm just going to like let it rip"*(06:46~06:50)
- 사용 사례: *"so I can just like have Codex look through GitHub issues for me and create a summary for me. And that's saved like couple hours every week from my life."*(09:17~09:23)
- 그러면서도 신입에게는 *"VB는 오픈AI이지만 코덱스를 쓰라고 하진 않습니다."*(09:00~09:04)

## 2026-12-22 — Skydive와 한 지갑: 사용 한도를 함께 쓴다 ([[tech-bridge-theo-openai-skydive-no-mouse-keyboard]])

[[openai-skydive|OpenAI Skydive]] 해설의 한 줄. 한국어 해설(내레이션 + Theo의 영어 원음 발췌, 무캡션 6초 한 곳. 원본 영상 `UJMrCTgJi0I` · OpenAI 커뮤니티 글 미열람).

- *"게다가 이 시간은 챗GPT와 코덱스를 쓰는 한도에서 같이 빠져나갑니다. 용돈 지갑이 하나인 거죠."*(07:22~07:26)[=ChatGPT · Codex]

⚠️ 해설이 옮긴 OpenAI 안내이고 위키는 대조하지 않았다.

## 2026-12-24 — persistent mode: 일하는 도중에 용도를 바꾼다 ([[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]])

한국어 해설(내레이션, 인용은 ko-orig). ⚠️ 2차 전달 — 바탕인 OpenAI 블로그는 열지 않았다.

- [[afterlight|Afterlight]] 제작에서 작업장을 만들던 [[openai-astra|GPT-6.3 Astra]]에게 도중에 수영장으로 바꿔 달라고 했다: *"코덱스의 퍼시스턴트 모드에선 이렇게 중간에 말을 걸 수 있습니다."*(01:42~01:43)
- 앞서 부탁한 조명 작업은 그대로 이어 가게 했다. 오래 도는 작업이 중간 지시를 받는 예다.

## 2026-12-25 — 코딩을 모르는 스트리머의 Unreal 게임 ([[tech-bridge-xqc-ridge-rush-lauren-tan-thariq-game-coaching]])

한국어 해설(내레이션 + 방송 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[xqc|xQc]](신규)가 말로 주문해 Unreal Engine 5 레이싱 게임을 만들었다. 서브에이전트 셋이 차의 움직임 · 트럭의 생김새 · 협곡을 나눠 맡고, 지시한 쪽이 합쳐 돌려 봤다.
- 첫 버전은 매끄럽게 돌았지만 원하던 게임이 아니었다: *"I thought this would be like a jank fest."*(04:22) → [[failure-condition-brief]](신규)

## 2026-12-25 — 게임보다 먼저 만든 도구, Character Studio ([[tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town]])

한국어 해설(내레이션 + OpenAI 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 2차 전달 — OpenAI 글과 영상은 열지 않았다.

- [[critterz|CRITTERZ]] 팀은 캐릭터의 표정과 털을 시험하는 도구부터 만들었다: *"we built this tool from scratch in Codex."*(05:05~05:07)
- [[bite-size-town|Bite Size Town]]에서는 단계별로 커지는 게임의 거친 시제품을 곁에서 만들게 했다: *"I had Codex create just like very loosely some type of game that had tiers."*(01:57~02:01)

## 2027-01-01 — 한도가 빨리 닳은 6월, 그리고 세 가지 리셋 ([[tech-bridge-openai-tibo-why-usage-limits-keep-resetting]])

한국어 해설(시각만 붙은 인용은 ko-orig, `도움말` 표시는 OpenAI 지원 문서, `X 글` 표시는 Tibo의 글). ⚠️ 6월 사건의 자세한 원인은 해설의 전달이다.

- **6월 말의 조사**: 다음 할 일 제안을 두 번씩 만들고, 실패하면 너무 자주 다시 시도하고, 자동 코드 검사와 하위 에이전트 위임이 늘어 있었다. 표시도 틀렸다. 거절된 요청이 그래프에 찍혔고 자동 검토가 쓴 양이 GPT 5.4라는 이름 아래 나왔다.
- 공지: *"There wasn't one central issue"*(X 글) 전체 리셋과 리셋권 하나로 돌려줬다.
- **한 지갑**: 위의 12-22 절이 대조하지 못한 공동 한도를 도움말에서 확인했다. *"Activity in ChatGPT and Codex counts toward your usage allowance."*(도움말) 12월부터 Plus · Pro · Business가 해당한다. Plus와 Business Standard는 5시간과 주간 한도가 함께 있고, Pro와 Business Premium은 주간만 있다.
- 리셋의 종류와 규칙은 [[usage-limit-reset]](신규), 공지하는 사람은 [[tibo-sottiaux]](신규).
