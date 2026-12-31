---
title: Agent Visual QA
type: concept
category: technique
tags: [qa, verification, multimodal, completeness, design]
related: [generator-evaluator-pattern, agent-verification-skill, verification-bottleneck, skill-evals, multimodal-elicitation, design-handoff-friction, watermelon-slicing-review, agent-prepared-evaluation, viewpoint-bug-report, plausibility-critic-trap]
first-seen: tech-bridge-one-designer-plus-ai
sources: [tech-bridge-one-designer-plus-ai, tech-bridge-factory-software-factory, tech-bridge-agentcraft-strategy-game, tech-bridge-railway-polished-internal-tools, tech-bridge-greptile-daksh-gupta-build-review-agent, tech-bridge-lauren-tan-dont-build-factory-yet, tech-bridge-yk-sugi-google-ai-code-review-watermelon, tech-bridge-lucas-meijer-agent-prepares-your-evaluation, tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game, tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town, tech-bridge-better-stack-three-claudes-f1-overtake-blender]
created: 2026-09-15
updated: 2026-12-31
---

# Agent Visual QA

**에이전트에게 최종 산출물을 *보게* 해서 빠진 것을 찾는 검증.** 코드가 아니라 **그림**이 대상이고, 묻는 질문이 *"맞는가"* 가 아니라 ***"빠진 게 있는가"*** 다.

[[tech-bridge-one-designer-plus-ai]]의 두 사례:

| 과제 | 방식 | 화자의 평가 |
|---|---|---|
| **사진 ↔ 발표자 매칭** | *"이 사람 누구야?"* — *"일종의 틴더 같은 판정"*(동일 인물인지) | *"꽤 정확한 것 같다"* |
| **스폰서 로고 누락 검수** | 140곳 배너에서 *"빠진 로고가 있는지 비교해 줄 수 있어?"* · 티셔츠에도 동일 | ***"제가 해 본 테스트 기준 정확도 100%"*** |

> **사람은 실수를 하거든요 — "어, 작은 게 하나 빠졌네" 하는 식으로요. 사람 + AI를 합치면 여러분만의 QA 팀이 생기는 겁니다.** (13:45~14:03)

## 왜 이 과제 형태가 잘 맞는가

**열거 검사는 사람이 가장 약한 종류의 일이다** — 140개를 한 눈에 훑으며 하나가 빠졌는지 판정하는 것은 주의력의 문제이지 판단력의 문제가 아니다. 반대로 **판정 기준이 명확**해서(원본 목록 vs 그래픽) **모델의 취향이 개입할 여지가 없다.** 이 위키가 [[taste-vs-judgment]]에서 다뤄 온 *취향이 필요한 판정* 과는 정반대 끝이다.

## 위키의 검증 논의에서의 자리

[[generator-evaluator-pattern]]·[[agent-verification-skill]]·[[skill-evals]]는 지금까지 거의 **코드**의 검증이었다. 이 페이지는 **최종 산출물의 시각적 완전성**을 더한다 — [[verification-bottleneck]]이 말하는 *병목이 검증으로 옮겨갔다* 가 **디자인 조직에서도 성립**한다는 첫 사례다.

> ⚠️ **"100%"는 자기 보고다.** 표본 수·시행 횟수·오탐 여부가 소스에 없다. 그리고 **배너를 만든 사람이 검수도 시킨다** — 2026-09-09 이래 이 위키가 네 번째로 마주치는 **작성자 = 검증자** 구도다. 로고 매칭의 근거 자료(스폰서 원본 목록)가 어디서 오는지도 소스에 없다.

## References

- [[tech-bridge-one-designer-plus-ai]] · [[vincent-wendy]] · [[devin]]

## 2026-10-02 — 실행형 검증자: 가상 컴퓨터에서 직접 클릭

[[factory-ai|Factory]] Missions의 **user testing validator**([[tech-bridge-factory-software-factory]]) — *"really in the arena trying the things. So it doesn't care how it was made (…) It works in its virtual computer and it clicks on the stuff and really checks if everything works"*(13:33~13:45). 이 페이지의 *보고 빠진 것을 찾는* 검증을 **조작하며 동작을 확인**하는 쪽으로 넓힌다. 근거 사례: 다른 제품의 마이그레이션 결과가 *"wasn't interactive. It was just a dummy result"*(14:01~14:03). 화자는 이를 컴퓨터 사용·에이전트용 영속 VM의 진보 덕으로 돌린다(14:13~14:25). ⚠️ 챕터는 *"브라우저 검증자"* 라 했지만 발화에 browser·web app은 없다. ⚠️ ko는 이 대목에서 *"지금은 정말 별로"*(14:23)로 의미를 뒤집는다.

## 2026-10-09 — 리뷰어에게 넘기는 시각 증거 ([[tech-bridge-agentcraft-strategy-game]])

[[agentcraft|AgentCraft]]의 **review kit**: 파일별 변경을 보거나 *"just get visual evidence. So you can actually see videos of what changed or photos of what changed, so you can really quickly understand what you want"*(07:22~07:30), 또는 여러 인스턴스를 병렬로 돌려 *"just pick the best implementation"*(07:30~07:36). 이 페이지의 앞 사례들이 **에이전트가 시각적으로 검증**하는 쪽이었다면, 이것은 **사람 리뷰어의 주의를 아끼려고** 시각 증거를 만드는 쪽이다. → [[agent-attention-management]]

⚠️ 화면에 드러나지 않는 변경(로직·회귀 — [[mergeability-gap]]의 *"quietly broke other code"*)을 영상·사진이 놓치는 문제는 다뤄지지 않는다. 당사자 데모.

## 2026-10-19 — computer use가 검증 루프를 열었다 ([[tech-bridge-railway-polished-internal-tools]])

[[mahmoud-abdelwahab|Mahmoud Abdelwahab]](⚠️ 이름 추정): *"I felt this breakthrough with computer use once it got really, really good."*(12:25~12:30) 이후 매 기능 끝에 *"verify that the feature works end to end and use it by actually running infrastructure"*(12:36~12:42)를 붙인다. 10-02 절의 Factory user testing validator(가상 컴퓨터에서 클릭)와 같은 **조작하며 확인하는** 검증을, 전용 검증자가 아니라 같은 에이전트에게 한 문장으로 시킨다. ⚠️ 어떤 에이전트·computer use 도구인지는 발화되지 않는다.

## 2026-11-04 — PR 리뷰 안으로: 샌드박스 + computer use + flow map ([[tech-bridge-greptile-daksh-gupta-build-review-agent]])

[[daksh-gupta|Daksh Gupta]](설명란 근거, [[greptile|Greptile]])는 자동 코드 리뷰의 한 단계로 시각 검증을 넣는다. 근거는 diff만으로 볼 수 없는 결함이다: *"you might be able to read through a bunch of change files for React code and conclude that there's nothing wrong with the code, but in fact when you render it, it might be for instance hidden on an iPhone."*(11:57~12:07)

- 구성: *"you'll need a dev box. You'll need PR branch and dependencies where you're running the app and you'll need some type of flow map"*(13:01~13:05) 그 위에 vision 모델: *"this button technically appears, but it actually is hidden on iPhones"*(13:13~13:15) → [[agent-sandboxing]]
- 조건 둘: *"you have to document all the flows through your application."*(12:42~12:43) · *"a sufficiently simple build script"*(12:44~12:46). 10-19 절의 *한 문장으로 시킨다* 와 달리 여기서는 **환경 준비가 본체**다 — Greptile은 *"forward deployed engineers"*(12:51~12:52)를 둔다.
- 비용 쪽: 사용자 흐름 시험에는 *"a very lightweight computer use model"*(14:03~14:05)을 쓴다고 한다 → [[model-mixing-economics]]
- ⚠️ *"For the first time I think endtoend QA is nearly solved."*(12:37~12:40)는 자사 제품을 설명하는 자리의 평가이고, 탐지율 수치가 없다.

## 2026-12-22 — 릴리스 전 VM 퍼징과 *given enough tokens, all bugs are shallow* ([[tech-bridge-lauren-tan-dont-build-factory-yet]])

[[lauren-tan|Lauren Tan]]([[grokbot|Grok Bot]]) × [[matt-palmer|Matt Palmer]] 대담 해설. 한국어 해설 — 대담 영어 원음 발췌가 ko-orig에 잡혀 있다(무캡션 구간 없음, 발췌 화자 배정은 위키의 추정).

- 〔Lauren Tan〕 *"that will go out and actually fuzz the build."*(06:22~06:23) *"boot it up on its own virtual machine, like the production build"*(06:25~06:28) *"And only when it passes those fuzz tests do we uh actually roll the the build out."*(06:42~06:48)
- 속성 기반 테스트: *"글자를 넣으면 무조건 글자가 나와야 한다 같은 규칙만 정해두면 수천, 수백만 개의 입력을 알아서 던져봅니다."*(06:55~07:02)
- 화면 퍼징 도구: *"NTCs의 본바디라는 도구는 이걸 화면에서 합니다. 아무데나 누르고 마구 치고 단축키를 전부 눌러봅니다."*(07:03~07:08) ⚠️ 도구 이름은 판독하지 못했다(더빙 *Bone Body*).
- 〔Lauren Tan〕 *"But I've been thinking like given enough tokens, all bugs are shallow."*(07:20~07:22) *"you're more confident than having human QA testers going through your software."*(07:36~07:40)

에이전트 QA를 **릴리스 게이트** 로 쓰는 사례다 — 프로덕션 빌드를 VM에 띄우고 퍼징을 통과해야만 배포한다. ⚠️ 통과 기준 · 발견 건수는 발췌에 없다.

## 2026-12-22 — 화면 크기 셋 × 영상 · 정지 화면 = 비평가 여섯 (Google Cloud) ([[tech-bridge-yk-sugi-google-ai-code-review-watermelon]])

[[yk-sugi|YK Sugi]]의 Google Cloud 공식 영상 해설, 칼 5. 한국어 해설(원본 영상의 영어 원음이 ko-orig에 그대로 잡힌 편 — 무캡션 0, 영어 인용은 원음 ASR 그대로).

- *"먼저 제미나이포 하이드로젠이 웹사이트를 휴대폰, 태블릿, 데스크톱 크기로 띄우고 화면을 녹화합니다."*(05:37~05:42)[=Gemini 4 Hydrogen] *"그다음 하이드로젠 비평가 여섯이 영상과 스크린샷을 나눠봅니다."*(05:42~05:45) *"화면 크기 셋마다 영상 하나, 정지 화면 하나씩이죠."*(05:47~05:49)
- 합치기: *"문제를 찾으면 본 작업 쪽에 보고하고 제미나이포 카본이 보고서 여섯 개를 하나로 합칩니다."*(05:49~05:54)[=Gemini 4 Carbon] 그 뒤 알리기만 하거나 직접 고친다.
- 예: *"아래쪽 메뉴가 지도를 가리던 문제, 위쪽 막대가 글자를 가리던 문제도 같은 방식으로 찾아서 고쳤습니다."*(06:04~06:10)
- 수치: *"실제 UI 버그 서른세 개 중에 하이드로젠은 스물여섯 개를, 제미나이 3.8 플래시는 스물세 개를 찾았습니다."*(06:12~06:17) — *구글 내부 앱 기준* 단서.
- 원음의 단서: *"you still need to do QA testing yourself."*(06:28~06:31)

이 페이지의 사례들에 **비평가를 관점별로 쪼개고 합치는 구성**(크기 × 매체 = 6)이 더해진다. ⚠️ 33 · 26 · 23은 Google 내부 시연 값이고 조건은 캡션에 없다. → [[gemini-4]] · [[watermelon-slicing-review]]

## 2026-12-22 — 사람을 위해 화면을 열어 두기 · 가상 아이폰 · 재현 영상 (Lucas Meijer · [[tech-bridge-lucas-meijer-agent-prepares-your-evaluation]])

한국어 해설(내레이션 전달 + 강연 원음 발췌, 무캡션 구간 없음). [[lucas-meijer|Lucas Meijer]]의 AI Engineer Code Summit 강연.

- 결과 화면을 사람이 볼 자리까지 열어 둔다: *"So it opens the browser, but it makes sure to not open the browser at the beginning of this math project; but it opens it in the correct lesson."*(00:58~01:06)<!--k-->
- 리눅스에서 일하던 에이전트에 맥 미니를 붙였다: *"AI가 거기서 가상의 아이폰을 켜고 앱을 실행할 수 있게 한 겁니다."*(06:47~06:51) *"마이어는 AI가 직접 키보드를 띄워 볼 수 있게 된 뒤로 버튼이 엉뚱한 데로 밀리는 문제가 사라졌다고 합니다."*(07:00~07:06)
- 버그 재현 영상: *"마이어는 AI한테 사용자처럼 직접 주문해 보고 그 과정을 녹화해서 설명까지 붙여달라고 했습니다."*(08:23~08:27) 에이전트가 만든 해설(원음): *"Press plus again, and it's 111 lattes for 388.50."*(08:43~08:46)<!--k-->

이 페이지의 앞선 절이 에이전트의 **자기 검증**(가상 컴퓨터에서 직접 클릭)이었다면, 이 편은 같은 능력을 **사람의 검토를 위한 준비** 에 쓴다 → [[agent-prepared-evaluation]]. ⚠️ 버튼 문제가 사라졌다는 것 말고 효과 수치는 없다.

## 2026-12-24 — 사람이 찾은 자리를 에이전트가 다시 본다 ([[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]])

한국어 해설(내레이션, 인용은 ko-orig). ⚠️ 2차 전달 — 바탕인 OpenAI 블로그는 열지 않았다.

- [[afterlight|Afterlight]]의 두 결함에서 [[openai-astra|Astra]]는 보고된 시점으로 카메라를 옮겨 확인했다. 깜빡임은 문턱 앞뒤의 두 장을 비교해 찾았다: *"두 자리의 간격은 10마이크로미터입니다."*(07:58~08:00)
- 그 비교를 검사로 남겨 나중에 만든 방에서도 비슷한 문제를 찾았다. 이 페이지의 열거 검사와 달리 **두 화면이 같아야 한다** 는 기준이 있는 시각 검증이다. → [[viewpoint-bug-report]](신규)

## 2026-12-25 — 가장 크게 어긋난 것부터 고친다 ([[tech-bridge-openai-two-games-in-two-weeks-critterz-bite-size-town]])

한국어 해설(내레이션 + OpenAI 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 2차 전달 — OpenAI 글과 영상은 열지 않았다.

- [[openai|OpenAI]]가 공개한 프롬프트(내레이션 전달): *"참고 그림과 결과를 비교해서 가장 크게 어긋난 것부터 고치라고 시켰거든요."*(07:06~07:10)
- 비교할 기준 그림과 **고치는 순서** 를 함께 준 시각 검증이다. 긴 작업이 작은 흠에 시간을 쓰는 것을 막는 지시로 읽힌다(위키의 읽기). 원문 프롬프트는 확인하지 않았다.

## 2026-12-31 — 뽑아 놓고 열지 않은 확인, 봤지만 묻지 않은 방향 ([[tech-bridge-better-stack-three-claudes-f1-overtake-blender]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 Better Stack 영상의 영어 자동 자막, `결과 사이트` 표시는 Motion Bench 페이지). ⚠️ 모델마다 한 번 돌린 시험이고 위키는 영상을 보지 않았다.

- **열지 않았다**(Opus 4.5): *"클로드는 확인용 그림까지 뽑아 놓고 열어보지 않았습니다."*(02:18~02:22) 검증 단계가 있다는 것과 결과를 봤다는 것은 다르다. 그림을 읽은 기록이 있는지를 확인해야 한다(위키의 읽기).
- **보고도 놓쳤다**(Opus 5): 비평가들은 장난감 같은 질감과 23도 기울기를 찾았지만, 모든 차가 옆을 보고 달리는 것은 말하지 않았다. 진행자의 말: *"it just seems odd to me that none of them were able to see this issue."*(원본 05:59~06:02)
- 고친 뒤의 확인은 그림이 아니라 숫자였다. 825프레임의 방향 오차를 쟀다(결과 사이트). 잴 수 있는 성질은 재고, 시각 검증은 잴 수 없는 것에 쓴다.
