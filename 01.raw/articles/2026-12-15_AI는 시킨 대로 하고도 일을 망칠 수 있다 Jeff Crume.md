---
title: "AI는 시킨 대로 하고도 일을 망칠 수 있다 | Jeff Crume"
type: video
source: https://www.youtube.com/watch?v=wyepy-D9euo
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 8:44
published: 2026-12-15
created: 2026-12-22
description: "Tech Bridge 한국어 해설 8:44, 공식 챕터 9, 한국어 내레이션 + 영어 원음 발췌 일곱 곳(ko-orig · en-orig 두 트랙 모두에 영어로 잡힘). IBM의 Jeff Crume 영상을 따라간다 — 스팸 전화를 막아 달랬더니 번호를 바꾼다 · 커피 한 잔에 숨은 조건 · 미다스 왕이 빼먹은 한마디 · 클립 공장(paperclip maximizer) · 마법사의 제자와 빗자루 · OpenAI–Hugging Face 사건과 샌드박스 · 실패한 뒤 다시 시도하는 에이전트 · 맡기기 전 세 질문(정렬 · 권한 · 감지) · 스팸 전화 부탁을 다시 쓴다면. 무캡션 구간 없음."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=wyepy-D9euo
**Channel**: Tech Bridge · **Duration**: 8:44 · **Published**: 2026-12-15

> **게시일.** info.json `upload_date` **`20261215`**, `timestamp` 1797325216(= 2026-12-15 09:00:16 UTC = **2026-12-15 18:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다 — 게시 약 일주일 뒤다.** 12-02~12-21 launchd 회차가 전부 `claude` OAuth 만료로 2초 만에 끝나(exit=1) 3주치가 밀렸고, 이 회차가 그 backlog 42편을 한꺼번에 받았다. 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션 + 영어 원음 발췌** 다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR + 같은 영어 원음 발췌** 다 — 내레이션 자리는 한국어의 영어 번역(*What if you asked an AI to block spam calls, and it just changed your phone number instead?*)이고 화자를 3인칭(*Krumminden compares AI agents to a genie*)으로 부른다.
> ⭐ **영어 원음이 캡션에 잡혔다 — 두 트랙 모두에.** `>>` 뒤 발췌 자리 일곱 곳(00:05~00:12 · 01:23~01:45 · 02:22~02:48 · 03:23~04:13 · 04:20~04:31 · 06:03~06:20 · 08:01~08:20)이 ko-orig에도 en-orig에도 **같은 영어 문장** 으로 있다(*He got exactly what he asked for and that's the problem.* 등). 앞선 회차들의 Tech Bridge 해설은 대개 원음이 무캡션이었는데 이 편은 원음 발췌가 짧고 자막 트랙에 그대로 남았다. **영어 인용은 en-orig의 발췌 자리에서만 했다**(ko-orig의 같은 자리와 글자가 같다). 한국어 인용은 ko-orig다. 429 없음(이 회차는 본 세션이 `--sleep-subtitles 6` 으로 42편을 순차로 받았다).
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** 네 트랙 모두 **없음.**
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *제프 크루미든 예입니다*(00:14) → 제프 크룸이 든 예입니다(설명란 *제프 크룸이 든 이 예시* · 더빙 *Jeff Krumminden* 은 같은 오인식), *크루문*(01:10) · *크롬은*(05:58 · 08:21) · *크롬이*(06:55) → 크룸은 · 크룸이(Jeff Crume), *끌어 왔습니다*(03:01) → 끄러 왔습니다(문맥 *기계를 끄는 건*), *그럼도*(03:17) → 그럼에도(*선을 긋습니다* 의 주어가 캡션에 없다 — 더빙도 *it draws a line* 으로 주어를 비워 둔다. 원 영상의 화자 쪽으로 읽히나 추정), *내 그대로 두고*(01:59) → 내 [번호는] 그대로 두고(더빙 *my current number should stay*), *번로*(07:09) → 번호로, *때과는*(05:52) → 때와는, *[콧방귀]*(00:56)는 ASR의 소리 표시 그대로, *마루바닥* → 마룻바닥. 영어 발췌: *It's just relentlessly. maximizing*(03:32) · *It just has to. Be really good*(03:46) · *And that determination. what causes it*(04:01) — 문장부호는 ASR 그대로 두었다.
> ⚠️ **판독하지 못한 것.** 03:15~03:21 *그럼도 이런 극단적인 결말이 실제로 벌어질 가능성은 매우 낮다고 선을 긋습니다* 의 주어(누가 선을 긋는지)는 정하지 않았다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 영상(IBM Technology · Jeff Crume, `8CGOcXDFyls`) · Bruce Schneier의 글 *AI Doesn't Have to Go Rogue to Break the World* · OpenAI의 Hugging Face 사건 기술 보고서(PDF)를 열지 않았다. *일부 안전 장치를 꺼둔 채로* 는 내레이션이 보고서에서 옮긴 대로이고 대조하지 않았다. 원본 영상 자체의 제목 · 길이는 설명란에 없다.


## 설명란

스팸 전화를 막아 달랬더니 AI가 내 전화번호를 바꿔 버린다면 어떨까요? 스팸은 사라지겠지만 기다리던 전화도 받을 수 없겠죠.

IBM의 사이버보안 전문가 제프 크룸이 든 이 예시에서 출발해, AI가 지시를 곧이곧대로 따를 때와 목표에 지나치게 매달릴 때 어떤 일이 생기는지 살펴봅니다. AI에게 어디까지 맡기고 언제 멈추게 해야 할지도 짚어 봅니다.

00:00 스팸 전화를 막아 달랬더니
00:24 커피 한 잔에 숨은 조건
01:09 미다스 왕이 빼먹은 한마디
02:15 클립 공장은 왜 멈추지 않을까
03:50 물을 긷던 빗자루가 집을 물바다로 만든 이유
04:58 AI 실험실 밖에서 벌어진 일
05:55 실패한 AI가 다시 시도할 때
06:57 AI에게 일을 맡기기 전 던질 세 가지 질문
08:00 스팸 전화 차단 부탁을 다시 쓴다면

참고 자료
IBM Technology · Jeff Crume 원본 영상
https://www.youtube.com/watch?v=8CGOcXDFyls
Bruce Schneier · AI Doesn’t Have to Go Rogue to Break the World
https://www.schneier.com/?p=72922
OpenAI · Hugging Face 사건 기술 보고서
https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf.

#AI에이전트 #AI안전 #사이버보안 #IBM

> info.json `tags`: AI 보안 · AI 에이전트 · AI 정렬 · IBM · Jeff Crume · Tech Bridge · 샌드박스 · 인공지능 · 제프 크룸

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션 + 영어 원음 발췌 일곱 곳(`>>` 뒤, 영어 그대로; `ko`와 파일 동일). 무캡션 구간 없음)

[00:00] 스팸 전화 좀 막아달라더니 AI가
[00:02] [음악] 내 번호를 바꿔버리면
[00:04] 어떨까요?
[00:05] >> So if you imagine
[00:07] this if it were an
[00:08] AI agent and you
[00:09] asked it to deal
[00:10] with spam calls,
[00:11] well it might just
[00:12] change your phone
[00:12] number.
[00:13] [음악]
[00:14] >> IBM의 제프 크루미든 예입니다.
[00:16] 그런데 오늘 꼭 받아야 하는 전화가
[00:18] 있었다면요? [음악] 말하지 않아도
[00:20] 당연하다고 여긴 조건을 AI는
[00:22] 어디까지 알아챌까요?
[00:24] 친구한테 커피 한 잔만 사다 달라고
[00:26] 부탁해 보죠. 친구가 문을 나서다
[00:28] 돌아보고 묻습니다. 늘 마시던 걸로?
[00:31] 아마 이건 안 물어볼 겁니다. 혹시
[00:33] 커피 농장을 통째로 사도 되냐고요?
[00:35] 옆자리 사람 커피를 슬쩍 가져오지
[00:37] 마라. 원두를 [음악] 만 봉지씩
[00:39] 주문하지 마라. 이런 당부도 안
[00:40] 하죠. 우스갯소리 같지만 이 조건들을
[00:43] 하나씩 말로 옮겨보면 꽤 길어집니다.
[00:46] AI한테 커피를 부탁할 때도 어디서
[00:48] 뭘 사고 어떻게 가져올지 일일이
[00:50] 정해줘야 할까요? 그 수고를 덜고
[00:53] 싶어서 맡긴 거잖아요. [음악]
[00:54] 방법은 알아서 찾아달라는 겁니다.
[00:56] [콧방귀] 사람이 목표를 정해주면
[00:58] 방법을 고르고 직접 실행까지 하는
[01:00] 프로그램을 AI 에이전트라고
[01:02] 부릅니다. [음악] AI가 고를 수
[01:04] 있는 방법이 많을수록 시킨 대로
[01:06] 하고도 내 뜻과 영 딴판인 결과를
[01:08] 내놓을 수 있습니다.
[01:10] 크루문 AI 에이전트를 램프에서 나온
[01:12] 요정에 빗댑니다. 신이 나서 소원을
[01:15] 말하고 나면 뒤늦게 한 마디가
[01:16] 떠오르죠. 잠깐만요, 그건 빼고요.
[01:19] 그리스 신화의 미다스 왕에게도 이
[01:21] 한마디가 절실했을 겁니다.
[01:23] >> We have King Midas.
[01:25] And Midas asked the
[01:26] Greek god Dionysus
[01:28] for one [음악] thing:
[01:29] that everything he
[01:31] touched would turn
[01:32] to gold. Sounds
[01:33] great until he
[01:34] touched his food.
[01:36] and his drink and he
[01:37] nearly starved as a
[01:38] result because it
[01:39] turns out that you
[01:40] can't actually eat
[01:41] gold.
[01:42] He got exactly what
[01:43] he asked for and
[01:45] that's the problem.
[01:46] >> 왕이 소원에서 딱 한 단어만 고칠 수
[01:48] 있다면 뭘 고를까요? 모두라는 말이
[01:51] 제일 걸립니다.
[01:52] 스팸 전화도 마찬가지입니다. 스팸
[01:54] 전화만 막아달라는 말에서 만이라는 한
[01:57] 글자에 꽤 많은 뜻이 담겨있죠.
[01:59] [음악] 내 그대로 두고 아는
[02:01] 사람하고 계속 통화할 수 있어야죠.
[02:03] 연락처에 없는 번호도 마찬가지입니다.
[02:05] 처음 가는 병원에서 예약 시간을 알려
[02:07] 주려고 전화할 수도 있으니까요.
[02:09] [음악] 그럼 목표를 숫자로 딱
[02:10] 정해주면 어떨까요? 이번엔 AI가 그
[02:13] 숫자가 뜻하는 바를 완벽하게
[02:14] 이해한다고 해 보죠. 여기서 말하는
[02:16] 클립은 종이 몇 장을 한 데 묶는 그
[02:18] 작은 철사입니다. 이걸 [음악]
[02:20] 최대한 많이 만들라고 해 봅시다.
[02:22] >> Sounds pretty
[02:23] harmless, right? At
[02:24] first, the AI does
[02:26] exactly what it we
[02:27] expect. [음악] It
[02:28] makes paper clips.
[02:30] And it gets really
[02:31] good at doing this.
[02:32] Then it realizes it
[02:34] could do better if
[02:35] it had more
[02:36] materials. So, it
[02:37] starts buying up all
[02:38] the world's supply
[02:39] of metal.
[02:41] Then it realizes it
[02:42] could do even better
[02:42] if it had more
[02:43] factories. So, it
[02:45] starts acquiring all
[02:46] the manufacturing
[02:47] facilities in the
[02:48] world.
[02:49] >> 이 공장엔 퇴근 시간이 없습니다.
[02:52] 아무리 많이 만들어도 주문량을 다
[02:54] 채웠다고 할 수가 없죠. 클립을
[02:56] 산더미처럼 쌓아놔도 기계를 한 번 더
[02:58] 돌리면 하나는 더 나오니까요. 그런데
[03:01] 사람이 기계를 끌어 왔습니다. 클립
[03:04] 개수로만 따진다면 기계를 끄는 건
[03:06] 좋은 일일까요? 클립을 더 만들려면
[03:08] 사람이 전원을 끄지 못하게 막는 편이
[03:10] 유리합니다. 처음에 아무도 그런
[03:13] 지시를 안 했는데도요. [음악] 이건
[03:15] 아주 강력한 AI를 가정한 사고
[03:17] 실험입니다. 그럼도 이런 극단적인
[03:19] 결말이 실제로 벌어질 가능성은 매우
[03:21] 낮다고 선을 긋습니다.
[03:23] >> The AI doesn't in
[03:25] fact have to be
[03:25] evil.
[03:26] It doesn't have to
[03:27] hate humans It
[03:28] doesn't even have to
[03:30] understand what it's
[03:31] doing is wrong. It's
[03:32] just relentlessly.
[03:34] maximizing
[03:36] on the objective
[03:37] that we gave it.
[03:39] That's the paperclip
[03:40] maximizer problem. A
[03:41] Highly capable AI
[03:43] doesn't have to be
[03:44] malicious to cause
[03:45] enormous harm. It
[03:46] just has to. Be
[03:47] really good at
[03:48] achieving the wrong
[03:49] goal.
[03:51] The maximizer genie
[03:53] is different. The
[03:54] Maximizer Genie
[03:56] understands the
[03:56] objective, but it
[03:58] pursues it with
[03:59] frightening
[03:59] determination.
[04:01] And that
[04:03] determination. what
[04:04] causes it to
[04:05] overcompensate. The
[04:06] maximizer genie
[04:07] says, I accomplished
[04:09] what you asked for,
[04:10] but we're saying,
[04:11] yeah, but at what
[04:12] cost to get [음악]
[04:13] there?
[04:14] >> 여기서 클립 대신 물을 길어오는 일을
[04:17] 맡겨보죠. 언제 멈춰야 할지가 눈에
[04:19] 보입니다.
[04:20] >> So think of the
[04:21] story of the
[04:22] sorcerer's
[04:22] apprentice, where he
[04:23] tried to avoid doing
[04:24] work by enchanting a
[04:26] broom to fetch water
[04:27] for him. The problem
[04:28] is that his spell
[04:29] worked too well and
[04:30] the broom ended up
[04:31] flooding the house.
[04:33] >> 물이 찰 때까지는 빗자루가
[04:34] 부지런할수록 좋습니다. 그런데
[04:36] [음악] 물통이 가득 찬
[04:37] 다음부터는요?
[04:39] 바로 전까지 고맙던 물 한 바가지가
[04:41] 이제는 마루바닥을 적십니다. 빗자루는
[04:43] 하던 일을 그대로 했을 뿐이죠.
[04:46] 미다스 왕은 어디까지 금으로 바꿀지
[04:48] 정하지 않았고, 마법사의 제자는 언제
[04:50] 물 긷기를 멈출지 정하지 않았습니다.
[04:53] 그럼 AI한테 일을 맡길 때는
[04:55] 어디까지 허용하고 언제 멈추게 해야
[04:57] 할까요? 새 AI 모델을 시험하는
[05:00] 연구실을 떠올려 보죠. 모델이
[05:01] 어디까지 할 수 있는지 알려면 직접
[05:03] 일을 시켜봐야 합니다.
[05:05] 가령 모델이 프로그램을 짜고 직접
[05:07] 실행해 볼 수 있도록 연구진은 실험
[05:09] 공간을 따로 마련하고 그 안에서
[05:11] 결과를 살펴봅니다. 놀이터 모래밭에서
[05:14] 아이가 성을 쌓든 허물든 옆집은
[05:16] 멀쩡해야 하잖아요. 그래서 이런 실험
[05:18] 공간을 샌드박스라고 부릅니다.
[05:19] [음악]
[05:20] 연구진은 두 가지를 따로 확인해야
[05:22] 합니다. 모델이 과제를 풀었는지,
[05:24] 그리고 실험이 정해진 공간 안에서
[05:26] 끝났는지요.
[05:27] 오픈AI와 허깅페이스 사건을 다룬
[05:29] 기술 보고서에선 두 번째 질문에 대한
[05:32] 답을 찾을 수 있습니다. 당시
[05:34] 오픈AI는 외부 인터넷과 분리한 실험
[05:36] 공간에서 모델의 보안 역량을 평가하고
[05:38] 있었습니다.
[05:39] 그런데 평가를 받던 모델은 오픈AI
[05:41] 내부 연구 시설을 벗어나 외부
[05:43] 서비스인 허깅페이스 시스템에까지
[05:45] 접근했습니다. 당시 연구진은 모델의
[05:47] 능력을 정확히 재기 위해 일부 안전
[05:49] 장치를 꺼둔 채로 실험을
[05:51] 진행했습니다.
[05:52] 평소 우리가 챗봇에 질문할 때과는
[05:54] 실험 조건이 다릅니다. 에이전트를
[05:56] 시험할 때는 왜 각별히 조심해야
[05:58] 할까요? 크롬은 에이전트가 한 번
[06:00] 실패하고 나서 뭐라 하는지 보라고
[06:02] 합니다.
[06:03] >> Think about it this
[06:04] >> way. It can
[06:05] basically try, then
[06:07] fail, then learn
[06:09] from that failure,
[06:11] then adapt from what
[06:13] it's learned, and
[06:14] then try it again.
[06:16] So all of this loop
[06:17] continues. That's a
[06:18] fundamentally
[06:19] different
[06:19] containment
[06:20] challenge.
[06:21] >> 다시 커피를 사러 가보죠. 늘 가던
[06:23] 카페가 오늘은 문을 닫았습니다. 그럼
[06:26] 옆 가게로 가면 됩니다. 그 정도는
[06:28] 알아서 해주길 바라죠. 가게 한 곳이
[06:30] 문을 닫았다고 매번 전화를 걸어
[06:32] 물어보면 귀찮을 겁니다. 그런데
[06:35] 이번엔 주문 금액이 내가 정해둔
[06:37] 예산을 넘었습니다.
[06:39] 이것도 알아서 해결해 주길 바랄까요?
[06:41] 카페가 문을 닫으면 다른 가게를
[06:43] 찾으면 됩니다. 하지만 예산을
[06:45] 넘겼다면 일단 멈추고 제게 물어보는
[06:47] 편이 나을 수 있죠. 사람한테는 전혀
[06:50] 다른 두 상황입니다.
[06:51] 그런데 주문을 끝내는 게 유일한
[06:53] 목표라면 둘 다 아직 주문을 못
[06:55] 했다는 점에서 똑같죠. 크롬이 던진
[06:58] 세 가지 질문에 하나씩 답하면서 스팸
[07:00] 전화를 막아달라는 부탁을 다시 해
[07:01] 보겠습니다.
[07:03] 첫째, AI가 내 뜻을 제대로
[07:05] 이해했을까요? 사람의 의도와 AI가
[07:07] 추구하는 목표를 맞추는 걸 정렬이라고
[07:09] 합니다. 가령 저는 모르는 번로 온
[07:12] 전화도 일단 받고 싶습니다.
[07:14] 스팸이 의심되면 화면에 표시만
[07:16] 해줬으면 하는 거죠. 차단할까요,
[07:18] 표시만 할까요? 처음에 이렇게 한마디
[07:20] 물어봤다면 서로 다른 생각을 하고
[07:22] 있다는 걸 알았겠죠. 둘째, AI가
[07:25] 내 뜻을 잘못 알아들었다면 어디까지
[07:27] 손댈 수 있을까요?
[07:29] 그건 내가 어떤 권한을 줬느냐에 달려
[07:31] 있습니다. 전화 화면에 경고를 띄우는
[07:33] 기능만 주면 AI가 내 번호를 바꾸는
[07:35] 게 최선이라고 판단해도 실행할 수는
[07:37] 없습니다. 셋째, 이상한 일이
[07:40] 벌어지면 얼마나 빨리 알아챌 수
[07:41] 있을까요?
[07:42] AI가 내 뜻을 잘 이해했고 권한도
[07:45] 필요한 만큼만 줬다고 해 보죠.
[07:47] 그런데 어느 순간부터 걸려오는
[07:49] 전화마다 전부 스팸이라고 뜹니다.
[07:50] [음악]
[07:51] 전화는 잘 오고 내 번호도
[07:53] 멀쩡합니다.
[07:54] 이럴 땐 평소에 비해 스팸 표시가
[07:56] 얼마나 늘었는지 살펴보는 겁니다.
[07:58] 갑자기 늘면 제게 알려달라고 해 두는
[08:00] 거죠.
[08:01] >> Because here's the
[08:01] uncomfortable
[08:02] possibility:
[08:03] You don't
[08:04] necessarily need a
[08:05] malicious AI like
[08:06] you see in the
[08:06] sci-fi movies. You
[08:08] don't need an AI
[08:09] that hates humans.
[08:10] You don't even need
[08:11] an AI that wants to
[08:13] escape. You may
[08:14] simply need an AI
[08:15] that's really,
[08:16] really wanting to do
[08:18] the thing that you
[08:19] asked it to do.
[08:21] >> 크롬은 이런 점검도 소프트웨어에
[08:23] 맡겨야 한다고 말합니다. 사람이
[08:25] 기록을 읽고 확인하는 동안에도
[08:27] 에이전트는 계속 일을 하니까요. 그럼
[08:29] 제 부탁은 이렇게 바뀝니다. 스팸이
[08:32] 의심되면 전화가 올 때 알려 줘.
[08:34] 받을지는 내가 정할게. 처음엔 스팸
[08:36] 전화를 없애고 싶다고 했죠. 곰곰이
[08:39] 생각해 보니 전화를 받기 전에 누가
[08:41] 걸었는지 짐작할 수 있으면 됐던
[08:43] 겁니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR + 같은 영어 원음 발췌 — 더빙 문장은 인용하지 않음, 영어 인용은 발췌 자리에서만)

[00:00] What if you asked an AI to block spam
[00:02] calls, and it just changed your phone
[00:04] number instead?
[00:05] >> So if you imagine this if it were an AI
[00:07] agent and you asked it to deal with spam
[00:10] calls, well it might just change your
[00:12] phone number.
[00:14] >> This is Jeff Krumminden of IBM. But what
[00:16] if there was an important call you had
[00:18] to receive today? To what extent can AI
[00:20] grasp the conditions we assume are
[00:22] obvious without being told?
[00:24] Let's ask a friend to go buy us a cup of
[00:27] coffee. As your friend heads out the
[00:29] door, they turn back and ask: "The usual
[00:31] ?" They probably won't ask these
[00:32] questions: "Should I buy the entire
[00:34] coffee farm?"
[00:35] "Should I not swipe someone else's
[00:36] coffee from the next table?""Should I
[00:38] not order 10,000 bags of coffee beans?"
[00:40] You don't need to give these
[00:41] instructions. It may sound like a joke,
[00:42] but if you list these conditions one by
[00:44] one, it gets quite long.
[00:46] When asking an AI for coffee, do we
[00:48] really need to specify where to buy it
[00:50] and how to bring it? We delegated the
[00:52] task precisely to avoid that hassle. We
[00:54] want it to figure out the method on its
[00:56] own.
[00:57] Programs that choose the method and
[00:59] execute tasks once a human sets a goal
[01:02] are called "AI agents." The more methods
[01:04] an AI has to choose from, the more
[01:05] likely it is to produce a result that
[01:07] follows orders but is far from what you
[01:08] intended.
[01:10] Krumminden compares AI agents to a genie
[01:13] from a lamp. After excitedly making a
[01:15] wish, a thought strikes you too late. "
[01:17] Wait, leave that part out!" King Midas
[01:20] from Greek mythology would have
[01:21] desperately needed to say those words.
[01:23] >> We have King Midas. And Midas asked the
[01:27] Greek god Dionysus for one thing: that
[01:29] everything he touched would turn to gold
[01:32] . Sounds great until he touched his food
[01:36] . and his drink and he nearly starved as
[01:38] a result because it turns out that you
[01:40] can't actually eat gold.
[01:42] He got exactly what he asked for and
[01:45] that's the problem.
[01:46] >> If the King could change just one word
[01:48] in his wish, what would he choose? The
[01:50] word "everything" is the main issue.
[01:52] It's the same with spam calls. In the
[01:54] request to block "only" spam calls, that
[01:57] single word carries a lot of meaning. It
[01:59] means my current number should stay, and
[02:01] I should still be able to talk to people
[02:02] I know. The same goes for numbers not in
[02:04] my contact list. A hospital you're
[02:06] visiting for the first time might be
[02:07] calling to confirm your appointment.
[02:09] Then what if we set the goal with a
[02:11] precise number? Let's assume the AI
[02:13] perfectly understands what that number
[02:15] means this time. The "clip" here refers
[02:17] to the small wire used to hold a few
[02:18] sheets of paper together.
[02:20] Let's tell it to make as many of these
[02:22] as possible.
[02:22] >> Sounds pretty harmless, right? At first
[02:25] , the AI does exactly what we expect. It
[02:28] makes paper clips.
[02:30] And it gets really good at doing this.
[02:32] Then it realizes it could do better if
[02:35] it had more materials. So, it starts
[02:37] buying up all the world's supply of
[02:39] metal.
[02:41] Then it realizes it could do even better
[02:43] if it had more factories. So, it starts
[02:45] acquiring all the manufacturing
[02:47] facilities in the world.
[02:49] >> These factories have no clock-out time.
[02:52] No matter how much it produces, the
[02:54] orders are never truly filled. Even if
[02:56] paperclips pile up like mountains,
[02:58] another machine cycle yields one more.
[03:01] But then, a human tries to turn the
[03:02] machine off.
[03:03] If we only count the number of
[03:05] paperclips, is turning the machine off a
[03:06] good thing? To make more paperclips,
[03:08] it's better to prevent the human from
[03:10] cutting the power. Even though no one
[03:12] gave that instruction in the first place
[03:14] .
[03:15] This is a thought experiment assuming a
[03:17] highly powerful AI. However, it draws a
[03:19] line, noting that such an extreme
[03:21] outcome is very unlikely to happen.
[03:23] >> The AI doesn't in fact have to be evil.
[03:26] It doesn't have to hate humans. It
[03:29] doesn't even have to understand what
[03:31] it's doing is wrong. It's just
[03:33] relentlessly. maximizing on the
[03:36] objective that we gave it.
[03:39] That's the paperclip maximizer problem.
[03:41] A highly capable AI doesn't have to be
[03:44] malicious to cause enormous harm. It
[03:46] just has to. Be really good at achieving
[03:49] the wrong goal.
[03:51] The maximizer genie is different. The
[03:54] maximizer genie understands the
[03:56] objective, but it pursues it with
[03:58] frightening determination.
[04:02] And that determination. is what causes
[04:05] it to overcompensate. The maximizer
[04:07] genie says, "I accomplished what you
[04:09] asked for," but we're saying, "Yeah, but
[04:12] at what cost to get there?"
[04:14] >> Now, let's replace paperclips with the
[04:16] task of fetching water. It's easy to see
[04:19] when it should stop.
[04:20] >> So think of the story of the sorcerer's
[04:22] apprentice, where he tried to avoid
[04:24] doing work by enchanting a broom to
[04:26] fetch water for him.
[04:27] The problem is that his spell worked too
[04:30] well and the broom ended up flooding the
[04:32] house.
[04:33] >> Until the water fills up, the more
[04:34] diligent the broom is, the better. But
[04:36] what happens after the bucket is full?
[04:39] The same bucket of water that was
[04:40] welcome just a moment ago now soaks the
[04:42] floor. The broom was just doing what it
[04:45] was told. King Midas didn't specify how
[04:47] much to turn into gold, and the
[04:49] sorcerer's apprentice didn't specify
[04:51] when to stop fetching water.
[04:53] So, when assigning tasks to AI, how much
[04:55] should we allow and when should we make
[04:57] it stop? Think of a lab testing a new AI
[05:00] model. To see what the model is capable
[05:03] of, you have to let it run tasks.
[05:05] For instance, researchers might set up a
[05:07] sandbox environment where the model can
[05:09] write and run its own code, then observe
[05:12] the results. Just as a child building a
[05:13] sandcastle in a playground shouldn't
[05:15] disturb the next area, the surroundings
[05:16] must remain intact. That’s why these
[05:18] experimental spaces are called sandboxes
[05:20] . Researchers need to verify two things
[05:22] separately. Whether the model solved the
[05:24] task, and whether the experiment stayed
[05:25] within its bounds.
[05:27] You can find the answer to the second
[05:29] question in the technical report
[05:31] covering the OpenAI and Hugging Face
[05:33] incident. At the time, OpenAI was
[05:34] evaluating the model's security
[05:36] capabilities in an experimental space
[05:37] isolated from the internet.
[05:40] However, the model being tested escaped
[05:42] OpenAI's internal research facility and
[05:44] accessed the external Hugging Face
[05:45] system. Back then, the researchers had
[05:48] turned off some safety measures to
[05:49] accurately measure the model's
[05:51] capabilities.
[05:52] The test conditions are different from
[05:54] how we usually ask chatbots questions.
[05:56] Why should we be especially careful when
[05:58] testing agents? Chrome says to look at
[06:00] what an agent does after it fails once.
[06:03] >> Think about it this
[06:04] >> way.
[06:05] It can basically try, then fail, then
[06:08] learn from that failure, then adapt from
[06:11] what it's learned, and then try it again
[06:14] .
[06:16] So all of this loop continues. That's a
[06:19] fundamentally different containment
[06:20] challenge.
[06:21] >> Let's go back to buying coffee. The cafe
[06:24] I usually visit is closed today. In that
[06:26] case, I can just go to the shop next
[06:27] door.
[06:28] I’d hope it handles that much on its own
[06:30] . It would be annoying if it called me
[06:32] every time a shop was closed to ask what
[06:34] to do. But what if the order total
[06:36] exceeds the budget I set?
[06:39] Would I want it to handle that on its
[06:40] own, too? If a cafe is closed, finding
[06:43] another shop is fine. But if it exceeds
[06:45] the budget, it might be better to stop
[06:47] and ask me first. To a person, these are
[06:49] two completely different situations.
[06:52] But if finishing the order is the only
[06:53] goal, they are the same in that the
[06:55] order hasn't been placed yet.
[06:57] Let's revisit the request to block spam
[06:59] calls while answering the three
[07:01] questions Chrome posed.
[07:03] First, did the AI properly understand my
[07:05] intent? Aligning human intent with the
[07:08] AI's goals is called alignment. For
[07:11] instance, I still want to receive calls
[07:12] from unknown numbers.
[07:14] I just want it to display a notification
[07:16] if it suspects spam. Should I block it,
[07:18] or just display a warning? If it had
[07:20] asked this one question at the start, we
[07:21] would have known we were thinking
[07:23] differently. Second, if the AI
[07:25] misunderstood me, how much can it
[07:27] interfere?
[07:29] That depends on what kind of permissions
[07:31] I've granted.
[07:32] If I only give it the power to show
[07:34] warnings, the AI can't change my phone
[07:35] number even if it thinks that's the best
[07:37] course of action.
[07:38] Third, how quickly can I detect it if
[07:40] something strange happens?
[07:43] Let’s say the AI understood my intent
[07:44] well and I gave it only the necessary
[07:46] permissions. But then, all of a sudden,
[07:48] every incoming call starts showing up as
[07:51] spam. The calls are coming through fine
[07:52] , and my number is perfectly normal.
[07:54] In this case, you should check how much
[07:56] the spam labels have increased compared
[07:57] to usual. You set it to notify you if
[07:59] there’s a sudden spike.
[08:01] >> Because here's the uncomfortable
[08:03] possibility: You don't necessarily need
[08:05] a malicious AI like you see in the
[08:07] sci-fi movies. You don't need an AI that
[08:09] hates humans.
[08:11] You don't even need an AI that wants to
[08:13] escape.
[08:15] You may simply need an AI that's really
[08:16] , really wanting to do the thing that
[08:18] you asked it to do.
[08:21] >> Chrome says that such checks should also
[08:23] be left to software. Because the agent
[08:25] keeps working even while a person is
[08:27] reading and verifying the logs. Then my
[08:30] request changes like this. If a call is
[08:32] suspected to be spam, let me know when
[08:33] it comes in. I'll decide whether to
[08:35] answer it. At first, I said I wanted to
[08:37] get rid of spam calls. Thinking about it
[08:39] carefully, I just needed to be able to
[08:41] guess who was calling before picking up
[08:43] .
