---
title: 검증 스킬 (Agent Verification Skill)
type: concept
category: technique
tags: [verification, skills, tracing, cdp, correctness, agents]
aliases: [verification skill, 에이전트가 스스로 확인하게 하기]
related: [verification-bottleneck, feature-map, behavior-validated-trust, agent-trust-curve, generator-evaluator-pattern, verifiable-goals, skill-evals, ai-formal-verification, product-polish-patterns, three-level-agent-review, run-trace-skill-distillation, agent-drivable-app]
first-seen: tech-bridge-lauren-tan-trusting-agents
sources: [tech-bridge-lauren-tan-trusting-agents, tech-bridge-lauren-tan-2000-prs, tech-bridge-lauren-tan-agent-dev-workflow, tech-bridge-railway-polished-internal-tools, tech-bridge-three-level-agent-review, tech-bridge-anthropic-30k-merges-verification, tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5, tech-bridge-ai-labs-claude-code-verification-review-loop, tech-bridge-lauren-tan-agents-merge-own-prs, tech-bridge-grok-bot-team-lightcone-ai-coworkers, tech-bridge-walden-yan-cognition-no-laptop-development, tech-bridge-lydia-hallie-best-practices-blog-login-example, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now, tech-bridge-addy-osmani-hand-claude-code-bigger-work]
created: 2026-09-13
updated: 2026-12-28
---

# 검증 스킬

**에이전트가 자기가 쓴 코드를 실제로 돌려서 확인하게 만드는 스킬.** [[lauren-tan]]이 [[tech-bridge-lauren-tan-trusting-agents]]에서 *"에이전트와 일할 때 도구함에 있어야 할 가장 중요한 스킬"* 로 꼽았다.

## 정의

> 검증이란 **에이전트가 실제로 코드를 돌리고, CPU 트레이스나 힙 스냅샷을 뜨고, iOS 시뮬레이터를 열고** — 여러분의 앱이 사용자에게 노출되는 방식이 무엇이든 **그것을 똑같이 하고 실제로 돌려 검증**하는 능력입니다. **그게 루프를 닫는 것**이니까요.

구현은 어렵지 않다고 말한다 — *"코드 자체는 대단히 흥미롭지 않고 여러분의 에이전트가 쉽게 하나 만들어 줄 수 있습니다."* 가르치는 것은 **Chrome DevTools Protocol** 이나 **Apple의 시뮬레이터 실행·트레이스·프로그램적 제어 유틸리티** 사용법이다.

## 경계 — correctness는 주지만 quality는 아니다

> 이게 **에이전트가 좋은 코드를 쓴다는 보장은 아닙니다.** 하지만 **적어도 올바른(correct) 코드**를 쓰게 해 줍니다. **에이전트를 신뢰할 수 있게 되는 데 아주 큰 진전**이죠.

**이 구분이 이 개념의 핵심 기여**다. [[behavior-validated-trust]]가 *증거가 작성자를 대체한다* 고 했을 때 그 증거가 보증하는 범위를 정확히 긋는다 — **동작의 올바름까지이고 설계의 좋음은 아니다.** 좋음은 여전히 [[taste-vs-judgment|판단]]의 영역이다.

## 없을 때의 상태 — 사람이 검증자다

> 검증 스킬 없이 개발하면 — **검증자는 여러분 자신이고, 여러분이 병목**입니다. 에이전트에게 시키면 코드를 쓰고, 여러분이 로컬 dev 빌드를 열어 *"안 되는데요"* 하고, **스크린샷이나 콘솔 에러를 복붙**하고… **병렬화할 방법이 전혀 없죠.**

화자의 첫 경험은 성능 작업이었다 — Chrome DevTools로 직접 플레임 그래프를 읽으려 했는데 **에이전트도 자기도 무엇을 보는지 몰랐고**, 에이전트는 *"자신 있게 '이거다'라고 단정"* 한 뒤 틀렸다. → [[verification-bottleneck]] · [[agent-trust-curve]]

## 두 번째 재료 — 기능 지도

스킬만으로는 부족했다. 에이전트가 앱을 띄울 수는 있어도 **그 앱이 무엇인지 몰랐다.** → [[feature-map]]

## 규모의 효과

검증 스킬은 개인 도구가 아니라 **조직 자산**으로 제시된다 — 클라우드 에이전트가 같은 스킬로 버그를 재현하기 때문이다([[grokbot|Benny]]).

> **한 명의 엔지니어를 낫게 하는 게 아니라 팀 전체, 회사 전체를 레벨업**시키기 때문입니다.

→ [[cloud-agent-delegation]]

## 표시해 둔 것

> ⚠️ **당사자 진술**이고 효과 수치는 자기 보고다. 그리고 **검증 스킬 자체를 무엇이 검증하는가**는 [[skill-evals]]로 넘어가는데, 거기서도 **작성자=검증자 문제**가 닫히지 않는다.

## References

- [[tech-bridge-lauren-tan-trusting-agents]] · [[feature-map]] · [[skill-evals]] · [[verification-bottleneck]] · [[behavior-validated-trust]] · [[agent-trust-curve]] · [[pstack]] · [[lauren-tan]]

## 검증의 스펙트럼, 그리고 스킬 = CLI + feature map (2026-09-26 · [[tech-bridge-lauren-tan-2000-prs]])

같은 화자의 녹화 발표가 두 가지를 더한다.

**① 스펙트럼의 반대쪽 끝 — 형식 검증.**

> 스케일의 **낮은 쪽 끝**에는 검증 스킬 (…) **반대쪽 끝은 훨씬 어렵고 여전히 열린 문제**인데, **형식 검증** — **Lean, TLA+** 같은 언어로 **비즈니스 로직 불변식이 항상 참인지** 확인하는 것. (…) **형식 기법을 돌릴 능력이 없더라도 — 그런 사람은 아주 적습니다 — 검증 스킬만으로도 아주 멀리 갈 수 있습니다.** (07:12~08:37)

검증 스킬은 **스펙트럼의 싼 쪽 끝**이라는 자기 위치 규정이다. → [[ai-formal-verification]]

**② 두 구성 요소** — *"반복 끝에 도달한 형태이고 처음부터 이렇지는 않았다"*(09:03~09:08):

- **스킬 디렉터리 안의 CLI** — *"에이전트가 **세션마다 달라질 수 있는 스크립트를 매번 만들게 하는 대신**, 스킬 디렉터리 안에 CLI를 만들어 두면 매번 그걸 쓴다"*(09:41~09:56). 목적은 **재현 가능성**과 **경험적 증거**이고, *"거기에 투자해서 좋게 만들어야"* 한다.
- **[[feature-map]]** — *"구체화된 기억"*.

**③ 경계가 다시 그어졌다** — *"검증은 정확성에 관한 것 (…) 성능이나 코드 품질에 대해서는 많은 걸 말해 주지 않는다"*(12:36~13:11). 빈칸은 **경험 많은 엔지니어가 만드는 품질 스킬**([[pstack]])이 채우고, **검증과 결합해야** *"정확할 뿐 아니라 품질도 높다"* 를 확인할 수 있다(14:18~14:30).

**기원** — control glass는 Cursor agents window의 **성능 회귀 감시**를 손으로 하던 데서 나왔다(*"PR이 랜딩되는 속도로는 넘을 수 없는 PR의 벽"*, 03:08~03:16).

## "가장 중요한 스킬", 손과 눈 (2026-10-09 · [[tech-bridge-lauren-tan-agent-dev-workflow]])

대담 발췌에서 [[lauren-tan]]이 검증의 **순위**를 처음 매긴다:

> *"the single most important skill that should be in your tool kit is verification"* (01:14~01:21)
> *"you can sort of give your agent, uh, hands and eyes, in a way that's the analogy I like, where the agent is able to run the code, right? And actually, uh, interact with it like a normal human user would, and also do things like, you know, debug it, you know, take traces and snapshots"* (01:29~01:49)
> *"that was actually the first skill I built when I joined Cursor"* (01:49~01:54)

- **"hands and eyes"** — 위 정의의 *"앱을 실제로 띄우고 확인"* 에 붙는 본인의 비유.
- **CLI의 이유가 하나 더** — 09-25의 *재현 가능성* 에 더해, *"extract out the deterministic parts and turn that into code and just leave only the parts that actually require judgment"*(03:48~03:56). → [[build-a-lever]]
- **바깥 루프의 재료** — 검증 스킬은 Slack 제보를 받아 **main에서 재현**하고 사용자 설정·데이터·의존성 문제를 걸러 내는 데 재사용된다(07:20~07:56). → [[grokbot]]
- 해설의 정의(ko 02:05~02:17): *"검증은 테스트가 통과했다는 보고서를 받는 일에서 끝나지 않습니다. 실제 앱을 열고 사용자가 누르는 버튼을 눌러보고 화면과 실행 기록을 확인하는 과정까지 포함합니다."* (내레이터의 말)

## 두 번째 실무자의 같은 순위 — "the most important step" (2026-10-19 · [[tech-bridge-railway-polished-internal-tools]])

[[mahmoud-abdelwahab|Mahmoud Abdelwahab]](⚠️ 이름 추정, [[railway|Railway]])이 사내 도구 원칙의 마지막이자 가장 중요한 단계로 검증을 꼽는다. [[lauren-tan|Lauren Tan]]의 *"the single most important skill (…) is verification"*과 같은 순위다.

> *"the final step and I think this is the most important step is verification. So, the agents typically, whenever you ask it to build something, it's going to be like, 'Okay, I implemented the feature, build pass, test pass, all good, right?' But what I found is when you actually try out what happens, you sometimes end up with just like a very broken experience."* (11:47~12:08)
> *"once you have like a verification loop in place, it's like a night and day difference (…) 'Okay, I built this thing. I tried it. It failed. I'm going to fix it.'"* (12:08~12:21)

- **돌파 원인 = computer use**: *"I felt this breakthrough with computer use once it got really, really good."*(12:25~12:30) ⚠️ ko는 *"컴퓨터를 한 번 사용하면서"*로 능력 이름을 잃는다.
- **형식은 스킬이 아니라 한 문장 지시**: *"you should verify that the feature works end to end and use it by actually running infrastructure"*(12:36~12:42), *"You just have to tell them."*(12:46~12:49). Tan은 검증을 스킬(CLI + feature map)로 만들었다. 이 화자는 매 기능 끝에 지시를 붙인다. 검증의 스펙트럼에서 가장 가벼운 쪽이다.
- 다듬어짐(polish)은 검증이 아니라 사전 요청 목록([[product-polish-patterns]])으로 다룬다. 검증은 *"broken experience"*를 잡는 층이다.

## 코드 밖의 산출물로 — 완료 · 사실 · 추론 (2026-10-20 · [[tech-bridge-three-level-agent-review]])

[[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)도 검증을 **스킬**로 만든다(*"I built each level as an agent skill"* 01:12, *"I've packaged the three review levels as agent skills, and I've released them as open source"* 11:35~11:39). Tan·Railway의 검증이 *앱을 실제로 띄워 써 보는 것*이었다면, 이 화자의 대상은 **코드가 아닌 산출물**(스캔 명세서에서 뽑은 거래 기록, 법적 요구서)까지 포함하고, 검증 대상을 **완료 여부 · 사실 · 추론** 셋으로 나눈다. → [[three-level-agent-review]]. ⚠️ 공개 저장소(설명란 `captivus/agent-review`)의 구성은 확인하지 않았다.

## Anthropic 쪽 진술 — "similar to a real user", hooks, taste 파일 (2026-10-31 · [[tech-bridge-anthropic-30k-merges-verification]])

[[addy-osmani|Addy Osmani]]([[anthropic|Anthropic]] 쪽): *"you need to give your agents a way to verify that the work is correct"*(03:10~03:14). Claude Code 쪽 워크플로는 Claude의 1차 리뷰에서 *"What's very important in there is making sure that it has a way to actually try the experience out similar to a real user"*(04:20~04:24) — e2e 작업, 브라우저 확인, 도구 실행, 린팅(04:26~04:36). 결함이 나오면 *"hooks that will then go and run on any edits, they will study the diffs"*(04:44~04:46)로 PR을 고치는 루프. 기준은 공유 파일로 성문화한다: *"codify what you consider best practice and taste in your team's shared like Claude.md, Agents.md"*(05:03~05:12, ASR → CLAUDE.md · AGENTS.md). 검증의 종류로는 *"end-to-end tasks, property tests, any visual verification tests"*(06:15~06:20)를 들고, 주니어에게도 *"the different flavors of tests"*(10:15)를 권한다. Lauren Tan · Railway에 이은 세 번째 실무자의 같은 순위다. ⚠️ 회사 내부자의 자기 관행 진술, 효과 수치 없음.

## 2026-11-01 — 검증 없는 max effort: 오래 돌고도 작동 확인을 안 했다 ([[tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5]])

이 페이지의 반대쪽 사례다. [[nick-saraev|Nick Saraev]](추정)의 비교에서 [[claude-opus-5-5|Opus 5.5]]([[claude-code|Claude Code]], max effort)는 [[kimi|Kimi]]보다 평균 17분 넘게 더 걸렸는데도 키보드 데모가 로딩되지 않았다:

> *"So, by taking far longer, it hasn't even verified that it works."*(02:13~02:15)

마인크래프트 데모에선 캐릭터가 움직이지 않았고 — *"Opus 5.5 might have screwed the pooch up a little bit without that testing."*(07:05~07:09) — 화자는 *"it just didn't I don't know, proof its work or something like that at the end"*(07:21~07:24)라고 추측한다.

**사용자가 본 것은 결과물의 실패뿐이다.** 이 페이지가 말하는 *에이전트가 실제 사용자처럼 확인하게 하기*(브라우저 시험 · CDP 등)가 하네스에 걸려 있었는지는 나오지 않는다. 다만 *"max effort"* 가 **작동 확인을 보장하지 않는다**는 사용자 쪽 관찰로 남긴다. ⚠️ 1인 · 1회 비교, 원인은 화자 추측.

## 2026-11-02 — eval.md · 목업 · 완료 차단 훅: 검증 기준을 구현 전에 ([[tech-bridge-ai-labs-claude-code-verification-review-loop]])

- **[Anthropic]**(발표자 전달) *"they ask Claude to run something that proves it works and to show them the result instead of just saying it's done. That can be the app's tests or a screenshot compared with the design."*(02:23~02:32) · [[boris-cherny|Boris Cherny]] 간접 인용 *"give it away[=a way] to prove it did the work right"*(02:38~02:41).
- **[AI Labs]** 이를 write-eval 스킬로: 기능마다 `eval.md`(검증 방법) + 디자인이 있으면 **목업 페이지**를 먼저 만들어 비교 기준으로 삼고, eval은 **사람이 승인하기 전엔 빌드 금지**, 그리고 *"a hook that makes sure agent doesn't mark the task as done until the evals have passed"*(03:50~03:56). 위 Lauren Tan · Railway 판본이 *구현 후 스스로 돌려 보기* 였다면, 여기는 **구현 전에 검증 기준을 쓰고 사람이 먼저 검토**한다 — 리뷰 부담을 diff에서 eval로 옮긴다.
- ⚠️ 2차 전달 + 한 번의 시연.

## 2026-11-14 — *사람이 고리 안에 있는 한* ([[tech-bridge-lauren-tan-agents-merge-own-prs]])

한국어 요약이 검증의 이유를 한 문장으로 줄인다: *"이 고리 안에 사람이 끼어 있는 한 에이전트를 여러 개 돌릴 방법이 없습니다."*(02:47~02:52) 사람이 빌드를 열고 스크린샷 · 콘솔 오류를 복사해 붙이는 고리를 control-glass(CDP로 개발 빌드 조작 · 스크린샷 · 영상 · CPU 프로파일 · 힙 스냅샷)가 닫는다. 사연은 입사 둘째 날 에이전트 창 성능 작업 — 메모리 4GB 한도로 앱이 먼저 죽고, 에이전트는 자신 있게 틀린 원인을 짚었다.

## 2026-11-19 — *가장 작은 고리부터*: 코드를 돌려 보는 건 누구인가 ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])

Lightcone 인터뷰 해설(⚠️ 해설 전달 — Tan이 화면에 그린 고리의 설명 07:11~07:47은 무캡션). 어디서 투자를 시작하느냐는 물음에 대한 답이 이 스킬의 자리다: *"에이전트는 이미 코드를 씁니다. 그런데 그 코드를 돌려 보는 건 누구일까요? 준비가 안 된 팀에서는 사람입니다."*(07:03~07:08) 그 고리가 믿을 만해진 뒤에야 *"바깥에 고리를 하나 더 얹습니다."*(07:51~07:53) — 지표 알림에 봇이 깨어나 자기 기계에서 재현하고 **같은 도구로** 고치고 돌려 보고 확인한다. 해설의 맺음도 같은 말이다: *"코드를 읽는 대신 에이전트가 제 일을 스스로 확인하게 만듭니다."*(10:47~10:49)

## 2026-11-22 — 코드베이스 쪽의 전제: 에이전트가 혼자 띄우고 혼자 시험한다 ([[tech-bridge-walden-yan-cognition-no-laptop-development]])

[[cognition|Cognition]]의 [[walden-yan|Walden Yan]] 발표(한국어 해설 전달). 검증 스킬이 성립하려면 에이전트가 시스템 전체를 직접 돌릴 수 있어야 한다는 쪽의 구체 구성이다.

- 예전: *"예전에는 클라우드의 스테이징 서버와 데이터베이스에 붙어서 테스트했고, 마지막엔 엔지니어가 직접 화면을 눌러봤습니다."*(03:41~03:46)
- 지금: *"지금은 모든 서비스를 도커 컴포즈로 띄우고 외부 서비스는 흉내낸 가짜로 바꾸고 가상 머신 하나 안에서 돌립니다."*(03:48~03:53)[=Docker Compose] *"가상 머신은 매 시간 새로 만듭니다. 최신 코드를 받아 처음부터 빌드하고 빌드가 깨지면 데빈이 먼저 고칩니다."*(03:54~03:58)
- ⭐ 스킬의 주인: *"테스트하는 방법도 데빈이 스크립트 파일로 직접 적어둡니다. 코드가 바뀌면 그 스킬도 데빈이 고칩니다."*(04:00~04:03)
- 스킬의 개선: 지난 세션 1,300여 개를 분석해 *"테스트할 때마다 되풀이되던 로그인을 스킬로 저장해 테스트 시간을 31% 줄였습니다."*(04:51~04:55) → [[run-trace-skill-distillation]]
- 여러 사용자가 얽힌 기능도: 한 가상 머신에서 계정 여럿으로 같은 Zoom 통화에 들어가 음성을 주고받게 했다(내레이션 전달).

[[lauren-tan|Lauren Tan]] 쪽 판본과 견주면 스킬을 사람이 쓰느냐 에이전트가 쓰느냐가 다르다 — 여기서는 작성도 유지도 [[devin|Devin]]이다. ⚠️ 해설의 대조: *"도커 컴포저 이전이나 매시간 재빌드는 발표에서만 나온 이야기입니다. 테스트 스킬은 코그니션이 5월에 블로그에도 적어 두었습니다."*(04:06~04:11) 위키는 그 블로그 글(*Verifying Agentic Development at Scale*)을 열지 않았다. 가짜로 바꾼 외부 서비스가 실제와 어긋날 때의 처리는 캡션에 없다.

## 2026-12-22 — 로그인 예제의 verify 스킬: 부품 테스트가 다 통과해도 앱을 켜 본다 (Lydia Hallie 글 해설, [[tech-bridge-lydia-hallie-best-practices-blog-login-example]])

한국어 해설(내레이션 전달, 원문 미열람).

- *"작은 부품마다 따로 시험해서 전부 통과해도 한데 모아놓으면 동작이 어긋날 수 있습니다. 그래서 앱도 직접 켜보게 합니다. 사용자가 어디를 누르고 뭘 확인하는지 순서대로 적어두는 거예요."*(01:17~01:30)
- *"베리파이(verify)라는 이름으로 스킬에 담아둡니다."*(01:31~01:33) *"클로드 코드가 변경 사항을 기록하기 전에 이 절차를 따라보라고 일러줍니다. 매번 내가 옆에서 일러주던 일을 하나 더는 셈이죠."*(01:35~01:41)
- 앞단의 테스트: *"그 상태에서 내 계정 페이지를 다시 열어도 내 이름이 떠야 합니다."*(01:14~01:17) — 새로 로그인하는 사람이 아니라 **이미 로그인해 있던 사람** 의 시나리오를 적는 것이 요점이다.

## 2026-12-22 — verify 스킬은 *앱을 켜서 확인하는 순서* 다 ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

[[addy-osmani|Addy Osmani]]의 X 글 해설. 한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- *"앱을 켜서 확인하는 순서는 베리파이라는 스킬로 적어둡니다. 그러면 클로드가 코드를 커밋하기 전에 알아서 꺼냅니다."*(02:45~02:51)[=verify]
- 그 전제는 앱이 켜져야 한다는 것 — *"만든 앱을 켜볼 수 없는 AI가 딱 그렇습니다."*(01:56~01:58) → [[agent-drivable-app]](신규)
- 증거: 녹화를 보내게 한다 — *"결제 화면을 2초 안으로 줄이고 고치기 전과 후를 녹화해 보내라고요."*(01:29~01:33)

스킬보다 먼저 **앱 쪽의 손잡이**(시드 · 한 칸씩 넘기는 시계 · 자동 조정)가 있어야 스킬이 돌 수 있다는 순서를 준다. ⚠️ 설명란의 *How the Claude Code team thinks about verification* 은 위키 미열람.

## 2026-12-28 — 1년이 지나도 남은 한 가지 ([[tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[boris-cherny|Boris Cherny]]의 X 글이고 위키는 열지 않았다.

- *"1년 전에도 지금도 똑같이 중요한 건 어쩌면 이것 하나일지 모른다고 했어요."*(03:07~03:11) 앱이면 시뮬레이터, 웹이면 브라우저를 준다.
- 공개한 verify 스킬은 짧다. 빌드한 다음 일부러 망가뜨려 보라고 하고 이렇게 끝난다: *"무엇을 실행했고 무엇이 나왔는지 말할 것. 안 되면 에러를 보여 줄 것."*(03:46~03:48)
- 폴더마다 하나씩 여러 개를 두면 Claude가 상황에 맞는 것을 고른다.

## 2026-12-28 — 한 번 켜 본 것을 적게 한다 ([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 X 글이고 위키는 열지 않았다. 데모 프로젝트의 결과다.

- 테스트는 통과했는데 앱이 켜지지 않는 일이 있다. 데이터베이스를 먼저 띄우거나 접속 열쇠를 챙겨야 하는 것을 새 대화마다 다시 알아내기 때문이다.
- 만드는 순서가 분명하다. 실행에 한 번 성공한 다음 *"방금 한 일을 다음에도 그대로 따라 할 수 있게 적어달라고 합니다."*(02:16~02:18) 작은 서버에서는 30초쯤 걸렸다.
- 적다가 버그도 찾았다. 잘못된 접속 번호를 주면 서버 전체가 멈췄다.
- 읽어 보고 팀과 공유한다. 클라우드의 Claude도 같은 설명서를 따른다.
