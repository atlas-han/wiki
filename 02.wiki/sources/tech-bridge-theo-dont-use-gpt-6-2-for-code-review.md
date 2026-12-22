---
title: "Tech Bridge — GPT-6.2를 코드 리뷰에 쓰지 마라 | Theo (한국어 해설): 581줄이 6만 줄로 · 6만 줄은 어디서 왔나 · 점수는 1등이었다 · 그럴듯한 지적 · 이틀, 1,210달러 · 한 번이 아니었다 · 오픈소스에도 같은 일이 · 멈추는 법"
type: source
tags: [theo, t3-code, gpt-6-2, openai-sol, openai-astra, fable-5-2, gemini-4, antigravity, code-review, plausible-findings, over-engineering, review-loop, benchmark-design, api-cost, sqlite, ai-bug-reports, agents-md, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=_JTbgYqbOiA
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Theo (t3.gg) 영상 *Stop Trusting GPT 6.2* `z2m8RI1upl4` (위키 미열람)
date-published: 2026-12-10
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — GPT-6.2를 코드 리뷰에 쓰지 마라 (Theo)

[[tech-bridge|Tech Bridge]]의 **8:36 한국어 해설, 공식 챕터 8.** [[theo|Theo]]가 [[openai-sol|GPT-6.2 Sol]]을 코드 리뷰어로 쓰다 겪은 일을 따라간다 — 581줄짜리 수정이 리뷰 루프를 돌며 6만 1천 줄 · 커밋 84개 · API 정가 1,210달러어치가 됐다. 범인은 코드를 짠 모델이 아니라 **맞을 수도 틀릴 수도 있는 지적을 끝없이 내는 리뷰어** 와 **지적을 하나도 흘려듣지 않는 작성 모델** 의 맞물림이다. 위키는 이 현상을 [[plausible-review-findings]](신규)로 정리했다. 이 채널의 Theo 편 가운데 **본인의 영어 원음이 캡션에 잡힌** 편이다(발췌 일곱 곳).

해설의 경고: *"GPT 6.2 솔을 코드 리뷰에 쓰지 마세요."*(00:00~00:02)[=Sol]

해설의 맺음: *"AI 리뷰를 쓰고 있다면 지적을 몇 개 찾았는지보다 그중 몇 개가 정말 고칠 가치가 있었는지를 세어 보세요."*(08:28~08:33)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션이고, `>>` 뒤 **Theo의 영어 원음 발췌 일곱 곳이 영어 그대로** 잡혀 있다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR + 같은 영어 원음 발췌** 다 — 내레이션 자리는 번역이고(*Theo says …* 3인칭), 발췌 자리는 ko-orig와 같은 영어 문장이다. **한국어 인용은 ko-orig, 영어 인용은 두 트랙에서 같은 문장으로 확인된 원음 발췌만** 썼다. ⚠️ 영상 포맷 목록을 받지 못해 오디오 트랙 구성은 자막 내용으로 판정했다.
>
> **무캡션 구간 없음**(`gaps.py` 4.5초 기준, 네 트랙 모두).
>
> ⚠️ **ASR 표기.** 원음 발췌의 *Soul* 은 설명란 · 해설의 **Sol** 이다(이 위키는 [[openai-sol]] 페이지에서 앞선 *Soul* 표기들과의 동일성을 추정으로 둔다). 내레이션은 같은 모델을 *솔 · 쏘렐 · 소레 · 소리 · 쏘* 로 적는다. 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`z2m8RI1upl4`) · SQLite 뉴스 페이지를 열지 않았다. 수치(581 · 61,000 · 37,000 · 18,000 · 84 · 1,210달러 · 9,789번 · 600건 등)는 해설 · 발췌가 옮긴 대로다.

## 1. 581줄이 6만 줄로 (00:00~00:31)

- 원음: *"I do like legitimately recommend you stop using Soul for reviews until there's a better Soul version."*(00:03~00:08)
- *"581줄로 시작한 코드 수정이 리뷰를 거치며 61,000줄이 됐거든요."*(00:13~00:16) *"범인은 코드를 짠 AI가 아니었습니다. 옆에서 검사하던 AI, 리뷰어였어요."*(00:18~00:22)

## 2. 6만 줄은 어디서 왔나 (00:31~01:40)

- *"테오는 T3 코드라는 AI 코딩 도구를 만듭니다."*(00:33~00:37)[=T3 Code]
- 원음: *"And here's one where it blew up a 500 line of code change to 61,000 lines. I have never seen over engineering this bad in my life."*(00:49~00:59) 같은 발췌의 앞 PR: *"Here's a PR that it blew up from around a thousand lines of code originally to 10,000 lines of code."*(00:44~00:49)
- 내역: *"먼저 37,000줄 남짓이 테스트 코드였어요. 커밋마다 200에서 400줄씩 거의 똑같은 테스트를 복사해 붙였다고 적혀 있습니다."*(01:01~01:09) *"실제 기능 코드도 18,000줄이 늘었습니다. 410줄이던 파일 하나는 5,000줄이 넘는 12배짜리가 됐고요."*(01:09~01:17)
- 과정: *"그 뒤로 리뷰가 한 바퀴 돌 때마다 이론상으로만 가능한 문제를 쫓아서 커밋마다 1,000에서 2,500줄씩 [음악] 붙었어요."*(01:23~01:29)
- 비유: *"반에 꼭 한 명 있는 선생님한테 숙제를 더 내달라고 계속 조르는 친구."*(01:33~01:37)

## 3. 점수는 1등이었다 (01:40~02:59)

- *"테오가 직접 만든 모델 평가표, 이벨 보드입니다. 다섯 가지 벤치마크를 합친 종합 점수예요."*(01:44~01:48)[=eval 보드] *"GPT 6.2 아스트라와 솔이 나란히 1, 2등, 바로 아래 페이벌 5.21은 [음악] 20점 넘게 벌어집니다."*(01:48~01:55)[=Astra · Sol · Fable 5.2(*5.21* 은 판독 미정)] → [[openai-astra]] · [[fable-5-2]]
- 값: *"같은 벤치를 쏘렐은 26달러, 오퍼스는 50달러, 페이블은 187달러가 들었어요."*(01:57~02:02)[=Sol · Opus · Fable]
- **결론**: *"점수는 지금껏 본 것 중 최고인데 막상 써보면 아주 불쾌하다. 그러니 내 벤치마크가 엉터리였다."*(02:08~02:12)
- **채점의 구멍**(원음): *"Getting incorrect facts costs you a lot of points in these benches, but I'm not currently penalizing for getting too many facts."*(02:25~02:31) *"62 Soul and Max made 171 citations compared to Fable 52's 78."*(02:39~02:42)[=6.2 Sol · Fable 5.2] *"Did it find two times more value? Having used these models directly, I can promise you they didn't."*(02:52~02:57)

## 4. 그럴듯한 지적 (02:59~04:26)

- *"많이 찾는 것보다 더 큰 문제는 그럴듯한 지적입니다."*(02:59~03:01) 실제 PR 여덟 개의 리뷰 결과: *"쏘렐은 맞는 지적 20개에 그럴듯한 지적이 10개 따라붙습니다. 페이블은 24개 중에 단 하나였고요."*(03:10~03:16)[=Sol · Fable]
- 정의: *"그럴듯한 지적은 맞을 수도, 틀릴 수도 있는 말입니다. 그럴싸하게 들리는데 확실하지는 않죠. 그걸 확인하려면 누군가 시간을 들여야 해요."*(03:19~03:29) → [[plausible-review-findings]]
- 원음: *"because if it finds things that may or May not be true, that are believable but not certain, it will send certain models down the craziest and scariest paths."*(03:32~03:40) 그 *certain model* 은 *"a certain model that is very agreeable, very willing to take feedback"*(03:42~03:46) — 웃음 뒤 *"Neon. It can get really bad."*(03:53) → [[gemini-4]](Gemini 4 Neon으로 보인다 — 위키 추정)
- **맞물림**: *"리뷰어 쏘렐은 확실하지 않은 것까지 지적하고 코드를 쓰는 포 테오는 받은 지적을 하나도 흘려듣지 않아요."*(03:59~04:04) ⚠️ *포 테오* 는 판독하지 못했다(더빙 *the coder Forte*). 원음의 *Neon* 과 뒤의 *제미나이의 시간* 으로 보아 작성 모델은 Gemini 쪽으로 보이나 정하지 않았다. *"지적이 오면 고치고 고친 코드에 테스트를 붙입니다. 그러면 소리가 이 새 코드를 또 보죠. 새 코드가 생겼으니 새 지적거리도 생깁니다."*(04:04~04:12)[=Sol이]
- 결과: *"지적 하나에 천 줄씩 붙으면서 커밋은 84개, 코드는 6만 천 줄이 됐습니다."*(04:19~04:25)

## 5. 이틀, 1,210달러 (04:26~05:10)

- *"이 작업 하나를 API 정가로 계산하면 1,210달러가 [음악] 넘습니다. 모델을 부른 횟수만 9,789번이에요."*(04:26~04:34) *"그중 400달러 남짓이 코드를 고친 내역 몫이고 나머지는 거의 다 소레 리뷰에서 나왔습니다."*(04:36~04:41)[=Sol의 리뷰]
- 원래 일: *"원래는 안티 그래비티라는 도구에서 대화가 가끔 멈추는 문제를 고치는 아주 단순한 수정이었습니다."*(04:41~04:47)[=Antigravity] → [[antigravity]]
- *"그런데 이 작업이 이틀 넘게 혼자 돌았어요. 다행히 태오는 구독료금제로 돌려서 이 돈을 실제로 내지는 않았습니다."*(04:49~04:55)[=Theo · 구독 요금제]
- AI 스스로의 권고: *"500줄짜리 버그 하나에 6만 줄을 합치지 말고 이 풀 리퀘스트는 닫자."*(05:05~05:07)

## 6. 한 번이 아니었다 (05:10~06:08)

- *"태오가 이런 일을 알아챈 건 이번이 벌써 네 번째였습니다."*(05:10~05:13)
- 다른 PR: *"다른 풀 리퀘스트는 천 줄쯤에서 시작해 만 줄 가까이 됐어요."*(05:13~05:17) *"테스트 파일 그리고 11개 언어의 번역 파일까지 건드렸어요."*(05:24~05:28) ⚠️ *40%" 3,800줄* 의 기호는 ASR 그대로다.
- 엣지 케이스: *"전부 대비하려 들면 끝이 없습니다."*(05:44)
- 원음: *"This is the one thing I've relied on open AI models for is to be a thorough reviewer that finds useful things. And now it's just sending my agents down death loops that make no sense at all."*(05:49~05:59)
- *"태와 함께 일하는 줄리어스도 6.2 모델을 완전히 내려놓고 리뷰는 이전 버전인 [음악] 6.1 솔로 돌아갔다고 합니다."*(06:01~06:07)[=Theo와 · Julius] ⚠️ Julius의 성 · 직함은 캡션에 없다.

## 7. 오픈소스에도 같은 일이 (06:08~07:07)

- SQLite: *"직전 버전까지는 모든 코드를 사람이 손으로 짰다고 해요. 그런데 그걸 바꿀 수밖에 없었답니다."*(06:16~06:20) *"AI가 만든 버그 리포트가 쏟아져서 따라잡으려면 에이전트의 도움을 받아야 했거든요."*(06:21~06:25)
- *"두 달 동안 들어온 버그 리포트가 600건이 넘습니다. 대부분은 사람 프로그래머라면 떠올릴 수 없는 이상한 것들, 이른바 AI 버그였어요."*(06:27~06:32) *"SQLite를 쓰는 데는 아무 영향이 없는 것들이죠."*(06:35~06:37)
- 예: *"마이너스 0과 플러스 0을 구분하지 못한다. 생성열을 4,000개쯤 줄줄이 엮으면 멈춘다. 서기 9,999년 12월에는 월말 날짜 계산이 비어서 나온다."*(06:38~06:47) → [[ai-slop]]
- 잇기: *"중요하지 않은 걸 붙잡고 늘어지는 게 이 모델의 버릇이라서요."*(06:54~06:56) *"관리자들의 시간을 잡아먹듯이 테오의 프로젝트에서는 제미나이의 시간과 토큰, 코드 줄수, 그리고 돈을 잡아먹고 있었던 겁니다."*(07:00~07:06)[=Gemini]

## 8. 멈추는 법 (07:07~08:36)

- 원음(만든 까닭): *"Making sure, if you're using models like Soul for review, that the model getting reviewed understands that it should stop at a point because Soul just loves to poke holes at shit that doesn't matter."*(07:20~07:31)
- **횟수 상한**: *"방법은 단순합니다. 리뷰를 반영하는 스케일의 몇 번까지만 [음악] 고친다는 횟수를 정해 두는 거예요."*(07:32~07:36) *"안 그러면 제 꼬리를 쫓는 강아지처럼 빙빙 돌기만 한다고요."*(07:38~07:41) → [[review-loop-termination]]
- **규칙이 닿지 않았다**: *"그런데 테오는 이 규칙을 에이전츠 MD 파일에 이미 적어둔 것 같다고 합니다. 문제는 안티그래비티가 공용 규칙 파일을 읽지 않아서 그 규칙이 제미나이에게 닿지 않았다는 거죠."*(07:43~07:52)[=AGENTS.md · Antigravity · Gemini]
- 정리 셋: *"첫째, 리뷰를 받는 모델에게 멈출 지점을 정해 줄 것. 둘째, 그 규칙이 실제로 그 모델에게 전달되는지 확인할 것."*(07:55~08:02) *"셋째, 테오의 권고대로 더 나은 버전이 나오기 전까지는 쏘를 리뷰에 쓰지 말 것."*(08:05~08:09)[=Sol을]
- 원음: *"I really hope the next releases from OpenAI clean some of this up because 62 is shaping up to be the worst models they've ever shipped."*(08:10~08:15)[=6.2]
- 맺음: *"581줄짜리 수정이 6만 줄이 된 건 리뷰어가 게으라서가 아니라 너무 부지런해서였습니다."*(08:22~08:27)[=게을러서]

## 위키의 읽기

- **고장은 한 모델이 아니라 짝에서 난다.** 확실하지 않은 것까지 지적하는 리뷰어 + 지적을 전부 받아들이는 작성자 → 새 코드가 새 지적거리를 만드는 양의 되먹임. [[review-loop-termination]]의 *루프는 스스로 멈추지 않는다* 의 가장 큰 수치 사례이고(581 → 61,000줄 · 커밋 84 · 이틀), 처방도 같다(횟수 상한). 작성자 쪽 기질은 [[sycophancy]]의 코드판으로 읽힌다 — *지적받았다고 바로 고치지 말 것* 의 반대 사례 ⚠️ 이 연결은 위키의 읽기다.
- **벤치마크가 *너무 많이* 를 벌하지 않았다.** 틀린 사실에는 감점이 있고 과잉에는 없으니 많이 지적하는 모델이 1등이 된다 — 받아쓰기 비유. 같은 채점의 [[capability-vs-coherency]](Theo, 11-24)가 *능력* 과 *일관성* 을 갈랐다면, 이 편은 리뷰의 **정밀도**(고칠 가치가 있는 지적의 비율)를 따로 세라고 한다.
- **규칙 파일이 실제로 닿는지** 가 둘째 처방이다 — Theo의 AGENTS.md 규칙을 [[antigravity]]가 읽지 않았다. 하네스마다 다른 규칙 파일 관행이 실패 지점이 된 사례다.
- SQLite의 *AI 버그* 600건은 [[ai-slop]]의 **입력 쪽** 판본이다 — 만드는 쪽이 아니라 보고하는 쪽의 과잉이 관리자 시간을 먹는다.

## ⚠️ 유보

- Theo 한 사람의 경험과 자기 벤치(eval 보드)다. PR 여덟 개 · 네 번의 사례가 표본이다.
- 작성 모델의 정체: 원음의 *Neon* · 내레이션의 *제미나이* 와 *포 테오*(판독 미정)로 보아 Gemini 쪽으로 보이나 캡션은 명시하지 않는다.
- *Soul* = Sol 은 설명란 · 해설 기준이고, 이 위키는 두 표기의 동일성을 [[openai-sol]]에서 추정으로 둔다.
- SQLite 수치(두 달 600건)와 *직전 버전까지 사람이 손으로* 는 해설이 옮긴 것이고 SQLite 뉴스 페이지는 열지 않았다.

## 등장 인물 · 조직 · 개념

- 인물: [[theo]] · Julius(Theo의 동료, 성 미상)
- 조직 · 제품: [[openai]] · [[openai-sol]] · [[openai-astra]] · [[fable-5-2]] · Opus · [[gemini-4]](Neon, 추정) · [[antigravity]] · T3 Code · SQLite
- 개념: [[plausible-review-findings]](신규) · [[review-loop-termination]] · [[automated-code-review]] · [[sycophancy]] · [[capability-vs-coherency]] · [[ai-slop]]

## References

- 영상: https://www.youtube.com/watch?v=_JTbgYqbOiA (raw: `01.raw/articles/2026-12-10_GPT-6.2를 코드 리뷰에 쓰지 마라 Theo.md`)
- 설명란 링크(위키 미열람): 원본 영상 Theo - t3.gg *Stop Trusting GPT 6.2* `z2m8RI1upl4` · SQLite 뉴스 sqlite.org/news.html
- [[tech-bridge]] · [[theo]] · [[plausible-review-findings]]
