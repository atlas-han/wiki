---
title: "비용 대비 점수 프런티어 (Cost-vs-Score Frontier) — 모델 선택을 '왼쪽 위'로 읽기"
type: concept
category: theory
tags: [model-selection, benchmark, pareto-frontier, cost, evaluation, leverage, thinking-modes]
aliases: [cost vs score, 비용 대비 점수, Pareto frontier of cost and score, 비용-점수 그래프, leverage]
related: [true-cost-to-perfect-answer, model-mixing-economics, pareto-surfing, fixed-budget-alpha, inference-speed-as-capability, value-maxing, document-parsing-for-agents, taste-vs-judgment, demo-collaboration-gap, target-plus-floors]
first-seen: tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5
sources: [tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5, tech-bridge-lance-martin-old-prompts-make-claude-worse, tech-bridge-addy-osmani-which-claude-model, tech-bridge-gpt-6-2-astra-launch-day-reactions, tech-bridge-nick-saraev-gpt-6-3-astra-switch-now, tech-bridge-anthropic-hill-climbing-five-traps]
created: 2026-11-02
updated: 2026-12-22
---

# 비용 대비 점수 프런티어

**벤치마크 점수를 단독 순위가 아니라 작업당 비용(x)과 점수(y)의 2차원 위에 놓고, '왼쪽 위'(싸고 높음) 경계선에 있는 모델을 고르는 읽기 방식이다. 그러면 질문이 "누가 1등인가"에서 "최고점의 몇 %를 몇 분의 1 비용에 얻는가"로 바뀐다.** 이 위키에서는 [[nick-saraev|Nick Saraev]](추정)가 [[tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5]]에서 [[openai-terra|GPT-6.1 Terra]] 랜딩 페이지의 그래프를 시청자에게 풀어 주는 것으로 처음 나온다.

> *"what this is is cost versus score. It's basically the efficiency of a model per dollar to do the stuff that you're asking it to do."*(08:04~08:13) · *"anything in the top left-hand corner is cheaper and it scores higher."*(08:38~08:43)

## 읽는 법 (화자의 설명)

| 요소 | 내용 |
|---|---|
| x축 | 작업당 비용 — 이 그래프는 최대 $8(08:13~08:20) |
| y축 | 표준 벤치마크 점수 — Agents' Last Exam 35~65%(08:20~08:28, ⚠️ 표기 미확정) |
| 목표 | 왼쪽 위. *"GPT-6.1 Terra is basically leading what's called the Pareto frontier"*(08:55~09:00) |
| 모드 | 같은 모델의 사고 모드가 점 여러 개로 찍힌다 — *"there really isn't that big of a difference in cost between the lowest thinking mode and then the highest thinking mode."*(09:06~09:13) |
| 결론 단위 | 최고점 대비 비율 / 비용 비율 — *"90, I don't know, 7%[=97%] of performance for 1/9 or maybe 11% cost"*(10:04~10:12) |

같은 축을 뒤집은 변형도 있다: 사실 오류율 그래프는 y가 *"answers with any factual error"* 라 *"lower here is actually better."*(10:53~10:54) — 이때 목표는 왼쪽 아래다.

## 이 읽기가 만드는 결론 — "leverage"

> *"maybe you gain a couple percentage points of, you know, score, but at what cost, right? This is about a dollar and Opus 5.5 here is about nine."*(09:54~10:02) · *"That, ladies and gentlemen, is leverage."*(11:44~11:46)

최상단 모델([[claude-opus-5-5|Opus 5.5]])이 여전히 1등이어도, 몇 %p를 위해 9배를 내지 않는 선택이 *"a trade-off that a lot of people are willing to make"*(10:08~10:15)로 정당화된다. 같은 화자는 실사용 데모에서도 비용 배수를 기준선으로 쓴다 — *"definitely not 1/12 the quality"*(02:35~02:39), *"definitely not 12 times better"*(03:24~03:26).

## 이 읽기의 한계 — 같은 영상 안의 단서

- **벤치마크 자체의 가치**: *"the benchmarks themselves are not super valuable or important these days. It's virtually impossible to tell how a model really feels in your hands."*(07:43~07:51)
- **점수로 안 잡히는 품질**: 게임은 *"not really like quantitative, right? It's more like qualitative."*(04:50~04:55) — 그리고 그 게임에서는 비싼 쪽을 고른다(*"this is something that I would actually play"* 04:55~04:58). 상단의 작은 차이가 결정적인 작업에서는 frontier 읽기가 답을 주지 않는다 → [[taste-vs-judgment]]
- 하루 전 같은 화자도 반대 방향 단서를 달았다: *"the better you get at quality, the more even a slight percentage improvement makes to the end result."*([[tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5]] 09:52~10:00)

## 이 위키의 다른 페이지와

- [[true-cost-to-perfect-answer]]: x축이 *작업당* 비용이면 이 페이지의 단위(쓸 수 있는 답 하나당 비용)에 가깝다. 그러나 점수(y)가 평균 정확도라면 **합격률을 분모에 넣은 진짜 비용**은 따로 계산해야 한다 — 3%p 차이가 재실행 횟수로 증폭될 수 있다. ⚠️ 화자의 그래프가 어떻게 계산됐는지 미상.
- [[pareto-surfing]]: 같은 *Pareto frontier* 단어지만, 그쪽은 **파이프라인 부품을 바꿔 가며 frontier를 밀어내는 일**이고, 이쪽은 **공개된 점들 가운데서 고르는 일**이다.
- [[model-mixing-economics]]: frontier에서 *"most like 90th percentile applications"*(11:18~11:23)는 싼 모델, *"upper echelons of quality"*(11:28~11:35)는 비싼 모델 — 화자의 결론이 사실상 작업 등급별 혼합이다.
- [[document-parsing-for-agents]]: 좁은 도메인에서 *"at the Pareto frontier of cost and accuracy"* 를 주장한 벤더 진술이 이미 있다 — 같은 그림을 벤더가 자기 위치 주장에 쓴다.
- [[inference-speed-as-capability]]: 이 2차원 그림에는 **속도 축이 없다.** 같은 영상의 데모에서 Terra는 절반 시간에 끝났다(00:57~01:03) — 세 번째 축은 따로 본다.

## ⚠️ 유보

- 근거는 사용자 1인이 **출처를 밝히지 않은 그래프**(Terra 랜딩 페이지 — OpenAI 자료로 추정)를 눈대중으로 읽은 것이다. 벤더 그래프는 비교 대상 · 조건 선택이 벤더 몫이다.
- "$1 vs $9", *"95 to 97%"*, *"11%"* 는 화자 진술이고 위키가 확인하지 않았다.
- 페이지 하나로 일반화하기엔 소스가 하나다 — 이후 소스로 보강 필요.

## 노력 수준도 프런티어 위의 점이다 (2026-11-09 · [[tech-bridge-lance-martin-old-prompts-make-claude-worse]])

[[lance-martin|Lance Martin]] 워크숍 해설(⚠️ 벤더 2차 전달). 같은 모델의 노력 수준을 바꾸면 그래프 위의 점이 움직인다: *"커서 벤치에서 페이블 5.1 낮은 노력이가 페이블 5 높은 노력과 같은 성능을 3분의 1 비용으로 냈습니다."*(05:14~05:19) 고객센터 실험의 사다리(74.4% · 4.6센트 → 87.8% · 1.9센트 → 1센트)는 **왼쪽 위로 가는 경로**를 hill climbing으로 찾은 예다 → [[climbable-eval]] · [[model-mixing-economics]].

- ⚠️ 이 페이지의 첫 소스(Saraev)는 공개 그래프를 읽은 3자 진술, 이쪽은 벤더 자기 실험이다. 둘 다 1차 데이터는 위키에 없다.

## References

- [[tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5]] — first-seen
- [[openai-terra]] · [[claude-opus-5-5]] · [[nick-saraev]]
- 관련: [[true-cost-to-perfect-answer]] · [[pareto-surfing]] · [[model-mixing-economics]] · [[document-parsing-for-agents]] · [[inference-speed-as-capability]] · [[taste-vs-judgment]]

## 2026-11-13 — 벤더 가이드의 측정 절차 ([[tech-bridge-addy-osmani-which-claude-model]])

[[addy-osmani|Addy Osmani]] 모델 선택 가이드 해설(⚠️ 원 글 미열람)도 이 그래프로 끝난다: *"공개 벤치마크는 출발점일 뿐입니다."*(08:22~08:24) 실제 작업 · 통과 기준 → 후보 모델을 effort 두세 단계로 → 작업마다 비용 기록 → 점수와 지출 그래프 → 이긴 구성을 실제 트래픽 일부에 먼저. 설명란은 영상 속 그래프의 점과 일부 비용 막대가 *비율만 나타낸 예시* 라고 밝힌다. 사례 수치(Frontier Code 2.0 · Terminal-Bench 3.0 · SWE-bench Pro)는 [[true-cost-to-perfect-answer]] · [[reasoning-effort-levels]]에 있다.

## 2026-11-19 — 꼭대기에 있는데 "최악": 그래프가 재지 않는 것 ([[tech-bridge-gpt-6-2-astra-launch-day-reactions]])

GPT-6.2 [[openai-astra|Astra]] 발표 글의 그래프(해설 전달, 화면): *"세로가 점수, 가로가 비용인데 새 아스트라는 왼쪽 위 꼭대기에 있습니다."*(00:57~01:02) *"경쟁 모델인 클로드 페이블 5.2는 저 오른쪽 끝입니다."*(01:02~01:06) 해설의 말로 *숫자만 보면 흠잡을 데가 없다.* 그런데 같은 날 조기 접근자들은 *최악* · *사실상 못 쓴다* 고 썼다.

- **이 페이지의 유보에 붙는 사례다.** 프런티어 위의 자리는 *한 번의 과제를 얼마에 몇 점으로 끝냈는가* 를 말한다. 불만은 그 밖에서 나왔다 — 엉뚱한 질문에서 멈춤 · 알아듣기 어려운 설명 · 몇 주를 돌고도 제자리 · 결과물의 수렴(벨웨더). → [[demo-collaboration-gap]]
- **같은 벤더 안에서도** — Frontier Code에서 [[openai-sol|Sol]]은 Astra와 0.5점 차이인데 비용은 훨씬 낮다(비용 비는 ASR 판독 불가). Hacker News: *"아스트라가 솔보다 눈에 튀게 나은 작업을 아직 못 찾았다."*(07:58~08:00)[=띄게] 이 페이지의 *leverage* 읽기로는 Sol이 꼭짓점이다.
- 해설의 유보: *"미리 써 본 몇 사람의 경험이고 벤치마크 숫자가 틀렸다는 뜻도 아닙니다."*(08:34~08:37)
- ⚠️ 어느 벤치마크의 그래프인지 · 가로축이 토큰 단가인지 작업당 비용인지는 말하지 않는다. 해설이 전한 Astra의 가격($8 / $40)은 11-18에 적은 [[fable-5-2|Fable 5.2]]의 값과 같아서, 그렇다면 가로축의 차이는 **작업당 쓴 토큰** 에서 와야 한다(위키 추정).

## 2026-12-13 — *같은 일을 훨씬 싸게*: 갈아탈 이유가 점수가 아니라 가격표 ([[tech-bridge-nick-saraev-gpt-6-3-astra-switch-now]])

GPT-6.3 Astra 사용기 해설([[nick-saraev|Nick Saraev]], 원음 영어 인용 가능). 이 페이지의 축이 **추천의 근거 자체** 로 쓰인 사례다 — 사무 시험에서는 [[fable-5-2|Fable 5.2]]가 이겼다고 원음이 직접 말하는데도 결론은 *지금 갈아타라* 다.

- *"그럼 갈아타라는 진짜 이유는 뭘까요? 가격표입니다."*(01:24~01:26)
- *"사람들이 평소 많이 쓰는 중간 설정에서 문제 하나를 푸는데 오퍼스는 2달러 45센트, 제미나이는 1달러 90센트가 듭니다. 아스트라는 1달러 1센트입니다."*(01:29~01:39)
- *"점수는 아스트라가 조금 높은데 값은 열 배 넘게 차이 납니다."*(01:51~01:53)
- 원음(그래프 읽기): *"it scores approximately 50% on tasks for just 65 or 70 cents or so."*(02:00~02:03) *"it's capable of doing the same task at $2 that Fable 5.2 might cost you $50 for."*(02:12~02:16)
- 결론: *"그래서 돈이 되는 일에 AI를 쓴다면 지금 큰 덩어리를 맡겨 보라는 겁니다."*(02:24~02:29)

11-19 절의 *꼭대기에 있는데 최악* 이 그래프가 재지 않는 것(같이 일하기)을 말했다면, 이 편은 그래프만으로 결정을 내린다. ⚠️ *같은 점수를 내는 데 드는 값* 을 원음은 그래프에서 어림했고( / ), 내레이션은 코딩 시험 문제 하나의 값(.40 / .98)을 댄다 — 둘이 다르다. 한 리뷰어의 권고이고 사용 한도 세 배(유료 사용자)라는 조건도 함께 붙는다.

## 2026-12-22 — 프런티어 위를 내려가는 절차: 바닥선 위에서 노력 → 모델 순으로 ([[tech-bridge-anthropic-hill-climbing-five-traps]])

한국어 해설 + Anthropic 공식 영상의 영어 원음 발췌 아홉 곳(두 트랙 일치, 무캡션 없음 — 문장 끝 잘림 넷). 원본 영상 `rjI-Xieb9v8` · 블로그 글 미열람.

- 원음: *"Our test score is 85 and a four-point drop could be noise."*(07:22~07:25) *"Then we switch to a cheaper model. The score stays above 81, so we keep both. But lowering the effort again takes us below the floor, so we undo that change."*(07:35~07:44)
- 블로그 사례(내레이션): *"처음엔 오퍼스 4.8로 정확도 74.4%, 문의 한 건에 4.6센트가 들었습니다."*(07:50~07:57) *"프롬프트를 정리하고 오퍼스 5.5를 낮은 노력으로 돌리자 87.8%에 1.9센트."*(07:58~08:04) *"한 단계 아래 소네트로 내려도 정확도는 비슷했고 비용은 1센트."*(08:04~08:09)

모델 · 노력 수준 선택을 사람이 그래프에서 고르지 않고 **루프가 바닥선을 지키며 비용 축으로 내려가게** 한 사례다 → [[target-plus-floors]]. ⚠️ 위 2026-11-09 절의 같은 사례와 모델 이름이 갈린다(그쪽 *Opus 5.0(ASR)* · *Sonnet 5*).
