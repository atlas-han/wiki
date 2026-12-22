---
title: "Tech Bridge — AI로 코딩이 빨라질수록 개발자가 더 피곤해지는 이유 (Lucas Meijer, 한국어 해설): 바뀐 화면까지 AI가 열어 둔다 · 늘고 준 줄 수 · 증거를 요구하는 리뷰 · LPlan과 3B · 부품 목록과 가상 아이폰 · 성공할 때만 지운다 · 라테 111잔"
type: source
tags: [lucas-meijer, ai-engineer-code-summit, agents-in-the-cloud, lplan, evaluation-legwork, operator-convenience, simultaneous-chess, review-fatigue, markdown-fatigue, cleanup-pass, lines-added-removed, fresh-context-review, review-findings-proof, recommended-answers, design-system, ios-simulator, mac-mini, workspace-cleanup, background-tasks, bug-repro-video, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=LcUDaenq27w
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lucas Meijer, AI Engineer Code Summit 강연 `-ZQHi-OiED0` (위키 미열람)
date-published: 2026-12-19
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — AI로 코딩이 빨라질수록 개발자가 더 피곤해지는 이유 (Lucas Meijer)

[[tech-bridge|Tech Bridge]]의 **9:54 한국어 해설, 공식 챕터 9.** [[lucas-meijer|Lucas Meijer]](신규)의 [[ai-engineer|AI Engineer]] Code Summit 강연(설명란 표기)을 따라간다. 출발은 피로다 — 코드는 AI가 짜는데 사람이 읽고 확인할 글은 오히려 늘었다. 답은 한 줄이다: **내가 결과를 확인할 수 있게 준비하는 일까지 AI에게 맡긴다.** 바뀐 화면을 열어 두고, 리뷰 지적에 증거를 붙이고, 계획서는 추천안만 늘어놓고, 버그는 재현 영상으로 보여 준다. 위키는 이 묶음을 [[agent-prepared-evaluation]](신규)로 정리했다.

해설의 질문: *"AI가 일하는데 왜 내가 더 피곤하지?"*(00:00~00:02)

해설의 맺음: *"다음에 일을 맡길 땐 그 동작까지 적어보세요."*(09:33~09:35) *"내가 판단할 수 있게 바뀐 화면까지 열어달라고요."*(09:38~09:40)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션이다. **강연 원음 발췌 다섯 곳은 두 트랙 모두에 영어 그대로 잡혔다** — 영어 인용은 ko-orig 표기를 썼다. 그중 08:30~08:46은 Meijer 본인이 아니라 **에이전트가 만든 재현 영상의 해설 음성** 이다. `en-orig`의 내레이션 부분은 영어 더빙의 ASR이라 인용하지 않았다(판독 대조용). ⚠️ 이 회차에도 영상 포맷을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> **무캡션 구간 없음**(4.5초 기준, 두 트랙 모두).
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. 판독하지 못한 자리는 그렇다고 적었다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 강연(`-ZQHi-OiED0`) · 강연 전문 · 발표 자료 · 시연 도구 사이트(agentsinthecloud.com)를 열지 않았다. Meijer의 소속은 캡션에도 설명란에도 없다.

## 1. AI가 일하는데 왜 내가 더 피곤하지? (00:00~00:23)

- Meijer(원음): *"I I just can't do it. It's too much markdown. I've never read this much stuff in my life."*(00:03~00:08)<!--k-->
- *"코드는 AI가 짰는데 읽어야 할 글은 오히려 늘었습니다."*(00:09~00:12) *"계획서도 읽어야죠. AI가 찾았다는 버그가 실제로 생기는지도 확인해야죠."*(00:12~00:16)
- 제안: *"그럼 내가 결과를 확인할 수 있게 준비하는 일까지 AI한테 맡겨보면 어떨까요?"*(00:16~00:20)

## 2. 바뀐 화면까지 AI가 열어 둔다 (00:23~02:10)

- 수학 앱: *"빨간 곡선을 무지개색으로 바꿔달라고 했습니다."*(00:26~00:28) *"그런데 루카스 마이어가 작업 창을 열자 곡선이 나오는 대목이 바로 보입니다."*(00:37~00:40)[=Lucas Meijer] → [[lucas-meijer]]
- 원음: *"I make it do the leg work of my evaluation. So, I force it to think what would. Be convenient way for me to evaluate it"*(00:42~00:51)<!--k--> *"So it opens the browser, but it makes sure to not open the browser at the beginning of this math project; but it opens it in the correct lesson."*(00:58~01:06)<!--k-->
- 다른 프로그램(글자로 쓰는 코딩 도구): *"기록을 보니 AI가 방금 만든 프로그램을 띄우고 키보드로 명령을 입력해 설정 메뉴까지 열어놨습니다."*(01:19~01:23)
- **지시는 하나**: *"두 작업에 미리 적어둔 지시는 같았습니다. 네가 쓸 수 있는 도구로 내가 결과를 가장 편하게 볼 방법을 찾아라."*(01:26~01:32) → [[agent-prepared-evaluation]]
- **동시 대국 비유**: *"마이어는 이걸 체스에 빗댑니다. 한 사람이 테이블을 옮겨 다니면서 여러 명과 동시에 두는 경기예요."*(01:32~01:39) 원음: *"Like you optimize the whole system for the convenience of the operator"*(01:53~01:57)<!--k--> → [[agent-attention-management]]

## 3. 코드가 800줄 늘었다면 먼저 볼 것 (02:10~03:06)

- *"AI도 코드를 짜다가 처음 시도한 방법이 잘 안 통하면 다른 방법으로 바꿉니다."*(02:15~02:19) *"두 번째 방법이 잘 돌아가도 처음에 짠 코드가 남아 있을 수 있어요."*(02:21~02:23)
- **정리 부탁**: *"그래서 구현이 끝나면 매번 똑같은 부탁을 합니다. 작업한 걸 처음부터 다시 봐라."*(02:27~02:31) *"같이 쓸 수 있는 코드는 합치고 전에 시도하다 남긴 코드나 임시로 떼운 부분을 찾아서 정리해라."*(02:31~02:37)[=때운]
- **숫자 두 개**: *"그다음에 숫자 두 개를 봅니다. 코드를 몇 줄 더 했고 몇 줄 지웠는지예요."*(02:37~02:41) *"정작 기능을 만드는 데만 800줄이 들어갔다면 왜 그렇게 많이 필요했는지 들여다볼 겁니다."*(02:54~02:58) *"예상대로 나왔다고 안심할 순 없어도 어디부터 읽을지 감은 오죠."*(03:01~03:05) → [[minimizing-reader-load]]

## 4. AI가 찾은 버그에 증거를 요구하는 이유 (03:06~04:30)

- **빈 대화창에서 리뷰**: *"마이어는 코드를 짠 AI와 나눈 대화를 검토할 AI에게 보여주지 않습니다."*(03:09~03:13) *"왜 이렇게 짰는지 설명을 쭉 읽고 나면 검토하는 쪽도 같은 생각을 따라가기 쉽다는 거예요."*(03:15~03:20)
- *"그런데 문제를 찾으라고 시키면 AI는 어떻게든 하나 찾아내려고 합니다."*(03:22~03:27) 원음: *"if if a bomb blows up in two Amazon regional availability zones in at the same time, the modification date on your file might. be wrong."*(03:38~03:46)<!--k-->
- **증거를 붙여라**: *"So what I like to do is ask the review agent to not only come with a finding but have every finding come with uh a proof that a user can actually hit it."*(03:51~04:01)<!--k--> *"사용자가 클릭한 순서대로 브라우저에서 직접 눌러보거나 여러 기능을 함께 실행하는 테스트를 만들어 보여달라는 겁니다."*(04:02~04:08) → [[plausible-review-findings]]
- 값: *"이렇게 검토하면 시간이 오래 걸리고 사용료를 매기는 단위인 토큰도 많이 듭니다."*(04:08~04:14) *"마이어도 이 점은 정말 싫다고 해요."*(04:15) *"그래도 가끔은 그냥 넘겼으면 어쩔 뻔했나 싶은 문제가 눈에 띕니다."*(04:17~04:19)
- 반대쪽 위험: *"반대로 실제로 일어나지 모르는 일까지 하나하나 다 막으려 들면 애써 정리해 둔 코드가 또 복잡해지겠죠."*(04:21~04:29)

## 5. 긴 계획서에 '3B'로 답하는 법 (04:30~05:48)

- *"그런데 마이어는 코드를 짜기도 전에 글을 읽다 지쳤다고 합니다."*(04:32~04:36) *"질문마다 선택지가 네 개씩 붙고 그 중 하나를 AI가 추천합니다."*(04:43~04:48) *"다른 답까지 공들여 읽고 나서 그런 건 거의 매번 AI가 처음 추천했던 답이더랍니다."*(04:53~04:57)
- **LPlan**: *"그럼 처음부터 추천하는 답만 쭉 늘어놓으면 어떨까요?"*(04:59~05:01) *"마음에 안 드는 게 나오면 그때 다른 선택지를 펼쳐보는 거예요. 그렇게 만든 게 L 플랜입니다."*(05:03~05:07)[=LPlan — tags] *"뒤에 나올 계획에 영향을 주는 결정부터 앞에 놓고 번호를 매깁니다."*(05:07~05:12)
- **3B**: *"여기서 답은 3B, 딱 두 글자입니다."*(05:20~05:23) *"앞에 두 개는 그대로 하고 세 번째는 B 안으로 바꿔달라는 뜻이에요."*(05:25~05:27) *"그럼 뒤에 남은 세 개는요? 아직 읽지도 않은 걸로 칩니다."*(05:27~05:31) *"세 번째 결정이 바뀌면 그걸 바탕으로 짰던 네 번째 계획은 아예 필요 없어질 수도 있거든요."*(05:31~05:37)
- *"AI는 이 짧은 답을 어떻게 이해했는지 먼저 알려주고 계획을 다시 짭니다."*(05:38~05:43) → [[restate-in-own-words]]와 같은 자리(되읽기)

## 6. 같은 버튼을 매번 고치지 않으려면 (05:48~07:06)

- *"네 번째쯤 되면 자기한테 좀 실망한다고 합니다."*(06:05~06:07) *"그래서 버튼이나 팝업처럼 앱에서 자주 쓰는 부품을 한 곳에 모았습니다."*(06:07~06:11) *"이제 AI한테 버튼이 필요하면 이 목록 안에서만 골라 쓰라고 합니다."*(06:16~06:19) ⚠️ 이어지는 *역극을 새로 정할 일* 은 판독 미정. → [[design-system-as-agent-context]]
- **가상 아이폰**: *"마이어가 쓰던 AI는 리눅스 컴퓨터에서 일하고 있었어요."*(06:34~06:37) *"결국 사람이 휴대폰에서 확인하고 화면을 찍어서 AI한테 보내야 했죠. 그래서 맥 미니 한 대를 연결합니다."*(06:40~06:47) *"AI가 거기서 가상의 아이폰을 켜고 앱을 실행할 수 있게 한 겁니다."*(06:47~06:51) *"마이어는 AI가 직접 키보드를 띄워 볼 수 있게 된 뒤로 버튼이 엉뚱한 데로 밀리는 문제가 사라졌다고 합니다."*(07:00~07:06) → [[agent-visual-qa]]

## 7. 여러 작업을 할 때 신경 쓸 일을 줄이는 법 (07:06~08:14)

- **성공할 때만 지워라**: *"성공한 경우에만 이 작업 공간을 지워라."*(07:22~07:24) *"잘 끝나면 작업 목록에서 사라지고 도중에 문제가 생기면 그때 자기한테 알려 주게 했습니다."*(07:24~07:30)
- **도구**: *"마이어가 만든 개발 도구입니다. 왼쪽 목록에서 작업을 고르면 그때 쓰던 AI와 브라우저 명령 창이 같이 열립니다."*(07:36~07:42) ⚠️ 이름은 캡션에 없다(설명란 *발표에서 시연한 도구* agentsinthecloud.com · tags *Agents in the Cloud*).
- **메모가 일을 시작한다**: *"뒤에서는 새 작업 공간이 생기고 다른 AI가 일을 시작합니다."*(07:58~08:02) *"떠오른 걸 메모해 뒀는데 그 메모가 알아서 일을 시작하는 셈이죠."*(08:02~08:06) *"이걸 언제 들여다볼지는 자기가 정합니다."*(08:06~08:09)

## 8. 라테가 111잔이 된 순간 (08:14~09:19)

- *"마이어는 AI한테 사용자처럼 직접 주문해 보고 그 과정을 녹화해서 설명까지 붙여달라고 했습니다."*(08:23~08:27)
- 재현 영상의 해설 음성(원음 — 에이전트가 만든 것): *"I'd like two, so I press plus. The quantity jumps to 11 and the total to 38.50."*(08:34~08:40)<!--k--> *"Press plus again, and it's 111 lattes for 388.50."*(08:43~08:46)<!--k-->
- *"수량 옆에 더하기를 눌렀는데 숫자 1이 뒤에 하나씩 붙는 것처럼 보이죠?"*(08:49~08:53) *"이 영상만 봐도 수량이 바뀌는 순간부터 살펴보면 되겠죠?"*(08:58~09:03)
- *"마이어는 목소리까지 꼭 넣어야 할지는 잘 모르겠다고 해요."*(09:04~09:06) *"소리를 꺼도 무슨 설명이 어느 동작을 가리키는지 알 수 있거든요."*(09:10~09:15) *"버그를 넘겨받은 동료도 같은 장면을 볼 수 있고요."*(09:16~09:18)

## 9. AI가 다 했다고 하면 가장 먼저 하는 일 (09:19~09:54)

- 남는 것: *"색이 예쁜지, 수업에 어울리는지는 여전히 직접 봐야 합니다."*(09:20~09:25)
- *"매번 똑같은 메뉴를 찾아 들어가거나 같은 조건을 입력하고 계시진 않나요?"*(09:28~09:33) *"다음에 일을 맡길 땐 그 동작까지 적어보세요."*(09:33~09:35)

## 위키의 읽기

- 이 편의 단위는 **사람의 검토 수고** 다. 에이전트의 일을 줄이는 대신 사람이 판단하기 직전까지의 손품(앱 열기 · 화면 찾기 · 재현 · 선택지 읽기)을 에이전트에게 넘긴다. 위키는 이것을 [[agent-prepared-evaluation]]으로 묶었다 — [[agent-visual-qa]]가 *에이전트가 스스로 검증* 하는 쪽이라면, 이것은 **사람의 검증을 위한 준비** 쪽이다. ⚠️ 이 구분과 이름은 위키의 것이다. Meijer의 말은 *leg work of my evaluation* · *convenience of the operator* 다.
- **증거를 요구하는 리뷰** 는 같은 회차의 [[plausible-review-findings]](그럴듯한 지적이 PR을 부풀린다)에 대한 한 처방이다 — 사용자가 실제로 겪는다는 증거가 없는 지적은 받지 않는다. 값(시간 · 토큰)을 화자 스스로 싫다고 한 점도 남겨 둔다.
- **LPlan의 3B** 는 질문을 줄이는 게 아니라 **읽는 순서** 를 바꾼다 — 뒤의 결정에 영향을 주는 것부터, 추천안만, 바뀌면 뒤는 버린다. [[minimizing-reader-load]]가 PR에서 본 *독자 부담* 을 계획서 쪽에 적용한 셈이다.
- 피로의 출발(*too much markdown*)은 같은 회차의 Scott Tolinski 편(멈추지 못함)과 다른 원인이다 — 이 편은 **읽을 양** 이다. → [[cognitive-debt]]

## ⚠️ 유보

- 한 사람의 작업 방식이고 효과 수치가 없다(버튼이 밀리는 문제가 *사라졌다* 정도).
- LPlan · 시연 도구가 공개된 것인지, 이름이 정확히 무엇인지는 캡션에 없다(tags *LPlan* · *Agents in the Cloud*, 설명란 agentsinthecloud.com).
- 재현 영상의 영어 해설은 에이전트가 만든 것이다 — 화자의 말이 아니다.
- Meijer의 소속 · 경력은 캡션에도 설명란에도 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[lucas-meijer]](신규)
- 조직 · 행사: [[ai-engineer]](Code Summit — 설명란)
- 개념: [[agent-prepared-evaluation]](신규) · [[agent-visual-qa]] · [[plausible-review-findings]] · [[minimizing-reader-load]] · [[design-system-as-agent-context]] · [[agent-attention-management]] · [[restate-in-own-words]] · [[cognitive-debt]]

## References

- 영상: https://www.youtube.com/watch?v=LcUDaenq27w (raw: `01.raw/articles/2026-12-19_AI로 코딩이 빨라질수록 개발자가 더 피곤해지는 이유.md`)
- 설명란 링크(위키 미열람): 원본 강연 Lucas Meijer, AI Engineer Code Summit `-ZQHi-OiED0` · 강연 전문과 발표 자료 https://ai.engineer/talks/-ZQHi-OiED0-forget-agi-youre-surrounded-by-low-hanging · 시연 도구 https://agentsinthecloud.com/
- [[tech-bridge]] · [[lucas-meijer]] · [[agent-prepared-evaluation]]
