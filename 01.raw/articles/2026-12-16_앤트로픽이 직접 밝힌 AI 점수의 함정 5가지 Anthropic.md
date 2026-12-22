---
title: "앤트로픽이 직접 밝힌 AI 점수의 함정 5가지 | Anthropic"
type: video
source: https://www.youtube.com/watch?v=k-jRcPshu94
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:46
published: 2026-12-16
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:46, 공식 챕터 10, 한국어 내레이션 + 원본 영상 영어 원음 발췌(ko-orig · en-orig 모두 캡션). Anthropic 공식 영상 *Hill climbing with Claude Code | Claude* 와 claude.dev 글 *Automating eval design and hillclimbing*(Lance Martin)를 함께 따라간다 — 91%로 올랐는데 더 나빠진 상담 AI · eval은 시험지이자 프록시 · 힐 클라이밍 · 함정 다섯(애매한 채점 기준 · 지어낸 질문 · 노이즈 · 과적합 · 맞바꾸기와 바닥선) · 블로그의 비용 사례 · claude-api 스킬 66% → 약 88% · 다시 배송일 질문. 무캡션 구간 없음 — 원본 영상의 영어 발췌 아홉 곳이 두 트랙에 잡혔다(일부는 해설 내레이션이 끼어들며 문장 끝이 잘림)."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=k-jRcPshu94
**Channel**: Tech Bridge · **Duration**: 9:46 · **Published**: 2026-12-16

> **게시일.** info.json `upload_date` **`20261216`**, `timestamp` 1797458430(= 2026-12-16 22:00:30 UTC = **2026-12-17 07:00 KST**), `availability`=`public`. 2026-12-22 회차에서 받았다 — 12-02~12-21 launchd 회차가 전부 `claude` 로그인 만료로 실패해 3주 밀린 묶음이다. `upload_date`는 UTC 기준이라 KST 게시일(12-17)보다 하루 앞선다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`)는 **한국어 내레이션 + 원본 영상의 영어 원음 발췌** 다(`>>` 뒤). `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 내레이션 자리에서 **영어 더빙의 ASR**(*The score went up to 91%, but the AI actually got worse. This is a scene Anthropic showed directly in their official video.*)이고, 발췌 자리에서는 ko-orig와 **같은 영어 원음** 을 문장 단위로 잡았다. **한국어 인용은 ko-orig, 영어 원음 인용은 두 트랙 일치 문장이다.** 더빙 문장은 인용하지 않았다. 이 회차는 자막을 본 세션이 중앙에서 순차로 받았다(`--sleep-subtitles 6`). 429 없음.
> ⭐ **원본 영상의 원음이 캡션에 있다.** `>>` 뒤 영어 발췌 아홉 곳(00:20~00:24 · 01:16~01:45 · 02:24~02:53 · 03:18~03:55 · 04:33~05:05 · 05:38~05:58 · 06:15~06:45 · 07:22~07:44 · 09:19~09:33). 원본 영상의 화자는 캡션 · 설명란에 이름이 없다(Anthropic *Claude* 채널 영상 — 1인칭 복수 *we*). ⚠️ 해설 내레이션이 끼어들며 **문장 끝이 잘린 곳 넷**: *Let's*(00:24) · *To catch overfit*(05:58) · *the test score goes from 70*(06:45 — 오른 뒤의 숫자가 없다) · *the cost went*(09:33 — ko-orig는 여기서 끊기고 en-orig는 *the cost went down* 까지 잡았다).
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** 두 트랙 모두 **없음.** ko-orig의 `[음악]` 표시는 배경 음악으로 보인다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *엔트로픽* → Anthropic, *클로드 코드* → Claude Code, *이벨* → eval, *배송이를* → 배송일을(챕터 *다시, 배송일 질문*), *빌드 이벨 · 힐 클라임* → `build-eval` · `hillclimb`(앞선 소스 [[tech-bridge-lance-martin-old-prompts-make-claude-worse]] 설명란 표기), *스케일은* → 스킬은(문맥), *노이지는* → 노이즈는, *맛 바꾸기* → 맞바꾸기(챕터 제목), *찌게* → 찌르게(추정), *오퍼스 4.8 · 오퍼스 5.5 · 소네트* → Claude Opus 4.8 · Opus 5.5 · Sonnet, *자바와 시샵* → Java와 C#. 영어 원음: *it's called higher by chance*(04:46) → *scored higher*(추정), *Added a floor. We're practically closer*(09:19) — 첫머리가 엉켜 있다(판독 미정).
>
> ⚠️ **앞선 소스와 갈리는 수치.** 같은 블로그 글을 전한 2026-11-08 해설([[tech-bridge-lance-martin-old-prompts-make-claude-worse]])은 두 번째 단계를 *Opus 5.0(ASR)* · Sonnet 5, claude-api 스킬 최종을 *87.9%* · *24라운드* 로 적었다. 이 편은 *오퍼스 5.5* · *한 단계 아래 소네트* · *약 88%* 다. 원문과 대조하지 않고 둘 다 적는다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`rjI-Xieb9v8`)과 블로그 글(claude.dev, Lance Martin)을 열지 않았다. *블로그 글에는* 으로 시작하는 대목(수치 · 순서 · 권고)은 내레이션이 옮긴 것이다.


## 설명란

평가 점수는 91%로 올랐는데, 상담 AI는 오히려 더 나빠졌습니다. 앤트로픽 Claude Code 팀이 공식 영상에서 직접 보여 준 장면입니다. AI 앱의 점수를 올리는 힐 클라이밍이 어디서 사람을 속이는지, 애매한 채점 기준·지어낸 질문·노이즈·과적합·비용과의 맞바꾸기, 다섯 가지 함정과 막는 법을 정리했습니다. 앤트로픽 블로그에 나온 실제 사례(비용을 약 1/5로 줄인 고객 지원 평가, claude-api 스킬 66%→88%)도 함께 봅니다.

00:00 훅
00:32 AI 앱의 시험지, eval
01:07 한 걸음씩 오르는 힐 클라이밍
02:15 함정 1. 애매한 채점 기준
03:09 함정 2. 지어낸 질문
04:26 함정 3. 노이즈
05:29 함정 4. 과적합
07:01 함정 5. 맞바꾸기와 바닥선
08:23 앤트로픽이 자기 스킬에 써 보니
09:06 다시, 배송일 질문

원본 영상: Hill climbing with Claude Code | Claude
https://www.youtube.com/watch?v=rjI-Xieb9v8
앤트로픽 블로그: Automating eval design and hillclimbing (Lance Martin)
https://claude.dev/blog/automating-eval-design-and-hillclimbing/

#앤트로픽 #ClaudeCode #AI평가 #eval #클로드

> info.json `tags`: AI 평가 · Anthropic · Claude · Claude Code · eval · hill climbing · 과적합 · 앤트로픽 · 클로드 코드 · 힐 클라이밍

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일) + Anthropic 공식 영상의 영어 원음 발췌 아홉 곳(`>>` 뒤, 문장 끝 잘림 넷). 무캡션 구간 없음)

[00:00] 점수는 91%로 올랐는데 AI는
[00:03] 오히려 더 나빠졌습니다. 엔트로픽이
[00:06] 공식 영상에서 직접 보여준
[00:07] 장면입니다. 쇼핑몰 상담 AI를
[00:10] 클로드 코드에게 맡겨 점수를
[00:12] 올렸습니다.
[00:13] 그런데 배송이를 묻는 손님에게 예전에
[00:16] 첫 문장에 있던 날짜가 셋째 문단에
[00:18] 묻혀 버렸습니다.
[00:20] >> If our score went
[00:21] up, but our
[00:22] assistant got worse.
[00:24] Let's
[00:24] >> 내가 만든 AI의 점수도 이렇게 나를
[00:27] 속이고 있다면요? 엔트로픽이 꼽은
[00:29] 함정 다섯 개를 하나씩 보겠습니다.
[00:32] 함정을 보기 전에 이 점수가 어디서
[00:34] 나오는지부터 알아야 합니다. 그
[00:36] 점수를 내는 게 이벨, 우리말로
[00:38] 평가입니다. [음악]
[00:39] 이벨은 AI 앱의 시험지예요. 손님이
[00:42] 할 법한 질문을 모아두고 상담 AI가
[00:45] 하나씩 답하게 합니다.
[00:47] 그 다음 다른 AI가 채점자가 되어
[00:49] 미리 적어둔 체크리스트로 답을
[00:51] 매깁니다. 통과한 항목의 비율이
[00:53] 점수예요. 다만 이 시험지는 진짜
[00:56] 손님이 아닙니다. 진짜 손님은 훨씬
[00:58] 다양하고 재기도 어렵죠. 그래서 작게
[01:01] 줄인 모형을 만든 겁니다. [음악]
[01:03] 엔트로픽은 이걸 실제 서비스를
[01:05] 대신하는 지표, 프록시라고 부릅니다.
[01:08] 점수를 올리는 방법은 힐
[01:09] 클라이밍입니다. 안개 낀 언덕을 오를
[01:12] 때처럼 한 걸음 내딛어 보고
[01:13] 높아졌으면 그 자리에 남는 거예요.
[01:15] [음악]
[01:16] >> To raise the score,
[01:17] we use a loop called
[01:18] hill climbing.
[01:20] Each round, Claude
[01:21] reads the replies
[01:22] that failed the
[01:22] check, edits the
[01:24] assistant's prompt,
[01:25] runs the eval again,
[01:27] and keeps the change
[01:28] if the score goes
[01:29] up.
[01:30] The idea is that
[01:31] production gets
[01:32] better too, but hill
[01:33] climbing only
[01:34] measures the proxy,
[01:35] not the real thing.
[01:37] So a change that's
[01:38] worse for customers
[01:39] can still look like
[01:40] a win.
[01:41] In our case, the
[01:42] eval mistook longer
[01:44] replies for better
[01:45] ones.
[01:46] >> 영상 설명란에 걸린 엔트로픽 블로그
[01:48] 글에는 이 과정이 그림으로 나옵니다.
[01:50] 클로드는 실패한 답만 읽고 가설을
[01:52] 세웁니다. 그리고 한 바퀴에 딱 한
[01:54] 가지만 고칩니다. 여러 개를 한꺼번에
[01:56] 바꾸면 무엇이 점수를 올렸는지 알 수
[01:58] 없니까요. [음악]
[02:00] 기능은 클로드 코드에 들어있는 클로드
[02:02] API 스킬로 씁니다. 먼저 클로드
[02:04] 업데이트로 최신 버전을 받고 빌드
[02:07] 이벨로 시험지를 만들고 힐 클라임으로
[02:09] 점수를 올립니다.
[02:11] 클로드 API를 쓰는 앱 용이지만 내
[02:13] 프로젝트에 맞게 바꿔달라고 할 수도
[02:15] 있습니다. 첫 번째 함정은 애매한
[02:17] 채점 기준입니다. 선생님이 성실하게
[02:20] 썼는가로 채점하면 그냥 길게 쓴
[02:22] 답안이 이기겠죠.
[02:24] >> The first problem is
[02:25] that one of our
[02:26] checks is vague. It
[02:28] asks whether the
[02:29] reply is thorough
[02:30] and helpful, so the
[02:31] grader has to decide
[02:33] what that means. The
[02:34] long reply looks
[02:35] more thorough, so it
[02:36] passes and the short
[02:38] one fails.
[02:39] To catch this, read
[02:40] some replies and
[02:41] look for grades you
[02:42] disagree with. We
[02:43] find a few, so we
[02:45] replace the vague
[02:46] check. The new one
[02:47] asks whether the
[02:48] reply leads with
[02:49] what the customer
[02:50] needs. [음악]
[02:51] Now the short reply
[02:52] gets the better
[02:53] grade.
[02:54] >> 블로그 글은 더 구체적입니다. 채점
[02:57] 기준은 1점에서 5점 척도가 아니라
[02:59] 맞다, 틀리다로 확인할 수 있는
[03:01] 문장으로 쓰라고 합니다.
[03:03] 그리고 채점하는 모델은 시험 보는
[03:04] 모델과 달라야 한다고 합니다. 학생이
[03:06] [음악]
[03:07] 자기 답안을 직접 채점하지 않는 것과
[03:09] 같죠. 두 번째 함정은 지어낸
[03:11] 질문입니다. 시험 문제를 출제자가
[03:13] 상상으로만 만들면 진짜 손님이 던지는
[03:15] 엉뚱한 질문은 빠지게 됩니다.
[03:17] [음악]
[03:18] >> The second problem
[03:19] is that our evals
[03:20] inputs are made up.
[03:21] We wrote them from
[03:22] our website's FAQ.
[03:24] So they only cover
[03:25] what we could think
[03:26] of mostly the happy
[03:28] path. In production,
[03:29] customers run into
[03:30] edge cases [음악] like
[03:32] changing the address
[03:33] on an order that's
[03:34] already shipped.
[03:35] Nothing in our eval
[03:37] tests that, so the
[03:38] assistant can get it
[03:39] wrong and still
[03:40] score well. To fix
[03:42] this, use real
[03:43] inputs from
[03:44] production.
[03:45] With this skill, we
[03:46] can take the
[03:46] questions from past
[03:47] support [음악] chats,
[03:48] making sure to
[03:49] remove any personal
[03:50] details. Now our
[03:52] eval covers more
[03:53] edge cases like the
[03:54] change of address.
[03:56] >> 블로그 글에는 질문을 어디서 가져올지
[03:58] 순서가 있습니다. 첫째는 실제 대화
[04:01] 기록, 둘째는 신고와 고객
[04:03] 문의입니다. 셋째가 직접 손으로 쓴
[04:06] 다섯에서 열 개, 마지막이 코드를
[04:08] 보고 만들어낸 질문입니다. [음악]
[04:10] 지어낸 질문은 맨 뒤라는 거죠.
[04:13] 반대로 조심할 것도 있습니다.
[04:14] 지금 모델이 틀리는 문제만 골라
[04:16] 담으면 시험이 그 모델의 약점만 찌게
[04:19] 된다고 합니다. 그래서 사람이 풀기
[04:21] 어려운 문제를 고르고 왜 어려운지
[04:24] 말할 수 있을 때만 넣으라고 합니다.
[04:26] 세 번째 함정은 노이즈입니다.
[04:28] 체중계에 세 번 올라가면 숫자가
[04:30] 조금씩 다르죠? [음악] AI 점수도
[04:32] 그렇습니다.
[04:33] >> The third problem is
[04:34] noise.
[04:35] The assistant and
[04:36] the grader both use
[04:37] AI models, so the
[04:39] score varies
[04:39] slightly each run,
[04:41] even when nothing
[04:42] has changed. A
[04:43] change that didn't
[04:44] help could then be
[04:45] kept because it's
[04:46] called higher by
[04:47] chance.
[04:48] To measure that
[04:49] noise, run the same
[04:50] Eval a few times
[04:52] [음악] and look at the
[04:52] gap between the
[04:53] lowest and the
[04:54] highest scores. On
[04:56] our new eval, the
[04:57] score is around 70%
[04:59] and the gap is about
[05:00] four points.
[05:01] From now on, we only
[05:02] keep a change if the
[05:03] score goes up by
[05:05] more than [음악] that.
[05:06] >> 블로그 글에 따르면 스케일은 기준
[05:08] 점수를 잴 때 몇 가지를 같이
[05:10] 봅니다. [음악] 같은 답을
[05:12] 채점자에게 두 번 보여줘서 판정이
[05:14] 바뀌는지 보고 시간 초과나 API
[05:16] 오류, 중간에 잘린 답이 있는지도
[05:18] 봅니다.
[05:19] 기계 고장이 실력 차이처럼 보이지
[05:21] 않게 요. 그리고 [음악]
[05:22] 기준 점수가 이미 95%쯤이면 더
[05:25] 오를 자리가 없으니 비용이나 속도를
[05:27] 목표로 삼으라고 권합니다.
[05:29] 네 번째 함정은 과적합입니다.
[05:31] 기출문제 답만 외운 학생을 떠올려
[05:33] 보세요. 같은 문제는 다 맞지만 새
[05:36] 문제 앞에선 무너집니다.
[05:38] >> The fourth problem
[05:39] is overfitting.
[05:41] Hill climbing uses
[05:42] the same questions
[05:42] every [음악] round, so
[05:44] some changes only
[05:45] help with those
[05:46] exact questions. Say
[05:48] the assistant keeps
[05:49] failing one about
[05:50] smashed mugs.
[05:52] Adding an example
[05:53] reply to the prompt
[05:54] raises the score but
[05:55] may not help in
[05:56] production. To catch
[05:58] overfit
[05:59] >> 블로그 글의 예가 더 있습니다. 시험
[06:01] 문제에 글자 인식이 필요한 문제가
[06:02] 많으면 AI는 앱에 글자 [음악]
[06:04] 인식 도구를 붙입니다. 실제 손님에겐
[06:07] 거의 필요 없는데도요. 읽은 실패마다
[06:09] 땜질을 하나씩 붙이는 [음악] 것도
[06:11] 마찬가지입니다. 앱이 손님이 아니라
[06:13] 시험지 모양에 맞춰지는 거예요.
[06:15] [음악]
[06:15] >> Randomly split your
[06:16] inputs into a train
[06:18] set and a test set.
[06:20] Let Claude read the
[06:21] Train set only, but
[06:22] score each change on
[06:24] both. The test score
[06:25] shows whether a.
[06:26] Change carries over
[06:27] to the new [음악]
[06:27] inputs.
[06:28] So, keep a change
[06:29] only if both scores
[06:31] go up by more than
[06:32] the noise. Let's try
[06:34] that for three
[06:34] rounds using the
[06:35] skill. One change
[06:36] [음악] adds example
[06:37] replies and only
[06:38] raises the train
[06:39] score, so it's
[06:40] undone.
[06:41] The other two raise
[06:42] both, so they're
[06:43] kept, and the test
[06:44] score goes from 70
[06:46] >> 블로그 글은 막는 법을 세 가지로
[06:48] 정리합니다. [음악] 문제를 연습용과
[06:51] 시험용으로 나누고, 실패한 답을
[06:53] 프롬프트에 그대로 붙이지 말고,
[06:55] 정답은 AI 손 닿지 않는 곳에
[06:57] 두라는 겁니다.
[06:58] 모델이 평가의 정답을 직접 찾아내는
[07:00] 일도 [음악] 있기 때문입니다.
[07:01] 마지막 함정은 맛 바꾸기입니다.
[07:04] 하나를 얻으려다 다른 하나를 몰래
[07:06] 잃는 거죠. 답이 좋아졌으니 이제
[07:08] 비용을 줄이고 싶습니다. 그런데
[07:11] 비용만 재면 답을 망치는 변경도
[07:13] 비용만 줄면 통과돼요. 그래서 목표는
[07:16] 하나만 정하고 나머지에는 바닥선을
[07:19] 줍니다. 이보다 나빠지면 안 되는
[07:21] 최저선이에요.
[07:22] >> Our test score is 85
[07:24] and a four-point
[07:25] drop could be noise.
[07:26] So our floor is [음악]
[07:28] 81. We run three
[07:30] more rounds and each
[07:31] change cuts the
[07:32] cost.
[07:33] First, we lower the
[07:34] assistant's effort
[07:35] Level. Then we
[07:36] switch to a cheaper
[07:37] model. The score
[07:38] stays above 81, so
[07:40] we keep both. But
[07:41] lowering the effort
[07:42] again takes us below
[07:43] the floor, so we
[07:44] undo that change.
[07:45] >> 블로그 글에는 실제 사례가 있습니다.
[07:48] 엔트로픽 내부의 고객 지원 시험에서
[07:50] 처음엔 오퍼스 4.8로 정확도
[07:53] 74.4%,
[07:55] 문의 한 건에 4.6센트가
[07:57] 들었습니다.
[07:58] 프롬프트를 정리하고 오퍼스 5.5를
[08:01] 낮은 노력으로 돌리자 87.8%에
[08:04] 1.9센트. 한 단계 아래 소네트로
[08:07] 내려도 정확도는 [음악] 비슷했고
[08:09] 비용은 1센트. 규칙을 다듬자
[08:12] 98.9%까지 올랐습니다. 따로
[08:15] 떼어둔 시험 문제 14개에서도
[08:17] 78.6%가 90.5%로 올랐습니다.
[08:20] 비용은 처음에 약 5분의 1이었고요.
[08:23] 엔트로픽은 이 방법을 자기 스킬에도
[08:25] 써봤습니다. 클로드 API 스킬이
[08:27] API 코드를 제대로 쓰는지 재는
[08:29] 시험에서 처음 점수는 66%였습니다.
[08:32] 빠진 기능 여덟 개를 채우자 74%.
[08:35] 자바와 시샵 표의 오류를 고치자
[08:37] 77%가 됐습니다. 그러다 점수가 두
[08:40] 라운드째 멈춥니다. 이때 클로드는
[08:42] 고치지 않고 남은 실패를 원인별로
[08:45] 나눠봤습니다.
[08:46] 내용은 스킬에 다 있었습니다. 문제는
[08:48] 클로드가 예전에 배운 옛날 API
[08:50] 모양을 기억대로 쓰고 있었던 거예요.
[08:53] 그래서 옛날 모양과 지금 모양을
[08:55] 짝지은 표를 스킬 맨 위에 넣었고
[08:57] 점수는 80%가 됐습니다.
[08:59] 끝까지 안 오르는 문제는 채점 기준
[09:01] 쪽을 의심했습니다. 실제로 문서와
[09:03] 어긋난 채점 기준을 고치고 나서 약
[09:05] 88%에 닿았습니다. [음악] 정리해
[09:07] 보겠습니다. 채점 기준은 분명하게,
[09:09] 질문은 실제 손님에게서, 노이지는
[09:12] 먼저 제거. 시험용 문제는 따로
[09:14] 떼어두고 다른 목표에는 바닥선을
[09:16] 둡니다. 엔트로픽이 직접 정리한 다섯
[09:18] 가지입니다. [음악]
[09:19] >> Added a floor. We're
[09:21] practically closer
[09:22] to the real thing.
[09:23] Let's ask the
[09:24] deliver question
[09:25] again. The date is
[09:26] back [음악] in the
[09:27] first sentence like
[09:28] before. The eval
[09:29] score went up, but
[09:30] this time our
[09:31] assistant got better
[09:32] and the cost went
[09:34] >> 점수는 진짜 손님을 작게 줄여 놓은
[09:36] 모형일 뿐입니다. 모형이 진짜를
[09:38] 닮을수록 [음악] 점수가 오를 때
[09:40] 앱도 같이 좋아집니다. 여러분이 보고
[09:43] 있는 AI 점수는 [음악] 지금 진짜
[09:44] 손님을 재고 있나요?

## 트랜스크립트 — en-orig (내레이션 자리는 영어 더빙 ASR(인용하지 않음), 발췌 자리는 같은 영어 원음(09:33 *the cost went down* 은 이 트랙만 끝까지 잡음))

[00:00] The score went up to 91%, but the AI
[00:03] actually got worse. This is a scene
[00:06] Anthropic showed directly in their
[00:07] official video. They had Claude Code
[00:09] manage a shopping mall support AI and
[00:11] improved its score.
[00:13] However, for customers asking about
[00:15] shipping, the date that used to be in
[00:17] the first sentence got buried in the
[00:19] third paragraph.
[00:20] >> If our score went up, but our assistant
[00:22] got worse.
[00:24] Let's
[00:25] >> What if the score of the AI I built is
[00:27] deceiving me just like this? Let's look
[00:29] at the five traps identified by
[00:31] Anthropic one by one. Before looking at
[00:33] the traps, we first need to know where
[00:34] this score comes from.
[00:36] The thing that produces that score is an
[00:38] "eval," or evaluation in plain terms. An
[00:39] eval is a test paper for an AI app. We
[00:42] collect questions customers might ask
[00:44] and have the support AI answer them one
[00:45] by one.
[00:47] Then, another AI acts as a grader and
[00:49] scores the answers using a pre-written
[00:51] checklist. The ratio of items passed is
[00:53] the score. But this test paper is not a
[00:56] real customer.
[00:57] Real customers are much more diverse and
[00:59] harder to predict. So, we created a
[01:01] small-scale model. Anthropic calls this
[01:04] a "proxy," an indicator that stands in
[01:06] for the real service.
[01:08] The method for raising the score is hill
[01:10] climbing. Like climbing a hill in the
[01:12] fog, you take a step, and if it gets
[01:14] higher, you stay there.
[01:16] >> To raise the score, we use a loop called
[01:18] hill climbing.
[01:20] Each round, Claude reads the replies
[01:22] that failed the check, edits the
[01:24] assistant's prompt, runs the eval again
[01:26] , and keeps the change if the score goes
[01:29] up.
[01:30] The idea is that production gets better
[01:33] too, but hill climbing only measures the
[01:35] proxy, not the real thing. So a change
[01:38] that's worse for customers can still
[01:39] look like a win.
[01:42] In our case, the eval mistook longer
[01:44] replies for better ones.
[01:46] >> This process is illustrated in the
[01:48] Anthropic blog post linked in the video
[01:50] description. Claude reads only the
[01:51] failed answers and forms a hypothesis.
[01:53] And it fixes just one thing per round.
[01:56] If you change many things at once, you
[01:58] can't tell what actually raised the
[01:59] score.
[02:00] The features are used via the Claude API
[02:02] skill included in Claude Code.
[02:04] First, get the latest version with
[02:06] Claude update, create a test paper with
[02:07] build eval, and raise the score with
[02:09] hill climb.
[02:11] It is for apps using the Claude API, but
[02:13] you can also ask it to adapt to your own
[02:15] project. The first trap is vague grading
[02:18] criteria. If a teacher grades based on "
[02:20] was it written diligently," a longer
[02:22] answer will simply win.
[02:24] >> The first problem is that one of our
[02:27] checks is vague. It asks whether the
[02:29] reply is thorough and helpful, so the
[02:31] grader has to decide what that means.
[02:34] The long reply looks more thorough, so
[02:36] it passes and the short one fails.
[02:39] To catch this, read some replies and
[02:41] look for grades you disagree with. We
[02:43] find a few, so we replace the vague
[02:46] check. The new one asks whether the
[02:48] reply leads with what the customer needs
[02:50] .
[02:51] Now the short reply gets the better
[02:54] grade.
[02:54] >> The blog post is more specific. It
[02:57] suggests writing grading criteria as
[02:59] true-or-false statements rather than a 1
[03:01] -to-5 scale.
[03:03] And it says the model doing the grading
[03:04] should be different from the model being
[03:06] tested. It’s like a student not grading
[03:08] their own exam paper. The second trap is
[03:11] made-up questions. If the question
[03:13] creator only relies on imagination,
[03:14] unexpected questions from real customers
[03:16] get left out.
[03:18] >> The second problem is that our evals
[03:20] inputs are made up. We wrote them from
[03:23] our website's FAQ. So they only cover
[03:26] what we could think of mostly the happy
[03:28] path. In production, customers run into
[03:31] edge cases like changing the address on
[03:33] an order that's already shipped.
[03:36] Nothing in our eval tests that, so the
[03:38] assistant can get it wrong and still
[03:41] score well. To fix this, use real inputs
[03:43] from production.
[03:45] With this skill, we can take the
[03:47] questions from past support chats,
[03:49] making sure to remove any personal
[03:51] details. Now our eval covers more edge
[03:53] cases like the change of address.
[03:56] >> The blog post provides an order for
[03:58] where to source your questions. First is
[04:00] real conversation logs, second is
[04:02] reports and customer inquiries.
[04:04] Third is five to ten manually written
[04:06] ones, and last are questions generated
[04:09] by looking at code.
[04:10] It means made-up questions should come
[04:12] last. Conversely, there is something to
[04:13] be careful about as well.
[04:15] It says that if you only pick problems
[04:16] the current model gets wrong, the test
[04:18] will only target that model's weaknesses
[04:20] . So it suggests picking problems that
[04:22] are hard for humans and only including
[04:23] them when you can explain why they are
[04:25] difficult.
[04:26] The third trap is noise. When you step
[04:28] on a scale three times, the numbers are
[04:30] slightly different, right? AI scores are
[04:32] the same.
[04:33] >> The third problem is noise.
[04:35] The assistant and the grader both use AI
[04:38] models, so the score varies slightly
[04:40] each run, even when nothing has changed
[04:43] . A change that didn't help could then
[04:45] be kept because it's called higher by
[04:47] chance.
[04:48] To measure that noise, run the same Eval
[04:51] a few times and look at the gap between
[04:53] the lowest and the highest scores. On
[04:56] our new eval, the score is around 70%
[04:58] and the gap is about four points.
[05:02] From now on, we only keep a change if
[05:04] the score goes up by more than that.
[05:06] >> According to the blog post, Scale looks
[05:08] at several factors together when
[05:10] measuring baseline scores. Show the
[05:12] grader the same answer twice to see if
[05:14] the verdict changes, and check for
[05:16] timeouts, API errors, or truncated
[05:18] responses.
[05:19] This prevents machine glitches from
[05:20] looking like skill differences. And if
[05:22] the baseline score is already around 95
[05:24] %, since there's little room to improve
[05:26] , I suggest setting cost or speed as the
[05:28] goal.
[05:29] The fourth trap is overfitting. Think of
[05:32] a student who just memorized the answers
[05:33] to past exam papers. They get the same
[05:35] questions right, but crumble when faced
[05:37] with new ones.
[05:38] >> The fourth problem is overfitting.
[05:41] Hill climbing uses the same questions
[05:43] every round, so some changes only help
[05:46] with those exact questions. Say the
[05:48] assistant keeps failing one about
[05:50] smashed mugs.
[05:52] Adding an example reply to the prompt
[05:54] raises the score but may not help in
[05:56] production. To catch overfit
[05:59] >> There are more examples in the blog post
[06:00] . If many test questions require
[06:02] character recognition, the AI adds a
[06:04] character recognition tool to the app.
[06:06] Even though actual users hardly need it
[06:08] at all. Patching every failure you see
[06:10] is exactly the same thing. The app is
[06:12] being tailored to the test paper, not
[06:14] the user.
[06:15] >> Randomly split your inputs into a train
[06:18] set and a test set.
[06:20] Let Claude read the Train set only, but
[06:23] score each change on both. The test
[06:25] score shows whether a. Change carries
[06:27] over to the new inputs.
[06:29] So, keep a change only if both scores go
[06:31] up by more than the noise. Let's try
[06:34] that for three rounds using the skill.
[06:36] One change adds example replies and only
[06:38] raises the train score, so it's undone.
[06:42] The other two raise both, so they're
[06:44] kept, and the test score goes from 70
[06:46] >> The blog post summarizes three ways to
[06:48] prevent this.
[06:50] Divide questions into practice and test
[06:52] sets, don't just paste failed answers
[06:54] into the prompt, and keep the correct
[06:55] answers out of the AI's reach.
[06:58] This is because the model sometimes
[07:00] finds the evaluation's correct answers
[07:01] itself. The last trap is the trade-off.
[07:04] It’s when you try to gain one thing but
[07:06] secretly lose another. The answers have
[07:08] improved, so now you want to reduce
[07:09] costs.
[07:10] But if you only measure cost, even a
[07:12] change that ruins the answers will pass
[07:14] if it just lowers the cost. So, pick
[07:16] only one primary goal and set a floor
[07:18] for the others. It’s a minimum threshold
[07:20] that shouldn't be crossed.
[07:22] >> Our test score is 85 and a four-point
[07:25] drop could be noise. So our floor is 81
[07:29] . We run three more rounds and each
[07:31] change cuts the cost.
[07:33] First, we lower the assistant's effort
[07:35] Level. Then we switch to a cheaper model
[07:38] . The score stays above 81, so we keep
[07:40] both. But lowering the effort again
[07:42] takes us below the floor, so we undo
[07:44] that change.
[07:45] >> There are real-world examples in the
[07:47] blog post. In Anthropic's internal
[07:50] customer support test, Opus 4.8
[07:52] initially achieved 74.4%accuracy at a
[07:55] cost of 4.6 cents per inquiry.
[07:58] After refining the prompts and running
[08:01] Opus 5.5 with lower effort, it reached
[08:04] 87.8%at 1.9 cents. Even when stepping
[08:07] down to Sonnet, the accuracy remained
[08:08] similar while the cost dropped to 1 cent
[08:10] . Refining the rules boosted performance
[08:13] up to 98.9%. For the 14 set-aside test
[08:16] questions, accuracy also rose from 78.6
[08:19] %to 90.5%.
[08:21] The cost was about one-fifth of the
[08:23] original. Anthropic applied this method
[08:25] to their own skills as well. In a test
[08:27] measuring whether the Claude API skill
[08:29] uses API code correctly, the initial
[08:31] score was 66%. Filling in eight missing
[08:34] functions brought it to 74%. Fixing
[08:36] errors in the Java and C#tables brought
[08:39] it to 77%. Then, the score stalled for
[08:41] two rounds. At this point, Claude didn't
[08:43] fix the code, but instead categorized
[08:44] the remaining failures by cause.
[08:46] The information was already in the skill
[08:48] . The problem was that Claude was
[08:49] relying on its memory of the old API
[08:51] format it had learned previously. So,
[08:53] they added a table mapping the old
[08:55] formats to the current ones at the top
[08:56] of the skill, and the score reached 80%
[08:58] .
[08:59] For the issues that wouldn't improve,
[09:00] they suspected the grading criteria.
[09:02] After correcting the grading criteria
[09:04] that were inconsistent with the
[09:05] documentation, it reached about 88%.
[09:07] Let's summarize. Make grading criteria
[09:09] clear, use questions from real customers
[09:11] , and remove noise first.
[09:13] Set aside test questions and establish a
[09:15] baseline for other goals. These are the
[09:17] five points Anthropic organized
[09:19] themselves.
[09:19] >> Added a floor. We're practically closer
[09:22] to the real thing.
[09:23] Let's ask the delivery question again.
[09:26] The date is back in the first sentence
[09:28] like before. The eval score went up, but
[09:30] this time our assistant got better and
[09:32] the cost went down.
[09:34] >> A score is just a scaled-down model of a
[09:36] real customer. The more the model
[09:39] resembles reality, the more your app
[09:40] improves as the score rises. Is the AI
[09:43] score you are looking at really
[09:44] measuring actual customers?
