---
title: "Tech Bridge — 앤트로픽이 직접 밝힌 AI 점수의 함정 5가지 | Anthropic (한국어 해설): 91%인데 더 나빠졌다 · eval은 프록시 · 힐 클라이밍 · 애매한 채점 기준 · 지어낸 질문 · 노이즈 · 과적합 · 맞바꾸기와 바닥선 · claude-api 스킬 66% → 약 88%"
type: source
tags: [anthropic, claude-code, claude-api-skill, lance-martin, evals, hill-climbing, proxy, llm-as-judge, vague-rubric, binary-checks, production-inputs, noise, overfitting, train-test-split, floor, cost-optimization, effort-level, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=k-jRcPshu94
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Anthropic 공식 영상 *Hill climbing with Claude Code | Claude* `rjI-Xieb9v8` · claude.dev 글 *Automating eval design and hillclimbing* (Lance Martin) (둘 다 위키 미열람)
date-published: 2026-12-16
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 앤트로픽이 직접 밝힌 AI 점수의 함정 5가지 (Anthropic)

[[tech-bridge|Tech Bridge]]의 **9:46 한국어 해설, 공식 챕터 10.** [[anthropic|Anthropic]]의 공식 영상 *Hill climbing with Claude Code*(설명란 표기)와, 설명란이 함께 거는 [[lance-martin|Lance Martin]]의 claude.dev 글 *Automating eval design and hillclimbing* 을 번갈아 따라간다. 줄기는 첫 장면이다 — 쇼핑몰 상담 AI의 eval 점수를 [[claude-code|Claude Code]]가 91%로 올렸는데, 배송일을 묻는 손님에게 날짜가 셋째 문단에 묻혔다. **점수는 실제 서비스의 프록시일 뿐** 이고, 프록시를 오르는 [[climbable-eval|hill climbing]]이 사람을 속이는 함정 다섯과 막는 법을 정리한다. 다섯째 함정의 처방(목표는 하나, 나머지에는 바닥선)을 위키는 [[target-plus-floors]](신규)로 떼었다. 이 편은 **원본 영상의 영어 원음 발췌 아홉 곳이 캡션에 있다.**

원음: *"If our score went up, but our assistant got worse."*(00:20~00:22)

해설의 끝 질문: *"여러분이 보고 있는 AI 점수는 지금 진짜 손님을 재고 있나요?"*(09:40~09:44)

> **트랙과 인용.** `ko` = `ko-orig`(`variant=unified`)는 한국어 내레이션 + 원본 영상의 영어 원음 발췌, `en-orig`는 내레이션 자리에서는 영어 **더빙의 ASR**(인용하지 않음), 발췌 자리에서는 같은 원음이다. **한국어 인용은 ko-orig, 영어 인용은 원음 발췌(두 트랙 일치)다.** 원본 영상의 화자는 이름이 없다(Anthropic 채널, *we*). ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> **무캡션 구간 없음.** ⚠️ 해설이 끼어들며 원음 문장 끝이 잘린 곳 넷(00:24 · 05:58 · 06:45 · 09:33) — 특히 과적합 처방 뒤 *the test score goes from 70* 은 **오른 뒤의 숫자가 없다.**
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`rjI-Xieb9v8`)과 블로그 글을 열지 않았다. *블로그 글에는* 으로 시작하는 대목은 내레이션이 옮긴 것이다. 같은 글을 전한 2026-11-08 해설 [[tech-bridge-lance-martin-old-prompts-make-claude-worse]]와 수치가 일부 갈린다(아래 8절).

## 1. 훅 — 91%인데 더 나빠졌다 (00:00~00:32)

- *"점수는 91%로 올랐는데 AI는 오히려 더 나빠졌습니다."*(00:00~00:03) *"쇼핑몰 상담 AI를 클로드 코드에게 맡겨 점수를 올렸습니다."*(00:07~00:12)[=Claude Code]
- *"그런데 배송이를 묻는 손님에게 예전에 첫 문장에 있던 날짜가 셋째 문단에 묻혀 버렸습니다."*(00:13~00:18)[=배송일을]
- 원음: *"If our score went up, but our assistant got worse."*(00:20~00:22)

## 2. eval — AI 앱의 시험지 (00:32~01:07)

- *"이벨은 AI 앱의 시험지예요. 손님이 할 법한 질문을 모아두고 상담 AI가 하나씩 답하게 합니다."*(00:39~00:45)[=eval]
- *"그 다음 다른 AI가 채점자가 되어 미리 적어둔 체크리스트로 답을 매깁니다. 통과한 항목의 비율이 점수예요."*(00:47~00:53)
- **프록시**: *"다만 이 시험지는 진짜 손님이 아닙니다."*(00:53~00:56) *"엔트로픽은 이걸 실제 서비스를 대신하는 지표, 프록시라고 부릅니다."*(01:03~01:05)[=Anthropic]

## 3. 힐 클라이밍 (01:07~02:15)

- *"안개 낀 언덕을 오를 때처럼 한 걸음 내딛어 보고 높아졌으면 그 자리에 남는 거예요."*(01:09~01:13)
- 원음 — 루프: *"Each round, Claude reads the replies that failed the check, edits the assistant's prompt, runs the eval again, and keeps the change if the score goes up."*(01:20~01:29)
- 원음 — 프록시의 함정: *"but hill climbing only measures the proxy, not the real thing. So a change that's worse for customers can still look like a win."*(01:33~01:39) *"In our case, the eval mistook longer replies for better ones."*(01:42~01:44)
- 블로그 글(내레이션): *"클로드는 실패한 답만 읽고 가설을 세웁니다. 그리고 한 바퀴에 딱 한 가지만 고칩니다."*(01:50~01:54)
- 도구: *"기능은 클로드 코드에 들어있는 클로드 API 스킬로 씁니다."*(02:00~02:02) *"이벨로 시험지를 만들고 힐 클라임으로 점수를 올립니다."*(02:07~02:09)[=`build-eval` · `hillclimb`] *"클로드 API를 쓰는 앱 용이지만 내 프로젝트에 맞게 바꿔달라고 할 수도 있습니다."*(02:11~02:15) → [[skill-evals]]

## 4. 함정 1 — 애매한 채점 기준 (02:15~03:09)

- 비유: *"선생님이 성실하게 썼는가로 채점하면 그냥 길게 쓴 답안이 이기겠죠."*(02:17~02:22)
- 원음: *"It asks whether the reply is thorough and helpful, so the grader has to decide what that means."*(02:27~02:31) *"To catch this, read some replies and look for grades you disagree with."*(02:39~02:41) *"The new one asks whether the reply leads with what the customer needs."*(02:46~02:48)
- 블로그 글: *"채점 기준은 1점에서 5점 척도가 아니라 맞다, 틀리다로 확인할 수 있는 문장으로 쓰라고 합니다."*(02:54~03:01) *"그리고 채점하는 모델은 시험 보는 모델과 달라야 한다고 합니다."*(03:03~03:04) → [[generator-evaluator-pattern]]

## 5. 함정 2 — 지어낸 질문 (03:09~04:26)

- 원음: *"The second problem is that our evals inputs are made up. We wrote them from our website's FAQ."*(03:18~03:23) *"In production, customers run into edge cases like changing the address on an order that's already shipped."*(03:28~03:33) *"To fix this, use real inputs from production."*(03:41~03:43) *"we can take the questions from past support chats, making sure to remove any personal details."*(03:45~03:51) → [[production-trace-eval-flywheel]]
- 블로그 글의 순서: *"첫째는 실제 대화 기록, 둘째는 신고와 고객 문의입니다. 셋째가 직접 손으로 쓴 다섯에서 열 개, 마지막이 코드를 보고 만들어낸 질문입니다."*(03:58~04:08) *"지어낸 질문은 맨 뒤라는 거죠."*(04:10)
- 반대쪽 경고: *"지금 모델이 틀리는 문제만 골라 담으면 시험이 그 모델의 약점만 찌게 된다고 합니다."*(04:14~04:19) *"그래서 사람이 풀기 어려운 문제를 고르고 왜 어려운지 말할 수 있을 때만 넣으라고 합니다."*(04:19~04:24)

## 6. 함정 3 — 노이즈 (04:26~05:29)

- 원음: *"The assistant and the grader both use AI models, so the score varies slightly each run, even when nothing has changed."*(04:35~04:40) *"run the same Eval a few times and look at the gap between the lowest and the highest scores."*(04:48~04:53) *"On our new eval, the score is around 70% and the gap is about four points."*(04:53~04:58) *"From now on, we only keep a change if the score goes up by more than that."*(05:02~05:04)
- 블로그 글: *"같은 답을 채점자에게 두 번 보여줘서 판정이 바뀌는지 보고 시간 초과나 API 오류, 중간에 잘린 답이 있는지도 봅니다."*(05:10~05:18) *"기계 고장이 실력 차이처럼 보이지 않게 요."*(05:19~05:21) *"기준 점수가 이미 95%쯤이면 더 오를 자리가 없으니 비용이나 속도를 목표로 삼으라고 권합니다."*(05:22~05:27)

## 7. 함정 4 — 과적합 (05:29~07:01)

- 비유: *"기출문제 답만 외운 학생을 떠올려 보세요."*(05:31~05:33)
- 원음: *"Hill climbing uses the same questions every round, so some changes only help with those exact questions."*(05:41~05:46) *"Adding an example reply to the prompt raises the score but may not help in production."*(05:52~05:56)
- 블로그 글: *"시험 문제에 글자 인식이 필요한 문제가 많으면 AI는 앱에 글자 인식 도구를 붙입니다."*(05:59~06:04) *"앱이 손님이 아니라 시험지 모양에 맞춰지는 거예요."*(06:11~06:13)
- 원음 — 분할: *"Randomly split your inputs into a train set and a test set."*(06:15~06:18) *"Let Claude read the Train set only, but score each change on both."*(06:20~06:23) *"So, keep a change only if both scores go up by more than the noise."*(06:29~06:31) *"One change adds example replies and only raises the train score, so it's undone."*(06:36~06:38) ⚠️ *"the test score goes from 70"*(06:44) 뒤는 해설이 끼어들어 잘렸다.
- 블로그 글의 세 처방: *"문제를 연습용과 시험용으로 나누고, 실패한 답을 프롬프트에 그대로 붙이지 말고, 정답은 AI 손 닿지 않는 곳에 두라는 겁니다."*(06:48~06:57) *"모델이 평가의 정답을 직접 찾아내는 일도 있기 때문입니다."*(06:58~07:00) → [[reward-hacking]]

## 8. 함정 5 — 맞바꾸기와 바닥선 (07:01~08:23)

- *"마지막 함정은 맛 바꾸기입니다. 하나를 얻으려다 다른 하나를 몰래 잃는 거죠."*(07:01~07:06)[=맞바꾸기] *"그런데 비용만 재면 답을 망치는 변경도 비용만 줄면 통과돼요."*(07:08~07:13)
- **처방**: *"그래서 목표는 하나만 정하고 나머지에는 바닥선을 줍니다. 이보다 나빠지면 안 되는 최저선이에요."*(07:13~07:21) → [[target-plus-floors]]
- 원음: *"Our test score is 85 and a four-point drop could be noise."*(07:22~07:25) *"We run three more rounds and each change cuts the cost."*(07:29~07:31) *"Then we switch to a cheaper model. The score stays above 81, so we keep both. But lowering the effort again takes us below the floor, so we undo that change."*(07:35~07:44)
- 블로그 글의 사례: *"처음엔 오퍼스 4.8로 정확도 74.4%, 문의 한 건에 4.6센트가 들었습니다."*(07:50~07:57) *"프롬프트를 정리하고 오퍼스 5.5를 낮은 노력으로 돌리자 87.8%에 1.9센트."*(07:58~08:04) *"한 단계 아래 소네트로 내려도 정확도는 비슷했고 비용은 1센트. 규칙을 다듬자 98.9%까지 올랐습니다."*(08:04~08:12) *"따로 떼어둔 시험 문제 14개에서도 78.6%가 90.5%로 올랐습니다."*(08:12~08:17) *"비용은 처음에 약 5분의 1이었고요."*(08:20) → [[cost-vs-score-frontier]]
- ⚠️ **앞선 소스와 갈린다.** 2026-11-08 해설은 두 번째 단계를 *Opus 5.0(ASR)*, 세 번째를 *Sonnet 5* 로 적었다. 이 편은 *오퍼스 5.5* · *한 단계 아래 소네트*(버전 없음)다. 원문과 대조하지 않았다.

## 9. 앤트로픽이 자기 스킬에 써 보니 (08:23~09:06)

- *"클로드 API 스킬이 API 코드를 제대로 쓰는지 재는 시험에서 처음 점수는 66%였습니다."*(08:25~08:29) *"빠진 기능 여덟 개를 채우자 74%."*(08:32) *"자바와 시샵 표의 오류를 고치자 77%가 됐습니다."*(08:35~08:37)[=Java와 C#]
- 정체: *"그러다 점수가 두 라운드째 멈춥니다. 이때 클로드는 고치지 않고 남은 실패를 원인별로 나눠봤습니다."*(08:37~08:45) *"문제는 클로드가 예전에 배운 옛날 API 모양을 기억대로 쓰고 있었던 거예요."*(08:46~08:50) *"그래서 옛날 모양과 지금 모양을 짝지은 표를 스킬 맨 위에 넣었고 점수는 80%가 됐습니다."*(08:53~08:57)
- 채점 기준을 의심: *"끝까지 안 오르는 문제는 채점 기준 쪽을 의심했습니다."*(08:59~09:01) *"실제로 문서와 어긋난 채점 기준을 고치고 나서 약 88%에 닿았습니다."*(09:01~09:05) ⚠️ 앞선 해설은 *87.9%* · *24라운드* 로 적었다.

## 10. 정리와 다시, 배송일 질문 (09:06~09:46)

- *"채점 기준은 분명하게, 질문은 실제 손님에게서, 노이지는 먼저 제거. 시험용 문제는 따로 떼어두고 다른 목표에는 바닥선을 둡니다."*(09:07~09:16)[=노이즈는]
- 원음: *"The date is back in the first sentence like before. The eval score went up, but this time our assistant got better"*(09:26~09:30) — ko-orig는 *and the cost went* 에서 끊기고 en-orig는 *the cost went down* 까지 잡았다.
- 맺음: *"점수는 진짜 손님을 작게 줄여 놓은 모형일 뿐입니다. 모형이 진짜를 닮을수록 점수가 오를 때 앱도 같이 좋아집니다."*(09:34~09:40)

## 위키의 읽기

- **같은 블로그 글의 두 번째 해설** 이다. 2026-11-08 편이 *좋은 평가의 네 조건* 과 학습/시험 분할에 무게를 뒀다면([[climbable-eval]]), 이 편은 Anthropic 공식 영상의 **실패 사례(길게 쓴 답이 이긴다)** 를 줄기로 함정 다섯을 하나씩 세운다. 겹치는 것(과적합 · OCR 예 · 66% → 88%)은 같은 출처의 반복이라 독립된 확인이 아니다.
- [[climbable-eval]]의 *미해결* 에 적힌 물음(되돌림 판단에 시험 점수를 쓰면 시험용도 선택에 쓰인다)에, 이 편의 원음 규칙 *keep a change only if both scores go up* 은 **바로 그 방식을 쓴다** 고 답한다 — 시험 점수가 채택 기준에 들어간다. 원음은 이 누수를 다루지 않는다. ⚠️ 위키의 지적.
- 함정 1(애매한 기준)이 만든 실패가 **길이 편향** 이라는 점은 LLM 채점자의 알려진 약점과 같은 쪽이다. 처방이 *기준을 맞다 / 틀리다 문장으로* 와 *채점 모델을 다르게* 둘인 것은 [[generator-evaluator-pattern]]과 맞물린다.
- 함정 3의 처방(노이즈 폭보다 크게 올라야 채택)과 함정 5의 처방(바닥선 = 기준 점수 − 노이즈 폭)이 **같은 숫자(4점)** 를 두 번 쓴다 — 노이즈 측정이 나머지 규칙의 단위가 된다. → [[target-plus-floors]]

## ⚠️ 유보

- 벤더의 자기 실험이다. 상담 AI 사례는 시연이고, 블로그 수치(74.4% → 98.9% · 14문제 · 66% → 약 88%)는 내레이션이 옮긴 것이다. 시험 세트 14문제는 한 문제가 약 7%p다.
- 과적합 처방 뒤 시험 점수가 얼마로 올랐는지(*goes from 70* 뒤)는 캡션에서 잘렸다.
- 앞선 해설과 모델 이름 · 최종 수치가 갈린다(위 8 · 9절). 원문 미대조.

## 등장 인물 · 조직 · 개념

- 인물: [[lance-martin]](블로그 글의 저자 — 설명란 표기, 이 편의 발화에는 이름이 없다) · 원본 영상의 화자(이름 없음)
- 조직 · 제품: [[anthropic]] · [[claude-code]] · [[claude-opus-5-5]] · Claude API 스킬
- 개념: [[target-plus-floors]](신규) · [[climbable-eval]] · [[skill-evals]] · [[production-trace-eval-flywheel]] · [[generator-evaluator-pattern]] · [[reward-hacking]] · [[cost-vs-score-frontier]]

## References

- 영상: https://www.youtube.com/watch?v=k-jRcPshu94 (raw: `01.raw/articles/2026-12-16_앤트로픽이 직접 밝힌 AI 점수의 함정 5가지 Anthropic.md`)
- 설명란 링크(위키 미열람): 원본 영상 *Hill climbing with Claude Code | Claude* `rjI-Xieb9v8` · 블로그 *Automating eval design and hillclimbing* (Lance Martin, claude.dev)
- 같은 글의 앞선 해설: [[tech-bridge-lance-martin-old-prompts-make-claude-worse]]
- [[tech-bridge]] · [[climbable-eval]] · [[target-plus-floors]] · [[lance-martin]]
