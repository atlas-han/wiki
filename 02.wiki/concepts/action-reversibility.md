---
title: 행동 가역성 (Action Reversibility)
type: concept
category: framing
tags: [reversibility, blast-radius, sandbox, trust, undo]
aliases: [가역성, undo 없음, 폭발 반경, one-way door, two-way door]
related: [agent-governance-layers, knowledge-work-agent-gap, agentic-misbehavior, trusted-throughput, deny-and-continue, black-box-agent-approach, no-silent-write, build-time-vs-runtime-tools, secure-tool-evolution, risk-proportional-human-review, product-polish-patterns, shaping-the-build, human-loop-roles-relocation, proactive-vs-aggressive-agents]
first-seen: tech-bridge-knowledge-work-agent-infrastructure
sources: [tech-bridge-knowledge-work-agent-infrastructure, tech-bridge-agent-to-agent-as-search, tech-bridge-build-time-vs-runtime-tools, tech-bridge-pocock-pr-bottleneck, tech-bridge-lauren-tan-pocock-podcast-full, tech-bridge-railway-polished-internal-tools, tech-bridge-claude-duet-proactive-assistant, tech-bridge-dan-martell-grokbot-daily-automation, tech-bridge-andrew-ng-ai-engineering-skills-map, tech-bridge-ai-labs-claude-code-verification-review-loop, tech-bridge-lydia-hallie-rethinking-claude-code-best-practices, tech-bridge-kent-c-dodds-closing-the-agentic-loop, tech-bridge-addy-osmani-hand-claude-code-bigger-work, tech-bridge-josh-elman-peter-yang-personal-agents-2027]
created: 2026-09-09
updated: 2026-12-29
---

# 행동 가역성

**되돌릴 수 있는지 여부가 에이전트를 신뢰하는 *시점* 을 결정한다**는 프레이밍.

## 신뢰의 시점이 앞으로 이동한다

| | 코드 | 지식 노동 |
|---|---|---|
| 되돌리기 | `revert` · `bisect` | 발송된 메일 · 송금 · hard delete — **없다** |
| 신뢰의 시점 | **사후** — 돌려보고, 확인하고, 틀렸으면 되돌린다 | **사전** — 행동하기 *전에* 신뢰해야 한다 |
| 실패의 성질 | 나쁘지만 **영구적이지 않다** | **영원하다** |

> 그게 이 에이전트들이 코딩 에이전트는 결코 그렇지 않았던 방식으로 위험하게 느껴지는 이유입니다. **자주 실패해서가 아니라, 저기서는 실패가 영원하기 때문입니다.** — [[tech-bridge-knowledge-work-agent-infrastructure]]

그리고 가역성이 있다는 사실 자체가 **에이전트를 풀어놓을 수 있게 하는 조건**으로 제시된다:

> 그게 **에이전트를 마음껏 풀어놓을 자신감을 주는 것**입니다 — 망가뜨려도 **돌아올 길이 있기** 때문입니다.

## 샌드박스가 undo의 대체물이다

되돌릴 수 없는 행동(hard delete 등)에 대한 처방은 **실제 도구를 흉내 낸 샌드박스**다. 에이전트가 먼저 샌드박스에서 실행하고, 사람이 검토하고, 그 다음 현실로 간다.

> **코드에서는 실수가 일어난 뒤에 되돌립니다. 여기서는 일어나기 전에 잡습니다. 타이밍은 다르지만 결과는 같습니다 — 달라붙지 않는 실수.**

메일 200통 사건에 적용하면: 되돌릴 수 있는 행동에는 되돌리기 버튼을, 그럴 수 없는 것은 샌드박스를 먼저 때리고 **"당신의 메일 200통이 삭제되려고 합니다. 하시겠습니까?"** 라는 알림이 갔을 것이다.

## 폭발 반경이 게이트의 크기를 정한다

[[agent-governance-layers]]의 *게이트마다 크기가 다르다* 는 서술과 같은 축이다 — **되돌릴 수 있는 행동에는 얇은 게이트, 되돌릴 수 없는 행동에는 두꺼운 게이트.** 이 위키의 [[deny-and-continue]]가 다룬 *막되 멈추지 않기* 도 같은 계열의 처방이다.

## ⚠️ 발표자 본인이 인정하는 한계

> **가역성은 지식 노동에서 복제하기 가장 어렵습니다.** 코드에 있는 방식의 진짜 undo는 아마 지식 노동의 **모든 시나리오에 존재하지 않을 것입니다.**

> **아직 다 되지는 않았습니다.**

**샌드박스의 충실도 문제가 다뤄지지 않는다** — 모의 환경과 실제 환경의 차이에서 오는 오검증 위험이 논의되지 않는다. 어떤 행동이 되돌릴 수 있는지의 분류를 *수십억 건의 행동에서 배우고 있다* 고만 말하고 그 분류 기준은 제시되지 않는다.

## 정보 공개는 되돌릴 수 없다 (2026-09-10)

[[tech-bridge-agent-to-agent-as-search]]가 이 개념을 코드·앱 행동에서 **정보 공개**로 옮긴다. *"누가 무엇을 승인하고, 무엇이 로깅되고, 무엇이 되돌릴 수 있는가?"* — 그리고 오공개의 결과: *"누군가 해고되기도, 고객이 고소하기도."* [[black-box-agent-approach|블랙박스]]가 승인을 **쓰기 직전**에 두는 것은 이 개념의 논리(되돌릴 수 없는 행동 앞에 신뢰를 세운다)와 같다. ⚠️ 그런데 같은 소스의 악몽 시나리오(*질문 자체가 이직 면접 중임을 드러낸다*)는 **읽기에서 추론된 것이 답에 새면 읽기도 되돌릴 수 없는 행동**이 된다는 것을 보여준다 — 소스는 이 함의를 짚지 않는다. 같은 날 [[tech-bridge-company-brain-security]]의 [[no-silent-write]]는 공유 지식에의 쓰기를 되돌리기 어려운 행동으로 보고 승인을 **앞**에 둔다.

## 되돌릴 수 없는 행동을 도구에서 뺀다 (2026-09-11)

[[tech-bridge-build-time-vs-runtime-tools]]([[google-cloud|Google Cloud]])가 이 개념에 **세 번째 처방**을 더한다. Composio는 *샌드박스가 undo의 대체물*, Greze·PromptQL은 *쓰기 직전 승인* 이었다. Google Cloud는 **undo가 필요한 행동을 도구에서 아예 뺀다** — 읽기 전용 제한을 **데이터베이스 드라이버 수준**까지 내리고, 프로덕션 도구는 미리 정의한 SQL만 실행한다([[secure-tool-evolution]]).

그리고 가역성이 [[build-time-vs-runtime-tools|도구 분류의 기준]]이라는 것을 명시한다 — 빌드타임 도구가 사람을 요구하는 이유는 *"데이터베이스를 지우고 싶지는 않으니"*, 즉 되돌릴 수 없는 행동이 가능하기 때문이다. 근거 사례는 오류를 만난 에이전트가 **테이블을 삭제하고 새로 만든** 것 — 이 개념이 말한 *"실패가 영원하다"* 의 데이터베이스 판이다(⚠️ 실제 사고인지 데모인지 소스가 가르지 않는다).

[[agent-tool-design-practices]]의 *읽기 도구와 쓰기 도구 분리 — 읽기는 자동 승인, 쓰기는 사용자 확인* 은 이 개념의 *얇은 게이트 / 두꺼운 게이트* 를 **도구 이름에 새긴 것**이다 — 분류기가 행동을 보고 판정할 필요 없이, 도구 종류만으로 게이트 크기가 정해진다.

## References

- [[tech-bridge-knowledge-work-agent-infrastructure]] · [[composio]] · [[karan-vaidya]]
- [[tech-bridge-agent-to-agent-as-search]] — 정보 공개의 비가역성 (2026-09-10)
- [[tech-bridge-build-time-vs-runtime-tools]] — 되돌릴 수 없는 행동을 도구에서 뺀다 · 가역성=도구 분류 기준 (2026-09-11)

## PR마다 적는 가역성 — one-way / two-way door와 merge danger (2026-10-09 · [[tech-bridge-pocock-pr-bottleneck]])

[[matt-pocock|Matt Pocock]]은 이 개념을 **PR 리뷰의 분류 기준**으로 쓴다 — *"this AWS terminology, which is is it a one-way door or is it a two-way door?"*(17:21~17:29). 이 페이지의 첫 표(코드 = 사후 신뢰, 되돌릴 수 있다)와 같은 출발: *"most PRs that you have will be two-way doors. You can merge the PR and then always pull it back later"*(17:29~17:34), 토목 기사라면 *"that bridge is going down"*(17:41~17:46). 그러나 **코드 안에도 one-way door가 있다** — *"a very simple change accidentally blasts out an email to 60,000 people"*, *"expensive migrations or data loss"*(17:56~18:09). 여기에 **blast radius**(*"What can go wrong? And if things do go wrong, how bad is it?"* 18:12~18:19)를 더해, 모든 PR 하단에 **merge danger** 요약을 붙인다(*"this one is a two-way door. Its blast radius is localized"* 18:25~18:29).

Composio 편이 *코드 vs 지식 노동* 으로 가역성을 갈랐다면, 이쪽은 **코드 변경 하나하나**를 가른다 — 이메일 발송·DB 마이그레이션은 코드 안에 있는 지식 노동형 부작용이다. → [[risk-proportional-human-review]] · [[agent-distributed-systems]]

> ⚠️ 60,000명 이메일이 실제 사건인지 가상 예인지 미발화. merge danger 판정을 누가(에이전트? 사람?) 하는지도 발화되지 않는다 — PR 스킬은 *"currently in progress"*(16:37~16:40).

## 검증 가능성이 one-way를 two-way로 바꾼다 — 그리고 "답이 없다" (2026-10-10 · [[tech-bridge-lauren-tan-pocock-podcast-full]])

[[matt-pocock|Matt Pocock]]이 위 절의 틀(one-way / two-way door)로 [[lauren-tan|Lauren Tan]]에게 묻는다 — 의료·법률·금융처럼 *"most of your PRs (…) are one-way doors"* 라면?(54:47~55:19) ⚠️ 당사자 진술.

- *"it all comes back to me to the quality of the verification that you're able to um get out of your agents"*(55:26~55:36). ⭐ *"for domains where the work is verifiable, this is easier, right? and the the oneway doors become two-way doors in a sense"*(55:36~55:47) — **검증이 충분하면 가역성을 대신한다**는 주장. 이 페이지의 다른 소스들이 one-way door를 **게이트·사람 리뷰**로 다룬 것과 방향이 다르다.
- 검증이 어려운 영역에선 *"it's very hard to get to that point"*(55:55~55:59), ⭐ *"I think it's a great question that I don't really have the answer to"*(56:29~56:34).
- 기대: 증명을 프로그래밍과 합친 에이전트 지향 언어(*"bend"* 56:53, ⚠️ 판독 미확정), *"if the proofs show you that it's correct, then why wouldn't you just merge it? Um but of course, yeah, not all domains are verifiable."*(58:11~58:20) → [[ai-formal-verification]] · [[verifiable-goals]]
- ⚠️ 위키의 주석: "검증되면 two-way"는 **코드의 정확성**에 대한 말이다. 데이터 손실처럼 *실행 결과* 가 되돌릴 수 없는 경우(진행자의 예 *"cause data loss"* 55:05~55:11)를 증명이 막는지는 화자가 따로 말하지 않는다.

## 제품 사용자의 two-way door — 삭제 취소와 보관 (2026-10-19 · [[tech-bridge-railway-polished-internal-tools]])

이 페이지는 에이전트의 행동을 다뤘다. [[mahmoud-abdelwahab|Mahmoud Abdelwahab]](⚠️ 이름 추정)은 에이전트가 만드는 **제품의 사용자 행동**에 같은 원리를 건다. 에이전트의 기본값은 삭제 버튼 → 확인 대화상자 → 즉시 삭제(07:29~07:40)다. 그가 요청하는 것은 UI에서 바로 지우고 *"you have like a couple of seconds where you could change your mind"*(07:54~07:58)를 준 뒤 실제로 지우는 *"delayed action"*(08:14~08:16)과, 지우지 않고 숨기는 보관/보관 해제(08:16~08:41)다. 확인 대화상자(사전 승인)를 사후 취소로 바꾸는 것이다. → [[product-polish-patterns]]

## 개인 비서의 4동사 게이트와 승인 불가 영역 (2026-10-24 · [[tech-bridge-claude-duet-proactive-assistant]])

[[claude-duet|Claude Duet]](발췌, 화자 미상): *"before it sends a message, makes a payment, signs a document, or deletes anything, it shows you what exactly it's about to do and waits for your approval."* 해설은 두 단계로 나눈다 — **읽기·정리·초안은 먼저**, 밖으로 보내기·결제·삭제는 승인 후. 그리고 *"주식거래나 계좌[ 간] 송금처럼 승인해도 할 수 없는 일도 있고요."*(03:14~03:17) → 이 페이지의 one-way door 구분이 **동사 목록**으로 제품에 들어갔고, 그 위에 **승인으로도 열리지 않는 층**이 하나 더 있다. [[no-silent-write]]와 같은 방향. ⚠️ 2차 진술.

## 사용자가 프롬프트로 거는 게이트 — 결제 · 제출 전 승인, 돈은 아예 못 옮기게 (2026-10-31 · [[tech-bridge-dan-martell-grokbot-daily-automation]])

[[dan-martell|Dan Martell]](⚠️ 추정)의 [[grokbot|Grok Bot]] 프롬프트들이 같은 구분을 **사용자 지시문**으로 건다. 위 Duet 절은 제품 기본값이었다.

- travel bot: *"Once I pick one, fill in the booking and ask for my okay before you pay."*(03:00~03:04) — 채우기는 봇, 선택 · 결제는 사람.
- family bot: *"Fill out the forms when I ask, and get me the okay before you submit anything."*(03:54~03:58)
- finance bot: 읽기 전용 접근 + *"And never move money or pay anything."*(04:51~04:53) — Duet의 *"승인해도 할 수 없는 일"* 층과 같은 자리.
- 이메일은 **초안만** 만들고 보내지 않는다(*"review mode only"* 02:40).

> ⚠️ 게이트가 프롬프트 지시만으로 지켜지는지, 제품 권한으로 강제되는지는 발화되지 않는다(finance bot의 *"read-only access"* 제외).

## 프로젝트 단계의 one-way / two-way door (2026-11-01 · [[tech-bridge-andrew-ng-ai-engineering-skills-map]])

[[andrew-ng|Ng]](제목 · 설명란 · 태그 근거)이 같은 은유를 **PR · 행동**이 아니라 **프로젝트 단계**에 쓴다: *"The answer is stage-dependent and it depends a lot on, you know, what Jeff Bezos calls one-way doors versus two-way doors."*(07:16~07:23) 초기에는 *"build a quick and dirty prototype, see what happens, throw it away"*(07:54~07:58), 이후에는 아키텍처 · 민감 데이터 · 보안을 신중히(08:01~08:12). 초기의 자유에도 *"so long as you can do it in a responsible, safe way"*(07:49~07:54) — 민감 데이터 유출만은 one-way로 남긴다. ⚠️ 어느 결정이 one-way인지의 적용 예는 없다. → [[shaping-the-build]]

## 몇 분 안에 되돌릴 수 있으면 덜 읽어도 된다 (2026-11-02 · [[tech-bridge-ai-labs-claude-code-verification-review-loop]])

- **[Anthropic]**(AI Labs 전달) *"The Claude code team can undo almost anything they release in minutes, and that's what lets them read less."*(11:40~11:46) — 되돌림 속도가 **리뷰 깊이의 예산**이 된다. 같은 영상의 위험 등급도 축이 같다: 돈 · 잠금 · 남의 데이터 노출은 *"You can't take those back once they happen. So, those changes are high risk."*(09:34~09:38)
- **[AI Labs]** 개인 개발자 판본은 Git: 기능마다 브랜치, CLAUDE.md에 *"use Git and make its own branch for each feature. It should also save every version that works."*(13:43~13:50), fix-a-bug 스킬이 버그를 재현해 원인 추정을 확인한 뒤 고치거나 이전 버전으로 롤백(13:24~13:57).
- ⚠️ "몇 분"은 발표자 전달이고 측정 없음. → [[risk-proportional-human-review]]

## 2026-11-13 — 거절 규칙을 붙일 곳: *되돌릴 수 있는가?* ([[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]])

[[lydia-hallie|Lydia Hallie]](Anthropic Claude Code 팀) 발표 해설은 가역성을 **사람 승인이 아니라 하드 거절 규칙을 붙일 기준** 으로 쓴다. 코드를 잘못 썼다면 git으로 되돌리면 되니 모델에 맡기고, *"하지만 영어지는 것, 비밀값이 드러나는 것, 바깥으로 나가는 것은 되돌릴 수 없습니다. 이런 건 규칙으로 만듭니다."*(04:08~04:14)[=지워지는 것(추정)] 예: auto mode가 기본 허용하는 `.env` 읽기를 거절 규칙 한 줄로 막는다.

- 리디아의 *질문 하나* 원문은 무캡션이다(챕터 제목 *거절 → 규칙: 되돌릴 수 있는가?*).
- 클라우드 세션에서도 같은 선이 남는다 — *"머신은 버리면 되지만 푸시된 커믹과 전송된 메시지는 남습니다."*(05:49~05:51)[=커밋] 머신은 가역, 외부로 나간 것은 비가역.
- 맺음: *"되돌릴 수 없는 것만 규칙으로 막고 나머지는 환경과 검사에 맡기는 것이었죠."*(08:28~08:33) → [[human-loop-roles-relocation]]

## 2026-12-22 — 두 종류의 문: PR 양식의 되돌리기 칸과 기능 플래그 (Kent C. Dodds · [[tech-bridge-kent-c-dodds-closing-the-agentic-loop]])

한국어 해설(내레이션 전달, 발표 원음의 글자는 캡션에 0 — 발췌 자리 아홉 곳 약 4분 5초 — 영상의 32%가 무캡션).

- *"두 번째 칸은 되돌리기 쉬운지 묻습니다. 문으로 치면 두 종류예요."*(04:21~04:22) *"들어갔다 바로 나올 수 있는 문. 그리고 한 번 들어가면 돌아올 수 없는 문."*(04:25~04:28)
- 예: *"하지만 이름과 성 칸을 하나로 합치면 이름 안에 띄어쓰기 때문에 다시는 정확히 나눌 수 없습니다."*(04:32~04:38) *"그래서 되돌릴 수 있는 변경이면 에이전트가 알아서 뭐지 하고 한 방향 문이면 뭐지 하지 않고 그가 볼 때까지 기다립니다."*(04:38~04:45)[=머지]
- 한 방향 문을 양방향으로: *"첫째는 기능 플래그. 기능을 스위치로 껐다 켤 수 있으면 한 방향 문도 양 방향 문이 됩니다."*(09:58~10:02) *"플래그마다 주인과 지표, 언제 걷어낼지를 정해 둡니다."*(10:02~10:05)
- 백업은 시험해야 백업이다: *"그래서 그는 말합니다. 직접 시험해 보지 않았다면 그건 그냥 연극이라고."*(10:48~10:50) ⚠️ 사고의 경위(10:12~10:41)는 무캡션.

가역성을 **에이전트가 PR마다 스스로 적는 칸** 으로 만들고 그 값으로 머지 여부를 가른다 — 사람의 개입 지점을 가역성으로 정하는 사례다.

## 2026-12-28 — 읽기 전에 묻는다: 제일 되돌리기 힘든 게 뭐야 ([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 X 글이고 위키는 열지 않았다. 데모 프로젝트의 결과다.

- 코드를 읽기 전의 질문: *"이번에 고친 것 중에 잘못되면 제일 되돌리기 힘든 게 뭐야?"*(08:22~08:26) 확인하지 못한 것과 묻지 않고 결정한 것도 함께 말하게 한다.
- 먼저 볼 곳: *"특히 결제나 로그인, 데이터 삭제처럼 되돌리기 힘든 변경부터 살펴보시고요."*(08:53~08:58)
- 12-22 절이 PR 양식의 칸으로 만든 것을 여기서는 검토자가 묻는다. 가역성이 병합 여부뿐 아니라 **읽는 순서** 를 정한다.

## 2026-12-29 — 묻지 않은 1,000달러 ([[tech-bridge-josh-elman-peter-yang-personal-agents-2027]])

한국어 해설(인용은 ko-orig, `원본` 표시는 인터뷰의 영어 자동 자막). [[josh-elman|Josh Elman]]과 [[peter-yang|Peter Yang]]의 사용 경험이고 측정은 없다.

- 식당에 자리가 없자 비서가 되파는 예약을 산다면: *"did I actually authorize it to spend that amount of? money for me? You're not sure."*(04:58~05:02)
- 해설의 답은 값을 찾은 순간에 보여 주는 것이다: *"비서가 이 자리를 찾은 순간에 가격을 보여 주면 내가 직접 고를 수 있죠."*(05:16~05:20)
- 비밀번호 재설정은 되돌릴 수는 있어도 맡긴 적이 없는 일이다. 가역성만으로는 멈출 곳을 다 정하지 못한다(위키의 읽기). → [[proactive-vs-aggressive-agents]]
