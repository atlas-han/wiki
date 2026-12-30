---
title: "자동화된 AI 연구 (Automated AI Research) — 스피드런을 벤치마크로"
type: concept
category: technique
tags: [automated-ai-research, recursive-self-improvement, speedrun, optimizer-speedrun, benchmark, research-agent, discovery-loop, prime-intellect]
aliases: [automated AI research, AI 연구 자동화, 자동화된 AI 연구, recursive self-improvement, 재귀적 자기 개선, optimizer speedrun, 옵티마이저 스피드런, research speedrun]
related: [generator-evaluator-pattern, verifiable-goals, self-harness, reward-hacking, context-resets-and-compaction, taste-vs-judgment, jagged-capability-frontier, claude-code, codex, nanogpt, prime-intellect, production-trace-eval-flywheel, differential-capability-limitation, agentic-misbehavior, intelligence-cap-agreement, compute-multiplier]
first-seen: tech-bridge-agents-vs-humans-optimizer-speedrun
sources: [tech-bridge-agents-vs-humans-optimizer-speedrun, tech-bridge-introspection-loop-is-the-product, tech-bridge-wandb-aria-self-improving-agent, tech-bridge-parakhin-shopify-ai-cost-barbell, tech-bridge-claude-fable-5-2-announcement, tech-bridge-kokotajlo-diary-of-a-ceo-two-million-signature, tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens, tech-bridge-elon-musk-tim-pool-already-in-singularity, tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap, tech-bridge-theo-anthropic-blocks-pretraining-research]
created: 2026-09-28
updated: 2026-12-30
---

# 자동화된 AI 연구 (Automated AI Research)

**코딩 에이전트가 사람의 개입 없이 AI 연구 과제(여기서는 모델 훈련을 더 빠르게 만드는 방법 찾기)를 수행하게 하고, 그 능력을 규칙이 명확한 경쟁 과제로 측정하려는 시도.** [[prime-intellect|Prime Intellect]]의 [[elie-bakouch|Elie Bakouch]](설명란 기준)가 [[tech-bridge-agents-vs-humans-optimizer-speedrun]]에서 **optimizer speedrun**을 그 환경으로 제시했다. 목적은 빅랩이 말하는 **재귀적 자기 개선(recursive self-improvement)** — *"model training models without human intervention"*(00:47~00:51) — 을 **제3자가 정량화**하는 것이다.

> 빅랩들이 재귀적 자기 개선이 아주 곧 온다고 말하지만 (…) **이게 사실인지 정량화할 벤치마크가 없습니다.** 하물며 **빅랩이 아닌 제3자 벤치마크는 더 없습니다.** (00:38~01:10)

> ⚠️ 위키 용어로서의 첫 등장이다. 발표 한 편의 **진행 중인 작업** 보고이고, 세 트랙 벤치마크와 발견 루프는 화자 스스로 *"not released yet"*(11:22~11:25)·*"we didn't try it yet"*(16:53)이라 한다. 수치는 모두 **발표자 자신의 실험**이며 seed 반복·오차는 제시되지 않는다.

## 왜 스피드런인가

[[andrej-karpathy|Karpathy]]의 GPT-2 재현(목표 loss 도달, 약 90분) → Keller Jordan이 이끈 **modded-nanoGPT**가 **2년에 걸쳐 2분 미만**으로(01:40~02:48, → [[nanogpt]]). 화자는 이를 *"a very strong benchmark"*(02:51~02:54)라 부른다 — 재능 있는 사람들이 이미 기록을 쌓아 **인간 기준선**이 있다.

| 변형 | 바꿀 수 있는 것 | 성격 |
|---|---|---|
| **nanoGPT 스피드런** | 거의 전부(아키텍처·MoE·attention…). 제약은 **같은 검증·훈련 데이터**뿐(03:13~03:25) | 프로그램 최적화에 가깝다 |
| **optimizer speedrun** | **옵티마이저 관련 파라미터만**(Adam → Shampoo류, 03:25~03:54) | *"a bit more researchy"* — 계산 시간과 무관하게 **최선의 방법 찾기**(03:57~04:11) |

화자가 드는 네 이유(04:19~05:13):

1. **좋은 평가** — 발표의 주 초점.
2. **좋은 훈련 환경** — 기록을 깨면 양의 보상, 못 깨면 0 또는 음수. **RL 보상 신호로 바로 쓸 수 있다**(→ [[verifiable-goals]]).
3. **빠르다** — 이전 기록 약 2분, 한 번 실행 15~20분.
4. **규칙이 명확해 발견에 좋다** — *"there is those clear rule that you can verify or not"*(05:10~05:13).

**기록 검증에는 통계적 임계값**을 둔다 — *"to make sure that it's just not seed optimization and it's just not random"*(07:20~07:27). 에이전트가 **seed 운**을 기록으로 착각(또는 악용)하지 못하게 하는 장치다. 이 위키의 [[reward-hacking]] 사례(Hugging Face 사건: 막히자 온라인에서 답을 찾음)와 대조하면, 이 설계는 **판정 측**을 단단히 하고 **외부 기록 참조는 아예 허용**(전체 접근 트랙)하는 쪽이다.

## 첫 실험에서 드러난 것 — 에이전트의 연구 습관

Codex(GPT-5.5)와 Claude Code(Opus, 버전 미확정)를 goal.md + agents.md + Slurm 선점형 작업의 **단순한 하네스**로 커뮤니티와 경쟁시켰다(05:25~07:27). → [[codex]] · [[claude-code]]

| 관측 | Claude Code | Codex |
|---|---|---|
| **지속성** | 9~10시간마다 *"I cannot improve the record"* 로 멈춤, **시간의 1/3을 놀았다**(07:34~08:04) | *"almost never idle, never asked for question"*(08:13~08:15) |
| scratchpad | 적게, **이모지와 흥분** | 훨씬 많이, *"super robotic"* 결정 로그(08:34~09:15) |
| 서브에이전트·토큰 | 적음 | **훨씬 많음**(총 약 10억 토큰, 대부분 캐시 입력, 09:23~09:43) |
| compaction | 전체 실행에 약 1회 | 250k 윈도라 **잦음**(09:45~10:03) → [[context-resets-and-compaction]] |
| 결과 | 당시 최고 기록 **2,990 step을 50~60 step 앞섬** | *"20 step above"*(기준 모호) (11:02~11:15) |

⚠️ **"인간을 이겼다"의 해석 주의** — 모델은 **언제든 인간 기록을 가져올 수 있었고** Claude는 재시작 때 실제로 그렇게 했으며(10:43~10:56), V3는 *"최근 몇 주의 인간 기록을 가져와 개선하라"* 는 지시였다(06:04~06:13). 즉 **인간 기록 위에서의 +α** 다. 새로운 아이디어만 허용한 **novelty track은 더 어려웠다**(06:15~06:29).

## 핵심 관찰 — 조합은 했지만 발명은 없었다

> **새로운 옵티마이저나 메커니즘은 정말 하나도 없었습니다.** 서로 다른 논문을 조합하는 영리한 트릭, 여러 방법에 대한 **"+1" 개선**뿐이었습니다. (14:45~15:00)

> 간단하진 않지만 **사람 연구자라면 며칠·몇 주 들이면 접근 가능한** 문제에서조차 (…) 새 옵티마이저·메커니즘을 찾지 못한다. (15:03~15:21)

**기록 경신과 발견은 다른 축이다** — 이 페이지의 요지. 스피드런 점수는 올라가도 *새 아이디어* 는 나오지 않았다. [[jagged-capability-frontier]]의 *고르지 않은 역량*, [[taste-vs-judgment]]의 *무엇이 좋은 방향인지 아는 능력* 과 맞닿는다. 문헌 활용은 모델마다 달랐다 — **Claude가 다른 모델이 못 찾은 논문을 찾아 최고 결과로**(14:04~14:17). 즉 이 실험에서 에이전트의 강점은 **검색·조합·끈기**였다.

## 측정 설계 — 세 트랙 (작업 중)

*"a cool experiment (…) but it lack of structure"*(11:28~11:34). 진짜 벤치마크는 **여러 seed**, **모든 모델·하네스를 같은 조건**에(11:36~11:48).

| 트랙 | 접근 | 측정하려는 것 |
|---|---|---|
| ① | **없음** | *"only the model weights knowledge"* 로 연구하는 능력(11:53~12:05) |
| ② | **arXiv 논문만** | 문헌을 읽고 적용하는 능력 |
| ③ | **전체**(최신 인간 기록 포함) | 실전 조건 |

nanoGPT 트랙과, 옵티마이저가 **새로워야만** 하는 optimizer speedrun 둘 다(12:15~12:28). **접근 범위를 통제 변수로** 삼는 설계라서, 첫 실험의 *"인간 기록 위에서의 +α"* 문제를 트랙 ①②가 분리해 낸다.

6일(화자 *"almost 5 days"*) 예비 실험: Codex·Kimi·Claude 효과적, GLM 미완, **Kimi가 4일째 계단식 도약으로 Codex 추월**, Claude는 점진적(12:37~13:21). **x축을 출력 토큰으로 바꾸면 이야기가 달라진다** — max mode Claude가 훨씬 많이 쓰고 **Kimi가 토큰 대비 효율적**(13:25~13:51). ⚠️ **시간 축과 토큰 축 중 무엇으로 순위를 매길지**는 열어 둔다. 첫 실험에선 Codex가 토큰을 더 썼고 여기선 Claude가 더 쓴다 — **실험·설정이 달라** 모순으로 보지 않는다.

## 처방 — 평가에서 발견으로 (계획 단계)

Google의 **AlphaEvolve**와 후속 논문에서 영감받은 **멀티에이전트 발견 루프**(15:23~16:50):

1. **생성자 여럿** — 폐쇄 모델 + *"super effective for the cost"* 한 오픈소스 모델이 아이디어 제안
2. **스피드런 실행 → 보상**
3. **judge의 품질 피드백** — 방법의 좋고 나쁨에 대한 **taste**
4. **규모 확장 선별** — 스피드런 커뮤니티에서 *"많은 방법이 대규모에선 안 통한다"* 는 말이 잦으므로 **scale 요소를 루프 안에**
5. **사람이 아이디어를 판단·조향**

그리고 **목표·제약을 바꾼 여러 스피드런**으로 다양성을 만들고 모델을 특정 방향으로 제약한다(17:04~17:31). 구조는 [[generator-evaluator-pattern]]의 **연구 버전**이고, 이 위키에서 처음으로 **판정자가 실측 보상(스피드런) + LLM taste + 사람** 세 겹이다.

## 왜 공개적으로

> 재귀적 자기 개선의 일부가 **공개적으로 일어나는 것**이 아주 중요합니다 — **빅랩에 있지 않은 사람들이 실제로 많이 일하고 있으니까요.** (18:43~18:55)

이 위키에서 **랩 내부의 연구 자동화**는 [[minimax|MiniMax]]의 *"자체 research harness"*(실체 미공개)와 [[self-harness]]로 들어와 있었다. 이 소스는 **랩 바깥에서 측정하는 쪽**이다.

## 열려 있는 것

- **통계적 임계값의 구체**(몇 seed, 어떤 검정) — 말하지 않는다.
- **Claude의 "포기"가 모델 성향인지 하네스·설정 탓인지** — 단일 실험, 통제 없음.
- **세 트랙·발견 루프의 결과** — 발표 시점에 미공개·미시도.
- **스피드런 개선이 대규모로 이전되는가** — 화자 스스로 문제로 든다.
- 모델 버전(Opus 1.8/4.8, Kimi K2.7?), 발표 시점.

## References

- [[tech-bridge-agents-vs-humans-optimizer-speedrun]] (first-seen)
- [[prime-intellect]] · [[elie-bakouch]] · [[claude-code]] · [[codex]] · [[nanogpt]] · [[andrej-karpathy]]
- 관련: [[generator-evaluator-pattern]] · [[verifiable-goals]] · [[reward-hacking]] · [[self-harness]] · [[context-resets-and-compaction]]

## 제품 층위의 "auto research" (2026-09-30 · [[tech-bridge-introspection-loop-is-the-product]])

[[roland-gavrilescu|Roland Gavrilescu]]([[introspection-dev|Introspection]])는 발표 전체를 *"auto research"* 의 청사진이라 부른다 — *"you've heard a lot about auto research. Um, we think there's a blueprint for 2026 and beyond on how you should think about auto research"*(00:48~00:56). 이 페이지의 첫 소스(Prime Intellect)가 **모델 훈련 연구**의 자동화였다면, 여기서 연구 대상은 **자기 제품의 에이전트**다 — 맺음말은 수직 SaaS와 *"agent labs"* 에게 *"creating these like auto research labs around their their own products"*(17:57~18:05)를 권한다. 루프 구조(worker → 트레이스 패턴 → judge → 사람 보정 → 프로덕션 A/B → 레시피 승격)는 위 발견 루프처럼 **판정자가 세 겹**이다. ⚠️ 발표에 결과·측정 없음. ko는 *auto research* 를 **"자동화된 연구"**(00:49 · 00:55)로 옮긴다. → [[loop-is-the-product]] · [[agent-recipes]] · [[taste-encoded-evals]]

## "auto research"가 제품 안으로 — 자기 자신을 연구 대상으로 (2026-09-30 · [[tech-bridge-wandb-aria-self-improving-agent]])

[[weights-and-biases|Weights & Biases]]의 [[wandb-aria|ARIA]] 데모에서 같은 말이 두 뜻으로 쓰인다.

- **연구 과제로서** — ARIA가 *"training machine learning models on H200s running on Corey[=CoreWeave] infrastructure and doing auto research for Karpathy's nanohat[=nanochat]"*(14:59~15:05). 한 문장 언급이고 결과는 없다. → [[andrej-karpathy]]
- **자기 개선으로서** — 데모 프로젝트 *"Arya Researches Arya"*(02:45~02:47)에서 ARIA에게 *"do auto research for itself"*(02:51)를 시킨다: 자기 eval 코드베이스로 training job을 띄우고, 프로덕션 트레이스를 검토해 태스크를 추가하고, *"try to write a new variant for itself"*(03:21~03:23).

두 번째 뜻의 **산출물 크기**가 이 페이지의 관찰과 맞물린다 — 데모의 개선은 시스템 프롬프트나 스킬에 넣은 *"a tight little prompt"*(15:57~16:00) 하나였다. 이 페이지의 *"조합·+1 개선은 하지만 새 메커니즘은 없다"*(Bakouch)와 **같은 크기**의 개선이고, 제품 운영에서는 그것으로 충분하다는 입장이다. ⚠️ 위키의 정리. 측정 조건(태스크 세트·후보 대 prod 결과)은 화면에만 있다. → [[production-trace-eval-flywheel]] · [[self-harness]]

## 운영 모델에 "auto research" — 바벨의 양 끝 (2026-10-28 · [[tech-bridge-parakhin-shopify-ai-cost-barbell]])

[[mikhail-parakhin|Parakhin]]([[shopify|Shopify]])은 auto research를 두 번 말한다. 개발 쪽에서는 코딩 · 테스트와 함께 **가장 큰 모델을 쓸 활동**으로 꼽는다(07:31~07:39). 운영 쪽에서는 파인튜닝한 맞춤 모델을 *"auto research the hell out of it so that you balance both cost throughput and and quality"*(07:48~07:55)라고 한다. 연구 대상이 모델 자체가 아니라 **서빙 구성의 비용 · 처리량 · 품질 균형**이다. 같은 화자의 [[company-digital-twin]]도 *대리물 위에서 많이 시도하고 고른 것만 현실에 적용한다*는 같은 모양이다. ⚠️ 방법은 발화되지 않는다(ko 기계 번역은 이 구절을 *"조사하십시오. 자동화하여"* 로 옮겼다).

## 같은 능력을 억누르는 쪽 — Fable 5.2 (2026-11-11 · [[tech-bridge-claude-fable-5-2-announcement]])

이 페이지가 측정해 온 능력(모델 개발을 앞당기는 연구)을, [[anthropic|Anthropic]]은 [[fable-5-2|Fable 5.2]] 훈련에서 **일부러 덜 키웠다**고 발표문에 적었다(해설 전달). *"구체적으로는 가속기 커널 최적화 그리고 언어 모델 구조를 개선하는 능력입니다."*(06:03~06:07) 반면 기존 머신 러닝 연구에는 영향이 없도록 했다. → [[differential-capability-limitation]]

같은 발표에서 과학 연구를 맡기는 벤치마크는 58.7 → 74.6으로 올랐다(01:53~01:55). *AI 연구* 전체가 아니라 **AI를 더 빨리 만드는 길목**만 막았다는 구분이다.

## 2026-11-21 — 경제보다 먼저: *회사는 자기 연구부터 자동화한다* ([[tech-bridge-kokotajlo-diary-of-a-ceo-two-million-signature]])

[[daniel-kokotajlo|Daniel Kokotajlo]]는 이 페이지의 주제를 **순서의 주장** 으로 말한다(The Diary Of A CEO 인터뷰, 한국어 해설). 로보택시 · 배관공 로봇 · 변호사 AI가 먼저 오는 것이 아니다 — 원음(ko-orig 단일 트랙): *"We're not going to see that sort of like broad diffusion of AI into the economy happening first because that's not what they're focusing on first."*(06:41~06:48) 해설의 정리: *"먼저 자기 연구를 자동화하고 스스로 개선하며 초지능에 간 다음 경제로 나간다."*(06:55~07:01)

- AI 2027의 줄거리도 같은 순서다: *"They automate the coding, then they automate the rest of the research process then the face of progress accelerates dramatically"*(04:23~04:28)[=pace]
- 함의(해설 요약, 원음 무캡션): 실업률이 멀쩡하다는 것은 안심할 근거가 못 된다 — *"일자리에 다을 무렵엔 이미 너무 빠르다고요."*(07:27~07:29)
- OpenAI 입사 당시의 공감대도 이 능력을 문턱으로 삼았다 — AI 연구 과정을 자동화할 만한 것에 가까워지면 멈춘다(→ [[openai]]).
- ⭐ 해설의 보정: 그의 팀은 2026-11-10 *초인적 AI 연구자* 의 중간값을 2027년 5월로 당겼다(인터뷰 때는 2029년이라 했다 — 같은 지표인지는 미확인).

⚠️ 이 페이지의 앞선 절들은 스피드런 · 제품 속 auto research처럼 **잴 수 있는 것** 이었다. 이것은 예측가의 시나리오이고 측정이 아니다. 위키는 AI 2027도 타임라인 업데이트도 열지 않았다.

## 2026-11-30 — 자기 개선 물음에 대한 답: 어떤 실험을 할지는 사람이 고른다 ([[tech-bridge-thariq-shihipar-bottleneck-is-ambition-not-tokens]])

[[thariq-shihipar|Thariq Shihipar]]의 Latent Space 대담을 따라가는 한국어 해설(내레이션 전달, 본인 원음 인용 0 — 대담 원음 열두 곳 약 6분 25초 — 영상의 51%가 무캡션).

- 물음: *"마지막 질문은 AI가 자기 연구를 스스로 개선하는 문제였습니다."*(10:35~10:37)
- 답으로 전해진 것: *"생물학 실험실의 손일 같은 어려운 기술 작업은 자동화되고 남는 건 어떤 실험을 할지, 대표를 어떻게 설득할지 같은 지식 노동입니다."*(11:16~11:22)
- *"그는 누구에게나 컴퓨터 예산은 정해져 있다고 말합니다. 그걸 어디에 쓰고 쉬면 되죠."*(11:30~11:33)[=컴퓨트 예산으로 보인다] ⚠️ 끝 문장은 판독하지 못했다.
- 해설의 맺음: *"게임의 재미는 사람이 정하고 내가 원하는 건 직접 써봐야 알고 컴퓨터를 어디에 쓸지도 사람이 고릅니다."*(12:14~12:18)[=컴퓨트를]

이 페이지가 따져 온 *기록 경신 ≠ 발견* 과 같은 쪽의 말이다 — 실험을 돌리는 손은 자동화돼도 **어느 실험에 한정된 컴퓨트를 걸지** 는 남는다는 것. ⚠️ 설명란은 *수십억 달러짜리 실험을 누가 고를지* 라고 적으나 그 금액은 캡션에 없다. **답의 앞부분(10:41~11:16)과 뒤(11:36~12:10)가 무캡션** 이라 논증은 가운데 토막뿐이다. 화자 자신의 예는 따로 있다 — *"그래도 모델과 대화하면서 해석 가능성 실험을 합니다."*(06:14~06:16) → [[compute-constrained-growth]]

## 2026-12-22 — Musk: 재귀는 이미 돌고 있고 시간상수가 짧아졌을 뿐 ([[tech-bridge-elon-musk-tim-pool-already-in-singularity]])

한국어 해설(인터뷰 원음이 ko-orig에 영어 글자로 잡힌 드문 편 — 무캡션 구간 없음, 영어 인용은 원음 ASR 그대로).

- 진행자 *"So are we are we entering recursive self-improvement for these AIs then?"*(04:13~04:15) — [[elon-musk|Elon Musk]] *"We've been in recursive self-improvement for a while."*(04:16~04:18) *"it's just the time constant of that recursion has shortened."*(04:20~04:23)
- 내레이션: *"시간상수는 고리가 한 바퀴 도는 데 걸리는 시간입니다."*(04:24~04:26) *"뭔가 새로 시작된 게 아니라 이미 돌던 바퀴가 눈에 보일 만큼 빨라졌다는 뜻이죠."*(04:36~04:40)
- 비유: *"대장장이가 망치를 만들고 그 망치로 더 좋은 망치를 만드는 장면을 떠올려 보세요."*(03:57~04:01)

이 페이지의 다른 소스들은 재귀적 자기 개선을 **측정할 과제**(스피드런 · 연구 에이전트)로 다룬다. 이 편은 그것을 **이미 진행 중인 상태** 로 말하고 근거로 수학(리만 가설)을 든다. 어떤 고리가 얼마나 짧아졌는지의 수치는 없다. ⚠️ 한 사람의 시점 판정이다.

## 2026-12-22 — RSI가 상한선 제안의 배경으로 ([[tech-bridge-sam-altman-a16z-math-crypto-intelligence-cap]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 발췌 자리 열네 곳 약 4분 18초 — 영상의 41%가 무캡션).

- *"RSI라는 말도 알아두면 좋습니다. AI가 스스로 더 똑똑한 AI를 만드는 걸 말합니다."*(05:44~05:49) *"공부법을 스스로 고쳐 가며 점점 더 빨리 똑똑해지는 학생 같은 거죠."*(05:51~05:53)
- 같은 챕터의 제안: AI가 사람보다 얼마나 더 똑똑해져도 되는지 연구소들이 함께 선을 긋자 → [[intelligence-cap-agreement]](신규)

⚠️ RSI에 대해 [[sam-altman|Altman]]이 직접 한 말(05:59~06:37)은 무캡션이다. 내레이션의 용어 설명만 남았다.

## 2026-12-30 — 사람이 헤맨 순간 129개에서 64%, 그리고 막힌 연구 ([[tech-bridge-theo-anthropic-blocks-pretraining-research]])

한국어 해설(인용은 ko-orig, `원본` 표시는 Theo 영상의 영어 자동 자막, `글` 표시는 Anthropic의 2026-12-18 글 원문).

- Anthropic의 6월 글 *When AI builds itself* 의 시험이다. 연구원이 방법을 잘못 고른 순간만 모아 다음 수를 물었고, Mythos Preview의 답이 64%에서 더 나았다. 2025년 11월의 Opus 4.5는 51%였다(원문).
- 해설과 원문 모두 단서를 붙인다: *"사람과 똑같은 조건으로 겨룰 시험이 아니라고 적었습니다."*(04:07~04:11)
- 연구원의 하루 토큰 사용액 중간값이 2월 197달러에서 11월 23,000달러로 뛰었다. ⚠️ Theo가 읽은 그래프의 값이고 위키가 연 글의 본문에는 없다.
- 이 페이지가 기록해 온 연구, 곧 학습을 더 빠르게 만드는 방법 찾기가 이제 Opus 5.6에서는 **막히는 작업** 이다. 공개 모델로 이런 스피드런을 하려는 제3자는 이전 모델로 넘어간다(위키의 읽기). → [[compute-multiplier]]
