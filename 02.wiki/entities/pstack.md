---
title: Pstack
type: entity
category: tool
tags: [cursor, plugin, skills, verification, evals, lauren-tan]
sources: [tech-bridge-lauren-tan-trusting-agents, tech-bridge-pstack-third-party-review, tech-bridge-lauren-tan-2000-prs, tech-bridge-lauren-tan-agent-dev-workflow, tech-bridge-lauren-tan-pocock-podcast-full, tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-garry-tan-agents-two-years, tech-bridge-lauren-tan-agents-merge-own-prs, tech-bridge-lauren-tan-all-code-is-slop, tech-bridge-lauren-tan-restate-in-own-words-skills]
created: 2026-09-13
updated: 2026-12-22
---

# Pstack

[[lauren-tan|Lauren Tan]]이 만든 **[[cursor|Cursor]] 플러그인** — 자기 엔지니어링 관행을 스킬로 묶은 것. 본 위키 첫 등장은 [[tech-bridge-lauren-tan-trusting-agents]].

## 이름

**P는 potato** — 화자의 트위터 핸들 `poteto`에서 온다. **Y Combinator CEO Gary Tan의 `GStack`(Gary Stack)** 을 살짝 놀리며 만든 자기 버전이고, *"공교롭게 성이 같은데 아무 관계도 없다"* 는 농담이 붙는다.

> ⚠️ **ko 자막이 이 대목을 두 번 망가뜨린다** — Gary **Tan** 의 성을 *"스택"* 으로 바꿔 성이 같다는 전제를 지우고, 화자가 자기 도구를 **`GStack`이라 지었다**고 뒤집는다. **자기 도구의 이름은 Pstack이다.**

## 들어 있는 것 (소스에서 언급된 것만)

| 항목 | 내용 |
|---|---|
| **`create verification skill`** | 코드를 탐색해 **초기 [[feature-map]]** 을 포함한 검증 스킬 세트를 세팅해 준다 |
| **`maintain verification skill`** | 그 맵과 스킬을 **최신으로 유지** |
| **`control glass` 스킬** | 화자가 만든 첫 스킬 중 하나(glass = agents window의 사내 코드명). CDP·시뮬레이터로 앱을 띄우고 트레이스를 뜬다 |
| **`how` 스킬** | 에이전트 관찰에서 나온 두 번째 스킬 (ko 자막은 이름을 *"방법"* 으로 번역해 버린다) |
| **`potato mode`의 `eval playbook`** | **눈가림 서브에이전트 eval** 절차 → [[skill-evals]] |

## 만들어진 방식

> 저는 **Pstack을 만들려고 시작한 적이 전혀 없습니다.** 그냥 스킬 몇 개로 시작한 거죠. (…) **에이전트의 온갖 실패 모드를 정말로 관찰**하는 것에서 시작해서, **볼 때마다 "이건 스킬로 만들자"** 했습니다.

→ [[skill-self-improvement]] · [[agent-skills]]

## 화자 본인의 유보

> **저를 믿고 Pstack을 믿으면 연장선에서 에이전트를 믿을 수 있겠지만, 저를 안 믿으신다면 — 그리고 저를 맹목적으로 믿으시라고 권하지 않습니다 — 직접 스킬 세트를 만드시면 됩니다.** **포크해서 자기 것으로 만들고 개선하는 것도 적극 권합니다.**

> ⚠️ 접근 경로는 *"구글에 'Pstack cursor'로 검색하면 나온다"* 가 전부다. **라이선스·배포 형태·버전은 소스에 없다.**


---

## 제작자 바깥에서 온 첫 관측 (2026-09-14 · [[tech-bridge-pstack-third-party-review]])

**이 페이지의 기존 내용은 전부 제작자 본인의 워크숍에서 왔다.** [[tech-bridge-pstack-third-party-review]]는 **이름이 밝혀지지 않은 제3자**가 Pstack만으로 스킬 관리자 [[molten-base|Molten Base]]를 만들어 보며 해부한 **11:34 화면 녹화**다.

> ⚠️ **화자는 Lauren Tan이 아니다.** ko 자막이 첫 문장의 3인칭 소개(*"So this is Lauren Tan"*)를 **1인칭 자기소개**로 바꿔 놓아 오인하기 쉽다. 리뷰어도 중립은 아니다 — 자기 제품과 자기 강의를 같은 영상에서 말한다.

### 구조 (본인 소스에는 없던 것)

| 층 | 내용 |
|---|---|
| **potato mode** | **라우터** — *"20개 넘는 스킬 중 무엇을 먼저 쓸지 정하는 걸 도와준다"* |
| **플레이북 22개** | *"운영 절차(operating procedures)"* — 각각 프롬프트 + 사용 사례 예시 |
| **개별 스킬·슬래시 명령** | *"실제 일을 하는 것들"* |
| **원칙·규칙** | 스택 전체가 *"그녀의 원칙과 엔지니어링 규칙"* 으로 쪼개져 있다 |

**계획 스킬이 의도적으로 없다** — *"이건 사양과 계획을 위해 설계된 게 아니라 **이미 자리 잡은 코드베이스 위에서 운영**하도록 만들어진 것"*, 근거는 **Lauren의 입장**(리뷰어 간접 인용): ***"나는 계획을 믿지 않는다. 최고의 사양은 코드다."*** → 이 위키의 [[spec-driven-development]]·[[intent-md]] 계열과 **정면으로 대립하는 극**이다.

⚠️ 이 인용문은 [[tech-bridge-lauren-tan-trusting-agents|본인 워크숍]]에 **없다.** 간접 인용으로만 기록한다.

### 병렬성 두 형태

- **[[agent-arena|아레나]]** — **같은 문제**를 서로 다른 모델 3~4개에(관측 예: Claude · GPT · Grok · Claude Opus 5), 각자의 최선을 **접목(graft)하거나 기각**.
- **[[agent-swarm|스웜]]** — **문제의 조각**을 병렬 작업자에게, **하나의 종합 보고서**로 집계.
- 약속은 **"겁 없는 병렬성(fearless parallelism)"** — 워크트리·피처 브랜치를 넘나들어도 겹침 없이 합친다. ⚠️ **리뷰어 본인이 *"대담한 주장이고 확신할 수 없다"* 고 유보한다.**

### 스킬 (리뷰어가 꼽은 것)

| 스킬 | 하는 일 |
|---|---|
| **`why`** | 트랜스크립트만이 아니라 **관련 MCP·CLI를 순회** — PostHog 제품 정보, **Slack의 결정 스레드**, Sentry 로그 → **ADR·의사결정 기록 복원** |
| **`recall`** | 일주일 뒤 복귀용. 트랜스크립트 + `why` 로 Notion·Linear·PostHog 확인 |
| **`interrogate`** | **모델 두셋이 같은 코드를 교차 심문**하고 각자 의견 |
| **`create verification`** | 앱 동작을 증명할 **스크립트 + 교차 확인 세트**를 스스로 생성 |
| **`maintain verification`** | 검증기가 **개발과 어긋나면 갱신** |
| **`onslaught`** | *pivotal moment · crucial · delve · enduring* 제거, **EM 대시 전면 제거** |
| **`bro`** | 마지막 메시지를 **전문용어 없이** 다시 말하기 |
| **`show me your work`** | 실행 경로 되짚기 |
| **`probe`** | *"이루려는 게 애초에 가능한지 보는 빠른 테스트"* |
| **TDD 스킬** | 단위 테스트 먼저, 통과 확인 후 진행 |

> **본인 소스가 기록한 `control glass` · `how` 스킬은 이 영상에 나오지 않고, 여기 나온 것 대부분은 본인 소스에 없다.** 두 목록을 합쳐 읽는다.

### 원칙 — 자막에서 이름이 붙은 일곱 개

**[[laziness-protocol|게으름 프로토콜]]**(지워라·최소 변경) · **제1원칙 재설계**(덧대기 금지) · **[[minimizing-reader-load|독자 부담 최소화]]** · **설계 공간 소진**(→ 아레나) · **[[build-a-lever|지렛대를 만들어라]]** · **검증**(*"초록이 되는 것과 실제 산출물로 증명하는 것은 같지 않다"*) · **컨텍스트 창을 지키고 사람을 막지 마라**.

⚠️ **제목·챕터·설명란은 "21가지"라 하는데 자막에는 "21"이라는 수가 없다.**

### 비용

| | 시간 |
|---|---|
| **[[fable-5-1\|Fable 5.1]] 맨몸**(plan mode·스킬 없음) | **약 30분** |
| **Pstack** | **1시간** |

> **훨씬 더 단단해진(hardened) 애플리케이션으로 이어졌습니다.** (…) **모든 프로젝트에 감자를 던질 필요는 없겠지만** (…) **작은 디자인 변경이나 프런트엔드 UI라면 아마 쓸 필요가 없습니다.**

⚠️ **단일 사례·단일 관찰자이고 토큰 값이 없다. "2배"를 위키의 일반 계수로 쓰지 않는다.** → [[agent-roi-measurement]]

## 놀림의 원본 (2026-11-07 · [[tech-bridge-garry-tan-agents-two-years]])

위 *이름* 절의 `GStack`은 [[gstack]] 페이지로 연결한다. 제작자 [[garry-tan|Garry Tan]]의 설명: *"just drop into Claude code and get exactly the stack that I used to get that."*(06:14~06:19) ⚠️ 두 도구의 기능을 비교한 소스는 아직 없다.

## References

- [[tech-bridge-lauren-tan-trusting-agents]] · [[tech-bridge-pstack-third-party-review]] · [[lauren-tan]] · [[cursor]] · [[molten-base]]
- 개념: [[feature-map]] · [[skill-evals]] · [[agent-verification-skill]] · [[agent-skills]] · [[agent-arena]] · [[agent-swarm]] · [[laziness-protocol]] · [[minimizing-reader-load]] · [[build-a-lever]]

## 녹화 발표에서의 자리 — "품질"의 몫 (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

[[lauren-tan]]은 이번엔 Pstack을 *"오늘은 많이 이야기하지 않겠다"*(13:22~13:26)며 한 문단으로만 다룬다. 대신 **자리를 정한다** — 검증 스킬이 **정확성**을 준다면, Pstack 같은 **플레이북·스킬 모음**(디버깅·기능 개발·프로토타이핑)이 **품질**을 맡고, 둘을 결합해야 *"정확할 뿐 아니라 품질도 높다"* 를 확인할 수 있다(13:11~14:30). *"팀의 더 경험 많은 엔지니어가 팀 스킬 저장소로 기여"* 할 자리라고도 한다. ⚠️ en-orig는 이름을 *"PAC"*·*"PSA"* 로 적고 ko가 *Pstack* 으로 맞게 적었다.

## 저장소 위치, 그리고 "설치만으로는 안 된다" (2026-10-09 · [[tech-bridge-lauren-tan-agent-dev-workflow]])

- **저장소** — 해설 영상 설명란이 **`https://github.com/cursor/plugins/tree/main/pstack`** 를 *"pstack 공식 저장소"* 로 건다. 이 페이지에 처음 기록되는 위치다(⚠️ 이 위키는 열어 보지 않았다 — Cursor 플러그인 저장소 하위 디렉터리라는 것만 URL에서 읽힌다).
- **제작자 본인의 유보** — *"I don't want to sell this as, like you know, something that you can just do easily by using PAC[=Pstack]. Like, it takes a lot of time and effort to think about your code and where you see your agents failing"*(10:15~10:29). 해설도 *"설치만으로 내 프로젝트의 검증 환경까지 생기지는 않습니다"*(ko 06:09~06:14). 위 *"화자 본인의 유보"* 절과 같은 방향이고, 09-25 발표에서 빠졌던 유보가 대담에서는 남아 있다.
- ASR: en-orig·ko 모두 *"PAC"*(09-25 raw와 같은 오인식), 내레이션 *"P스텍"*.

## 기원, full autopilot, recall (2026-10-10 · [[tech-bridge-lauren-tan-pocock-podcast-full]])

같은 대담의 풀버전에서 제작자가 Pstack의 **기원과 구성 요소 셋**을 처음 말한다. ⚠️ 당사자 진술, 독립 확인 없음. 설명란은 화자를 *"pstack 개발자"* 로 소개한다.

- **기원** — Meta 퇴사 후 번아웃 휴식기의 사이드 프로젝트(*"back in February, maybe February, early February or January"* 01:36~01:41)에서 스킬을 만들며 *"flying blind"* 였고, *"that project eventually sort of became the basis of PAC[=Pstack] even though I didn't know it at the time"*(02:37~02:42). 저장소는 *"potato noodle"*(02:54~02:56, `poteto/noodle` 판독 — ⚠️ 열어 보지 않았다)에 *"some skills and a brain directory"*(03:00~03:02).
- **`create verification`** — *"I spent a lot of time actually (…) tuning the verification the create verification skill"*(17:53~17:58). 이 스킬을 Pstack에서 *"probably the most important skill"*(17:38~17:44)이라 한다.
- ⭐ **full autopilot** — *"I tell my agents full autopilot is is something that you can do in in PAC and that will trigger off this very intense rigorous verification loop where it'll spawn a bunch of verifier agents for every pull request and it will fuzz"*(51:42~52:00) — 앱을 실제로 돌려 클릭하며 회귀·버그를 찾고, 스스로 고쳐 *"a state where it can land"*(52:16~52:21)까지. *"quite token intensive (…) instead of like 10 verifier agents you might do like one"*(52:21~52:31). 이 위키에 처음 기록되는 Pstack **자동 머지 모드**다.
- ⭐ **`recall`** — 과거 트랜스크립트를 캐는 스킬. Cursor 앱 virtualization 작업에서 새 채팅마다 지난 채팅의 맥락을 옮기고 싶었던 것이 기원, *"recall was just a way for me to collapse collapse and compress that workflow into a skill"*(1:02:26~1:02:33). → [[query-to-skill-distillation]] · [[skill-self-improvement]]
- 그 밖의 이름: *"the how skill the Y skill the unslap skill"*(16:12~16:17 — how·why·unslop으로 판독, 추정), *"potato mode"*(1:03:26~1:03:28, ⚠️ 정체 미확정). 진행자 [[matt-pocock]]의 *grill me*·*wayfinder* 와 *"very complimentary"*(1:00:00~1:00:04)라 한다.
- **스킬은 작아진다** — *"with the latest models you can just delete those parts and just really focus on the workflow"*(1:02:56~1:03:03). Pstack의 CLI(결정론)와 짝을 이루는 방향이다(위키의 독해).

## fix and fuzz — 제3자 요약에서 붙은 이름 (2026-11-03 · [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]])

[[rob-shocks|Rob Shocks]](설명란 근거)가 [[lauren-tan]]의 루프를 요약하면서 *"what she calls a fix and fuzz pull request with a small swarm of agents"*(03:24~03:28)를 *"some of her skills we covered on Pystack[=Pstack] in another video"*(03:28~03:34)와 연결한다. *"a swarm of agents will open the pull request and try and break it"*(03:36~03:42), 무작위 클릭이나 Playwright(ASR *"play route"*)를 쓴다. 깨끗하면 1시간 뒤 자동 머지된다(03:52~04:00). 위 10-10 절의 **full autopilot**(PR마다 검증 에이전트 여럿이 fuzz)과 같은 계열로 보인다(추정 — 영상은 둘이 같다고 말하지 않는다). ⚠️ 2차 전달이고 *"fix and fuzz"* 라는 이름은 본인 소스에서 확인되지 않았다. 설명란이 다시 `github.com/cursor/plugins/tree/main/pstack`을 건다(열어 보지 않았다). *"we covered on Pystack"* 이 가리키는 영상이 09-13 [[tech-bridge-pstack-third-party-review]](화자 미상)인지는 확인하지 않았다 → [[rob-shocks]].

## 2026-11-14 — create-verification · *실행해 보지 않은 스킬은 초안* ([[tech-bridge-lauren-tan-agents-merge-own-prs]])

한국어 요약이 전하는 것(해설 전달, 위키는 cursor/plugins 저장소 미열람): **create-verification** 스킬이 저장소를 살펴 앱을 띄우고 조작하고 증거를 남기는 검증 스킬과 [[feature-map|피처 맵]] 초안을 만든다. *"한 번도 실행해 보지 않은 스킬은 초안일 뿐 완성품이 아니라고 못박아둡니다."*(04:01~04:04) 이름은 [[garry-tan|Garry Tan]]의 [[gstack]]을 놀린 것, *p* 는 potato. 설명란은 본인 글 *The Complete Guide to pstack Pt. 1* 을 링크한다.

## 2026-11-17 — no-comment 스킬 ([[tech-bridge-lauren-tan-all-code-is-slop]])

한국어 해설이 스킬 하나를 더 전한다: no-comment(ASR *노 코멘트*, 철자 추정)가 주석을 걷어낸다 — *"주석이 말하던 제약이 진짜라면 주석이 아니라 타입이나 검사로 옮겨 적으라는 겁니다."*(05:49~05:53) 설명란의 저장소 링크는 여전히 `cursor/plugins`.

## 2026-12-22 — 한 문장 스킬 · 59개 중 58개 · 평가 플레이북 · 전제를 의심하라 ([[tech-bridge-lauren-tan-restate-in-own-words-skills]])

12-06 업로드, Lauren Tan · Matt Palmer의 Latent Space 대담 한국어 해설(내레이션 전달, 대담 원음 인용 0 — 발췌 자리 아홉 곳 약 3분 24초 — 영상의 37%가 무캡션. 원본 대담 `wyM8cSv85hk` · pstack 저장소 미열람). 해설이 저장소를 열어 본 결과를 화면으로 보여 준다고 내레이션이 말한다(위키 미대조).

- **한 줄 스킬**: *"그록봇을 만드는 로렌타니 공개한 스킬 묶음, 피스택에 들어있는 파일입니다."*(00:28~00:31)[=Lauren Tan이 · pstack] *"본문은 딱 한 줄이죠."*(00:33) → [[restate-in-own-words]]
- **부를 때만**: *"에이전트가 알아서 꺼내 쓰지 말고 내가 부를 때만 쓰라는 뜻입니다."*(03:59~04:02) *"실제로 피스텍 저장소를 열어보면 스킬 쉰 아홉개 가운데 쉰 여덟 개에 이 줄이 붙어 있습니다."*(04:06~04:10) ⚠️ 설정 키의 이름은 캡션에 없다.
- **전제를 의심하라**: *"같은 전제를 깐 수정이 두 번 넘게 같은 곳에서 실패하면 수정이 아니라 전제를 의심하라."*(05:25~05:32) *"다음 수정이 들어가기 전에 그 전제를 한 문장으로 적고 먼저 시험해 보라고 합니다."*(05:33~05:37) — 스킬 이름은 캡션에 없다.
- **평가 플레이북**: *"피스텍의 평가 플레이북입니다."*(05:49) *"채점 기준을 세 개에서 여섯 개쯤 구체적으로 적어 채점자에게만 줍니다."*(05:51~05:53) *"실제 스킬에도 채점자는 절대 부모 모델과 같은 회사에서 고르지 않는다고 적혀 있습니다."*(06:12~06:16) → [[skill-evals]]
