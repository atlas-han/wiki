---
title: "The Bitter Lesson (Sutton, 2019)"
type: concept
category: theory
tags: [ai-research, scaling, computation, history-of-ai, sutton]
aliases: [Bitter Lesson]
related: [agent-harness-design, brain-hands-decoupling, signal-layer, agentic-sites, agent-distributed-systems, verifiable-goals, agent-skills, flutter, transformer, in-context-learning, compute-constrained-growth, agi-definition, agent-collaboration-as-search, privacy-auto-mode, ai-slop, taste-vs-judgment, human-readable-folder, agent-topologies]
first-seen: anthropic-managed-agents
sources: [anthropic-managed-agents, tech-bridge-signal-layer, tech-bridge-agents-as-distributed-systems, tech-bridge-flutter-ai-workflow, tech-bridge-karpathy-transformers-stanford, tech-bridge-altman-agi-superintelligence, tech-bridge-jensen-huang-g20-agi, tech-bridge-altman-g20-economic-boom, tech-bridge-agent-to-agent-as-search, tech-bridge-taste-labs-measuring-slop, tech-bridge-impeccable-design-steering, tech-bridge-rlhf-assistance-vs-automation, tech-bridge-thariq-shihipar-human-folder-unacceptable, tech-bridge-anthropic-founders-secret-making-of-anthropic, tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter, tech-bridge-boris-cherny-lex-fridman-unship-claude-code]
created: 2026-05-25
updated: 2026-12-24
---

# The Bitter Lesson

Rich Sutton의 2019년 3월 13일 에세이. 70년 AI 연구사의 **메타 패턴**을 한 문장으로 압축한 짧은 글로, 본 위키에서 자주 인용된다 ([[agent-harness-design]], [[brain-hands-decoupling]], [[anthropic-managed-agents]]).

## 핵심 주장 (오프닝 문장)

> The biggest lesson that can be read from 70 years of AI research is that the general methods that leverage computation are ultimately the most effective, and by a large margin.

근거: Moore's law와 단위 컴퓨테이션당 비용의 지수적 감소. 연구자들은 컴퓨테이션이 *상수*인 듯 설계하지만, 시간이 가면 막대한 추가 컴퓨트가 도착한다. 인간 도메인 지식을 모델에 박는 접근은 단기엔 이기지만 장기엔 **scaling되는 일반 방법**에 진다.

## 무엇이 scale하는가

두 가지가 임의로 scale함:
1. **Search**
2. **Learning**

이 둘은 컴퓨트가 늘수록 단조 증가하는 효용을 준다. 도메인 지식 주입은 그렇지 않다.

## 역사적 사례

| 분야 | 인간 지식 접근 | Scaling 접근 (이긴 쪽) |
|---|---|---|
| **체스** | grandmaster heuristic, 체스 구조 활용 | Deep Blue의 대규모 alpha-beta search + 전용 하드웨어 |
| **바둑** | 수십 년의 hand-crafted evaluation, 도메인 지식 | AlphaGo: deep neural network + MCTS, 데이터·연산으로 학습 |
| **음성 인식** | hand-engineered acoustic model | 대규모 음성 데이터셋으로 표현을 학습한 deep learning |
| **컴퓨터 비전** | hand-designed feature, 특정 구조 | 대규모 이미지셋으로 학습한 deep convnet |

## 메타 레슨

> The lesson is not about scaling up one method in particular, but about scaling up computation in learning systems generally.

연구자가 *짜낸 영리한 구조*는 시간이 가면 dead weight가 된다. 일반 search·learning 알고리즘에 컴퓨트가 흐르게 두는 것이 장기 정답.

## 본 위키에서의 적용

[[anthropic|Anthropic]] Engineering Blog 연작이 이 정신을 LLM agent harness에 적용:

> Harnesses encode assumptions about what the model can't do on its own — and those assumptions go stale as models improve.
> — [[anthropic-managed-agents]]

[[claude-sonnet-4-5|Sonnet 4.5]]를 위해 추가한 [[context-resets-and-compaction|context reset]]이 [[claude-opus-4-5|Opus 4.5]]에서 dead weight가 된 것이 구체적 사례. [[agent-harness-design]]의 일반 원리와 정합.

## 범위 한정: 채점기가 있는 곳에서만 (2026-09-01)

[[signal-layer]]가 이 위키에서 가장 정밀한 유효 범위 한정을 제시한다. "스케일이 이긴다"를 부정하지 않고, **어디서** 이기는지를 자른다.

> **컴파일러는 무료 채점 도구입니다. 테스트 스위트는 무료 채점 도구입니다.** (…) 작업이 스스로 점수를 매길 수 있게 되는 순간, 모델을 그 점수에 맞춰 계속 개선해 나가면 **결국에는 이기게 되는 거죠.**

따름정리 — **코드 자동화가 가장 먼저 온 것은 우연이 아니라 검증 용이성 때문**이다. 그리고 자동 채점기가 없는 영역(문제 선택·신뢰)은 스케일이 접수하지 못한다.

> 모델은 사용자가 **가리키는 대상을 생성**하지만, **어디를 가리켜야 하는지에 대해서는 아무런 정보도 제공하지 않습니다.**

## 다른 형태의 반례들

같은 주에 들어온 소스들이 서로 다른 축에서 스케일의 한계를 지적한다. 셋을 나란히 두면 반례의 **종류**가 구별된다.

| 소스 | 축 | 논증 |
|---|---|---|
| [[agentic-sites]] | 지연 예산 | 작업을 **선택**으로 좁히면 작은 모델로 충분해진다 — 문제 정의를 줄여 스케일 요구를 낮춤 |
| [[signal-layer]] | 검증 가능성 | 자동 채점기가 **없는** 영역에는 스케일이 도달하지 않는다 |
| [[agent-distributed-systems]] | 환경 불확실성 | 모델 개선은 **에이전트의 오류율**을 낮추지만 네트워크 오류·stale 데이터·악의적 입력은 제거하지 못한다 |
| [[flutter]] ([[tech-bridge-flutter-ai-workflow]]) | 학습 데이터 격차 | *"Flutter는 Python이나 JavaScript에 비해 한참 뒤떨어지기 때문에"* 강한 모델도 Row·Column 대신 컨테이너+패딩을 고른다 — 데이터가 적은 도메인에서는 사람이 쓴 작은 [[agent-skills|스킬]]이 아직 이긴다 |

세 번째가 특히 구조적이다 — 실패 원인이 모델 안이 아니라 **환경 안**에 있으므로, 모델을 아무리 키워도 남는다.

네 번째는 성격이 다르다 — 에세이의 논리 **안에서** 생기는 일시적 반례다. 학습이 이기려면 데이터가 있어야 하고, 데이터가 적은 프레임워크에서는 도메인 지식 주입이 여전히 싸다. 다만 이 반례는 데이터가 쌓이면 사라지는 종류이고, 발표자도 그것을 *"반복해서 입력해야 한다"*는 불편으로만 기술한다.

## 당사자 증언 — 2012년 이전은 실제로 어땠는가

위 표의 "컴퓨터 비전: hand-designed feature vs 대규모 학습" 항목은 에세이의 요약이다. [[tech-bridge-karpathy-transformers-stanford]]가 **그 시절을 통과한 사람의 1인칭 진술**을 준다. [[andrej-karpathy|Karpathy]]는 2011년 비전 파이프라인을 이렇게 회고한다.

> 논문에는 온갖 종류의 다양한 특징 기술자(feature descriptor)를 설명하는 세 페이지 분량의 내용이 있을 거고 (…) 모든 특징 기술자를 추출한 다음, 그 위에 SVM을 적용하는 거죠. (…) 여기저기서 코드를 모아서 실행했는데, **정말 악몽 같았어요.**

> 게다가 그것도 **효과가 없었어요.**

그리고 2012년 AlexNet의 교훈을 에세이와 거의 같은 문장으로 정리한다.

> 그전까지는 **알고리즘에 많은 관심이 쏠렸지만**, 이 연구는 신경망 자체가 **확장성이 매우 뛰어나다**는 것을 보여주었습니다. 이제 **컴퓨팅과 데이터**를 걱정해야 합니다.

이 증언이 더하는 것은 **비용의 질감**이다. 에세이는 도메인 지식 주입이 장기적으로 진다고 말하지만, 이 소스는 그것이 당시 연구자에게 *무엇이었는지* — 여기저기서 코드를 긁어모으는 노동, 그리고 틀려도 어깨를 으쓱하던 정확도 — 를 기록한다. 부수적으로 **어휘의 분열**이라는 두 번째 비용도 드러난다. 분야마다 용어가 달라 논문을 서로 읽을 수 없었고, 수렴은 성능뿐 아니라 **연구자의 이동성**을 돌려줬다.

## 스케일 조건부 단서 — "어느 스케일에 있느냐"

같은 소스가 에세이를 **부정하지 않으면서 적용 조건을 명시**한다. Q&A에서 inductive bias를 언제 넣어야 하냐는 질문에:

> **데이터가 무한하면 실제로 점점 더 적게 인코딩하고 싶어지고 그게 더 잘 작동합니다.** 데이터가 아주 적으면 오히려 편향을 좀 인코딩하고 싶어집니다. 데이터셋이 훨씬 작다면 **convolution이 좋은 아이디어**일 수 있습니다.

> 그래서 **어느 스케일에 있는지에 달려 있습니다.**

이것은 위 [[flutter]] 반례(학습 데이터 격차)와 같은 논리이며, 그 반례가 **일시적인 종류**라는 판정을 뒷받침한다. 데이터가 적은 국면에서는 지식 주입이 이기고, 데이터가 쌓이면 진다.

실무적으로 더 쓸모 있는 부분은 **어디에 넣느냐**다. [[transformer]]에서 inductive bias는 코어에 박히지 않고 두 군데로 factor out되어 있다 — **노드의 연결성**(어텐션 마스크)과 **positional encoding**. 즉 아키텍처가 "지식 주입을 나중에 뺄 수 있는 자리"를 따로 마련해 둔 셈이고, 이는 Bitter Lesson을 아는 설계자가 취할 만한 형태다.

## ⚠️ 정면 반대 입장 — Ghahramani (2026-09-05 ingest)

[[tech-bridge-uncertainty-mathematics]]에서 [[zoubin-ghahramani|Zoubin Ghahramani]]([[google-deepmind]])가 **이 에세이와 정면으로 갈리는 입장**을 편다. 대립 구도를 그가 직접 명시한다.

> AGI 구축에 관해서는 크게 두 가지 입장이 있는데, 하나는 **규모만 키우면 된다**는 것 (…) 다른 하나는 **현재 우리가 할 수 없는 일들을 더 잘 수행할 수 있는 새로운 아키텍처가 필요**하다는 것입니다.

그가 넣자고 하는 구조는 **명시적 확률 표현**이다 → [[bayesian-inference]]. Bitter Lesson의 관점에서 이것은 전형적인 "인간의 구조적 통찰 주입"이고, 따라서 계산량 증가에 밀릴 후보다.

**해소하지 않는다.** 둘 다 소스가 있고, Ghahramani 본인이 대립을 인정하면서 상대를 깎지 않는다.

> 첫 번째 캠프에서는 **많은 진전을 이뤘다**고 생각합니다. (…) 그들의 생각이 **완전히 틀린 건 아니에요. 저도 완전히 맞는 건 아니고요.**

**다만 그가 긋는 선이 이 위키에 유용하다 — 판돈에 따라 답이 갈린다는 것이다.**

> 문제는 **특이한 사례들을 길게 늘어뜨리다 보면(long tail) 몇 가지 허점이 드러날 수 있다**는 점입니다. (…) **챗봇**과 상호작용하는 경우라면, 그 결정들이 그렇게 중대한 결과를 가져오지는 않을 겁니다. 하지만 **신뢰할 수 있는 자율주행 자동차나 진단 결정을 돕는 의료 AI**를 만들려고 한다면, **확률을 정확하게 계산하는 것이 매우 중요**합니다.

이는 위의 "어느 스케일에 있느냐" 단서와 **같은 형태의 조건부**다. 그쪽이 *데이터 양*으로 조건을 걸었다면, 이쪽은 *오류의 비용*으로 건다. 두 조건부를 합치면 Bitter Lesson은 "언제나 참"이 아니라 **데이터가 충분하고 실패 비용이 낮은 국면에서 참**이라는 형태로 좁혀진다.

⚠️ 이것은 이 위키의 정리이지 어느 소스의 주장도 아니다.

그리고 Ghahramani 쪽 반론의 근거는 계산량이 변했다는 것이다 — 학부 시절 최첨단이던 **Connection Machine**이 *"제 주머니의 픽셀 폰보다 실제로 느립니다."* 진행자가 여기에 날린 반박도 함께 기록해 둘 만하다.

> **80년대에도 신경망에 대해 그런 말이 나왔었죠. 당신은 그 실수를 두 번 다시 반복하지 않을 거예요.**

## 경제·정책 측 진술 (2026-09-06)

에세이의 논리를 **파는 쪽**의 두 진술이 같은 날 들어왔다. 연구 주장이 아니라 사업·정책 발언이라는 점에서 위의 반례들과 층이 다르다.

- [[sam-altman]] ([[tech-bridge-altman-agi-superintelligence]]): *"우리가 **역량과 잠재력이 기하급수적으로 증가하는 추세**에 있다는 점이며, 이러한 추세는 앞으로도 계속될 것."* 둔화 기미가 없느냐는 질문에 *"Air pocket above"*(⚠️ 의미 미확정). 그리고 컴퓨트가 이기는 세계의 결과 — *"효율성 향상을 찾을 때마다 전 세계 토큰 수요가 계속 급증해서 그걸 다 잡아먹어 버리죠."* → [[compute-constrained-growth]]
- [[jensen-huang]] ([[tech-bridge-jensen-huang-g20-agi]]): 에세이를 **안전 논증**으로 쓴다 — *"3년 전 기술 발전 속도를 늦춰야 한다는 생각이 막 형성되던 시기를 떠올려보면, 사실 그러한 **발전이 오히려 안전성을 높였습니다.** 이러한 발전은 그것이 환각을 일으키지 않고 실제 진실에 기반을 두도록 만들었습니다."* 즉 스케일이 정확도만이 아니라 **안전도 가져온다**는 주장.

Huang의 확장은 위 Ghahramani의 조건부(*"판돈이 크면 명시적 확률이 필요"*)와 정면으로 갈린다 — 한쪽은 안전을 위해 구조를 넣자 하고, 다른 쪽은 안전을 위해 더 발전시키자 한다. 그리고 같은 날 Altman은 발전 속도가 안전을 앞질렀다며 **훈련을 늦췄다**([[training-time-risk]]). ⚠️ 셋 다 해소하지 않는다. 다만 화자의 위치를 적어 둔다 — Ghahramani는 연구자, Huang은 인프라 판매자, Altman은 모델 판매자다.

## 설립 결정으로서의 스케일링 (2026-09-07 · [[tech-bridge-altman-g20-economic-boom]])

이 페이지의 진술들은 대부분 *관찰* 이거나 *사후 해석* 이었다. G20에서 [[sam-altman]]이 같은 교훈을 **2016년의 베팅**으로 말한다.

> 우리는 **컴퓨팅 능력을 문제에 적용하고 학습할 수 있다**는 것을 알고 있었습니다. 그리고 **컴퓨팅 자원을 더 많이 사용할수록 시스템이 더 똑똑해지고 성능이 향상된다**는 것을 알고 있었습니다. **우리는 그 외에는 아는 게 없었어요.**

*"언어 모델이라는 개념이 등장하기 훨씬 이전"* 이라는 단서가 이 진술의 무게다 — 아키텍처를 모르는 상태에서 **스케일 하나만 믿었다**는 것이고, 그것이 이 페이지가 말하는 쓴 교훈의 가장 순수한 형태다.

> 확장성의 법칙 (…) 만약 우리가 이 아이디어에 **수조 달러에 달하는 컴퓨팅 자원**을 투입할 수 있다면 정말 놀라운 일이 일어날 것 (…) 사람들은 *"수조 달러 규모의 컴퓨팅 자원을 투입할 수는 없으니 상관없다"* 고 말했고, **우리는 "왜 안 되겠어?"라고 반문했습니다.**

2012년을 분수령으로 지목한다 — *"딥러닝이 갑자기 제대로 작동하기 시작했고 **컴퓨팅 자원이 많아질수록 성능이 향상되는** 진정한 전환점."* [[andrej-karpathy]]의 강의([[tech-bridge-karpathy-transformers-stanford]])가 서술한 같은 시기를 **베팅한 쪽에서** 되짚은 형태다.

⚠️ 회고 진술이다. 당시 문서가 아니라 10년 뒤 정책 무대에서의 서술이며, 실패한 방향들(루빅 큐브 로봇 손·비디오 게임)은 *"우리는 그 외에는 아는 게 없었어요"* 한 문장으로 압축된다.

## 아키텍처 판정 버전 — 두 질문 (2026-09-10 · [[tech-bridge-agent-to-agent-as-search]])

[[jean-denis-greze]]가 이 레슨을 **설계 선택의 판정 기준**으로 쓴다. 다섯 전략을 놓고:

> 제가 아침에 일어나면 사실상 유일하게 생각하는 것인데 — **시간이 지나면서 시스템이 자연히 더 적은 사람을 필요로 하는가? 모델이 좋아질수록 이 접근도 좋아지는가?** 이 접근의 문제는 **둘 다 답이 '아니오'** 라는 겁니다.

그리고 결론에서 같은 기준을 처방으로 뒤집는다 — *"auto의 멋진 점은, 시스템을 그렇게 설계하면 **모델 용량과 함께 확장된다**는 겁니다. (…) LLM이 판단해도 괜찮은 민감도 낮은 영역을 정의하고 그것을 받아들이세요. 그러면 시간이 지나며 마법처럼 그 영역이 커집니다."* → [[privacy-auto-mode]]

이 위키가 이 레슨을 적용해 온 자리([[agent-harness-design]]의 *하니스 컴포넌트가 dead weight가 된다*, [[brain-hands-decoupling]])는 모두 **모델 주변의 코드**였다. Greze는 그것을 **조직의 정보 접근 구조**(사람이 생각해 만든 신뢰 경계·커스텀 도구는 모델이 좋아져도 좋아지지 않는다)에 적용한 첫 사례다. ⚠️ 위 범위 한정(*채점기가 있는 곳에서만*)이 여기에도 걸린다 — 프라이버시 판단에는 채점기가 없고, 화자 자신도 *"그 미래를 신뢰하는가? 잘 모르겠다"* 고 유보한다. → [[agent-collaboration-as-search]]

## 추론 시점의 상호작용 — 다섯 번째 축 (2026-09-12)

2026-09-11 업로드 두 편이 위 "다른 형태의 반례들" 표에 한 축을 더한다.

| 소스 | 축 | 논증 |
|---|---|---|
| [[tech-bridge-taste-labs-measuring-slop]] ([[taste-labs]]) | **추론 시점의 사용자 상호작용** | *"모델 층에서 슬롭과 싸우는 것은 반드시 풀어야 한다. 하지만 **추론 시간의 문제가 똑같이, 어쩌면 더 중요**하다 — 그때가 최종 사용자와 상호작용하는 순간이고 맥락과 의도의 주고받음이 거기서 일어난다. **모델만 더 좋게 만들고 이걸 무시하면 슬롭은 계속 존재할 것.**"* |
| [[tech-bridge-impeccable-design-steering]] ([[paul-bakaus]]) | **희소성의 정의** | 취향은 *"맥락적·문화적·희소 — 모두가 같은 것을 복제하면 더 이상 취향이 아니다."* 스케일이 선호를 배울 수 있어도 **배우는 순간 그것은 차별화가 아니게 된다** — 학습 가능 여부와 무관한 반례 |

첫 번째는 **범위 한정**이지 반례가 아니다 — 화자가 모델 층 개선을 인정한다. [[signal-layer]]의 *채점기가 없는 곳* 과 같은 계열이되, 위치가 *검증 가능성* 이 아니라 **상호작용 시점**이다. 두 번째는 [[signal-layer]]의 *"넓은 취향은 차별화 요소가 아니다"* 를 뒤집어 같은 곳에 닿는다. → [[taste-vs-judgment]] · [[ai-slop]]


## [[exa|Exa]]가 창업 원리로 인용한다 (2026-09-22 추가)

> [임베딩으로 사전 처리한다는 것을] 다른 말로 하면, **그냥 층을 더 쌓는다(stack more layers)** 는 뜻이에요. 정말 **쓰디쓴 교훈(bitter lesson)** 이네요. **이것은 우리가 아주 초기에 겪었던 쓰라린 교훈입니다.** — [[will-bryk]], [[tech-bridge-exa-perfect-search-for-agents]] (07:08~07:14)

**이 위키에서 Bitter Lesson이 *제품 카테고리 선택의 근거* 로 인용된 자리다** — 모델 설계가 아니라 **검색 엔진을 어느 프리미티브 위에 지을 것인가**에 적용된다. 논리는 *임베딩이 더 좋다* 가 아니라 **이상적 해(쌍마다 LLM)의 값싼 근사가 임베딩이고, 계산이 싸지면 그 근사가 이상적 해로 수렴한다**는 것이다. → [[perfect-search-as-cost-problem]]

⚠️ **반대편이 같은 시기에 있다.** [[jo-bergum|Bergum]]([[hornet|Hornet]], 09-21)은 **30년 된 어휘 함수가 지금 다시 강하다**고 말한다 — 계산을 더 쌓아서가 아니라 **사용자가 바뀌어서**([[llm-as-search-user]]). 그리고 [[ride-the-optimization-trajectory]]는 **모두가 최적화하는 방향에 얹으라**고 하는데, 그 페이지가 지목한 방향은 임베딩이 아니라 **코딩·bash·도구 사용**이다. **세 소스가 Bitter Lesson 계열의 직관을 서로 다른 축에 적용한다.**

## References

- [원문 (incompleteideas.net, self-signed cert)](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) · [[tech-bridge-exa-perfect-search-for-agents]]
- 미러: [cs.utexas.edu PDF](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf)
- [Wikipedia: Bitter lesson](https://en.wikipedia.org/wiki/Bitter_lesson)
- 본 위키 내 적용: [[agent-harness-design]], [[brain-hands-decoupling]], [[anthropic-managed-agents]]
- ⚠️ 반대 입장: [[tech-bridge-uncertainty-mathematics]] · [[bayesian-inference]] · [[zoubin-ghahramani]]
- 경제·정책 측: [[tech-bridge-altman-agi-superintelligence]] · [[tech-bridge-jensen-huang-g20-agi]] (2026-09-06)
- 아키텍처 판정 버전: [[tech-bridge-agent-to-agent-as-search]] · [[agent-collaboration-as-search]] · [[privacy-auto-mode]] (2026-09-10)

## ⚠️ 반대 방향으로 인용된 첫 사례, 그리고 세 층의 위계 (2026-09-20 · [[tech-bridge-rlhf-assistance-vs-automation]])

[[diogo-almeida|Diogo Almeida]]가 Q&A 말미에 이 교훈을 요약하는데, **이 위키가 이 페이지에 기록해 온 방향과 반대다.**

> 제 생각에 **[Sutton]의 쓴 교훈은 알고리즘이 연산 능력보다 더 중요하다는 것입니다. 이건 게임에서는 맞는 말이지만 현실에서는 그렇지 않습니다.** (15:38~15:49)

> ⚠️ **ko·en-orig 양 트랙이 일치한다.** 자막 오류로 보기 어렵고, **화자의 진술인지 ASR이 문장을 뒤집은 것인지 판정할 근거가 없다.** 이 위키는 **판독하지 않고 표시만 한다.** 채널의 자막이 부호를 뒤집은 전례는 있다(09-07·09-19).

**다만 바로 이어지는 문장은 그것과 무관하게 이 소스의 독립적인 주장이고, 발표 전체의 논지와 일관된다:**

> **제 생각에 풀스택은 데이터가 연산 능력보다 더 중요하고, 올바른 작업(the right task)을 하는 것이 데이터보다 훨씬 더 중요하다는 것입니다.** (15:49~15:56)

| 층 | 화자의 위계 |
|---|---|
| **올바른 작업 (the right task)** | 가장 중요 — *"데이터보다 훨씬 더"* |
| **데이터** | 그다음 |
| **컴퓨트** | 가장 낮음 |

**이 위계가 [[post-training-northstars]]의 근거다** — *무엇을 최적화할지 고르는 것* 이 데이터와 컴퓨트보다 앞선다는 주장이고, 그래서 [[assistance-vs-automation]]의 구분(목적함수가 난이도보다 먼저다)이 이 위계의 적용 사례가 된다.

**이 페이지에 기록된 다른 입장들과의 관계**: 이 위키가 그동안 받은 Bitter Lesson 인용은 대체로 *스케일이 이긴다* 의 근거로 쓰였다. **여기서는 그 위에 한 층이 더 놓인다** — 스케일을 어디에 쓸지 정하는 층. 두 주장이 직접 충돌하지는 않지만, **이 소스는 명시적으로 *"게임에서는 맞지만 현실에서는 아니다"* 라며 적용 범위를 제한한다.**

> ⚠️ **화자는 그 "제3의 목표"를 파는 스텔스 회사 소속**이고, 위계를 뒷받침하는 측정은 제시하지 않는다.

→ [[tech-bridge-rlhf-assistance-vs-automation]] · [[diogo-almeida]] · [[post-training-northstars]] · [[assistance-vs-automation]]

## 2026-11-23 — 발표 제목이 된 쓴 교훈: *모델에 맞추라* 는 결론을 거두는 읽기 ([[tech-bridge-thariq-shihipar-human-folder-unacceptable]])

[[thariq-shihipar|Thariq Shihipar]]의 AI Engineer Code Summit 발표는 제목에 쓴 교훈을 넣었다(한국어 해설 전달, 발표 원음은 무캡션). 해설의 요약: *"70년 AI 연구의 가장 큰 교훈은 계산을 쏟아붓는 일반적인 방법이 결국 큰 차이로 이긴다는 것. 사람이 생각하는 방식을 모델에 집어넣는 건 길게 보면 통하지 않는다는 겁니다."*(02:34~02:42)

- **그가 오답으로 부른 것은 쓴 교훈을 따라 내렸던 자기 예언들이다.** Bash면 충분하다 · React면 충분하다 · 확산 모델이 미술을 집어삼킨다 — *"세 오답은 사실 하나의 두려움에서 나왔습니다."*(02:23~02:27) 모델이 잘하는 한 가지 방식으로 모든 것이 수렴하고 사람의 방식은 밀려난다는 쪽의 예측이었는데, 실제로는 *"지금 모델은 도구 호출과 스킬, 필요할 때만 꺼내 보는 점진적 공개, 코드 모드까지 고루고루 잘 씁니다."*(01:44~01:48) ⚠️ *하나의 두려움* 이 무엇인지는 무캡션 구간(02:54~03:23)에 있다 — 이 문단의 풀이는 위키의 읽기다.
- **질문의 형태로 남긴다.** *"AGI를 믿으면서도 사람을 중심에 둘 수는 없을까?"*(03:23~03:27) 쓴 교훈을 부정하지 않는다 — 하네스가 대부분 사라질 것이라는 전망은 그대로 둔다([[harness-pruning]]). 달라진 것은 거기서 끌어내는 처방이다: *"모델이 무엇을 잘 쓰는지 맞추지 말고 좋은 소프트웨어를 내놓는 최선의 방법을 고민하자는 것입니다."*(10:10~10:14)
- 이 페이지의 계보에서: 9월 [[tech-bridge-rlhf-assistance-vs-automation]]이 쓴 교훈을 반대 방향으로 인용한 첫 사례였다면, 이번은 **같은 방향으로 믿으면서 그 적용 범위를 줄이는** 사례다 — 모델 안에 사람의 구조를 넣지 말라는 것과, 사람이 읽을 산출물의 형식을 사람이 정하는 것은 다른 층의 일이라는 구분. → [[human-readable-folder]]
- 쇼고스 밈이 같이 나온다: *"웃는 얼굴 가면을 쓴 촉수 괴물로 AI를 속을 알 수 없는 외계 지능에 빗댄 밈입니다."*(02:47~02:51) ⚠️ 그가 이 그림으로 무엇을 말했는지는 무캡션.

## 2026-11-24 — 창업의 *비밀* 이 된 같은 관찰: Big Blob of Compute ([[tech-bridge-anthropic-founders-secret-making-of-anthropic]])

[[anthropic|Anthropic]] 창업사 해설은 창업자들이 2018년 [[openai|OpenAI]]에서 본 것을 *비밀* 이라 부른다. Sutton의 이름은 나오지 않지만 내용은 이 페이지와 같은 관찰이다(위키의 연결). ⚠️ 해설 전달이다 — 바탕은 회사가 만든 다큐 *The making of Anthropic* 이고(위키 미열람) **창업자 원음은 캡션에 한 줄도 없다.** 인용은 전부 한국어 내레이션.

- 당시의 통념: *"그래서 계획하고 추론하고 도구를 쓰는 법은 따로 가르쳐야 한다고 보는 사람이 많았습니다."*(00:46~00:50)
- ⭐ [[dario-amodei|Dario Amodei]]가 붙인 이름: *"빅 블롭 오브 컴퓨트, 거대한 컴퓨터 덩어리입니다."*(00:56~00:58)[=Big Blob of Compute]
- 내용: *"모델을 키우고 데이터를 더 넣으면 지능이 예측 가능한 선을 따라 올라간다."*(01:26~01:29) *"키울 때마다 가르친 적 없는 능력이 새로 나타난다."*(01:31~01:33)
- *"이 관찰은 2020년 스케일링 법칙 논문으로 정리됩니다."*(01:36~01:39)
- 두 방향의 결론: 병을 없앨 수 있다는 상상과, *"하지만 같은 선을 따라가면 반대쪽 결론도 나옵니다."*(01:56~01:58) 해설의 맺음: *"비밀을 끝까지 본 사람들은 그래서 위험하다는 것까지 봤습니다."*(10:44~10:46)

[[tech-bridge-altman-g20-economic-boom]]의 *설립 결정으로서의 스케일링 법칙* 과 나란히 놓인다 — 두 회사의 창업 서사가 같은 관찰에서 출발하고, 이 소스는 거기에 **같은 선이 위험의 근거이기도 하다** 는 읽기를 붙인다. ⚠️ Dario의 원음(01:01~01:23)은 무캡션.

## 2026-12-23 — 사람이 역할을 적어 둔 서브에이전트도 ([[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 프런트엔드 · 백엔드 · 디자이너 · PM으로 나눈 커스텀 서브에이전트를 두고 [[boris-cherny|Boris Cherny]]가 *"this has just been bitter lessons in in this way."*(07:57~07:59) 라고 한다. 대신 *"You just want to have Claude set up the agents it needs in the moment."*(08:03~08:06)
- 사람의 조직 지식을 구조로 박아 두는 방식이 모델이 직접 정하는 방식에 밀렸다는 쓰임이다. ⚠️ Sutton의 이름이나 에세이는 캡션에 나오지 않는다. → [[agent-topologies]](신규)

## 2026-12-24 — Claude Code 팀 자리에 걸린 액자 ([[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]: *"maybe after the scaling papers. or something, this is just the most important thing that anyone that's building on AI Today should be reading."*(00:41~00:47) 이번에는 내레이션이 글의 저자를 밝힌다: *"쓴 교훈은 AI 연구자 리치 서튼이 쓴 다섯 문단짜리 짧은 글입니다."*(00:53~00:58)
- 적용의 확장(내레이션): *"모델이 좋아지면 모델 둘레에 세운 발판까지 삼켜버린다고요."*(01:08~01:10) Sutton의 원래 대상은 연구 방법이고, 제품의 하네스로 넓힌 것은 Boris다.
- 어제 절에서 *Sutton의 이름은 캡션에 나오지 않는다* 고 적은 편과 같은 대담이다. → [[harness-pruning]]
