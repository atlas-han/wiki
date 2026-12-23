---
title: "Tech Bridge — 에이전트를 늘려도 더 똑똑해지지 않는다, 빨라질 뿐이다 (한국어 해설, Lex Fridman Podcast #507 · Boris Cherny · Katelyn Lesse)"
type: source
tags: [boris-cherny, katelyn-lesse, lex-fridman, anthropic, claude-code, multi-agent, agent-topologies, parallelism, latency, context-window, token-roles, dynamic-workflows, custom-subagents, bitter-lesson, commentary-format, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=bHUoALybo4I
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Lex Fridman Podcast #507 (Boris Cherny, Katelyn Lesse) `Ghu6Od2nCuA` (위키 미열람)
date-published: 2026-12-22
ingested: 2026-12-23
created: 2026-12-23
updated: 2026-12-23
---

# Tech Bridge — 에이전트를 늘려도 더 똑똑해지지 않는다, 빨라질 뿐이다

[[tech-bridge|Tech Bridge]]의 **9:37 한국어 해설, 공식 챕터 8.** [[lex-fridman|Lex Fridman]] Podcast #507에서 [[boris-cherny|Boris Cherny]]와 [[katelyn-lesse|Katelyn Lesse]]가 멀티 에이전트를 두고 한 말을 따라간다. 에이전트를 늘려 얻는 것은 대부분 **속도** 이고, 지능 이득은 **더 많은 토큰** 과 **분리된 컨텍스트 창** 에서 온다. 예외는 컨텍스트 하나에 다 들어가지 않는 넓은 문제이고, 몇 개를 어떻게 배치할지는 점점 Claude가 정한다.

> **트랙과 인용.** 한국어 인용은 내레이션, 영어 인용은 팟캐스트 원음 발췌이며 모두 ko-orig(`variant=unified`)에서 가져왔다. 무캡션 구간은 없고 발췌는 약 4분 17초(45%)다.
>
> ⚠️ **2차 전달이다.** 위키는 원본(`Ghu6Od2nCuA`)과 공식 전사를 열지 않았다. 화자 표시가 없어 내레이션의 소개로 정했다. 벽돌 담 · 칠판 · 책상은 해설의 비유다.

## 1. 에이전트 10개 vs 1개 (00:00~01:52)

- 통념과 반박(Boris): *"you should just throw more agents at it and it'll get better somehow. That's actually not true for probably most problems."*(00:09~00:15)
- 한 줄짜리 코드: *"That just needs one agent."*(00:45~00:46) *"That won't give you a better result."*(00:48~00:49)
- COBOL → Java 이전: *"This is a problem that's really parallelizable."*(00:54~00:56) *"if you throw more agents at it, you can get the problem done much faster."*(00:57~01:01)
- 차이의 정체: *"the difference might not even be in the quality of the result. It might just be in the speed."*(01:02~01:05) 하루와 여섯 달은 가정으로 든 예다.
- 해설: *"담이 더 튼튼해지는 않습니다. 똑같은 담이 더 빨리 생길 뿐이죠."*(01:20~01:22)[=튼튼해지지는]

## 2. 똑똑함은 어디서 오나 (01:52~03:55)

- Lex의 물음(내레이션)은 사람은 여럿이 모이면 더 똑똑해지지 않느냐는 것이고, Boris의 답은 *"이 시스템을 너무 사람처럼 생각한다고"*(01:59~02:01)
- 첫째, 토큰: *"typically the thing it comes from is just throwing more tokens at the problem."*(02:13~02:16) *"if you figure out a way to Use tokens productively, like Caitlin said, that's really the hard thing."*(02:16~02:20)[=Katelyn]
- 이름: *"we call this area agent topologies."*(02:21~02:22) *"How do you lay out the agents such that tokens are used productively?"*(02:24~02:26) → [[agent-topologies]](신규)
- 둘째, 분리된 컨텍스트: *"agents having context windows that are separate because they can think about the problem more independently without being influenced by other agents"*(03:07~03:15)
- 크기: *"usually it's about latency. There's some intelligence effects, but it's actually quite slight."*(03:20~03:24)
- 대안은 하나를 더 시키는 것: *"if you just have a single agent and you maybe when it's done, you say like keep going, keep going, try harder. It'll be roughly the same result."*(03:25~03:32)

## 3. 토큰에게 일을 줘라 (03:55~04:57)

- 내레이션이 전하는 Lesse의 지난여름 발표: *"토큰에게 일을 줘라."*(04:04) 채점관(결과를 채점해 돌려보냄) · 조언자(더 큰 모델이 막힐 때 도움) · 기억 정리(지난 작업에서 쓸모 있는 기억만 남김)의 세 역할이다. → [[token-roles]]
- Lesse: *"if you give some of these agents jobs that aren't just brute force executing, you could get much better outcomes within, you know, the same budget or the same number of tokens."*(04:40~04:50)

## 4. 넓은 문제에서는 다르다 (04:57~06:29)

- 질병 치료를 예로: *"you could never fit all of the context that you would need to end to end solve that problem in one context window up front."*(05:35~05:42)
- 해설: *"이럴 때는 책상이 나뉜 것 자체가 지능 이득이 됩니다."*(05:53~05:57)
- 그 밖에서는 손해일 수 있다: *"you're adding complication that you don't really need"*(06:01~06:04) *"had you just started, had a single agent try to solve the problem and not manage. All the multiple context windows sort of problem, you would get to a better answer."*(06:05~06:12)

## 5. 에이전트 팀은 누가 짜나 (06:29~07:28)

- Lesse: *"You should be able to just say, I want this thing done. And Claude should get really good at how it designs its workflows."*(06:39~06:46)
- *"we've built this concept of dynamic workflows into both Claude code as well as the API"*(06:47~06:52) *"we're talking like hundreds or thousands of agents that might be involved"*(07:01~07:04) → [[dynamic-workflows]]
- 조건(내레이션): *"수많은 에이전트가 목표에서 벗어나지 않는다고 믿을 수 있어야 하고 위험한 일을 막을 울타리도 필요합니다."*(07:21~07:26)

## 6. 전문가 에이전트가 사라진 이유 (07:28~08:54)

- Boris: *"maybe a year ago, this was very popular."*(07:44~07:46) *"front end engineer agents and back end engineer and designer, PM."*(07:47~07:50)
- *"this has just been bitter lessons in in this way."*(07:57~07:59) *"now this is not this is not the best way to do stuff. You just want to have Claude set up the agents it needs in the moment."*(08:01~08:06) → [[sutton-bitter-lesson]]
- 도구의 변화: *"We made a new tool called the agent tool that Claude can call to create a sub agent for itself."*(08:26~08:31) 이어서 모델 선택 · effort 수준 · 에이전트 생애주기 관리를 Claude가 설정할 수 있게 했다(08:32~08:47).

## 7. 정리 (08:54~09:37)

- *"이 일은 나눠 쌓는 벽돌담인가요, 아니면 하나가 더 오래 생각해야 하는 문제인가요?"*(09:14~09:20)

## 위키의 읽기

- 판단 순서로 옮기면 — ① 나눌 수 있으면 여럿(속도) ② 컨텍스트 하나에 안 들어가면 여럿(지능) ③ 나머지는 하나를 더 오래. 정리는 해설의 것이고 순서는 위키가 붙였다. → [[agent-topologies]]
- [[token-roles]]의 세 전략이 같은 발표자의 말로 다시 나왔다. 이번 편은 그것을 *에이전트 수를 늘리지 않고* 결과를 올리는 방법으로 놓는다.
- [[agent-swarm]]의 수학 사례(한 문제에 에이전트 1만 개)와는 강조가 다르다. Boris도 *probably most problems* 라고 한정하고 토큰을 더 쓰는 효과는 인정하므로, 그 사례가 반례인지는 토큰 효과와 병렬 효과를 나눠 보아야 안다.
- *사라졌다* 는 해설의 챕터 제목이다. 원음은 *not the best way* 이고, 커스텀 서브에이전트 기능을 없앴다는 말은 캡션에 없다.

## ⚠️ 유보

- *quite slight* · *roughly the same result* 의 근거가 되는 평가는 캡션에 없다(*from what we've seen*).
- Lesse가 말한 실험의 이름과 수치도 이 편에는 없다 — [[token-roles]]의 앞선 소스를 볼 것.

## 등장 인물 · 조직 · 개념

- 인물: [[boris-cherny]] · [[katelyn-lesse]] · [[lex-fridman]](진행)
- 조직 · 제품: [[anthropic]] · [[claude-code]]
- 개념: [[agent-topologies]](신규) · [[token-roles]] · [[dynamic-workflows]] · [[agent-swarm]] · [[subagent-folding]] · [[sutton-bitter-lesson]]

## References

- 영상: https://www.youtube.com/watch?v=bHUoALybo4I (raw: `01.raw/articles/2026-12-22_에이전트를 늘려도 더 똑똑해지지 않는다, 빨라질 뿐이다.md`)
- 설명란 링크(위키 미열람): 원본 *Lex Fridman Podcast #507* `Ghu6Od2nCuA` · 공식 전사 lexfridman.com/boris-cherny-katelyn-lesse-transcript
- 같은 대담의 다른 해설: [[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]] · [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]] · [[tech-bridge-katelyn-lesse-boris-cherny-anthropic-no-coding-interviews]]
