---
title: "Tech Bridge — 클로드 코드 스킬을 전부 지웠습니다 (Owain Lewis, 한국어 해설): 한 프로젝트에 두 개의 규칙 · 이미 아는 일까지 가르치면 · 스킬을 줬는데 읽지 않았다 · 폴더 하나가 문서 한 장으로 · 단일 검사 스크립트 · 뺐을 때 티가 날까 · 어떤 스킬을 남길까"
type: source
tags: [owain-lewis, agent-skills, claude-code, antigravity, agents-md, instruction-conflict, stale-instructions, git-worktree, micromanagement, swe-skills-bench, vercel, skill-discovery, workflow-md, machinist, deterministic-script, quality-checks, skill-ablation, blind-comparison, uber, skill-evals, commentary-format, korean-narration, original-audio-excerpts, video]
source-url: https://www.youtube.com/watch?v=anKf211qLsQ
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Owain Lewis, *I Deleted ALL My Claude Code Skills* `xFBAekrNIPs` (위키 미열람)
date-published: 2026-12-19
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 클로드 코드 스킬을 전부 지웠습니다 (Owain Lewis)

[[tech-bridge|Tech Bridge]]의 **9:18 한국어 해설, 공식 챕터 8.** [[owain-lewis|Owain Lewis]](신규)가 새 개발 환경([[antigravity|Antigravity]])으로 옮기면서 [[agent-skills|스킬]]을 전부 지운 이야기를 따라간다. 줄기는 제목 첫 챕터 그대로 — *스킬 대신 그냥 코드를 쓰세요.* 매번 빠짐없이 돌려야 할 검사는 스크립트 하나로 묶고, 스킬은 **같은 일을 스킬 있이 · 없이 시켜 결과를 비교** 해서 남길지 정한다. 새 모델에서는 맨손으로 먼저 시켜 보고 꼭 필요한 것만 다시 넣는다 — [[bare-model-baseline]](신규).

해설의 첫 문장: *"스킬 대신 그냥 코드를 쓰세요."*(00:00)

해설의 맺음: *"매번 빠짐없이 돌려야 할 검사는 코드로 묶어두세요. 그리고 같은 일을 시켜봤을 때 내 마음에 드는 결과를 꾸준히 내주는 스킬이라면 그건 남길 이유가 있습니다."*(08:55~09:05)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션, `en-orig`는 영어 **더빙의 ASR** 이다. 한국어 인용은 전부 ko-orig다.
>
> ⭐ **원음 발췌 네 곳이 캡션에 있다.** 00:03~00:08 · 02:18~02:39 · 05:46~06:07 · 07:08~07:20(합쳐 약 55초)은 ko-orig · en-orig 모두에 **영어 원음** 이 잡혔다. 아래 영어 인용은 이 네 곳뿐이고 en-orig로 대조했다. 그 밖의 *루이스는 … 합니다* 꼴은 내레이션이 옮긴 말이다.
>
> ⭐ **무캡션 구간이 없다.** 영상 전체가 캡션에 덮여 있다.
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`xFBAekrNIPs`) · SWE-Skills-Bench 논문 · Vercel 글을 열지 않았다.

## 1. 스킬 대신 그냥 코드를 쓰세요 (00:00~00:21)

- 원음: *"I moved on to gravity recently and I decided just to remove all of my skills completely and start from fresh."*(00:03~00:07)[=Antigravity — 원음 ASR은 *gravity* 로만 잡았다] → [[antigravity]] · [[bare-model-baseline]]

## 2. 한 프로젝트에 두 개의 규칙 (00:21~01:36)

- *"오원 루이스가 자기 프로젝트를 열어봤더니 한쪽에선 PR을 열고 자동 검사를 통과하라는데 다른 쪽에선 바로 합치라고 합니다."*(00:08~00:15)[=Owain Lewis]
- AGENTS.md: *"여기 에이전트 MD라는 파일이 있습니다. 이 프로젝트에 들어온 AI가 작업 전에 읽는 안내서예요."*(00:18~00:24)[=AGENTS.md] — PR을 열고, CI 검사를 통과해야 합칠 수 있다.
- 충돌: *"그런데 같은 프로젝트에서 일하는 자동화 도구의 절차를 읽어보세요."*(00:45~00:49) *"내 컴퓨터에서 원래 코드에 곧바로 합칩니다. PR도 안 열고 방금 말한 검사도 안 기다려요."*(00:50~00:53) *"한쪽을 충실하게 따르면 다른 쪽 규칙을 어기게 됩니다."*(01:01~01:03)
- 질문: *"여기서 지시를 더 잘 따르는 모델로 바꾸면 해결이 될까요?"*(01:04~01:06) *"루이스가 클로드 코드로 지시 파일을 쭉 훑어보다가 찾아낸 게 이 충돌이었습니다."*(01:06~01:12)[=Claude Code]
- **낡은 지시**: *"이 사람은 원래 고 언어로 짰던 프로그램을 러스트로 다시 만들었습니다."*(01:15~01:19)[=Go · Rust] *"예전에 쓰던 파일은 이제 없어요. 그런데 안내서엔 아직도 그 파일을 보라는 얘기가 남아 있었습니다."*(01:20~01:24) *"이사하고 나서 택배 받을 주소를 안 바꿔 놓은 셈이죠."*(01:26~01:28)

## 3. 이미 아는 일까지 가르치면 (01:36~02:40)

- 스킬이란(내레이션): *"그래서 설명을 파일에 넣어두고 그 일이 생기면 AI가 꺼내 읽게 합니다."*(01:41~01:47)
- worktree 예: *"깃에서는 워크트리라는 기능을 쓰면 돼요."*(01:56~01:58)[=git worktree] *"루이스가 요즘 코딩 모델은 이 기능을 이미 잘 씁니다."*(01:59~02:02) ⚠️ 앞부분 말이 빠져 있다(더빙 *Lewis says that*).
- 가르칠 것은 사정: *"오히려 알려줘야 할 건 우리 팀이 그 폴더를 어디에 두기로 했는지 같은 사정이겠죠."*(02:10~02:13)
- 원음 — **마이크로매니지먼트**: *"So the bad way to manage people is to micromanage them and tell them exactly how to do every single task."*(02:18~02:22) *"As models get more capable and as people get more capable, this is a terrible way to to basically manage things in general because you're constraining the creativity of that person or that model"*(02:24~02:32) *"and you're missing out on potential ways to solve the problem that you didn't think of yourself."*(02:34~02:38) → [[goal-level-delegation]]

## 4. 스킬을 줬는데 읽지 않았다 (02:40~03:52)

- **SWE-Skills-Bench**(설명란 arXiv 2603.15401): *"이걸 알아보려고 같은 종류의 개발 과제를 스킬이 있을 때와 없을 때로 나눠서 비교한 연구가 있습니다."*(02:42~02:49) *"실험에 쓴 스킬 아흔여덟 개 가운데 아흔두 개에선 통계적으로 의미 있는 차이를 찾지 못했습니다."*(02:51~02:55)
- 해석의 유보: *"이걸 보고 아흔두 개가 전부 쓸모없다고 결론 내리긴 어려워요."*(02:57~02:58) *"설명서를 끝까지 읽고도 일이 잘 안 풀린 걸까요? 아니면 설명서가 있는 줄도 모르고 그냥 일을 끝낸 걸까요?"*(03:02~03:08)
- **Vercel 실험**: *"버셀은 자기들이 만든 웹 개발 도구에 새로 생긴 기능을 가지고 문제를 냈습니다."*(03:12~03:16)[=Vercel] *"그래서 최신 사용법을 찾아볼 수 있게 스킬을 준비해 줬습니다."*(03:21~03:23) *"그런데 스킬을 써 보라고 따로 일러주지 않았을 때 평가 사례의 56%에서 AI는 그 스킬을 한 번도 열지 않았어요."*(03:23~03:31) → [[vercel]]
- 목차: *"AI가 처음부터 읽는 안내서에 짧은 목차를 넣었어요. 어떤 설명이 어디 있는지만 미리 알려 준 겁니다."*(03:33~03:39) *"버셀의 이 테스트에선 목차를 미리 보여 준 쪽이 더 잘 풀었습니다."*(03:48~03:51) ⚠️ 점수 차는 캡션에 없다.

## 5. 폴더 하나가 문서 한 장으로 (03:52~05:37)

- *"이 사람은 안티 그래비티로 갈아타면서 예전 스킬을 그대로 옮겨가지 않았습니다."*(03:53~03:59)[=Antigravity]
- **맨손 먼저**: *"처음부터 다 챙겨주면 새 모델이 혼자 어디까지 하는지 알 길이 없어요."*(04:00~04:03) *"일단 맨손으로 한번 시켜봅니다. 그러다 꼭 필요한 게 보이면 그때 하나씩 다시 넣는 거예요."*(04:04~04:10) → [[bare-model-baseline]]
- 스킬 고르기의 부담: *"그러면 일을 하나 끝낼 때마다 다음에 무슨 스킬을 꺼낼지도 결정해야 하죠."*(04:14~04:18)
- **workflow.md**: *"루이스가 그 자리에 남긴 건 워크플로우 MD라는 문서 한 장입니다."*(04:18~04:21)[=workflow.md] 순서 — 브랜치 → 문제를 재현하는 테스트 먼저 → 검사 프로그램 → *"그 다음엔 방금까지 작업한 AI 말고 다른 AI를 불러서 바뀐 코드를 읽힙니다."*(04:47~04:52) *"이때 뭘 봐야 하는지는 콕 집어줘요."*(04:52~04:54) → 팀 양식의 PR → 서버 검사 통과 후 리뷰 요청 표시.
- 양식이 있으면: *"PR을 어떤 모양으로 쓰면 되는지 이미 양식이 있는데 그 양식을 다시 풀어서 지시문에 쓸 이유가 있을까요?"*(05:16~05:22)
- **Machinist**: *"루이스가 보여주는 머시니스트라는 도구가 그 일을 합니다."*(05:26~05:29)[=Machinist] *"작업 공간을 만드는 방식은 매번 똑같이 두고 그 안에서 문제를 어떻게 풀지는 AI에게 맡겨요."*(05:29~05:34) → [[deterministic-agent-pipeline]]

## 6. 실행은 성공했는데 문제가 남았다 (05:37~07:00)

- 원음 — **단일 진입점**: *"So for example, if you're running code quality checks, you might have a formatter, you might have a linter, you might have a type checker, you might have local unit tests that you want to run."*(05:47~05:56) *"So instead of telling your agents to run the formatter, run the linter, run the type checker, run the tests, you can just put all of them in a single entry point or a single deterministic script."*(05:57~06:06)
- *"이제 AI한테는 이 파일을 실행하고 거기서 나온 문제를 고치라고 하면 돼요."*(06:08~06:12) *"어떤 검사를 어떤 순서로 돌릴지는 파일 안에 이미 적혀 있습니다."*(06:12~06:16)
- **성공 ≠ 문제 없음**: *"잠시 뒤에 루이스가 실행이 성공했다고 말합니다."*(06:23~06:26) *"가져다 쓰는 외부 프로그램에서 보안 문제가 두 개 나왔다는 겁니다."*(06:31~06:34) *"검사가 끝날 때까지 잘 돌아갔다는 말과 검사에서 아무것도 안 나왔다는 말은 이렇게 다를 수 있어요."*(06:34~06:40)
- *"그러자 AI가 문제가 된 패키지의 버전을 올려요."*(06:43~06:45) ⚠️ 도구 이름 *바이트* 는 판독 미정.

## 7. 뺐을 때 티가 날까 (07:00~08:39)

- *"루이스가 우버의 스킬 평가 방식에서 가져온 아이디어가 있습니다."*(07:04~07:06)[=Uber] → [[uber]]
- 원음: *"So basically run a task once, do it without the skill, and then compare it with running it with the skill and see if there's actually a benefit or see which output you prefer."*(07:08~07:16) *"It's one way to do some kind of testing."*(07:16~07:18) → [[skill-evals]]
- 문장 단위로도: *"스킬 하나를 통째로 뺐다 넣어볼 수도 있고, 그 안에 있는 문장을 조금씩 빼볼 수도 있습니다."*(07:21~07:25)
- 코드 리뷰 스킬 줄이기: *"같은 말이 반복되거나 모델이 이미 아는 내용을 빼달라고 합니다."*(07:28~07:33) *"대신 제대로 했는지 확인할 수 있는 지시는 남겨달라고 해요."*(07:34~07:35) *"잃은 두 줄이 쉰 네 줄로 줄었습니다."*(07:37~07:39)[=여든두 줄이 쉰네 줄로 — 더빙] *"정말 궁금한 건 줄이고 나서도 예전처럼 문제를 잘 잡아내느냐겠죠."*(07:42~07:46) ⚠️ 줄인 뒤의 성능 비교 결과는 캡션에 없다.
- **블라인드 비교**: *"루이스가 만든 비교 도구에 유튜브 썸네일이 두 줄로 나옵니다."*(07:50~07:52) *"어느 쪽에 스킬을 썼는지는 가려놨어요."*(07:54~07:55) *"루이스는 아래쪽을 고릅니다."*(08:07) *"표시를 열어보니 정말 아래쪽의 스킬을 썼습니다."*(08:14~08:16)
- 두 가지 검사의 혼용: *"내 취향이 살아있는지는 두 결과를 놓고 직접 골라요. 반면에 글자가 엉뚱한 위치에 놓였는지는 따로 짜 둔 코드로 검사합니다."*(08:21~08:30)
- *"어느 쪽에 스킬을 썼는지 알기 전에 내가 실제로 올리고 싶은 글부터 고르는 거죠."*(08:34~08:38)(LinkedIn 글)

## 8. 어떤 스킬을 남길까 (08:39~09:18)

- *"처음에 스킬을 전부 지웠다는 사람한테도 다시 쓸 만한 스킬이 있었네요."*(08:38~08:43)
- 질문: *"그걸 빼고 어제 했던 일을 다시 시켜보면 어느 쪽이 스킬을 쓴 결과인지 알아보실 수 있을까요?"*(08:48~08:53)
- 맺음: *"매번 빠짐없이 돌려야 할 검사는 코드로 묶어두세요."*(08:55~08:57)

## 위키의 읽기

- 스킬이 **세 가지 다른 일** 로 나뉜다: ① 모델이 이미 아는 일(worktree) — 빼라, ② 매번 똑같이 돌려야 하는 일(포맷터 · 린터 · 타입 검사 · 테스트) — **스크립트로** 옮겨라([[deterministic-agent-pipeline]] · [[hard-vs-soft-enforcement]]), ③ 결과의 결이 취향에 달린 일(썸네일 · LinkedIn 글) — **블라인드 비교로 이기는 것만** 남겨라([[skill-evals]]). 영상은 이 셋을 순서대로 보여 준다. ⚠️ 이 분류는 위키의 정리다.
- *스킬을 줬는데 읽지 않았다* 는 [[agent-skills]]의 *점진적 공개* 가 전제하는 **발견** 단계가 실패하는 경우다. Vercel의 해법(첫 안내서에 짧은 목차)은 스킬 본문이 아니라 **위치 지도** 를 항상 보이는 곳에 두는 것 — 12-04 업로드의 Kent C. Dodds가 AGENTS.md를 *무슨 프로젝트인지 · 어떻게 검증하는지 · 더 볼 문서의 지도* 로 제한한 것과 같은 방향이다.
- **지시 충돌과 낡은 지시** 는 *지시를 더 잘 따르는 모델* 로 풀리지 않는다 — 충실할수록 다른 쪽을 어긴다. 지시를 줄일수록 충돌할 면도 줄어든다는 것이 *전부 지웠다* 의 실용적 근거다.
- *성공했다* 와 *아무것도 안 나왔다* 의 구분은 검사 스크립트의 **종료 상태와 출력** 을 따로 봐야 한다는 이야기다 — 에이전트에게 *돌려라* 가 아니라 *나온 문제를 고쳐라* 로 시키는 까닭.

## ⚠️ 유보

- 한 사람의 개인 작업 환경 이야기다. 스킬을 지운 뒤의 효과를 잰 수치는 없다 — 블라인드 비교는 본인 취향 기준의 몇 건이다.
- SWE-Skills-Bench(98개 중 92개)와 Vercel(56%)의 수치는 내레이션이 옮긴 대로다. 두 실험의 설계 · 모델 · 점수 차는 캡션에 없다.
- 제목은 *클로드 코드 스킬* 인데 원음은 Antigravity로 옮겼다고 말한다 — 어느 도구의 스킬을 지웠는지, 두 도구를 함께 쓰는지는 캡션으로 정할 수 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[owain-lewis]](신규)
- 조직 · 제품: [[antigravity]] · [[claude-code]] · [[vercel]] · [[uber]] · Machinist · SWE-Skills-Bench
- 개념: [[bare-model-baseline]](신규) · [[agent-skills]] · [[skill-evals]] · [[deterministic-agent-pipeline]] · [[goal-level-delegation]] · [[hard-vs-soft-enforcement]]

## References

- 영상: https://www.youtube.com/watch?v=anKf211qLsQ (raw: `01.raw/articles/2026-12-19_클로드 코드 스킬을 전부 지웠습니다.md`)
- 설명란 링크(위키 미열람): *Owain Lewis | I Deleted ALL My Claude Code Skills* `xFBAekrNIPs` · SWE-Skills-Bench arXiv 2603.15401 · Vercel *agents-md-outperforms-skills-in-our-agent-evals*
- [[tech-bridge]] · [[owain-lewis]] · [[bare-model-baseline]] · [[agent-skills]] · [[skill-evals]]
