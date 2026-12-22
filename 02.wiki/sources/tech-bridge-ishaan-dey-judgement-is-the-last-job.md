---
title: "Tech Bridge — 에이전트가 뭐든 만들자 구글이 오히려 뺀 것 | Ishaan Dey (한국어 해설): 만드는 값이 싸졌다 · 천장이 오른다(에이전트 스웜) · 더하지 말고 다시 지어라(대기열 제거 · 지금 / 곧 / 나중) · 사용자가 만들 자리 · 더 좋다는 게 뭔가(에이전트 매니저에서 뺀 것) · 생각할 틈 · Judgement Is the Last Job"
type: source
tags: [ishaan-dey, google-deepmind, antigravity, ai-engineer, code-summit, judgment, taste, agent-manager, agent-swarm, extensibility, plugins, queue-removal, capability-time-window, subtraction, product-thinking, software-factory, rust, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=ZZ-BYP4Q3jI
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Ishaan Dey (Google DeepMind), AI Engineer Code Summit 발표 *Judgement Is the Last Job* `JNcLmpm7Gds` (위키 미열람)
date-published: 2026-12-09
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 에이전트가 뭐든 만들자 구글이 오히려 뺀 것 (Ishaan Dey)

[[tech-bridge|Tech Bridge]]의 **8:50 한국어 해설, 공식 챕터 8.** [[google-deepmind|Google DeepMind]]에서 [[antigravity|Google Antigravity]]를 만드는 [[ishaan-dey|Ishaan Dey]](신규)의 [[ai-engineer|AI Engineer]] Code Summit 발표 *Judgement Is the Last Job*(설명란 표기)을 따라간다. 줄기는 제목 그대로다 — 무엇이든 만들 수 있게 됐으니 **무엇을 만들고 무엇을 뺄지 정하는 판단** 이 마지막까지 사람에게 남는다. 네 교훈 중 둘째(예전 가정을 의심하고 기반부터 다시 지어라 — 모델 능력의 *곧 될 것* 창을 겨냥한다)를 위키는 [[capability-time-window]](신규)로 정리했다. 이 편은 **발표 원음 발췌 여덟 곳이 영어로 캡션에 있다.**

해설의 첫 문장: *"에이전트가 뭐든 만들어 주게 되자 구글은 오히려 빼기 시작했습니다."*(00:00~00:02)

원음: *"So if anything can be made by anyone, then it's more important than ever to know what the right thing to even make is."*(01:19~01:26)

> **트랙과 인용.** `ko` = `ko-orig`(`variant=unified`)는 한국어 내레이션 + 발표 원음 영어 발췌, `en-orig`는 내레이션 자리에서는 영어 **더빙의 ASR**(인용하지 않음), 발췌 자리에서는 ko-orig와 같은 영어 원음이다. **한국어 인용은 ko-orig, 영어 인용은 원음 발췌(두 트랙 일치)다.** ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> **무캡션 구간 없음**(`gaps.py` 4.5초 기준). `[음악]` 표시가 잦지만 문장은 끊기지 않는다.
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(`JNcLmpm7Gds`)를 열지 않았다. 구글 안의 성과 수치는 내레이션에만 있고 원음 발췌에는 없다 — 대조하지 않았다.

## 1. 뭐든 만들 수 있게 되자 (00:00~00:30)

- 슬라이드 비유: *"에이전트에게 슬라이드를 더 좋게 만들어 달라고 해보세요. 그래프를 넣고 대시보드를 붙이고 색을 화려하게 칠합니다."*(00:04~00:11) *"어쩌면 발표 전체를 러스트로 다시 짤지도 모릅니다."*(00:12~00:14)[=Rust]
- 반대로 간 팀: *"구글 딥마인드의 안티그래비티 팀은 자기 제품을 다듬으면서 반대로 왔습니다. 화면에 쌓이던 설명을 걷어내고 지금 가장 중요한 것 하나만 남겼죠."*(00:14~00:23) → [[antigravity]]
- 질문: *"만드는 건 에이전트가 다 해준다면 개발자에게는 무슨 일이 남을까요?"*(00:25~00:27)

## 2. 만드는 값이 싸졌다 (00:30~01:54)

- 화자: *"안티그래비티를 만드는 이샨 데이는 먼저 도구가 바뀐 이야기부터 꺼냅니다."*(00:30~00:34)[=Ishaan Dey] → [[ishaan-dey]]
- 도구의 변천: *"그런데 자동 완성이 나오고 편집기 안에 채팅이 나오고 이제는 에이전트 매니저까지 나왔죠."*(00:38~00:42)
- 만드는 방식: *"예전에는 만드는 게 느리고 비쌌습니다. 그래서 무엇을 만들지 고민하는 단계에 시간을 쏟았죠."*(00:49~00:53) *"일단 만들어서 만져보고 고쳐가면 됩니다."*(01:04~01:07)
- **원음 — 경고**: *"This is exciting. But it's also a little bit deceptive. It's easier than ever to just turn our brains off and blindly accept what's made for us."*(01:09~01:16) *"So if anything can be made by anyone, then it's more important than ever to know what the right thing to even make is."*(01:19~01:26)
- 취향: *"그가 말하는 판단을 흔히 취향이라고도 부릅니다."*(01:27~01:29) *"그는 정의가 사람마다 달라도 괜찮다고 말합니다."*(01:33~01:36) → [[taste-vs-judgment]]
- 교훈의 출처: *"딥마인드가 최신 모델을 만들면 안티그래비티는 그 모델로 제품을 만듭니다."*(01:39~01:44) *"이 제품을 구글 직원 10만 명 넘게 매일 씁니다."*(01:44~01:45) ⚠️ 수치는 내레이션.

## 3. 교훈 1 — 똑똑해질수록 천장이 오른다 (01:54~02:30)

- *"모델이 똑똑해질수록 만들 수 있는 것의 천장도 올라갑니다."*(01:57~01:58) 두 질문: *"지금 되는 건 뭘까? 거의 될 것 같은 건 뭘까?"*(02:02~02:04)
- 스웜의 이력: *"그래서 여러 에이전트가 한 팀처럼 일하는 기능을 만들었죠."*(02:08~02:12) *"다만 그때는 모델이 아직 부족해서 할 일을 꽤 촘촘히 정해줘야 했습니다."*(02:12~02:16) *"최근에는 이것이 에이전트 스웜이 됐습니다."*(02:18~02:20) *"모델이 똑똑해진 만큼 제약을 풀었고 구글 사람들은 더 큰 일을 맡깁니다."*(02:24~02:28) → [[agent-swarm]]

## 4. 교훈 2 — 더하지 말고 다시 지어라 (02:30~03:56)

- **원음**: *"because being ambitious does not always mean adding more."*(02:34~02:37)
- **대기열**: *"1년 전 AI 도구는 차례대로 주고받는 방식이었습니다."*(02:38~02:40) *"그래서 지시를 줄 세워두는 대기열이 있었습니다."*(02:45~02:48) *"모델이 한꺼번에 다 알아듣지 못하니 조금씩 떠먹여 주는 게 맞았습니다."*(02:48~02:52)
- 지금: *"오래 혼자 도는 에이전트, 뒤에서 돌아가는 작업, CI 실패나 동료 호출 같은 바깥 신호까지 들어옵니다."*(02:54~03:01) *"그래서 줄 세우기를 걷어내고 사용자가 원하는 걸 바로 건넵니다."*(03:06~03:08) *"지금 할지 일꾼 에이전트들에게 나눠 맡길지는 에이전트가 정합니다."*(03:10~03:12) → [[harness-pruning]]
- **원음 — 가정을 의심하라**: *"The decision we made in the past can easily become obsolete as intelligence grows, and you need to challenge your prior assumptions."*(03:16~03:23)
- **원음 — 세 구간**: *"if you build too far in the past, it'll be obsolete; if you build too far for the future, it could be visionary but impractical."*(03:29~03:35) *"It's important for us to ideate quickly and work towards building in the right time window"*(03:36~03:41)
- 내레이션의 정리: *"지금 되는 것, 곧 될 것, 나중에 될 것. 그가 노리는 가는 가운데 곧 될 것입니다."*(03:44~03:48)[=노리는 건] *"예전 가정을 의심하고 기반부터 다시 지워라."*(03:50~03:55)[=다시 지어라] → [[capability-time-window]]

## 5. 교훈 3 — 사용자가 만들 자리를 남겨라 (03:56~05:06)

- *"세 번째 교훈은 야망의 플랫폼입니다."*(03:56) 디자인 도구: *"이제는 에이전트가 시안을 수백 개 만들고 사람은 넓게 훑어본 뒤 하나를 골라 파고듭니다."*(04:06~04:12)
- *"그래서 안티그래비티는 사용자가 기능을 더 붙일 수 있게 열어뒀습니다."*(04:14~04:16) 사례: 피드백 채널과 버그 수정 내역을 훑는 대시보드(화자 본인) · 디자이너의 팀 도구 · *"구글 과학 팀은 유전자 변이나 단백질 구조, 약이 될 화합물을 다루는 과학 플러그인을 만들었고요."*(04:31~04:35)
- **원음 — 스웜은 플러그인에서 왔다**: *"The agent swarm example I mentioned earlier actually started as a plugin through our extensibility system."*(04:38~04:42) *"by giving the users surface area to explore and create value for themselves, we were able to learn from it and iterate on the products to make the core better."*(04:46~04:55) → [[agent-swarm]] · [[connector-skill-plugin-layers]]
- *"제품을 완성품으로만 건네지 말고 사용자가 놀 자리를 남기라는 겁니다."*(04:57~05:01)

## 6. 교훈 4 — 더 좋다는 게 뭔가 (05:06~06:57)

- *"요즘은 소프트웨어 공장이라는 말까지 나옵니다."*(05:08~05:12) *"그럼 맨 꼭대기에는 뭐가 남을까요?"*(05:16~05:18) → [[software-factory]]
- **원음**: *"then how do we define what the remaining value in our human judgment is?"*(05:25~05:29) *"I'll argue that human judgment is more important than ever."*(05:31~05:34) *"So, it'll solve every problem. But does every problem need to be solved?"*(05:47~05:51)
- **에이전트 매니저**: *"그는 안티그래비티의 에이전트 매니저를 예로 듭니다. 여러 에이전트에게 일을 맡기고 지켜보는 화면입니다."*(05:53~05:57) 더 좋게 하라고 시키면 *"에이전트가 밟는 걸음마다 세부 정보를 붙이고 모든 것에 조절 손잡이를 달고 전부 내보냅니다."*(06:04~06:10)
- **원음**: *"What does better even mean to us?"*(06:19) *"Maybe we need to ship fast, but understand at each step of the iteration process what better actually means to us"*(06:26~06:30)
- **빼기**: *"구글이 고른 방향은 빼기였습니다."*(06:35) *"에이전트가 지금 하는 일 가운데 뜻이 있는 것 하나만 보여줍니다."*(06:36~06:40) *"쓸모없을지도 모르는 글자 벽과 도구 호출 목록은 걷어냈습니다."*(06:40~06:43) *"머리가 덜 복잡해야 여러 일을 한꺼번에 챙길 수 있으니까요."*(06:46~06:48) *"더 좋아진다는 건 더 많아진다는 뜻이 아니었습니다."*(06:52~06:56) → [[agent-attention-management]]

## 7. 생각할 틈을 남겨라 (06:57~08:07)

- **원음**: *"Now's the time to try many things. Be ambitious."*(06:58~07:00) *"Try many directions, but take a moment to think. Use your human judgment."*(07:09~07:11) *"Iterate quickly, identify many directions you can go in and try them, but arrive at the right thing and go deep into that."*(07:27~07:32)
- 세 줄 정리(내레이션): *"예전 가정을 의심하고 기반을 다시 짓는다. 그 기반 위에 사용자가 마음껏 만들 자리를 둔다. 그리고 생각할 시간을 내서 사람의 판단을 쓴다."*(07:37~07:45)
- 구글 안의 성과(내레이션): *"유튜브 댓글 화면은 CPU를 절반만 쓰게 됐고 데이터 센터에서는 에이전트 팀이 메모리를 300테라바이트 넘게 되찾았습니다."*(07:50~07:55) *"구글의 AV1 영상 디코더는 메모리 안전한 러스트로 옮겨졌습니다."*(07:58~08:00) *"아까 농담으로 나온 그 러스트로 여기서는 사람이 골라서 옮긴 거죠."*(08:00~08:05) ⚠️ 이 수치들은 원음 발췌에 없다 — 출처 미대조.

## 8. 마무리 (08:07~08:50)

- *"무엇을 만들고 무엇을 뺄지 정하는 일만큼은 에이전트에게 넘길 수 없어서입니다."*(08:12~08:17) *"코드 쓰기부터 리뷰까지 다 넘겨도 꼭대기에는 사람의 판단이 남습니다."*(08:19~08:21)
- 팀의 속도: *"화면에 뜬 것이 최근 2주 동안 발표한 기능들입니다."*(08:28~08:29)
- **원음 — 끝**: *"Agents might be doing more and more, but it's also more important than ever to solve real problems and use good product thinking."*(08:37~08:42) *"Protect your judgment and build things that people want."*(08:46~08:48)

## 위키의 읽기

- **빼기가 판단의 증거로 쓰인다.** 슬라이드를 Rust로 다시 짜는 농담과 AV1 디코더를 Rust로 옮긴 실제 사례를 맞세운 것은 내레이션의 구성이다 — 같은 행동이 *사람이 골랐느냐* 로 갈린다. [[taste-vs-judgment]]의 입장들 가운데 이 편은 정의를 정하지 않고(*정의가 사람마다 달라도 괜찮다*) **무엇을 하지 않을지** 로 판단을 보여 준다.
- **대기열 제거** 는 [[harness-pruning]]의 실례다 — 모델이 약할 때 맞던 장치(지시를 줄 세워 조금씩 떠먹이기)가 모델이 똑똑해지자 걸림돌이 됐다. 화자는 이것을 *지금 / 곧 / 나중* 의 시간축으로 일반화한다 → [[capability-time-window]]. [[sutton-bitter-lesson|Bitter Lesson]]의 제품 쪽 판본으로 읽을 수 있다 ⚠️ 위키의 연결.
- **스웜이 플러그인에서 시작했다** 는 원음은 [[agent-swarm]]의 출처 이야기로 새롭다 — 핵심 기능이 위에서 설계된 게 아니라 사용자 확장에서 올라왔다.
- **에이전트 매니저에서 뺀 것**(글자 벽 · 도구 호출 목록)은 [[agent-attention-management]]가 사람의 주의를 희소 자원으로 본 것의 UI 쪽 처방이다.

## ⚠️ 유보

- 구글 안의 성과(직원 10만 명 · CPU 절반 · 300TB · AV1)는 내레이션의 수치이고 원음 발췌에 없다. 어느 팀이 어떻게 냈는지 캡션에 없다.
- 네 교훈의 번호 매김과 *야망의 플랫폼* 이라는 이름은 내레이션 · 챕터 제목의 것이다. 원음의 구성과 같은지는 원본을 보지 않아 확인하지 못했다.
- 에이전트 매니저의 *지금 화면* 이 구체적으로 무엇을 보여 주는지는 *뜻이 있는 것 하나만* 이상으로 캡션에 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[ishaan-dey]](신규)
- 조직 · 제품: [[google-deepmind]] · [[antigravity]] · [[ai-engineer]] · YouTube · AV1 디코더
- 개념: [[capability-time-window]](신규) · [[taste-vs-judgment]] · [[harness-pruning]] · [[agent-swarm]] · [[software-factory]] · [[agent-attention-management]] · [[connector-skill-plugin-layers]] · [[sutton-bitter-lesson]]

## References

- 영상: https://www.youtube.com/watch?v=ZZ-BYP4Q3jI (raw: `01.raw/articles/2026-12-09_에이전트가 뭐든 만들자 구글이 오히려 뺀 것 Ishaan Dey.md`)
- 설명란 링크(위키 미열람): 원본 발표 *Judgement Is the Last Job — Ishaan Dey, Google DeepMind (AI Engineer)* `JNcLmpm7Gds`
- [[tech-bridge]] · [[ishaan-dey]] · [[antigravity]] · [[capability-time-window]]
