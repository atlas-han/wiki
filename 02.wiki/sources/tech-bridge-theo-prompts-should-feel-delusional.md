---
title: "Tech Bridge — AI에게 시키는 일은 조금 미쳐 보여야 한다 | Theo (한국어 해설): 미쳐 보이는 프롬프트 · 테스트 대청소 · AI가 스스로 확인할 수 있게 · 데이터 85% 줄이기 · 같은 문제, 세 AI의 결과 · 3만 6천 줄은 버렸다 · AI는 왜 스스로 과감해지지 않나 · 미쳤지만 멀쩡한 이유"
type: source
tags: [theo, t3-code, lauren-tan, delusional-prompts, ambitious-prompts, verification, measurement, eval-set, test-cleanup, payload-reduction, typescript-to-rust, gemini, fable, opus, exploratory-pr, reference-implementation, slop-as-evidence, training-data-lag, boil-the-ocean, reversibility, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=YA9hj4VxQaM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Theo - t3.gg *Your prompts should feel delusional* `DkNUoPbqdQ4` (위키 미열람)
date-published: 2026-12-13
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — AI에게 시키는 일은 조금 미쳐 보여야 한다 (Theo)

[[tech-bridge|Tech Bridge]]의 **8:30 한국어 해설, 공식 챕터 10.** T3 Code를 만드는 [[theo|Theo]]의 영상 *Your prompts should feel delusional* 을 따라간다. 출발은 [[lauren-tan|Lauren Tan]]의 트윗 한 줄 — *프롬프트는 조금 미쳐 보여야 한다.* Theo는 자기 실제 작업(테스트 정리 · 데이터 줄이기 · 로딩 시간 줄이기)으로 **말도 안 되는 일을 시켜도 되는 조건** 을 보여 준다: 되돌릴 수 있는 곳부터, AI가 스스로 잴 잣대를 주고, 거대한 결과물은 버리지 말고 작게 다시 뽑는 증거로 쓴다. 위키는 이 묶음을 [[delusional-prompts]](신규)로 세웠다.

해설의 질문: *"그럼 내가 AI에게 시키는 일은 너무 작은 걸까요? 크게 시키면 쓰레기 코드만 쌓이지 않을까요?"*(00:16~00:21)

해설의 답: *"답부터 말하면 됩니다."*(00:21~00:23) *"조건만 갖추면요."*(00:24)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션 + **Theo의 영어 원음 발췌** 다. `en-orig`는 내레이션 자리에서 영어 더빙의 ASR이다(인용하지 않음). **한국어 인용은 ko-orig 내레이션, 영어 인용은 ko-orig의 원음 자리다.**
>
> ⭐ **원음이 캡션에 있다.** 발췌 아홉 곳(약 3분 21초 — 영상의 39%)이 영어 그대로 잡혔고 무캡션 구간이 없다. 이 위키의 최근 Tech Bridge 소스들(원음 0)과 다르다. 영어 인용은 Theo 본인의 말이다 — 단 07:11~07:37은 **AI가 써 준 진단서를 Theo가 읽는 것** 으로 보여 따로 표시했다.
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. *구글의 네오* 는 Gemini 계열인 것만 확인되고 정확한 모델 이름은 정하지 않았다(raw 참조).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`DkNUoPbqdQ4`) · T3 Code PR 두 건(#22557 · #24899) · Lauren Tan의 트윗을 열지 않았다. 수치는 내레이션이 옮긴 대로이고 대조하지 않았다.

## 1. 훅: 조금 미쳐 보이는 프롬프트 (00:00~00:22)

- 첫머리: *"AI에게 시키는 일은 조금 미쳐 보여야 한다."*(00:00~00:02)
- Theo 원음: *"I want to encourage you guys to try and make your agents do things that shouldn't be possible."*(00:04~00:08)
- *"실제로 한 AI는 다른 AI들이 포기한 일을 12시간 붙잡고 86%를 해냈습니다."*(00:10~00:15)

## 2. 미쳐 보이는 프롬프트 (00:22~01:14)

- **출발 — Lauren Tan의 트윗**: *"시작은 그록봇을 만든 개발자 로렌탄의 트윗 한 줄이었습니다. 프롬프트는 조금 미쳐 보여야 한다."*(00:26~00:31)[=Lauren Tan] → [[lauren-tan]]
- **예시 넷**: *"이 앱을 100배 빠르게."*(00:34~00:36) *"코드 절반을 지우되 아무것도 깨뜨리지 말 것. 지금까지 고친 버그를 전부 테스트로 만들 것. 코드의 숨은 규칙을 모두 찾아 증명하거나 반례를 찾을 것."*(00:37~00:46)
- *"사람 팀이라면 몇 달은 걸릴 일들이죠. 동료에게 이렇게 말하면 농담으로 들을 겁니다."*(00:48~00:52) *"그런데 AI 코딩 도구 T3 코드를 만드는 개발자 태오는 이걸 진지하게 매일 하고 있다고 말합니다."*(00:52~00:59)[=T3 Code · Theo]
- **미친 정도 7.5**: *"태오는 AI에게 자기 프롬프트 기록을 다 읽히고 얼마나 미쳤는지 점수를 매겨달라고 했습니다."*(01:01~01:08) *"결과는 10점 만점에 7.5. 자정이 넘으면 9.2까지 올라갔습니다."*(01:08~01:13)

## 3. 쉬운 것부터: 테스트 대청소 (01:14~02:06)

- 문제: *"태오의 저장소에는 테스트가 너무 많았습니다. 느리고 이유 없이 자꾸 실패했죠."*(01:15~01:20)
- **지시**: *"쓸모없는 테스트를 전부 찾아 지워라."*(01:22~01:24) *"절반은 지울 수 있을 거다. PR이 준비되기 전엔 돌아오지 마라."*(01:24~01:28)
- **결과**: *"두 시간이 채 안 돼 PR이 올라왔습니다."*(01:28~01:31) *"26,000개 가운데 만 천 개."*(01:32) *"코드로는 25만 줄이 넘게 지워졌죠."*(01:34) ⚠️ 설명란은 PR #22557을 링크한다. 위키는 열지 않았다.
- **왜 여기서 시작했나 — 원음**: *"I chose this as a starting example because I think it really showcases the level of delusion that you can get to"*(01:37~01:42) *"none of these things will affect users."*(01:46~01:48) *"And if you do something like this and it causes problems, you can revert, learn."*(01:55~01:57) ⚠️ 그 앞 문장은 ko-orig *lean more in* / en-orig *learn more* 로 갈린다.
- 내레이션의 비유: *"배울 때 넘어져도 괜찮은 공터에서 타는 것과 같습니다. 크게 시키되 되돌릴 수 있는 곳에서 먼저요."*(02:00~02:04) → [[action-reversibility]]

## 4. 조건 하나: AI가 스스로 확인할 수 있게 (02:06~03:24)

- **원음**: *"it's really important that you have your project set up so that your agents have everything they need to verify the work."*(02:09~02:13) *"That's where a lot of people leave their agents. They give them a few helpful like commands they can run, and that's about it."*(02:30~02:35) *"If you really want your agent to be able to do this type of delusional work, they need to have all the tools and capabilities necessary to actually test the work"*(02:35~02:43)
- 내레이션의 비유: *"눈을 가리고 요리하는 요리사를 떠올려 보세요. 레시피를 다 알아도 맛을 못 보면 간이 맞는지 모릅니다."*(02:45~02:49) *"코드를 쓴 다음 직접 돌려보고 눌러보고 결과를 확인할 수 있어야 끝까지 갑니다."*(02:51~02:57) → [[verifiable-goals]] · [[agent-verification-skill]]
- **무엇을 줄지 모르면 AI에게 묻는다**: *"태오는 AI에게 직접 물어보라고 합니다. 내 작업을 확인하려면 뭐가 더 필요하냐고요."*(03:01~03:06)
- **엉뚱한 대화를 시험 문제로**: *"AI가 엉뚱한 짓을 한 대화를 모아두는 겁니다. 그리고 비슷한 실수를 기록 전체에서 더 찾게 하죠."*(03:08~03:12) *"이걸 시험 문제로 바꿔두면 고칠 때마다 같은 실수를 또 하는지 채점할 수 있습니다."*(03:15~03:19) *"이런 문제집을 이벨 평가 세트라고 부릅니다."*(03:19~03:22)[=eval] → [[production-trace-eval-flywheel]]

## 5. 더 과감하게: 데이터 85% 줄이기 (03:24~04:09)

- **지시**: *"휴대폰에서 대화방 하나를 열 때 받는 데이터를 80% 줄이라고 시킨 거죠."*(03:27~03:29) *"300킬로바이트면 충분하다. 될 때까지 계속 고쳐라. 여기까지가 지시였습니다."*(03:32~03:36)
- **결과**: *"한 시간 반 뒤 결과가 나왔습니다."*(03:36~03:39) *"실제 대화방 일곱 개로 재보니 가장 무거운 방은 3메가에서 300킬로바이트 아래로 내려왔고 전체로는 85%가 줄었습니다."*(03:39~03:45) ⚠️ 지시는 80%, 결과는 85% — 내레이션 그대로. 설명란은 PR #24899를 링크한다(위키 미열람).
- **비결은 잣대**: *"여기서도 비결은 잣대였습니다. 태오는 실제 대화 데이터를 그대로 복사해 와서 AI라 바꿀 때마다 직접 재볼 수 있게 해두었습니다."*(03:48~03:55)[=AI가]
- **TypeScript 검사기 → Rust**: *"타입스크립트 검사기를 어스로 옮기는 일도 같았습니다."*(03:55~03:59)[=Rust로] *"크기는 절반, 속도는 경쟁자보다 빠르게 될 때까지 멈추지 말라고 했죠."*(03:59~04:03) *"결과물은 기존 고 버전 크기의 1/3 남짓까지 줄었다고 합니다."*(04:03~04:08)[=Go 버전] → [[rust]]

## 6. 같은 문제, 세 AI의 결과 (04:09~05:03)

- 과제: *"태오는 휴대폰 앱의 대화방을 다시 열 때 걸리는 시간을 절반으로 줄이고 싶었습니다."*(04:11~04:15)
- **세 결과**: *"오퍼스는 8%에서 멈췄습니다. 페이블은 30%에서 더는 불가능하다고 했고요."*(04:15~04:20)[=Opus · Fable] *"그런데 구글의 네오는 12시간을 일하고 86%를 줄여 왔습니다."*(04:20~04:25) ⚠️ *네오* 는 판독 미정 — Gemini 계열(아래 원음 *Gemini wrote*)인 것만 확인된다. 세 모델의 버전은 캡션에 없다. → [[gemini-4]] · [[fable-5-2]]
- **왜 달랐나 — Fable의 답**: *"태오가 페이블에게 직접 물었습니다. 넌 안 된다고 했잖아. 네오는 어떻게 한 거야?"*(04:28~04:33) *"나는 앱을 처음 켤 때만 잰다."*(04:35~04:38) *"당신이 불평한 건 잠들었다 다시 열 때였는데 그건 젤 장치조차 안 만들었다."*(04:39~04:43)[=잴 장치]
- 내레이션의 비유: *"키 크는 약을 시험하면서 몸무게만 잰 셈입니다."*(04:43~04:45) *"엉뚱한 걸 재고 있었으니 아무리 애써도 목표에 닿을 수 없었죠."*(04:45~04:49)
- **원음 — 재는 법부터**: *"And I often start these types of delusional explorations with finding a way to measure the thing, because the agent will gladly work indefinitely on crazy things as long as there's some end goal that it can validate against."*(04:51~05:02) → [[verifiable-goals]]

## 7. 3만 6천 줄은 버렸다 (05:03~06:22)

- *"그런데 네오가 만든 PR은 무려 36,000줄이었습니다."*(05:04~05:06) *"태오는 이걸 머지하지 않을 거라고 말합니다."*(05:08~05:10)
- **원음 — 탐색용 PR**: *"Because the PR was exploratory. It was to see what could be done. And now I have a reference point that I can throw other agents at."*(05:11~05:19) *"I can take a gigantic pile of code that Gemini wrote that proves it's possible"*(05:19~05:23) *"In this case, I brought it to Fable and said that the PR has some insane wins, but the rest is a bit big."*(05:26~05:31) *"Can we get the biggest wins into simpler, smaller PRs somehow?"*(05:32~05:35)
- **결과**: *"한 시간 뒤 페이블이 내놓은 PR은 300줄 남짓."*(05:36~05:38) *"크기는 100분 1인데 안드로이드에서 4초 넘던 로딩이 1.5초 아래로 줄었습니다."*(05:38~05:42)[=100분의 1]
- 내레이션의 비유 — 금광: *"먼저 흙을 산더미처럼 퍼 올립니다. 그다음 체로 걸러 금만 골라내는 거죠."*(05:45~05:49) *"AI가 만든 커다란 결과물은 흑더미입니다. 버리는 게 아니라 금이 어디 있는지 알려 주는 증거로 쓰는 겁니다."*(05:52~05:58)[=흙더미]
- **원음 — 슬롭의 쓸모**: *"simply proving to your agents that it is possible to get the wins you're looking for helps steer them. towards the place that you want to end up long term."*(06:05~06:13) *"It's only useless if you don't have the right systems to get value out of it."*(06:18~06:21) → [[ai-slop]] · [[delusional-prompts]]

## 8. AI는 왜 스스로 과감해지지 않을까 (06:22~07:03)

- *"태오는 AI가 배운 세상이 이미 옛날이라고 말합니다."*(06:25~06:28)
- **원음**: *"your agents probably don't know just how far they can go because let's be real, the data they're trained on is from a world before most of this was possible."*(06:31~06:39) *"These types of crazy rewrites just didn't make sense when a team had to maintain them. Now that agents can maintain them overnight, things are quite different."*(06:39~06:47)
- **그래서 프롬프트에 넣는 말**: *"그래서 타우는 프롬프트에 일부러 이런 말을 넣습니다. 더 과감하게. 우리만의 걸 만들 수 있다. 바다를 끓이는 걸 두려워하지 마라."*(06:48~06:54)[=Theo] *"바다를 끓인다는 건 무모할 만큼 큰 일을 벌린다는 영어 관용구입니다."*(06:56~06:58)[=벌인다는] *"여기서는 모험해도 된다는 신호가 되는 거죠."*(07:00~07:03)

## 9. 미쳤지만 멀쩡한 이유 (07:03~07:50)

- *"AI의 진단서에는 10점이 아니라 7.5인 이유도 적혀 있었습니다."*(07:05~07:09)
- **원음 — Theo가 읽는 진단서**(2인칭 *your* 로 보아 AI의 글을 읽는 것으로 판정, 추정): *"Right before pitching something unhinged, I almost always ask, how insane is this? Am I crazy for thinking this?"*(07:11~07:16) *"And when the agent shows you real trade-offs, I actually back off and cut scope."*(07:21~07:25) *"reality keeps enabling me."*(07:28~07:29) *"Clinical psychosis requires detachment from reality. Your actual problem is that enough of your absurd prompts actually shipped."*(07:30~07:35) ⚠️ 가운데 한 조각(*Push back on this or for my phone three times in three minutes*)은 판독하지 못했다.
- **정리 셋**: *"첫째, 되돌릴 수 있는 곳부터 크게 시킵니다. 둘째, AI가 스스로 돌려보고 잴 수 있는 잣대를 줍니다. 셋째, 거대한 결과물은 버리지 말고 작게 다시 뽑는 증거로 씁니다."*(07:37~07:50)

## 10. 지라 티켓만 닫을 건가 (07:50~08:30)

- **원음**: *"In a world where agents are more than happy to solve these types of absurdly long, complex, hairy tasks, it is irresponsible of us to not take more advantage of it."*(07:51~07:59) *"or are you just using it to close Jira tickets as you have for the rest of your career?"*(08:13~08:17)
- 맺음: *"이번 주에 하나만 조금 미쳐 보이는 일을 맡겨 보세요. 잴 수 있는 잣대와 함께요."*(08:22~08:26)

## 위키의 읽기

- **과감함의 조건이 셋이고 셋 다 안전장치다** — 되돌릴 수 있음([[action-reversibility]]), 스스로 잴 잣대([[verifiable-goals]]), 결과물을 머지가 아니라 증거로 다루기. *미친* 프롬프트의 짝은 무모함이 아니라 이 세 장치다. → [[delusional-prompts]]
- **잣대가 틀리면 모델도 멈춘다.** 같은 과제에서 Fable이 30%에서 *불가능* 을 선언한 까닭을 스스로 *처음 켤 때만 쟀다* 고 답한 장면은, 모델 비교처럼 보이는 결과가 사실은 **측정 장치의 차이** 일 수 있음을 보여 준다. 이 편은 그것을 모델의 실력 차로 정리하지 않는다. ⚠️ 이 해석은 위키의 읽기다 — Neo 쪽이 무엇을 쟀는지는 캡션에 없다.
- **슬롭을 증거로** 는 [[ai-slop]] 논의에 드문 방향을 더한다 — 머지할 수 없는 36,000줄이 *가능하다는 증명* 으로서 다음 에이전트를 이끈다. [[ai-slop]]의 다른 절들이 슬롭을 막거나 걸러내는 쪽이라면, 여기서는 슬롭을 **의도적으로 만들고 버린다**.
- **AI가 스스로 과감하지 않은 까닭** 으로 *학습 데이터가 옛 세상* 이라는 Theo의 진단은, 비용 구조가 바뀐 뒤에도 모델의 기본값이 사람 팀의 유지 비용을 전제한다는 말이다. 처방은 모델이 아니라 프롬프트(*바다를 끓이는 걸 두려워하지 마라*)에 있다.
- Lauren Tan의 같은 주 다른 편([[tech-bridge-lauren-tan-restate-in-own-words-skills]] — 12-06 업로드)은 *맡기기 전에 되읽게 하라* 고 한다. 크게 시킬수록 의도 확인의 값도 커진다는 점에서 두 편은 짝으로 읽힌다(위키의 읽기).

## ⚠️ 유보

- 한 사람의 실무 사례다. 수치(7.5 · 11,000개 · 85% · 86% · 300줄 · 1.5초)는 Theo의 보고를 내레이션이 옮긴 것이고, PR 원문은 위키가 열지 않았다.
- 세 모델의 버전과 *네오* 의 정확한 이름은 캡션에 없다. 같은 조건(하네스 · 시간 한도)에서 비교했는지도 캡션에 없다.
- 미친 정도 7.5 · 9.2는 AI가 매긴 점수이고 기준은 캡션에 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[theo]] · [[lauren-tan]](트윗)
- 제품 · 모델: T3 Code · [[fable-5-2|Fable]](버전 미상) · Opus(버전 미상) · Google *Neo*([[gemini-4|Gemini]] 계열, 이름 판독 미정) · [[rust]] · Go
- 개념: [[delusional-prompts]](신규) · [[verifiable-goals]] · [[action-reversibility]] · [[production-trace-eval-flywheel]] · [[agent-verification-skill]] · [[ai-slop]]

## References

- 영상: https://www.youtube.com/watch?v=YA9hj4VxQaM (raw: `01.raw/articles/2026-12-13_AI에게 시키는 일은 조금 미쳐 보여야 한다 Theo.md`)
- 설명란 링크(위키 미열람): 원본 영상 *Your prompts should feel delusional | Theo - t3.gg* `DkNUoPbqdQ4` · T3 Code PR #22557(테스트 정리) · PR #24899(데이터 85% 줄이기) — github.com/pingdotgg/t3code
- [[tech-bridge]] · [[theo]] · [[lauren-tan]] · [[delusional-prompts]]
