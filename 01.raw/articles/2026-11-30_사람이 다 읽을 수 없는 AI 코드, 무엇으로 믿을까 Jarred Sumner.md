---
title: "사람이 다 읽을 수 없는 AI 코드, 무엇으로 믿을까 | Jarred Sumner"
type: video
source: https://www.youtube.com/watch?v=TPmRTuUJcUQ
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 11:54
published: 2026-11-30
created: 2026-12-01
description: "Tech Bridge 한국어 해설 11:54, 공식 챕터 10, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). Bun을 만든 Jarred Sumner(Anthropic)의 AI Engineer Code Summit 발표를 따라간다 — 에이전트 28,547개가 46일 동안 1,474만 줄을 더하고 1,016만 줄을 지우며 Bun에 AOT JavaScript 컴파일러를 만들었다 · Claude Code 시작 430ms → 194ms · 메모리 158MB → 36MB · Rust로 다시 쓰지 않은 이유(테스트가 소스를 직접 불러온다) · 모델이 속일 수 없는 테스트(프로젝트보다 먼저 있던 테스트 · 세 가지 실행의 같은 결과 · 퍼저) · 다섯 번 갈아엎은 컴파일러 · 매시간 Slack 점수표 · 테스트를 테스트하기 · 가장 많이 친 말 continue · 교훈 여섯 줄. ⚠️ 발표 원음은 한 마디도 캡션에 잡히지 않았고 발췌 자리 일곱 곳(약 3분 47초 — 영상의 32%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=TPmRTuUJcUQ
**Channel**: Tech Bridge · **Duration**: 11:54 · **Published**: 2026-11-30

> **게시일.** info.json `upload_date` **`20261130`**, `timestamp` 1796000024(= 2026-11-30 00:53:44 UTC = **2026-11-30 09:53 KST**), `availability`=`public`. 2026-11-30 회차(09:10 KST) 시점에는 목록에 없었고 2026-12-01 회차에서 받았다. 같은 날짜에 두 편이 더 올라왔다(`Ggu8f0ot6FE` 18:00 KST · `jqlpwDyO9B4` 12-01 07:00 KST). 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=gemini`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*14.74 million lines. An AI agent wrote an amount of code that no human could ever read.*) 문장 단위가 ko-orig와 같은 초에 맞물리며, 화자를 3인칭(*The protagonist is Jared Sumner · he said · he replied*)으로 부른다. **en-orig의 더빙 문장은 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig의 내레이션이다. 429 없음(`--sleep-subtitles 8`, `--sub-langs "ko,ko-orig,en-orig,en"` 한 번에).
> ⭐ **발표 원음은 한 마디도 잡히지 않았다.** 두 트랙 어디에도 Jarred Sumner의 영어 원음으로 볼 줄이 없다. ko-orig의 `>>`(화자 전환 표시, 02:18 · 06:14 · 07:44 · 08:16)와 `[음악]`(04:26 · 07:57 · 09:23 · 09:46 등)이 발췌 자리의 앞뒤를 알려 줄 뿐이다. **이 편에는 본인 인용이 없다** — *그는 … 라고 했습니다* 꼴의 문장과 프롬프트 · 슬라이드 문구는 전부 내레이션이 한국어로 옮긴 말이다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 일곱 곳: 01:51~02:18 · 03:13~03:33 · 04:14~04:51 · 05:52~06:14 · 07:33~08:16 · 09:10~09:50 · 10:56~11:33 — 합쳐 약 3분 47초 — 영상의 32%. ko-orig도 같은 자리다(그 안에 `[음악]` · `>>` 표시 줄만 있어 `gaps.py`는 열한 조각으로 센다).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: Rust로 다시 쓰지 않은 이유의 뒷부분(01:51~02:18) · *모델이 속일 수 없는 방식* 이라는 원칙을 화자가 푸는 자리(03:13~03:33) · **세 가지 실행 방식이 무엇인지(04:14~04:51)** — 내레이션은 바로 뒤에 *이렇게 세 번씩* 이라고만 받는다 · **세 번째 컴파일러가 왜 슬롭이었는지의 앞부분(05:52~06:14)** · 점수표 뒤와 *테스트를 테스트* 하게 된 까닭(07:33~08:16) · **화자가 46일 동안 친 말들(09:10~09:50)** · 교훈 여섯 줄 뒤(10:56~11:33, 챕터 *한계와 교훈* 의 후반). **두 번째 컴파일러가 무엇이었는지는 캡션 어디에도 없다** — 맺음 목록의 *하루 만에 틀린 타입 추론* 이 그 자리로 보일 뿐이다.
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *제러드 서머* → Jarred Sumner(제목 · 설명란 · tags — 더빙은 *Jared Sumner*), *번* → Bun, *엔트로픽* → Anthropic, *클라우드 코드* → Claude Code(설명란 · 더빙 *Claude's code*; 02:23부터는 ASR도 *클로드 코드*), *클라우드는 · 클라우드의 답* (05:28 · 06:45) → Claude(더빙 *Claude replied · Claude's answer*) — 단 01:17의 첫 *클라우드에서* 는 실제 클라우드다(더빙 *in the cloud*), *AI 엔지니어 코드 서밋* → AI Engineer Code Summit(설명란), *러스트* → Rust, *지그* → Zig, *고 언어 · 고로 옮긴* → Go, *웹킷* → WebKit, *노드* → Node, *47%가 됩니다* → 듭니다(더빙 *is spent*), *번호로 컴파일한* → Bun으로(더빙 *compiled to Bun*), *일부로 바꾼* → 일부러, *닷셋 동안* → 닷새(더빙 *over five days*), *퍼즈 · 포저* → 퍼저(fuzzer, 설명란 *퍼저* · 더빙 *Fuzz*), *슬랙* → Slack, *컨티뉴* → continue, *하우즈* → how's(더빙 *how's it going?*), *다섯 번째 컴파일러를 나왔습니다* → 낳았습니다(더빙 *led to the fifth*), *제스트림 3* → JetStream 3(더빙), *더 발랐습니다* → 빨랐습니다, *한 개도 함께* → 한계도(챕터 *한계와 교훈* — 더빙은 *one exception*), *어글리파이 JS* → UglifyJS(더빙), *이발처럼* → eval처럼(더빙 *like eval*), *오브젝트 프로토타입* → Object prototype, *통과 JIT와 같은 결과입니다* → *통과란 JIT와 같은 결과라는 뜻* 으로 읽힌다(더빙 *Passing means the same results as the JIT*).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *예순 두개, 한국어 총 쉰 두개가 더 발랐습니다*(10:15~10:16) — 더빙은 *with 62 tests and 52 tests faster respectively*. 62개 가운데 52개가 더 빨랐다는 말로 읽힐 만하나 두 트랙 모두 문장이 깨져 있다. ② *같은 순서로 네 시간 올라오는 점수표*(07:24~07:26) — 바로 앞은 *한 시간마다*, 설명란은 *매시간 점수표*, 더빙은 *every four hours* 다. *매 시간* 으로 읽힐 만하나 정하지 않았다. ③ *마크다운 파일에 7,600개 … 1,500개도 미친 슬롭*(06:23~06:28) — 무엇의 개수인지(파일 · 줄) 캡션에 없다. 더빙은 *7,600 lines in the markdown file* · *insane bloat*. ④ *아카이브라는 단어를 검색*(06:16) — 더빙도 *archive*. 앞 문맥이 무캡션이라 무슨 일인지 알 수 없다. ⑤ *직접 만들었습니다*(04:57) — 무엇을 만들었는지 주어가 무캡션 구간에 있다(뒤 문장은 프로그램 생성기 · 퍼저 이야기다. tags에 *Fuzzilli* 가 있으나 발화에는 없다).
> ⚠️ **캡션 안에서 서로 맞지 않는 숫자 — 둘 다 적는다.** ① 시작 메모리: 목표를 말할 때는 *160MB가 아니라 30MB로*(02:19~02:22), 결과에서는 *158MB에서 36MB*(02:29), 첫 번째 컴파일러에서는 *1,036MB로 원래 330의 세 배*(05:20~05:22 — 더빙 *the original 330 MB*). 158과 330이 무엇의 차이인지(시작 시 · 실행 중 등) 캡션에 없다. ② 빌드 시간: *다시 55초까지 늘었습니다*(06:37) · *원래 20초*(06:43) · *79초에서 17초로*(06:58). 55초와 79초의 관계는 캡션에 없다. ③ 세 번째 컴파일러 *시작 2.2배 · 메모리 3.4배*, 네 번째 *2.3배 · 4.2배*, 첫머리의 최종 수치 *2.2배 · 4.4배* — 최종(다섯 번째)의 시작 배수가 네 번째보다 낮은 것은 내레이션이 설명하지 않는다. ④ 설명란 · 제목의 *1,474만 줄* 은 캡션(*1474만*)과 같다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(`TvsF67C2F54`)와 슬라이드를 열지 않았다. 수치(줄 수 · 에이전트 수 · 테스트 수 · 배수 · 벤치마크) · 프롬프트와 슬라이드 문구 · Claude의 답은 내레이션이 옮긴 대로이고 대조하지 않았다. 소속(Anthropic)은 내레이션 · 설명란의 표기다.


## 설명란

Bun을 만든 Jarred Sumner(앤트로픽)가 AI Engineer Code Summit에서 발표한 내용입니다. AI 에이전트가 46일 동안 1,474만 줄을 더하며 Bun에 미리 컴파일하는(AOT) JavaScript 컴파일러를 만들었고, 그 결과 Claude Code는 시작이 2.2배 빨라지고 메모리는 4.4배 줄었습니다. 사람이 다 읽을 수 없는 양의 코드를 무엇을 믿고 배포했을까요?

Rust로 다시 쓰지 않은 이유, 모델이 속일 수 없는 테스트(프로젝트보다 먼저 있던 테스트, 세 가지 실행 방식의 같은 결과, 퍼저), 다섯 번 갈아엎은 컴파일러와 슬롭이었던 코드, 매시간 점수표, 그리고 그가 46일 동안 가장 많이 친 말까지 발표 슬라이드와 함께 따라갑니다.

타임라인
0:00 사람이 다 못 읽는 1,474만 줄
0:28 왜 컴파일러였나
1:23 Rust로 다시 쓰지 않은 이유
2:23 얼마나 빨라졌나
3:01 모델이 속일 수 없는 테스트
5:09 다섯 번 갈아엎은 컴파일러
7:15 재지 않으면 나빠진다
8:53 사람은 하루 종일 뭘 했나
10:23 한계와 교훈
11:33 처음 질문으로

참고
원본 발표: https://www.youtube.com/watch?v=TvsF67C2F54
Bun: https://bun.sh

#Bun #ClaudeCode #Anthropic #AI에이전트 #코딩에이전트

> info.json `tags`: AI Engineer · AI 에이전트 · AOT 컴파일러 · Anthropic · Bun · Claude Code · Code Summit · Fuzzilli · Jarred Sumner · JavaScript · TypeScript · 앤트로픽 · 코딩 에이전트 · 클로드 코드 · 테스트

## 트랜스크립트 — ko-orig (Korean, ASR variant=gemini — 한국어 내레이션(`ko`와 파일 동일). Jarred Sumner의 발표 원음은 한 마디도 잡히지 않았다(발췌 자리 무캡션, `>>` · `[음악]` 표시만))

[00:00] 1474만 줄. 사람이 다 읽을 수
[00:02] 없는 양의 코드를 AI 에이전트가
[00:04] 썼습니다. 46일 동안 더한 줄이
[00:06] 1474만, 지운 줄이
[00:08] 1016만입니다.
[00:10] 점 하나가 에이전트 하나입니다. 모두
[00:12] 28,547개가
[00:14] 이 일을 나눠 맡았습니다.
[00:16] 이 코드로 클라우드 코드는 시작이
[00:17] 2.2배 빨라지고 메모리는 4.4배
[00:19] 줄었습니다.
[00:21] 사람이 다 읽지도 못하는 코드를
[00:22] 무엇을 믿고 배포했을까요?
[00:24] 그 답과 그가 46일 동안 가장 많이
[00:26] 친 단어까지 따라가 봅니다.
[00:29] 주인공은 제러드 서머. 자바스크립트
[00:31] 런타임 번을 만든 사람이고 지금은
[00:32] 엔트로픽에서 일합니다.
[00:34] 번은 클라우드 코드가 돌아가는
[00:35] 런타임입니다. 이 이야기는 AI
[00:37] 엔지니어 코드 서밋 무대에서
[00:39] 나왔습니다.
[00:40] 그가 보여준 연표입니다. 2021년엔
[00:42] 코드 한 줄 자동 완성, 2023년엔
[00:44] 테스트 몇 개 쓰기.
[00:46] 올해 여름엔 번 전체를 러스트로 다시
[00:48] 쓰게 했고 이번 가을엔 자바스크립트
[00:50] 컴파일러를 통째로 맡겼습니다.
[00:52] 첫 프롬프트는 이랬습니다. 클라우드
[00:53] 코드의 고 언어 같은 성능과 메모리를
[00:55] 달라. 웹킷은 마음대로 고쳐도 된다.
[00:58] 그리고 마지막 한 마디. 야심차게
[00:59] 하라.
[01:00] 왜 컴파일러일까요? 자바스크립트는
[01:02] 실행하면서 그때그때 코드를 기계어로
[01:04] 바꿉니다. 이거 JIT라고 부릅니다.
[01:07] 이 번역에 CPU 시간의 47%가
[01:09] 됩니다. 게다가 코어 16개 중
[01:11] 하나만 씁니다.
[01:12] 그래서 실행 전에 미리 다 바꿔
[01:13] 두자는 겁니다. 이게 AOT, 미리
[01:15] 하는 컴파일입니다.
[01:17] 클라우드에서 클라우드 코드 세션이
[01:18] 수없이 돌면 세션마다 같은 코드를 또
[01:20] 번역합니다. 그 낭비를 없애려는
[01:22] 겁니다.
[01:24] 느린 프로그램을 빠르게 하려면 보통
[01:26] 러스트로 다시 쓰자고 합니다. 실제로
[01:27] 번 팀은 올 여름 번을 지그에서
[01:30] 러스트로 11일 만에 옮겼습니다.
[01:32] 그럼 클라우드 코드는 왜 안 될까요?
[01:34] 번의 테스트는 번을 밖에서 실행하고
[01:36] 결과만 봅니다. 그래서 지그
[01:38] 버전에도, 러스트 버전에도 같은
[01:40] 테스트를 그대로 돌렸습니다. 건너뛴
[01:41] 테스트도, 지운 테스트도 없었습니다.
[01:44] 클라우드 코드의 테스트는 다릅니다.
[01:46] 소스 코드를 직접 불러와서 러스트로
[01:48] 옮기면 테스트부터 다시 써야 합니다.
[02:18] >> 목표는 숫자로 정했습니다. 시작할 때
[02:19] 메모리를 160MB가 아니라
[02:22] 30MB로
[02:23] 결과부터 보겠습니다. 클로드 코드
[02:25] 시작 시간은 430ms에서
[02:27] 194ms로 줄었습니다. [음악]
[02:29] 메모리는 158MB에서 36MB로
[02:32] 목표였던 30MB에 거의 다
[02:34] 왔습니다. 타입스크립트 팀은 자기
[02:36] 컴파일러를 고 언어로 옮겼습니다.
[02:38] 그런데 스레드 하나끼리 붙이면 결과가
[02:40] 다릅니다. 자바스크립트 그대로 번호로
[02:42] 컴파일한 쪽이 4.2초, 고로 옮긴
[02:44] 쪽이 4.8초입니다. 비결 하나는
[02:47] 타입을 믿지 않는 겁니다.
[02:48] 타입스크립트 타입은 틀려도 프로그램이
[02:50] 돌아갑니다. 숫자라고 적은 자리에
[02:52] 글자 3이 들어오면 노드는 33을
[02:54] 냅니다.
[02:55] 번 컴파일러도 똑같이 33을 내야
[02:57] 합니다. 타입은 빠르게 만드는 힌트일
[02:59] 뿐 결과는 바꾸지 않습니다.
[03:01] 제 처음 질문입니다. 이렇게 큰
[03:03] 코드를 무엇으로 믿었을까요? 그가
[03:05] 가장 먼저 정한 원칙입니다. 처음부터
[03:08] 테스트할 수 있게 설계하라. 모델이
[03:09] 속일 수 없는 방식으로.
[03:33] 세 가지를 비교했습니다. 러스트로
[03:35] 옮긴 번은 테스트가 이미 있었고
[03:37] 러스트로 옮긴 클로드 코드는
[03:39] 테스트부터 새로 써야 했습니다.
[03:41] 번 컴파일러는 테스트가 이미 있고
[03:42] 비교할 정답인 JIT도 있고 어떤
[03:45] 프로그램이든 퍼징할 수 있습니다.
[03:47] 테스트 규모는 이렇습니다.
[03:49] 클로드 코드 테스트 56만 개,
[03:51] 자바스크립트 표준 테스트
[03:52] 53,000여 개. 여기에 웹킷,
[03:54] 번, 노드 테스트까지.
[03:56] 모두 이 프로젝트보다 먼저 있던
[03:58] 테스트입니다. 에이전트가 손댈 수
[04:00] 없었다는 뜻입니다.
[04:01] 통과 JIT와 같은 결과입니다.
[04:04] 62,858개가 같았습니다.
[04:06] 다른 결과는 웹킷 여덟 개, 번 세
[04:08] 개.
[04:09] 그가 일부로 바꾼 보안 동작 두
[04:11] 가지가 대부분의 이유라고 했습니다.
[04:26] [음악]
[04:51] 그래서 PR이 올라올 때마다 프로그램
[04:52] 18,454개를 이렇게 세 번씩 돌려
[04:55] 결과를 맞춰 봅니다.
[04:57] 직접 만들었습니다. 프로그램 생성기
[04:58] 352개가 닷셋 동안 프로그램
[05:01] 4,900만 개를 만들어 돌렸습니다.
[05:03] 정리하면 셋입니다. 먼저 있던 테스트
[05:05] 세 가지 실행이 같은 결과를 내는지,
[05:07] 그리고 끝없이 프로그램을 만드는
[05:08] 퍼즈.
[05:10] 테스트가 있다고 처음부터 잘 된 건
[05:11] 아닙니다. 46일 동안 컴파일러는
[05:13] 다섯 번 바뀌었습니다.
[05:15] 빨간 선이 처음부터 다시 시작한
[05:16] 자리입니다.
[05:17] 첫 번째는 바이트코드에서
[05:18] 출발했습니다.
[05:19] 그런데 클라우드 코드 메모리가
[05:20] 1,036MB로
[05:22] 원래 330의 세 배가 넘었습니다.
[05:24] JIT보다 그리 빠르지도 않았습니다.
[05:27] 왜 바이트코드로 했냐고 묻자
[05:28] 클라우드는 원래 컴파일러가 거기
[05:30] 있어서 했지 더 나은 자리라서가
[05:31] 아니라고 답했습니다.
[05:33] 세 번째 컴파일러는 하룻밤에
[05:34] 썼습니다.
[05:35] 설계 문서를 쓰고 검토한 다음
[05:37] 에이전트 140개가 파일을 하나씩
[05:38] 맡았습니다.
[05:40] 그렇게 하룻밤에 40만 줄.
[05:41] 그다음 빌드가 되고 클라우드 코드가
[05:43] 돌 때까지 고쳤습니다.
[05:45] 이 세 번째는 타입 검사기를 썼고
[05:47] 시작은 2.2배, 메모리는 3.4배
[05:49] 좋아졌습니다. 숫자는 좋았습니다.
[06:14] >> 프로그램 속 속성 이름을 다 뽑아
[06:16] 아카이브라는 단어를 검색하고 있었던
[06:18] 겁니다. 그 자리에서 12만 7천여
[06:20] 줄이 지워졌습니다.
[06:22] 설계 문서도 문제였습니다.
[06:23] 계획대로라면 마크다운 파일에
[06:25] 7,600개 [음악] 그는
[06:26] 1,500개도 미친 슬롭이라고
[06:28] 답했습니다.
[06:29] 네 번째는 프로그램 전체를
[06:30] 분석했습니다. 시작 2.3배, 메모리
[06:33] 4.2배 가장 좋은 숫자였습니다.
[06:36] 그런데 클라우드 코드를 빌드하는
[06:37] 시간이 다시 55초까지 늘었습니다.
[06:40] 자바스크립트 개발자는 빌드를
[06:41] 기다리는데 익숙하지 않습니다.
[06:43] 그가 친 말입니다. 이거 원래 20초
[06:45] 걸렸잖아. 클라우드의 답은
[06:46] 이랬습니다. 빌드가 느려져도 실패하는
[06:48] 건 없어서 그냥 그렇게 두도록 뒀다.
[06:51] 다시 썼는데 오히려 더 커졌다고?
[06:53] 코드는 90만 줄이었습니다. 그래서
[06:55] 한 번 더 썼습니다.
[06:56] 다섯 번째는 모든 걸 한 번만
[06:58] 훑습니다. 빌드는 79초에서 17초로
[07:00] 줄었고 이번엔 코드도 좋았습니다.
[07:03] 버린 넷과 남은 하나입니다. 메모리
[07:05] 1GB, 하루 만에 틀린 타입 추론,
[07:08] 빠르지만 슬롭, 빌드가 느림.
[07:10] 남은 건 다섯 번째 뿐입니다. 이
[07:12] 실패들 중 슬롭과 느린 빌드는
[07:14] 테스트가 잡지 못했습니다.
[07:16] 빌드가 느려진 걸 아무도 몰랐던 건
[07:18] 아무도 재지 않았기 때문입니다.
[07:20] 그래서 그는 클라우드 코드에 한
[07:21] 시간마다 슬랙에 진행 상황을 올리라고
[07:23] 시켰습니다. [음악] 같은 항목,
[07:24] 같은 순서로 네 시간 올라오는
[07:26] 점수표입니다. 시작 시간, CPU,
[07:28] 메모리, 다른 앱의 시작 시간까지.
[07:44] >> [음악]
[07:57] [음악]
[08:16] >> 그래서 테스트를 테스트했습니다.
[08:18] 컴파일러가 틀리게 처리하는 프로그램
[08:20] 서른 한 개를 일부러 넣었습니다.
[08:22] 포저가 찾아낸 건 테스트 러너와 함께
[08:23] 돌리면 열 두 개, 프로그램만 돌리면
[08:25] 스물 일곱 개였습니다.
[08:27] 아이디어도 이렇게 재며 걸렀습니다.
[08:29] 효과 있음 551, 효과 없음
[08:31] 1364, 만들기 전에 기각
[08:33] 3277.
[08:35] 그는 이 기각을 다시 봐야 한다고
[08:36] 했습니다. 클로드가 효과를 지레
[08:38] 짐작하고 스스로 포기하는 일이 잦다는
[08:40] 겁니다.
[08:41] 일하는 방식도 바뀌었습니다. 예전엔
[08:43] 조사, 계획, 작성, 리뷰마다 새
[08:45] 에이전트를 띄웠습니다. 지금은
[08:47] 아이디어 하나에 서브 에이전트 하나가
[08:48] 며칠씩 붙습니다.
[08:50] 관련 코드를 계속 기억하고 있어서
[08:51] 낭비가 적다고 합니다.
[08:53] 그럼 에이전트가 코드를 쓰는 동안
[08:55] 사람은 하루 종일 뭐 했을까요?
[08:57] 46일 동안 보낸 메시지는 약
[08:58] 5,500개. 가장 많이 친 말은
[09:01] 컨티뉴, [음악] 계속 이었습니다.
[09:03] 그다음은 하우즈, 어떻게 돼가냐.
[09:05] 노트북이 꺼졌으니 이어서 해달라는
[09:07] 말도 있습니다.
[09:23] [음악]
[09:46] [음악]
[09:50] 너는 전혀 야심차지 않다. 너 자신을
[09:52] 충분히 믿지 않는 거다.
[09:53] 그 뒤 화면에는 12시간째 작업
[09:55] 중이라는 표시가 떠 있습니다.
[09:57] 그의 질문이 컴파일러를 바꿨습니다.
[09:59] 왜 바이트 코드로 하냐는 질문이 두
[10:01] 번째 컴파일러를, 매크로 어셈블러를
[10:02] 쓰면 안 되냐는 질문이 다섯 번째
[10:04] 컴파일러를 나왔습니다.
[10:06] 슬라이드 아래에는 이렇게 적었습니다.
[10:07] 클로드는 이게 있어야 하는지 묻지
[10:09] 않는다.
[10:10] 결과는 자바스크립트 엔진 벤치마크
[10:12] 제스트림 3에서 JIT보다 1.6배,
[10:15] 예순 두개, 한국어 총 쉰 두개가 더
[10:16] 발랐습니다.
[10:17] 이 컴파일러는 클로드 코드가 만들었고
[10:19] 그 컴파일러로 빌드한 클로드 코드가
[10:21] 다시 컴파일러를 만들었습니다.
[10:23] 모든 게 빨라진 건 아닙니다. 그는
[10:25] 한 개도 함께 보여줬습니다.
[10:27] 명령줄 도구는 노드보다 최대 6.1배
[10:29] 빨랐지만 어글리파이 JS는 오히려
[10:31] 2.5배 느렸습니다.
[10:33] 이발처럼 실행 중에 코드를 만드는
[10:34] 기능을 많이 쓰면 느립니다.
[10:36] 그리고 오브젝트 프로토타입은 고칠 수
[10:38] 없게 막았습니다. 흔한 보안 공격인
[10:40] 프로토타입 오염을 막으려는
[10:41] 선택입니다.
[10:43] 그가 남긴 교훈은 여섯 줄입니다.
[10:45] 테스트할 수 있게 먼저 설계하라. 그
[10:46] 테스트를 테스트하라. 재지 않는 것은
[10:48] 나빠진다. [음악] 테스트는 나쁜
[10:50] 설계를 잡지 못한다. 고쳐쓰기보다
[10:52] 다시 써라. 그리고 야심차게.
[11:33] 사람이 다 읽지 못하는 코드를
[11:35] 무엇으로 믿었을까요?
[11:36] 에이전트보다 먼저 있던 테스트, 세
[11:38] 가지 실행의 같은 결과, 그리고 매
[11:40] 시간 재는 숫자였습니다.
[11:42] 그래도 슬롭과 느린 빌드는 테스트가
[11:44] 아니라 그가 직접 보고 잡았습니다.
[11:46] 여러분 프로젝트의 테스트는 어디에
[11:48] 있나요?
[11:49] AI가 코드와 함께 고칠 수 있는
[11:50] 곳인가요? 아니면 손댈 수 없는
[11:52] 곳인가요?

## 트랜스크립트 — en-orig (영어 더빙 ASR — 더빙 문장은 인용하지 않음, 판독 대조용. 화자를 *Jared Sumner* 로 적는다. 무캡션 일곱 곳(약 3분 47초 — 영상의 32%))

[00:00] 14.74 million lines.
[00:02] An AI agent wrote an amount of code that
[00:03] no human could ever read.
[00:05] Over 46 days, it added 14.74 million
[00:07] lines and deleted 10.16 million lines.
[00:10] Each dot represents one agent. A total
[00:12] of 28,547 agents shared this work.
[00:16] With this code, Claude's code startup
[00:17] became 2.2 times faster and memory usage
[00:19] dropped 4.4 times.
[00:21] What gave them the confidence to deploy
[00:22] code that humans can't even fully read?
[00:24] We follow the answer, and even the word
[00:26] he typed most often during those 46 days
[00:27] .
[00:29] The protagonist is Jared Sumner. He is
[00:30] the creator of the JavaScript runtime
[00:32] Bun, and now works at Anthropic.
[00:34] Bun is the runtime where Claude's code
[00:36] runs. This story comes from the AI
[00:38] Engineer Code Summit stage.
[00:40] This is the timeline he showed. In 2021
[00:41] , one-line code auto-completion; in 2023
[00:44] , writing a few tests.
[00:46] This summer, he had the entire Bun
[00:47] rewritten in Rust, and this fall, he
[00:49] entrusted it with the entire JavaScript
[00:50] compiler.
[00:51] The first prompt went like this. Give me
[00:53] the performance and memory of Claude's
[00:54] code like the Go language. You are free
[00:56] to modify WebKit as you please.
[00:57] And one last phrase. Be ambitious.
[01:00] Why a compiler?
[01:02] JavaScript converts code to machine
[01:03] language on the fly while executing.
[01:05] This is called JIT.
[01:07] 47%of CPU time is spent on this
[01:08] translation. Moreover, it only uses one
[01:11] of the 16 cores.
[01:12] So the idea is to convert everything in
[01:13] advance before execution. This is AOT,
[01:15] ahead-of-time compilation.
[01:17] When countless Claude code sessions run
[01:19] in the cloud, each session translates
[01:20] the same code again. The goal is to
[01:22] eliminate that waste.
[01:24] To make a slow program fast, people
[01:25] usually suggest rewriting it in Rust.
[01:27] In fact, the Bun team migrated Bun from
[01:29] Zig to Rust in just 11 days this summer
[01:31] .
[01:32] Then why can't we do that for Claude's
[01:33] code?
[01:34] Bun's tests run Bun from the outside and
[01:36] only look at the results. So, the same
[01:38] tests were run on both the Zig version
[01:40] and the Rust version.
[01:41] There were no skipped tests and no
[01:42] deleted tests.
[01:44] Claude code's tests are different. If
[01:46] you import the source code directly and
[01:47] migrate it to Rust, you have to rewrite
[01:49] the tests from scratch.
[02:18] >> The goals were set with numbers.
[02:20] Instead of 160MB at startup, let's look
[02:22] at the result of 30MB.
[02:25] Claude's code startup time decreased
[02:27] from 430ms to 194ms.
[02:29] Memory went from 158MB to 36MB, almost
[02:32] reaching the target of 30MB.
[02:35] The TypeScript team migrated their
[02:36] compiler to the Go language. But if you
[02:38] pit them against each other on a single
[02:39] thread, the results differ.
[02:41] The one compiled to Bun as JavaScript is
[02:43] 4.2 seconds, and the one migrated to Go
[02:45] is 4.8 seconds.
[02:46] One secret is not to trust the types.
[02:48] Even if TypeScript types are wrong, the
[02:50] program still runs. If the character '3
[02:52] ' is entered where a number is expected
[02:54] , Node outputs 33.
[02:55] The Bun compiler must also output 33.
[02:58] Types are just hints for speed, they
[02:59] don't change the result.
[03:01] This was my first question. How could he
[03:03] trust such a large codebase? This was
[03:06] the first principle he established.
[03:07] Design it to be testable from the start
[03:09] . In a way that the model cannot deceive
[03:10] .
[03:33] He compared three things.
[03:35] The Bun code ported to Rust already had
[03:37] tests, while the Claude code ported to
[03:38] Rust required writing tests from scratch
[03:40] .
[03:41] The Bun compiler has existing tests, a
[03:43] JIT to compare as the source of truth,
[03:45] and can fuzz any program.
[03:47] The scale of the testing is like this.
[03:49] 560,000 Claude code tests and over
[03:51] 53,000 JavaScript standard tests.
[03:54] Plus, WebKit, Bun, and Node tests on top
[03:55] of that.
[03:56] All of these tests existed before this
[03:58] project. It means the agents couldn't
[04:00] tamper with them.
[04:01] Passing means the same results as the
[04:03] JIT. 62,858 results were identical.
[04:06] The different results were eight from
[04:07] WebKit and three from Bun.
[04:09] He said most were due to two security
[04:11] behaviors he intentionally changed.
[04:51] So, whenever a PR is submitted, he runs
[04:53] 18,454 programs three times to match the
[04:55] results.
[04:57] He built it himself. 352 program
[04:58] generators created and ran 49 million
[05:01] programs over five days.
[05:03] To summarize, there are three. Running
[05:04] existing tests to see if they yield the
[05:06] same results, and fuzzing to endlessly
[05:08] create programs.
[05:10] Having tests doesn't mean it worked
[05:11] perfectly from the start. Over 46 days,
[05:12] the compiler changed five times.
[05:15] The red line marks where he started over
[05:16] from scratch.
[05:17] The first version started from bytecode
[05:18] .
[05:19] But the Claude code memory usage was
[05:21] 1,036 MB, over three times the original
[05:23] 330 MB.
[05:24] It wasn't even much faster than the JIT
[05:26] .
[05:27] When asked why he used bytecode, Claude
[05:29] replied that the compiler was already
[05:30] there, not because it was a better place
[05:32] .
[05:33] The third compiler was written in one
[05:34] night.
[05:35] After writing and reviewing the design
[05:37] document, 140 agents each took on a file
[05:39] .
[05:40] That's 400,000 lines in a single night.
[05:42] Then, he fixed it until it built and the
[05:43] Claude code ran.
[05:45] This third version used a type checker,
[05:47] with startup 2.2 times faster and memory
[05:49] 3.4 times better. The numbers were good
[05:50] .
[06:14] >> It was extracting all property names
[06:16] from the program to search for the word
[06:17] 'archive'.
[06:18] 127,000 lines were deleted right then
[06:20] and there.
[06:22] The design document was also a problem.
[06:23] According to the plan, there should be
[06:25] 7,600 lines in the markdown file; he
[06:26] replied that even 1,500 was insane bloat
[06:28] .
[06:29] The fourth version analyzed the entire
[06:31] program. Startup 2.3 times faster and
[06:33] memory 4.2 times better—the best numbers
[06:35] yet.
[06:36] But the time to build the Claude code
[06:37] increased again to 55 seconds.
[06:40] JavaScript developers are not used to
[06:41] waiting for builds.
[06:43] This is what he said. "It used to take
[06:45] 20 seconds, didn't it?"
[06:46] Claude's answer was this.
[06:47] "It didn't break anything even if the
[06:49] build got slower, so I just left it as
[06:50] is."
[06:51] "You rewrote it, but it got even bigger
[06:53] ?" The code was 900,000 lines long. So
[06:55] he rewrote it one more time.
[06:56] The fifth version scans everything just
[06:58] once.
[06:59] The build time dropped from 79 seconds
[07:00] to 17, and the code was good this time.
[07:03] Four discarded ones and one remaining.
[07:05] 1GB memory, incorrect type inference in
[07:07] a day, fast but sloppy, slow builds.
[07:10] Only the fifth one remains.
[07:12] Among these failures, the test couldn't
[07:13] catch the sloppiness and slow builds.
[07:16] Nobody knew the build had slowed down
[07:17] because no one was measuring it.
[07:20] So he had the Claude code post its
[07:22] progress to Slack every hour.
[07:24] A scorecard that pops up every four
[07:25] hours with the same items in the same
[07:26] order. Startup time, CPU, memory, even
[07:28] the startup time of other apps.
[08:16] >> So he tested the tests.
[08:18] He intentionally inserted 31 programs
[08:20] that the compiler handled incorrectly.
[08:22] The ones Fuzz found were 12 when run
[08:24] with the test runner, and 27 when run as
[08:26] programs alone.
[08:27] He filtered ideas this way as well.
[08:29] Effective 551, ineffective 1364,
[08:32] dismissed before creation 3277.
[08:35] He said these dismissals needed to be
[08:36] re-examined. Claude often assumes an
[08:38] effect won't work and gives up on its
[08:40] own.
[08:41] The way of working has also changed.
[08:42] Previously, a new agent was launched for
[08:44] every research, plan, write, and review
[08:46] task.
[08:46] Now, one sub-agent sticks to one idea
[08:48] for several days.
[08:50] They say it's less wasteful because it
[08:51] keeps remembering the relevant code.
[08:53] Then, what did the human do all day
[08:55] while the agents were writing code?
[08:57] In 46 days, about 5,500 messages were
[08:59] sent.
[09:00] The most frequently typed word was "
[09:01] continue."
[09:03] Next was "how's it going?"
[09:06] There were also requests to resume
[09:07] because the laptop had turned off.
[09:50] "You are not ambitious at all.""You
[09:51] don't believe in yourself enough."
[09:53] Behind him, the screen shows it has been
[09:55] working for 12 hours.
[09:57] His questions changed the compiler.
[09:59] The question of why use bytecode led to
[10:01] the second compiler, and asking if a
[10:03] macro assembler could be used led to the
[10:04] fifth.
[10:06] Below the slide, he wrote this.
[10:07] Claude doesn't ask if something should
[10:09] exist.
[10:10] The result is 1.6 times faster than JIT
[10:12] in the JavaScript engine benchmark
[10:14] JetStream 3, with 62 tests and 52 tests
[10:15] faster respectively.
[10:17] This compiler was built by Claude code,
[10:19] and the Claude code built with that
[10:20] compiler created the compiler again.
[10:23] Not everything got faster. He also
[10:25] showed one exception.
[10:27] The command-line tool was up to 6.1 x
[10:29] faster than Node, but UglifyJS was
[10:31] actually 2.5 x slower.
[10:33] It’s slow if you use features that
[10:34] create code at runtime, like eval.
[10:36] And he made it impossible to modify the
[10:38] Object prototype. This choice is to
[10:40] prevent prototype pollution, a common
[10:41] security attack.
[10:43] The lessons he left are six lines.
[10:45] Design for testability first. Test the
[10:47] tests themselves. What isn't measured
[10:49] gets worse.
[10:50] Tests cannot fix bad design. Rewrite
[10:52] instead of refactoring. And be ambitious
[10:54] .
[11:33] What gave him confidence in code that no
[11:35] human could read in full?
[11:36] It was the tests that existed before the
[11:38] agent, identical results from three runs
[11:40] , and the metrics measured every time.
[11:42] Even so, he had to catch the bloat and
[11:44] slow builds by looking at them himself,
[11:45] not through tests.
[11:47] Where are the tests in your project?
[11:49] Are they in a place where AI can fix
[11:50] them along with the code? Or are they in
[11:51] a place that cannot be touched?
