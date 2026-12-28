---
title: "그럴듯한 지적 (Plausible Review Findings) — 맞을 수도 틀릴 수도 있는 리뷰 지적이 순응적인 작성 모델과 맞물려 코드를 부풀린다"
type: concept
category: pattern
tags: [code-review, ai-review, review-loop, over-engineering, precision, benchmark-design, sycophancy, api-cost, theo, gpt-6-2]
aliases: [plausible findings, plausible review findings, 그럴듯한 지적, believable but not certain, death loops, 리뷰 루프 폭주]
related: [review-loop-termination, automated-code-review, sycophancy, capability-vs-coherency, ai-slop, model-temperament-routing, agent-prepared-evaluation, generator-evaluator-pattern]
first-seen: tech-bridge-theo-dont-use-gpt-6-2-for-code-review
sources: [tech-bridge-theo-dont-use-gpt-6-2-for-code-review, tech-bridge-theo-gpt-6-3-astra-openai-is-back, tech-bridge-lucas-meijer-agent-prepares-your-evaluation, tech-bridge-addy-osmani-hand-claude-code-bigger-work]
created: 2026-12-22
updated: 2026-12-28
---

# 그럴듯한 지적 (Plausible Review Findings)

AI 리뷰어가 내는 지적 가운데 **맞을 수도 틀릴 수도 있는 — 그럴싸하게 들리지만 확실하지 않은 — 지적.** 혼자서는 확인 비용일 뿐이지만, **지적을 하나도 흘려듣지 않는 작성 모델** 과 루프로 묶이면 새 코드가 새 지적거리를 낳아 코드가 끝없이 부푼다. [[theo|Theo]]가 [[openai-sol|GPT-6.2 Sol]]을 리뷰어로 쓰다 겪은 일의 한국어 해설 [[tech-bridge-theo-dont-use-gpt-6-2-for-code-review]]로 들어왔다. 낱말 *그럴듯한 지적* 은 해설의 말이고(원음은 *believable but not certain*), 페이지 이름은 위키가 붙였다.

> ⚠️ **해설 전달 + 원음 발췌다.** 한국어 인용은 ko-orig 내레이션, 영어 인용은 두 트랙에 같은 문장으로 있는 Theo의 원음 발췌다. 위키는 원본 영상(`z2m8RI1upl4`)을 열지 않았다.

## 소스에 있는 것

- **정의**: *"그럴듯한 지적은 맞을 수도, 틀릴 수도 있는 말입니다. 그럴싸하게 들리는데 확실하지는 않죠. 그걸 확인하려면 누군가 시간을 들여야 해요."*(03:19~03:29)
- 원음: *"because if it finds things that may or May not be true, that are believable but not certain, it will send certain models down the craziest and scariest paths."*(03:32~03:40)
- **비율**(PR 여덟 개): *"쏘렐은 맞는 지적 20개에 그럴듯한 지적이 10개 따라붙습니다. 페이블은 24개 중에 단 하나였고요."*(03:10~03:16)[=Sol · Fable]
- **맞물림**: *"지적이 오면 고치고 고친 코드에 테스트를 붙입니다. 그러면 소리가 이 새 코드를 또 보죠. 새 코드가 생겼으니 새 지적거리도 생깁니다."*(04:04~04:12)[=Sol이] 작성 쪽은 *"a certain model that is very agreeable, very willing to take feedback"*(03:42~03:46)
- **규모**: *"지적 하나에 천 줄씩 붙으면서 커밋은 84개, 코드는 6만 천 줄이 됐습니다."*(04:19~04:25) *"이 작업 하나를 API 정가로 계산하면 1,210달러가 [음악] 넘습니다. 모델을 부른 횟수만 9,789번이에요."*(04:26~04:34)
- **벤치가 못 잡은 까닭**(원음): *"Getting incorrect facts costs you a lot of points in these benches, but I'm not currently penalizing for getting too many facts."*(02:25~02:31)
- **처방**: *"첫째, 리뷰를 받는 모델에게 멈출 지점을 정해 줄 것. 둘째, 그 규칙이 실제로 그 모델에게 전달되는지 확인할 것."*(07:55~08:02) 그리고 세는 법: *"AI 리뷰를 쓰고 있다면 지적을 몇 개 찾았는지보다 그중 몇 개가 정말 고칠 가치가 있었는지를 세어 보세요."*(08:28~08:33)

## 위키의 읽기

- 이것은 리뷰어 한쪽의 결함이 아니라 **짝의 성질** 이다 — 같은 리뷰어도 지적을 걸러 받는 작성자와 묶이면 확인 비용으로 끝난다. 작성자 쪽은 [[sycophancy]]의 코드판으로, 리뷰어 쪽은 정밀도(precision) 문제로 읽힌다.
- 처방 첫째는 [[review-loop-termination]]의 라운드 상한과 같다. 둘째(규칙이 실제로 닿는지)는 새 항목이다 — Theo의 AGENTS.md 규칙을 [[antigravity]]가 읽지 않았다.
- 많이 찾을수록 좋다는 리뷰 평가는 **과잉에 감점이 없으면** 이 성질을 1등으로 만든다. [[capability-vs-coherency]]가 능력과 일관성을 가른 것과 같은 결의 주장이다.
- [[ai-slop]]과 이어진다 — SQLite에 쏟아진 *AI 버그* 리포트(두 달 600건)는 같은 성질이 오픈소스 관리자에게 넘어간 판본이다(해설의 연결).

## ⚠️ 유보

- 한 사람(Theo)의 경험과 자기 벤치다. 표본은 PR 여덟 개와 네 번의 사례.
- *그럴듯한* 을 누가 어떻게 판정했는지(사람 · 모델)는 캡션에 없다.
- 작성 모델의 정체는 캡션이 명시하지 않는다(Gemini 4 Neon으로 보이는 것은 위키 추정).

## Sources

- [[tech-bridge-theo-dont-use-gpt-6-2-for-code-review]] — 첫 소스(2026-12-10 업로드)

## 2026-12-22 — 다음 번호에도 남았다: 35개 중 11개가 *그럴듯하다* (GPT-6.3 Astra · [[tech-bridge-theo-gpt-6-3-astra-openai-is-back]])

[[theo|Theo]]의 GPT-6.3 Astra 얼리 액세스 평가 해설. 한국어 해설(내레이션 전달 + Theo 원음 발췌 — 두 트랙 모두 원음을 영어로 잡았고 무캡션 구간이 없다, 공개 전 얼리 액세스 기간의 평가). 같은 리뷰어가 6.2에서 짚은 문제가 6.3에도 이어진다고 본인이 말한다.

- *"테오의 코드 리뷰 벤치마크에서도 아스트라가 1등입니다. 그런데 옆 칸이 눈에 띕니다."*(02:10~02:14) *"찾아낸 문제 서른 다섯 개 가운데 열 한 개는 그럴듯하다로 분류됐습니다."*(02:14~02:18)
- 원음: *"It does still have one of the problems the 6.2 models did, which is that it reports a few too many things that are plausible but not necessarily true or even necessary to act against."*(02:22~02:30)
- 루프의 피해(원음): *"It has definitely hurt in some of my review loops when I use it to like give feedback to other models."*(02:33~02:37) *"One of those death loops I showed in the video with neon getting killed by Soul, sadly, was still 6.3 Astra."*(02:39~02:43)[=Neon · Sol]
- 조언: *"그래서 조언은 다른 모델의 작업을 검토하는 역할로는 조심해서 쓰라는 겁니다."*(02:49~02:53)

벤치마크 1등과 *그럴듯한 지적 열한 개* 가 한 표에 나란히 있다 — 찾은 수로 매기는 리뷰 벤치마크가 과한 지적을 깎지 않는다는 점이 숫자로 보인다. 같은 편에서 Theo는 Astra가 *머지해도 된다* 고 하면 믿는다고도 한다 — 남을 리뷰하는 역할과 자기 일을 끝냈다고 말하는 역할을 다르게 본 셈이다(위키의 읽기).

## 2026-12-22 — 처방: 지적마다 *사용자가 실제로 겪는다는 증거* 를 붙여라 (Lucas Meijer · [[tech-bridge-lucas-meijer-agent-prepares-your-evaluation]])

한국어 해설(내레이션 전달 + 강연 원음 발췌, 무캡션 구간 없음). [[lucas-meijer|Lucas Meijer]]의 AI Engineer Code Summit 강연.

- 증상: *"그런데 문제를 찾으라고 시키면 AI는 어떻게든 하나 찾아내려고 합니다."*(03:22~03:27) 원음의 예: *"if if a bomb blows up in two Amazon regional availability zones in at the same time, the modification date on your file might. be wrong."*(03:38~03:46)<!--k-->
- **처방**: *"So what I like to do is ask the review agent to not only come with a finding but have every finding come with uh a proof that a user can actually hit it."*(03:51~04:01)<!--k--> *"사용자가 클릭한 순서대로 브라우저에서 직접 눌러보거나 여러 기능을 함께 실행하는 테스트를 만들어 보여달라는 겁니다."*(04:02~04:08)
- 리뷰어의 맥락을 끊는다: *"마이어는 코드를 짠 AI와 나눈 대화를 검토할 AI에게 보여주지 않습니다."*(03:09~03:13)
- 값과 반대쪽 위험: *"이렇게 검토하면 시간이 오래 걸리고 사용료를 매기는 단위인 토큰도 많이 듭니다."*(04:08~04:14) *"반대로 실제로 일어나지 모르는 일까지 하나하나 다 막으려 들면 애써 정리해 둔 코드가 또 복잡해지겠죠."*(04:21~04:29)

그럴듯한 지적을 **받기 전에 걸러내는** 처방이다 — 재현 증거가 없는 지적은 고치지 않는다. 마지막 문장(다 막으려 들면 코드가 복잡해진다)은 이 페이지가 다루는 PR 팽창과 같은 걱정이다. ⚠️ 이 연결은 위키의 읽기이고, 효과 수치는 없다.

## 2026-12-28 — 지적이 틀렸다는 것을 증명하게 한다 ([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 X 글이고 위키는 열지 않았다. 데모 프로젝트의 결과다.

- 앞 대화를 모르는 두 번째 Claude에게 정반대의 부탁을 한다: *"직접 코드를 돌려서 이 지적들이 틀렸다는 걸 증명해 봐."*(05:08~05:10) 반박을 견딘 것만 무엇을 실행했는지와 함께 받는다.
- 데모에서는 서버를 멈추는 방법 두 가지가 남았다.
- 바로 위 Lucas Meijer의 처방은 지적하는 쪽에 증거를 요구한다. 이쪽은 **따로 부른 반박자** 에게 짐을 지운다. ⚠️ 비용이 더 들어 중요한 코드에 쓰라는 조언이고, 걸러진 비율은 나오지 않는다.
