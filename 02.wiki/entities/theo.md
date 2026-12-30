---
title: Theo
type: entity
category: person
tags: [youtuber, developer, t3-code, t3-chat, twitch, codebase-gardening, agentic-coding]
aliases: [Theo, t3.gg, Theo - t3.gg, 태오, 테오, Tae-o, Teo, T3 Code, T3 Chat, 티스리챗, 티슈리 코드]
links:
  - https://www.youtube.com/watch?v=GtJKFhztgdM
  - https://github.com/pingdotgg/t3code
sources: [tech-bridge-theo-coding-is-gardening, tech-bridge-codex-app-server, tech-bridge-pstack-third-party-review, tech-bridge-rob-shocks-grokbot-manager-coding-agents, tech-bridge-better-stack-claude-code-agent-summary-cost, tech-bridge-theo-fable-vs-opus-when-to-use, tech-bridge-gpt-6-2-astra-launch-day-reactions, tech-bridge-theo-gemini-4-neon-capability-vs-coherency, tech-bridge-theo-dont-use-gpt-6-2-for-code-review, tech-bridge-theo-gpt-6-3-astra-openai-is-back, tech-bridge-theo-prompts-should-feel-delusional, tech-bridge-theo-openai-skydive-no-mouse-keyboard, tech-bridge-theo-anthropic-blocks-pretraining-research]
created: 2026-11-11
updated: 2026-12-30
---

# Theo

개발자이자 유튜버(채널 *Theo - t3.gg*). **T3 Code**(오픈소스 코딩 에이전트 앱, 저장소 `pingdotgg/t3code`)와 **T3 Chat**을 만든 쪽으로 이 위키에 나온다. 위키에는 네 소스에서 이름이나 제품으로만 스쳐 오다가, 2026-11-10 [[tech-bridge-theo-coding-is-gardening]]에서 처음으로 그를 다루는 소스가 들어왔다.

> ⚠️ **본인 음성은 캡션에 없다.** 11-10 소스는 Theo의 영상 *"Coding Isn't About Code Anymore"*(`GtJKFhztgdM`)를 한국어 해설자가 옮긴 2차 전달이다(AI 내레이션). 원음 발췌 다섯 곳은 두 자막 트랙 모두 무캡션이다. 이름은 설명란 · tags 근거다(ko ASR *태오* · *태우* · *헤오*, 더빙 *Tae-o* · *Teo*). T3 Code 저장소 경로는 설명란 PR 링크에서 왔다. 위키는 원 영상 · PR을 열지 않았다.

## 해설이 전하는 이력 (2026-11-10 · 2차 전달)

- 2017년부터 4년 동안 Twitch에서 일했다. 제품 팀 소속이었지만 플랫폼 팀 회의에 늘 끼어 있었다(00:55~01:09).
- Twitch를 나와 회사를 차렸다 — *"직원 1500명 회사에서 혼자인 회사로 간 거죠."*(01:58~02:00)
- T3 Chat의 데이터 동기화 엔진을 손으로 짰다가 한 달 들여 다른 구현으로 옮겼다(2만 5천 줄 PR, 02:15~02:30).
- 지금은 세 명짜리 팀을 위해 TypeScript를 [[rust|Rust]]로 다시 쓰고 있다(03:26~03:30).
- 원래 개발을 *레고*(블록 놀이)처럼 사랑했고 AI 코딩이 그 재미를 없앨까 두려웠지만, 지금은 *"일주일에 한두 번 새벽 6시에 잠들만큼 재밌다고 합니다."*(00:48~00:52)

## 입장 — 개발자는 정원사

*"모든 팀에는 정환사가 필요하다. 뽑은 잡조 하나하나가 규칙이 되어 다시는 자하지 못하게 하는 사람 말입니다."*(05:43~05:50)[=정원사 · 잡초 · 자라지] → [[codebase-gardening]]

- **잡초**: T3 Code PR 하나로 테스트 약 1만 1천 개(약 43%) 삭제 — Claude Haiku 에이전트들이 판정했다(04:13~04:46).
- **지지대**: PR마다 실제 대화 데이터로 전송량을 재서 댓글로 남기는 검사(04:56~05:24).
- **거름**: 시간의 절반은 사용자가 못 느끼는 플랫폼 작업(02:02~02:13).
- **마찰**: *"마찰은 사람보다 에이전트를 훨씬 세게 막습니다."*(03:34~03:36) → [[agent-friction-multiplier]]
- **슬롭**: *"그는 에이전트보다 먼저 슬롭을 쓰고 있었던 겁니다."*(02:37~02:39) → [[ai-slop]]

해설은 [[lauren-tan|Lauren]](React 컴파일러 팀, 설명란 *@poteto*)이 같은 이야기를 했다고 덧붙인다(05:42~05:43, *비율 / 비유* 미확정).

## 다른 소스에 스친 이름 (2026-09 ~ 11)

| 소스 | 언급 |
|---|---|
| [[tech-bridge-pstack-third-party-review]](09-13) | 화자: *"우리 친구 Theo"* 가 [[pstack]](Lauren Tan의 스킬) 딥다이브를 했다 → [[lauren-tan]] |
| [[tech-bridge-codex-app-server]](10-14) | *"open source projects like Theos T3 code"*(02:22~02:27) — T3 Code가 [[codex-app-server]] 위에서 돈다, 사용자의 Codex 구독으로 차감 → [[bring-your-own-subscription]] |
| [[tech-bridge-rob-shocks-grokbot-manager-coding-agents]](11-02) | *"Theo is trying out a similar workflow with T3 Code"*(09:13~09:20) — [[grokbot]]으로 기기들을 몬다(트윗, 미확인) |
| [[tech-bridge-better-stack-claude-code-agent-summary-cost]](11-02) | 화자가 터미널 Claude Code 대신 T3 Code를 쓴다, T3 Code는 요약을 자기 방식으로 처리한다 → [[hidden-harness-calls]] |

→ T3 Code는 **여러 하네스(Codex · Claude Code)를 감싸는 앱**으로 그려진다(위키의 읽기, 제품 페이지는 따로 만들지 않았다).

## References

- [[tech-bridge-theo-coding-is-gardening]] — 2026-11-10 한국어 해설(6:21), 원 영상 `GtJKFhztgdM`의 2차 전달
- https://github.com/pingdotgg/t3code (설명란 PR 링크의 저장소, 위키 미열람)

## Fable 5.2 vs Opus 5.5 — *Stop Picking The Wrong Model* (2026-11-16 · [[tech-bridge-theo-fable-vs-opus-when-to-use]])

Tech Bridge 해설(원 영상 `XtykeVoSmP8` 42분 · 공식 가이드 · X 게시물 3건의 2차 전달, ⚠️ 본인 음성 무캡션 · 원 자료 미열람). [[fable-5-2|Fable 5.2]] 출시 당일 *"오퍼스를 쓸지 페이블을 쓸지 벌써 헷갈린다"*, 일곱 시간쯤 뒤 *"페이블 5.2가 오퍼스라면 안 했을 멍청한 실수를 많이 한다"*(X 게시물, 해설 전달).

- **두 모델만 남겼다** — 코딩 모델 열 개 넘게에서 Opus · Fable만. 근거는 성능 점수를 *구독 요금 기준 비용* 으로 다시 그린 차트.
- **자기 계정 측정**(설명란이 구분): 3달 · 요청 110만 건으로 월 200달러 요금제 환산 — Opus만 쓰면 API 값 약 14,600달러 치, Fable만 쓰면 3,000달러 치(주간 한도의 절반까지만). 속도 Haiku 255 · Sonnet 145 · Opus 112 · **Fable 106** tok/s(예상은 50~60).
- **effort**: 공식 기본값 medium 대신 **high** 추천 — medium은 일찍 멈추고 확인을 덜 하고, max는 쉬운 일에도 억지로 오래 생각해 엉뚱한 일을 벌인다. → [[reasoning-effort-levels]]
- **기질 비유**: Opus = 모범생 · 앨런(꼼꼼, 틀은 의심하지 않음), Fable = 뒷자리 · 브래드(틀을 의심, *LGTM*). Opus에게 *좋은 생각 같으면 하고 아니면 다른 방법을 제안해라* 를 붙인다. → [[model-temperament-routing]](신규)
- **T3 Code 사례**: 며칠씩 도는 스레드를 휴대폰에서 빨리 열리게 기록을 조각내는 작업 — Opus의 테스트 환경을 Fable이 검증해 *끝나지 않은 할 일 목록이 기록 전체를 끌고 간다* 는 문제를 짚었다. 챕터 제목의 *150분의 1* 은 캡션에 없다.
- **자체 평가판**: 종합 순위 Fable 3위(Sonnet · Opus 아래), 코드 리뷰에서 문제 있는 코드를 더 자주 통과 — 그러나 놓친 지적 대부분이 *안 고쳐도 되는 것* 이었다(Theo 재해석). *지금까지는 그랬다*, 언제든 뒤집힐 수 있다.
- 11-10 *정원사* 편의 T3 Code · Rust 재작성과 이어진다 — 이번엔 *TypeScript를 Rust로 다시 쓰는 일* 이 *검증 가능한 일 = Opus로 충분* 의 예로 나온다.

## 2026-11-19 — OpenAI 조기 테스터로서: *내가 Astra를 싫어하는 이유* ([[tech-bridge-gpt-6-2-astra-launch-day-reactions]])

GPT-6.2 [[openai-astra|Astra]] 출시 당일(2026-11-17) Theo는 *"오픈 AI가 지금까지 낸모델 중에 최악입니다."*(00:00~00:02) 한 줄을 올린 뒤, 테스트 기간에 OpenAI에 보냈던 편지를 통째로 공개했다 — *"하루 만에 186만 번 읽혔습니다."*(01:46~01:48) ⚠️ 아래는 한국어 해설이 옮겨 읽은 것이고 위키는 편지를 열지 않았다.

- **칭찬으로 시작한다** — *"3D와 게임은 세계 최고 수준이다. 컴퓨터를 다루는 능력도 코드 품질도 좋아졌다."*(01:54~01:59) Astra와 만든 리버스 프록시로 월 25,000달러를 아낀다는 말도 있다. 그리고 *"그밖에 모든 것이 진심으로 싫다."*(02:08)
- **불만 셋** — ① 엉뚱한 질문을 하고 멈춘다: *"아스트라가 또 멈췄는지 확인하는 에이전트를 따로 돌려야 했다고 적었습니다."*(02:25~02:28) ② 설명을 알아듣기 어렵다(같은 질문에 [[claude-opus-5-5|Opus 5.5]]는 한 줄) ③ 제자리를 돈다(TypeScript → Rust, 컴파일러 56% 느려짐).
- **벨웨더** — 동료 Ben과 서로 다른 게임의 레벨을 시켰는데 주제도 이름도 같았다. *"태오는 이걸 평균으로의 회계라고 불렀습니다."*(03:24~03:27)[=회귀라고]
- **2주 예측** — 첫날 열광, 둘째 날 돌아섬, 이어 *Sol이 낫지 않냐* 는 글, *"그리고 2주 뒤은 거의 잊친다."*(08:23)[=뒤에는 거의 잊힌다] 단서: *"내가 틀렸기를 정말로 바란다."*(08:26~08:28)

11-16 편(*Stop Picking The Wrong Model*)이 Anthropic 두 모델을 재는 **리뷰어** 였다면 이 편은 **벤더에 피드백을 보낸 조기 접근자** 다. 두 편 모두에서 그의 기준 모델은 Opus 5.5다. ⚠️ 예측이 맞았는지는 12월 초에야 볼 수 있다 — 위키는 이후 소스가 오면 대조한다.

## 2026-11-24 — 구글 모델로 돌아선 리뷰어: Gemini 4 Neon과 *일관성* ([[tech-bridge-theo-gemini-4-neon-capability-vs-coherency]])

11-23 업로드 해설(원 영상 `HQlk9RGx2dk`의 2차 전달, 원 자료 미열람). ⭐ **Theo의 영어 원음이 캡션에 두 곳 잡혔다** — 11-10 · 11-16 편은 원음이 전부 무캡션이었다. 나머지 발췌 열한 곳은 무캡션.

- **입장 변화.** *"구글 모델을 그렇게 욕하던 개발자가 지금 제일 좋아하는 모델로 구글 것을 뽑았습니다."*(00:00~00:04) [[gemini-4|Gemini 4]] Argon · Carbon을 혹평했던 그가 Neon을 두고 *"차라리 제미나이 5라고 불렀어야 했다고 썼습니다."*(00:07~00:11)
- **X 글.** *"왜 아무도 네온 얘기를 안 하지?"*(05:37) — *"이 글은 78만 번 읽혔습니다."*(05:39)
- **본인 원음.** *"Well, I'll tell you with my full heart behind it. They crack something special here."*(10:20~10:24) · *"the new frontier is not the capability frontier. The new frontier is coherency"*(10:48~10:51) → [[capability-vs-coherency]](신규)
- **TS Rust.** 11-10 · 11-16 · 11-19 편에 나온 TypeScript 컴파일러의 [[rust|Rust]] 재작성이 다시 시험대다 — Astra는 속도를 56% 늦췄고, Opus에 Fable을 붙여 20%쯤, Neon은 *"걸린 시간은 10시간."*(07:02~07:04) 실행 파일은 5.95배 작아지고 전체 실행 시간은 48.6% 줄었다(Theo 화면 기준).
- **습관.** Amazon에서 배운 대로 *"제품을 만들기 전에 가짜 보도자료부터 쓰는 겁니다."*(07:38~07:40) 모델에게도 계획을 블로그 글처럼 쓰게 한다.
- **자기 벤치.** 사실 설명 시험 13위 · 코드 리뷰 시험 타당한 지적 21개 · 종합 6위(Carbon 12위). 실제로 써 본 경험은 숫자보다 낫다고 했다(⚠️ ASR은 *낮다고* — 추정).
- **숨기지 않은 흠.** 스킬 이름을 대충 불렀더니 실행하지 않고 멈췄다 — *"모델 탓인지 안티 그래비티 탓인지는 모르겠다면서도 그는 이 일을 숨기지 않고 짚었습니다."*(05:29~05:33)

11-16 편의 기준 모델은 Opus 5.5였고 11-19 편까지 그랬다. 이 편에서 처음으로 *가장 좋아하는 모델* 이 Anthropic 밖으로 나간다 — 다만 그의 그래프에서 Neon · Fable · Opus는 같은 구석에 있다. ⚠️ 11-19 편의 *2주 예측*(Astra는 잊힌다)과는 별개의 주제다.

## 2026-12-22 — *Stop Trusting GPT 6.2*: 리뷰어 Sol이 581줄을 6만 줄로 ([[tech-bridge-theo-dont-use-gpt-6-2-for-code-review]])

한국어 해설(내레이션 + Theo의 영어 원음 발췌 일곱 곳, 무캡션 구간 없음. 원본 영상 `z2m8RI1upl4` 미열람). 이 위키의 Theo 편 가운데 **본인의 영어 원음이 캡션에 잡힌** 편이다.

- 경고(원음): *"I do like legitimately recommend you stop using Soul for reviews until there's a better Soul version."*(00:03~00:08)[=Sol]
- 사례(원음): *"And here's one where it blew up a 500 line of code change to 61,000 lines. I have never seen over engineering this bad in my life."*(00:49~00:59)
- 자기 벤치에 대한 결론: *"점수는 지금껏 본 것 중 최고인데 막상 써보면 아주 불쾌하다. 그러니 내 벤치마크가 엉터리였다."*(02:08~02:12)
- 실망(원음): *"This is the one thing I've relied on open AI models for is to be a thorough reviewer that finds useful things. And now it's just sending my agents down death loops that make no sense at all."*(05:49~05:59)
- 처방: 리뷰 반영 횟수 상한 + 규칙이 작성 모델에 닿는지 확인 → [[plausible-review-findings]](신규) · [[review-loop-termination]]
- 원음: *"I really hope the next releases from OpenAI clean some of this up because 62 is shaping up to be the worst models they've ever shipped."*(08:10~08:15)[=6.2]

11-19 절의 *내가 Astra를 싫어하는 이유* 와 11-24 절의 *일관성* 에 이어, 이번엔 Sol을 **리뷰어 자리에서** 내린다. 동료 Julius도 리뷰를 6.1 Sol로 되돌렸다고 한다(해설).

## 2026-12-22 — GPT-6.3 Astra: *싫어하는 이유* 에서 *가장 믿는 모델* 로 ([[tech-bridge-theo-gpt-6-3-astra-openai-is-back]])

한국어 해설(내레이션 전달 + Theo 원음 발췌 — 두 트랙 모두 원음을 영어로 잡았고 무캡션 구간이 없다, 공개 전 얼리 액세스 기간의 평가). 원본은 *holy sh*t, they're back*(`yvVo3eq0UKE`, 위키 미열람). ⭐ 이 위키의 Theo 소스 중 **본인의 영어 문장이 캡션에 그대로 남은** 편이다.

- 결론: *"The only thing I think OpenAI got wrong here is the name. This shouldn't be 6.3 Astra. This should be GPT-7."*(00:07~00:14) *"This is a great release and it puts OpenAi not just in second place again but back in first."*(08:16~08:20)
- 쓰는 양: *"써본 뒤 닷세 동안은 새 코덱스 스레드 145개 가운데 130개에서 아스트라를 골랐습니다."*(03:03~03:08)[=닷새 · Codex]
- 자기 원칙의 반복: *"토큰 가격과 실제로 일을 시킬 때 드는 돈은 전혀 다르다는 게 태오의 오랜 주장입니다."*(04:14~04:18) — 자기 제품 T3 Code의 실제 이슈로 쟀다.
- 믿음의 기준: *"태오는 새 모델을 오래 쓰다 보면 그 모델의 말과 행동을 믿어도 되는지 감이 생긴다고 말합니다."*(07:17~07:24) *"Astra is my new most trusted model. This is the one that if it says the code is ready to merge, I trust it and I merge."*(07:35~07:40)
- 독립성 주장: *"얼리 액세스를 받긴 했지만 오픈에이아이가 말을 막은 건 없다고도 강조합니다. 6.2 때는 대놓고 오픈했으니까요."*(03:26~03:33)

한 달 전 같은 계열 6.2에 *내가 Astra를 싫어하는 이유* 를 말하고 열흘 전 Gemini 4 Neon으로 돌아섰던 리뷰어가 기본 모델을 다시 바꿨다. 그래도 *남의 작업 리뷰* 와 *끝까지 버티는 성능 작업* 은 아직 맡기지 않는다고 한다. ⚠️ 표기 *테오 · 태오* 가 한 편 안에서 섞인다.

## 2026-12-22 — *Your prompts should feel delusional*: 미친 정도 7.5점과 조건 셋 ([[tech-bridge-theo-prompts-should-feel-delusional]])

12-13 업로드(12-14 07:00 KST). 한국어 해설(내레이션 + Theo의 영어 원음 발췌 아홉 곳 약 3분 21초 — 영상의 39%가 영어로 캡션에 잡힘, 무캡션 구간 없음. 원본 영상 `DkNUoPbqdQ4` · PR 원문 미열람). 이번엔 본인의 영어 문장이 캡션에 있다.

- 주장: *"I want to encourage you guys to try and make your agents do things that shouldn't be possible."*(00:04~00:08) → [[delusional-prompts]](신규)
- 자기 점수: *"결과는 10점 만점에 7.5. 자정이 넘으면 9.2까지 올라갔습니다."*(01:08~01:13)
- 사례 넷(T3 Code): 테스트 *"26,000개 가운데 만 천 개."*(01:32) · 대화방 데이터 *"전체로는 85%가 줄었습니다."*(03:45) · TypeScript 검사기의 Rust 이전(*기존 고 버전 크기의 1/3 남짓*) · 대화방 재열기 — Opus 8% · Fable 30% · Gemini 계열 *Neo* 86%(12시간, 36,000줄 PR) → Fable이 300줄로 다시 뽑음.
- 측정부터: *"And I often start these types of delusional explorations with finding a way to measure the thing, because the agent will gladly work indefinitely on crazy things as long as there's some end goal that it can validate against."*(04:51~05:02)
- 탐색용 PR: *"Because the PR was exploratory. It was to see what could be done. And now I have a reference point that I can throw other agents at."*(05:11~05:19)
- 맺음: *"or are you just using it to close Jira tickets as you have for the rest of your career?"*(08:13~08:17)

위 11-11 절의 *정원사* (코드베이스를 가꾼다)와 이번 *미친 프롬프트* 는 같은 사람의 두 얼굴로 읽힌다 — 크게 시키되 결과는 정원사처럼 다시 가꾼다(36,000줄 → 300줄). ⚠️ 이 연결은 위키의 읽기다.

## 2026-12-22 — *This Might Change Computers Forever*: Skydive 생방송 시험과 접근성 ([[tech-bridge-theo-openai-skydive-no-mouse-keyboard]])

한국어 해설(내레이션 + Theo의 영어 원음 발췌, 무캡션 6초 한 곳. 원본 영상 `UJMrCTgJi0I` · OpenAI 커뮤니티 글 미열람). 앞 절(Sol 리뷰어)과 같은 달, 이번엔 OpenAI 제품에 **열광하는** 쪽이다.

- 접근성(원음): *"Do you have any idea how useful this is for people who don't have like proper dexterity with their hands?"*(01:37~01:41) *"Like like this is what people imagined when we talked about AI initially."*(01:49~01:51) — 해설은 그가 손에 깁스를 했던 때를 떠올렸다고 옮긴다.
- 닿지 않던 앱(원음): *"Discord does not have good integrations for things like agents."*(03:11~03:13) *"If you hit me up on Discord, my agents don't see that."*(03:23~03:27)
- 비교(원음): *"The closest thing I can think of to this for my recent experience is is how it felt after you set up the Apple Vision Pro for the first time."*(07:55~08:03)
- 유보: *"테오도 아직 허술한 데가 있고 완벽과는 거리가 멀다고 인정합니다."*(07:47~07:49)

→ [[openai-skydive]]. Theo의 OpenAI 평가가 모델(Astra · Sol)에는 박하고 이 제품에는 후하다 — 같은 회사라도 무엇을 보느냐로 갈린다(위키의 읽기).

## 2026-12-30 — *Anthropic is being weird again*: 위험은 인정하고 동기는 의심한다 ([[tech-bridge-theo-anthropic-blocks-pretraining-research]])

한국어 해설(인용은 ko-orig, `원본` 표시는 Theo 영상의 영어 자동 자막, `글` 표시는 Anthropic의 2026-12-18 글 원문).

원본은 `1O_OzyG6AuQ`(23:53, 2026-12-27).

- 위험 쪽: *"If Opus 5.6 is smart enough to help another party recreate Opus 5.5 but without the safeguards, that is genuinely dangerous."*(04:53~05:00)
- 동기 쪽: *"I'm nigh positive if there wasn't a competitive difference, it is unlikely they would be pursuing this the way they are."*(06:52~06:58)
- 회사가 말한 상업적 손해는 작다고 본다: *"There aren't that many commercial cases they would be selling to"*(원본 18:08~18:09)
- 본인 경험: T3 Code를 만들며 막힌 적은 없고, 컴파일러의 바이트코드 최적화에서 한 번 막혔다.
- 맺음: *"I have no idea at all."*(07:52~07:53)
- ⚠️ 출시 모델이 내부의 큰 모델로 학습됐고 회사 비밀이 이미 모델 안에 있다는 말은 그의 추정이다. 해설도 확인할 수 없다고 적는다.
