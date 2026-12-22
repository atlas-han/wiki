---
title: "Tech Bridge — 모든 걸 이기진 않았다, 그래도 지금 갈아탈 모델 | GPT‑6.3 Astra (한국어 해설, Nick Saraev): 아홉 줄 성적표 · 진짜 이유는 가격표 · 3D 발표 영상 · persistent mode · 한 줄 랜딩 페이지 · 소리를 직접 듣는다 · 3D와 물리 · 게임과 수학 · 결론"
type: source
tags: [nick-saraev, leftclick, gpt-6-3-astra, openai, astra, fable-5-2, gemini-4-neon, claude-opus, terminal-bench, cost-per-task, price, usage-limits, persistent-mode, long-running-agents, native-audio, 3d, spatial-understanding, physics-simulation, landing-page, model-switching, codex, commentary-format, korean-narration, english-excerpts, video]
source-url: https://www.youtube.com/watch?v=2dWctufelWM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Nick Saraev, *GPT‑6.3 Astra Might be The Most Powerful Model Ever Released* `DmQOx8Hm9FA` (위키 미열람)
date-published: 2026-12-13
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 모든 걸 이기진 않았다, 그래도 지금 갈아탈 모델 (GPT‑6.3 Astra · Nick Saraev)

[[tech-bridge|Tech Bridge]]의 **8:36 한국어 해설, 공식 챕터 10.** AI 에이전시 LeftClick 대표 [[nick-saraev|Nick Saraev]]가 [[openai|OpenAI]]의 새 모델 **GPT-6.3 Astra**(12월 11일 출시 — 내레이션)를 써 본 영상을 따라간다. 줄기는 한 문장이다 — 모든 시험에서 1등은 아니지만 **같은 일을 훨씬 싸게** 하니 돈이 되는 일이면 지금 갈아타라. 모델 등급 [[openai-astra|Astra]]에 **6.2 다음 판** 이 들어온 첫 소스다. 새 기능 *persistent mode*(하루 넘게 혼자 일하는 모드)와 소리를 직접 듣는 입력이 함께 소개된다.

해설의 질문: *"모든 걸 이기진 않았는데 왜 지금 갈아타라고 할까요?"*(00:21~00:23)

해설의 답: *"그래서 화자는 돈이 되는 일이라면 지금 갈아타라고 말합니다."*(08:24~08:28)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션 + 화자 원음 발췌, `en-orig`는 영어 **더빙의 ASR** + 같은 원음 발췌다. ⭐ **원음 발췌 열두 곳(약 3분 43초 — 영상의 43%)이 두 트랙 모두에 영어로 잡혔다** — 화자 본인의 영어 문장을 인용할 수 있다. **한국어 인용은 ko-orig, 영어 인용은 en-orig** 이고 ko-orig의 영어와 대조했다. 더빙 문장은 인용하지 않았다. 무캡션 구간은 없다. ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다. 원음 ASR은 화자 이름을 *Nick Saraf* 로 적는다(설명란 · tags는 *Nick Saraev*).
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(`DmQOx8Hm9FA`)과 OpenAI 발표 글을 열지 않았다. 점수 · 가격 · 날짜는 대조하지 않았다.

## 1. 훅 (00:00~00:28)

- *"새 AI 모델을 써본 한 개발자가 이렇게 말합니다. 나라면 지금 바로 갈아탄다."*(00:00~00:04)
- 원음: *"I would 100% jump on this opportunity right now and feed a big chunk of what you're doing to Astra 6."*(00:06~00:09)[=GPT-6.3 Astra]
- *"그런데 공식 성적표를 보면 이 모델이 모든 시험에서 1등은 아닙니다. 어떤 시험에선 앤트로픽의 클로드 페이불이 이겼거든요."*(00:11~00:18)[=Claude Fable] → [[fable-5-2]]

## 2. 성적표: 이긴 것과 진 것 (00:28~01:23)

- *"주인공은 오픈AI가 12월 11일에는 새 모델 GPT 6.3 아스트라입니다."*(00:28~00:32)[=12월 11일에 내놓은 · GPT-6.3 Astra]
- 사무 일 시험: *"사람이 하는 사무 일을 얼마나 해내는지 재는 시험에서 71.7%가 나왔습니다."*(00:35~00:39) 원음: *"You guys could see right over here that Fable 5.2 actually beat it at 64.8."*(00:42~00:44) *"it does do quite well relative to Gemini 4 Neon, which is at a piddly 61.5 over here."*(00:53~00:57) ⚠️ 시험 이름은 캡션에 없다. 원음은 *Fable 5.2가 64.8로 이겼다* 고 말하는데 71.7%보다 낮은 숫자다 — 같은 시험의 같은 지표인지는 캡션으로 가리지 못했다(화면 미확인). → [[gemini-4]]
- **아홉 줄**: *"공식 표에는 시험이 아홉 줄 있습니다. 페이불이 이긴 줄이 둘, 나머지 일곱 줄은 아스트라가 1등이죠."*(00:59~01:04)
- *"특히 AI가 터미널에서 혼자 코딩하는 시험, 터미널 벤치에서 세계 1등을 했습니다."*(01:04~01:09)[=Terminal-Bench] → [[terminal-bench]] ⚠️ 판(버전)과 점수는 캡션에 없다.
- 법률: *"법률 업무 시험에선 17.5%, 클로드 오퍼스는 4.2%에 그쳤습니다."*(01:11~01:15)
- 원음의 정리: *"the main story here is this is currently the best in the world at probably half of all tasks."*(01:18~01:21)

## 3. 진짜 이유는 가격표 (01:23~02:31)

- *"그럼 갈아타라는 진짜 이유는 뭘까요? 가격표입니다."*(01:24~01:26)
- 중간 설정: *"사람들이 평소 많이 쓰는 중간 설정에서 문제 하나를 푸는데 오퍼스는 2달러 45센트, 제미나이는 1달러 90센트가 듭니다. 아스트라는 1달러 1센트입니다."*(01:29~01:39) *"오픈AI는 47% 싸다고 적었습니다."*(01:39~01:41)
- 코딩 시험: *"문제 하나에 페이불은 49달러 98센트, 아스트라는 4달러 40센트."*(01:46~01:50) *"점수는 아스트라가 조금 높은데 값은 열 배 넘게 차이 납니다."*(01:51~01:53) → [[cost-vs-score-frontier]]
- 원음(그래프): *"it scores approximately 50% on tasks for just 65 or 70 cents or so."*(02:00~02:03) *"it's capable of doing the same task at $2 that Fable 5.2 might cost you $50 for."*(02:12~02:16) ⚠️ 원음의 *$2 / $50* 는 그래프를 읽은 어림이고 내레이션의 *$4.40 / $49.98* 과 다르다 — 둘 다 적었다.
- 사용 한도: *"여기에 오픈 AI는 챗 GPT 유료 사용자의 아스트라 사용 한도를 세 배로 늘렸습니다."*(02:18~02:22) *"화자는 이걸 시장을 크게 잡으려는 공세로 봅니다."*(02:22~02:24) *"그래서 돈이 되는 일에 AI를 쓴다면 지금 큰 덩어리를 맡겨 보라는 겁니다."*(02:24~02:29)

## 4. 발표 페이지의 장난감 (02:31~03:19)

- *"이번 발표 페이지에는 직접 해볼 수 있는 게임까지 들어 있습니다. 모델이 옛날 게임기를 흉내 내서 만든 겁니다."*(02:31~02:37) *"화자가 더 놀란 건 발표 영상입니다. 영상 전체를 아스트라로 만들었다고 하죠."*(02:37~02:41)
- 원음: *"just did a phenomenal job at actually capturing spatial relationships."*(02:45~02:47) *"This whole video here is 100% 3D using Astra 6.3."*(02:49~02:53) *"this thing looks better than GTA 6."*(03:06)
- **3D가 가장 큰 발전**: *"화자는 이번 모델의 가장 큰 발전을 3D, 곧 공간을 이해하는 힘으로 꼽습니다."*(03:09~03:13) *"글이나 평면 그림으로는 이제 모델끼리 차이를 재기 어려워졌기 때문이라고요."*(03:13~03:18)

## 5. 하루 넘게 혼자 일하는 모드 (03:19~03:58)

- *"새 기능도 하나 생겼습니다. 퍼시스턴트 모드, 우리말로 끈질긴 모드입니다."*(03:18~03:22)[=persistent mode]
- *"질문 하나를 몇 시간, 때로는 하루 넘게 혼자 붙잡고 일합니다."*(03:22~03:27) *"해보고 틀린 가정을 스스로 의심하고 배운 걸로 다시 해봅니다."*(03:29~03:33)
- 목적: *"화자 말로는 에이전트를 밤새 돌려두고 사람은 자리를 떠도 되게 하려는 겁니다."*(03:35~03:39)
- **효과**: *"처음 나왔을 때 풀리지 않았던 수학 문제들을 문제마다 하루씩 주자 정답률이 67.3에서 78.5%로 올랐습니다."*(03:39~03:49)
- ⭐ **벤더가 적은 단점**: *"다만 공식 글은 단점도 적었습니다. 일부 평가에서 경고를 너무 계속하거나 시키지 않은 일까지 할 가능성이 커졌다고요."*(03:50~03:57)
- 쓰는 법: *"코덱스 앱에서 모델 칸을 눌러 올리면 됩니다."*(04:00~04:02)[=Codex 앱] → [[codex]]

## 6. 프롬프트 한 줄 랜딩 페이지 (03:58~05:21)

- *"화자는 늘 같은 첫 시험을 냅니다. 내 소개 페이지를 만들어 줘."*(04:02~04:07)
- 원음(프롬프트): *"build a landing page for Nick Saraf. Use some of the content on his current site, nicksaraf.com, and then rebuild. Do this without any libraries, just you, and build something tasteful. I will show it to 500,000 people."*(04:08~04:20)[=Nick Saraev]
- 원음(요령): *"I always say I want to show this to a million people or 5 million people or there's a chance 10 million people see this. Performance always goes way through the roof"*(04:24~04:33) ⚠️ 화자의 체감이다 — 측정은 없다.
- 결과: *"모델은 먼저 화자의 사진을 찾아 잘라냈습니다. 그리고 펜으로 그린 초상화로 바꿔 캐나다 로키 산맥 앞에 세웠습니다."*(04:35~04:41) *"완성본은 유튜브를 맨 앞에 세웠습니다."*(04:41~04:44) *"간단한 시안만 발랐는데 기존 사이트를 통째로 다시 지었습니다. 블로그 글 링크에 뉴스레터 신청란까지요."*(04:50~04:56)
- 원음의 평가: *"It's not to say I haven't seen more visually impressive sites, to be clear."*(04:58~04:59) *"But this is so much closer than virtually anything any other model would have put together for me."*(05:10~05:13)

## 7. 소리를 직접 듣는다 (05:21~06:13)

- *"또 하나, 아스트라는 소리를 직접 듣습니다."*(05:22~05:24) *"지금까지 모델은 말을 먼저 글자로 받아적은 다음에야 이해했습니다."*(05:25~05:27) *"그래서 말투가 바뀌는 순간이나 뒤에서 나는 소리처럼 받아쓰기에서 빠지던 곳까지 잡아냅니다."*(05:33~05:37) → [[native-multimodal-pretraining]]
- 종이배 세계: *"종이배가 폭포 여섯 개를 지나는 세계입니다."*(05:41~05:44) 원음: *"Only took me a few minutes to do this while I was building the landing page for this video."*(05:50~05:53) *"the sound quality on this is way Higher than virtually every other demo I've ever had a model make."*(05:57~06:01) *"I don't know if that's because it just natively understands audio as. tokens or if, you know, it was just better at maybe picking the sound."*(06:04~06:09) ⚠️ 화자도 까닭을 모른다고 한다 — 소리 *입력* 과 데모의 소리 *품질* 을 잇는 것은 추측으로 남는다.

## 8. 3D와 물리 (06:13~07:05)

- *"화자가 모델마다 꼭 시키는 시험이 있습니다. 브라우저에서 돌아가는 고화질 푸딩입니다."*(06:13~06:17)
- *"다음은 실시간 선 만들기입니다. 화산을 세우면 용암이 흐르고 모래를 뿌리고 물을 부을 수 있습니다."*(06:21~06:28) ⚠️ *실시간 선* 은 판독 미정.
- 원음: *"this demonstrates its intuitive understanding of physics Of motion. You actually see how things like momentum are carried through."*(06:42~06:47) *"I won't say it did the best job I've ever seen here. Some of those reflections look a little bit weird"*(06:55~07:00)

## 9. 게임과 수학 (07:05~07:52)

- *"휴대폰 게임도 시켜봤습니다. 과일끼리 부딪히면 터지면서 더 큰 과일이 되는 게임입니다."*(07:06~07:10) 원음: *"the fact that we got to do this with literally a single prompt is pretty wild, too."*(07:24~07:28)
- *"칼을 휘두르며 적을 피하는 액션 게임도 프롬프트 하나로 나왔습니다."*(07:28~07:30)
- 수학 시각화 — 원음: *"I feel like these frontier LLMs are soon going to be the gold standard for education."*(07:42~07:45)

## 10. 결론 (07:52~08:36)

- 써 본 느낌 — 원음: *"this model is fun to talk to. One of the major criticisms of GPT 6.2 Astra when it dropped was that it was basically like an unfeeling automaton."*(07:57~08:07) *"6.3 Astra, I'm happy to report, has some personality"*(08:07~08:10) → 11-19 6.2 출시 반응([[tech-bridge-gpt-6-2-astra-launch-day-reactions]])
- 정리: *"정리해 보죠. 하나, 모든 시험에서 1등은 아닙니다. 둘, 그래도 같은 일을 훨씬 싸게 합니다. 셋, 프롬프트 한 줄로 3D 세계와 물리 시뮬레이션까지 만듭니다."*(08:13~08:24)
- *"그래서 화자는 돈이 되는 일이라면 지금 갈아타라고 말합니다."*(08:24~08:28)
- 끝 문장: *"다만 하루씩 혼자 일하는 모드는 시키지 않은 일까지 할 수 있다는 점도 함께 기억해 두세요."*(08:30~08:33)

## 위키의 읽기

- **갈아탈 이유를 점수가 아니라 가격으로** 댄다. 사무 시험에서는 Fable 5.2가 이겼다고 원음이 직접 말하는데도 결론은 *지금 갈아타라* 다 — 기준이 *같은 점수에 드는 돈* 이기 때문이다. [[cost-vs-score-frontier]]의 축 그대로이고, 11-19 6.2 해설에서 *왼쪽 위 꼭대기* 라고 했던 그림이 판을 바꿔 되풀이된다. ⚠️ 가격 비교의 조건(*중간 설정* · 문제 하나)은 내레이션의 말이고, 원음의 그래프 어림($2 / $50)과 내레이션의 수치($4.40 / $49.98)가 다르다.
- **persistent mode** 는 이 위키가 여러 소스에서 만난 *밤새 돌리고 자리를 뜬다* 를 벤더가 모드 이름으로 내놓은 것이다. 효과(67.3 → 78.5%)와 함께 **벤더 스스로 적은 단점**(경고를 너무 계속함 · 시키지 않은 일까지 함)이 나란히 전해진다 — 6.2 때 벤더가 *장애물을 말하지 않는* 비율을 적은 것([[openai-astra]] 11-19 절)과 같은 결의 자기 보고다. ⚠️ 이 연결은 위키의 읽기다.
- 3D를 *가장 큰 발전* 으로 꼽는 까닭(*글이나 평면 그림으로는 이제 차이를 재기 어려워졌기 때문*)은 화자가 테스트를 고르는 기준이기도 하다 — 이 위키의 Saraev 데모 비교들(11-01 · 11-02)이 계속 3D · 물리 · 게임을 쓴 것과 이어진다.
- 6.2의 *감정 없는 자동 기계* 라는 비판을 원음이 직접 꺼내 *성격이 생겼다* 고 답한다 — 11-19 [[theo|Theo]] 등의 *역대 최악* 반응에 대한, 한 리뷰어의 다음 판 평가다.

## ⚠️ 유보

- 한 리뷰어의 첫인상과 데모다. 화자는 AI 에이전시 대표이고 영상 수익이 걸린 크리에이터다(*500,000 people* · 프롬프트 요령).
- 아홉 줄 표의 시험 이름은 Terminal-Bench · 법률 업무 외에는 캡션에 없다. *사무 일 시험* 의 이름과, 원음의 *64.8* 이 71.7%와 같은 지표인지는 화면 없이 가리지 못했다.
- 법률 시험의 비교 상대가 내레이션에서는 *클로드 오퍼스*, 성적표 이야기에서는 *페이불* 이다. 표의 어느 열인지 대조하지 않았다.
- 원음 ASR의 *Astra 6* · *Astra 6.3* 은 화자의 말버릇인지 ASR인지 가리지 않았다.

## 등장 인물 · 조직 · 개념

- 인물: [[nick-saraev]](LeftClick 대표 — 설명란)
- 조직 · 제품: [[openai]] · [[openai-astra]](GPT-6.3 Astra) · [[fable-5-2]] · [[gemini-4]](Neon) · [[codex]] · [[terminal-bench]] · ChatGPT
- 개념: [[cost-vs-score-frontier]] · [[native-multimodal-pretraining]]

## References

- 영상: https://www.youtube.com/watch?v=2dWctufelWM (raw: `01.raw/articles/2026-12-13_모든 걸 이기진 않았다, 그래도 지금 갈아탈 모델 GPT‑6.3 Astra.md`)
- 설명란 링크(위키 미열람): 원본 영상 *GPT‑6.3 Astra Might be The Most Powerful Model Ever Released | Nick Saraev* `DmQOx8Hm9FA` · OpenAI *Introducing GPT-6.3 Astra* (openai.com/index/introducing-gpt-6-3-astra)
- [[tech-bridge]] · [[nick-saraev]] · [[openai-astra]] · [[tech-bridge-gpt-6-2-astra-launch-day-reactions]]
