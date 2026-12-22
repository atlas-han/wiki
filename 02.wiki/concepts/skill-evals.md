---
title: 스킬 eval (Skill Evals)
type: concept
category: technique
tags: [evals, testing, subagents, judge, blinding, hill-climbing]
aliases: [에이전트 유닛 테스트, eval playbook, 눈가림 서브에이전트]
related: [skill-self-improvement, generator-evaluator-pattern, agent-verification-skill, verification-cost-asymmetry, agent-skills, transcript-classifier, yaml-agent-eval-pipeline, production-trace-eval-flywheel, skill-linting, bare-model-baseline]
first-seen: tech-bridge-lauren-tan-trusting-agents
sources: [tech-bridge-lauren-tan-trusting-agents, tech-bridge-voice-agent-failure-modes, tech-bridge-vercel-eve-filesystem-agent, tech-bridge-skill-engineering-dark-arts, tech-bridge-wandb-aria-self-improving-agent, tech-bridge-runlayer-self-improving-skills-mcp, tech-bridge-sentry-stop-prompting-codify-linters, tech-bridge-salesforce-claude-code-agentic-shift, tech-bridge-lance-martin-old-prompts-make-claude-worse, tech-bridge-lauren-tan-agents-merge-own-prs, tech-bridge-karpathy-hackertube-two-hours-five-words, tech-bridge-lauren-tan-restate-in-own-words-skills, tech-bridge-anthropic-hill-climbing-five-traps, tech-bridge-owain-lewis-deleted-all-claude-code-skills]
created: 2026-09-13
updated: 2026-12-22
---

# 스킬 eval

**스킬을 고칠 때마다 그것이 실제로 의도한 일을 하는지 서브에이전트로 시험하는 절차.** [[lauren-tan]]이 [[tech-bridge-lauren-tan-trusting-agents]]에서 [[pstack|Pstack]]의 `eval playbook`으로 소개했다.

> **eval은 에이전트를 위한 유닛 테스트**입니다. 직접 만들 수 있고 **특별한 프레임워크가 필요 없습니다.**

## 절차

1. **메인 코디네이터 에이전트**가 그 스킬이 무엇을 해야 하는지 **루브릭**을 만든다
2. **서브에이전트를 여럿 띄우고 각각 개별 디렉터리**를 준다
3. **디렉터리 이름을 교묘하게 지어 서브에이전트가 평가받는 중임을 모르게** 한다
4. **여러 모델에 걸쳐** 돌려 행렬로 본다
5. **다른 모델의 판정 에이전트(judge agent)** 로 교차 참조해 첫 모델의 편향을 확인
6. **언덕 오르기** — `/loop` 로 *"전부 10점 만점이 될 때까지"* 반복

## 눈가림 — 이 위키에 처음 등장하는 기법

> 디렉터리 이름은 **서브에이전트가 자기가 평가받고 있다는 걸 모르도록** 교묘하게 지어집니다 — **에이전트는 실제로 알아챌 수 있고, 알아채면 행동을 바꾸기** 때문입니다.

**평가 사실 자체가 관찰 대상을 바꾼다**는 문제를 실무 절차로 다룬 첫 사례다. 이 위키의 [[training-time-risk]]·[[agentic-misbehavior]]가 다뤄 온 *모델이 평가 상황을 인지한다* 는 논의가 **개인 워크플로 층**에 내려온 형태다.

> ⚠️ **근거는 관찰 진술뿐이다.** 얼마나 자주 알아채는지, 눈가림이 얼마나 효과가 있는지 **수치가 없다.**

## 언덕 오르기가 성립하는 조건

eval이 점수를 내놓기 때문에 루프를 돌릴 수 있다. 이는 [[verification-cost-asymmetry]]의 사례다 — **스킬의 좋음을 판정하는 비용이 스킬을 고치는 비용보다 싸야** `/loop`가 성립한다.

→ [[generator-evaluator-pattern]] · [[ralph-wiggum-method]]

## 유지의 조건은 도구가 아니다

> **스킬을 유지하는 건 꽤 어렵습니다. 취향과 관찰이 많이 필요**합니다. **뒷좌석 운전자 노릇을 아주 잘해야** 해요.

→ [[agent-manager-analogy]] · [[taste-vs-judgment]] · [[skill-self-improvement]]

## 표시해 둔 것

> ⚠️ **작성자=검증자 문제가 닫히지 않는다.** 판정 에이전트는 다른 모델이지만 **루브릭을 만드는 것은 여전히 코디네이터 에이전트**다. 2026-09-09 Cursor 편에서 처음 표시한 빈자리의 **세 번째 반복**이다.
>
> ⚠️ **10점 만점이 무엇을 뜻하는지**(루브릭의 항목·가중치)가 소스에 없다.

## 해상도의 축 — 어느 단위로 재는가 (2026-09-19)

[[tech-bridge-voice-agent-failure-modes]]가 eval에 **세 번째 질문**을 붙인다.

| 질문 | 다루는 페이지 |
|---|---|
| **무엇을 재는가** (합격 기준) | [[all-or-nothing-accuracy]] |
| **어떻게 세는가** (진짜 비용) | [[true-cost-to-perfect-answer]] |
| **어느 단위로 재는가** | **[[field-level-unit-test-evals]]** ← 새로 |

> **여러분의 모든 평가(eval) 도구는 이러한 필드들을 단위 테스트처럼 취급해야 합니다.** … **단지 하나의 필드 수집에 문제가 있다는 것을 알아내기 위해 수백 건의 엔드 투 엔드 에이전트 테스트 케이스를 실행하지는 않잖아요.** (20:32~21:12)

E2E는 통과/실패만 주고 **어디가 깨졌는지 주지 않는다.** [[all-or-nothing-accuracy]]가 *80%는 쓸모없다* 고 했는데, **80%가 왜 80%인지** 를 알려면 이 해상도가 필요하다.

그리고 처방이 프롬프트도 파인튜닝도 아니다:

> 이런 사고방식이 **모든 것을 더 체계적으로 만들어준다**고 생각해요. **프롬프트를 잔뜩 넣고 매번 몇 글자씩 바꿔가면서 … LLM이 마법처럼 … 따르기 시작할 거라고 기대하는 대신에요.** (21:12~21:30)

**같은 날 ingest한 [[tech-bridge-vercel-eve-filesystem-agent|Vercel 편]]이 eval의 다른 실패를 보여준다** — 점수가 아니라 **분포**다. eval 30%를 통과하던 에이전트가 첫 배포에서 *"끔찍하다"* 는 반응을 받았고, 이유는 *예상치 못한 질문* 이었다. 두 소스를 겹치면: **eval은 어느 단위로 재는가(해상도)와 무엇을 재는가(분포) 양쪽에서 실패할 수 있다.** 서로를 모르는 두 소스다.

## Salesforce — 사내 마켓플레이스 + 있을 때/없을 때 재실행 (2026-11-08 · [[tech-bridge-salesforce-claude-code-agentic-shift]])

해설 전달: 팀이 만든 스킬은 사내 마켓플레이스에서 공유하고, 효과는 eval로 본다 — *"같은 작업을 스킬이 있을 때와 없을 때로 다시 돌려보면서요."*(04:11~04:13) 이 페이지의 기본 설계(with/without 비교)를 **대규모 조직의 유통 단계**에 붙인 사례다. ⚠️ 과제 수 · 지표 · 결과는 해설에 없다.

## Claude API 스킬을 hill climbing으로 — 66% → 87.9% (2026-11-09 · [[tech-bridge-lance-martin-old-prompts-make-claude-worse]])

해설이 전한 Anthropic 자기 적용(⚠️ 2차 전달): *"처음 점수는 66%."*(04:19) 빠진 기능 8개를 채우고, *"클로드가 옛날 API 모양으로 코드를 쓴다는 걸 찾아내고 잘못된 채점기까지 고쳐서 24라운드만에 87.9%가 됐습니다."*(04:21~04:26) — **채점기도 고쳐졌다**는 점이 이 페이지의 앞선 사례(스킬 있음/없음 비교)와 다르다. 분할 · 되돌림 규칙은 [[climbable-eval]].

## References

- [[tech-bridge-lauren-tan-trusting-agents]] · [[pstack]] · [[generator-evaluator-pattern]] · [[verification-cost-asymmetry]] · [[skill-self-improvement]] · [[agent-skills]] · [[lauren-tan]]

## 줄 단위 ablation과 하네스 재현 — 배포되는 스킬의 eval (2026-09-28 · [[tech-bridge-skill-engineering-dark-arts]])

[[paul-bakaus]]가 Q&A에서 밝힌 [[impeccable|Impeccable]]의 평가 절차(51:46~55:54). *"it started you know vibes based uh and now it's really uh truly um well tested"*(55:48~55:54).

| 층 | 내용 |
|---|---|
| **저장소 테스트** | E2E — LLM 기반 테스트 + Playwright(라이브 모드 스크립트 등, 52:57~53:11) |
| **하네스 재현** | 비공개 eval 하네스가 관심 하네스(Claude Code·Codex·Gemini)의 **조건과 도구**(브라우저 스크린샷 등)를 재현 — Claude Code SDK 사용(52:27~53:40) |
| **사용자 역 LLM** | 초기화 인터뷰가 대화형이라 *"this LLM that acts as the user against the other LLM"*(53:59~54:04) |
| **MoE 디자인 judge** | *"give it eyes"* — 결과마다 평가(54:09~54:16) |
| **행렬** | 20개 니치(예: 이탈리안 레스토랑) × GPT-5.5·Opus·Sonnet × **스킬 릴리스마다 5~10회**, 경쟁 스킬(Anthropic front-end design)과 비교(54:20~54:48) |
| ⭐ **줄 단위 ablation** | 규칙마다 **고유 ID를 가진 XML 태그** → 그 줄을 빼고 전 모델로 eval → 다시 넣고 → **결정론적 검출 엔진**으로 실제로 바뀌었는지 확인(54:50~55:28). 예: *"don't do like gray on colorful backgrounds"* 에는 ablation 테스트와 결정론적 피드백 루프가 붙어 있다(55:30~55:44). *"harder and more expensive (…) I don't recommend it for everyone"*(54:53~54:58) |

이 페이지의 기존 절차(Lauren Tan: 실패 → 테스트 → 스킬 수정)와 비교하면 **단위가 규칙 한 줄**이고 **판정이 결정론적 검출기**라는 점이 새롭다 — LLM judge의 편향을 피하려고 **측정 가능한 규칙만** ablation 대상이 되는 셈이다. ⚠️ 위키의 해석.

**judge의 편향** — 취향 평가는 잘 안 된다고 본인이 말한다(*"I don't think they work particularly well"* 56:14~56:16). 첫 뷰포트 judge에서 Gemini는 **더 채울수록 높게** 매긴다(57:18~57:33) → **모델 응답을 뒤집는 judge**(57:41~57:49). 결과는 *"marginally better than random"*, 1차 통과 후 **사람이 주석**(58:02~58:12). → [[taste-vs-judgment]]

**스킬 eval의 공통 도구가 없다** — 청중이 짚자 화자는 자기 도구를 공개할 수도 있다고만 답했다(1:00:24~1:00:37). ⚠️ eval 하네스는 **비공개**(53:17~53:20)라 위 절차는 전부 자기 진술이다.

## 조직 규모의 eval — 886개 YAML 태스크와 제품팀 검토 (2026-09-30 · [[tech-bridge-wandb-aria-self-improving-agent]])

[[weights-and-biases|Weights & Biases]]의 [[wandb-aria|ARIA]] 팀([[zubin-aysola]]). 화자는 *"I mostly prompt engineer these days"*, RL보다 *"building skills for the software agent"*(05:09~05:19)에 시간을 쓰고, 그 스킬·프롬프트를 이렇게 잰다:

- 태스크 = **시작 조건 + 종료 조건의 YAML**(10:33~10:42), 사용자 흐름을 단순 지시 또는 **페르소나 사용자 LLM**으로 시뮬레이션(10:47~11:25) — [[impeccable|Impeccable]]의 *사용자 역 LLM*(위 09-28 절)과 같은 장치
- ⭐ *"we have 886 tasks. We categorize them by levels. We expose them to our product team so that they can decide whether or not the tasks are good enough"*(11:28~11:34) — **태스크 세트 자체에 사람 검토 게이트**
- 채점은 통과/실패 + **변형 간 상대 비교**(09:58~10:13) → [[yaml-agent-eval-pipeline]]
- 새 태스크는 **프로덕션 트레이스**에서 — 실패와 성공 모두(12:05~12:11) → [[production-trace-eval-flywheel]]

⚠️ **작성자 = 검증자, 네 번째 반복.** 데모에서 ARIA는 *"wrote itself a new task, ran it, and then scored it"*(13:00~13:02). 제품팀 검토가 886개에는 걸리지만 **ARIA가 새로 쓴 태스크에도 걸리는지**는 말하지 않는다.

## 자동 증류 스킬의 eval 공백 (2026-10-13 · [[tech-bridge-runlayer-self-improving-skills-mcp]])

[[runlayer|Runlayer]]는 증류된 스킬의 효과를 **같은 태스크의 성공률**(36% → 100%)로만 보인다. 실행 횟수는 발화되지 않았고 held-out 태스크도 없다. 화자 스스로 *"the success rate is the easiest number to show"*(13:22~13:24)라고 단서를 단다. 이 페이지가 다뤄 온 *스킬을 바꾸기 전에 회귀 eval을 돌린다* 는 단계는 그 파이프라인에 발화되지 않았다 → [[run-trace-skill-distillation]]

## 결정론 쪽의 짝 — 스킬 속 예제를 lint한다 (2026-10-14 · [[tech-bridge-sentry-stop-prompting-codify-linters]])

이 페이지의 방법들은 스킬을 쓴 에이전트의 **행동**을 잰다. [[sentry|Sentry]]의 [[greg-pstrucha|Greg Pstrucha]]는 스킬 안의 **코드 예제 자체**를 type check·샌드박스 실행·OpenAPI 일치로 검사한다(08:17~08:30). 환각 예제가 에이전트 정확도를 *"significantly"* 떨어뜨린 뒤의 대응이다(08:08~08:14, 수치 없음). → [[skill-linting]]

## 2026-11-14 — 시험인 줄 모르게 짓는 폴더 이름 ([[tech-bridge-lauren-tan-agents-merge-own-prs]])

Lauren의 eval(*"에이전트를 위한 유닛 테스트"*)을 한국어 요약이 전한다: 조정자 에이전트가 채점 기준을 만들고 서브에이전트 여럿에게 같은 일을 시키며, 채점은 다른 모델이 교차 확인하고 loop 명령으로 10점 만점까지 돌린다. ⭐ 새로 강조된 대목 — 폴더 이름을 **평가받는 중이란 걸 눈치채지 못하게** 지었다. *"에이전트도 시험인 걸 알면 행동이 달라지거든요."*(05:10~05:12) eval 설계에서 *평가 인식* 을 피하는 실무 장치다(위키에 별도 개념 페이지 없음).

## 2026-11-19 — 위약 대조군: 길이만 같고 쓸모없는 글과 비교한다 ([[tech-bridge-karpathy-hackertube-two-hours-five-words]])

Karpathy 해설이 *남의 스킬 팩이 정말 효과가 있는가* 를 물으며 든 측정(9월 말, 설명란의 `skill-placebo` 저장소 — ⚠️ 해설 전달, 위키 미열람). 코딩 에이전트 스킬 아홉 개를 **길이만 같고 쓸모는 없는 글** 과 비교했다(07:03~07:10, ASR 판독 포함).

- *"결과는 아홉 개 중 두 개만 위약보다 나았습니다. 그것도 품질이 아니라 같은 일을 더 싸게 했다는 뜻이었습니다."*(07:11~07:16)
- *"여섯 개는 차이가 없었고 하나는 오히려 통과율이 떨어졌습니다."*(07:17~07:19)
- Karpathy의 이름이 붙은 스킬도 들어 있었다: *"카파씨 본인이 아니라 다른 사람이 만든 것인데 판정은 위약과 차이 없음이었습니다."*(07:26~07:30) ⚠️ 어느 저장소의 스킬인지는 말하지 않는다 — 위키의 [[multica-karpathy-skills-claude-md]]와 같은 것인지 미확인.

⭐ **이 페이지에 처음 들어오는 대조군 설계다.** 위의 기본 설계와 Salesforce 사례는 *스킬 있음 vs 없음* 이다. 그 비교에서는 *컨텍스트에 글이 더 들어갔다는 것 자체* 의 효과와 *그 글의 내용* 의 효과가 섞인다. 위약 대조는 앞의 것을 빼고 잰다 — 그리고 그렇게 재자 아홉 중 일곱이 사라졌다.

⚠️ 측정한 사람 · 과제 · 모델 · 표본 크기 · *나았다* 의 기준은 말하지 않는다. 남은 두 개의 이득이 품질이 아니라 **비용** 이었다는 것도 해설의 요약이다.

## 2026-12-22 — 채점자는 다른 회사 모델로: 같은 집안 편애 ([[tech-bridge-lauren-tan-restate-in-own-words-skills]])

Lauren Tan의 [[pstack]] 평가 플레이북을 내레이션이 옮긴 것(한국어 해설(내레이션 전달, 대담 원음 인용 0 — 발췌 자리 아홉 곳 약 3분 24초 — 영상의 37%가 무캡션. 원본 대담 `wyM8cSv85hk` · pstack 저장소 미열람)).

- 대상: *"늘 쓰는 스킬이라면 로렌은 그게 정말 효과가 있는지도 따져봅니다."*(05:44~05:47)
- 절차: *"채점 기준을 세 개에서 여섯 개쯤 구체적으로 적어 채점자에게만 줍니다."*(05:51~05:53) *"후보는 여러 모델로 동시에 돌리고"*(05:55) *"채점자는 어느 쪽 답인지 모른 채 점수를 매깁니다."*(05:58~05:59)
- 발견: *"모델은 자기와 같은 집안 모델이 쓴 답을 더 좋게 쳐줍니다."*(06:04~06:06) *"그래서 채점자는 일부러 다른 회사 모델로 고릅니다."*(06:08~06:10) *"실제 스킬에도 채점자는 절대 부모 모델과 같은 회사에서 고르지 않는다고 적혀 있습니다."*(06:12~06:16)
- 예외: 가벼운 스킬(영상 편집 취향)은 *결과만 확인하면 충분* 하다.

이 페이지의 eval 절차들에 **채점자의 계열** 이라는 변수가 처음 붙는다. ⚠️ 편향의 크기 · 확인 방법은 캡션에 없다 — 한 사람의 관찰로 전해질 뿐이다. 랩 사이 검증에서 경쟁사에게 채점을 맡기자는 [[cross-lab-peer-review]]와 이유가 닮았다(위키의 읽기).

## 2026-12-22 — claude-api 스킬 66% → 약 88%: 멈췄을 때 실패를 원인별로 나눴다 ([[tech-bridge-anthropic-hill-climbing-five-traps]])

한국어 해설 + Anthropic 공식 영상의 영어 원음 발췌 아홉 곳(두 트랙 일치, 무캡션 없음 — 문장 끝 잘림 넷). 원본 영상 `rjI-Xieb9v8` · 블로그 글 미열람.

- *"클로드 API 스킬이 API 코드를 제대로 쓰는지 재는 시험에서 처음 점수는 66%였습니다."*(08:25~08:29) *"빠진 기능 여덟 개를 채우자 74%."*(08:32) *"자바와 시샵 표의 오류를 고치자 77%가 됐습니다."*(08:35~08:37)[=Java와 C#]
- **정체에서 한 일**: *"이때 클로드는 고치지 않고 남은 실패를 원인별로 나눠봤습니다."*(08:40~08:45) *"문제는 클로드가 예전에 배운 옛날 API 모양을 기억대로 쓰고 있었던 거예요."*(08:46~08:50) *"그래서 옛날 모양과 지금 모양을 짝지은 표를 스킬 맨 위에 넣었고 점수는 80%가 됐습니다."*(08:53~08:57)
- 채점기를 고쳤다: *"실제로 문서와 어긋난 채점 기준을 고치고 나서 약 88%에 닿았습니다."*(09:01~09:05)

스킬 본문에 내용이 다 있어도 모델이 **학습 때 본 옛 모양을 기억대로 쓰면** 실패한다는 관찰과, 그 처방이 *옛 모양 ↔ 새 모양 대응표를 맨 위에* 라는 점이 이 페이지의 다른 사례에 더해진다. ⚠️ 같은 사례를 앞선 해설은 *87.9%* 로 적었다.

## 2026-12-22 — 스킬 있이 · 없이, 그리고 블라인드로 고른다 (Owain Lewis · [[tech-bridge-owain-lewis-deleted-all-claude-code-skills]])

한국어 해설(내레이션 + 원음 발췌 네 곳 약 55초가 두 트랙에 영어로 잡힘, 무캡션 구간 없음).

- 원음: *"So basically run a task once, do it without the skill, and then compare it with running it with the skill and see if there's actually a benefit or see which output you prefer."*(07:08~07:16) — 내레이션은 *"루이스가 우버의 스킬 평가 방식에서 가져온 아이디어가 있습니다."*(07:04~07:06)[=Uber]
- 문장 단위 절제: *"스킬 하나를 통째로 뺐다 넣어볼 수도 있고, 그 안에 있는 문장을 조금씩 빼볼 수도 있습니다."*(07:21~07:25) 코드 리뷰 스킬이 *"잃은 두 줄이 쉰 네 줄로 줄었습니다."*(07:37~07:39)[=여든두 줄 → 쉰네 줄, 더빙] *"정말 궁금한 건 줄이고 나서도 예전처럼 문제를 잘 잡아내느냐겠죠."*(07:42~07:46) ⚠️ 그 결과는 캡션에 없다.
- 블라인드: *"어느 쪽에 스킬을 썼는지는 가려놨어요."*(07:54~07:55) *"루이스는 아래쪽을 고릅니다."*(08:07) *"표시를 열어보니 정말 아래쪽의 스킬을 썼습니다."*(08:14~08:16)
- 판정 둘을 섞는다: *"내 취향이 살아있는지는 두 결과를 놓고 직접 골라요. 반면에 글자가 엉뚱한 위치에 놓였는지는 따로 짜 둔 코드로 검사합니다."*(08:21~08:30)

취향은 사람의 **블라인드 쌍 비교**, 규칙 위반은 **코드 검사** 로 나눈다. 비교의 출발점을 스킬 0개로 두는 것은 [[bare-model-baseline]](신규).
