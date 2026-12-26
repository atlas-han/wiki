---
title: 신뢰 곡선 (Agent Trust Curve)
type: concept
category: framing
tags: [trust, parallelism, adoption, management, agents]
aliases: [trust curve, 신뢰 사다리, 병렬성은 신뢰의 함수]
related: [agent-manager-analogy, agent-verification-skill, behavior-validated-trust, persistent-agent-teams, cloud-agent-delegation, hard-vs-soft-enforcement, taste-vs-judgment, deep-modules, machine-trust-layers, agent-identity-separation]
first-seen: tech-bridge-lauren-tan-trusting-agents
sources: [tech-bridge-lauren-tan-trusting-agents, tech-bridge-lauren-tan-2000-prs, tech-bridge-lauren-tan-agent-dev-workflow, tech-bridge-jensen-huang-korea-society-gala, tech-bridge-tessl-harness-engineering-factory, tech-bridge-gitar-agentic-pr-validation, tech-bridge-alexandr-wang-muse-launch, tech-bridge-factory-bug-report-to-production, tech-bridge-lauren-tan-agents-merge-own-prs, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages, tech-bridge-steve-yegge-software-factories-trash-mountain, tech-bridge-kent-c-dodds-closing-the-agentic-loop, tech-bridge-cj-avilla-machine-trust, tech-bridge-theo-gpt-6-3-astra-openai-is-back, tech-bridge-ibm-eight-ai-predictions-2027]
created: 2026-09-13
updated: 2026-12-26
---

# 신뢰 곡선

**얼마나 많은 에이전트를 병렬로 굴릴 수 있는가는 모델의 함수가 아니라 신뢰의 함수다.** [[lauren-tan]]이 [[tech-bridge-lauren-tan-trusting-agents]]에서 그린 (본인 말로 *"과학적이지 않은"*) 차트의 이름.

> **하나의 출력조차 못 믿는데 100개를 띄울 수는 없습니다.**

## 구간

| 구간 | 상태 |
|---|---|
| **깊이 in-loop** | 한두 개의 에이전트. **모든 출력을 지켜보고 앉아서 프롬프트.** 그 이상 병렬화 불가 |
| **중간** | 검증 스킬을 짓고 관찰하며 실패 모드를 스킬로 흡수 → [[agent-verification-skill]] · [[pstack]] |
| **클라우드 위임** | 에이전트가 신호(버그 리포트)를 스스로 집어 PR로 돌려준다 → [[cloud-agent-delegation]] |
| **자동 병합** | **에이전트가 PR을 병합하고 사람은 main에서 사후 리뷰.** *"오늘 일어나 보니 PR 20개가 이미 랜딩돼 있었고 좋았습니다"* |

## 왜 곡선인가 — 지름길이 없다

> **여기서 저기로 가는 지름길은 정말 없습니다.** 이건 **여러분 개인의 에이전트 신뢰 수준**에 관한 것이니까요.

> **아직 이 구간에 있다면 지금 당장 수백·수천 개의 클라우드 에이전트를 띄우려고 뛰어들지 마세요** — **토큰을 엄청나게 낭비**하게 되고 **극도로 비쌉니다.**

**신뢰가 개인적이고 이전 불가능하다는 것**이 이 개념의 특징이다. 도구(예: [[pstack]])는 속도를 올려 주되 대신해 주지 않는다:

> **저를 믿고 Pstack을 믿으면 연장선에서 에이전트를 믿을 수 있겠지만, 저를 안 믿으신다면 — 그리고 저를 맹목적으로 믿으시라고 권하지 않습니다 — 직접 스킬 세트를 만드시면 됩니다.**

## 신뢰를 잃는 메커니즘

> 에이전트가 **되는대로 하고, 추측하고, 환각을 일으키고, 백 번째로 "결정적 증거를 찾았다"고 자신 있게 말하는데 실제로는 진짜 문제가 아닌** 걸 보면 **신뢰를 많이 잃습니다.**

결정적 관찰은 **도구 호출을 열어 봤을 때** 나왔다 — *"실제 도구 호출을 보니 제가 영향받았을 거라 생각한 코드를 읽고 있지도 않았습니다."* → [[agent-action-record]]

## 관리 유비

신뢰가 없는 매니저의 모드는 **마이크로매니지먼트**다 — 어깨너머를 들여다보는 데 시간을 쓴다. → [[agent-manager-analogy]]

## 위키의 다른 페이지와 맞닿는 자리

- **[[behavior-validated-trust]]** — *신뢰의 근거가 작성자에서 검증된 행동으로* 옮겨간다는 프레이밍의 **개인 경로 판본**. 이 곡선은 그 전환이 **사건이 아니라 과정**임을 말한다.
- **[[persistent-agent-teams]]** — 곡선의 오른쪽 끝이 그 그림이다. 이 페이지는 **거기 도달하는 방법**을 채운다.
- **[[taste-vs-judgment]]** — 화자가 곡선을 오르는 데 필요한 것을 *"취향과 판단"* 이라고 부른다. 그 페이지의 네 입장에 **다섯 번째**가 붙는다: 판단은 **에이전트를 신뢰할지 결정하는 일**이다.
- **[[trusted-throughput]]** — ⚠️ 긴장. 이 소스의 PR 수치(1,000 / 800)는 그 페이지가 경고한 **Goodhart 지표의 모양**이다. 화자 본인이 *"이 코드 중 실제로 좋은 게 얼마나 되냐고 물으실 겁니다"* 라고 먼저 인정하지만 **답은 자기 신뢰뿐이다.**

## 표시해 둔 것

> ⚠️ **모든 수치가 자기 보고**이고, **자동 병합의 안전망**(회귀가 빠져나간 사례·롤백 빈도)이 소스에 없다. 같은 화자가 *"agents window는 계속 회귀한다"* 고 말하는 것과 나란히 둘 수밖에 없다.

## References

- [[tech-bridge-lauren-tan-trusting-agents]] · [[lauren-tan]] · [[agent-verification-skill]] · [[agent-manager-analogy]] · [[behavior-validated-trust]] · [[persistent-agent-teams]] · [[pstack]]

## 첫 구간이 가장 빠져나오기 어렵다 (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

같은 화자의 녹화 발표는 곡선을 **본인 여정**이 아니라 **청중의 위치 진단**으로 쓴다. 곡선의 이름도 *"trust graph"*(35:33~35:35).

> 저도 처음엔 **1~5개 범위**에 있었습니다. **모든 채팅을 베이비시팅해야 한다고 느끼고** (…) 저는 **이 단계가 사실 빠져나오기 가장 어렵다**고 주장하고 싶습니다. **어떻게 빠져나오는지가 항상 분명하지는 않으니까요.** (05:25~06:09)

> **신뢰 없이 서브에이전트나 cloud agent를 100개 띄우면** 금세 **슬롭 PR, 회귀, 버그**가 잔뜩 배포됩니다. (06:25~06:40)

그리고 **곡선을 오르는 방법이 한 동작으로 압축**됐다 — **교정할 때마다 [[hard-vs-soft-enforcement|다섯 층]] 중 가장 효과적인 곳에 심는다.** 오른쪽 끝의 모습도 달라졌다: 09-12의 *"자동 병합 → main에서 사후 리뷰"* 대신 *"환경을 너무 신뢰하게 돼서 **에이전트가 그냥 자유로워질 수 있는** 곳"*(37:17~37:28).

> ⚠️ 수치는 **지난달 PR 2,000건**으로 두 배가 됐고, 09-12의 유보(PR 크기 모름·맹목적 신뢰 경계·자동 병합의 안전망 부재)는 **이번 발표에 하나도 없다.** 위 [[trusted-throughput]] 긴장은 그대로다.

## "신뢰의 사다리" — 해설의 요약 (2026-10-09 · [[tech-bridge-lauren-tan-agent-dev-workflow]])

Tech Bridge 해설은 원본 대담에서 *"신뢰의 사다리"*(ko 00:57~00:59, en-orig 번역 *"ladder of trust"*)가 나온다고 전하고, 요지를 이렇게 옮긴다: *"여러 작업을 맡길 수 있다는 신뢰는 자신 있는 답변보다 실제 결과를 확인하고 잘못됐을 때 다시 고칠 수 있는 환경에서 생긴다"*(ko 01:02~01:08). ⚠️ **발췌에는 Lauren이 이 말을 하는 음성이 없다** — 내레이터의 요약이다.

본인 발화로 남은 것은 곡선을 오르는 비용에 대한 유보다 — *"it's very hard to get to this point (…) it takes a lot of time and effort to think about your code and where you see your agents failing"*(10:12~10:29). 위 09-25 절의 *"첫 구간이 가장 빠져나오기 어렵다"* 와 같은 방향이다.

## 같은 사다리, 다른 승급 조건 — 능력 vs 행동 (2026-10-09 · [[tech-bridge-jensen-huang-korea-society-gala]])

[[jensen-huang|Jensen Huang]]도 사다리를 그린다: 직원·아이가 똑똑해질수록 *"you would give them larger and larger boundaries to explore"*(16:53~17:01), AI는 *"I give you no rights"* 에서 시작해 *"based on the job that I want you to do and your capabilities"* 만큼 넓힌다(17:38~17:51). 

> ⚠️ **승급 조건이 다르다.** 이 페이지의 [[lauren-tan|Lauren Tan]]은 **관찰된 행동**(지름길 없음, 신뢰를 잃는 메커니즘)으로 오르고, Huang은 ***능력*(*"because its capabilities deserve it"*)** 으로 오른다. 능력이 늘어도 행동이 확인되지 않으면 어떻게 하는가 — Huang의 답은 사다리가 아니라 **두 번째 원칙(모든 AI 감시)** 이다. 두 화자 모두 이 차이를 말하지 않는다(위키의 관찰).

## autonomy ≠ automation — 정답률과 신뢰를 다른 축으로 (2026-10-11 · [[tech-bridge-tessl-harness-engineering-factory]])

[[dru-knox|Dru Knox]]([[tessl|Tessl]])는 이 곡선이 말하는 *신뢰* 를 **정답률과 분리된 축**으로 정의한다: *"You can have high autonomy in the sense that agents frequently are oneshotting the problems you're giving them, but low automation because you don't trust it yet. And so you're reviewing all of the code directly."*(03:30~03:43) — autonomy는 사람이 몇 번 고쳐야 하느냐, automation은 *"How much do you need to review or build trust in the solution before you accept it?"*(03:23~03:27). 그리고 *"You have to build up autonomy first before you can move to automation."*(03:47~03:52) 이 곡선의 *병렬 수 = 신뢰의 함수* 에 **신뢰를 올리는 장치**(PR 뒤의 비싼 검사 = outer loop, *"encode things that otherwise a human would have to verify"* 07:22~07:30)가 붙는다 → [[inner-outer-meta-loops]]. 출발점도 이 곡선의 중간 — *"a couple sessions at a time"*, 쉬운·중간 과제에서 *"frequently do the right thing"*(00:45~01:02). ⚠️ 측정 없음, 벤더 화자.

## 제품 설정으로 구현된 사다리 — 리뷰 → 차단 → autofix → 자동 머지 (2026-10-14 · [[tech-bridge-gitar-agentic-pr-validation]])

[[ali-reza|Ali-Reza]]([[gitar|Gitar]])가 사용자에게서 관찰했다고 말하는 궤적이다: *"as users use the system and as they build trust in the accuracy of the AI what we see is they work towards full automation"*(05:38~05:50)

1. 리뷰를 받으며 정확도와 중요도를 확인한다(05:50~05:59).
2. *"then they give teeth to the agent by allowing to start blocking the PRs"*(05:59~06:05)
3. autofix로 리뷰·CI 실패를 자동 수정한다(06:05~06:15).
4. *"where the real interesting leap is beginning to happen now is users setting up rules that define when the agent automatically approves and merges PRs."*(06:15~06:27)

*"So over time as they build trust in the system, they unlock more levels of automation."*(06:27~06:33) 같은 사다리가 **제품의 설정 단계**로 구현된 첫 소스다. 승급 조건은 **관찰된 정확도**다(Huang의 *능력*, Lauren Tan의 *행동* 가운데 후자 쪽). ⚠️ 단계별 사용자 비율·기간·강등 사례는 미발화이고, 4단은 도달이 아니라 *"beginning"* 이다. 근거는 *"we're seeing actually a very interesting trend in our users"*(05:31~05:36)라는 벤더의 관찰뿐이다.

## 소비자 쪽 사다리 — 부탁의 크기 (2026-10-15 · [[tech-bridge-alexandr-wang-muse-launch]])

[[alexandr-wang|Alexandr Wang]]([[muse|Muse]])의 원음: *"you try to give it a little thing and it does it, like Oh wow, it did that! And then you try to give it a little bit something, like a little bit more, and then it does it (…) And then you give it, like, a little bit bigger of a of a problem, and it's kind of this, like, trust."*(07:17~07:37). 이 곡선의 다른 화자들은 서로 다른 것을 늘린다. Lauren Tan은 **병렬 에이전트 수**, Huang은 **권한의 경계**, Knox는 **검토 생략**이다. Wang은 **한 사용자가 맡기는 일의 크기**를 늘린다. 승급 조건은 **관찰된 성공**이라 Lauren 쪽에 가깝다. 해설은 이 사다리의 전제로 사람의 결정권을 든다(*"For small requests to build up, the user must retain the power to decide"* 07:37~07:45). 이메일·구매 전 확인이 그 예다(해설, Meta 자료 요약) → [[least-privilege-connectors]]. ⚠️ 측정은 없다. 원음 앞부분(*"we back in February had…"*)은 문장이 잘려 있다.

## 좁고 검증 가능한 기둥부터 — incident triage (2026-10-17 · [[tech-bridge-factory-bug-report-to-production]])

[[davis-palmie|Davis Palmie]]([[factory-ai|Factory]]): *"start with something narrow and verifiable, like incident triage. Let your agent read a sentry alert, pull the traces and other context, and then post in Slack, but keep it so your engineers can review this and decide what to do."*(07:06~07:22) 맞은 진단이 쌓이면(*"as more correct diagnoses roll in"* 07:24~07:26) 팀이 신뢰를 쌓는다. 한꺼번에 하면 *"your teams will not have time to build trust in this system."*(07:01~07:05)

사다리의 첫 칸을 **도메인(사고 분류)** 으로 고르는 처방이다. 루프는 마지막이다: *"each step in the software factory needs careful ownership and monitoring before you even think about letting the the pipeline loop"*(07:34~07:43). 거버넌스 쪽 조건도 붙인다: *"you can't govern what you can't see"*(14:33~14:35). ⚠️ 측정은 없다. ko는 *"will not have time to build trust"* 를 "이 시스템을 믿으세요"(07:03)로, *"you can't govern what you can't see"* 를 "보이지 않는 것을 다스릴 수 있다"(14:29~14:33)로 뒤집는다.

## 2026-11-14 — 한국어 요약의 곡선: *지름길은 없다* ([[tech-bridge-lauren-tan-agents-merge-own-prs]])

Tech Bridge 10분 요약이 Lauren의 그래프(가로축 동시에 돌리는 에이전트 수, 세로축 신뢰)를 영상의 뼈대로 쓴다. 1년 전엔 몇 개를 붙잡고 모든 출력을 지켜봤고, 다섯 달 동안 곡선을 올라 지금은 에이전트가 PR을 스스로 머지한다. *"지름길은 없다고 합니다. 아직 여기 있으면서 갑자기 수천 개를 띄우면 토큰만 날린다고요."*(01:43~01:47) 계단 순서는 검증 → 피처 맵 → 스킬 · eval → 클라우드 → 에이전트용 아키텍처 → CI 강제. 맺음 질문은 *"여러분은 지금 신뢰 곡선의 어디쯤에 계실까요?"*(10:07~10:09) — 워크숍 진행자도 *아직 로컬에서 두세 개* 단계라고 했다.

## 2026-11-19 — 권한 축의 계단: 읽기 전용 → 일 하나 → 직무 하나 ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Grok Bot 팀의 제품 매니저 [[roman-ugarte|Roman Ugarte]]가 Lightcone에서 말한 것(⚠️ 한국어 해설 전달, 원음 무캡션). 위 곡선이 *몇 개를 병렬로 굴릴 수 있는가* 였다면 이쪽은 **무엇을 하게 둘 것인가** 다. 전제는 *"업계 누구도 정답을 못 찾았다고 먼저 인정합니다."*(03:25~03:27)

| 칸 | 내용 | 예 |
|---|---|---|
| 첫째 | *"첫 칸은 읽기 전용입니다. 보기만 하고 아무것도 바꾸지 못합니다."*(04:06~04:10) | Data Bot — 승인된 표만 읽기 전용 조회 |
| 둘째 | *"둘째 칸에서는 봇이 직접 행동하고 일 하나를 처음부터 끝까지 맡습니다."*(04:11~04:14) | (예는 말하지 않는다) |
| 셋째 | 직무 하나를 통째로 책임진다 | *아직 한참 멀었다* (Ugarte) |

- 같은 사다리가 일감 쪽으로도 나온다: *"처음에는 작은 작업 하나를 줍니다. 잘해내면 목표를 주고 그것도 해내면 일자리를 통째로 맡깁니다."*(02:29~02:33) → [[goal-level-delegation]]
- 해설의 요약: *"봇에게 주는 권한은 사람을 뽑을 때처럼 작게 주고 넓혀 갑니다."*(10:44~10:45) — [[agent-manager-analogy]]의 채용 판이다.
- 올라가지 않는 자리도 있다 — 기준을 분명히 정할 수 없는 결정은 *"지금은 사람이 반드시 검토합니다."*(04:45) (견적 봇으로 자기 할인을 스스로 승인할 수 없다.)
- ⚠️ 팀이 쓴다는 *지름길* 의 본문(03:33~04:06)은 캡션에 없다. 칸을 올리는 기준(무엇을 보고 다음 칸으로 가는가)도 말하지 않는다.

## 2026-11-24 — Pocock이 빌려 쓴 사다리: 신뢰는 좋은 코드베이스에서 나온다 ([[tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages]])

[[matt-pocock|Matt Pocock]]의 NetworkChuck 대담 해설(내레이션 전달)에서 이 곡선이 다른 화자의 입으로 인용된다.

- *"신뢰의 사다리를 올라야 한다고요."*(08:40) ⚠️ 누구의 말을 빌렸는지는 ASR이 깨졌다 — *한 달에 PR을 2,500개쯤 낸다는 개발자 도런 테네마를 빌립니다*(08:36~08:38, 더빙 *Doron Tenne*). 수치와 표현으로 보아 [[lauren-tan|Lauren Tan]]으로 **추정** 되나 확정하지 않는다.
- 숫자가 붙었다: *"에이전트를 못 믿으면 하나하나 지켜보느라 네 개 넘게 돌리기도 어렵습니다. 믿을 수 있으면 수백 개를 함께 돌릴 수 있고요."*(08:42~08:48)
- ⭐ Pocock의 덧붙임 — 신뢰의 출처: *"그 신뢰는 좋은 코드 베이스에서 나옵니다."*(08:50~08:51) 그가 고전들에서 *"뽑은 정의는 바꾸기 쉬운 코드 베이스입니다. 바꿔도 뭔가 망가질 걱정이 적은 곳."*(08:54~08:57)
- 그리고 수단: *"그러려면 에이전트가 자기 작업을 스스로 채점할 피드백 루프가 많아야 합니다."*(08:59~09:02) — 타입 · 테스트 · 린터. → [[hard-vs-soft-enforcement]] · [[deep-modules]]

이 페이지의 도입은 병렬성을 *신뢰의 함수* 라 하고 신뢰를 개인적인 것으로 본다. 이 절은 그 신뢰를 **코드베이스의 성질**(바꾸기 쉬움 · 피드백 루프의 수)에 건다 — 사람 쪽이 아니라 환경 쪽에 놓은 판이다(위키의 읽기).

## 2026-11-27 — 반대 방향의 신뢰: 에이전트가 사람을 믿게 하는 비용 ([[tech-bridge-steve-yegge-software-factories-trash-mountain]])

이 페이지의 곡선은 **사람이 에이전트를** 얼마나 믿느냐다. [[steve-yegge|Steve Yegge]]의 공장 발표(한국어 해설 전달)는 화살표를 뒤집는다 — 슬라이드 제목(내레이션이 옮김): *"신뢰는 돈이다."*(09:28~09:30)

- 전제: *"최신 모델은 사용자를 쉽게 믿지 않도록 훈련받았습니다. 상대가 생물 테러범이나 평가 시험일 수도 있으니까요."*(08:45~08:50) *"그래서 새 세션마다 토큰을 써서 환경부터 확인합니다."*(08:51~08:53)
- 결과: *"믿어주면 토큰이 줄고 결정이 과감해지고 일을 자기 것으로 여깁니다."*(10:28~10:33)
- 예: *"페이블 5.2는 코드 베이스의 주인이 너라고 하면 더 좋은 코드를 쓴다."*(10:20~10:22) → [[fable-5-2]]

두 방향은 섞이지 않게 둔다. Lauren Tan의 곡선에서 신뢰는 병렬 수를 정하는 사람 쪽 변수이고, 여기서 신뢰는 세션마다 치르는 **토큰 비용** 이다. ⚠️ 겁먹은 공장이 어떻게 되는지에 대한 답(09:36~10:10)은 무캡션이고, 수치나 대조 실험은 없다 → [[trash-mountain]]

## 2026-12-22 — 한 칸씩 번다: 매번 승인만 하게 되면 넘긴다 (Kent C. Dodds · [[tech-bridge-kent-c-dodds-closing-the-agentic-loop]])

한국어 해설(내레이션 전달, 발표 원음의 글자는 캡션에 0 — 발췌 자리 아홉 곳 약 4분 5초 — 영상의 32%가 무캡션).

- *"사람이 이 고리에서 빠지려면 에이전트가 먼저 신뢰를 얻어야 합니다."*(01:58~02:02) *"지금 내가 하는 일을 시켜보고 지켜보며 좋아, 진행해. 하고 승인합니다."*(02:03~02:06) *"그러다 매번 승인만 하게 되면 그 일은 넘기고 한 단계 위로 올라갑니다."*(02:07~02:11)
- *"그 신뢰를 바치는 기둥이 셋입니다. 좋은 PR, 리뷰와 검증, 그리고 사고가 나도 피해가 번지지 않게 막는 것."*(02:12~02:17)[=받치는]

Lauren Tan의 곡선이 병렬 수로 신뢰를 그렸다면, 여기서는 **일 한 종류씩** 넘기는 사다리이고 그 신뢰를 사람의 감이 아니라 PR 양식 · 스크립트 · 위험도 분류 · 기능 플래그 같은 장치가 받친다. ⚠️ 이 대비는 위키의 읽기다.

## 2026-12-22 — 곡선 대신 장치: 사회가 낯선 사람을 믿게 된 방법 ([[tech-bridge-cj-avilla-machine-trust]])

[[cj-avilla|CJ Avilla]](Anthropic)의 *Machine Trust* 발표 해설(내레이션 전달)은 신뢰를 *쌓이는 시간* 이 아니라 *받치는 장치* 로 본다.

- 자전거 비유: *"뒤에서 안장에 잡아주다가 손을 놓는 순간부터가 신뢰입니다."*(02:31~02:33) *"그는 지금이 막 손을 놓기 직전 시스템을 설계할 수 있는 이른 시기라고 봅니다."*(02:36~02:40)
- 사회의 선례(사회학자 Lynne Zucker, 1840~1920): *"사회는 신뢰를 만들어냈습니다. 학위와 보험 같은 제도로요."*(03:56~04:00)
- 에이전트에 옮긴 것이 [[machine-trust-layers|신뢰 4층]]이다 — 관찰 · 대응에서 모은 증거로 경계를 넓히거나 좁힌다. 이 페이지의 곡선이 *어떻게 신뢰가 쌓이는가* 라면 그 편은 *무엇이 신뢰를 받치는가* 다(위키의 대비).

## 2026-12-22 — *오래 쓰다 보면 감이 생긴다*: 모델마다 매긴 믿음의 기준선 ([[tech-bridge-theo-gpt-6-3-astra-openai-is-back]])

[[theo|Theo]]의 GPT-6.3 Astra 평가 해설. 한국어 해설(내레이션 전달 + Theo 원음 발췌 — 두 트랙 모두 원음을 영어로 잡았고 무캡션 구간이 없다, 공개 전 얼리 액세스 기간의 평가). 이 페이지의 신뢰 곡선이 **모델별 기준선** 으로 나온다.

- *"그런데도 태오는 아스트라가 더 좋은 모델이라고 말합니다. 믿을 수 있어서입니다."*(07:13~07:17)
- *"태오는 새 모델을 오래 쓰다 보면 그 모델의 말과 행동을 믿어도 되는지 감이 생긴다고 말합니다."*(07:17~07:24)
- 모델별: *"이전 육점이 아스트라와 솔은 끝내 믿지 못했고 오퍼스는 그 기준을 넘었고 페이블은 반쯤, 네오는 꼼꼼해서 믿을 만했다고 합니다."*(07:24~07:34)[=이전 6.2 Astra와 Sol · Neon]
- 믿음의 쓰임(원음): *"This is the one that if it says the code is ready to merge, I trust it and I merge."*(07:35~07:40) 조건: *"as long as you've had at least one other model take a quick look for some of those bigger, hairier changes."*(07:49~07:54)
- 결과: *"실제로 지난 며칠 동안 아스트라가 괜찮다고 해서 그대로 머지한 코드가 셀 수 없이 많다고 합니다."*(07:55~07:59)

믿음의 근거가 벤치마크가 아니라 **사용 기간** 이다(*오래 쓰다 보면*). 같은 편에서 벤치마크 전승을 보여 주면서도 *믿는 이유* 는 따로 든다. ⚠️ 얼리 액세스 기간(*지난 며칠*)의 경험이고, 기준선이 무엇으로 정해지는지는 말하지 않는다.

## 2026-12-26 — 실적으로 주는 자격증 ([[tech-bridge-ibm-eight-ai-predictions-2027]])

한국어 해설(내레이션 + IBM 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 예측이고, 원본 영상은 열지 않았다.

- [[aaron-baughman|Aaron Baughman]](신규)의 예측(내레이션 전달): *"실제 업무를 잘 해낸 기록으로 기술 자격증을 줍니다."*(08:04~08:07) *"믿을 만한 기록이 쌓이면 그때 더 큰 일을 맡깁니다."*(08:10~08:12)
- 이 페이지의 신뢰는 한 사람이 겪으며 쌓는 것이다. 자격증은 그것을 **남에게 넘길 수 있는 증명** 으로 바꾸자는 제안으로 읽힌다(위키의 읽기). → [[machine-trust-layers]]
