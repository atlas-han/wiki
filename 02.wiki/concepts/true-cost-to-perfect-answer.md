---
title: 완벽한 답까지의 진짜 비용 (True Cost to a Perfect Answer)
type: concept
category: theory
tags: [token-economics, cost, reliability, expected-value, evaluation, token-roles, anthropic]
aliases: [진짜 비용, 예산 나누기 합격률, 기대 실행 횟수, 완료한 작업당 비용, cost per completed task, 작업당 비용]
related: [all-or-nothing-accuracy, fixed-budget-alpha, token-roles, trusted-throughput, overspending-underusing-loop, model-mixing-economics, verification-cost-asymmetry, compute-constrained-growth, token-minimization-trap, value-maxing, automatic-model-routing, reasoning-effort-levels, bring-your-own-subscription]
first-seen: tech-bridge-tokens-should-have-jobs
sources: [tech-bridge-tokens-should-have-jobs, tech-bridge-tokenmaxxing-to-valuemaxxing, tech-bridge-kimchi-cost-per-task-harness, tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5, tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5, tech-bridge-addy-osmani-which-claude-model, tech-bridge-theo-fable-vs-opus-when-to-use, tech-bridge-theo-gpt-6-3-astra-openai-is-back]
created: 2026-09-18
updated: 2026-12-22
---

# 완벽한 답까지의 진짜 비용

**에이전트의 비용은 한 번 돌리는 데 드는 토큰이 아니라, 쓸 수 있는 답 하나를 얻을 때까지 드는 토큰이다 — 실행당 예산 × 기대 실행 횟수(= 1 / 합격률).** [[angela-jiang|Angela Jiang]]·[[katelyn-lesse|Katelyn Lesse]]([[anthropic|Anthropic]])이 [[tech-bridge-tokens-should-have-jobs]]에서 제시했다.

> 만약 여러분이 완벽한 답을 얻으려고 노력하고 있고, 현실 세계에서 사업을 운영하고 있다면, **그 완벽한 답을 얻는 데 드는 비용**이 중요하다는 것입니다. (08:16~08:25)

## 계산

> 실행 전략을 사용하면 **약 40%의 확률로 완벽한 답**을 얻을 수 있습니다. **평균적으로 세 번 정도 실행**해야 할 것으로 예상되며 (…) **한 번의 실행에 60만 토큰을 사용한다면 대략 세 번** 실행해야 합니다. (…) **평균적으로 180만 개의 토큰**을 소모해야 할 것으로 예상됩니다. (08:29~08:58)

| 전략 | 실행당 예산 | 합격률 | 기대 횟수 | **진짜 비용** |
|---|---|---|---|---|
| 실행 | 600k | ~40% (42%) | ~3 | **1.8M** |
| 조언 · 채점 · 회고 | 600k | *(자막에 없음, 최대 75%)* | *(~1.3)* | *"약간의 차이"* · 조언·채점은 *"상당히 토큰 효율적"* |

> **이것이 바로 해당 에이전트가 해당 전략에 유용하게 사용되기 위해 해당 영역에서 실제로 발생한 비용**입니다. (09:05~09:09)

⚠️ 셋째 줄의 기대 횟수는 *75%* 를 넣은 위키의 계산이다 — **소스는 조언·채점·회고의 수치를 주지 않는다.**

## 왜 이 단위가 다른가

정확도 76 vs 89는 *"미미하다"*([[fixed-budget-alpha]]). 그런데 합격률이 분모에 들어가면 **정확도의 작은 차이가 비용의 큰 차이**가 된다 — 42%면 3회, 75%면 1.3회. 즉 **역할의 알파는 점수에서보다 비용에서 크게 보인다.** 이 계산이 성립하려면 [[all-or-nothing-accuracy|100%/실패 채점]]이 먼저 있어야 한다.

## 처방 — 최적화 대상에 따라 전략이 갈린다

> 어떤 기업들은 *"가장 중요한 것은 **토큰 효율성**"* (…) **조언 유형의 전략**을 (…) 다른 (…) **답변의 신뢰성**이 더 중요하다 (…) **완벽한 답변을 얻는 실행 비율을 극대화** (…) **채점이나 회고** 쪽에 (09:39~10:06)

| 최적화 대상 | 전략 |
|---|---|
| 토큰 효율 (같은 답을 가장 싸게) | **조언** |
| 신뢰성 (완벽한 답의 비율) | **채점 · 회고** |

⚠️ 이 처방의 근거 수치(조언·채점·회고의 합격률과 비용)는 자막에 없다.

## 이 위키에서의 자리

- **[[trusted-throughput]]·[[overspending-underusing-loop]]이 구매자 쪽에서 말한 것을 판매자가 계산식으로 인정했다** — *토큰은 산출물이지 결과가 아니다* → *비용은 토큰이 아니라 결과당 토큰이다*. [[jensen-huang]]의 *백만 토큰당 달러* 와 [[sam-altman]]의 *토큰은 어리석은 단위* 사이에서([[token-roles]]의 G20 절), 이 페이지는 **단위를 바꾸지 않고 분모를 바꾼다.**
- [[model-mixing-economics]]가 *계획은 무거운 모델, 실행은 싼 모델* 을 실행당 비용으로 정당화했는데, 이 단위로 재면 **싼 실행 모델의 합격률이 낮을 때 진짜 비용은 오히려 커질 수 있다** — 소스는 이 연결을 하지 않는다.
- [[verification-cost-asymmetry]] — 합격률을 알려면 검증이 있어야 하고, 검증이 실행만큼 비싸면 이 계산이 무의미해진다.

## 표시해 둔 것

> ⚠️ **재시도가 독립 시행이라는 가정**이 숨어 있다 — 같은 과제를 세 번 돌릴 때 실패가 상관되면(같은 함정에 세 번 빠지면) 기대 횟수는 3보다 크다. 소스는 다루지 않는다. ⚠️ **실패한 실행을 판정하는 비용**(검증 비용)이 식에 없다. ⚠️ 채점·회고는 실행 안에 이미 채점자·드리머의 토큰을 포함하므로 *600k 예산* 안에서 실행자 몫이 줄어드는데, 그 배분은 소스에 없다.

## References

- [[tech-bridge-tokens-should-have-jobs]] · [[angela-jiang]] · [[katelyn-lesse]] · [[anthropic]]
- 관련: [[all-or-nothing-accuracy]] · [[fixed-budget-alpha]] · [[token-roles]] · [[trusted-throughput]] · [[overspending-underusing-loop]] · [[model-mixing-economics]] · [[verification-cost-asymmetry]]

## 재작업이라는 두 번째 분모 (2026-09-24 · [[tech-bridge-tokenmaxxing-to-valuemaxxing]])

[[ibm|IBM Technology]] 계열 해설이 같은 단위 전환을 **입력 절감** 쪽에서 말한다 — *"[입력]에서 500 토큰을 절약할 수 있지만, 이제 디버깅 및 재작업 과정에서 5,000 토큰을 사용해야 합니다"*(04:04~04:10), *"비용[은] 사라지는 것이 아니라, 단지 이동하는 것뿐입니다"*(04:10~04:13).

이 페이지의 식(실행당 예산 × 기대 실행 횟수)으로 읽으면: 입력을 깎아 **실행당 예산**이 줄어도 합격률이 떨어지면 **기대 실행 횟수**(또는 재작업)가 커져 진짜 비용이 오른다. ⚠️ 이 연결은 위키의 해석이고, IBM 편의 500 → 5,000은 **가상 예시**다(이 페이지의 42%·1.8M은 측정). → [[token-minimization-trap]] · [[value-maxing]]

## 같은 단위로 모델을 비교하다 — 작업당 비용 (2026-10-09 · [[tech-bridge-kimchi-cost-per-task-harness]])

[[cast-ai|Cast AI]]의 Laura: *"On one side you see the cost per token. On the other side, you see the cost per task for the same task with the same quality. That is the important thing. Otherwise, you cannot compare Apple with Apple."*(03:07~03:23) — 이 페이지의 단위(쓸 수 있는 답 하나까지의 비용)를 **전략 비교**가 아니라 **모델 비교**에 쓴 첫 소스. 조건이 다르다: Anthropic 편은 **합격률**을 분모에 넣고, 이 편은 **같은 품질**을 전제로 건다(어떻게 품질을 맞췄는지는 미발화, 연구 미특정).

> ⚠️ 표의 핵심 값이 트랙 간에 갈린다 — Gemini 3 Flash 작업당 en-orig *"$75"* vs `en`·ko *"$705"*. 어느 쪽이냐에 따라 *"토큰 단가가 싼 모델이 작업당으론 비싸다"* 는 예시의 방향이 바뀐다.

## 2026-11-01 — 단가표의 "두 배"와 실패 두 번 ([[tech-bridge-nick-saraev-kimi-k3-1-vs-opus-5-5]])

[[nick-saraev|Nick Saraev]](추정)의 [[kimi|Kimi K3.1 Pro]] vs [[claude-opus-5-5|Opus 5.5]] 데모 비교는 이 페이지의 질문을 사용자 언어로 던진다: *"Opus 5.5 is double the cost. And so, the question is is it double the quality?"*(09:48~09:54)

- 이 페이지의 렌즈로 보면 **단가 × 재실행**이 빠져 있다. Opus는 8개 중 2개가 작동하지 않아 수정 요청이 필요했고(07:13~07:19), Kimi는 *"more consistent despite its lower quality"*(09:39~09:42) — 합격률이 다르면 단가 비율(×2)이 곧 작업당 비용 비율이 아니다.
- 화자의 반론은 반대 방향이다: *"the better you get at quality, the more even a slight percentage improvement makes to the end result."*(09:52~10:00) — 상단의 작은 품질 차이가 결과에 크게 작용한다면 두 배 단가가 정당화될 수 있다는 것.
- ⚠️ 실행은 **플랜**이었다(*"I didn't run these on API usage"* 10:05~10:07). 토큰 비용은 측정되지 않았고 가격은 화자 진술($2/$10, *"double"*)이다.

## 2026-11-02 — "95~97%를 11%에": 그래프의 작업당 비용 ([[tech-bridge-nick-saraev-gpt-6-1-terra-vs-opus-5-5]])

하루 뒤 같은 화자([[nick-saraev|Nick Saraev]] 추정)는 Kimi 편의 질문(*"is it double the quality?"*)에 **비용 대비 점수 그래프**로 답한다: [[openai-terra|Terra]]는 Agents' Last Exam에서 *"about a dollar"*, [[claude-opus-5-5|Opus 5.5]]는 *"about nine"*(10:00~10:02), 결론 *"about 95 to 97% of Claude Opus 5.5 at 11% of the cost."*(11:40~11:46)

- x축이 **작업당 비용**이라는 점에서 이 페이지의 단위에 한 걸음 가깝다(단가표 ×2 비교였던 Kimi 편보다).
- 그러나 y축이 평균 점수라면 **합격률 기반 기대 실행 횟수**는 여전히 빠져 있다 — 97%의 "성능"이 *쓸 수 있는 답의 비율* 인지 알 수 없다. 데모 쪽의 *"less than 8/12[=1/12] of the total kind of a dollar usage"*(01:16~01:21)는 수정 요청 없이 끝난 다섯 데모의 실사용 비용으로 보이지만 계산 근거는 미발화. ⚠️ 그래프는 출처 미표기(OpenAI 자료로 추정). → [[cost-vs-score-frontier]]

## 2026-11-13 — 벤더 가이드의 결론 문장 · 전부 low, 실패만 high ([[tech-bridge-addy-osmani-which-claude-model]])

[[addy-osmani|Addy Osmani]]의 Claude 모델 선택 가이드(해설)가 이 페이지의 단위를 **모델 선택의 최종 기준** 으로 쓴다: *"토큰 단가가 아니라 완료한 작업당 비용으로 고릅니다."*(08:54~08:57) ⚠️ 수치는 해설이 옮긴 원 글의 값이고 위키는 원 글을 열지 않았다.

| 사례(해설) | 단가로 보면 | 작업당으로 보면 |
|---|---|---|
| Frontier Code 2.0: Fable 5.2 high 45.3% vs Opus 5.5 max 45.5% | Fable이 토큰당 2배 | 점수 거의 같고 Fable 쪽 작업당 비용이 절반 정도 |
| Terminal-Bench 3.0: Fable 5.1 max 58.0% vs Opus 5.5 high 58.9% | — | Opus가 더 높고 토큰은 절반 |
| 검색 벤치마크 20문제 | — | 두 문제가 전체 지출의 43% — 가장 어려운 작업의 비용을 따로 볼 것 |

- ⭐ **계단식 재실행** — 결과를 자동으로 확인할 수 있으면 *"전부 로우로 돌리고 실패한 [음악] 작업만 하이로 다시 돌리는 것입니다."*(04:07~04:11) Opus 5.5에서 약 97% 통과 · 작업당 약 17센트 vs 전부 high 95.3% · 29센트. 이 페이지의 *예산 ÷ 합격률* 로 보면 low의 싼 예산에 합격률을 재실행으로 메우는 전략이다(위키의 읽기). 전제는 실패를 기계가 아는 것이다.
- 측정 절차: 실제 작업 · 통과 기준 → 후보 모델을 effort 두세 단계로 → 작업마다 비용 기록 → 점수 × 지출 그래프([[cost-vs-score-frontier]]) → 실제 트래픽 일부에 먼저. Claude Code에서는 `/model` 로 두 모델에 돌려 `/usage` 를 비교한다.
- 10-09 Kimchi 편 · 11-02 Saraev 편의 *작업당 비용* 이 실무자 측정이었다면, 이번엔 **모델을 파는 쪽의 가이드가 같은 단위를 권한다.** → [[reasoning-effort-levels]]

## 2026-11-16 — 작업당 비용은 과금 방식에 따라 뒤집힌다 ([[tech-bridge-theo-fable-vs-opus-when-to-use]])

이 페이지의 *Fable high가 Opus max와 점수는 같고 작업당 비용은 절반* 은 **API 가격 기준** 이다. [[theo|Theo]]가 자기 계정 3달 · 요청 110만 건으로 잰 **구독** 환산(해설 전달)은 반대다: 월 200달러 요금제로 Opus만 쓰면 API 값 약 14,600달러 치, Fable만 쓰면 3,000달러 치 — Fable은 주간 한도의 절반까지만 쓸 수 있다. *완료한 작업당 비용* 의 분모가 토큰 단가가 아니라 **한도** 일 때는 같은 비교가 Opus 쪽으로 기운다. ⚠️ 계정 하나의 측정, 요금 정책이 바뀌면 달라진다(해설). → [[bring-your-own-subscription]]

## 2026-12-22 — 토큰당 비싸도 일의 값은 절반: GPT-6.3 Astra로 잰 T3 Code 이슈 ([[tech-bridge-theo-gpt-6-3-astra-openai-is-back]])

[[theo|Theo]]의 GPT-6.3 Astra 평가 해설. 한국어 해설(내레이션 전달 + Theo 원음 발췌 — 두 트랙 모두 원음을 영어로 잡았고 무캡션 구간이 없다, 공개 전 얼리 액세스 기간의 평가).

- *"토큰 당 가격만 보면 싸지 않습니다. 그래서 태오는 실제 일로 쟀습니다."*(04:07~04:11)
- *"토큰 가격과 실제로 일을 시킬 때 드는 돈은 전혀 다르다는 게 태오의 오랜 주장입니다."*(04:14~04:18)
- *"자기 제품 T3 코드의 실제 이슈 몇 개를 아스트라, 제미나이 포 데온, 페이블, 오퍼스에게 똑같이 시켰습니다."*(04:18~04:26)[=T3 Code · Gemini 4 Neon]
- *"첫 시도 비용은 아스트라가 51달러 남짓으로 네온과 거의 같았고 페이블과 오퍼스는 그 두 배쯤 들었습니다. 토큰을 훨씬 적게 쓰기 때문입니다."*(04:34~04:42)
- 원음: *"It's not that it generates tokens super fast, it's just that through its efficiency and its desire to complete the task faster, it's able to get the work done way quicker."*(04:48~04:55)
- 피드백 라운드: *"다른 모델들의 피드백을 받아 다시 고치게 하자 오퍼스는 평균 점수가 오히려 떨어졌습니다."*(05:20~05:25)

이 페이지의 *완벽한 답까지의 비용* 에 **덜 돌아서 싸진다** 는 경우가 더해진다 — 큰 테스트 스위트를 언제 돌릴지 아는 *시간 비용의 감각* 이 원음의 설명이다. ⚠️ *"단 아직 공개 전이라 아스트라 비용은 이전 6.2 요금으로 계산한 추정치입니다."*(04:42~04:46)
