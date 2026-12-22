---
title: "형식은 완벽한데 규칙 위반, AI 에이전트를 그냥 믿으면 안 되는 이유 | Frank Coyle"
type: video
source: https://www.youtube.com/watch?v=btDonEm2e7Y
site: youtube.com
author:
  - "[[Tech Bridge]]"
duration: 9:43
published: 2026-12-02
created: 2026-12-22
description: "Tech Bridge 한국어 해설 9:43, 공식 챕터 12, 한국어 내레이션(ko-orig) + 영어 더빙 ASR(en-orig — 인용하지 않음). UC 버클리의 Frank Coyle이 AI Engineer Code Summit에서 한 발표 Ontologies as Guardrails for Agents를 따라간다 — 틀린 환불도 그대로 실행하는 에이전트 · 안쪽은 확률, 바깥쪽은 논리(뉴로 심볼릭) · 상자 속의 뇌 · 루프 · 도구 호출 앞뒤 두 자리와 Claude Code 훅 · 핫도그는 샌드위치인가 · 택소노미 → 온톨로지 → 지식 그래프 → 가드레일 사다리 · 기존 어휘(schema.org · FOAF · SKOS)와 OntoExplorer · Pydantic · SHACL · SPARQL · SWRL 네 검사와 PROV-O 기록. ⚠️ 발표 원음은 캡션에 없다 — 발췌 자리 일곱 곳(약 2분 52초 — 영상의 29%)은 두 트랙 모두 무캡션이다."
tags:
  - clippings/youtube
---

**Source URL**: https://www.youtube.com/watch?v=btDonEm2e7Y
**Channel**: Tech Bridge · **Duration**: 9:43 · **Published**: 2026-12-02

> **게시일.** info.json `upload_date` **`20261202`**, `timestamp` 1796202019(= 2026-12-02 09:00:19 UTC = **2026-12-02 18:00 KST**), `availability`=`public`. **2026-12-22 회차에서 받았다** — 12-02~12-21 launchd 회차가 전부 `claude` OAuth 만료로 실패해 3주 밀린 backlog의 하나다(게시 약 20일 뒤). 파일명에서 `|` 는 뺐다.
>
> **오디오 트랙과 자막 — 인용 규칙.** ⚠️ 이 회차에도 yt-dlp가 영상 포맷 목록을 받지 못해(info.json `formats` 비어 있음) **오디오 트랙 구성과 메타 `language`(`None`)를 확인하지 못했다.** 자막 트랙의 성격은 내용으로 판정했다. 수동 자막 없음. `ko` = `ko-orig`(파일 동일, `kind=asr&lang=ko&variant=unified`) — **한국어 내레이션** 이다. `en-orig`(`kind=asr&lang=en&variant=timing-optimized`)는 **영어 더빙의 ASR** 이다 — 첫 줄부터 내레이션의 영어 번역이고(*AI agents execute even incorrect answers as they are.*) 화자를 3인칭(*Frank Coyle, who teaches at UC Berkeley, says*)으로 부른다. **en-orig는 인용하지 않았고 판독 대조용으로만 썼다.** 한국어 인용은 전부 ko-orig다. 429 없음(`--sleep-subtitles 6`, `--sub-langs "ko,ko-orig,en,en-orig"` 한 번에).
> ⭐ **발표 원음은 한 글자도 잡히지 않았다.** 두 트랙 어디에도 Frank Coyle의 영어 문장이 없다.
>
> **무캡션 구간(`gaps.py` 4.5초 기준).** en-orig 일곱 곳: 01:16~01:48 · 01:55~02:17 · 02:51~03:18 · 03:42~03:54 · 04:08~04:24 · 04:53~05:37 · 06:39~06:55 — 합쳐 약 2분 52초 — 영상의 29%. ko-orig는 같은 자리에 `[음악]` 표시만 있다(열세 곳으로 잘게 잡힌다).
> ⚠️ **이 구간들은 내용 미상이다.** 여기에 드는 것: 상자 속의 뇌를 화자가 설명하는 자리(01:16~01:48) · 루프 이야기의 발췌(01:55~02:17) · LLM이 도구 호출을 지시하는 장면(02:51~03:18) · 다섯 단계 루프 뒤(03:42~03:54) · Claude Code 훅 앞(04:08~04:24) · **핫도그 질문과 청중의 답(04:53~05:37, 가장 긴 44초)** — 청중이 무엇이라 답했는지는 캡션에 없다 · *전문가 시스템 2.0* 뒤(06:39~06:55).
>
> **ASR 판독(ko-orig → 판독, 괄호는 근거).** *프랭크 코일* → Frank Coyle(설명란 · tags), *메카 씨* → McCarthy(더빙), *뉴로 심볼릭* → neuro-symbolic(tags *뉴로심볼릭 AI*), *뱀과 야코피니* → Böhm과 Jacopini(더빙 *Böhm and Jacopini*), *보리스 체니* → Boris Cherny(더빙 *Boris Chen*, 위키의 [[boris-cherny]]), *스키마 다 노알지* → schema.org(더빙), *포프* → FOAF(더빙), *스코스* → SKOS(더빙), *온토 익스플로러* → OntoExplorer(설명란), *아울* → OWL(설명란 챕터), *바 덴틱* → Pydantic(더빙 · tags), *체크* → SHACL(tags — 더빙도 *Check*), *스파클* → SPARQL(tags), *수월* → SWRL(더빙), *프로브 오* → PROV-O(더빙), *코드 로그면* → 코일이 보면 쪽(더빙 *code logic*, 판독 미정), *불분이다* → 뿐입니다(추정).
> ⚠️ **판독하지 못한 것 — 정하지 않았다.** ① *클로드 코드 몽키를 만든 보리스 체니*(02:32~02:35) — 더빙도 *Claude Code Monkey* 로 옮긴다. *몽키* 가 무엇인지 모른다. ② *코드 로그면 자리는 두 곳입니다*(03:54) — 더빙은 *two places to insert code logic*. ③ *덴버* 예시의 *주문했다를 뒤집으면 주문 받다* 는 OWL의 inverse property 설명으로 보이나 슬라이드 원문은 모른다.
>
> ⚠️ **해설이고 2차 전달이다.** 위키는 원본 발표(*Ontologies as Guardrails for Agents*, `438fSpJ-FjE`) · Claude Code Hooks 문서 · OntoExplorer를 열지 않았다. 환불 예시의 수치(900 · 500 · 오류 세 개 · 위반 두 건)와 슬라이드 문구는 내레이션이 옮긴 대로다. *AI Engineer Code Summit* 은 설명란에만 있고 발화에는 없다.


## 설명란

AI 에이전트는 LLM이 시키는 대로 도구를 실행합니다. 형식이 멀쩡한 호출이어도 회사 규칙에는 어긋날 수 있습니다. UC 버클리에서 가르치는 Frank Coyle은 AI Engineer Code Summit 발표에서, 에이전트 루프의 도구 호출 앞뒤에 논리 검사를 세우고 그 기준을 온톨로지(합의한 용어 → 계층과 속성 → 지식 그래프 → 규칙)로 만들자고 말합니다.

이 영상은 그 발표를 따라가며 정리합니다. LLM이 왜 '상자 속의 뇌'인지, 루프가 왜 강력한지, 검사를 어디에 끼우는지(Claude Code 훅 포함), "핫도그는 샌드위치인가"라는 질문이 왜 먼저인지, 그리고 Pydantic · SHACL · SPARQL · SWRL이 환불 에이전트의 잘못된 호출을 어떻게 막는지까지 다룹니다.

타임라인
0:00 AI 에이전트는 틀린 답도 그대로 실행한다
0:28 안쪽은 확률, 바깥쪽은 논리
1:00 LLM은 사실을 저장하지 않는다
1:53 그런데 왜 무서운가: 루프
2:38 루프 안쪽: 뇌는 시키고 코드는 그대로 한다
3:31 가드레일이 들어갈 자리 두 곳
4:06 이미 열려 있는 자리: Claude Code 훅
4:46 핫도그는 샌드위치인가
6:09 용어집은 처음부터 만들지 않는다
7:04 정의가 추론이 된다 (RDFS · OWL · 지식 그래프)
8:11 환불 에이전트가 걸리는 네 가지 검사
9:27 마무리

참고
원본 발표: Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley (AI Engineer) https://www.youtube.com/watch?v=438fSpJ-FjE
Claude Code Hooks reference: https://code.claude.com/docs/en/hooks
OntoExplorer: https://onto-explorer.codesupreme.ai/

#AI에이전트 #온톨로지 #가드레일 #LLM #ClaudeCode

> info.json `tags`: AI Engineer · AI 에이전트 · Claude Code · Frank Coyle · LLM · Pydantic · SHACL · SPARQL · 가드레일 · 뉴로심볼릭 AI · 온톨로지 · 지식 그래프 · 훅

## 트랜스크립트 — ko-orig (Korean, ASR variant=unified — 한국어 내레이션(`ko`와 파일 동일). 발표 원음의 글자는 한 자도 없다)

[00:00] AI 에이전트는 틀린 답도 그대로
[00:02] 실행합니다. 환불 금액은 900,
[00:04] 한도는 500인데 말이죠.
[00:06] 주문 번호는 형식부터 틀렸고 사유는
[00:08] 마음이 바뀌어서입니다.
[00:10] UC 버클리에서 가르치는 프랭크
[00:11] 코일은 말합니다. 에이전트는 LLM이
[00:13] 시키면 맞든 틀리든 그대로 한다고요.
[00:16] 그럼 이런 호출은 어디서 무슨
[00:17] 기준으로 막아야 할까요? 답은
[00:19] 엉뚱하게도 핫도그에서 시작합니다.
[00:21] 에이전트를 만들거나 쓰는 분이라면
[00:23] 검사를 어디에 끼울지 감이 잡힐
[00:25] 겁니다. 끝에는 이 환불이 실제로
[00:27] 막히는 장면도 나옵니다.
[00:29] 코일은 AI에 두 갈래 계보가 있다고
[00:31] 봅니다. [음악] 하나는
[00:32] 에이전트입니다.
[00:34] 메카 씨가 인공지능이라는 말을 만든
[00:35] 뒤로 이어진 신경망 쪽 계보로
[00:37] 그럴듯한 것을 제안합니다.
[00:39] 다른 하나가 온톨로지입니다.
[00:41] 아리스토텔레스의 존재론에서 온 말로
[00:43] 여기서는 여럿이 합의한 개념을 형식에
[00:45] 맞춰 적은 명세입니다. [음악]
[00:47] 무엇이 허용되는지를 선언합니다.
[00:49] 이 둘을 합친 것이 뉴로 심볼릭
[00:51] AI입니다. 에이전트가 제안하고
[00:53] 온톨로지가 허락합니다.
[00:54] 코일은 이걸 한 줄로 줄였습니다.
[00:56] 안쪽은 확률로 추론하고 바깥쪽은
[00:59] 논리로 묻는다.
[01:00] 왜 굳이 바깥에서 물어야 할까요?
[01:02] LLM은 이미 충분히 똑똑하지
[01:04] 않나요?
[01:05] 코일의 답은 LLM이 사실을 저장하지
[01:07] 않는다는 겁니다. [음악]
[01:08] 데이터베이스에서 답을 찾는 게 아니라
[01:10] 의미가 점으로 찍힌 수천 차원
[01:12] 공간에서 그럴듯한 다음 말을
[01:13] 고릅니다.
[01:17] [음악]
[01:25] [음악]
[01:33] [음악]
[01:39] [음악]
[01:48] 코일은 LLM을 상자 속에 뇌라고
[01:50] 부릅니다. 토큰이 들어가고 토큰이
[01:52] 나올 뿐입니다.
[01:59] [음악]
[02:17] >> 루프가 왜 그렇게 대단할까요?
[02:19] 1966년 뱀과 야코피니가 증명한 게
[02:22] 있습니다. 순서대로 하기, 조건으로
[02:24] 가르기, 반복하기. [음악]
[02:26] 이 셋만 있으면 계산할 수 있는 것은
[02:27] 무엇이든 짤 수 있습니다.
[02:29] 그 반복을 LLM에 맡긴 것이 지금의
[02:31] 에이전트입니다.
[02:32] 슬라이드에는 클로드 코드 몽키를 만든
[02:34] 보리스 체니의 말도 있습니다. 내
[02:36] 일은 [음악]
[02:37] 루프를 짜는 것이다.
[02:38] 그 루프 안을 들여다보죠. 가운데
[02:40] 상자가 LLM이고 둘레의 꼬마들이
[02:43] 우리가 짠 코드입니다. 코드는
[02:44] 사용자의 말을 토큰으로 바꿔 놓으면서
[02:46] 쓸 수 있는 도구 목록도 같이 알려
[02:48] 줍니다.
[02:53] [음악]
[03:08] [음악]
[03:18] 코드는 그 지시대로 도구를 돌리고
[03:20] 결과를 다시 뇌에 넣습니다.
[03:22] 답이 나올 때까지 이 한 바퀴가
[03:23] 되풀이됩니다.
[03:24] 코드는 뇌가 시킨 대로만 움직입니다.
[03:26] 문제는 그 지시가 우리 업무 규칙에
[03:28] 맞는지를 이 안에 누구도 보지
[03:30] 않는다는 겁니다.
[03:32] 코일은 이 루프를 한 줄로 폅니다.
[03:34] 맥락 모으기, 추론, 도구 실행,
[03:36] [음악] 결과 관찰, 상태 갱신.
[03:38] 다섯 단계가 왼쪽에서 오른쪽으로
[03:39] 흐릅니다.
[03:45] [음악]
[03:51] [음악]
[03:54] 코드 로그면 자리는 두 곳입니다.
[03:55] LLM이 도구를 부르겠다고 하면
[03:57] 실행하기 전에 한 번, 호출의 모양이
[03:58] 맞는지 보는 입력 검사입니다.
[04:01] 도구가 돌고 난 뒤에 또 한 번.
[04:02] 이번에는 결과가 우리 업무에서 말이
[04:04] 되는지를 보는 출력 검사입니다.
[04:06] [음악]
[04:12] [음악]
[04:16] [음악]
[04:23] 클로드 코드는 이 자리를 훅이라는
[04:25] 이름으로 열어 둡니다. 프롬프트가
[04:27] 제출될 때 도구를 쓰기 직전과 직후에
[04:29] 이벤트가 나고 거기에 내 검사 코드를
[04:32] 걸 수 있습니다.
[04:33] 공식 문서를 보면 도구 실행 직전
[04:35] 혹은 호출을 아예 막을 수도
[04:36] 있습니다. [음악] 다만 코일은 이
[04:38] 목록이 자주 바뀌니 조심하라고
[04:39] 덧붙였습니다.
[04:40] 자리는 정해졌습니다. 남은 질문은
[04:42] 하나입니다. 그 자리에서 무엇을
[04:44] 기준으로 검사할까요?
[04:46] 여기서 코일은 철학자 모자를 쓰라면서
[04:49] 청중에게 질문 하나를 던집니다.
[05:03] [음악]
[05:19] [음악]
[05:29] [음악]
[05:35] [음악]
[05:36] 웃자고 한 얘기지만 요점은 온톨로지를
[05:38] 세우려면 먼저 말의 뜻을 정하고
[05:40] 모두가 거기에 합의해야 한다는
[05:41] 겁니다. [음악] 환불 에이전트라면
[05:44] 환불 사유로 무엇을 인정할까요?
[05:46] 슬라이드의 예시에서는 파손과 [음악]
[05:47] 오배송 불분이다.
[05:49] 이게 정해져 있지 않으면 검사할
[05:51] 기준도 없습니다.
[05:52] 코일은 이 과정을 네 칸짜리 사다리로
[05:54] 그립니다. 맨 아래가 택소노미 합의한
[05:56] 용어집입니다. [음악] 그 위가
[05:58] 온톨로지입니다. 용어의 계층과 속성을
[06:00] 붙여 추론이 되게 합니다. [음악]
[06:02] 그 위에 실제 사실을 담은 지식
[06:04] 그래프가 올라가고 가드레일은 맨
[06:06] 꼭대기에 놓입니다. [음악] 규칙은
[06:08] 맨 나중에 얻는 겁니다.
[06:10] 그럼 용어집은 어디서부터 만들까요?
[06:12] 코일의 조언은 처음부터 만들지 말라는
[06:14] 겁니다. 스키마 다 노알지, [음악]
[06:15] 포프, 스코스처럼 이미 다듬어진
[06:17] 어휘가 있습니다. 포프는 사람과
[06:19] 관계를, 스키마 다 노알지는 주문과
[06:21] 고객을, 스코스는 개념의 위아래를
[06:23] 정하는 어휘입니다.
[06:25] 고객이 누구고 무엇을 샀고 환불
[06:27] 사유가 어떻게 나뉘는지를 빌려온
[06:28] 어휘로 적을 수 있습니다.
[06:30] 회사만의 규칙은 전문가에게서 받거나
[06:32] 문서와 고객 문의에서 뽑아냅니다.
[06:34] 코일은 이걸 전문가 시스템
[06:35] 2.0이라고 부릅니다. [음악]
[06:55] 어떤 어휘가 내 업무에 맞는지
[06:56] 모르겠다면 코일이 직접 만든 온토
[06:58] 익스플로러가 있습니다. [음악] 업무
[07:00] 설명을 넣으면 관련된 기존 어휘와 쓸
[07:02] 만한 용어를 골라줍니다.
[07:04] 용어가 모이면 계층을 세웁니다. 우수
[07:07] 고객은 고객의 한 종류고 고객은
[07:08] 사람의 한 종류입니다. 이렇게만
[07:10] 적어두면 우수 고객은 모두 사람이라는
[07:12] 결론이 저절로 따라 나옵니다.
[07:14] 다음은 속성입니다. 주문한다라는
[07:16] 관계의 왼쪽은 고객, 오른쪽은
[07:18] 상품이라고 정해둡니다.
[07:20] 그러면 아나가 머그잔을 주문했다는
[07:21] 사실 하나에서 아나는 고객이고
[07:23] 머그잔은 상품이라는 사실이
[07:25] 추론됩니다.
[07:26] 코일은 여기에 빨간 글씨로 주의를
[07:28] 적어뒀습니다. 이 단계는 추론만 할
[07:30] 뿐 틀린 데이터를 거절하지 않습니다.
[07:31] [음악]
[07:32] 거절은 뒤에 나올 다른 도구의
[07:33] 몫입니다.
[07:35] 아울이라는 언어를 쓰면 속성에 성질도
[07:37] 붙습니다. 덴버가 콜로라도에 있고
[07:39] 콜로라도가 미국에 있으면 덴버는
[07:41] 미국에 있습니다. [음악] 주문했다를
[07:43] 뒤집으면 주문 받다가 되고요.
[07:45] 주문 하나에 주문자가 한 명뿐이라면
[07:47] 이름이 둘이어도 같은 사람입니다.
[07:49] 관계 자체에도 꼬리표를 답니다.
[07:51] [음악] 이 정의를 누가, 언제,
[07:53] 어디서 가져와 만들었는지요.
[07:55] 에이전트가 어떤 용어에 기대기 전에
[07:57] 그 정의가 믿을 만하고 최신인지
[07:58] 확인할 수 있습니다. [음악]
[08:01] 여기에 실제 사실을 채우면 지식
[08:02] 그래프가 됩니다. 아나는 우수
[08:04] 고객이고 91번 주문은 아나가
[08:06] 넣었습니다.
[08:07] 환불 7번은 그 주문에 대한 것이고
[08:09] 사유는 파손입니다.
[08:11] 이제 처음에 환불로 돌아가죠. 이
[08:13] 사다리 위에 얻는 검사 도구는
[08:14] 넷입니다.
[08:16] 첫째는 [음악] 바 덴틱입니다.
[08:18] 도구를 실행하기 전에 호출의 모양을
[08:19] 봅니다.
[08:20] 주문 번호는 A-숫자 꼴이어야 하고
[08:23] 금액은 500 이하, 사유는 파손이나
[08:25] 오배송만 됩니다.
[08:27] 처음 본 그 환불은 오류 세 개로
[08:29] 막힙니다.
[08:30] 둘째는 체크입니다.
[08:32] 데이터를 쓰기 전에 모양을 봅니다.
[08:34] 주문도 없이 허용되지 않은 사유로
[08:36] 환불 기록을 쓰려고 하면 위반 두
[08:38] 건으로 거절됩니다. [음악]
[08:40] 셋째는 스파클입니다. 에이전트가
[08:42] 답하기 전에 그래프에 물어봅니다.
[08:44] [음악]
[08:44] 에이전트는 주문자가 라지라고 하는데
[08:46] 그래프에는 아나로 적혀 있다면 그
[08:48] 답은 사용자에게 가지 않습니다.
[08:50] [음악]
[08:51] 넷째는 수월입니다.
[08:53] 회사 정책을 규칙으로 적습니다.
[08:55] 우수 고객의 주문이고 사유가 파손이면
[08:57] 자동 승인.
[08:59] 에이전트가 다른 환불을 자동
[09:00] 승인하겠다고 해도 규칙에서 그 결론이
[09:02] 나오지 않으면 사람에게 넘어갑니다.
[09:04] [음악] 기록도 남습니다. 프로브
[09:06] 오는 누가 무엇을 근거로 했는지 를
[09:08] 적는 어휘입니다.
[09:10] 감사 담당자가 환불 7번은 누가
[09:12] 승인했냐고 물으면 어느 실행에서 어떤
[09:15] 정책으로 누구를 대신해 처리했는지
[09:17] 답할 수 있습니다.
[09:18] 정리하면 LLM 안쪽은 확률입니다.
[09:21] 그래서 도구 호출 앞 뒤에 검사를
[09:22] 세웁니다. [음악]
[09:24] 그리고 그 검사의 기준은 합의한
[09:25] 말에서 시작합니다.
[09:27] 핫도그가 샌드위치인지도 정해두지 않은
[09:30] 팀이라면 에이전트는 틀린 답도 그대로
[09:32] 실행합니다. [음악]
[09:33] 코일의 마지막 말도 그래서
[09:34] 핫도그였습니다.

## 트랜스크립트 — en-orig (영어 더빙 ASR — 인용하지 않음, 판독 대조용. 무캡션 일곱 곳(약 2분 52초 — 영상의 29%))

[00:00] AI agents execute even incorrect answers
[00:02] as they are. The refund amount is 900,
[00:04] while the limit is only 500.
[00:06] The order number format is wrong, and
[00:07] the reason is simply "changed mind."
[00:10] Frank Coyle, who teaches at UC Berkeley
[00:12] , says: Agents do whatever the LLM tells
[00:13] them, whether it is right or wrong.
[00:16] So, where and by what criteria should we
[00:18] block such calls?
[00:19] Surprisingly, the answer starts with a
[00:20] hot dog.
[00:22] If you are building or using agents, you
[00:23] will get a sense of where to insert
[00:24] checks.
[00:25] At the end, you will see a scene where
[00:27] this refund is actually blocked.
[00:29] Coyle sees two distinct lineages in AI.
[00:32] One is the agent.
[00:34] Following the neural network lineage
[00:35] that began after McCarthy coined the
[00:36] term "Artificial Intelligence," it
[00:37] proposes plausible things.
[00:39] The other is ontology.
[00:41] Derived from Aristotle’s study of being
[00:43] , here it is a specification where
[00:44] agreed-upon concepts are written in a
[00:46] formal structure.
[00:47] It declares what is permissible.
[00:49] Combining these two is Neuro-Symbolic AI
[00:51] . The agent proposes, and the ontology
[00:53] approves.
[00:54] Coyle condensed this into a single line
[00:56] .
[00:56] The inside reasons with probability,
[00:58] while the outside asks with logic.
[01:00] Why ask from the outside at all? Isn't
[01:03] the LLM already smart enough?
[01:05] Coyle’s answer is that LLMs do not store
[01:07] facts.
[01:08] Instead of finding answers in a database
[01:10] , they select the next plausible word in
[01:11] a multi-thousand-dimensional space where
[01:13] meanings are plotted as points.
[01:48] Coyle calls the LLM a "brain in a box."
[01:51] Tokens go in, and tokens come out—that
[01:52] is all.
[02:17] >> Why are loops so significant? In 1966,
[02:19] Böhm and Jacopini proved something.
[02:22] Sequence, selection (branching), and
[02:24] iteration (repetition).
[02:26] With just these three, you can program
[02:27] anything that is computable.
[02:29] Today’s agents are what happens when you
[02:31] delegate that repetition to an LLM.
[02:32] The slide also features a quote from
[02:34] Boris Chen, creator of Claude Code
[02:35] Monkey. My job is to write the loops.
[02:38] Let’s look inside that loop.
[02:40] The box in the middle is the LLM, and
[02:42] the little pieces around it are the code
[02:43] we wrote.
[02:44] The code converts user speech into
[02:46] tokens and provides a list of tools that
[02:48] can be used.
[03:18] The code executes the tools as
[03:19] instructed and feeds the results back
[03:20] into the brain.
[03:22] This cycle repeats until an answer is
[03:23] found.
[03:24] The code moves only as the brain
[03:26] instructs it. The problem is that no one
[03:28] inside is checking whether those
[03:29] instructions comply with our business
[03:30] rules.
[03:32] Coyle flattens this loop into a single
[03:33] line.
[03:34] Gather context, reason, execute tools,
[03:36] observe results, update state.
[03:38] The five steps flow from left to right.
[03:54] There are two places to insert code
[03:55] logic. The first is an input check: once
[03:57] the LLM says it will call a tool, we
[03:58] verify the format of the call before
[04:00] execution.
[04:01] Once again after the tool has run.
[04:02] This time, it is an output check to see
[04:04] if the result makes sense for our task.
[04:24] Claude code opens up this space under
[04:25] the name "hooks."
[04:27] When a prompt is submitted, events
[04:28] trigger right before and after using a
[04:30] tool, where you can attach your own
[04:31] validation code.
[04:33] According to the official documentation
[04:34] , you can even block tool execution
[04:35] right before or during the call. However
[04:37] , Koyl added that you should be careful
[04:38] because this list changes frequently.
[04:40] The location is set. There is only one
[04:42] question left. What criteria should we
[04:44] use to check at that point?
[04:46] Here, Koyl tells the audience to put on
[04:48] their philosopher's hat and throws out a
[04:50] question.
[05:36] It was meant to be funny, but the point
[05:38] is that to build an ontology, you must
[05:39] first define the meanings of words and
[05:41] get everyone to agree on them.
[05:42] If you are a refund agent, what do you
[05:44] accept as a reason for a refund?
[05:46] In the slide's example, it's damage or
[05:48] shipping errors.
[05:49] If this isn't defined, there is no
[05:50] standard to check against.
[05:52] Koyl depicts this process as a four-rung
[05:54] ladder. The bottom is taxonomy, an
[05:56] agreed-upon glossary.
[05:57] Above that is ontology.
[05:59] You add hierarchies and properties to
[06:00] terms to enable inference.
[06:02] A knowledge graph containing actual
[06:04] facts sits on top, and guardrails are
[06:05] placed at the very peak.
[06:07] Rules are obtained last.
[06:10] So, where do we start making the
[06:11] glossary? Koyl's advice is not to start
[06:13] from scratch.
[06:14] There are already refined vocabularies
[06:16] like Schema.org, FOAF, and SKOS. FOAF is
[06:19] for people and relationships, Schema.org
[06:21] for orders and customers, and SKOS for
[06:23] defining hierarchical concepts.
[06:25] You can describe who the customer is,
[06:26] what they bought, and how refund reasons
[06:27] are categorized using borrowed
[06:29] vocabulary.
[06:30] Company-specific rules can be obtained
[06:31] from experts or extracted from documents
[06:33] and customer inquiries. Koyl calls this
[06:35] "Expert System 2.0."
[06:55] If you don't know which vocabulary fits
[06:57] your work, there is the Onto Explorer
[06:58] that Koyl created himself.
[07:00] If you enter a description of your task
[07:01] , it selects relevant existing
[07:02] vocabularies and useful terms.
[07:04] Once terms are gathered, you build a
[07:06] hierarchy.
[07:06] A premium customer is a type of customer
[07:08] , and a customer is a type of person. If
[07:10] you just write it down like this, the
[07:11] conclusion that all premium customers
[07:12] are people follows automatically.
[07:14] Next are properties. You define the left
[07:16] side of the "orders" relationship as a
[07:18] customer and the right side as a product
[07:19] .
[07:20] Then, from the single fact that Ana
[07:22] ordered a mug, it is inferred that Ana
[07:23] is a customer and the mug is a product.
[07:26] Koyl wrote a warning here in red text.
[07:29] This stage only performs inference and
[07:30] does not reject incorrect data.
[07:32] Rejection is the job of another tool
[07:33] that will come later.
[07:35] If you use a language called OWL, you
[07:36] can add properties to attributes.
[07:38] If Denver is in Colorado and Colorado is
[07:40] in the U.S., then Denver is in the U.S.
[07:42] Reversing "ordered" becomes "received an
[07:44] order."
[07:45] If there is only one person who placed
[07:46] an order, they are the same person even
[07:48] if they have two names.
[07:49] You can also attach tags to the
[07:50] relationships themselves.
[07:51] Like who created this definition, when,
[07:53] and where it was sourced from.
[07:55] Before an agent relies on a term, it can
[07:57] verify if the definition is reliable and
[07:59] up to date.
[08:01] Filling this with actual facts creates a
[08:02] knowledge graph. Ana is a premium
[08:04] customer, and order number 91 was placed
[08:06] by Ana.
[08:07] Refund number 7 is for that order, and
[08:09] the reason is damage.
[08:11] Now, let's go back to the refund from
[08:12] the beginning. There are four inspection
[08:14] tools to use on this ladder.
[08:16] The first is Pydantic.
[08:18] It examines the shape of the call before
[08:19] executing the tool.
[08:21] The order number must be in A-number
[08:22] format, the amount under 500, and the
[08:24] reason only damage or misdelivery.
[08:27] The refund we first saw is blocked by
[08:29] three errors.
[08:30] The second is Check.
[08:32] It examines the shape before writing any
[08:33] data.
[08:34] If you try to record a refund for an
[08:35] unauthorized reason without an order, it
[08:37] is rejected for two violations.
[08:40] The third is SPARQL. The agent asks the
[08:42] graph before providing an answer.
[08:44] If the agent says the orderer is Raj but
[08:47] the graph says Ana, that answer doesn't
[08:49] go to the user.
[08:51] The fourth is SWRL.
[08:53] You write company policies as rules.
[08:55] If it's a premium customer's order and
[08:57] the reason is damage, auto-approve.
[08:59] Even if the agent tries to auto-approve
[09:00] another refund, if the rule doesn't lead
[09:02] to that conclusion, it's passed to a
[09:04] human.
[09:05] Records are kept as well.
[09:06] PROV-O is a vocabulary for recording who
[09:08] did what and on what basis.
[09:11] If an auditor asks who approved refund 7
[09:13] , you can answer which execution, with
[09:15] which policy, and on whose behalf it was
[09:16] processed.
[09:18] In summary, the inside of an LLM is
[09:20] probability.
[09:21] That is why we set up inspections before
[09:22] and after tool calls.
[09:24] And the standard for those inspections
[09:25] begins with agreed-upon terms.
[09:28] If a team hasn't even defined whether a
[09:29] hotdog is a sandwich, the agent will
[09:31] execute even a wrong answer.
[09:33] That is why the last word of Coil was
[09:35] also a hotdog.
