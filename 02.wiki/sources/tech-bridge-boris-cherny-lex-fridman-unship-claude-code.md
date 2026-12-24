---
title: "Tech Bridge — 클로드 코드를 만든 사람의 목표는 클로드 코드를 없애는 것이다 (한국어 해설, Lex Fridman Podcast #507 · Boris Cherny · Katelyn Lesse)"
type: source
tags: [boris-cherny, katelyn-lesse, lex-fridman, anthropic, claude-code, bitter-lesson, harness, harness-pruning, system-prompt, plan-mode, agent-memory, rag, vector-database, grep, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=6PAzehX6HgI
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse) `Ghu6Od2nCuA` (위키 미열람)
date-published: 2026-12-23
ingested: 2026-12-24
created: 2026-12-24
updated: 2026-12-24
---

# Tech Bridge — 클로드 코드를 만든 사람의 목표는 클로드 코드를 없애는 것이다

[[tech-bridge|Tech Bridge]]의 **9:49 한국어 해설, 공식 챕터 9.** [[lex-fridman|Lex Fridman]] Podcast #507에서 [[boris-cherny|Boris Cherny]]가 [[sutton-bitter-lesson|쓴 교훈]]을 자기 제품에 적용하는 대목이다. 모델이 좋아질 때마다 발판을 걷어 왔고, 그 목록의 끝에는 [[claude-code|Claude Code]] 자신이 있다. [[katelyn-lesse|Katelyn Lesse]]는 하네스 엔지니어링이라는 분야가 생긴 것을 짚는다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 팟캐스트 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. 캡션의 *quad* 는 Claude다. 무캡션 구간은 없고 발췌는 약 4분 26초(45%)다.
>
> ⚠️ **2차 전달이다.** 위키는 원본(`Ghu6Od2nCuA`)과 공식 전사를 열지 않았다. 화자 표시가 없어 내레이션의 소개로 정했다. 비계 · 도서관 비유는 해설의 것이고, 말과 안장은 Boris의 것이다.

## 1. 목표는 unship (00:00~00:25)

- Lex: *"So your goal as the creator and lead of Claude code is to unship it?"*(00:10~00:15) Boris: *"I think that'll be a wonderful thing."*(00:16~00:17)

## 2. 황금 액자 (00:25~01:13)

- 팀 자리에 *The Bitter Lesson* 이 액자로 걸려 있다: *"It has this like golden wooden frame."*(00:33~00:36)
- *"maybe after the scaling papers. or something, this is just the most important thing that anyone that's building on AI Today should be reading."*(00:41~00:47)

## 3. 새 모델마다 걷어 내는 발판 (01:13~02:43)

- 시스템 프롬프트: *"when we shipped uh Opus 5, we deleted like 80% of the system prompt."*(01:40~01:44) *"When we shipped Opus 5.5, We deleted, I think, another 20, 30, 50%, something like that"*(01:44~01:50)
- 플랜 모드: *"A year ago, I I used plan mode for all my work."*(01:55~01:59) *"I haven't used plan mode in a really, really long time because quad can just plan and it doesn't need the extra scaffolding, the extra prompting to do it."*(02:05~02:13)

## 4. 마지막 발판, Claude Code (02:43~03:37)

- *"maybe in a few years The place it goes is we just delete quad code, cuz you can just talk to the model over the API. You just need some very, very, very simple harness."*(02:52~03:00)
- 단서: *"But, uh, today there's still added value."*(03:02~03:05)
- 빗나간 예상(내레이션): *"보리스는 원래 출시하고 여섯 달 쯤 지나면 클로드 코드를 내릴 줄 알았다고 합니다."*(03:15~03:19)

## 5. 말과 안장 (03:37~05:31)

- *"if the model is like a horse, then the harness is like the saddle on the horse."*(03:44~03:47) *"the harness is just the way that you interface with it."*(03:55~03:57)
- **두 힘**: 지우는 쪽 — *"we're deleting stuff. From the harness because the model gets better"*(04:26~04:28). 더하는 쪽 — *"there's more capability that's in the model itself, and so we want to expose that to users somehow."*(04:36~04:41)
- 더한 예(내레이션): *"에이전트끼리 텍스트 파일에 쪽지를 남기는 걸 보고 메시지 보내기 도구를 만든 게 그런 예입니다."*(04:58~05:02)
- 비중을 묻자: *"I think it's like 80% model, at least."*(05:24)

## 6. 하네스 엔지니어링 (05:31~06:26)

- Lesse: *"there's actually just been a creation of this whole field of harness engineering."*(05:43~05:46) *"people think about compaction and memory and and all these different things that you solve for in order to just like unhobble the model and get the best out of the model for the space that you're in."*(05:59~06:10)
- 남는 안장의 예는 컴퓨터 사용이다. 모델은 클릭 · 스크롤 지시만 내고 실행은 하네스가 한다(내레이션).

## 7. *버튼은 항상 빨강* (06:26~08:01)

- 처음 구현은 읽기 도구와 쓰기 도구였다. 버튼 하나를 빨갛게 바꿔 달라고 하자 Claude는 *"The button should always be red."*(06:55~06:56) 라고 외웠다.
- 어려운 점: *"How do you explain like this thing generalizes, this thing does not generalize?"*(07:05~07:08)
- 해법은 모델 학습이 컸고 도구 설계는 조금이었다: *"there was a lot of model training that went into this. There was a little bit of tool design that went into it."*(07:30~07:34)
- 지금: *"It's just text files."*(07:38) *"we do the simple thing that works. We don't try to over engineer, and the model likes simple things."*(07:49~07:54)

## 8. 벡터 DB 대신 grep (08:01~09:04)

- *"For a while we had RAG, so we had like a vector database"*(08:25~08:27) *"pretty quickly we realize we don't need this. You just have text files and you grep and that's actually enough."*(08:31~08:36)
- *"Every single time that I try to build something beautiful, some like really elegant abstraction from the old world on top of the model, it works okay. But then, if I do this stupid dumb thing that's really simple, it almost always tends to work better."*(08:38~08:50)

## 9. 정리 (09:04~09:49)

- *"그렇다면 우리가 공들여 짠 프롬프트와 도구도 다른 모델이 나오면 지워질 수 있습니다."*(09:15~09:20)

## 위키의 읽기

- [[harness-pruning]]의 끝점이 제품 전체로 옮겨 갔다. 다만 같은 대답에 **더하는 힘** 이 함께 있어, *하네스는 계속 얇아진다* 로만 옮기면 절반이다.
- 7절의 단순함은 공짜가 아니다. 텍스트 파일로 충분해진 것은 무엇을 일반화할지를 모델 학습이 맡은 뒤다. 약한 모델에 같은 구조를 얹으면 *항상 빨강* 이 되돌아올 수 있다(위키의 추론).
- 8절은 코드 검색에 대한 말이다. [[retrieval-augmented-generation|RAG]] 전체가 필요 없다는 뜻으로 넓히지 않는다.
- *적어도 80%* 는 체감 비율이고 재는 방법은 나오지 않는다.

## ⚠️ 유보

- 모델과 하네스를 함께 만드는 회사의 진술이다. *모델이 대부분* 이라는 답은 그 회사에 유리하다.
- 80% 를 지운 뒤 품질을 어떻게 확인했는지, RAG와 grep을 어떤 지표로 비교했는지 캡션에 없다.
- Opus 5.5의 *20, 30, 50%* 는 말하면서 어림한 값이다.

## 등장 인물 · 조직 · 개념

- 인물: [[boris-cherny]] · [[katelyn-lesse]] · [[lex-fridman]](진행) · Rich Sutton(글의 저자로 언급)
- 조직 · 제품: [[anthropic]] · [[claude-code]]
- 개념: [[sutton-bitter-lesson]] · [[harness-pruning]] · [[harness-engineering]] · [[agent-memory]] · [[agentic-search]] · [[retrieval-augmented-generation]]

## References

- 영상: https://www.youtube.com/watch?v=6PAzehX6HgI (raw: `01.raw/articles/2026-12-23_클로드 코드를 만든 사람의 목표는 클로드 코드를 없애는 것이다.md`)
- 설명란 링크(위키 미열람): 원본 *Lex Fridman Podcast #507* `Ghu6Od2nCuA` · 공식 전사 lexfridman.com/boris-cherny-katelyn-lesse-transcript
- 같은 대담의 다른 해설: [[tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers]] · [[tech-bridge-boris-cherny-lex-fridman-more-agents-faster-not-smarter]] · [[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]] · [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]] · [[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]]
