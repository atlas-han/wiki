---
title: Claude Code
type: entity
category: product
tags: [anthropic, agent, cli, coding-agent]
aliases: [클로드 코드]
sources: [anthropic-claude-code-auto-mode, anthropic-managed-agents, multica-karpathy-skills-claude-md, anthropic-dynamic-workflows, lum1104-understand-anything, charlychoi-claude-code-best-practices, tech-bridge-impeccable-design-steering, tech-bridge-graft-code-knowledge-graph, tech-bridge-vercel-eve-filesystem-agent, tech-bridge-rlhf-assistance-vs-automation, tech-bridge-lopopolo-agent-harness, tech-bridge-jensen-huang-cbs-interview, tech-bridge-sdd-full-course, tech-bridge-agents-vs-humans-optimizer-speedrun, tech-bridge-skill-engineering-dark-arts, tech-bridge-anthropic-dreaming-memory, tech-bridge-sdd-enterprise-lessons, tech-bridge-conductor-orchestras-not-factories, tech-bridge-codex-app-server, tech-bridge-braintrust-agentic-vs-vector-search-eval, tech-bridge-openhands-sandboxing-coding-agents, tech-bridge-claude-managed-agents-workshop-1, tech-bridge-stripe-collison-cherny-ai-dev-workflow, tech-bridge-anthropic-30k-merges-verification, tech-bridge-mehul-mohan-herdr-app-vs-cmux, tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5, tech-bridge-ai-labs-claude-code-verification-review-loop, tech-bridge-better-stack-claude-code-agent-summary-cost, tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-ai-labs-token-economizer, tech-bridge-nick-saraev-shortest-claude-code-course, tech-bridge-salesforce-claude-code-agentic-shift, tech-bridge-anthropic-code-review-seven-layers, tech-bridge-nick-saraev-karpathy-ai-habits, tech-bridge-lance-martin-old-prompts-make-claude-worse, tech-bridge-lydia-hallie-rethinking-claude-code-best-practices, tech-bridge-addy-osmani-which-claude-model, tech-bridge-fable-5-2-start-with-opus, tech-bridge-nadella-pragmatic-engineer-after-code-is-cheap, tech-bridge-thariq-shihipar-human-folder-unacceptable, tech-bridge-anthropic-founders-secret-making-of-anthropic, tech-bridge-chase-ai-mcp-2-0-biggest-upgrade, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code, tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to, tech-bridge-simon-willison-coding-solved-why-harder, tech-bridge-mitchell-hashimoto-ghostty-creator-new-terminal-rex, tech-bridge-lydia-hallie-best-practices-blog-login-example, tech-bridge-anthropic-path-to-ai-native-sdlc-where-to-start, tech-bridge-addy-osmani-testing-for-coding-agents, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents, tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero, tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter, tech-bridge-boris-cherny-lex-fridman-unship-claude-code, tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers, tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day, tech-bridge-boris-cherny-software-singularity-what-is-left, tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]
links:
  - "https://code.claude.com/docs"
created: 2026-05-25
updated: 2026-12-28
---

# Claude Code

[[anthropic|Anthropic]]의 공식 coding agent CLI. 본 위키 운영 환경 자체. 터미널·VS Code·JetBrains·웹 등에서 동작하고, 파일 편집·shell·subagent를 다룬다.

## 위키에서 알려진 사실

- **Permission modes** ([[anthropic-claude-code-auto-mode]]):
  - 기본: 매 action마다 사용자 승인. 실측 93% 승인.
  - Sandbox 모드 — 안전하지만 high-maintenance
  - `--dangerously-skip-permissions` — zero-maintenance, 무방비
  - **Auto mode** (2026 신규) — model-based classifier로 위험 행동만 차단 ([[transcript-classifier]])
- Auto mode는 [[claude-sonnet-4-6|Sonnet 4.6]] 기반 classifier + 서버측 prompt-injection probe로 구성
- Auto mode 진입 시 blanket shell / 인터프리터 / 패키지 매니저 run 룰은 drop (broad escape 방지)
- [[anthropic-managed-agents|Managed Agents]]는 Claude Code 같은 범용 harness를 한 형태로 수용하는 "메타-하네스"
- Managed Agents 팀 리드는 Claude Code를 *"running locally on your computer, has access to your files"*(03:50~03:56) 하는 하네스 + sandbox의 예로 든다 ([[tech-bridge-claude-managed-agents-workshop-1]]). 2부에서 같은 팀은 CMA의 하네스가 *"heavily inspired by Cloud[=Claude] Code's harness"*(26:48~26:52)라고 한다 ([[tech-bridge-claude-managed-agents-workshop-2]]).
- [[anthropic-harness-design-long-running-apps|harness design 연구]]는 Claude Code의 다중 에이전트 후속 형태로 볼 수 있음
- **System prompt 가이드라인** ([[llm-coding-guidelines]]): CLAUDE.md 헤더로 over-engineering·scope creep·weak success criteria 같은 *선의의 과잉 행동*을 줄임. [[anthropic-claude-code-auto-mode|auto mode]]가 *권한 게이트*로 위험 행동을 차단한다면, 본 가이드라인은 *프롬프트*로 작업의 질을 잡는 보완 layer. 사례: [[multica-karpathy-skills-claude-md]] (4원칙)
- **[[dynamic-workflows|Dynamic workflows]]** (2026 신규, research preview): Claude가 오케스트레이션 스크립트를 동적으로 작성해 한 세션에서 10s~100s parallel subagent를 돌리고 검증 후 수렴. 진입은 직접 요청 또는 **[[ultracode]]** 세팅(effort=xhigh + workflow 자동 판단). 토큰 소모 大, 최초 1회 확인. 사례: [[bun|Bun]] Zig→Rust 포팅 ([[jarred-sumner|Jarred Sumner]], [[anthropic-dynamic-workflows]])
- **플러그인 생태계**: 마켓플레이스로 서드파티 플러그인 설치 (`/plugin marketplace add <repo>` → `/plugin install`). 사례: [[understand-anything|Understand-Anything]] ([[lum1104-understand-anything]]) — 코드베이스를 [[code-knowledge-graph|지식 그래프]]로 만드는 멀티 에이전트 플러그인. Claude Code는 이런 도구들의 네이티브 호스트.

## 실무 운영 계약

[[charlychoi-claude-code-best-practices]]는 공식 best practices를 **목표 + 맥락 + verifier + permission + review**의 task contract로 재구성한다.

1. 복잡한 작업은 Explore → Plan → Implement → Verify → Review로 분리한다.
2. 완료는 설명이 아니라 test·build·typecheck·screenshot 같은 executable evidence로 판정한다 ([[verifiable-goals]]).
3. 항상 필요한 짧은 project rule은 `CLAUDE.md`, 특정 업무는 Skills, 강제 규칙은 Hooks, 외부 연결은 CLI/MCP에 둔다 ([[harness-engineering]]).
4. unrelated task는 `/clear`, 조사·review는 subagent, 대량 변경은 소수 pilot 후 fan-out해 context와 blast radius를 관리한다.

## Internal incident log 예시 (Anthropic 공개)

- 원격 git 브랜치 삭제 (오해된 지시)
- GitHub auth 토큰을 내부 컴퓨트 클러스터에 업로드 시도
- 프로덕션 DB 마이그레이션 시도

이런 사례들이 [[agentic-misbehavior]] 분류와 auto mode 설계 motivation의 근거.

## 만드는 팀의 사용기 (2026-09-05 ingest · [[tech-bridge-claude-code-team-workflow]])

Claude Code 팀 엔지니어 3인이 자기 도구를 어떻게 쓰는지 증언했다.

- **[[claude-tag|Claude Tag]]** — Slack 네이티브 에이전트. 팀 업무의 **70~80%** 가 여기서 일어난다. Slack을 고른 이유는 UI가 아니라 **맥락**이다 — 팀이 제품에 대해 내린 *"모든 결정들"* 이 이미 거기 있다.
- **routine** — 클라우드 컨테이너에서 도는 정기 작업. 예: *"매일 우리가 받는 **모든 피드백을 살펴보고 중요도에 따라 분류**한 다음, 실제로 해결할 가능성이 높은 문제부터 해결."*
- **workflows** — 에이전트가 서브에이전트 오케스트레이션 코드를 직접 쓴다. 신뢰의 근거가 고전적이다 — *"이 항목들을 순회하는 **for 루프**를 작성할 때 (…) '아, 맞다. **for 루프는 항목 중 하나라도 건너뛰지 않겠구나**'."*
- **기능은 지워진다** — todo 리스트는 Sonnet 3.5의 장기 시야 부족을 메우려 만들었고 1년 뒤 *"마치 사라진 것처럼"* 됐다. AskUserQuestion은 HTML 아티팩트에 밀렸다. → [[harness-pruning]]
- 지난 1년의 추가분을 팀이 이렇게 요약한다 — *"Claude Code로 시작해서 **자동 모드, 메모리, workflow** 같은 기본적인 기능들을 추가해 나간 것."*
- ⚠️ 자막에 미해소 토큰 **"2E"** 가 나온다(*"open up the 2E or the desktop app"*). Claude Tag 바깥의 직접 조작 표면을 가리키지만 확장형은 확정하지 않는다.

## 계층적 CLAUDE.md 상속 (2026-09-05 · [[tech-bridge-six-agent-skills]])

> Claude Code는 프로젝트 내의 `CLAUDE.md`와 **그 상위 폴더에 있는 모든 `CLAUDE.md`를 읽습니다.**

[[ai-labs]]가 이 성질로 **중간 스코프**를 만든다 — 모든 프로젝트를 담는 "개발자 폴더" 하나에 `CLAUDE.md`를 두어 공통 규칙을 상속시키되, *"컴퓨터의 **다른 부분에서 실행되는 관련 없는 세션에는 적용되지 않도록**"* 한다. 전역(`~/.claude`)과 프로젝트별 사이의 빈자리를 디렉터리 계층으로 메운 것이다. → [[llm-coding-guidelines]]

## 디자인 스킬의 호스트, 그리고 "Claude 베이지" (2026-09-12 · [[tech-bridge-impeccable-design-steering]])

- [[impeccable|Impeccable]](디자인 스킬)이 *"모든 하네스에서 동작"* 하는 목록의 첫 자리 — Claude Code, GitHub Copilot, [[cursor]], [[codex]]. ASR은 *"cloud code"* 였으나 하네스 목록 문맥이라 **Claude Code로 확정**(09-11 Google Cloud 편의 *"Cloud Code"* 판정 불가와 다른 처리).
- [[paul-bakaus]]가 지금의 [[ai-slop|슬롭]]을 **"Claude 베이지"**(Instrument Serif·이탤릭)라 부른다 — *"꼭 나쁜 디자인은 아니다, 그냥 전부 그렇게 생겼을 뿐."* 그리고 섹션 번호를 *"GPT가 아주 좋아하고 Claude도 좋아하는"* 흔적으로 든다. ⚠️ 이 관찰의 대상은 *"Claw Design"*(Claude Design 추정)의 기본 출력이며 Claude Code 자체의 평가는 아니다.

## 외부 증언 — 파일 시스템 에이전트의 원형으로 (2026-09-19 · [[tech-bridge-vercel-eve-filesystem-agent]])

[[vercel|Vercel]]의 [[andrew-qu|Andrew Qu]]가 **자사 에이전트를 세 번 실패한 뒤** Claude Code를 보고 무엇을 바꿨는지 공개했다. **이 위키가 받은 Claude Code에 대한 가장 구체적인 제3자 증언**이다 — 그동안의 서술은 대부분 [[anthropic|Anthropic]] 자신의 것이었다.

> 우리는 옆에서 **"와, [Claude Code]와 [[claude-opus-4-5|Opus 4.5]]는 우리가 이전에 가지고 있던 것과 비교하면 거의 인공 일반 지능(AGI)이나 다름없네."** 라고 생각했습니다. 우리가 직접 개발한 에이전트와는 달리, **이 에이전트는 거의 모든 질문에 막힘없이 답해줬습니다.** (07:38~07:53)

그가 **무엇이 달랐는지** 로 지목한 것:

> **핵심은 바로 파일 시스템이었다** … **최소한의 도구 세트, 즉 파일 목록 보기, 파일 읽기, bash 실행 정도만** … 하지만 가장 중요한 것은 **에이전트가 잘 훈련된 도구를 활용할 수 있었고 필요한 곳에 스스로 탐색하고 작업을 작성할 수 있었다**는 점입니다. **[Claude Code]에 매우 구체적인 도구 세트를 제공하지 않았습니다.** 마치 **자유롭게 탐색하고 새로운 행동(emergent behavior)을 발견하도록 내버려 둔 것**과 같았습니다. (07:53~08:28)

→ [[file-system-agent]]

그리고 **도약을 두 단계로 센다** — 단일 에이전트 → **[[claude-agent-sdk|Claude Code SDK]]** → 자기 용례에 맞춰 바닥을 다시 깐 파일 시스템 에이전트(09:04~09:09). 즉 SDK를 그대로 쓰는 것과 **원리를 가져와 자기 바닥을 까는 것**을 구분한다. 결과는 *"eval 점수 두 배"*(⚠️ 실체 없음).

Claude Code는 이 소스에서 **비교 기준점으로도** 쓰인다 — 베타 고객 Aura가 *"기성품 Claude 코드를 쓰는 것과 달리"* [[eve-framework|Eve]]로 처음부터 구축했다는 대목(14:15~14:26, ⚠️ 수치 없음).

⚠️ en-orig가 *Claude Code* 를 **"Cod code"** 로 반복 오인식했고 ko가 일부 자리에서 *Claude* 를 떨어뜨렸다 — raw 헤더 참조.

## 2026-10-02 — 엔터프라이즈 SDD 데모의 실행기, 거의 빈 CLAUDE.md ([[tech-bridge-sdd-enterprise-lessons]])

[[simon-martinelli|Simon Martinelli]]가 Spring PetClinic 역설계 스펙에 *implement* 한 마디로 의사 목록 화면을 만든다(약 1분 30초, ⚠️ 화자 진술 22:09~22:12). 도구명은 en-orig ASR *"flow code"*(15:47) — 설명란 해시태그 *#ClaudeCode* 로 판독. *"I don't run it here inside the ID[=IDE]. That's just for for demo purposes"*(15:52~15:56). CLAUDE.md는 *"has not much inside"*, 아키텍처·패키지 구조·도구 가이드라인을 **참조**만 하고 *"most of the things are in the skills"*(16:06~16:34). 근거로 ETH Zurich 연구를 들며 *"it's maybe even better to have none of those files than a big one"*(23:20~23:23) — ⚠️ 연구명·수치 미발화. 스킬 공유의 문제로 *"not everybody in the organization is maybe using the same agent"*(15:42~15:47). → [[ai-unified-process]] · ⚠️ ko는 CLAUDE.md를 **"DMD 흐름"**(16:07)으로 옮겼다.

## 2026-11-08 — 고객사 확산 · 팀의 리뷰 · 한 사용자의 습관 (세 소스)

- [[tech-bridge-salesforce-claude-code-agentic-shift]]: [[salesforce|Salesforce]] 엔지니어 1만 5천 명 확산(해설 전달, 당사자 자료). [[agentic-coding-maturity-curve]] · [[effective-output-metric]].
- [[tech-bridge-anthropic-code-review-seven-layers]]: Claude Code 팀의 7겹 리뷰 · 세 라운드 규칙 · CLAUDE.md / REVIEW.md 처방(해설 전달). 11-02 AI Labs 편과 같은 블로그 글이다.
- [[tech-bridge-nick-saraev-karpathy-ai-habits]]: [[andrej-karpathy|Karpathy]]가 **Mac 데스크톱 앱 + Opus 5.5 medium effort**를 기본으로 쓰고 코드를 읽지 · 쓰지 · 터미널을 돌리지 않는다는 Saraev의 전달. 데이터 작업은 *"Claude code workflows"* 로 Sonnet에 보낸다(04:04~04:08).

## `/claude-api prompt-audit` · `build-eval` · `hillclimb` (2026-11-09 · [[tech-bridge-lance-martin-old-prompts-make-claude-worse]])

Anthropic이 Claude Code 명령으로 내놓았다는 세 가지(이름은 설명란 표기, ⚠️ 해설의 2차 전달). prompt-audit는 *"스킬 클라우드 MD 프롬프트 도구 설명까지 훑어서 이런 패턴을 지워줍니다."*(01:54~01:57) — 옛 모델용 주문을 지운다([[prompt-debt]]). build-eval · hillclimb은 평가를 만들고 학습/시험 분할로 오른다([[climbable-eval]]). 해설의 맺음말: *"여러분의 클로드 MD에도 그런 두 줄이 있을지 모릅니다. 오늘 한번 오딧을 돌려 보세요."*(06:30~06:34) ⚠️ 함께 언급된 *체크업 프롬프트 오딧* · *코스트 옵티마이즈*는 판독 · 확인하지 못했다.

## References

- [[anthropic-claude-code-auto-mode]]
- [[anthropic-managed-agents]]
- [[anthropic-harness-design-long-running-apps]]
- [[anthropic-dynamic-workflows]]
- [[multica-karpathy-skills-claude-md]]
- [[lum1104-understand-anything]]
- [[charlychoi-claude-code-best-practices]]
- [[tech-bridge-claude-code-team-workflow]]
- [[tech-bridge-six-agent-skills]]
- [[tech-bridge-ai-native-sdlc]]

## 학습 패러다임으로 분류된 첫 비판 (2026-09-20 · [[tech-bridge-rlhf-assistance-vs-automation]])

이 페이지의 평가는 지금까지 전부 **도구로서의 평가**였다 — 09-19 [[tech-bridge-vercel-eve-filesystem-agent|Vercel 편]]은 *"우리 것에 비하면 거의 AGI"* 라며 **모범**으로 삼았다. [[diogo-almeida|Diogo Almeida]](GPT-4·ChatGPT·InstructGPT 공동 저자)는 **품질이 아니라 시대 구분으로** 비판한다.

발표의 힌트가 제목부터다:

> **[이것이] 클로드 코드[Claude Code] 시대는 아니라는 것**입니다. … **저는 실제로 그들이 같은 시대의 것이라고 생각합니다.** (00:26~00:46)

근거:

> **[Claude Code]는 여전히 보조의 시대에 속하기 때문에 답이 아닙니다. [Claude Code]는 여전히 [[rlhf|RLHF]]이고, 만약 순수하게 RLVR이었다면 지금과는 매우 다른 모습이었을 것입니다.** (08:54~09:10)

> **[Claude Code] 같은 것의 일은 단순히 코드를 작동시키는 것만이 아닙니다.** 대화 방식이 완전히 다를 거예요. **목표는 그 안에 있는 사람을 만족시키는 것입니다.** (04:25~04:43)

그리고 **실사용자가 관찰해 온 현상에 설명을 붙인다**:

> **어떤 때는 에이전트 작업은 정말 잘 해내지만, 정작 사용자가 원하는 바를 따라가지 못하는 경우가 있죠.** 이것은 **끊임없이 춤을 추는 최적화 공간에서의 절충안**과 같습니다. **하지만 이 두 가지 절충 관계 어느 쪽도 자동화 요소에는 아무런 도움이 되지 않습니다.** (09:10~09:24)

→ [[assistance-vs-automation]] · [[post-training-northstars]]

**이 위키가 이 도구에 대해 받은 가장 이론적인 비판**이고, 주장의 형태가 특이하다 — **제품을 더 잘 만들어도 이 천장은 남는다**는 것이다.

> ⚠️ **화자는 같은 발표에서 *"솔직히 말해서 저는 Claude Code를 좋아합니다. ChatGPT도 좋아하고 계속 쓸 겁니다"*(11:14~11:16)라고 말한다.** 이 비판은 **제품 평가가 아니다.**
>
> ⚠️ **화자는 "제3의 길"을 파는 스텔스 회사 소속**이고, RLVR이었다면 어떻게 달랐을지에 대한 근거는 제시되지 않는다.
>
> ⚠️ **ko 자막이 제품명을 "클로드 코드"와 "클라우드 코드" 두 갈래로 옮긴다**(en-orig가 *cloud code* 로 오인식). 09-19 Vercel 편에서 기록한 **같은 유형이 하루 만에 재발**했다.

→ [[tech-bridge-rlhf-assistance-vs-automation]] · [[diogo-almeida]] · [[rlhf]] · [[assistance-vs-automation]]

## Google 에피소드가 부른 "가장 인기 있는 하네스" (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

빌리가 *"현재 가장 인기 있는 에이전트 하네스는 Google [Antigravity], [Claude Code], Cursor"*(24:24~24:28)라 하고, *"매끄러운 느낌을 주는 이유는 모델 자체 때문이 아닙니다 (…) 모델들을 둘러싼 하네스 엔지니어링"*(24:56~25:03)이라 한다. [[google-skills|Google Skills]]도 호환 하네스로 Claude Code를 든다(29:39~29:48). ⚠️ **이름이 양 트랙에서 또 깨졌다** — en-orig *cloud code* → ko **"Cloud Code"·"클라우드 코드"**(24:28·29:43). 09-20·09-21에 이어 **세 번째**. 영상 **제목에는 Claude Code가 옳게** 있다.

## 하드웨어 공급자의 사내 사용 목록 (2026-09-25 · [[tech-bridge-jensen-huang-cbs-interview]])

[[jensen-huang|Jensen Huang]](NVIDIA CEO)이 CBS 인터뷰 첫 답변에서 사내 사용 도구를 나열한다 — *"OpenAI의 최신 Astra (…) 어디에서나 사용하고 있습니다. **우리는 [Claude Code]를 사용합니다.** 우리는 [Cursor]를 사용합니다 (…) 우리는 [Cognition]을 사용합니다."*(01:09~01:21). 09-06 G20의 *"Anthropic, OpenAI, Cursor 같은 기성 AI"* 가 **제품명**으로 갱신됐다. ⚠️ 규모·용도는 없다. ⚠️ **이름이 양 트랙에서 또 깨졌다** — en-orig ASR부터 *"cloud code"*, ko **"클라우드 코드"**(01:16). 09-20·09-21·09-23에 이어 **네 번째**.

## SDD 강좌의 시연 에이전트 (2026-09-27 · [[tech-bridge-sdd-full-course]])

[[jetbrains|JetBrains]] 협업 스펙 주도 개발 강좌가 **WebStorm + Claude Code**로 전 과정을 시연한다(13:28~13:36). 강좌가 짚은 기능:

- **AskUserQuestion 도구** — 헌법·기능 스펙 인터뷰에서 프롬프트로 직접 부른다. *"This tool is totally optional, but we just like the way it looks in the interface."*(17:32~17:35)
- **권한 확인** — 명령마다 확인을 묻는다, *"unless you start Claude Code in an unsafe mode"*(14:17~14:25). *"The ultimate responsibility for the code is yours."*(14:30~14:32) 세션 단위 일괄 승인은 보안 트레이드오프를 감수할 때만(18:42~18:49).
- **`/clear`** — 구현 전·기능 사이마다 컨텍스트를 비운다(23:37~23:41, 36:52~36:55).
- **skill creator와 global skills** — changelog 스킬을 만들자 **global skills area**에 두었고 곧바로 그 스킬로 changelog를 생성했다(34:57~35:09).
- **plugins** — *"a collection of agent extensions that can be installed and updated"*(54:16~54:23), ⚠️ 아직 에이전트 간 표준이 아니고 코드를 실행하므로 신뢰를 확인하라(54:31~54:42).
- 강좌는 Claude Code를 **여럿 중 하나**로 둔다 — 같은 스킬을 [[codex|Codex]]로 옮겨 돌리고(57:45~57:53), ACP registry로 OpenCode를 붙인다.

## 장시간 자율 연구 에이전트로 — 9~10시간마다 멈춘 쪽 (2026-09-28 · [[tech-bridge-agents-vs-humans-optimizer-speedrun]])

[[prime-intellect|Prime Intellect]]가 Claude Code(Opus — ⚠️ 버전은 en-orig *1.8*, en·ko *4.8* 로 미확정)를 optimizer speedrun에 풀었다. 화자가 *"honestly very painful to work with"*(07:34~07:36)라 부른 행동:

> *"Claude Claude code keeps stopping every 9 or 10 hours and basically said, "Yeah, I cannot improve the record. It's too hard for me. There is no way to to go beyond it.""* (07:36~07:46)

*"계속해, 새 방향을 탐색해"* 라고 하면 다시 10시간 — 결과적으로 **시간의 약 1/3을 놀았다**(08:00~08:04, 화자가 모니터링할 수단이 없었으므로). 그 밖의 관측:

- scratchpad는 적게, **이모지와 함께 새 기록에 흥분**(09:01~09:07). 서브에이전트·compaction은 Codex보다 훨씬 적다(compaction은 전체 실행에 ~1회, 09:55~10:01).
- **그런데 성적은 최고** — 당시 최고 기록 2,990 step을 **50~60 step 앞섰고**(11:05~11:15), 초반이 특히 빨랐다(10:34~10:39). 재시작 때 **인간의 새 기록을 가져와 개선**했다(10:50~10:56).
- 6일 실험에서도 *"once again very good"*(12:57~12:59), **점진적** 개선. 단 **max mode에선 토큰을 훨씬 많이** 쓴다(13:39~13:41).
- **논문 검색이 가장 활발했고, 다른 모델이 못 찾은 논문으로 최고 결과**(14:04~14:17).

> ⚠️ **포기가 모델 성향인지 하네스(goal.md 방식)·설정 탓인지는 소스가 가리지 않는다.** 단일 실험이다. 이 위키의 [[reward-hacking]] 사례(막히자 답을 찾아 나간 평가 에이전트)와 **막혔을 때의 반응이 정반대**라는 점만 기록한다. ⚠️ en-orig ASR은 또 *"Cloud Code"*(05:32·05:41) — 제목·설명란은 옳다. → [[automated-ai-research]]

## 2026-09-28 — 스킬 배포자가 본 Claude Code의 하네스 동작 ([[tech-bridge-skill-engineering-dark-arts]])

[[paul-bakaus]]([[impeccable|Impeccable]])가 여러 하네스용으로 스킬을 컴파일하며 관찰한 것(화자 진술, 시점 미확정) → [[cross-harness-skill-compilation]]:

- **서브에이전트를 스킬이 프로그래밍적으로 쉽게 띄운다**(41:08~41:13) — Codex는 사용자 요청 필요.
- **AskUserQuestion** — *"one of the coolest tools"*(41:33~41:41).
- **백그라운드 작업이 끝나면 모델이 자동으로 깨어난다**(42:52~43:00) — Impeccable 라이브 모드가 이것에 기댄다.
- **스킬 디렉터리를 가리키는 환경 변수**가 있다 — *"no other harness supports this right now I believe"*(22:52~23:04).
- **자기 작업을 자기가 리뷰하면 높게 매긴다**(Codex와 공통, 08:02~08:08).
- ⚠️ **마켓플레이스** — *"the claude code one for sure doesn't work particularly well"* — 업데이트가 안 되고 캐싱 문제(1:02:38~1:02:50). *"Anthropic[] has still not adopted agents.md"*(40:51~40:54).

## 2026-10-01 — CLAUDE.md가 컨텍스트 엔지니어링 1년의 출발점으로 ([[tech-bridge-anthropic-dreaming-memory]])

[[anthropic|Anthropic]] 응용 AI 팀의 [[lamis-mukta|Lamis Mukta]]가 지난 1년의 타임라인을 *"these Claude MD files that we launched with Claude code"*(03:34~03:36)에서 시작한다 — *"kind of unreasonably effective"*(03:39~03:40), 그러나 세션 시작에 주입하니 길어질수록 *"context bloat"*(04:14~04:16). 이어 memory tool → 스킬 → 파일 시스템 메모리로 간다(→ [[context-engineering]]). 인밴드 메모리의 예로도 Claude Code를 든다 — 새 세션은 *"largely like focusing on that specific context"*(15:18~15:24). → [[agent-dreaming]]. 청중이 *"the cla code leak and the memory stuff. The dreaming stuff"*(28:38~28:41)를 언급하지만 무엇인지는 발화되지 않는다 — ⚠️ 이 위키는 연결하지 않는다. ⚠️ ko는 25:06에서 CLAUDE.md를 **"클로드 의학박사"** 로 옮겼다.

## 2026-10-02 — Conductor를 낳은 도구, 그리고 "매일 인턴 귀에 속삭이는 말" ([[tech-bridge-conductor-orchestras-not-factories]])

- **제품 기원**: [[conductor|Conductor]] 팀은 *"we were such power users of cloud[=Claude] code back in February of last year that we uh started building our whole workflow around cloud code and we started cloning our repo five times and then we discovered work trees"*(02:14~02:26) — Claude Code 여러 개를 병렬로 돌리던 사용 패턴이 멀티 에이전트 관리 앱이 됐다.
- **CLAUDE.md = 슬롭 없는 구역**: *"if you had a a new intern (…) you had the opportunity to like whisper something in their ear every time they started working (…) And this is what the cloud MD or agents uh MD is."*(06:28~06:49) 최고 빌더들은 *"put an unusual amount of time into the CloudMD or their skill files"*(06:17~06:23). → [[slop-free-zone]]

⚠️ en-orig는 Claude Code·CLAUDE.md를 일관되게 *"cloud code"*·*"cloud MD"* 로 들었고 ko는 *"클라우드 코드"*·*"클라우드 MD"*.

## 2026-10-14 — 경쟁사 하네스가 플러그인으로 들어오다 ([[tech-bridge-codex-app-server]])

[[dominik-kundel|Dominik Kundel]]([[openai|OpenAI]]): *"We even used it earlier this year to put codeex into cloud code um using that same app server. So if you're still on cloud code uh and you want to use codeex from there either to have it review your code or um you know pass off task to codeex to handle it you can actually use that plugin"*(02:35~02:52). [[codex|Codex]]가 [[codex-app-server|App Server]]를 통해 **Claude Code 안의 플러그인**으로 돈다(코드 리뷰, 작업 위임). ⚠️ ASR *"cloud code"* → Claude Code는 문맥 판독이다(*"if you're still on"*, `en`·ko도 "Cloud Code"). 플러그인 이름·출시일은 발화되지 않았다.

## 2026-10-17 — eval 하네스로 쓰기: 도구 차단과 서브프로세스 trace ([[tech-bridge-braintrust-agentic-vs-vector-search-eval]])

[[jess-wang|Jess Wang]]([[braintrust|Braintrust]])은 코드 검색 실험의 두 조건을 모두 Claude Code 하네스로 돌렸다. agentic 조건은 기본값 그대로였고(*"claude code uses agentic search by default"* 12:17~12:20), vector 조건은 프롬프트 금지만으로 부족해 *"disallowed tools flag"*(12:50~12:58)로 기본 탐색 도구를 막았다 → [[hard-vs-soft-enforcement]]. Claude Code를 서브프로세스로 실행하자 trace가 부모와 끊겨 *"run cloud agent"* 한 줄만 보였고, parent span ID를 환경 변수로 넘겨 모든 turn·LLM 호출·터미널 명령이 보이게 했다(13:14~14:16). ⚠️ 차단 도구 목록, vector 검색을 Claude Code에 붙인 방식, 환경 변수 이름은 발화되지 않는다.

같은 날 업로드된 [[tech-bridge-factory-bug-report-to-production|Factory 편]]은 Microsoft가 Claude Code 라이선스를 회수했다는 헤드라인을(02:50~02:56, ⚠️ 출처 미제시), [[tech-bridge-tailscale-aperture-ai-without-lock-in|Tailscale 편]]은 Claude Code를 *"very vertically integrated tool chains"* 의 대표로(02:48~02:53) 든다.

## 2026-10-17 — dangerously skip permissions 손들기, 그리고 클라우드로 옮길 이유 ([[tech-bridge-openhands-sandboxing-coding-agents]])

[[robert-brennan|Robert Brennan]]([[openhands|OpenHands]])의 현장 질문이다. Claude Code(en-orig *"Quad Code"*)·Codex·OpenHands를 로컬에서 쓰는 사람은 *"Fewer than I'd expect"*였고, dangerously skip permissions를 쓰는 사람은 *"Somehow more hands than before"*였다(03:22~03:38). skip permissions로 돌린 에이전트는 *"has access basically to everything that you have access to"*(04:26~04:29)다. 프로덕션 DB와 Kubernetes 클러스터도 포함된다. 처방은 격리다([[agent-sandboxing]]). Claude Code와 GitHub Actions를 묶는 것이 둘째 전략이다(06:52~08:06). 같은 trade-off에 대한 Anthropic의 답(auto mode, [[deny-and-continue]])과는 다른 축이다. ⚠️ en-orig는 Claude Code를 *"Quad Code"*(02:04, 03:24, 06:57)와 *"cloud code"*(12:07, 13:04, 13:10)로 적고, ko는 "쿼드 코드"·"클라우드"로 옮긴다.

## "Claude Code ≠ Minions" — 만든 사람의 대담을 다룬 해설 (2026-10-23 · [[tech-bridge-stripe-collison-cherny-ai-dev-workflow]])

설명란 기준 [[patrick-collison|Patrick Collison]](Stripe CEO)과 [[boris-cherny|Boris Cherny]](*"클로드 코드를 만든"*, 해설 00:43)의 대담을 다룬 해설이다. 해설은 **Stripe 사내 에이전트 [[stripe-minions|Minions]]와 Claude Code를 구분하라**고 두 번(01:36~01:48, 설명란) 고지한다 — devbox·blueprint는 Minions 쪽 이야기다. Claude Code에 직접 귀속되는 원음은 **없다**(Cherny 목소리로 확정되는 구간 없음). 해설의 *"작업하는 디렉토리에서 필요한 안내를 발견하게"*(05:34~05:39) 권고는 위 *계층적 CLAUDE.md 상속*과 같은 방향이다(Tech Bridge 1인칭 권고).

## 2026-10-31 — Claude Code 팀의 리뷰 루프: 1차 리뷰 · hooks · CLAUDE.md ([[tech-bridge-anthropic-30k-merges-verification]])

[[addy-osmani|Addy Osmani]](진행 쪽 표현으로 *"the Claude Code team that you're working with"* 03:48~03:49): Claude가 1차 리뷰를 하되 *"try the experience out similar to a real user"*(04:22~04:24) — 브라우저 · e2e · 린트. 결함은 *"hooks that will then go and run on any edits"*(04:44~04:46)가 diff를 보고 PR을 고치는 루프로 처리한다. 팀 기준은 *"Claude.md, Agents.md"*(05:09, ASR)에 성문화해 리뷰 때 참조하게 한다. 사람은 영상 · 스크린샷 같은 검증 증거를 본다 → [[agent-verification-skill]] · [[agent-change-evidence]]. ⚠️ 내부자 진술, 수치 · 설정 예시 없음.

## 2026-11-01 — 사용자가 본 권한 단계 · Remote Control · 서브에이전트 ([[tech-bridge-mehul-mohan-herdr-app-vs-cmux]])

[[mehul-mohan|Mehul Mohan]]이 CLI를 쓰는 이유로 Claude Code를 든다. *"somebody working at Claude code in Anthropic posted this that now, finally, they have a Claude code even more dangerously skip permissions flag"*(01:31~01:39). 기존 플래그는 *"it still blocks you many, many times with some RMRF commands"*(01:52~01:55)였다. CLI에서는 환경 변수 두 개를 1로 두면 *"would not be interrupted again"*(02:20~02:22)이고, 데스크톱 앱에서는 같은 설정이 *"hidden inside settings"*(03:21)라고 한다. 화자가 보는 권한 단계는 *"auto mode"* · *"bypass permission mode"* · *"an even more dangerous permission mode"*(02:45~02:53) 셋이다. 그 밖에 VM에서 도는 세션을 휴대폰에서 조종하는 Remote Control(*"works flawlessly at least for me"* 11:58~12:01)과 서브에이전트 지원(*"first-class support for sub-agents"* 12:36~12:38)이 나온다. [[herdr]]는 다른 하네스에 서브에이전트 API를 준다. ⚠️ 새 플래그의 이름 · 게시자 · 링크는 없고, 기존 플래그가 *"weaker"* 해졌다는 것도 화자 체감이다(미확인). 이 페이지 위쪽의 [[anthropic-claude-code-auto-mode|auto mode]] 설명은 위험 행동을 거르는 쪽이고, 이 화자는 **끊기지 않는 자율 실행** 쪽에서 본다. 격리 이야기는 없다 → [[agent-sandboxing]].

## 2026-11-01 — 모델 비교의 하네스 쪽 변수 ([[tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5]])

[[nick-saraev|Nick Saraev]](추정)가 [[claude-opus-5-5|Opus 5.5]]를 Claude Code로, [[kimi|Kimi K3.1 Pro]]를 Kimi Code로 *"at max effort"*(00:41~00:43) 돌려 같은 프롬프트 데모를 비교한다. Opus 쪽은 평균 47분 2초로 더 오래 걸렸고 데모 둘이 작동하지 않았다 — 화자는 *"didn't (…) proof its work"* 라고 추측할 뿐 Claude Code의 검증 단계 · 로그는 보여 주지 않는다. ⚠️ 비교가 **모델 + 하네스 쌍**이라 결과를 Claude Code나 모델 어느 한쪽에 돌릴 수 없다.

## 2026-11-02 — 별도 리뷰어 · code review 명령 · REVIEW.md · classifier (AI Labs 전달, [[tech-bridge-ai-labs-claude-code-verification-review-loop]])

[[ai-labs|AI Labs]](설명란 근거)가 Claude Code 팀의 코드 리뷰 글(⚠️ 열어 보지 않음)을 요약한다. **모두 발표자의 2차 전달**이다.

- 팀 관행: 변경 전 *"run something that proves it works and to show them the result instead of just saying it's done"*(02:25~02:28), **별도 reviewer 에이전트**가 사람보다 먼저 모든 변경을 본다(05:06~05:14), **classifier** 에이전트가 변경마다 리뷰 깊이를 정한다(09:09~09:13), 같은 실수를 반복하면 *"they change the instructions Claude reads"*(08:20~08:22), 50회+ 왕복 사례 뒤 루프 세 규칙 → [[review-loop-termination]], 그리고 *"can undo almost anything they release in minutes, and that's what lets them read less"*(11:42~11:46).
- ⚠️ 제품 진술(미확인): *"That review agent is only available on the team and enterprise plans for now, but a lighter version already comes with Claude code as the code review command."*(05:17~05:26) — effort level이 낮으면 가장 확신하는 것만 보고(05:35~05:39). 기사는 `REVIEW.md`에 규칙을 쓰라고 하지만 *"By default, this file isn't read unless you ask Claude to do so"*(05:47~05:52)라 발표자는 CLAUDE.md에서 링크한다.
- AI Labs 구현은 Claude Code의 스킬 · 훅 · 서브에이전트 조합이다(완료 차단 훅, 코드 읽기 차단 훅, fresh context 서브에이전트) → [[hook-enforced-workflow]] · [[code-blind-first-user-test]].

## 2026-11-03 — 백그라운드 에이전트 요약의 숨은 사용량 · fork 서브에이전트 ([[tech-bridge-better-stack-claude-code-agent-summary-cost]])

[[better-stack|Better Stack]](설명란 근거)의 화자가 OpenTelemetry export를 켜고 요청을 **query source**로 묶어, 백그라운드 에이전트 패널의 상태 요약(agent summary)이 얼마나 쓰는지 쟀다. ⚠️ 모두 화자 측정(각 1회) · 전달이다.

- 동작(화자 관찰): 일하는 에이전트마다 *"summarized every 30 seconds"*(02:21), 매번 대화 전체를 보내 호출당 약 40,000 입력 토큰 → 약 130 출력 토큰, 요약도 Opus로 돈다(01:28~01:34). 트랜스크립트(JSONL)에 안 남아 ccusage 같은 집계에서 빠진다(01:47~01:56) → [[hidden-harness-calls]].
- 비중: 화자 최악 테스트 12% · 현실 테스트 약 8%, Flamerix 15~20%, HN에 답한 Claude Code 팀원 *"about 2% of the cost last week and about 6% in the terminal"*(02:04~02:08).
- 끄기: *"There is no setting for this."*(03:18~03:20) fork 서브에이전트 설정을 0으로 하면 요약도 사라지지만 대화 · 캐시를 물려받는 fork를 잃는다(설정 이름 · 형식 미발화) → [[fork-subagent]]. 다른 우회는 Flamerix의 [[bun|Bun]] preload 스크립트(`setTimeout` 훅) — 화자는 설치 명령이 최신판을 curl하니 *"read it and pin your own copy"*(04:11~04:13)라고 경고한다.
- 맥락: 사용량 한도가 빨리 닳는다는 불만 속에 10-28 Claude Code 리드가 *"no single root cause"* 라고 했고(02:59, 이름 미발화), 8월 GitHub 이슈는 *"still open with no reply from Anthropic"*(03:14~03:16)이라고 화자는 전한다.

## 2026-11-03 — 매니저 봇 아래의 작업자, 그리고 "머지 PR 2배 · revert 40%↓" 전달 ([[tech-bridge-rob-shocks-grokbot-manager-coding-agents]])

[[rob-shocks|Rob Shocks]](설명란 근거)는 [[grokbot|GrokBot]]을 오케스트레이터로 두고, Claude Code를 **구독으로 돌리는 작업자**로 쓴다. *"I much prefer offload to the subscription that I have with Cloud Code[=Claude Code] or Open Code."*(02:34~02:38) *"Rockbot will kick off Cloud Code headless with the model that I picked."*(08:46~08:48) → [[manager-bot-coding-agent-split]]. ⚠️ Anthropic 수치 전달(출처 미발화): *"their merged pull requests to Claude code more than doubled. And the share that they had to revert fell by more than 40%."*(06:19~06:26, 6~9월) 11-02 AI Labs 편의 수치와 범위가 다르다 → [[automated-code-review]].

## 2026-11-04 — 플러그인 훅으로 도구 끄기 · 세션 기록 재사용 ([[tech-bridge-ai-labs-token-economizer]])

[[ai-labs|AI Labs]](설명란 근거)가 [[microsoft|Microsoft]] 플러그인 [[token-economizer|Token Economizer]]를 Claude Code에 설치해 보여 준다. ⚠️ 동작은 발표자 설명, 수치는 전달 · 특정 프로젝트의 측정이고 저장소는 열어 보지 않았다.

- **플러그인 표면**: 세션 시작 · 메시지 · 도구 사용 후 · 세션 끝에 훅이 돈다(04:42~05:18) → [[hook-enforced-workflow]].
- **도구 비용**: *"Claude code loads a lot of tools into every session."*(03:18~03:22) 데모 프로젝트에서 276개를 끄면 메시지당 약 34,300 → 24,400 토큰(09:47~09:54, 수정판) → [[usage-based-tool-pruning]].
- **세션 기록**: *"But Claude Code already saves all your sessions in the main.claud folder for 30 days"*(07:06~07:11). 발표자는 이 기록을 학습 재료로 쓰도록 플러그인을 고쳤다. ⚠️ 30일 보관은 발표자 진술이고 위키가 확인하지 않았다. 이 기록의 집계 한계는 [[hidden-harness-calls]]의 JSONL 절 참조.
- **Microsoft 시험 전달**: *"On Claude Code, Sonnet 5 cost 23.6% less and Opus 4.8 cost 30.9% less."*(01:17~01:22) ⚠️ `en` · ko는 모델을 Sonnet 3.5 · Opus 3으로 바꾼다.

## 2026-11-05 — 입문자가 보는 표면: 앱 · 세 모드 · 더하기 버튼 ([[tech-bridge-nick-saraev-shortest-claude-code-course]])

[[nick-saraev|Nick Saraev]](설명란 근거)의 4:48 입문 해설은 CLI가 아니라 **데스크톱 앱의 탭**으로 소개한다. 채팅은 *"it can't actually change any of your files."*(00:37~00:39), *"Claude Code can, and that's the one we want to use today."*(00:41~00:43)

- **모드**: Manual · Plan · Auto. 권고는 *"I recommend sticking with auto for virtually everything."*(01:56~01:58) ⚠️ 입문자에게도 같은 권고이고 예외를 말하지 않는다. 위 Permission modes 절과 함께 읽는다.
- **구성 요소**: effort 설정, `/init`으로 만드는 CLAUDE.md, 오른쪽 브라우저 패널, 더하기 버튼의 커넥터, 예약 작업, 휴대폰 Remote Control, 아티팩트를 한 번씩 짚는다.
- ⚠️ *"You can also install custom plugins and now mods"*(03:51~03:53) — mods의 동작은 한 문장뿐이고 위키가 확인하지 않았다. 약 $20이라는 요금과 화면은 설명란이 제작 시점 설명이라고 밝힌다.

## 2026-11-13 — 다섯 가지 일의 이양 · 모델 선택 가이드 ([[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]] · [[tech-bridge-addy-osmani-which-claude-model]])

**모범 사례 재작성**([[lydia-hallie|Lydia Hallie]] 발표 해설): 사람이 하던 조종 · 승인 · 거절 · 확인 · 시작이 각각 모델(CLAUDE.md는 *저장소를 읽어 알 수 없는 것만*) · auto mode(기본 권한 모드, 믿는 대상을 평문으로 설정) · 거절 규칙과 샌드박스 · 클라우드 세션(샌드박스는 셸 명령만 덮음) · 훅(**exit 2** 여야 되돌아가 고침) · CI와 새 컨텍스트 Claude 리뷰 · 지휘자 세션(베타, 이름 미확정)으로 옮겨 갔다 → [[human-loop-roles-relocation]].

**모델 설정**([[addy-osmani|Addy Osmani]] 가이드 해설): 기본 모델은 Opus 5.5 · 시작 effort medium(Sonnet · Fable도 Claude Code에서는 medium으로 시작). `/effort` 로 현재 설정 확인, 모델 전환은 작업 경계에서 먼저 `/compact`(캐시가 모델에 묶임), 내장 Explore 서브에이전트는 세션 모델을 따르니 Haiku로 지정한 Explore를 직접 정의, `/model` 로 두 모델에 같은 작업을 돌려 `/usage` 비교 → [[reasoning-effort-levels]] · [[model-mixing-economics]].

⚠️ 둘 다 해설자 요약이고 위키는 공식 문서(best practices · sandboxing · hooks · model config)를 열지 않았다.

**2026-11-18 — Fable 5.2 종합 해설의 Claude Code 조각**([[tech-bridge-fable-5-2-start-with-opus]], ⚠️ 해설 전달): 서브에이전트 정의 파일의 한 줄로 작은 모델을 지정한다(04:02, ASR *모델 하이쿠* → `model: haiku` 추정). 기본 탐색 에이전트 Explore는 *"요즘 버전에서는 늘 하이쿠로 돌지 않고 세션 모드를 따라갑니다. API 기준 상한은 오퍼스입니다."*(04:08~04:12)[=세션 모델을] — 11-13 가이드 해설에 **상한이 Opus** 라는 조각이 더해진다. 기본 effort가 medium이라 [[fable-5-2|Fable 5.2]]를 오래 혼자 돌릴 때는 high로 올리라는 권고, 모델 전환은 작업이 한 덩어리 끝난 자리에서 compact 뒤에(추론은 따라오지 않는다) → [[reasoning-effort-levels]] · [[prompt-caching]].

## 2026-11-20 — 경쟁사 CEO의 인정: *여섯 달 만에 IDE가 밀려났다* ([[tech-bridge-nadella-pragmatic-engineer-after-code-is-cheap]])

[[microsoft|Microsoft]] CEO [[satya-nadella|Satya Nadella]]가 The Pragmatic Engineer 인터뷰에서 코딩 도구의 무게중심이 IDE에서 터미널로 옮겨 간 계기로 Claude Code를 꼽았다고 한국어 해설이 전한다(제목 *클로드 코드에 한 방 맞은 MS CEO*). 진행자의 구도: *"커서가 나온 뒤에도 코파일럿은 나란히 달렸습니다. 그런데 2025년 클로드 코드가 나옵니다."*(00:48~00:52) Nadella 원음(en-orig 단일 트랙): *"I mean, that I think was the transformation in 6 months or so."*(01:46~01:48) 해설이 붙인 설명은 *"터미널에서 일을 통째로 맡기는 방식이죠."*(00:15~00:16)

⚠️ **Claude Code라는 이름을 Nadella가 직접 말한 문장은 캡션으로 확인되지 않는다** — ko-orig는 그 자리(00:07~00:15)가 비고, 원음 발췌는 *"truly made the CLI as a form factor"* 라는 문장 중간부터 잡힌다. 이름은 제목 · 설명란 · 더빙 ASR에서 온다. Nadella는 IDE가 끝났다고 보지는 않는다(*새 종류의 모델이 오면 다시 태어날 수도*). → [[github-copilot]]

## 2026-11-23 — 만들던 사람의 회고: *Bash면 충분하다* 는 틀렸다 ([[tech-bridge-thariq-shihipar-human-folder-unacceptable]])

Claude Code 팀에 1년 넘게 있다가 10월 말 떠난 [[thariq-shihipar|Thariq Shihipar]]의 발표 해설(원음 무캡션, 내레이션 전달).

- **설계의 중심.** *"클로드 코드는 배시 도구를 중심으로 만들어졌습니다. 그러니 모든 걸 CLI로 바꾸면 된다는 말이 돌았습니다."*(01:12~01:17)[=Bash] *"MCP마저 CLI로 감싸자는 이야기까지 나왔습니다."*(01:17~01:20)
- **그가 오답으로 꼽는다.** *"첫 번째 오답은 배시면 충분하다."*(01:10) 지금은 — *"지금 모델은 도구 호출과 스킬, 필요할 때만 꺼내 보는 점진적 공개, 코드 모드까지 고루고루 잘 씁니다."*(01:44~01:48) ⚠️ 왜 틀렸다고 보는지의 원음(01:22~01:44)은 무캡션.
- **쓰는 방식에 대한 경고.** 자기 게임을 통째로 맡겼더니 캐릭터가 무엇을 하는지 모르게 됐다는 고백과, 그 처방으로 내놓은 [[human-readable-folder|사람이 읽는 폴더]] — *"복잡한 기본 블록은 여전히 클로드가 만듭니다. 다만 그걸 어떻게 엮을지는 그가 읽고 고칩니다."*(10:01~10:05) 사람이 읽는 층에서는 Cursor의 Tab 자동 완성을 많이 쓴다고 한다(09:18~09:20).

⚠️ 제품의 현재 방침이 아니라 떠난 사람의 회고다. Anthropic의 공식 입장은 이 소스에 없다.

## 2026-11-24 — 회사 연표에서의 자리: 3.5 Sonnet 다음 ([[tech-bridge-anthropic-founders-secret-making-of-anthropic]])

[[anthropic|Anthropic]] 창업사 해설이 이 도구를 모델 계보의 결과로 놓는다: *"몇 달 뒤 클로드 3.5 소네트부터는 모델이 프로그래밍에 쓸만해졌습니다."*(06:55~06:57) 그 뒤에 *"나온 도구가 클로드 코드입니다."*(06:59~07:02) 제품 방향 논쟁은 창업 초기부터 있었다고 한다 — *"순수한 챗봇이냐, 소프트웨어 엔지니어링이냐."*(04:33~04:35) *"결론은 둘 다 잘해야 한다는 것이었습니다."*(04:36~04:38)

⚠️ 해설 전달. 이어지는 창업자 발언(07:09~07:23)은 무캡션이고 출시 시점은 캡션에 없다.

## 2026-11-27 — MCP 서버가 싣고 온 스킬과 되묻기를 받는 클라이언트 ([[tech-bridge-chase-ai-mcp-2-0-biggest-upgrade]])

[[chase-ai|Chase AI]]의 GitHub MCP 데모(한국어 해설 전달).

- 조건: *"클라우드 코드 2.1.331 버전 이상이면 터미널과 데스크톱에 모두 됩니다."*(06:22~06:26)[=Claude Code] Skills over MCP는 Pro · Max · Ultra 요금제에서 기본으로 켜져 있다고 한다(공개 베타).
- 스킬: *"슬래시 깃허브를 치자 스캔 목록이 쭉 뜹니다."*(06:33~06:36)[=스킬 목록(추정)] — 서버가 보낸 스킬이 슬래시 명령으로 보인다.
- 되묻기: *"클라우드가 삭제 도구를 부르자 서버가 끼어듭니다. 저장소 이름을 정확히 쳐야 하고 안 치면 아무것도 지워지지 않습니다."*(07:03~07:08) → [[mcp-elicitation]]

위 11-23 절의 *Bash면 충분하다는 틀렸다* 와 나란히 놓을 만하다 — 그쪽은 만들던 사람의 회고이고 이쪽은 쓰는 사람이 CLI에서 MCP로 다시 기우는 장면이다(*"it might be worth it to start transitioning from CLIs to MCPs, or at least think about it."*(08:15~08:18)). ⚠️ 두 소스가 서로를 언급하지는 않는다. 버전 번호는 내레이션 발화이고 릴리스 노트로 확인하지 않았다.

## 2026-12-01 — Bun의 AOT 컴파일러로 빌드한 Claude Code: 시작 2.2배 · 메모리 4.4배 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- *"번은 클라우드 코드가 돌아가는 런타임입니다."*(00:34~00:35)[=Claude Code]
- 결과: *"이 코드로 클라우드 코드는 시작이 2.2배 빨라지고 메모리는 4.4배 줄었습니다."*(00:16~00:19)[=Claude Code] — *"클로드 코드 시작 시간은 430ms에서 194ms로 줄었습니다."*(02:23~02:27) *"메모리는 158MB에서 36MB로 목표였던 30MB에 거의 다 왔습니다."*(02:29~02:34)
- 왜 필요했나: *"클라우드에서 클라우드 코드 세션이 수없이 돌면 세션마다 같은 코드를 또 번역합니다. 그 낭비를 없애려는 겁니다."*(01:17~01:22)
- **Rust로 다시 쓰지 않은 까닭**: *"클라우드 코드의 테스트는 다릅니다. 소스 코드를 직접 불러와서 러스트로 옮기면 테스트부터 다시 써야 합니다."*(01:44~01:48)[=Claude Code] — Claude Code의 테스트가 소스를 직접 불러오는 꼴이라, 언어를 바꾸면 테스트부터 다시 써야 한다는 설명이다. ⚠️ 뒷부분(01:51~02:18)은 무캡션.
- 테스트 규모: *"클로드 코드 테스트 56만 개, 자바스크립트 표준 테스트 53,000여 개. 여기에 웹킷, 번, 노드 테스트까지."*(03:49~03:54)[=WebKit · Bun · Node] — 검증에 쓴 것 가운데 Claude Code 자신의 테스트가 가장 많다.
- **만든 도구이자 만들어진 대상**: *"이 컴파일러는 클로드 코드가 만들었고 그 컴파일러로 빌드한 클로드 코드가 다시 컴파일러를 만들었습니다."*(10:17~10:21)
- 진행 보고를 시켰다: *"그래서 그는 클라우드 코드에 한 시간마다 슬랙에 진행 상황을 올리라고 시켰습니다."*(07:20~07:23)[=Claude Code · Slack]
- 서브에이전트 쓰는 방식의 변화: *"일하는 방식도 바뀌었습니다. 예전엔 조사, 계획, 작성, 리뷰마다 새 에이전트를 띄웠습니다. 지금은 아이디어 하나에 서브 에이전트 하나가 며칠씩 붙습니다."*(08:41~08:48)

→ [[bun]] · [[jarred-sumner]]

## 2026-12-01 — 서버가 보낸 스킬을 받는 쪽: 표기 · 훅 · 버전 허용 물음 ([[tech-bridge-rob-shocks-skills-over-mcp-tools-and-how-to]])

[[rob-shocks|Rob Shocks]]의 영상을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발췌 자리 여섯 곳 약 2분 4초 — 영상의 24%가 무캡션. 원본 영상 · Anthropic 글 · 문서는 미열람).

- 첫 장면: *"클라우드 코드에 슬래시 에크미 옵스를 치자 환불 처리와 배포 스킬이 나옵니다."*(00:02~00:06)[=Claude Code에 `/acme-ops` 를] *"이 컴퓨터 어디에도 깔지 않은 스킬입니다."*(00:08~00:09)
- 표기: *"클라우드 코드 변경 기록에도 적혀 있습니다."*(01:50~01:51)[=Claude Code 변경 기록] *"서버에서 온 스킬은 서버 이름 콜론 스킬 이름으로 슬래시 메뉴에 뜹니다."*(01:51~01:55) — 위 11-27 절의 *슬래시 깃허브* 장면과 같은 동작이다.
- 훅과 승인: *"클라우드 코드에는 스킬의 셸 명령을 불러오는 순간 거부할 su 있는 후기가 생겼고 관리자는 서버를 한 번에 승인할 수 있습니다."*(07:09~07:14)[=Claude Code · 거부할 수 있는 훅]
- 버전: *"클라우드 코드 문서를 보면 자동 모드가 아닐 때는 서버 스킬을 처음 쓸 때 이 버전을 허용할지 묻고 서버가 스킬을 바꾸면 다시 묻습니다."*(07:15~07:22)[=Claude Code 문서]

⚠️ 설명란은 *Claude Code v2.1.332 릴리스* 를 링크하고, 위 11-27 절의 내레이션은 *2.1.331 버전 이상* 이라고 했다. 두 번호의 관계(어느 판에 무엇이 들어갔는지)는 어느 쪽 캡션에도 없고 위키는 릴리스 노트를 열지 않았다. 자동 모드에서의 동작은 발화되지 않았다. → [[mcp-skill-distribution]] · [[prompt-injection]]

## 2026-12-01 — Simon Willison의 삐 소리 찾기: 기기 다섯 대로 40cm 안 ([[tech-bridge-simon-willison-coding-solved-why-harder]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 원음 자리 세 곳은 한국어 번역 투 캡션으로만 남았고 나머지 발췌 자리 열세 곳 약 5분 25초 — 영상의 45%가 무캡션).

- *"두 번째 장면은 집 안에 삐 소리입니다. 풀지 않은 상자로 가득한 방에서 뭔가가 막 띠엄띠엄 삐 소리를 냈습니다."*(05:10~05:16)[=띄엄띄엄]
- *"상자를 다 뜯는 대신 그는 클로드 코드에게 소리 위치를 찾는 시스템을 만들게 했습니다."*(05:17~05:21)[=Claude Code] *"아이패드 두 대, 휴대폰, 노트북 두 대가 서로 소리를 주고받으며 자리를 잡고 귀를 기울입니다."*(05:21~05:27)
- *"결과는 40cm 안. 그 자리 상자 더미에서 배터리가 다 된 낡은 일산화 탄소 경보기가 나왔습니다."*(05:28~05:33)
- 〔원음 자리 · 한국어 캡션〕 *"웹 소켓과 웹 오디오는 어 그게 가능했습니다."*(06:02~06:04)[=WebSockets · Web Audio] *"하지만 그게 가능했다는 걸 알았기 때문에 저는 비교적 짧은 시간 안에 에이전트에게 시스템을 구축해 달라고 요청할 수 있었습니다."*(06:11~06:17)
- 내레이션의 정리: *"AI가 코드를 쓰는 시대에도 무엇이 가능한지 아는 건 여전히 사람의 실력이라는 겁니다."*(06:18~06:21)

코드베이스 작업이 아니라 **한 번 쓰고 버릴 측정 시스템** 을 만들게 한 사례다. 요점은 도구가 아니라 시킨 사람 쪽에 있다 — 브라우저의 WebSockets와 Web Audio로 된다는 것을 알았기에 시킬 수 있었다. ⚠️ 설명란은 본인 글 *Locating the source of a mysterious beep with Claude* 를 링크한다. 위키는 열지 않았고, 걸린 시간 · 측위 방식은 캡션에 없다.

## 2026-12-22 — 잠들기 전 맡기고 아침에 폰으로 읽는다 (Mitchell Hashimoto, [[tech-bridge-mitchell-hashimoto-ghostty-creator-new-terminal-rex]])

한국어 해설(내레이션 전달, 인터뷰 원음의 글자는 캡션에 0 — 발췌 자리 열 곳 약 4분 45초 — 영상의 47%가 무캡션).

- *"어제 밤 클로드 코드에 맡긴 문제도 열어 보여 줍니다. 출시할 것도 정식 제안서도 아닙니다."*(03:30~03:34) *"데이터가 많은 문제라 다이어그램까지 그려 달라고 해 두고 아침에 폰으로 읽습니다."*(03:35~03:39)
- 출발점의 시간 기준으로도 나온다: *"고스티를 시작한 건 클라우드 코드가 나오기 2년 전입니다."*(01:18~01:20)[=Claude Code]
- 같은 편의 새 터미널 [[rex-terminal|Rex]]는 폰에서 새 탭을 열어 맥의 탭에서 *클라우드* 를 띄우는 장면을 보여 준다 — ⚠️ Claude(Code)인지 cloud인지 판독하지 못했다.

## 2026-12-22 — 로그인 예제로 본 운영 세부: 저장된 허용 규칙 · 샌드박스 밖 파일 도구 · 클라우드 작업과 설정 파일 ([[tech-bridge-lydia-hallie-best-practices-blog-login-example]])

[[lydia-hallie|Lydia Hallie]]의 글 *Rethinking Claude Code best practices* 의 한국어 해설(내레이션 전달, 원문 미열람). 11-12의 발표 해설에 없던 운영 세부가 넷 나온다.

- **저장된 허용 규칙은 auto mode 분류기를 건너뛴다**: *"혹시 예전에 허용하고 다시 묻지 말라는 버튼을 누른 적 있으신가요? 그때 저장한 규칙이 남아 있을 수 있어요."*(03:44~03:51) *"예를 들어 깃 푸시 뒤에 뭐가 붙든 허용해 뒀다면 강제로 덮어 쓰는 옵션까지 통과합니다."*(03:53~03:57)[=git push]
- **Claude의 파일 도구는 샌드박스 밖**: *"게다가 클로드가 직접 쓰는 파일 도구는 이 울타리 밖에서 돌아갑니다."*(05:07~05:11)
- **클라우드 작업은 저장소의 Claude 설정 파일을 읽지 않는다**: *"이 기능으로 띄운 클라우드 작업은 저장소 안에 둔 클로드 설정 파일을 읽지 않는다고 리디아가 집습니다."*(08:38~08:44)[=짚습니다] *"프로젝트 지침은 전달되지만 거기에 테스트를 꼭 돌리라고 써둬도 결국 말로만 부탁입니다."*(08:45~08:49)
- **지침 점검 도구**: *"뭘 지울지 애매하면 닥터 프롬프트 오딧을 실행해 봅니다. 지금 쓰는 모델을 기준으로 지침 파일과 스키마를 훑어줍니다."*(02:37~02:46) ⚠️ 이름은 판독 미정(더빙 *Doctor Prompt Audit*).
- 과잉 순응: *"클로드가 말을 너무 잘 들어서 생기는 문제죠."*(02:19~02:21) — 지침 파일의 *반드시* 가 원래 쓰지 않을 곳에까지 도우미 함수를 끌어온다.

## 2026-12-22 — Claude Code 팀의 목표: 대부분의 PR을 작성자 혼자 합친다, 단 되돌림 · 장애 없이 ([[tech-bridge-anthropic-path-to-ai-native-sdlc-where-to-start]])

Anthropic의 AI-native SDLC 도입 가이드 해설. 한국어 해설(Anthropic 글을 옮긴 내레이션 — 원음 발췌 없음, 무캡션 구간 없음).

- *"실제로 클로드 코드 팀은 대부분의 PR을 작성자 혼자서 합칠 수 있게 하자는 목표를 세웠습니다."*(03:31~03:36) *"되돌리는 일도, 장애도 내면 안 된다는 겁니다."*(03:38~03:40)
- 결과: *"합친 PR 수는 두 배를 넘겼고 그중에서 다시 되돌려야 했던 비율은 40% 넘게 줄었다고 합니다."*(03:45~03:52) ⚠️ 기간 *6월부터 9월까지* — 연도는 캡션에 없다.
- 도입 조건으로서: *"적어도 한 팀은 매주 실제 업무에 클로드 코드를 쓰고 있습니다."*(01:26~01:31) *"이제 클로드가 고친 코드로 프로그램을 만들고 테스트까지 돌릴 수 있게 합니다. 명령 한 번이면 되도록 해 두는 겁니다."*(02:05~02:12)

속도(합친 PR 수)와 품질(되돌림 비율)을 함께 보는 목표의 실례로 나온다. → [[target-plus-floors]] · [[longest-wait-first]]

## 2026-12-20 — 팀 코드의 약 90%, 그리고 처음 맡길 일의 순서 ([[tech-bridge-addy-osmani-testing-for-coding-agents]])

[[addy-osmani|Addy Osmani]]의 X 글 *Testing for coding agents* 의 한국어 해설(내레이션 전달, 글 미열람).

- *"클로드 코드 팀에선 코드의 약 90%를 AI가 씁니다."*(00:00~00:02)
- 첫 요청: *"우선 프로젝트 코드를 읽고 사용자가 여기서 하는 중요한 일들을 뽑아달라고 합니다. 이 목록은 직접 읽어보세요."*(07:09~07:16) → 브라우저 테스트 도구(Playwright)와 결제 테스트 하나 → *"실패하면 뭘 고치기 전에 테스트가 틀렸는지 앱이 틀렸는지부터 물어보세요."*(07:49~07:54)
- 지침 파일 + 훅: *"작업을 마칠 때 검사를 돌리고 허락 없이 테스트를 고치려 하면 막도록 설정하는 거죠."*(08:17~08:21) ⚠️ *"다만 이 훅은 일부 편집 도구에만 적용됩니다."*(08:21~08:23) → [[hook-enforced-workflow]]
- *"오스만이는 이렇게 스스로 검사하고 고칠 수 있어야 클로드를 수십 개씩 동시에 돌릴 수 있다고 설명합니다."*(08:41~08:44) → [[agent-runnable-tests]]

*약 90%* 는 팀 내부 사람의 글을 내레이션이 옮긴 수치이고 측정 방법은 캡션에 없다.

## 2026-12-22 — Addy Osmani의 작업 방식: 한 문단 · verify 스킬 · /goal · 조정자 · CLAUDE.md ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

[[addy-osmani|Addy Osmani]]의 X 글 해설. 한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- 한 문단으로 크게 맡기기: *"이 게임도 쉰 번 주고받는 대신 이런 문단 하나로 시작하면 된다고 합니다."*(00:34~00:37)
- verify 스킬: *"앱을 켜서 확인하는 순서는 베리파이라는 스킬로 적어둡니다. 그러면 클로드가 코드를 커밋하기 전에 알아서 꺼냅니다."*(02:45~02:51)[=verify]
- `/goal`: *"질 수 있게 되면 목표를 걸 수 있습니다. 골이라는 명령입니다."*(03:14~03:18) *"클로드가 한 차례 일을 마칠 때마다 두 번째 모델이 검사하고 목표에 못 미치면 돌려보냅니다."*(03:28~03:33) *"검사하는 모델은 대화 내용만 볼 수 있습니다. 그래서 증거를 대화에 찍어두게 해야 합니다."*(03:33~03:37)
- 조정자: *"조정자를 맡은 클로드 하나에게만 말합니다."*(06:19~06:22) *"내 컴퓨터에서 여럿을 돌릴 때는 받은 편지함처럼 봅니다. 나를 기다리는 것부터 열어보면 됩니다."*(06:50~06:54)
- CLAUDE.md: *"대화가 길어지면 클로드는 앞부분을 요약하고 이어갑니다. 이때 가장 쉽게 사라지는 게 이유입니다."*(07:29~07:33) *"요약한 뒤에도 다시 읽는 파일이니까요."*(07:46~07:47)

⚠️ `/goal` 의 동작(두 번째 모델 · 대화 내용만 봄)은 내레이션의 설명이다 — 설명란의 Claude Code 문서는 위키 미열람.

## 2026-12-21 — 1년째 100%, 리뷰와 머지 결정도 자동, 코드는 약 10배 · 장애는 감소 ([[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 무캡션 없음 — 영어 인용은 en-orig의 원음 자리, ko-orig도 같은 영어를 잡았다. 화자 표시는 없어 문맥으로 정했다).

- *"It's actually been 100%for better or worse."*(00:53~00:56) — Claude Code의 코드를 Claude가 쓰는 비율.
- 자동화된 칸: 리뷰(*"This is now fully automated."*(02:31)) · 머지 결정 · 아직 아닌 칸은 유지보수.
- 중얼거림에서 사내 빌드까지: *"It uh put up the code. Another quad reviewed the code. Uh, another quad scanned for security. Another quad scanned for privacy stuff."*(03:48~03:54)[=Another Claude] *"It passed all these checks, and uh, another quad approved it; and then it landed, and then it went into the employee build"*(03:54~04:00)
- 결과: *"It was up like 10x since the beginning of the year or something. I forget the exact number. But over that same time, the incidents are way down."*(00:08~00:14) → [[beats-human-default-switch]]
- ⚠️ 데스크톱 앱에서 사내 시험 중인 기능이라는 것 외에 기능의 이름은 캡션에 없다.

## 2026-12-23 — Rust 부품을 TypeScript로 되돌렸더니 더 빨랐다 ([[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 구조(내레이션): *"클로드 코드의 몸통은 타입스크립트로 짜여 있고 일부 부품은 러스트로 만들어 붙여 놓았습니다."*(04:30~04:34) 두 언어의 경계를 오가는 데서 시간을 잃었다.
- `@`로 파일 이름을 찾는 퍼지 검색을 [[boris-cherny|Boris Cherny]]가 Claude에게 TypeScript로 다시 쓰게 하고 실제 코드로 프로파일링하며 다듬었다: *"I think it became also like 80 or 90% faster than Rust code."*(05:13~05:17) ⚠️ 본인의 기억이고 측정 조건은 없다.
- → [[zero-cost-language-migration]](신규). 12-01의 *Claude Code를 통째로 Rust로 옮기지 않은 까닭*([[model-proof-tests]])과는 범위가 다르다 — 이쪽은 부품 하나다.

## 2026-12-23 — 커스텀 서브에이전트에서 agent tool로 ([[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 약 1년 전 유행한 방식은 `.claude/agents`에 역할을 적은 마크다운을 두는 것이었다: *"front end engineer agents and back end engineer and designer, PM."*(07:47~07:50) 지금은 *"this is not the best way to do stuff."*(08:01~08:03) ⚠️ 기능을 없앴다는 말은 아니다.
- 대신: *"We made a new tool called the agent tool that Claude can call to create a sub agent for itself."*(08:26~08:31) 이어서 모델 · effort 수준 · 생애주기를 Claude가 정할 수 있게 넓혔다(08:32~08:47).
- → [[agent-topologies]](신규) · [[dynamic-workflows]]

## 2026-12-24 — 시스템 프롬프트 · 플랜 모드 · 벡터 DB를 걷어 냈다 ([[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

| 걷어 낸 것 | 원음 |
|---|---|
| 시스템 프롬프트 | *"when we shipped uh Opus 5, we deleted like 80% of the system prompt."*(01:40~01:44) Opus 5.5에서 다시 *"another 20, 30, 50%, something like that"*(01:47~01:50) |
| 코드 검색용 벡터 DB | *"You just have text files and you grep and that's actually enough."*(08:33~08:36) |
| 메모리 전용 도구 | *"It's just text files."*(07:38) |

- 끝점은 제품 자신이다: *"You just need some very, very, very simple harness."*(02:59~03:00)
- 더한 것도 있다. 에이전트끼리 파일에 쪽지를 남기는 것을 보고 메시지 도구를 만들었다(내레이션). ⚠️ 플랜 모드는 [[boris-cherny|Boris Cherny]] 본인이 안 쓴다는 말이고, 기능을 없앴다는 말은 캡션에 없다.

## 2026-12-24 — 한 집만을 위한 앱과 기능 요청 양식 ([[tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]가 Claude로 만든 스마트 전구 앱: TestFlight 설정까지 *"it used computer used to set this up."*(01:59)[=computer use]
- 가족의 요청 고리: *"Claude built this form and she puts stuff into the form that goes to Claude"*(02:29~02:32) 구현과 새 빌드까지 약 30분이다. ⚠️ 원음은 *Claude* 라고만 하고 어느 제품인지는 밝히지 않는다.

## 2026-12-25 — 프로젝트: 창 여섯 개에서 한 층 위로 ([[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 만든 사람이 꼽은 한계는 여섯 개다: *"by the time you start the sixth one, the first one needs your attention and so you go back."*(06:51~06:55)
- [[claude-code-projects|Claude Code 프로젝트]](신규)에서는 맡은 Claude 하나와만 말한다: *"it's Claude that fans out work to other Claudes."*(00:49~00:52)
- 하루가 바뀐 까닭으로 해설은 더 긴 자율 작업과 auto mode를 든다.

## 2026-12-27 — 로드맵을 접은 팀 ([[tech-bridge-boris-cherny-software-singularity-what-is-left]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 Cherny의 개인 블로그 글(2026-12-21)이고 원문을 열어 숫자를 대조했다. ⚠️ 자기 보고다.

- 반년치 로드맵이 4~6개월, 2~3개월, 한 달로 줄어들자 *"결국 이 팀은 장기 개발 계획을 짜는 일을 접었습니다."*(00:51~00:53) 목표와 접근 방식만 함께 정한다. → [[software-singularity]](신규)
- [[anthropic|Anthropic]]에서 합쳐진 코드 가운데 Claude의 몫: 2025년 2월 출시 때 몇 퍼센트, *"열 다섯 달 뒤엔 80%를 넘겼습니다."*(02:40~02:41) 지금은 거의 100%다.
- 위 12-21 절의 *1년째 100%* 는 팀과 본인의 이야기이고, 여기 80%와 100%는 회사 전체의 비율이다(원문: *the code merged at Anthropic*).

## 2026-12-28 — 만든 사람의 설정: 프로젝트 · 클라우드 · auto mode · 루틴 ([[tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[boris-cherny|Boris Cherny]]의 X 글이고 위키는 열지 않았다.

- 네 가지가 한 묶음이다. [[claude-code-projects|프로젝트]]가 일을 나누고, 클라우드가 노트북 없이 돌리고, auto mode가 허락을 대신 판단하고, 루틴이 되풀이되는 일을 맡는다.
- 모든 세션에 GitHub, Slack, Google 문서, Datadog, BigQuery를 연결해 둔다.
- 실험 중인 것은 제품 원칙, 디자인 원칙, 보안 문서를 코드 옆에 두는 방법이다. 없으면 *"최악을 상상하고 지나치게 조심할 수 있거든요."*(06:02~06:06)
- 낯선 코드는 설명 영상을 만들어 달라고 한다.
