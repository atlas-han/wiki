---
title: Brain–Hands Decoupling
type: concept
category: architecture
tags: [agent-infrastructure, decoupling, sandbox, harness]
related: [agent-harness-design, pets-vs-cattle, context-resets-and-compaction, sutton-bitter-lesson, model-context-protocol, intelligence-as-infrastructure, humanoid-robot-scaling, always-on-agent-architecture]
first-seen: anthropic-managed-agents
sources: [anthropic-managed-agents, tech-bridge-jensen-huang-g20-agi, tech-bridge-altman-astra-hardware, tech-bridge-elon-musk-g20-ai-future, tech-bridge-vercel-rauch-agentic-workflow, tech-bridge-lee-robinson-always-on-agents, tech-bridge-claude-managed-agents-workshop-1, tech-bridge-claude-managed-agents-workshop-2, tech-bridge-lance-martin-old-prompts-make-claude-worse, tech-bridge-elon-musk-tim-pool-already-in-singularity]
created: 2026-05-25
updated: 2026-12-22
---

# Brain–Hands Decoupling

LLM 에이전트 시스템을 **brain**(Claude + harness, 결정 주체)과 **hands**(sandbox·외부 도구, 실행 주체)로 분리하고, 둘이 좁은 인터페이스를 통해서만 통신하게 만드는 설계 원칙. [[anthropic-managed-agents]]의 메인 모티프.

## 단일 컨테이너 모델의 문제

초기 [[managed-agents|Managed Agents]]는 session·harness·sandbox를 한 컨테이너에 묶었다. 결과:

- 컨테이너가 죽으면 **세션 손실** — 컨테이너가 [[pets-vs-cattle|pet]]이 됨
- Hang 시 nursing 필요. 디버깅 채널이 WebSocket 이벤트뿐이라 harness 버그, 패킷 드롭, 컨테이너 offline이 *동일하게 보임*
- Customer VPC와 연결하려면 network peering 강요 — harness가 "리소스가 옆에 있다"는 가정을 인코딩

## 분리 후 구조

| 컴포넌트 | 인터페이스 | 특성 |
|---|---|---|
| **Brain** (Claude + harness) | session·sandbox에 외부 호출 | stateless, cattle |
| **Hand** (sandbox/tool) | `execute(name, input) → string` | cattle, swappable |
| **Session** | `emitEvent`, `getSession`, `getEvents` | durable, interrogable |

> The harness doesn't know whether the sandbox is a container, a phone, or a Pokémon emulator.

## 얻은 것

### 1. Cattle화
- 컨테이너 사망 = tool-call error로 변환 → Claude가 retry 결정. 새 컨테이너는 `provision({resources})`로 표준 recipe.
- Harness 크래시 = `wake(sessionId)` + `getSession(id)`로 마지막 event부터 resume.

### 2. TTFT 개선
"Brain in a container" 시절에는 모든 세션이 부팅 비용을 선불 — 컨테이너를 안 쓰는 세션도. 분리 후 brain은 **필요할 때만** 컨테이너를 provision.

- **p50 TTFT ~60% 감소**
- **p95 TTFT 90%+ 감소**

> ⚠️ **Contradiction(표현).** 같은 팀 리드의 워크숍 발화는 *"we were able to bring down the time to first token by about 90%"*(백분위 없음)다 — [[tech-bridge-claude-managed-agents-workshop-1]](09:43~09:47). 글의 p50/p95 표기를 유지한다.

### 3. Security boundary
Token이 sandbox 안에 들어가지 않음:
- **Git**: clone 시 access token으로 wire-in, sandbox 안에서 push/pull 가능, agent는 token 자체를 안 만짐
- **커스텀 도구**: MCP + secure vault + dedicated proxy. Proxy가 session token으로 vault에서 자격증명을 가져와 외부 호출. **Harness는 자격증명을 절대 알지 못함.**

### 4. Many brains, many hands
- Hands가 brain과 coupling되어 있지 않으므로 brain끼리 hand를 주고받기 가능
- Brain이 stateless라 횡으로 무한 확장 가능
- Hand는 컨테이너든 폰이든 emulator든 동일 인터페이스

## OS 메타포

> Operating systems solved [programs as yet unthought of] by virtualizing hardware into abstractions— process, file —general enough for programs that didn't exist yet.

`read()`가 1970s 디스크팩과 모던 SSD에 똑같이 동작하듯, brain-hands 인터페이스도 구현보다 오래 산다.

## 관련 일반 패턴

- [[pets-vs-cattle]] — 인프라 일반 원칙의 LLM-agent 적용
- [[agent-harness-design]] — meta-harness로서의 Managed Agents

## hands가 몸이 된다 — 피지컬 AI (2026-09-06)

이 페이지의 *"The harness doesn't know whether the sandbox is a container, a phone, or a Pokémon emulator"* 가 같은 날 두 CEO에게서 **문자 그대로**의 뜻을 얻었다.

[[jensen-huang|Jensen Huang]] ([[tech-bridge-jensen-huang-g20-agi]]):

> 이 에이전트는 **물리적인 몸체 안에 구현**되어 갑자기 **로봇**이 되는 것입니다. 바퀴 네 개가 달린 자율주행차 (…) 매니퓰레이터 안에 넣으면 로봇 팔 (…) 수술 로봇 또는 자율형 신약 개발 연구실. 이 모든 다른 버전들은 기본적으로 **같은 아이디어**를 담고 있습니다. **에이전트 시스템을 갖춘 대규모 언어 모델.** 이 에이전트 시스템은 **디지털 도구든 물리적 도구든** 상관없이 작동할 수 있습니다.

[[sam-altman|Sam Altman]] ([[tech-bridge-altman-astra-hardware]]):

> 휴머노이드 로봇은 확실히 만들 겁니다. (…) 하지만 무엇보다 중요한 건 **로봇을 작동시키는 두뇌**를 개발하는 거라고 생각합니다.

| | 이 페이지 (Managed Agents) | Huang / Altman |
|---|---|---|
| brain | Claude + harness | LLM + 에이전트 하네스(외골격) |
| hands | 컨테이너·폰·에뮬레이터 | 로봇 팔·자율주행차·수술 로봇·**휴머노이드** |
| 인터페이스 | `execute(name, input) → string` | *"디지털 도구든 물리적 도구든"* — 소스에 명세 없음 |

**같은 분리 원칙의 물리 세계 확장**이고, 두 사람 모두 우선순위를 **brain**에 둔다. 다른 점은 hands의 실패 모드다 — 컨테이너가 죽으면 tool-call error로 변환해 재시도하면 되지만, 로봇 팔의 실패는 [[agent-distributed-systems]]가 말한 *"부작용은 되돌릴 수 없다"* 가 물리적으로 참이 된다. 소스는 이 문제를 다루지 않는다.

⚠️ 둘 다 제품 발표에 가까운 진술이고 아키텍처 세부는 없다.

## 분리되지만 곱해진다 (2026-09-07 · [[tech-bridge-elon-musk-g20-ai-future]])

[[elon-musk]]가 범용 로봇의 유용성을 **세 항의 곱**으로 둔다.

> 범용 로봇의 유용성 = **AI 소프트웨어** × **로봇에 탑재된 AI 칩** × **손의 전기기계적 정밀도**
> 지금 그 세 가지 모두 **기하급수적으로 개선**되고 있습니다.

이 페이지의 논지(brain과 hands는 **분리 가능**하다 — 하네스는 샌드박스가 무엇인지 모른다)와 **모순되지 않고 그 다음 칸이다**: 인터페이스는 분리되지만 **성능은 분리되지 않는다.** 아무리 좋은 brain도 hands가 무디면 유용성이 곱으로 깎인다.

[[jensen-huang]]이 *"에이전트를 물리적 몸체에 넣으면 로봇"* 이라며 hands의 **범위**를 물리 세계로 넓혔다면, Musk는 hands의 **품질이 상한을 만든다**고 말한다. 소프트웨어 층에서는 hands(도구·샌드박스)의 품질이 병목으로 논의된 적이 거의 없는데, 물리 층에서는 그것이 세 항 중 하나로 명시된다. → [[humanoid-robot-scaling]]

⚠️ 세 항이 *"기하급수적으로 개선 중"* 이라는 주장에 측정치가 없다 — 특히 손의 정밀도는 벤치마크가 제시되지 않는다.

## Vercel의 권장 아키텍처로 (2026-10-12 · [[tech-bridge-vercel-rauch-agentic-workflow]])

[[vercel|Vercel]] CEO [[guillermo-rauch|Guillermo Rauch]]가 이 모델을 이름째 쓴다: *"using this mental model like brain and hands. I don't know if you if you've heard of it, but like the architecture that we recommend at Vercel is that you run the harness and then you give it tools. So, in this example, the tool that we're giving it is the Vercel sandbox."*(05:36~05:56) — [[anthropic-managed-agents]]의 원 출처는 밝히지 않는다. **두 번째 회사가 같은 분할을 제품 권장안으로 채택**한 기록이고, 손(샌드박스)이 [[fx]] 하네스 바깥의 교체 가능한 도구다. 보안 쪽 연장(같은 소스 12:34~13:41): 손을 클라우드 샌드박스에 두면 *"compartmentalize and contain the blast radius of a supply chain attack"* — 위 *Security boundary* 절과 같은 논리를 **개발 생애주기 전체**로 넓힌다(⚠️ 화자 주장, 측정 없음). ko는 harness를 "테스트 환경", sandbox를 "실험장"으로 옮겨 이 구조가 읽히지 않는다.

## 같은 분리, 운영 이유 — 루프를 VM 밖에 (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]([[grokbot|GrokBot]])이 Anthropic과 다른 회사에서 같은 선을 긋는다. brain(에이전트 루프와 상태)은 서버와 DB에, hands(에이전트의 컴퓨터)는 Firecracker VM에 둔다.

> *"the most critical thing here is that if you put the agent loop on the virtual machine, then you can't shut down the virtual machine independently from the uh from the agent server. So yeah, you want to save everything on the server. Um, so you can always kind of rebuild that virtual machine. For example, let's say you need to do some critical zero day Linux uh update on the on the VM. Well, it would be great to be able to rebuild that and not, you know, blow away the entire agent loop and have downtime in the application."* (14:53~15:24)

[[anthropic-managed-agents]]의 이유는 sandbox를 cattle로 만들어 실패를 격리하는 것이었다. Robinson의 이유는 **패치와 다운타임**이고, 거기에 비용(*"not enough computers in the world"* 10:56~11:02 — VM은 평소 잔다)이 더해진다. hands는 snapshot으로 재우고 깨운다(12:28~12:36). → [[always-on-agent-architecture]] · [[pets-vs-cattle]]

> ⚠️ ko는 핵심 문장을 뒤집는다. *"rebuild that and not (…) blow away the entire agent loop"* → **"에이전트 사이클 전체를 파괴하고 시스템 다운타임을 유발합니다"**(15:17~15:22).

## 원 출처 팀의 구두 판본 (2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-1]])

[[priyanka-phatak|Priyanka Phatak]](Claude Managed Agents 엔지니어링 팀 리드)가 이 분리를 워크숍에서 직접 설명한다. 같은 팀의 [[gabe-cemaj|Gabe Cemaj]]는 [[anthropic-managed-agents]]의 공저자다.

> *"what we decided that we wanted to essentially decouple the brains from the hands"* (06:59~07:03) · *"the only thing what[=we were] protecting here was like your session log. Everything else was interchangeable"* (08:13~08:18)

- 세 인터페이스의 이름이 글과 조금 다르다. 글은 session / harness / sandbox, 발화는 **session / brain(*"your harness or the agent loop along with Claude"* 07:19~07:24) / hands(*"sandboxes, your MCP tool calls, etc."* 07:24~07:26)**다. hands에 MCP 호출이 명시된다.
- sandbox를 다시 띄우는 주체를 *"the harness or Claude"*(07:41~07:45)로 열어 둔다. 글은 Claude다.
- 첫 아키텍처를 버린 이유에 **고객 데이터**가 더해진다: *"investigating was hard because customer data would live on these containers. So, we didn't have a way in"*(06:31~06:38).
- ⚠️ ko는 제목 명제를 "뇌를 분리한다 / 제 손을 보여드릴게요"(07:01~07:03)로 깨뜨린다.

## hands를 고객 쪽으로 — 자체 호스팅 샌드박스 공급자 (2026-10-19 · [[tech-bridge-claude-managed-agents-workshop-2]])

[[managed-agents|Claude Managed Agents]] 팀: *"self-hosted sandboxes. So if you want to bring your own sandbox through uh different providers like Vercel or Modal or Daytona or a bunch of others, you can do that uh even, you know, through Google Cloud and and AWS."*(10:33~10:50) 비공개 데이터에는 *"bring your own sandbox which has which is peered with your network"*(33:58~34:02).

- 엔지니어링 글이 1세대(한 컨테이너) 설계의 문제로 든 *customer VPC network peering*이 여기서는 **hands만 고객 네트워크에 peer**하는 선택지로 돌아온다 — brain은 그대로 Anthropic 쪽.
- 설계 원칙의 연장: *"virtualizing interfaces all the way down uh not only across service boundaries, but also at the event layer"*(00:42~00:49).

## 며칠짜리 작업의 근거로 — 같은 저자의 워크숍 (2026-11-09 · [[tech-bridge-lance-martin-old-prompts-make-claude-worse]])

[[anthropic-managed-agents]]의 공저자 [[lance-martin|Lance Martin]]의 워크숍을 전한 한국어 해설이다(⚠️ 2차 전달). 분리의 동기를 **작업 길이**로 댄다: *"클로드 3 오퍼스가 혼자 할 수 있던 일은 사람 기준 4분 남짓이었는데 발표 그래프에선 12시간까지 올라갔고 랜스 마틴은 이제 하루 이틀짜리 일을 넘보는 구간에 들어섰다고 말합니다."*(05:27~05:37) → *"며칠씩 도는 에이전트라면 밤사이 샌드박스가 죽어도 이어갈 수 있어야 합니다."*(05:40~05:43)

- 구조는 글과 같다: *"두뇌인 하네스와 손인 샌드박스를 떼어 놓았어요."*(05:45~05:47) · 세션 로그는 덧붙이기만 되는 기록(ASR *더 붙이기만*)이라 *"무엇이 죽든 로그에서 다시 살아나죠."*(05:52)
- ⚠️ 그래프(4분 → 12시간)의 출처 · 측정 기준은 화면에만 있다.

## References

- [[anthropic-managed-agents]]
- 외부: [TAOUP §3](http://www.catb.org/esr/writings/taoup/html/ch03s01.html), [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)
- [[tech-bridge-jensen-huang-g20-agi]] · [[tech-bridge-altman-astra-hardware]] — 피지컬 AI (2026-09-06)

## 2026-12-22 — 물리 세계 규모의 *손이 없다* (Musk) ([[tech-bridge-elon-musk-tim-pool-already-in-singularity]])

한국어 해설(인터뷰 원음이 ko-orig에 영어 글자로 잡힌 드문 편 — 무캡션 구간 없음, 영어 인용은 원음 ASR 그대로).

- *"But anything physical involves atoms. Like shaping atoms is much harder than moving electrons."*(05:57~06:02)
- 진행자 *"Let SI take over, it'll do it faster."*(06:15) — [[elon-musk|Elon Musk]] *"No, it it it has no hands, you know."*(06:17~06:18) *"it will certainly be an amplification um and and and if it's using people, you know, humans as a meat proxy instead of robot."*(06:23~06:29)
- 내레이션: *"택배로 치면 주문서는 눈 깜짝할 새 날아가도 상자는 트럭에 실려 길을 달려야 하는 것과 같습니다."*(06:30~06:34)

이 페이지의 뇌 · 손 분리는 에이전트 설계의 원칙인데, 이 편은 같은 구도를 **슈퍼지능과 물리 세계** 사이에 놓는다 — 뇌는 빨라졌고 병목은 손(로봇 · 공급망)이다. ⚠️ 이 연결은 위키의 읽기이고 화자는 에이전트 설계를 말하지 않는다.
