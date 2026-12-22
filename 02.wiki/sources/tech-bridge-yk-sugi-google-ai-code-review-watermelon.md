---
title: "Tech Bridge — 구글이 알려준 AI 코드 리뷰법, 20만 줄은 한 줄씩 읽지 않는다 | YK Sugi (한국어 해설): 먼저 쪼갤 수 있는지 · 수박 비유 · 원샷 자동 리뷰 · 대화형 리뷰 · TESTING.md · 구조 그림과 영상 · 자동 화면 검사 · PR을 귀로 듣기 · 프로젝트마다 칼이 다르다"
type: source
tags: [yk-sugi, cs-dojo, google-cloud, code-review, ai-generated-code, large-pr, small-pr, watermelon, one-shot-review, conversational-review, antigravity, testing-md, multimodal-review, repo-walkthrough, diagrams, visual-qa, gemini-4-hydrogen, gemini-4-carbon, audio-review, tmux, commentary-format, korean-narration, original-audio-captioned, video]
source-url: https://www.youtube.com/watch?v=5PPj7fY4fD4
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 YK Sugi(CS Dojo), Google Cloud Tech 영상 `otF2zoef_b4` (위키 미열람)
date-published: 2026-12-18
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 구글이 알려준 AI 코드 리뷰법, 20만 줄은 한 줄씩 읽지 않는다 (YK Sugi)

[[tech-bridge|Tech Bridge]]의 **8:23 한국어 해설, 공식 챕터 10.** [[google-cloud|Google Cloud]]의 공식 영상 *How to review AI-generated code (6-Step Guide)*(설명란 표기)에서 [[yk-sugi|YK Sugi]](신규, CS Dojo)가 소개한 AI 코드 리뷰법을 따라간다. 줄기는 비유 하나다 — AI가 만든 20만 줄 PR은 한 줄씩 다 읽을 수 없으니, **먼저 쪼갤 수 있는지 묻고, 못 쪼개면 수박처럼 여러 방향으로 잘라 본다**([[watermelon-slicing-review|수박 썰기 리뷰]], 신규). 칼은 여섯 개 — 원샷 자동 리뷰 · 대화형 리뷰 · 테스트 지도(TESTING.md) · 구조 그림과 영상 · 자동 화면 검사 · PR을 귀로 듣기. ⭐ 원본 영상의 영어 원음이 캡션에 그대로 잡혀 화자의 문장을 직접 인용할 수 있다.

해설의 질문: *"AI가 코드를 이만큼 쏟아냈는데 내 승인 버튼은 무엇을 보고 눌러야 할까요?"*(00:14~00:18)

해설의 답: *"하나, 쪼갤 수 있으면 먼저 쪼갭니다. 둘, 못 쪼개면 수박처럼 여러 방향으로 썹니다. 셋, 내 프로젝트에 맞는 칼을 고릅니다."*(08:04~08:11)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)에 **한국어 내레이션과 원본 영상의 영어 원음이 함께** 있다. **인용은 한국어 · 영어 모두 ko-orig다.** 영어 인용은 ASR 그대로 두었다. `en-orig`는 내레이션 자리의 영어 더빙 ASR과 원음 ASR이 섞인 트랙이라 인용하지 않았다(판독 대조용). ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성은 확인하지 못했다.
>
> **무캡션 구간 없음**(ko-orig, `gaps.py` 4.5초 기준).
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. 화자 이름은 캡션에 없다(설명란 · 제목 · tags 표기).
>
> ⚠️ **해설이고 발췌다.** 위키는 원본 영상(`otF2zoef_b4`)을 열지 않았다. Google 자신의 영상이고, 시연은 Google 도구(Gemini · Antigravity · Gemini 4 Hydrogen · Carbon)로 이루어진다.

## 1. AI가 짠 PR 하나에 20만 줄 (00:00~00:22)

- *"코드 20만 줄짜리 PR이 올라왔습니다. 이걸 한 줄씩 다 읽고 승인할 수 있을까요?"*(00:00~00:04) — 원음 *"How do you deal with a PR that's 200,000 lines long?"*(00:06~00:08)
- *"구글 클라우드가 공식 영상에서 직접 내놓은 답은 수박 썰기입니다."*(00:09~00:12)[=Google Cloud]

## 2. 먼저, 정말 20만 줄이어야 할까 (00:22~01:20)

- *"정말 20만 줄이어야 하는지부터 물어보라는 거죠. 2만 줄짜리 PR 열 개로 나눌 수는 없을까요?"*(00:26~00:30) *"5만 줄로도 같은 결과를 낼 수는 없을까요?"*(00:32~00:34)
- 원음: *"Before AI, it was the best practice to keep each PR small, and it is still the best practice."*(00:41~00:46) *"So, definitely look at that aspect first, no matter who generated it"*(00:46~00:51)
- 현실: *"But these days, the reality is it's sometimes difficult to keep your PRs small. Sometimes it's not feasible or realistic."*(00:55~01:02)
- 슬라이드(내레이션): *"오른쪽은 AI 에이전트가 쉬지 않고 돌며 만든 PR입니다. 폴더 하나에 만 줄이 넘게 뽑기도 합니다."*(01:09~01:15)

## 3. 수박 비유 (01:20~01:53)

- *"So personally, I think a code review like eating a watermelon."*(01:20~01:24) *"It used to be the case that you could eat the whole watermelon because each PR, at least... In theory, was small enough to read line by line."*(01:24~01:32) *"But with a large PR, the best you can do is slice it in a few different ways."*(01:33~01:38) → [[watermelon-slicing-review]]
- 내레이션: *"수박 한 통을 한 입에 먹을 수는 없죠. 그래서 칼로 자릅니다. 위에서도, 옆에서도요."*(01:39~01:42) *"PR도 똑같습니다. 구조를 그림으로 보고, 무엇을 테스트했는지 보고, 짧은 요약을 소리로 듣고, 바뀐 곳을 직접 물어봅니다."*(01:44~01:51)

## 4. 칼 1: 원샷 자동 리뷰 (01:53~02:38)

- *"PR을 올리면 제미나이가 열린 PR을 하나하나 읽고 고칠 부분에 댓글을 답니다."*(01:58~02:02)[=Gemini] 예: *"이 댓글은 브랜치 이름에 빗금이 들어가도 주소가 깨지지 않게 인코딩하라고 제안하네요."*(02:02~02:06)
- 원음: *"I consider these systems to be essentially one-shot AI code review systems."*(02:13~02:20) *"And even though these one-shot AI code review systems are great, they're often not sufficient by themselves."*(02:20~02:28) → [[automated-code-review]]
- 내레이션: *"원샷이란 한 번 훑고 댓글을 남기면 끝이라는 뜻입니다."*(02:29~02:31) *"내가 궁금한 걸 이어서 묻는 리뷰는 아닙니다."*(02:35~02:37)

## 5. 칼 2: 대화형 리뷰 (02:38~03:40)

- *"안티그래비티 같은 코딩 에이전트에게 PR 주소를 주고 이렇게 말합니다."*(02:45~02:48)[=Antigravity] *"지금 이 PR을 리뷰하는 중이에요. 파일마다 딱 한 문장으로 요약해 줄래요? 그러면 24개 파일이 한 줄씩 정리되어 돌아옵니다."*(02:49~02:55) → [[antigravity]]
- 원음 — 이어 묻기: *"I want to understand this file better, fetch repo pie."*(03:03~03:05)[=fetch_repo.py 로 보인다] *"But how does it work exactly? How does it actually rank these different files? Can you explain concisely?"*(03:15~03:19)
- *"And then you can go as many rounds as you want to have a deeper understanding of the changes that you made or someone else has made."*(03:21~03:28)
- 내레이션: *"자동 리뷰가 채점이라면 대화형 리뷰는 과외 선생님과 마주 앉는 겁니다."*(03:29~03:33)

## 6. 칼 3: 테스트 지도 (03:40~04:40)

- *"코드를 읽는 대신 무엇을 어떻게 확인했지를 보는 거죠."*(03:41~03:46) 단위 · 통합 · 엔드 투 엔드 테스트를 하나씩 읽을 수도 있다.
- 원음: *"That's totally valid, but you can also generate uh what I like to call testing.md."*(03:58~04:04) *"the idea is it's a summary of how everything has been tested and how to test everything yourself."*(04:08~04:14)
- 구성(내레이션): *"맨 위에는 모든 테스트를 한 번에 돌리는 명령이 있고 그 아래에는 테스트 묶음마다 무엇을 확인하는지가 적혀 있습니다."*(04:15~04:20)
- *"지도를 먼저 보면 길을 잃지 않습니다."*(04:32~04:34)

## 7. 칼 4: 구조 그림 · 영상 (04:40~05:29)

- *"화자는 이걸 멀티모달 코드 리뷰라고 부릅니다. 눈과 귀로 하는 리뷰죠."*(04:43~04:46)
- *"래포 워크스루라는 스킬을 깔고 이 PR 전체를 구조 그림 웹사이트와 영상으로 바꿔달라고 부탁합니다."*(04:50~04:56)[=repo walkthrough, 추정] *"이 스킬은 바로 지금 리뷰하던 그 PR에 들어있던 코드입니다."*(04:57~04:59)
- *"만들어진 사이트에서는 PR이 층층이 나뉘어 보이고 맨 위층에는 사람이 읽는 설명서와 에이전트가 읽는 설명서가 있습니다."*(05:07~05:13) *"지도 앱에서 동네를 확대하듯 구조를 층마다 내려가며 보는 거죠."*(05:19~05:21) → [[compressed-review-surface]]
- *"물론 그림이 없어도 구조에 대해 에이전트에게 그냥 물어봐도 됩니다."*(05:25~05:28)

## 8. 칼 5: 자동 화면 검사 (05:29~06:38)

- *"다섯 번째 칼은 화면 검사입니다."*(05:30)
- **흐름**: *"먼저 제미나이포 하이드로젠이 웹사이트를 휴대폰, 태블릿, 데스크톱 크기로 띄우고 화면을 녹화합니다."*(05:37~05:42)[=Gemini 4 Hydrogen] *"그다음 하이드로젠 비평가 여섯이 영상과 스크린샷을 나눠봅니다."*(05:42~05:45) *"문제를 찾으면 본 작업 쪽에 보고하고 제미나이포 카본이 보고서 여섯 개를 하나로 합칩니다."*(05:49~05:54)[=Gemini 4 Carbon] → [[gemini-4]] · [[agent-visual-qa]]
- 예: *"위쪽 막대가 점수 카드를 덮어서 숫자가 가려졌던 화면이 고친 뒤에는 깨끗하게 보입니다."*(06:00~06:04)
- **수치**: *"실제 UI 버그 서른세 개 중에 하이드로젠은 스물여섯 개를, 제미나이 3.8 플래시는 스물세 개를 찾았습니다."*(06:12~06:17) *"구글 내부 앱 기준이고 결과는 달라질 수 있다는 단서가 붙어 있습니다."*(06:19~06:22)
- 원음의 단서: *"you still need to do QA testing yourself. You still need to click around and make sure everything is good, but it's able to catch a lot of these bugs automatically too."*(06:28~06:38)

## 9. 칼 6: PR을 귀로 듣기 (06:38~07:30)

- *"화자가 혼자 쓰려고 만든 비공개 스킬에 PR 전체를 몇 문단으로 요약하고 오디오 리뷰 사이트로 만들어 달라고 합니다."*(06:45~06:52)
- *"요약문에는 이 PR이 새 파일 스물네 개, 코드 만 천백50 줄을 더했고 지운 줄은 없다고 적혀 있습니다."*(07:01~07:07)[=11,150줄] *"팟캐스트처럼 PR을 귀로 듣고 리뷰하는 셈입니다."*(07:07~07:09)
- 원음: *"whether it's a diagram, whether it's a video, whether it's a Podcast. Whatever format that works best for you, find that"*(07:16~07:23)

## 10. 프로젝트마다 칼이 다르다 (07:30~08:23)

- *"마지막 조언은 어떻게 리뷰하고 테스트할지가 프로젝트와 PR의 성격에 따라 달라진다는 겁니다."*(07:30~07:34)
- 웹사이트는 브라우저 엔드 투 엔드 · *"터미널에서 도는 CLI 프로그램이라면 티무럭스 같은 도구로 터미널을 직접 조작해 테스트합니다."*(07:40~07:46)[=tmux] · 데이터가 많으면 *"종류도 양도 다른 데이터를 넣어 보는 테스트를 만들라고 합니다."*(07:49~07:51)
- 원음: *"make sure you have good tests and good way to ensure the reliability of your system."*(07:56~08:02)
- 맺음: *"20만 줄을 한 줄씩 다 읽을 수는 없어도 여러 번 썰어보면 전체 모양은 보입니다."*(08:14~08:19)

## 위키의 읽기

- **작은 PR이 여전히 첫 답이다.** 원음은 *it is still the best practice* 라고 못박고, 수박 썰기는 그게 안 될 때의 차선이다(*the best you can do*). 이 편을 *큰 PR도 괜찮다* 로 읽으면 순서가 뒤집힌다. → [[review-wip-limit]] 계열의 입장과 나란하다.
- **여섯 칼은 대부분 리뷰어가 *읽는 면* 을 바꾼다** — 파일당 한 줄 요약(목차), TESTING.md(무엇을 확인했는가), 층별 구조 그림(구조), 오디오 요약(듣기). 이는 [[compressed-review-surface]]가 말한 *사람이 검토하는 면을 구조로 압축하자* 의 실행 목록으로 읽힌다. 다만 이 편은 구현을 잎으로 미는 설계가 아니라 **리뷰 시점에 만드는 산출물** 로 압축한다.
- **화면 검사는 리뷰가 아니라 검증이다.** 칼 5는 사람이 읽는 면을 줄이는 대신 비평가 여섯(화면 크기 셋 × 영상 · 정지 화면)에게 나눠 맡기고 합친다 — [[agent-visual-qa]]의 구체 구성이다. 원음은 *you still need to do QA testing yourself* 라고 단서를 단다.
- **대화형 리뷰의 자리**: 원샷 리뷰([[automated-code-review]])를 *채점*, 대화형을 *과외* 로 나눈 구분은 리뷰가 *지적 목록* 이 아니라 *리뷰어의 이해* 를 목표로 한다는 쪽에 무게를 둔다.

## ⚠️ 유보

- Google의 자사 도구 시연이다. UI 버그 33개 중 26 · 23이라는 수치는 *구글 내부 앱 기준* 이고 비교 대상과 조건은 캡션에 없다.
- 칼 6의 스킬은 *화자가 혼자 쓰려고 만든 비공개 스킬* 이고, 칼 4의 repo walkthrough 스킬이 공개됐는지는 캡션에 없다.
- 20만 줄 PR은 문제 설정의 예시다. 시연한 PR은 파일 24개 · 11,150줄(내레이션)로 그보다 훨씬 작다.

## 등장 인물 · 조직 · 개념

- 인물: [[yk-sugi]](신규 — 이름은 설명란 · 제목 · tags 표기, 캡션에는 *화자*)
- 조직 · 제품: [[google-cloud]] · Gemini(자동 리뷰) · [[antigravity]] · [[gemini-4]](Hydrogen · Carbon) · Gemini 3.8 Flash · tmux
- 개념: [[watermelon-slicing-review]](신규) · [[automated-code-review]] · [[compressed-review-surface]] · [[agent-visual-qa]] · [[review-wip-limit]]

## References

- 영상: https://www.youtube.com/watch?v=5PPj7fY4fD4 (raw: `01.raw/articles/2026-12-18_구글이 알려준 AI 코드 리뷰법, 20만 줄은 한 줄씩 읽지 않는다 YK Sugi.md`)
- 설명란 링크(위키 미열람): 원본 *How to review AI-generated code (6-Step Guide) | Google Cloud Tech* `otF2zoef_b4`
- [[tech-bridge]] · [[yk-sugi]] · [[watermelon-slicing-review]]
