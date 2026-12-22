---
title: "Tech Bridge — 코드는 10배 늘었는데 장애는 줄었다, 사람이 안 읽는 앤트로픽의 코드 (한국어 해설, Lex Fridman Podcast #507 · Boris Cherny · Katelyn Lesse): 1년째 100% · 리뷰도 머지도 자동 · 중얼거린 한 마디가 출시되기까지 · 6개월째 안 읽는다 · 과거의 모든 사고를 기억하는 시스템 · 사람이 들여다보는 곳 · 한 층 위의 엔지니어"
type: source
tags: [boris-cherny, katelyn-lesse, lex-fridman, anthropic, claude-code, claude-opus-4-5, ai-written-code, automated-code-review, auto-merge, not-reading-code, incident-reduction, bug-detection, past-incidents, default-switch, invariants, properties, abstraction-ladder, agent-identity, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=k7fnanUwZfw
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse) `Ghu6Od2nCuA` (위키 미열람)
date-published: 2026-12-21
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 코드는 10배 늘었는데 장애는 줄었다, 사람이 안 읽는 앤트로픽의 코드

[[tech-bridge|Tech Bridge]]의 **9:18 한국어 해설, 공식 챕터 9.** [[lex-fridman|Lex Fridman]] Podcast #507(설명란 표기)에서 [[boris-cherny|Boris Cherny]](Claude Code를 만든 사람)와 [[katelyn-lesse|Katelyn Lesse]](설명란: Claude 플랫폼 엔지니어링 리드)가 한 말 가운데 **Claude Code의 코드를 누가 쓰고 누가 지키는가** 대목을 따라간다. 줄기는 한 문장이다 — 코드는 1년째 100% Claude가 쓰고 리뷰 · 머지 결정도 자동인데, 과거의 모든 사고에서 배운 탐지 시스템이 **사람보다 낫다고 확인되는 순간 기본값** 이 되어 코드를 지키기 때문에 코드가 약 10배 늘어도 장애는 줄었다.

해설의 질문: *"아무도 읽지 않은 코드를 대체 무엇이 지키고 있을까요?"*(00:19~00:23)

해설의 답: *"내 코드 리뷰를 맡을 쪽은 사람보다 잘한다고 증명된 시스템입니다."*(08:52~08:55)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션이고, **팟캐스트 발췌 자리는 더빙 없이 영어 원음 그대로** 나와 두 트랙(ko-orig · en-orig)이 모두 그 영어를 받아 적었다. 한국어 인용은 ko-orig 내레이션, **영어 인용은 en-orig의 발췌 자리(원음)** 다. en-orig의 내레이션 자리는 더빙 ASR이라 인용하지 않았다. ⚠️ 영상 포맷 목록을 받지 못해 오디오 트랙 구성은 info.json으로 확인하지 못했다.
>
> **무캡션 구간 없음.** 원음 발췌는 약 4분 48초(영상의 52%)이고 전부 캡션에 있다. ⚠️ 화자 표시는 없다 — 누구의 말인지는 내레이션의 소개와 문맥으로 정했다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본(`Ghu6Od2nCuA`)과 공식 전사를 열지 않았다. 학교 숙제 · 공장 검수 라인 · 경비원 · 계단은 해설의 비유다.

## 1. 코드는 늘었는데 장애는 줄었다 (00:00~00:28)

- 첫머리: *"코드는 약 10배로 늘었는데 장애는 오히려 줄었습니다."*(00:00~00:02)
- 원음(Boris): *"It was up like 10x since the beginning of the year or something. I forget the exact number. But over that same time, the incidents are way down."*(00:08~00:14)
- *"게다가 이 코드는 사람이 쓰지 않고 거의 읽지도 않습니다."*(00:16~00:19)

## 2. 1년째 100% AI가 쓴 코드 (00:28~01:59)

- Lex의 질문(원음): *"But in October, uh I saw a statement that Claude writes about 90%of Claude Code's code."*(00:38~00:43) *"Where does it stand today?"*(00:44)
- Boris: *"It's actually been 100%for better or worse."*(00:53~00:56) *"We we were just trying to attribute that last 10%so we could say it accurately."*(00:57~00:59)
- 전환점(내레이션): *"전환점은 2025년 말 오퍼스 4.5 모델이 나왔을 때였습니다."*(01:07~01:12)[=Claude Opus 4.5] *"클로드가 90%를 쓰면 나머지 10%는 손으로 다듬었죠."*(01:16~01:20) *"편집기를 한 달 동안 한 번도 열지 않았다는 걸 깨닫습니다."*(01:23~01:24) → [[claude-opus-4-5]]
- Boris: *"And I realized that Claude was just writing all the code, and it was about as good as what I would have written, so I just let it write the code."*(01:31~01:37) *"to the point where, for pretty much anything it writes, it's better than what I would have written."*(01:49~01:53) 시점은 *"That happened maybe February of this year, or something."*(01:55~01:57)
- ⚠️ 내레이션의 *1년쯤 됐다 · 2025년 말 · 작년 말* 과 원음의 *February of this year* 가 함께 있다 — 어느 해의 2월인지는 캡션에 없다(대담 녹화 시점 미상).

## 3. 리뷰도 머지도 자동 (01:59~03:06)

- 해설의 비유: *"학교 숙제를 떠올려 보세요. 내기 전에 짝꿍이 한번 읽어 봐 주죠."*(02:02~02:04)
- Boris(원음): *"traditionally you have a second engineer that reviews the code before before it goes in. This is now fully automated."*(02:28~02:31) *"Then there's there's another piece around figuring out should that change go in after it's been reviewed This is now fully automated."*(02:34~02:39)
- 아직: *"Maintaining the code."*(02:41) *"This is not yet fully automated, but we're definitely on the way there."*(02:49~02:50) → [[automated-code-review]]
- 사람에게 남은 것(내레이션): *"아직 사람 손에 남은 건 새 기능을 떠올리는 일입니다."*(02:52~02:54) *"그래서 지금 엔트로픽에서는 엔지니어 한 명이 몇 년 전 열 명에서 백 명이 하던 일을 한다고 합니다."*(03:00~03:05)[=Anthropic] ⚠️ *열 명에서 백 명* 은 내레이션의 말이고 원음 발췌에는 없다.

## 4. 밤에 중얼거린 한 마디가 출시되기까지 (03:06~04:32)

- Boris(원음): *"Whoever wrote it, this is just like awesome."*(03:19~03:20) *"And a different engineer on the team commented back and they were like, Hey, Boris, I think it was you."*(03:26~03:30) *"the night before, I mumbled something to my bot."*(03:36~03:38) *"It was it was exactly the thing that I wanted."*(03:40~03:41)
- 흐름(원음): *"It uh put up the code. Another quad reviewed the code. Uh, another quad scanned for security. Another quad scanned for privacy stuff."*(03:48~03:54)[=Another Claude] *"It passed all these checks, and uh, another quad approved it; and then it landed, and then it went into the employee build"*(03:54~04:00) *"And so this is I think actually fairly typical now."*(04:02~04:04)
- 해설: *"그 기능은 전날 밤 보리스가 휴대폰에 대고 중얼거린 한마디에서 시작됐습니다."*(03:43~03:47) *"이 라인 어디에도 사람은 없었습니다."*(04:25~04:26) ⚠️ *휴대폰* 은 내레이션의 말이다(원음은 *my bot*).

## 5. 6개월째 코드를 안 읽는다 (04:32~05:46)

- Boris(원음): *"I stopped reading the code maybe 6 months ago."*(04:35~04:38) *"Um, I think most programmers I know don't really read the code anymore."*(04:38~04:42) *"There are still people that do, and there are still parts of the system where you need to."*(04:43~04:45) *"we're starting to see domains where you just don't need to read the code, and I think just obviously that's the future"*(04:55~04:59)
- Lex의 지적(내레이션): *"코드를 안 읽는다는 게 보안 같은 걸 신경 쓰지 않는다는 뜻은 아니지 않냐고요."*(05:03~05:07)
- **과거의 모든 사고** — Boris(원음): *"Exactly. And it's systems that are better at it than I am."*(05:09~05:11) *"their systems that look for bugs, they look against every past incident."*(05:17~05:21) *"every past bug, these bug detection systems have learned from it and they look for different stuff in the future."*(05:24~05:30)
- **기준** — *"And it's the same thing for the privacy enforcement systems, for security enforcement systems, for everything, reliability system."*(05:31~05:36) *"And so the bar for us is does this outperform what a human engineer would have done? And at the point where it does, we just switch to the system as the default."*(05:36~05:45) → [[beats-human-default-switch]](신규)

## 6. 과거의 모든 사고를 기억하는 시스템 (05:46~06:48)

- 해설의 비유: *"한 번 당한 수법을 하나도 잊지 않는 경비원을 떠올려 보세요."*(05:46~05:48)
- *"잘한다는 게 확인되면 그때부터 그 시스템이 기본값이 됩니다."*(06:14~06:15) *"코드 양은 올해 초보다 약 열 배가 됐습니다. 보리스도 정확한 숫자는 기억나지 않는다고 했습니다."*(06:18~06:24)
- 원음: *"So, the code is more reliable, the API is more reliable"*(06:32~06:33) *"Things are breaking less often"*(06:35) *"And I would attribute that to letting the model do more in a way that is well controlled and well studied to make sure that it's doing the right thing."*(06:39~06:46) ⚠️ 이 발췌의 화자는 캡션에 표시가 없다(흐름상 Boris로 보인다).

## 7. 그래도 사람이 들여다보는 곳 (06:48~07:59)

- 소개: *"케이틀린 레센은 클라우드로 들어오는 모든 요청이 지나가는 플랫폼을 맡고 있습니다."*(06:50~06:54)[=Katelyn Lesse · Claude로] → [[katelyn-lesse]]
- Lesse(원음): *"They're not spending much time looking at the code."*(07:00~07:01) *"are still very few problems where the implementation detail of the line by line code that's getting written is something that a human needs to deeply look at."*(07:13~07:23) *"And I would say this maybe only happens in some of the places where we're relatively novel problems."*(07:25~07:29)
- 새 문제의 예(내레이션): *"최근 팀이 함께 만든 에이전트 신원 표준이 그 예입니다."*(07:39~07:42) *"AI 에이전트가 자기가 누구인지 증명하는 방법이죠."*(07:44~07:46) ⚠️ 표준의 이름은 캡션에 없다. → [[agent-identity-separation]]
- *"시스템이 꼭 지켜야 할 조건을 지키는지만 확인되면 한 줄씩 읽을 필요가 없니까요."*(07:53~07:57)[=없으니까요]

## 8. 한 층 위로 올라간 엔지니어 (07:59~08:43)

- 원음: *"So the engineers are more specifying the different edge cases"*(08:04~08:06) *"what are the edge cases that should be considered, what are the invariants"*(08:10~08:14) — 맞장구 *"Yeah, like the properties."*(08:15)(화자 미상)
- **계단**: *"Like we've gone up another level."*(08:17) *"Then we went to like source code and then we went to agents and now we're thinking about what are the properties of the system the agent should build."*(08:19~08:26) → [[property-based-testing]]
- 해설: *"그리고 한 칸 더 올라가 에이전트가 만들 시스템이 어떤 성질을 지켜야 하는지 정합니다."*(08:36~08:42)

## 9. 정리 (08:43~09:18)

- *"리뷰와 머지는 클로드가 하고 사람보다 잘한다고 확인된 시스템이 코드를 지킵니다."*(08:43~08:47) *"개발자의 자리는 무엇을 지켜야 하는지 정하는 쪽으로 한 칸 올라갔습니다."*(08:57~09:00)

## 위키의 읽기

- **누가 지키는가** 의 답이 사람에서 시스템으로 옮겨 가는 조건이 하나로 명시된다 — *does this outperform what a human engineer would have done?* 이 문장이 리뷰 · 머지 · 버그 · 보안 · 개인정보 · 신뢰성 각각에 따로 적용되고, 넘으면 *the default* 가 된다. 유지보수(*maintaining the code*)는 아직 넘지 못한 칸으로 남아 있다. → [[beats-human-default-switch]] · [[automated-code-review]]
- **장애 감소의 귀인** 은 *letting the model do more in a way that is well controlled and well studied* 다. 코드량 10배와 장애 감소를 함께 말하지만 측정 방법 · 장애의 정의(해설은 *코드가 망가졌던 사고*)는 캡션에 없다.
- [[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]](11-27 업로드, The Pragmatic Engineer)와 같은 주제가 다른 대담에서 다시 나왔다 — 이번엔 Boris가 *6개월째 안 읽는다*, Lesse가 *새 문제에서만 깊이 본다* 고 한다. 같은 대담(#507)의 다른 대목은 이 회차 다른 해설(`j7A1ng6y8HQ`)이 다룬다.
- **기계어 → 소스 코드 → 에이전트 → 시스템의 성질** 이라는 계단은 엔지니어의 일을 불변식 · 엣지 케이스 · 성질을 정하는 쪽으로 옮긴다. [[property-based-testing]]과 같은 낱말(*invariants · properties*)을 쓰지만, 이 편은 테스트 기법을 말하지 않는다. ⚠️ 연결은 위키의 읽기다.

## ⚠️ 유보

- 수치(약 10배 · 100% · 6개월 · 열 명에서 백 명)는 본인 진술 · 내레이션이고 측정 방법은 캡션에 없다. Boris도 *I forget the exact number* 라고 한다.
- 화자 표시가 없어 발췌의 화자는 문맥으로 정했다. 06:32~06:48 · 08:04~08:27 안의 맞장구는 정하지 않았다.
- *February of this year* 와 내레이션의 *2025년 말 · 작년 말* 의 관계는 녹화 시점을 몰라 정하지 않았다.
- 탐지 시스템들이 어떤 모델 · 도구인지, *employee build* 가 무엇인지는 캡션에 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[boris-cherny]] · [[katelyn-lesse]] · [[lex-fridman]](진행)
- 조직 · 제품: [[anthropic]] · [[claude-code]] · [[claude-opus-4-5]]
- 개념: [[beats-human-default-switch]](신규) · [[automated-code-review]] · [[agent-identity-separation]] · [[property-based-testing]]

## References

- 영상: https://www.youtube.com/watch?v=k7fnanUwZfw (raw: `01.raw/articles/2026-12-21_코드는 10배 늘었는데 장애는 줄었다, 사람이 안 읽는 앤트로픽의 코드.md`)
- 설명란 링크(위키 미열람): 원본 *Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse)* `Ghu6Od2nCuA` · 공식 전사 lexfridman.com/boris-cherny-katelyn-lesse-transcript
- [[tech-bridge]] · [[boris-cherny]] · [[katelyn-lesse]] · [[lex-fridman]] · [[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]]
