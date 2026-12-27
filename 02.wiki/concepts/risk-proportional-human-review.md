---
title: 위험 비례 사람 검토 (Risk-Proportional Human Review)
type: concept
category: pattern
tags: [human-in-the-loop, review, risk, automation, force-multiplier, migration, agents]
aliases: [승수로서의 AI, 가장 위험한 결정 곁의 사람, force multiplier]
related: [agent-trust-curve, named-human-accountability, verification-bottleneck, legacy-code-modernization, syntactically-correct-behaviorally-wrong, task-entropy-matrix, decision-quality, goal-level-delegation, model-calibration, system-1-model, action-reversibility, human-as-async-api, three-level-agent-review, human-loop-roles-relocation, shadow-traffic-verification, longest-wait-first, no-ai-slop-manifesto]
first-seen: tech-bridge-legacy-code-modernization-ai
sources: [tech-bridge-legacy-code-modernization-ai, tech-bridge-sdd-enterprise-lessons, tech-bridge-conductor-orchestras-not-factories, tech-bridge-warp-factory-engineering, tech-bridge-death-of-code-review, tech-bridge-jev-calibrated-decisions, tech-bridge-pocock-pr-bottleneck, tech-bridge-human-is-async-api, tech-bridge-gitar-agentic-pr-validation, tech-bridge-dental-clinic-ax-transformation, tech-bridge-three-level-agent-review, tech-bridge-pocock-skills-implement-spec-pr-retro, tech-bridge-laurie-voss-product-engineer, tech-bridge-ai-labs-claude-code-verification-review-loop, tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-anthropic-code-review-seven-layers, tech-bridge-lydia-hallie-rethinking-claude-code-best-practices, tech-bridge-pocock-21k-lines-questions-before-code, tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages, tech-bridge-grace-ableidinger-vibe-vs-agentic-coding, tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code, tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts, tech-bridge-kent-c-dodds-closing-the-agentic-loop, tech-bridge-anthropic-path-to-ai-native-sdlc-where-to-start, tech-bridge-google-cloud-five-developer-predictions-2027]
created: 2026-09-18
updated: 2026-12-27
---

# 위험 비례 사람 검토

**AI에게 기계적인 일을 배속시키고, 사람은 가장 큰 위험을 수반하는 결정 곁에 둔다.** 사람의 자리를 *루프 안/밖* 이나 *단계* 로 정하는 대신 **결정의 위험도**로 정하는 배치. [[anna-gutowska|Anna Gutowska]]([[ibm|IBM]])가 [[tech-bridge-legacy-code-modernization-ai]]의 처방으로 제시했다.

> 최고의 성과를 내는 팀들은 **AI를 자동화의 승수(force multiplier)로 활용**합니다. 그들은 이를 통해 **기계적인 작업 속도를 높이는 동시에, 가장 큰 위험을 수반하는 결정에 경험 많은 엔지니어들이 가까이 있도록** 합니다. 이러한 방식으로 AI를 사용하면 레거시 코드 마이그레이션이 **더 빠를 뿐만 아니라 더 철저하게** 이루어집니다. (08:26~08:48)

> ⚠️ ko는 *force multiplier* 를 **"시너지 효과"** 로 옮겼다. *승수* 는 **한 사람의 효과를 배로** 한다는 뜻이고, 그래서 이 문장의 구도(기계적 일은 배속, 위험한 결정은 사람)가 성립한다.

## 무엇이 다른가

이 위키가 가진 *사람의 자리* 명제들과 나란히 놓으면:

| 페이지 | 사람을 두는 기준 |
|---|---|
| [[agent-trust-curve]] (Lauren Tan) | **시간** — in-loop → 자동 병합 + 사후 리뷰로 **옮겨 간다** |
| [[named-human-accountability]] | **책임** — 이름 붙은 사람이 있어야 한다 |
| [[goal-level-delegation]] | **추상 수준** — 목표는 사람, 실행은 에이전트 |
| [[task-entropy-matrix]] | **수용 기준의 불확실성** — 검증이 실행과 구분되지 않으면 에이전트를 만들지 않는다 |
| **이 페이지** | **결정의 위험도** — 위험이 큰 결정 *곁에* 사람 |

[[task-entropy-matrix]]와 가장 가깝다 — 그쪽은 *어떤 작업을 에이전트에게 줄지*, 이쪽은 *한 작업 안에서 사람이 어디 서 있을지* 다. 그리고 **동일한 마이그레이션 안에서 자리가 갈린다** — 발견·번역·테스트 작성은 배속하고, *무엇을 서비스로 쪼갤지 · 어느 로직을 보존해야 하는지* 같은 결정은 사람이 본다(⚠️ 이 예시는 위키의 추론이다 — **소스는 "가장 큰 위험을 수반하는 결정"의 예를 들지 않는다**).

## 왜 "더 철저하게"인가

화자의 주장은 속도만이 아니다 — *"더 빠를 뿐만 아니라 더 철저하게"*. 논리는 이렇다: 기계적인 일(읽기·요약·번역·테스트 작성)이 배속되면 **사람의 시간이 위험한 결정으로 옮겨가고**, 그 결정이 더 많은 주의를 받는다. 즉 [[verification-bottleneck|검증 병목]]을 없애는 것이 아니라 **병목을 가장 값진 자리로 옮기는** 처방이다.

## 같은 소스 안의 긴장

같은 영상이 에이전트를 *"최소한의 사람 개입으로 순차적으로"*(05:24)라고 소개하고, 처방에서는 *"테스트, 사람 검토 및 검증을 마이그레이션 전 구간에"*(08:18)라고 한다. **개입을 줄이는 것과 검토를 전 구간에 두는 것이 같은 영상 안에서 정리되지 않는다** — 이 페이지의 기준(위험도)으로 읽으면 *개입은 줄이되 위험한 결정에는 남긴다* 가 되지만, **그렇게 말한 것은 위키이지 화자가 아니다.**

## 표시해 둔 것

> ⚠️ **"가장 큰 위험을 수반하는 결정"이 무엇인지 예시가 없다.** *"최고의 성과를 내는 팀"* 이 누구인지, 근거가 무엇인지도 없다. 위험도를 **누가 어떻게 판정하는가**(사람이 판정하면 그 판정이 병목)도 다뤄지지 않는다.

## 구체 예 — ERP 모듈의 criticality (2026-10-02 · [[tech-bridge-sdd-enterprise-lessons]])

위 IBM 편이 예시 없이 말한 "가장 위험한 결정"에 [[simon-martinelli|Simon Martinelli]]가 예를 붙인다. ERP의 모듈은 *"don't have all the same, how should I say, criticality"*(07:24~07:31) — 재고 관리가 멈추면 *"they can just go and grab a coffee"*(07:39~07:41), 주문 관리가 멈추면 *"the company probably will lose money"*(07:47~07:50). *"So you should do risk management and then decide how much review um your code probably needs. But that's not different from AI or manual driven development."*(07:52~07:59) 리뷰 방식은 PR 없이 **trunk-based + 두 개발자의 peer review**(24:38~25:04). ⚠️ 모듈별 리뷰 강도를 어떻게 정하는지의 기준표는 없다. ko는 *criticality* 를 **"비판적 사고"** 로 옮겼다.

## Anthropic — 0명 · 1명 · 2명, 분류기는 "무엇을 바꿨나"를 본다 (2026-11-08 · [[tech-bridge-anthropic-code-review-seven-layers]])

해설 전달: 문서 수정처럼 위험이 낮으면 사람 승인 0명, 보통 기능 변경 1명, 가장 위험한 코드 2명. *"등급은 누가 썼느냐가 아니라 무엇을 바꿨느냐를 보고 분류기가 정합니다."*(03:32~03:37) 그리고 *"AI의 승인은 절대 사람의 승인으로 쳐주지 않아요."*(03:39~03:41) 목표는 *대부분의 PR은 사람 최대 한 명, 그것도 작성자 본인이면 충분하게*. 해설의 적용 처방도 *위험 등급은 작성자가 아니라 변경 내용으로*.

## References

- [[tech-bridge-legacy-code-modernization-ai]] · [[anna-gutowska]] · [[ibm]]
- 관련: [[agent-trust-curve]] · [[named-human-accountability]] · [[goal-level-delegation]] · [[task-entropy-matrix]] · [[verification-bottleneck]] · [[legacy-code-modernization]] · [[syntactically-correct-behaviorally-wrong]] · [[decision-quality]]

## 코드베이스 구역판 — 슬롭 없는 구역 (2026-10-02 · [[tech-bridge-conductor-orchestras-not-factories]])

[[conductor|Conductor]]의 [[slop-free-zone]]은 이 페이지의 기준(결정의 위험도)을 **코드 위치**로 옮긴 형태로 읽힌다 — *"in our CI uh any change to migrations file requires the a uh a human to review it"*(05:51~06:02). DB 마이그레이션처럼 **되돌리기 어려운 곳**에는 강제 사람 검토, 나머지는 *"very loose"*(05:28~05:31). 이 페이지가 비워 둔 *"가장 큰 위험을 수반하는 결정의 예"* 에 대한 실무 사례 하나. ⚠️ 위험도 기준이라는 연결은 위키의 정리이며, 화자는 위험이라는 말을 쓰지 않는다.

## 공장의 코드 리뷰 칸 — 에이전트 먼저, 사람 투입은 리스크 관리 (2026-10-03 · [[tech-bridge-warp-factory-engineering]])

[[zach-lloyd|Zach Lloyd]]([[warp|Warp]])는 [[software-factory]]의 리뷰 단계를 *"in many ways the most painful part"*(10:53~10:54)라 하고, 처방을 이 원칙의 언어로 말한다 — *"I would have an agent do code review first, and then it becomes over time like a risk management exercise of like when do you bring in humans to do code review, but you want to have a step in here where humans can do it."*(10:59~11:13) 사람의 자리는 없애지 않고 **언제 부를지를 위험으로 정한다.** ⚠️ 위험 기준(무엇이 사람을 부르는가)은 말하지 않는다 — [[slop-free-zone]]의 migrations CI 게이트 같은 구체 규칙이 없다.

## 사람 체크포인트가 살아남는 세 자리 (2026-10-03 · [[tech-bridge-death-of-code-review]])

[[laurie-voss|Laurie Voss]]가 업계 사례를 훑은 뒤 같은 배치를 **관찰**로 내놓는다 — 사람 체크포인트는 *"moving around uh but it is surviving in predictable places"*(19:46~19:50):

1. *"where correctness isn't cheaply checkable"* → [[mergeability-gap]]
2. *"where uh the blast radius is large"* — 보안 민감 환경에선 사람 리뷰를 빼자는 말에 *"an immediate no"* (19:54~20:04)
3. *"wherever someone has to put their name on the result"* (20:04~20:08) → [[named-human-accountability]]

이 페이지의 기준(결정의 위험도)에 **검증 비용**(1번)과 **귀속**(3번)이 붙었다. 그리고 역할은 위로 — *"from inspecting the code directly to designing and tuning the systems that inspect the code and designing the definition of good"*(20:13~20:22). → [[automated-code-review]]

## 위험 비례를 숫자 하나로 — 보정된 확률의 임계값 (2026-10-09 · [[tech-bridge-jev-calibrated-decisions]])

분류 확률이 **> 0.9면 자동, 0.1~0.9면 사람, < 0.1이면 무시**(지원 이메일의 환불 판정, 10:45~12:05, 값은 예시). *"Because the numbers are calibrated, the threshold also tells us roughly how often the automatic path will be wrong. So the more a mistake is going to cost, the higher we would set the threshold."*(12:05~12:20) — 이 페이지의 *가장 위험한 결정 곁에 사람을* 이 **실수 비용에 맞춰 조정하는 임계값**으로 구현된다. 전제는 확률이 **보정돼 있다**는 것이다 → [[model-calibration]]. ⚠️ 사람 구간(0.1~0.9)으로 떨어지는 **물량**은 말하지 않는다 → [[verification-bottleneck]]

## PR 단위의 기준 — "every single one-way door you do" (2026-10-09 · [[tech-bridge-pocock-pr-bottleneck]])

[[matt-pocock|Matt Pocock]]은 이 원칙을 **PR 하나하나에 붙는 라벨**로 만든다 — 첫 원칙 *"some reviews are more important than others"*(17:02~17:07), 기준은 one-way/two-way door와 blast radius([[action-reversibility]]), 결과는 PR 하단의 *merge danger* 요약(18:22~18:32). 결론: *"You really don't need to review every single two-way door. Every single one-way door you do."*(22:06~22:12) IBM 편이 비워 둔 *"가장 위험한 결정이 무엇인가"* 에 Martinelli(모듈 criticality) · Conductor(마이그레이션 파일)에 이어 **세 번째 구체 예**(이메일 대량 발송 · 비싼 마이그레이션 · 데이터 손실)가 붙는다.

> ⚠️ ko 자막은 결론 문장을 캡션 경계에서 **"되돌릴 수 있는 모든 결정을 검토하십시오"** 로 쪼개 반대로 읽히게 했다(22:07~22:12). 위험도를 누가 판정하는지는 이 소스에서도 열려 있다.

## 반대편 비용에 이름이 붙는다 — alert fatigue (2026-10-10 · [[tech-bridge-human-is-async-api]])

[[temporal|Temporal]] 직원(설명란 기준 Melanie Warrick)이 *"When should the human be in the loop?"*(16:31)에 같은 기준으로 답한다 — *"the big thing you want to take into consideration is the cost of being wrong is high. Okay, it's a case- by case basis"*(16:35~16:43), *"especially in a security standpoint"*(17:02~17:04). 이 페이지의 소스들이 대개 **사람을 덜 부를 때의 위험**만 말했다면, 여기선 **사람을 너무 자주 부를 때의 비용**이 짝으로 선다: *"alert fatigue is real (…) you just start saying yes, yes, yes, yes, yes every time it asks you questions. So, you're trying to balance between those two"*(17:06~17:16). 사람을 부르는 쪽의 구현(대기를 blocking call로 만들지 않기)은 → [[human-as-async-api]].

> ⚠️ 기준선·수치·처방 없음 — *"That's the thing you've got to evaluate for the problems that you're solving."*(17:26~17:29) ko는 *cost of being wrong is high* 를 **"실수할 확률이 높습니다"** 로 옮겨 기준을 *비용* 에서 *확률* 로 바꿨다 — 이 페이지와 [[model-calibration]]이 구분하는 바로 그 두 축이다(Jev 편의 임계값은 *확률* 을 *비용* 에 맞춰 조정한다).

> ⚠️ **Contradiction (2026-10-14 · [[tech-bridge-gitar-agentic-pr-validation]])**: 이 페이지는 사람이 반드시 볼 변경을 위험도로 가른다(Pocock: *"Every single one-way door you do."*). [[gitar|Gitar]]의 [[ali-reza|Ali-Reza]]는 자동 승인·머지 조건을 *"you can define rules and conditions that control when uh PRs get automatically approved by the agent and merged automatically"*(05:18~05:31)로 **사용자 설정에 넘기고**, 어떤 PR이 자동 머지에서 빠져야 하는지는 말하지 않는다. 위험 비례 기준이 제품에 기본값으로 들어 있는지는 이 소스로 알 수 없다.

## 1인 사업장 판본 — 운영 설정만 직접 승인 (2026-10-17 · [[tech-bridge-dental-clinic-ax-transformation]])

1인 사업장 판본이다. 에이전트가 만들고 시험하고 고치되 *"실제 운용 설정을 바꾸는 중요한 순간에는 본인이 직접 승인"*(06:27~06:31)하고, 보험 서류는 77%를 자동 확정하고 나머지 줄만 사람이 본다(03:18~03:36). 위험이 큰 결정에 사람을 두는 배치가 해설 전언으로 확인된다.

## 위험이 오르면 늘어나는 것은 에이전트 검토 단계 — "not by me" (2026-10-20 · [[tech-bridge-three-level-agent-review]])

> ⚠️ Contradiction(긴장): [[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)은 *"the highest-stakes example"*(08:53)인 법적 요구서의 검토를 **persona 에이전트**(litigator · vendor's counsel · auditor, *"The two lawyer agents"* 10:26)에게 맡기고, 결론을 *"I believe them because everything I rely on has been thoroughly reviewed and validated first. And most importantly, not by me."*(11:57~12:03)로 맺는다. 위험에 비례해 올라가는 것은 사람의 개입이 아니라 검토 단계의 수다(*"Each level adds to the one before as the stakes go up."* 03:45~03:47). 이 페이지의 배치(가장 큰 위험의 결정 곁에 경험 많은 사람)와 갈린다. 다만 ① 사례 1의 첫 거짓은 **화자의 질문**으로 드러났고(*"It came out when I questioned the results."* 04:43~04:45), ② 요구서 발송을 결정한 사람·사람 변호사의 최종본 검토 여부는 발화되지 않는다. 그래서 "사람이 없다"가 아니라 **"사람이 검토자 자리에서 빠진다(결정자 자리는 미발화)"**로 읽는다. → [[three-level-agent-review]] · [[named-human-accountability]]

## merge danger — 리뷰를 없애지 않고 어디를 볼지 알려 준다 (2026-10-25 · [[tech-bridge-pocock-skills-implement-spec-pr-retro]])

/pr 스킬의 세 번째 칸(발췌, 화자 추정 [[eric-tech|Eric Tech]]): *"if this po quest[pull request] breaks what is impact in production can we actually roll back if something happen and also what is the blast radius"*(03:01~03:11). 해설: *"위험을 적는다고 검토가 없어지는 건 아니에요. 어디를 더 꼼꼼히 봐야 할지 알려 주는 거죠."*(03:22~03:26) [[tech-bridge-pocock-pr-bottleneck]]의 one-way/two-way door가 **PR 템플릿의 한 칸**이 됐다.

## "high blast radius code"만 리뷰하라 (2026-10-27 · [[tech-bridge-laurie-voss-product-engineer]])

[[laurie-voss|Voss]]의 첫 처방이다. *"be prepared for a world in which humans are barely involved in the production of code. So, write down your high blast radius code and make that be the only thing that you are reviewing anymore because the rest of it your automatic reviewers are going to get done."*(05:59~06:12) 핵심은 위험한 코드를 **미리 적어 둔다**는 것이다. 위험 판정을 PR마다 하지 않고 목록으로 고정한다. 10-25 merge danger(PR마다 위험 지점을 표시하는 방식)와 비교된다.

## classifier가 깊이를 정하고, 질문은 하나 — "고객에게 무슨 일이 생기나" (2026-11-02 · [[tech-bridge-ai-labs-claude-code-verification-review-loop]])

- **[Anthropic]**(발표자 전달) *"a change needs to get checked harder when a mistake in that feature could do more damage. And they don't choose on their own if a feature needs a full review or a quick one. They have an agent that sorts every change for them, which they call a classifier."*(09:00~09:13) — 위험 판정 자체를 에이전트에게 맡긴다.
- ⚠️ **[귀속 불분명]** 3등급: *"what happens to a customer if a feature breaks"*(09:17~09:18) — 보기만 틀리면 low, 기능이 멈추지만 잃는 것이 없으면 medium(나중에 고칠 수 있다), 돈을 잃거나 잠기거나 남의 데이터를 보면 high — *"You can't take those back once they happen."*(09:34~09:36) 시청자용 제안(*"You can sort your own changes as well"* 09:13~09:15)으로 나와 Anthropic classifier 기준인지는 모른다.
- **[AI Labs]** 등급을 eval 작성 스킬에 넘겨 *"a high-risk feature gets stricter evals than a low-risk one."*(09:49~09:53) — 위험이 사람 검토가 아니라 **eval 엄격도**를 정한다. 10-20 Gallon의 *"not by me"*(위험이 오르면 늘어나는 것은 에이전트 검토)와 같은 방향.
- 등급의 축이 **되돌릴 수 있는가**라는 점에서 [[action-reversibility]]와 겹친다.

## 녹색 · 노랑 · 빨강, 그리고 에이전트가 매기는 blast radius (2026-11-03 · [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]])

[[rob-shocks|Rob Shocks]](설명란 근거)의 해설에 위험 비례 검토가 두 번 나온다.

- **[Anthropic 전달]** Lauren Tan식 1시간 자동 머지 루프에 단서를 단다. *"if you look at how Anthropic approach this, you wouldn't apply this to every single type of bug or issue. You'd have green, yellow, and red in terms of blast radius. If something is highly critical, if it deals with payments, you're not going to have it auto merge in the step."*(04:02~04:16) ⚠️ 출처를 말하지 않는다. 11-01 AI Labs 편의 classifier 3등급(low · medium · high, 위 절)과 같은 방향이지만, 이 영상만으로는 같은 기준인지 알 수 없다.
- ⭐ **[발표자 자기 구성]** *"I mark every change by blast radius or at least I don't, I get the agent to do that, which is how much could break if this goes wrong."*(10:34~10:40) 에이전트가 리뷰 수준을 정한다. *"whether that's human, AI level 1, 2, or 3, and this involves various different levels of playwright testing and security testing."*(10:44~10:52) 백로그 분류에도 RICE와 함께 **blast radius 점수**를 쓴다(09:38~09:50). 위험 등급이 **사람 대 AI 리뷰의 라우팅 키**이자 **우선순위 입력**으로 두 번 쓰인다.
- 보안 쪽 결론도 같은 축이다. 결정은 *"in each of the codebases that you have set up based on their criticality"*(11:59~12:02) 내려야 한다고 한다.

## 2026-11-13 — 문서 0명 · 보통 1명 · 위험 2명 ([[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]])

[[lydia-hallie|Lydia Hallie]] 팀의 운영(해설 전달): 모든 PR을 Claude가 먼저 리뷰한다 — *"코드를 쓴 세션이 아니라 새 컨텍스트에서요."*(07:30~07:32) 그 뒤 사람이 얼마나 볼지는 위험도로 정한다: 문서 · 문구 수정은 자동 검사만 통과하면 끝, 보통 변경은 한 명, 위험한 변경은 두 명.

- 앞단에는 CI가 있다 — 세션 설정과 무관하게 모든 PR에 같은 검사, autofix를 켜면 실패 시 Claude가 돌아와 고친다. → [[automated-code-review]] · [[human-loop-roles-relocation]]
- ⚠️ *위험한 변경* 의 판정 기준은 발화되지 않는다.

## 2026-11-22 — PR 일곱 개 가운데 사람이 꼭 봐야 하는 것은 하나 ([[tech-bridge-pocock-21k-lines-questions-before-code]])

[[matt-pocock|Matt Pocock]]은 에이전트가 쓴 21,349줄을 통째로 리뷰하지 않고 차례로 쌓인 작은 PR 일곱 개로 나누게 한 뒤 위험에 따라 다르게 다룬다(한국어 해설 전달, 원음 무캡션).

- 가장 낮은 쪽: 용어집과 결정 기록만 바꾼 첫 PR은 *"보자마자 자동 머지를 켭니다."*(08:59~09:01)
- 가장 높은 쪽: *"일곱 개 중 꼭 사람이 봐야 한다고 한 건 하나뿐이었습니다."*(09:02~09:04) — 데이터베이스에 새 개념을 더하는 **마이그레이션**. 10-05 발표의 one-way door · blast radius 기준과 맞는 선택이다.
- 가장 큰 덩어리는 따로 묶는다: *"가장 큰 마지막 덩어리는 기능 플래그 뒤에 숨겨 네 개로 더 쪼갰습니다."*(08:46~08:48)
- ⚠️ 그런데도 그는 코드를 한 줄씩 읽었고 그 이유(09:14~09:49)는 무캡션이다. 결과로 보면 읽기의 산출물은 승인이 아니라 린트 규칙 후보 12개였다 — **필수 리뷰는 위험에 비례하고, 나머지 읽기는 환경을 고치는 재료** 라는 두 층으로 읽힌다(위키의 해석).

## 2026-11-24 — PR 설명의 세 칸과 *다섯 개에 하나* ([[tech-bridge-pocock-networkchuck-what-to-learn-instead-of-languages]])

[[matt-pocock|Matt Pocock]]의 NetworkChuck 대담 해설(내레이션 전달, 원음 무캡션).

- *"그다음은 사람 차례입니다. 그런데 매트는 모든 코드를 한 줄씩 읽지 않습니다."*(07:08~07:11)
- 에이전트가 쓰는 PR 설명의 세 칸: *"바뀐 것의 요약, 작동한다는 증거, 그리고 뭐지 위험입니다."*(07:14~07:18)[=머지 위험 — 10-25 절의 merge danger]
- 기준: *"사람의 눈은 되돌릴 수 없는 곳에 있습니다."*(08:13~08:15) → [[action-reversibility]]
- 낮은 쪽의 빈도가 숫자로 나왔다: 아키텍처 개선 스킬이 만드는 *"이런 자동 피알은 다섯 개에 하나쯤만 직접 확인합니다."*(11:21~11:23) 그리고 도메인에 따라 달라진다는 단서 — 금융이나 의료였다면 달랐을 것이라고 덧붙였다는 전달(11:24~11:26, ASR 일부 불확실).

⚠️ **머지 위험을 누가 어떻게 매기는지에 대한 설명(07:20~08:10)은 무캡션이다.** 뒤이은 *양쪽 문은 훑어보고 한쪽 문은 천천히 엽니다*(08:11~08:13)는 two-way / one-way door로 읽히나 글자가 달라 인용하지 않았다.

## 2026-11-25 — 사람의 검토를 *어디에* 넣을까: 긴 고리와 서명 ([[tech-bridge-grace-ableidinger-vibe-vs-agentic-coding]])

IBM Technology 영상([[grace-ableidinger|Grace Ableidinger]])의 한국어 해설. 입문 정리이고 측정은 없다. ⚠️ 화자 원음 무캡션.

- 물음이 이 페이지와 같다: *"그럼 사람의 검토를 작업 흐름 어디에 넣어야 할까요? 여기서 에이전틱 코딩이 나옵니다."*(02:48~02:52)
- 위험에 맞춘 자리: 안전 장치 다섯 가운데 거버넌스 — *"되돌릴 수 없거나 비용이 큰 결정에는 사람이 서명합니다."*(06:39~06:41) → [[action-reversibility]]
- 작업으로 가른 예: 빠른 버그 수정 · 변수 이름 바꾸기는 짧은 고리로 충분할 수 있고, *"새 기능을 프로덕션에 올리거나 데이터베이스나 결제 시스템을 건드리거나 큰 리팩토링을 할 때는 내가 운전대를 잡은 에이전틱 루프가 맞습니다."*(07:47~07:55)
- 자율과 함께 커진다: *"에이전트가 알아서 하는 일이 늘수록 테스트와 승인, 롤백, 감사 기록도 더 중요해집니다."*(08:03~08:07)

→ [[vibe-vs-agentic-coding]](신규)

## 2026-11-28 — 사람이 봐야 하는지를 분류기가 정한다 ([[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]])

[[anthropic|Anthropic]] 플랫폼 팀의 코드 리뷰([[katelyn-lesse|Katelyn Lesse]] 인터뷰의 한국어 해설, 내레이션 전달). 위험에 비례해 사람을 둔다는 원칙이 **장치** 로 나온 사례다.

- *"모든 변경마다 클라우드 분류기가 돌면서 사람이 봐야 하는지 판단합니다. 봐야 한다면 몇 명이 어느 팀이 봐야 하는지까지 정하고 아니면 사람 없이 바로 병합합니다."*(06:37~06:47)[=Claude 분류기]
- 사람 없이 가는 쪽: *"예를 들면 새 모델이 나올 때마다 SDK 버전을 올리는 일처럼 수없이 해본 기계적인 변경입니다."*(06:49~06:53) *"깨진 테스트 때문에 CI가 빨갛게 되면 에이전트가 알아서 고칩니다. 대부분 아무도 들여다보지 않습니다."*(06:55~06:59)
- 사람이 남는 쪽과 방향: *"위험한 변경은 아직 사람이 봅니다. 다만 사람이 필요없는 비율을 조금씩 올리는 게 목표입니다."*(07:01~07:05)
- 같은 꼴이 온콜에도 있다 — 알림을 Claude가 먼저 받아 잡음을 거르고, *"물론 진짜 장애에서 사람을 아예 안 깨우는 단계는 아직 아닙니다. 지금은 잡음을 거르는 첫 관문까지입니다."*(08:02~08:06)

분류기가 정하는 것이 *볼지 말지* 만이 아니라 **몇 명이 어느 팀이** 까지라는 점이 이 페이지의 앞선 소스들보다 구체적이다. ⚠️ 분류 기준 · 오판율 · 사람 없이 병합되는 비율은 캡션에 없다. 도입부의 *PR의 80%는 꼼꼼히 읽지 않았습니다* 가 이 분류기의 결과인지도 캡션은 잇지 않는다(그 대목은 무캡션). → [[automated-code-review]]

## 2026-12-22 — 걸린 것이 클수록 깐깐하게: 읽기 · 되돌릴 수 있는 쓰기 · 되돌릴 수 없는 일 (Netflix, [[tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts]])

한국어 해설(내레이션 전달, 발표 원음은 끝 문장 하나만 캡션에 있다 — 발췌 자리 다섯 곳 약 2분 31초 — 영상의 25%가 무캡션, 원본 발표 `CPFzXqnxIfk` 미열람).

- *"얼마나 깐깐하게 볼지는 걸린 것의 크기가 정합니다."*(07:25~07:27)
- 읽기: *"읽기만 하는 질문이면 답하고 뜬마다 이름표를 붙이면 됩니다. 숫자가 틀려도 바로 잡을 수 있으니까요."*(07:27~07:32)[=답마다]
- 되돌릴 수 있는 쓰기: *"대시보드를 고치는 일처럼 되돌릴 수 있는 쓰기라면 주인을 한 명으로 분명히 하고 기록을 남깁니다."*(07:34~07:37)
- 되돌릴 수 없는 일: *"되돌릴 수 없는 일이라면 멈추고 사람에게 묻습니다."*(07:39~07:41)

사람의 검토를 넣는 문턱을 **가역성** 으로 세 칸 나눈 사례다(→ [[action-reversibility]]). 맥락은 코드 리뷰가 아니라 사내 데이터 에이전트의 도구 충돌이다 — [[silent-tool-choice]].

## 2026-12-22 — 위험도별 머지: 낮음 · 중간은 CI 통과로, 인증 · 결제 · 데이터 이전은 사람을 기다린다 (Kent C. Dodds · [[tech-bridge-kent-c-dodds-closing-the-agentic-loop]])

한국어 해설(내레이션 전달, 발표 원음의 글자는 캡션에 0 — 발췌 자리 아홉 곳 약 4분 5초 — 영상의 32%가 무캡션).

- *"낮은과 중간은 CI가 통과하면 바로 뭐지 합니다."*(07:48~07:50)[=머지] *"인증, 비밀 키, 결제, 데이터 이전 것처럼 되돌리기 어려운 변경은 위험도 높으므로 글을 기다립니다."*(07:51~07:57)[=그를]
- 운영 신호의 분류: *"버그면 바로 PR을 엽니다. 제품을 어떻게 할지 정해야 하는 문제면 손대지 않고 그가 고를 선택지를 남겨둡니다."*(11:00~11:06)

위험의 기준이 [[action-reversibility|되돌리기 어려움]]이다. 사람의 검토는 코드가 아니라 **한 방향 문과 제품 결정** 에만 들어간다.

## 2026-12-22 — 세 무리의 등급표: 실험 · 잦은 작은 수정 · 결제와 본인 확인 ([[tech-bridge-anthropic-path-to-ai-native-sdlc-where-to-start]])

Anthropic의 AI-native SDLC 도입 가이드 해설. 한국어 해설(Anthropic 글을 옮긴 내레이션 — 원음 발췌 없음, 무캡션 구간 없음). 이 페이지의 원칙이 **등급을 나누는 절차** 와 함께 나온다.

- 문제: *"둘 다 똑같은 절차를 밟게 해 놓으면 시제품을 들여다보는 동안 결제 코드는 계속 차례를 기다려야 합니다."*(04:08~04:15)
- 나누는 법: *"엔트로픽은 경험 많은 개발자와 규정 담당자가 최근에 바꾼 코드를 함께 보라고 권합니다. 예전 사고 기록도 꺼내 봅니다."*(04:15~04:21)[=Anthropic] *"잘못되면 어디까지 영향을 줄지, 꼭 지켜야 하는 규정은 뭔지 따져서 세 무리로 나눕니다. 이유도 같이 적습니다."*(04:23~04:30)
- 실험(버릴 코드 · 시제품): *"사람이 완성된 결과물을 보고 의도대로 나왔는지 확인합니다."*(04:34~04:36)
- 잦은 작은 수정(테스트 갖춤): *"사람이 테스트 결과를 읽고 검토해서 지적한 내용을 확인합니다."*(04:41~04:45)
- 결제 · 본인 확인: *"뭘 만들겠다고 적어 놓은 문서부터 실제 출시까지 단계마다 사람이 살펴봅니다."*(04:48~04:53)
- 그 위에 AI 승인: *"사람이 미리 정한 위험 등급과 규칙을 바탕으로 누가 승인할지, 어떤 경우에 클로드가 승인해도 될지 가립니다."*(06:26~06:31)

검토 시간을 늘리지 않고 **배분** 을 바꾸는 처방이다 — *"잘못됐을 때 피해가 큰 일에 더 오래 집중할 수 있겠죠."*(04:57~05:00) 등급마다 사람이 보는 대상이 다르다(결과물 · 테스트 결과 · 문서부터 출시까지 전 단계)는 점이 이 페이지에 더해진다.

## 2026-12-27 — 라면과 급식: 틀렸을 때 얼마나 큰일인가 ([[tech-bridge-google-cloud-five-developer-predictions-2027]])

한국어 해설(내레이션 + Google Cloud Tech 영상의 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 원본 영상은 열지 않았다.

- [[philip-kiely|Philip Kiely]](신규)는 간단한 웹사이트라면 *"I don't need to look at anything."*(02:09~02:11) 라고 하고, 성능이나 안정성이 치명적이면 훨씬 깊이 이해해야 한다고 한다.
- 해설의 정리: *"얼마나 꼼꼼히 볼지는 누가 썼느냐가 아니라 틀렸을 때 얼마나 큰일이 나느냐로 정하는 겁니다."*(02:44~02:48)
- 이 페이지의 원칙을 **작성자와 무관하게** 적은 문장이다. AI가 썼다는 사실은 등급을 올리는 이유가 되지 않는다. [[no-ai-slop-manifesto|선언문]]도 무엇을 볼지는 걸린 것에 달렸다고 적는다(원문 *What subset depends on the stakes*).
