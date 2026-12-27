---
title: 프로덕션 트레이스 → eval 태스크 플라이휠 (Production Trace Eval Flywheel)
type: concept
category: pattern
tags: [evals, production-traces, regression-tasks, hill-climbing, observability, self-improvement, flywheel]
aliases: [eval flywheel, eval 플라이휠, 평가 플라이휠, production traces to eval tasks, 프로덕션 트레이스를 평가 태스크로]
related: [research-production-agent-parity, yaml-agent-eval-pipeline, self-harness, skill-evals, generator-evaluator-pattern, verifiable-goals, automated-ai-research, field-level-unit-test-evals, agent-state-machine, eval-platform-maturity-stages, taste-encoded-evals, trace-to-memory-loop, open-model-customization-loop, post-training-northstars]
first-seen: tech-bridge-wandb-aria-self-improving-agent
sources: [tech-bridge-wandb-aria-self-improving-agent, tech-bridge-goodbye-slop-state-machines, tech-bridge-braintrust-eval-platform-systems-problem, tech-bridge-langchain-learning-agent-memory, tech-bridge-braintrust-agentic-vs-vector-search-eval, tech-bridge-fireworks-train-to-deploy-open-models, tech-bridge-lee-robinson-always-on-agents, tech-bridge-harrison-chase-agent-improvement-loop, tech-bridge-greptile-daksh-gupta-build-review-agent, tech-bridge-salesforce-claude-code-agentic-shift, tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication, tech-bridge-yacine-mahdid-agent-shapes-long-horizon-harness, tech-bridge-theo-prompts-should-feel-delusional, tech-bridge-anthropic-hill-climbing-five-traps, tech-bridge-boris-cherny-software-singularity-what-is-left]
created: 2026-09-30
updated: 2026-12-27
---

# 프로덕션 트레이스 → eval 태스크 플라이휠

**배포된 에이전트의 실행 트레이스를 오프라인 eval 태스크로 옮기고, 그 태스크 위에서 후보 변형을 hill climb한 뒤 다시 배포하는 순환. 프로덕션의 실패뿐 아니라 성공도 태스크가 된다.** [[zubin-aysola|Zubin Aysola]]([[weights-and-biases|Weights & Biases]])가 [[tech-bridge-wandb-aria-self-improving-agent]]에서 ARIA 개발 방식으로 제시했다.

> *"that's the eval flywheel. So you know fundamentally every production miss or every production goodness as well because I think it's useful to hill climb in a positive direction uh becomes a task for our agent framework. And so we use that to sort of define the agent and make it better."* (12:02~12:14)

⚠️ ko 자막은 이 문장을 *"평가 양식 … 확장성이 유용하다고 … 우리 프레임워크의 과제 자치령 대표"* 로 무너뜨렸다 — flywheel·hill climb·agent가 모두 사라진다.

## 순환의 칸

| 칸 | 무엇 | en-orig |
|---|---|---|
| ① **같은 형식으로 기록** | 프로덕션 팀과 오프라인 팀이 [[wandb-weave|Weave]]에 *"the same things in the exact same format"* | 02:16~02:18 |
| ② **트레이스를 가져오기** | *"rip those production traces into our environments"* — 프로덕션 트레이스를 시뮬레이션 환경으로 | 02:19~02:21 |
| ③ **태스크로 만들기** | 트레이스를 **회귀 태스크**로 — 데모에서 *"turned it into a WBAF regression task"*, *"It replicates the source trace"* | 13:10~13:15, 13:27~13:29 |
| ④ **hill climb** | *"hill climb on them or resolve our errors"*, 후보 변형과 프로덕션 변형을 같은 태스크에 | 02:21~02:23, 04:06~04:11 |
| ⑤ **다시 배포** | *"deploy new versions of the agent uh, and work with my team to do that"* | 04:27~04:31 |

그리고 ① 앞에 **대량 생성**이 있다 — *"generate a ton of traces and then decide what you're going to do with said ton of traces"*(06:28~06:33), 프로덕션 트래픽과 오프라인 양쪽의 궤적에서 *"exploit the behavior patterns from both of those"*(11:44~11:52).

## 무엇이 새로운가

1. **성공도 태스크가 된다** — *"every production goodness as well"*. 실패 회귀만 막는 게 아니라 **잘한 행동을 고정·강화**하는 방향으로도 오른다. 이 위키의 eval 페이지들([[skill-evals]] · [[field-level-unit-test-evals]])은 대체로 **실패 → 테스트** 방향이었다.
2. **순환을 에이전트가 돈다** — *"the thing that we use to now build itself because it's sophisticated enough that it can actually do that offline hill climbing uh by itself"*(02:29~02:35). 데모에서 ARIA는 트레이스로 *"wrote itself a new task, ran it, and then scored it"*(13:00~13:02), 원인(샌드박스에서 `weave.log`를 제대로 호출하지 않음)을 짚고 **짧은 프롬프트를 시스템 프롬프트나 스킬에 넣은 후보 변형**을 만들었다(15:55~16:02). → [[self-harness]]
3. **전제는 형식의 동일성** — 트레이스가 오프라인으로 그대로 옮겨지려면 두 환경이 같은 에이전트, 같은 로그 형식이어야 한다. → [[research-production-agent-parity]]

## 이 위키에서의 좌표

- [[self-harness]] — 논문의 루프(트레이스에서 약점 발견 → bounded edit → 회귀 테스트로 채택)와 **칸이 거의 같다.** 차이: 입력이 **실사용자 프로덕션 트레이스**이고, 채택은 사람 팀이 한다.
- [[skill-evals]] — Lauren Tan의 *실패 → 테스트 → 스킬 수정*(09-12)을 **조직 규모의 파이프라인**으로 키운 형태. 태스크 886개는 **제품팀이 검토**한다(11:30~11:36).
- [[yaml-agent-eval-pipeline]] — 옮겨진 태스크가 돌아가는 기계.
- [[verifiable-goals]] — 태스크 = *시작 조건 + 종료 조건*(10:33~10:42).

## ⚠️ 유보

- **작성자 = 검증자.** 데모에서 태스크를 쓰고, 돌리고, 채점한 것이 모두 ARIA다(13:00~13:02). ARIA가 쓴 태스크가 제품팀 검토를 거치는지는 말하지 않는다 — [[skill-evals]]가 표시해 온 빈자리의 반복.
- **효과 수치 없음.** 플라이휠이 점수를 얼마나 올렸는지, 데모의 후보가 prod를 이겼는지(13:45~13:48) 화면에만 있다.
- **프라이버시.** 프로덕션 화면은 *"a sanitized view of internal customer traces or internal traces"*(03:27~03:31)라고만 한다. 고객 트레이스를 eval 태스크로 옮길 때의 비식별화 절차는 없다.
- **당사자 진술** — Weave를 파는 회사의 발표다.

## 라벨링된 티켓 · PR → 모델 교체 벤치마크, 그리고 실패 세트 (2026-11-08 · [[tech-bridge-salesforce-claude-code-agentic-shift]])

해설 전달(Salesforce): *"모든 티켓과 PR이 일관되게 라벨링돼 있어서 이걸로 벤치마크를 만들 수 있었죠."*(04:31~04:36) 새 모델이 나오면 다시 돌려 더 나은지, 비용은 얼마인지 본다. ⭐ 특히 **실패 세트** — *"지금까지 모델들이 계속 실패해 온 작업만 모아둔 거죠. 새 모델이 이걸 통과하기 시작하면 그게 바로 모델을 바꿀 이유가 됩니다."*(04:44~04:51) 운영 데이터를 에이전트 개선이 아니라 **모델 교체 결정**에 쓰는 쪽이다. 같은 날 Anthropic 해설의 *사고 PR 시험지*(리뷰어 채점)와 같은 재료(과거 실패)를 쓴다 → [[review-loop-termination]].

## References

- [[tech-bridge-wandb-aria-self-improving-agent]] (first-seen) · [[zubin-aysola]] · [[wandb-aria]] · [[wandb-weave]]
- 관련: [[research-production-agent-parity]] · [[yaml-agent-eval-pipeline]] · [[self-harness]] · [[skill-evals]]

## 트레이스가 eval 태스크가 아니라 그래프 변경이 될 때 (2026-10-09 · [[tech-bridge-goodbye-slop-state-machines]])

[[david-khourshid|David Khourshid]]의 루프 *model → observe → propose → compare* 도 트레이스를 연료로 쓰지만 산출물이 다르다 — 회귀 태스크가 아니라 **상태 머신 V2**. 그리고 eval이 모두 통과해도 남는 칸을 짚는다: *"all of your evals could pass uh with the first machine, but unless you're dog fooding (…) you're not going to get the optimal results"*(14:38~14:51) → eval의 세 번째 대상 *"evaling the edges"*(12:29~12:31). 화자는 이 계보를 **process mining**(*"about 20 years older"*, 16:53~17:12 — ⚠️ 미확인)에 잇는다. → [[agent-state-machine]]

## 두 번째 벤더, 같은 칸 — 사람이 배포를 결정한다 (2026-10-12 · [[tech-bridge-braintrust-eval-platform-systems-problem]])

[[braintrust|Braintrust]] 발표(설명란 기준 [[hossein-niazmandi|Hossein Niazmandi]])가 같은 루프를 *"the North Star for many teams"* 로 그린다: *"I can observe the failure modes that happen based on dimensions that I define. I want to be able to grab those failure modes and create test cases so that I can iterate offline. So, I can improve my agent quality without introducing new regressions."*(06:12~06:31), 반복의 이유는 *"just like in classical ML, drift becomes a real thing"*(06:31~06:36). W&B와 다른 점 셋:

1. **실패만 말한다** — 루프의 입력은 *failure modes* 와 *"scenarios where your users had poor interactions"*(10:24~10:31). W&B의 *"every production goodness as well"* 은 없다.
2. **루프를 도는 것은 사용자의 코딩 에이전트** — *"tell your coding agent of choice, "Find me all traces in the last 24 hours where the user had a poor experience. Run the evals for me.""*(13:59~14:10). W&B ARIA처럼 *자사 에이전트가 스스로* 가 아니라 headless 플랫폼을 외부 에이전트가 쓴다.
3. ⭐ **마지막 칸이 사람** — *"the human's responsibility is to review the outcome. If I have different iterations of these e-vals that are run by my coding agent, I can look at the outcome and make the decision of which version of it is the best for what I want to ship to production."*(16:05~16:23). 위 "⚠️ 유보"의 *작성자 = 검증자* 빈자리에 대한 한 답 — 단 측정·사례 없음.

그리고 루프 아래의 인프라를 처음 문제 삼는다 — 트레이스는 *"semi-structured JSON"*, 상호작용당 *"hundreds of megabytes"*, 실시간 쿼리와 장기 쿼리라는 *"Two different workloads"*(11:13~12:25). → [[eval-platform-maturity-stages]]

> ⚠️ **용어**: Niazmandi는 evals = *프로덕션 전*, observability = *프로덕션 중* 으로 나눈다(00:22~01:14). 이 페이지의 루프는 그 둘을 잇는 것이고, W&B는 프로덕션 트레이스를 곧장 eval 태스크로 부른다 — 이름의 경계가 다를 뿐 주장 충돌은 아니다.
> ⚠️ **화자 안의 긴장**: 같은 발표에서 *"You create the dimensions of failure and success because you know the outcomes"*(10:17~10:22)와 *"Rather than you having to think about these dimensions (…) Braintrust can surface these insights automatically"*(14:52~15:02). 후자는 자사 기능 피치.

## 트레이스의 세 갈래 — eval은 그중 하나 (2026-10-12 · [[tech-bridge-langchain-learning-agent-memory]])

[[jake-broekhuizen|Broekhuizen]]([[langchain|LangChain]]): *"most trace data actually should stay as history, as referenceable history. Some some might become data sets to do offline evaluations (…) A small (…) subset should end up becoming what changes your agent's memory."*(12:57~13:13). 이 페이지의 순환(트레이스 → eval 태스크)은 **세 갈래(history · eval 데이터셋 · 메모리 갱신) 중 하나**로 놓인다. 메모리 갱신 갈래는 [[trace-to-memory-loop]], 중요한 행동은 다시 eval로 보호한다(*"protecting important behavior with emails[=evals]"* 14:50~14:52). ⚠️ 벤더 진술, 비율·기준 미발화.

## 사람이 도는 판본 — 10~20행 샘플에서 시작 (2026-10-17 · [[tech-bridge-braintrust-agentic-vs-vector-search-eval]])

[[jess-wang|Jess Wang]]([[braintrust|Braintrust]], 같은 회사의 두 번째 화자)이 같은 순환을 입문 수준으로 그린다. AI 챗봇이 달린 문서 페이지를 출시한 뒤 프로덕션 로그에서 *"sample a subset of them, maybe like 10 to 20 rows or something and create a kind of data set"*(06:35~06:42)을 만들고, 태스크·채점을 바꿔 eval을 돌린 다음 코드를 바꿔 배포하면 *"the whole flow repeats again because, uh, those changes will show up in your production logs"*(07:15~07:21). W&B(에이전트가 스스로 도는 루프)나 Niazmandi(코딩 에이전트가 headless로 eval)와 달리 **사람이 각 단계를 돈다**. 순환의 역할 분담은 *"eval are a team sport"*(07:35~07:39)이다. AI 엔지니어·PM·SME·데이터 분석가가 나눠 맡는다 → [[eval-experiment-anatomy]]

## 같은 이름, 가중치로 도는 flywheel (2026-10-18 · [[tech-bridge-fireworks-train-to-deploy-open-models]])

[[fireworks-ai|Fireworks AI]]의 "data flywheel"은 배포 → 모니터링(토큰 수·cache hit rate·speculator) → 피드백 → 체크포인트에서 재학습이다(11:43~12:13). 이 페이지의 flywheel이 트레이스를 **eval 태스크**로 바꿔 하네스를 고친다면, 그쪽은 피드백을 **가중치**로 되돌린다 → [[open-model-customization-loop]]. 두 루프가 만날 자리는 RFT의 *"evaluator function"*(10:12~10:24)이지만 발표는 그 연결을 말하지 않는다. ⚠️ 그쪽의 모니터링 지표는 서빙 지표이고 품질 지표가 아니다.

## 모델 학습까지 닫히는 판본 (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]([[grokbot|GrokBot]]): *"let's say your agent gets something wrong. Um ideally then that gets turned into some kind of evaluation. (…) on the back end, you can go and fix the harness. You can fix the bug, you can fix the prompt, maybe it's an inference issue. Um, you can check and make sure it's actually fixed in the eval."*(36:09~36:31) 여기까지가 이 페이지의 순환이다. 그 바깥에 **모델 학습**이 있다. *"you're training new models and ideally the new models are learning from all of these bugs and these failures and they're kind of climbing on the eval"*(36:47~36:55). SFT로 하네스 사용 예시를, RL로 지시 이행·스킬 선택·클릭 위치를 가르친다(35:07~35:34). 하네스를 고치는 팀과 모델을 학습시키는 팀이 한 회사에 있을 때의 판본이다.

> ⚠️ 데이터 양·주기·효과는 발화되지 않는다. 36:55~36:59는 en-orig 공백이다. ko는 inner/outer loop를 **"악순환"**(36:41~36:44)으로 옮긴다.

열린 문제: *"What do you do when you need to evaluate an agent that runs for a month but the models ship every month?"*(40:30~40:35) → [[launch-blocking-evals]]

## 세 층 모두의 토대 — 판정 대상 셋과 만능 판정기의 부재 (2026-10-30 · [[tech-bridge-harrison-chase-agent-improvement-loop]])

[[harrison-chase]](추정, [[langchain|LangChain]])는 플라이휠을 *실행 → 피드백(사람 또는 online judge) → 트레이스 확인 → **eval 데이터 포인트 추가** → 모델 가중치 · 하네스 코드 · 컨텍스트 중 하나를 변경* 으로 그린다(05:57~06:30). 덧붙는 것:

- **eval은 새 PRD** — *"evals are where you define what good looks like"*(04:12~04:14), 응답하지 *않음* 과 음의 기준도 포함(인용된 격언).
- **판정 대상 셋**: 최종 답 · **환경의 최종 상태**(DB · 파일을 바꾸는 에이전트) · **도구 호출의 정확한 순서**(04:49~05:14).
- **한계**: *"We don't have a universal judge for correctness."*(05:53~05:57) — 믿을 만한 판정기가 있다면 이미 에이전트 루프 안에 넣었을 것이므로, 판정기의 부재가 곧 이 루프의 어려움이다.
- 에이전트가 스스로 eval 포인트를 만들고 고치는 판본은 *"very much a North Star vision"*(06:52~06:54).

## 트레이스가 아니라 사고 PR — 코드 리뷰 에이전트의 eval 셋 (2026-11-04 · [[tech-bridge-greptile-daksh-gupta-build-review-agent]])

[[daksh-gupta|Daksh Gupta]](설명란 근거, [[greptile|Greptile]])의 판본은 에이전트 트레이스 대신 **사고를 낸 과거 PR**이 태스크다: *"You will want a data set of historical PRs."*(05:20~05:23) · *"a list of pull requests that have caused outages and incidents in the past."*(05:29~05:32) · *"have any version of your review agent run through those and see with what frequency it can catch those bugs."*(05:36~05:40)

- ⭐ 왜 필요한가가 이 페이지에서 새롭다. **양성 사례가 극히 드물어서** 운영 중 관찰로는 회귀를 볼 수 없다: *"You don't know the counterfactual."*(04:39~04:40) · *"you wouldn't know for a long time because you don't produce those bugs very often."*(05:14~05:17) ⚠️ 빈도 수치(1/1000)는 PR과 줄 두 단위로 말하며 출처가 없다.
- 플라이휠의 약점도 말한다: *"the topology and ontology of bugs changes over time."*(05:50~05:51) → *"you'll need to have a real-time updating data set."*(05:51~05:53) *"unless you have millions and millions of pull requests, it's actually hard to have reasonably high coverage of bug types."*(05:56~06:00) 그리고 에이전트가 좋아질수록 *"novel mistakes"*(06:08)가 늘어 과거 셋이 덜 듣는다고 한다. ⚠️ 이 결론은 여러 회사의 코퍼스를 가진 자사 제품의 강점으로 이어진다.
- 쓰임이 프롬프트 튜닝에 그치지 않는다. 하위 작업을 작은 모델로 바꿀 때의 회귀 검사에도 같은 셋을 쓴다 → [[model-mixing-economics]]
- 빠진 것: 사고 PR 셋은 *놓치지 않는가*만 잰다. 잡음(nitpick)을 재는 음성 셋은 발화되지 않는다.

## 2026-11-23 — 모델 훈련 층의 고리: 사내 10만 명이 깨뜨린 것이 다음 과제 ([[tech-bridge-melvin-johnson-gemini-4-post-training-evidence-fabrication]])

[[melvin-johnson|Melvin Johnson]]([[google-deepmind|Google DeepMind]])의 Gemini 4 훈련 발표를 옮긴 한국어 해설. ⚠️ 해설 전달, 제작사 자기 보고.

- 고리: *"사내 10만 명에게 써보게 합니다. 그리고 실제로 쓰다 깨진 것이 다음 차례의 어려운 과제가 됩니다."*(02:57~03:00)
- 수집 방식: *"이름을 가린 두 모델에 같은 일을 시켜 더 나은 쪽을 고르게 합니다."*(10:19~10:23) *"평소 코딩하는 동안 몰래 다른 모델로 연결해 신호를 모으기도 합니다."*(10:24~10:26)
- 과제로 바꾸기: 구글 사내의 병합된 변경을 훈련 과제로 만든다 — 평균 변경 크기가 SWE-bench Verified의 20배라고 한다.

위 2026-10-18 절들(가중치로 도는 flywheel · 모델 학습까지 닫히는 판본)의 랩 규모 사례다. ⚠️ 이 구간의 발표 원음(09:41~10:18)은 무캡션이라 실패를 과제로 바꾸는 절차는 캡션에 없다.

## 2026-12-07 — 기록 옆에 결과를 적고, 하네스부터 고친다 (Yacine Mahdid · [[tech-bridge-yacine-mahdid-agent-shapes-long-horizon-harness]])

한국어 해설(내레이션 전달, 원음은 끝머리 발췌 한 곳만 캡션에 있다 — 무캡션 일곱 곳 약 2분 4초 — 영상의 19%).

- 지금 당장 할 일 셋: 첫째 에이전트의 출력을 전부 남긴다 — *"프롬프트, 도구 호출, 결과까지요."*(10:09) *"둘째, 그 옆에 결과를 적습니다."*(10:12) *"티켓이 다쳤는지, PR이 합쳐졌는지, 사용자가 다시 왔는지."*(10:15~10:17)[=닫혔는지] *"셋째, 그 기록을 보고 하네스를 고칩니다."*(10:19~10:21)
- 순서: *"모델 훈련은 [음악] 그게 더는 안 통할 때 해도 늦지 않습니다."*(10:21~10:25) 원음: *"Either the harness or the tooling or, right, whatever you're giving to the system, right, by using this."*(10:34~10:37)
- 이 페이지의 순환과 칸은 같지만(트레이스 → 결과 라벨 → 개선), 이 편이 고치는 것은 eval 셋이 아니라 **하네스** 이고 모델 학습은 마지막 수단이다. ⚠️ *새 집* 으로 잡힌 첫 낱말(더빙 *logging everything*)은 판독하지 못했다.

## 2026-12-22 — 개인 규모: 엉뚱한 대화를 모아 시험 문제로 ([[tech-bridge-theo-prompts-should-feel-delusional]])

[[theo|Theo]]의 습관으로 전해진다(한국어 해설(내레이션 + Theo의 영어 원음 발췌 아홉 곳 약 3분 21초 — 영상의 39%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 영상 `DkNUoPbqdQ4` · PR 원문 미열람), 이 대목은 내레이션): *"AI가 엉뚱한 짓을 한 대화를 모아두는 겁니다. 그리고 비슷한 실수를 기록 전체에서 더 찾게 하죠."*(03:08~03:12) *"이걸 시험 문제로 바꿔두면 고칠 때마다 같은 실수를 또 하는지 채점할 수 있습니다."*(03:15~03:19) 같은 편의 다른 조언: *"태오는 AI에게 직접 물어보라고 합니다. 내 작업을 확인하려면 뭐가 더 필요하냐고요."*(03:01~03:06) — 이 페이지의 플라이휠을 한 사람의 대화 기록 규모로 돌린 판본이다. ⚠️ 어떤 도구로 모으고 채점하는지는 캡션에 없다.

## 2026-12-22 — 지어낸 질문은 맨 뒤: 입력을 어디서 가져올지의 순서 ([[tech-bridge-anthropic-hill-climbing-five-traps]])

한국어 해설 + Anthropic 공식 영상의 영어 원음 발췌 아홉 곳(두 트랙 일치, 무캡션 없음 — 문장 끝 잘림 넷). 원본 영상 `rjI-Xieb9v8` · 블로그 글 미열람.

- 원음: *"We wrote them from our website's FAQ."*(03:20~03:23) *"In production, customers run into edge cases like changing the address on an order that's already shipped."*(03:28~03:33) *"we can take the questions from past support chats, making sure to remove any personal details."*(03:45~03:51)
- 블로그 글의 순서(내레이션): *"첫째는 실제 대화 기록, 둘째는 신고와 고객 문의입니다. 셋째가 직접 손으로 쓴 다섯에서 열 개, 마지막이 코드를 보고 만들어낸 질문입니다."*(03:58~04:08)
- 반대쪽 경고: *"지금 모델이 틀리는 문제만 골라 담으면 시험이 그 모델의 약점만 찌게 된다고 합니다."*(04:14~04:19)

운영 기록 → eval 입력이라는 이 페이지의 흐름에 **우선순위 사다리** 와 **개인 정보 제거** 를 더한다.

## 2026-12-27 — 놓친 버그를 새 모델의 시험지로 ([[tech-bridge-boris-cherny-software-singularity-what-is-left]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 Cherny의 개인 블로그 글(2026-12-21)이고 원문을 열어 숫자를 대조했다. ⚠️ 자기 보고다.

- [[boris-cherny|Boris Cherny]]의 사례: 사람과 자동 검사를 모두 통과해 2주 동안 문제를 일으킨 코드를 나중에 다시 검토시켰다. 관련 코드를 다 보여 줘도 Opus 4.6은 놓쳤고 *"열 주 뒤에 나온 오퍼스 4.7은 같은 문제를 잡아냈습니다."*(04:21~04:23)
- 조건(해설): *"그때 어떤 코드를 보여줬고 뭘 놓쳤는지 다시 꺼내 볼 수 있어야 합니다."*(04:30~04:34)
- 이 페이지의 고리에 **모델 교체** 가 들어간다. 남겨 둔 실패는 회귀 방지뿐 아니라 새 모델이 무엇을 더 잡는지 재는 데도 쓰인다. ⚠️ 버그 하나의 이야기다.
