---
title: "Tech Bridge — OpenAI가 돌아왔다 | Theo (한국어 해설): GPT-6.3 Astra 얼리 액세스 평가 · 프롬프트로 만든 3D 게임 · 벤치마크 전승과 '그럴듯한' 지적 · 기본 모델이 되다 · 토큰 가격과 실제 일의 값 · 며칠 걸릴 엔진 이식을 한 시간에 · 아직 못 하는 것 · 가장 믿는 모델"
type: source
tags: [theo, gpt-6-3-astra, openai, codex, early-access, model-evaluation, code-review, plausible-findings, model-trust, cost-per-task, game-engine-port, unity, godot, gemini-4-neon, fable, opus, sol, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=mPhtb36-s_U
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Theo - t3.gg, holy sh*t, they're back `yvVo3eq0UKE` (위키 미열람)
date-published: 2026-12-12
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — OpenAI가 돌아왔다 (Theo, GPT-6.3 Astra)

[[tech-bridge|Tech Bridge]]의 **8:32 한국어 해설, 공식 챕터 8.** [[theo|Theo]]가 공개 전 얼리 액세스로 써 본 **GPT-6.3 Astra**([[openai-astra]]) 평가 영상 *holy sh*t, they're back* 을 따라간다. 한 달 전 GPT-6.2 Astra 출시 날 *싫어하는 이유* 를 말했던 같은 리뷰어가 이번엔 **"가장 믿는 모델"** 이라고 부른다. 해설은 세 줄로 정리한다 — 같은 일을 절반 시간에 비슷하거나 적은 값으로, 손 많이 가던 일이 프롬프트 몇 줄로, 그러나 남의 작업 리뷰와 끝까지 버티는 일은 아직 조심. 이 편은 **원음 발췌가 영어 그대로 캡션에 남은** 드문 회차다.

해설의 질문: *"정말 그 정도일까요? 그리고 지금 쓰는 모델을 바꿔야 할 만큼일까요?"*(00:19~00:24)

Theo의 결론(원음): *"This is a great release and it puts OpenAi not just in second place again but back in first."*(08:16~08:20)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션이고, 원음 발췌 아홉 자리를 **영어 그대로** 적었다. `en-orig`는 내레이션 자리에서는 영어 더빙의 ASR(인용하지 않음), 발췌 자리에서는 같은 영어 원음이다. **영어 인용은 en-orig, 한국어 인용은 ko-orig** 에서 했고, 영어 발췌는 두 트랙을 대조했다(낱말 몇 개만 다름). ⚠️ 영상 포맷 목록을 받지 못해 오디오 트랙 구성은 info.json으로 확인하지 못했다.
>
> ⭐ **무캡션 구간이 없다.** 원음 발췌가 모두 글자로 남아 있어 Theo 본인의 문장을 인용할 수 있다.
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. 판독하지 못한 자리(*위키드 엔진* · *Grock 47* · *fish flop*)는 그렇다고 적었다.
>
> ⚠️ **해설이고 2차 전달이며, 얼리 액세스 기간의 평가다.** 위키는 원본 영상(`yvVo3eq0UKE`)을 열지 않았다. 수치는 Theo 본인의 측정을 내레이션이 옮긴 것이다.

## 1. 훅 (00:00~00:30)

- *"오픈AI가 돌아왔습니다. 개발자 유튜버 테오가 GPT 6.3 아스트라를 먼저 써보고 내린 결론입니다."*(00:00~00:06)[=Theo · GPT-6.3 Astra] → [[theo]] · [[openai-astra]]
- 원음: *"The only thing I think OpenAI got wrong here is the name. This shouldn't be 6.3 Astra. This should be GPT-7."*(00:07~00:14)
- *"자기가 만든 벤치마크 다섯 개에서 이 모델은 처음으로 전부 1등을 했습니다."*(00:15~00:19)

## 2. 프롬프트로 만든 게임 (00:30~02:01)

- *"지금 보시는 건 브라우저에서 돌아가는 3차원 수중 타워 게임인데요. 맥북에서 초당 60 프레임으로 돌아갑니다."*(00:31~00:38) *"테오 말로는 끝까지 깨는데 두 시간은 넘게 걸리는 분량입니다."*(00:38~00:43)
- *"그런데 도입부 대부분은 프롬프트 한 번으로 나왔습니다."*(00:43~00:46) *"테오는 모델이 예전보다 3차원 데이터를 훨씬 많이 배운 것 같다고 추측합니다."*(00:46~00:51)
- 후속 요청: *"동굴로 더 깊이 들어가게 해 줘. 밝은 구름 줄이고 더 다양하게. 조금 더 무섭게. HDR 조명도 손 봐 줘."*(00:55~01:01)
- 원음: *"I gave it a vague idea of the things I liked and what I wanted it to make, and it made something unbelievable because now the models are good enough to do this."*(01:14~01:23) *"Like do you guys understand how crazy it is that I'm discovering things in my own game that I just prompted into existence?"*(01:24~01:30)
- 7월과의 비교(원음): *"Just in July, the model still had not figured out. What I meant when I said 3D Subnautica style."*(01:48~01:53) ⚠️ 바로 앞 *"This was Grock 47."*(01:45) 의 모델 이름과 *fish flop builds* 는 판독 미정.

## 3. 벤치마크 전승, 그런데 (02:01~02:58)

- *"이전 벤치마크는 6.2 시리즈가 이미 휩쓸어서 테오는 리뷰할 풀 리퀘스트를 바꾸는 식으로 벤치를 새로 손봤습니다."*(02:02~02:08)
- **그럴듯하다 열한 개**: *"테오의 코드 리뷰 벤치마크에서도 아스트라가 1등입니다. 그런데 옆 칸이 눈에 띕니다."*(02:10~02:14) *"찾아낸 문제 서른 다섯 개 가운데 열 한 개는 그럴듯하다로 분류됐습니다."*(02:14~02:18) → [[plausible-review-findings]]
- 원음: *"It does still have one of the problems the 6.2 models did, which is that it reports a few too many things that are plausible but not necessarily true or even necessary to act against."*(02:22~02:30) *"It has definitely hurt in some of my review loops when I use it to like give feedback to other models."*(02:33~02:37) *"One of those death loops I showed in the video with neon getting killed by Soul, sadly, was still 6.3 Astra."*(02:39~02:43)[=Neon · Sol]
- 조언: *"그래서 조언은 다른 모델의 작업을 검토하는 역할로는 조심해서 쓰라는 겁니다. 그런데 테오는 바로 이어서 자기는 그렇게 쓰지 않는다고 말합니다."*(02:49~02:56)

## 4. 기본 모델이 되다 (02:58~04:06)

- **스레드 그래프**: *"써보기 전 닷세 동안 테오가 고른 코덱스 스레드는 0개였습니다. 써본 뒤 닷세 동안은 새 코덱스 스레드 145개 가운데 130개에서 아스트라를 골랐습니다."*(03:00~03:08)[=닷새 · Codex] → [[codex]]
- *"공개 뒤에는 자기 스레드의 90% 이상을 이 모델로 쓰겠다고 했고 기본 모델도 아예 바꿨습니다."*(03:11~03:16)
- Claude에서 좋아하던 점: *"클로드 모델에서 좋아하던 점도 이제 이 모델이 한다고 합니다. 글을 잘 쓰고 피드백을 주면 쓰는 방식을 바로 바꾸고 앞뒤 맥락을 훨씬 잘 이해한다는 겁니다."*(03:16~03:26)
- 독립성: *"얼리 액세스를 받긴 했지만 오픈에이아이가 말을 막은 건 없다고도 강조합니다. 6.2 때는 대놓고 오픈했으니까요."*(03:26~03:33)
- **디자인**: *"아이콘, 그래픽, SVG, 3차원 표현은 세 대가 바뀐 수준이라고 말합니다."*(03:39~03:44)[=세대가] *"얼리 액세스 동안은 이 모델이 쓴 코드를 배포할 수 없어서 만든 화면을 캡처해 다른 모델에게 참고로 줬다고 합니다."*(03:44~03:50)
- 버릇: *"하나, 둘, 셋으로 나누는 구성을 자주 되풀이해서 모두가 이 모델로 디자인하면 조금 다듬어진 새 슬롭이 될 수도 있다고 걱정합니다."*(03:53~04:02) *"그래도 그 틀에서 벗어나라고 하면 어렵지 않게 바꾼다고 합니다."*(04:03~04:05) → [[ai-slop]]

## 5. 비싼 모델일까 (04:06~05:29)

- *"토큰 당 가격만 보면 싸지 않습니다. 그래서 태오는 실제 일로 쟀습니다."*(04:07~04:11)
- **오랜 주장**: *"토큰 가격과 실제로 일을 시킬 때 드는 돈은 전혀 다르다는 게 태오의 오랜 주장입니다."*(04:14~04:18) → [[true-cost-to-perfect-answer]]
- 실험: *"자기 제품 T3 코드의 실제 이슈 몇 개를 아스트라, 제미나이 포 데온, 페이블, 오퍼스에게 똑같이 시켰습니다."*(04:18~04:26)[=T3 Code · Gemini 4 Neon · Fable · Opus] → [[gemini-4]] · [[fable-5-2]] · [[claude-opus-5-5]] ⚠️ Fable · Opus의 버전 번호는 캡션에 없다 — 위키가 최신 페이지에 연결했다.
- **시간**: *"전부 끝내는데 아스트라는 한 시간 27분, 그다음으로 빠른 오퍼스는 두 시간 59분이었습니다."*(04:27~04:32)
- **값**: *"첫 시도 비용은 아스트라가 51달러 남짓으로 네온과 거의 같았고 페이블과 오퍼스는 그 두 배쯤 들었습니다. 토큰을 훨씬 적게 쓰기 때문입니다."*(04:34~04:42) ⚠️ *"단 아직 공개 전이라 아스트라 비용은 이전 6.2 요금으로 계산한 추정치입니다."*(04:42~04:46)
- 원음: *"It's not that it generates tokens super fast, it's just that through its efficiency and its desire to complete the task faster, it's able to get the work done way quicker."*(04:48~04:55) *"understanding what time cost comes with the things that it runs. It knows that when it runs a huge test suite, that it's going to take some time"*(05:06~05:12)
- 피드백 라운드: *"다른 모델들의 피드백을 받아 다시 고치게 하자 오퍼스는 평균 점수가 오히려 떨어졌습니다."*(05:20~05:25) *"아스트라, 네온, 페이블은 대체로 올랐습니다."*(05:25~05:28)

## 6. 며칠 걸릴 일을 한 시간에 (05:29~06:49)

- **엔진 이식**: *"앞에서 본 게임을 언리얼, 고도, 유니티, 그리고 위키드 엔진으로 옮겨달라고 한 겁니다."*(05:32~05:36)[=Unreal · Godot · Unity] ⚠️ *위키드 엔진* 은 판독 미정. *"오후 3시 23분에 시작했는데 한 시간도 안 돼 완전히 새 엔진으로 옮겨 놓았습니다."*(05:36~05:42)
- 원음: *"I didn't think this would be possible."*(05:48) *"It was able to do the Godot port even faster. Took around 40 minutes for that one."*(05:53~05:57)
- *"대충 만든 데모라고 해도 코드가 수만 줄이고 물리와 조명, 물 표현까지 들어간 게임입니다."*(05:59~06:03) *"태오는 보통 며칠 걸리고 빠지는 것도 많은 일인데 해보니 꽤 탄탄했다고 말합니다."*(06:03~06:09)
- Unity: *"한 시간 37분 만에 돌아가는 빌드가 나왔고 고치는 시간보다 유니티 컴파일이 더 오래 걸릴 정도였다고 합니다."*(06:14~06:19)
- 원음: *"Game dev is dead. How how did we get here so fast?"*(06:34~06:36)

## 7. 아직 못 하는 것 (06:49~07:13)

- **벨 문제**: *"태오가 벨 문제라고 부르는 건데 자꾸 종을 집어넣습니다."*(06:39~06:41) *"환경에 어울리는 탈것 12개를 만들라고 했더니 그중 하나가 종이었다고 합니다."*(06:41~06:48)
- **성능 작업은 남겨 둔다**: *"태오는 자기 코드 베이스를 절반으로 줄이라는 목표를 줬습니다. 아스트라는 10%도 못 지우고 멈췄고 네오는 35%까지 지웠습니다."*(06:53~07:03)[=Neon] *"벤치마크 하나를 끝까지 물고 늘어지는 끈기는 아직 네오가 낫다는 겁니다."*(07:04~07:06)
- *"긴 작업에서 조금 흔들린다는 점도 태오가 직접 짚었습니다."*(07:09~07:11)

## 8. 그래도 믿는 이유 (07:13~08:32)

- *"그런데도 태오는 아스트라가 더 좋은 모델이라고 말합니다. 믿을 수 있어서입니다."*(07:13~07:17)
- **믿음의 감**: *"태오는 새 모델을 오래 쓰다 보면 그 모델의 말과 행동을 믿어도 되는지 감이 생긴다고 말합니다."*(07:17~07:24) *"이전 육점이 아스트라와 솔은 끝내 믿지 못했고 오퍼스는 그 기준을 넘었고 페이블은 반쯤, 네오는 꼼꼼해서 믿을 만했다고 합니다."*(07:24~07:34)[=이전 6.2 Astra와 Sol] → [[agent-trust-curve]] · [[openai-sol]]
- 원음: *"Astra is my new most trusted model. This is the one that if it says the code is ready to merge, I trust it and I merge."*(07:35~07:40) *"But if it says you're good to go, it is very unlikely you're not, as long as you've had at least one other model take a quick look for some of those bigger, hairier changes."*(07:47~07:54) → [[review-model-inversion]]
- *"실제로 지난 며칠 동안 아스트라가 괜찮다고 해서 그대로 머지한 코드가 셀 수 없이 많다고 합니다."*(07:55~07:59)
- **정리 셋**: *"같은 일을 절반 시간에 비슷하거나 더 적은 값에 끝냅니다."*(08:01~08:06) *"게임과 손이 많이 가던 일이 프롬프트 몇 줄로 줄었습니다."*(08:06~08:09) *"그리고 남의 작업 리뷰나 끝까지 버티는 일은 아직 조심해야 합니다."*(08:09~08:14)
- 덧붙임: *"다만 공개 전 얼리 액세스로 찍은 영상이라 사용량 한도가 어떨지는 아직 모른다고 덧붙였습니다."*(08:24~08:30)

## 위키의 읽기

- **같은 편 안의 긴장 하나**: 리뷰어로는 조심하라(*plausible but not necessarily true* — 35개 중 11개)면서, 머지해도 된다는 말은 믿는다(*if it says the code is ready to merge, I trust it and I merge*). 두 말은 다른 역할이다 — **남의 코드에 지적을 많이 다는 것** 과 **자기 코드가 다 됐다고 말하는 것**. Theo도 후자에 *at least one other model take a quick look* 이라는 조건을 붙인다. → [[plausible-review-findings]] · [[review-model-inversion]] ⚠️ 두 역할로 가른 것은 위키의 읽기다.
- **믿음은 측정이 아니라 사용 기간에서 온다** 는 Theo의 기준(*오래 쓰다 보면 … 감이 생긴다*)은 벤치마크 전승과 별개의 축이다. 모델마다 점수를 매기듯 말하지만(Opus 넘음 · Fable 반쯤 · Neon 믿을 만함 · 6.2 Astra와 Sol 못 믿음) 근거는 경험이다. → [[agent-trust-curve]] · [[capability-vs-coherency]](열흘 전 Theo가 Neon에 붙였던 *일관성* 의 축과 같은 쪽)
- **토큰 가격 ≠ 일의 값** — 토큰당 비싸도 토큰을 적게 써서 첫 시도 값이 Neon과 같고 Fable · Opus의 절반이라는 것이 이 편의 비용 논지다. 테스트 스위트를 돌리는 시간 비용을 안다는 원음은 *빠른 토큰* 이 아니라 *덜 돌기* 로 빨라진다는 설명이다. → [[true-cost-to-perfect-answer]] ⚠️ 51달러는 6.2 요금 기준 추정이다.
- 한 달 전([[tech-bridge-gpt-6-2-astra-launch-day-reactions]]) 같은 리뷰어의 *싫어하는 이유* 와 정반대 평가가 같은 계열 다음 번호에서 나왔다. 그 사이에 바뀐 것을 이 편은 모델 쪽에서 찾는다(3차원 데이터 · 효율 · 시간 감각).

## ⚠️ 유보

- 얼리 액세스 기간의 한 리뷰어 평가다. 사용량 한도는 모른다고 본인이 밝혔다. 비용은 이전 요금 기준 추정이다.
- 벤치마크 다섯 개와 코드 리뷰 벤치마크의 구성, *그럴듯하다* 분류의 기준은 캡션에 없다.
- 판독 미정 넷(*위키드 엔진* · *Grock 47* · *fish flop* · *다시 만들겠습니다*)은 raw에 적었다.
- 엔진 이식 결과물의 품질은 Theo의 말(*꽤 탄탄했다*)뿐이다.

## 등장 인물 · 조직 · 개념

- 인물: [[theo]]
- 조직 · 제품: [[openai]] · [[openai-astra]](GPT-6.3 Astra) · [[openai-sol]] · [[codex]] · [[gemini-4]](Neon) · [[fable-5-2]] · [[claude-opus-5-5]] · T3 Code · Unreal · Godot · Unity
- 개념: [[plausible-review-findings]] · [[agent-trust-curve]] · [[true-cost-to-perfect-answer]] · [[review-model-inversion]] · [[capability-vs-coherency]] · [[ai-slop]]

## References

- 영상: https://www.youtube.com/watch?v=mPhtb36-s_U (raw: `01.raw/articles/2026-12-12_OpenAI가 돌아왔다 Theo.md`)
- 설명란 링크(위키 미열람): 원본 영상 *holy sh*t, they're back | Theo - t3.gg* `yvVo3eq0UKE`
- [[tech-bridge]] · [[theo]] · [[openai-astra]] · [[tech-bridge-gpt-6-2-astra-launch-day-reactions]] · [[tech-bridge-theo-gemini-4-neon-capability-vs-coherency]]
