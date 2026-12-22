---
title: "Tech Bridge — 우버 CTO가 직접 밝힌 AI 도입 지시가 실패한 이유 (한국어 해설): AI를 쓰라는 말이 통하지 않은 이유 · 재무 업무 15시간 → 30분 · 맥락 그래프 · 이틀 결정 규칙 · 상한이 아니라 구간 · 주 65,000건과 CI · 해커톤에서 나온 사내 비서 · 지역 버그를 재현하는 에이전트"
type: source
tags: [uber, praveen-neppalli-naga, boris-cherny, claude, cto-interview, ai-adoption, ai-first-engineers, functional-expert-pairing, capital-allocation, context-graph, tiger-team, two-day-decision, ai-spend-tiers, ai-budget, model-routing, code-review-eval, prompt-caching, ci-scaling, agentic-diffs, hackathon, internal-ai-assistant, bug-reproduction, minion, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=u8VJuh-IGgE
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Praveen Neppalli Naga(Uber CTO) 인터뷰 *Running agents across Uber · Claude*, 진행 Boris Cherny `H7RaHot-U7s` (위키 미열람)
date-published: 2026-12-20
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 우버 CTO가 직접 밝힌 AI 도입 지시가 실패한 이유 (Praveen Neppalli Naga)

[[tech-bridge|Tech Bridge]]의 **9:27 한국어 해설, 공식 챕터 9.** [[uber|Uber]] CTO [[praveen-neppalli-naga|Praveen Neppalli Naga]](신규)가 [[boris-cherny|Boris Cherny]]가 진행한 인터뷰 *Running agents across Uber*(설명란 표기)에서 한 말을 따라간다. 줄기는 첫 문장과 끝 문장이 같다 — *AI를 쓰라* 는 지시는 통하지 않았고, 효과를 본 것은 **매주 오래 걸리는 일 하나를 그 일을 가장 잘 아는 사람과 끝까지 고쳐 본 경험** 이었다. 그 사이에 맥락 그래프, 이틀 결정 규칙, 사용료 구간, 모델 라우팅, 사람 규모로 지은 CI, 해커톤에서 나온 사내 비서, 지역 버그를 재현하고 고치는 에이전트가 사례로 나온다.

해설의 첫 문장: *"우버에서 직원들에게 AI를 쓰라고 시켰더니 효과가 없었습니다."*(00:00~00:02)

해설의 맺음: *"효과를 보여준 건 매주 오래 걸리는 일 하나를 골라서 그 일을 제일 잘하는 사람과 함께 끝까지 고쳐본 경험이었습니다."*(09:08~09:14)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션 + **인터뷰 영어 원음** 이다. `en-orig`는 내레이션 자리에서 영어 더빙의 ASR이다(인용하지 않음). **한국어 인용은 ko-orig 내레이션, 영어 인용은 ko-orig의 원음 자리다.**
>
> ⭐ **원음이 캡션에 있다.** 발췌 여덟 곳(약 3분 — 영상의 32%)이 영어 그대로 잡혔고 무캡션 구간이 없다. 영어 인용은 CTO 본인의 말로 판정했다(첫 조각은 진행자의 말이 섞였을 수 있다).
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. 판독하지 못한 원음 조각 둘은 raw에 적었다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 인터뷰(`H7RaHot-U7s`)를 열지 않았다. 수치는 원음 또는 내레이션이 옮긴 대로이고 대조하지 않았다.

## 1. AI를 쓰라는 말이 통하지 않은 이유 (00:00~00:24)

- *"우버에서 직원들에게 AI를 쓰라고 시켰더니 효과가 없었습니다."*(00:00~00:02)
- 원음: *"It doesn't work because people are confused."*(00:08~00:10) ⚠️ 앞 조각 *You guys need out of AI. I mean, what do you mean by that?* 은 말이 빠져 있고 화자가 섞였을 수 있다.
- 내레이션의 질문: *"메일 한 통을 대신 써달라고 하면 될까요? 아니면 매주 금요일마다 야근하게 만드는 그 일부터 손대야 할까요?"*(00:15~00:23)

## 2. 15시간 걸리던 재무 업무를 30분으로 (00:24~01:42)

- 일: *"우버는 매주 각 도시의 돈을 얼마나 배정할지 정합니다. 재무팀이 맡은 일인데요."*(00:24~00:29) *"이 일을 맡은 사람 옆에 우버는 개발자를 앉혔습니다."*(00:29~00:31)
- **원음 — AI-first 엔지니어와 실무 전문가의 짝**: *"We deployed few AI first engineers, where we're going to pair up this engineer with the functional expert"*(00:35~00:42) *"how does capital allocation happens across cities every week."*(00:44~00:49) *"What used to be like 15 hours, they were able to automate to get done in a matter of like 30 minutes."*(00:55~01:01) → [[agent-org-adoption]]
- **해설의 한정**: *"30분 만에 끝난 건 두 사람이 함께 바꿔본 그 일이에요. 우버 재무팀의 모든 업무를 이 시간에 끝냈다는 얘기는 아닙니다."*(01:03~01:09) *"우버는 이렇게 서너 가지 일을 추려서 실험했습니다."*(01:09~01:11) *"인터뷰 당시엔 이 방식을 매주 실무에 쓰고 다른 팀으로 넓힐 방법을 찾고 있었고요."*(01:13~01:18)
- *"어디서 시간이 새는지는 매주 그 일을 하는 사람이 제일 잘합니다."*(01:38~01:40)[=잘 압니다]

## 3. 맥락 그래프 — 위치 정보가 요금과 배차로 (01:42~02:55)

- 신입사원 비유: *"첫 출근한 신입사원에게 지난달 보고서를 고쳐달라고 해보세요. 어느 폴더에 있는지,"*(01:49~01:53) *"같은 이름의 파일 중 뭐가 최종본인지 묻겠죠."*(01:53~01:55)
- **원음**: *"It has to go figure out where the data is and do a lot of work. But then we realized we'll build a contextual graph where it can give enough information and interestingly that helped a lot."*(02:00~02:10) *"It's able to do it really fast with less tokens and get the results faster for us."*(02:11~02:14) *"But then we're starting to realize that graph is becoming our core entity."*(02:14~02:18)
- 내레이션의 풀이: *"우버에 쌓이는 데이터 가운데 양이 가장 많은 건 GPS로 파악한 위치 정보라고 합니다."*(02:20~02:24) *"이 지도 정보로 지금 요금을 얼마로 매길지, 어떤 차를 손님과 연결할지도 정합니다."*(02:33~02:39) *"이렇게 어떤 정보가 어디서 나와서 어느 일에 쓰이는지 관계를 선으로 이어 놓은 게 방금 들으신 맥락 그래프입니다."*(02:39~02:47) ⚠️ *관계를 선으로 이어 놓은 것* 은 해설의 풀이이고, 그래프의 실제 구성은 원음에 없다. → [[company-brain]]

## 4. 의견이 갈리면 이튿날 CTO에게 (02:55~03:55)

- *"우버가 제품 하나를 만들려는데 네 조직이 함께 움직여야 했어요."*(03:03~03:06) *"누가 어디까지 결정해도 되는지가 문제였죠."*(03:07~03:09)
- **원음 — 이틀 결정 규칙**: *"And we set up a it's called a tiger team, whatever team, like put them in the war room"*(03:10~03:15) *"clearly gave guidelines of two-day decision framework where if you're stuck with a decision, second day you need to come to me directly. I'll make the decision for you."*(03:16~03:24) *"But after one month, they finished the product, they built the product. They were so excited."*(03:28~03:33)
- 해설의 한정: *"이틀이라는 기한이 붙은 건 제품 완성이 아니라 결정입니다."*(03:34~03:36) *"한 달 뒤 제품이 나오자 다른 팀에서도 저 방식으로 일해 보고 싶다는 사람들이 나타났답니다."*(03:41~03:46) ⚠️ 무슨 제품이었는지는 캡션에 없다.
- *"우버의 기술 책임자 프라빈 나가는 엔지니어들이 자기 손으로 뭔가를 만들어서 내놓을 때 사기가 오른다고 설명합니다."*(03:48~03:54)

## 5. AI 사용료에 상한선을 두지 않은 이유 (03:55~05:16)

- **4월 예산 소진 — 이번엔 인터뷰에서**: *"우버가 4월에 예산을 다 써버렸다는 얘기가 인터뷰에서 나옵니다."*(03:59~04:01) *"개발자가 코드 편집기 안에서 AI의 도움을 받는 정도를 생각했어요."*(04:05~04:07) *"맡겨 놓으면 에이전트가 스스로 계획을 세우고 여러 번 작업하죠. 거기에 드는 비용은 애초에 계산에 넣지 않았다는 겁니다."*(04:10~04:16) → [[uber]]
- **구간이지 상한이 아니다 — 원음**: *"we said spend tiers but people have misunderstood as spend caps. Like there's no cap, it's tiers."*(04:24~04:31) *"Because we just wanted to see who's spending what and if they're spending a lot, we just want to understand what they're doing."*(04:31~04:37) *"maybe we should learn from you"*(04:38~04:40) → [[overspending-underusing-loop]]
- **모델 라우팅**: *"우버는 새 모델들이 나올 때마다 코드 검토 실력을 비교할 수 있도록 시험 문제를 마련했습니다."*(04:49~04:53) *"이렇게 일에 맞춰 모델을 고르는 걸 모델 라우팅이라고 합니다."*(04:57~05:01) → [[automatic-model-routing]]
- **캐시와 읽을 양**: *"여기에 한 번 처리한 내용을 저장해 뒀다가 다시 쓰고 AI가 한꺼번에 읽을 자료의 양도 조절했습니다."*(05:03~05:07) *"사용량은 계속 늘었는데 지출은 어느 정도 안정됐다고 해요."*(05:09~05:12) *"얼마를 아꼈는지 구체적인 액수까지 밝히진 않았습니다."*(05:13~05:15)

## 6. 매주 코드 변경안 6만 5천 건이 몰리는 곳 (05:16~06:34)

- **진행자의 숫자**: *"진행자인 보리스 처니가 인터뷰에서 꺼낸 숫자가 있습니다."*(05:17~05:20)[=Boris Cherny] *"일주일에 코드 변경한 65,000건."*(05:22)[=변경안] *"그 중 90%를 AI가 검토한다고 하는데요."*(05:25~05:28) → [[boris-cherny]]
- 해설의 한정: *"AI가 코드를 그만큼 썼다거나 혼자서 출시를 승인했다는 뜻은 아닙니다."*(05:28~05:32)
- **원음 — 사람 규모로 지은 인프라**: *"We have spent last 10 years building the infrastructure how the CI systems, how we deploy all these things based on our human volume of devs"*(05:39~05:50) *"it's not going to scale for the volume of agentic diffs that's going to follow."*(05:54~05:58)
- 내레이션의 비유: *"택배 상자를 아무리 빨리 포장해도 출고 전에 무게를 재는 저울이 하나면 그 상자가 줄줄이 쌓이겠죠."*(05:59~06:04) *"여기서 문제가 생길 때마다 사람을 불러서 해결한다면 AI가 수정안을 빠르게 보낼수록 사람 손이 더 많이 필요해지겠죠."*(06:15~06:22) *"그래서 나가는 변경안을 안전하게 서비스에 반영하는 과정에서 가장 많이 막힌다고 했어요."*(06:29~06:33)[=Naga는(추정)] → [[verification-bottleneck]]

## 7. 인도 해커톤에서 시작한 사내 AI 비서 (06:34~07:30)

- **원음**: *"I put my best couple of engineers on this to help coach and bring them along."*(06:50~06:54) *"A Lot of engineers at the lowest level, they came to limelight in this."*(06:57~07:00) *"We built our own AI assistant that uses the context graph and all the infrastructure we built, which is really helping non-engineering community also."*(07:04~07:13) *"That was actually built by some engineers in a hackathon in in India."*(07:14~07:16) *"now that's our biggest AI assistant in the company."*(07:18~07:21)
- 내레이션의 연결: *"정보가 어디에 쓰이는지 연결해 놓은 그 그래프를 사내 비서도 활용하게 된 겁니다."*(07:25~07:29) ⚠️ 비서의 이름은 캡션에 없다.

## 8. 다른 지역에서만 생기는 버그를 고치는 법 (07:30~08:39)

- 문제: *"실제로 우버 앱은 지역에 따라 화면이 다릅니다. 그만큼 오류가 생길 수 있는 조합도 많아지고요."*(07:38~07:42) *"신고를 받은 샌프란시스코의 개발자가 눌러보니 멀쩡한 거예요."*(07:47~07:49) *"이걸 버그를 재현한다고 합니다. 우버가 오랫동안 애를 먹었던 일입니다."*(07:53~07:58)
- **원음 — 재현 에이전트와 Minion**: *"And now we have an agent for it where it's able to capture all the data when the bug was filed"*(07:59~08:05) *"and being able to quickly reproduce and really understand it."*(08:10~08:12) *"And then they built a tool called Minion, which is our our agent which does the coding and planning and stuff, which is automatically able to go fix that bug and then send the diff to an engineer."*(08:12~08:23) ⚠️ 이 재현 에이전트가 이 위키의 [[debug-assist|Debug Assist]](10-09 소스)와 같은 것인지는 캡션에 없다. *Minion* 은 Stripe의 같은 이름 에이전트와 다른 Uber 사내 도구다.
- 해설의 정리: *"이제는 오류가 났을 때의 기록으로 그 상황을 재현하고 나서 코드를 어떻게 고치면 좋을지 수정안까지 받아볼 수 있습니다."*(08:32~08:38)

## 9. 내일부터 바꿀 일 하나 (08:39~09:27)

- *"두 경우 모두 다음 사람이 일을 시작하려면 뭐가 필요한지부터 살폈습니다."*(08:42~08:46)
- CTO의 조언(내레이션): *"자기 분야를 깊이 아는 만큼 그 지식을 살려 일하는 방식을 바꿔보라는 겁니다."*(08:51~08:56) ⚠️ 원음은 캡션에 없다 — 이 자리는 내레이션뿐이다.
- 맺음: *"우버에서 AI를 쓰라는 지시가 통하지 않은 건 그 말만 들어서는 내일을 어떻게 바꿀지 알 수 없었기 때문입니다."*(09:00~09:06)

## 위키의 읽기

- **도입의 단위가 *도구* 가 아니라 *일 하나* 다.** 지시(*AI를 쓰라*)는 사람들을 헷갈리게 했고, 효과는 매주 반복되는 무거운 일 하나에 엔지니어와 실무 전문가를 짝지은 데서 나왔다. [[agent-org-adoption]]의 도입 문제들에 *누가 함께 앉는가* 라는 처방이 붙는다. ⚠️ 이 묶음은 해설의 짜임을 따른 위키의 읽기다.
- **맥락 그래프** 가 *core entity* 가 되어 간다는 CTO의 말은, 같은 *context graph* 라는 말을 두고 [[lauren-tan|Lauren Tan]]이 *정교한 게 필요 없다* 고 반론한 [[company-brain]]의 10-10 절과 맞선다. 여기서는 토큰과 시간을 줄인 실무 근거(원음)가 붙어 있다.
- **4월 예산 소진** 은 이 위키에 벤더 발표 둘(10-12)과 헤드라인(10-17)으로만 들어와 있었다. 이번엔 **Uber CTO 인터뷰에서 나온 이야기** 로 전해진다 — 단 그 대목은 내레이션이고, 원음으로 잡힌 것은 *spend tiers not caps* 다.
- **병목이 리뷰에서 배포로** — 90%를 AI가 검토해도, 사람 규모로 10년간 지은 CI와 배포가 *agentic diffs* 의 양을 견디지 못한다는 말은 [[verification-bottleneck]]의 병목을 한 단계 뒤(통합 · 배포)로 옮긴다.

## ⚠️ 유보

- 수치(15시간 → 30분 · 65,000건 · 90%)는 각각 한 업무 · 진행자의 말이다. 해설 스스로 재무팀 전체가 아니라고 한정한다.
- 이틀 결정 규칙이 만든 제품, 사내 AI 비서의 이름, 재현 에이전트의 이름은 캡션에 없다.
- 절약 액수는 밝히지 않았다고 내레이션이 말한다.

## 등장 인물 · 조직 · 개념

- 인물: [[praveen-neppalli-naga]](신규) · [[boris-cherny]](진행)
- 조직 · 제품: [[uber]] · Minion(Uber 사내 코딩 에이전트) · Claude(인터뷰 채널)
- 개념: [[agent-org-adoption]] · [[company-brain]] · [[overspending-underusing-loop]] · [[automatic-model-routing]] · [[verification-bottleneck]] · [[debug-assist]]

## References

- 영상: https://www.youtube.com/watch?v=u8VJuh-IGgE (raw: `01.raw/articles/2026-12-20_우버 CTO가 직접 밝힌 AI 도입 지시가 실패한 이유.md`)
- 설명란 링크(위키 미열람): 원본 인터뷰 *Running agents across Uber · Claude* `H7RaHot-U7s`
- [[tech-bridge]] · [[uber]] · [[praveen-neppalli-naga]] · [[boris-cherny]]
