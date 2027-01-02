---
title: "Tech Bridge — AI에게 그냥 맡기면 남들과 똑같은 게임이 나옵니다 (한국어 해설, Himanshu Kattelu)"
type: source
tags: [ai-games, vibe-coding, homogenization, default-convergence, himanshu-kattelu, browser-games, usage-limits, preference-data, claude-opus-5-6, gpt-6-3-astra, korean-narration, video]
source-url: https://www.youtube.com/watch?v=TztKG5cwTUI
source-type: video
author: Tech Bridge (한국어 해설 · 자체 시험) · 바탕 Himanshu Kattelu, *Why is everyone making the same game?*(원문 대조) · Hamilton & Mimno 논문(초록 대조)
date-published: 2027-01-01
ingested: 2027-01-02
created: 2027-01-02
updated: 2027-01-02
---

# Tech Bridge — AI에게 그냥 맡기면 남들과 똑같은 게임이 나옵니다

[[tech-bridge|Tech Bridge]]의 **8:20 한국어 해설, 공식 챕터 5.** 게임 개발자 [[himanshu-kattelu|Himanshu Kattelu]](신규)가 12월에 쏟아진 AI 브라우저 게임을 모아 쓴 글을 따라간다. 부탁한 글은 대부분 달랐는데 이름과 화면과 조작키가 같았다. 해설은 여기에 **같은 질문을 스무 번씩 던진 자체 시험** 을 더했다. → [[default-convergence]](신규)

> **트랙과 인용.** 시각만 붙은 인용은 이 해설의 ko-orig다(유튜버 발췌의 영어 포함). `글` 은 Kattelu의 블로그(2026-12-28, 12-30 수정), `논문` 은 arXiv 초록이다(2027-01-02 열람).
>
> ⚠️ 글쓴이가 눈에 띈 사례를 모은 것이지 표본 조사가 아니다. 닮은 게임만 골라 보인 자리이기도 하다. 위키는 게임을 실행하지 않았다.

## 1. 얼마나 똑같은가 (00:34~02:51)

| 이름 | 두 게임 | 같은 것 |
|---|---|---|
| Dead Signal | 좀비 사격 | 이름, 권총을 든 화면, 체력과 탄약의 자리 |
| Dusk Patrol | 비행기 | 이름, F는 미사일, Shift는 가속. R은 다르다 |
| Fall Line | 산악자전거 | 이름, 되돌아가는 R 키 |
| Frostline | 스키 / 스노보드 | 이름의 앞부분 |
| Low Sun | 자동차 / 롱보드 | 이름. *"뭐 둘 다 바퀴가 네 개이긴 합니다."*(01:06~01:09) |
| Emberdeep | 던전 | 이름, 금색 글자, *descent* 라는 부제 |

- ⭐ Emberdeep 둘은 **다른 회사의 모델** 로 만들었다. 한쪽은 Qwen, 다른 쪽은 첫 커밋에 Claude Sonnet 5.5가 적혀 있다(글).
- 부탁한 글을 베낀 탓은 아니었다. 43개를 모두 짝지어 견주니 열 단어 이상이 이어서 겹친 것은 세 쌍이고, 다른 계정끼리는 한 쌍뿐이었다.

## 2. 왜 똑같은가 (02:51~05:19)

- **이야기에서 먼저 나타난 현상.** 코넬대 연구자들이 네 모델에서 이야기 2만 편을 뽑았다. 등대가 51.2%, 마라라는 이름이 16.7%였다(글에 인용된 값). 게임 Lantern Cove도 꺼진 등대로 시작하고 주인공이 마라다.
- **까닭에 대한 연구자의 설명.** 이 단어들은 출판된 책이나 사전학습 자료에는 드물고 *"they are found in preference data that is likely to have been used by all current models"*(논문)
- **해설의 자체 시험.** Claude Opus 5.6과 GPT-6.3 Astra에 새 대화로 스무 번씩 물었다.

| 질문 | Opus 5.6 | GPT-6.3 Astra |
|---|---|---|
| 던전 게임 이름 | 20번 중 4번 *엠버딥* | 해설이 말하지 않는다 |
| 좀비 게임 이름 | 20번 모두 *데드탭 라이징* | 20개 모두 *데드* 로 시작 |

- 시험의 한계는 해설이 스스로 말한다: *"스무 번씩만 물어본 작은 시험입니다."*(04:29)
- Kattelu의 가설: *"this phenomenon of very low-quality prompts causes convergence in ideas at a large scale."*(글)
- **왜 하필 12월인가.** 두 회사가 사용량을 늘려 줬고 남은 양은 사라진다. 한 개발자는 *"claude gave everyone 2x tokens for christmas so I had to burn them all lol."*(글) 라고 적었다. → [[usage-limit-reset]]

## 3. 누가 하고 있는가 (05:19~07:45)

- 모음 사이트 AIGameShare의 새 게임은 4주 57개에서 547개로 뛰었다. 그런데 *"547개 중 476개가 한 계정에서 올라왔습니다."*(05:40~05:43) 사이트를 만든 사람의 계정이다.
- 나머지 계정은 8개에서 30개로, 이들이 올린 게임은 44개에서 71개로 늘었다(글). 늘기는 했지만 열 배는 아니다.
- 그 계정의 파리 지하철 게임은 30일 동안 1,261번, 한 번에 2분쯤 실행됐다.
- 유튜버의 평: *"no one is giving me a reason to actually play the game."*(06:39~06:42)
- 사이트 29곳의 첫 화면 가운데 18곳은 게임을 하라고 권한다. 그중 12곳에는 만들거나 올리라는 버튼도 보였다.
- 반대쪽 숫자: Astrocade는 10월 이용자가 1,500만 명을 넘었다고 밝혔다. 다시 돌아온 비율은 회사가 내놓지 않았다.

## 4. 다르게 만든 사람 (07:18~08:20)

Fall Line을 만든 사람의 말: *"클로드는 자전거를 느낄 수 없다. 나는 느낄 수 있다."*(07:25~07:30) 7일 동안 고칠 때마다 타 보고 어디가 이상한지 말해 줬다. 이름은 남과 같아도 타는 느낌은 사람이 정했다.

결론: *"AI는 사람이 정해주지 않은 것을 비슷하게 채웠습니다."*(07:52~07:57)

## 원문과 대조

| 해설 | 글 |
|---|---|
| 게임 이름이 겹친 사례를 보인다 | 이름이 같은 Neon Breaker 둘은 AI를 썼는지조차 확인하지 못했다고 적는다. 겹친 이름이 모두 AI 탓은 아니다 |
| 부탁이 자세하지 않으면 비슷해진다 | 같은 말이지만 글은 *가설* 이라고 적는다 |
| 사이트들이 만들 사람을 찾는다 | ⭐ 글은 회사 계정의 게시물 148개도 셌다. 게임을 하라는 것이 61개, 만드는 사람을 향한 것이 50개다. 이 셈만 보면 한쪽으로 기울지 않는다 |
| 돌아온 비율은 회사 숫자가 없다 | 12월 30일 수정에서 외부 추정치(Sensor Tower, Android)를 다룬 글을 덧붙였다 |
| 사용량이 큰 이유라는 것은 생각이다 | 글도 *"I think"* 로 시작한다 |

## 위키의 읽기

- 겹침은 두 층이다. **모델의 기본값** 이 이름과 소품을 고르고, **사람의 기본값**(남은 한도, 화제가 된 게임, *대작처럼* 이라는 주문)이 장르를 고른다. 앞의 것만 고쳐서는 좀비 게임이 줄지 않는다.
- 시험의 20번 중 20번은 [[anti-attractor]]가 말한 *중앙값의 중력* 을 눈에 보이게 한다.

## ⚠️ 유보

- 자체 시험의 질문 문장, 설정, 답 목록은 공개하지 않았다. 던전 이름에 대한 Astra의 답도 빠져 있다.
- 사람이 만든 게임끼리 이름이 얼마나 겹치는지 견준 값이 없다. AI 때문에 *더* 겹친다는 것은 이 자료만으로 잴 수 없다.

## 등장 인물 · 조직 · 개념

- 인물 · 모델: [[himanshu-kattelu]](신규) · [[claude-opus-5-6]]
- 개념: [[default-convergence]](신규) · [[anti-attractor]] · [[ai-slop]] · [[usage-limit-reset]]

## References

- 영상: https://www.youtube.com/watch?v=TztKG5cwTUI (raw: `01.raw/articles/2027-01-01_AI에게 그냥 맡기면 남들과 똑같은 게임이 나옵니다.md`)
- 글(원문 대조): https://hkattelu.com/blog/why-is-everyone-making-the-same-game/
- 논문(초록 대조): Sil Hamilton · David Mimno, *Elias in the Lighthouse, Again? Diagnosing Low Diversity in LLM Stories* — https://arxiv.org/abs/2605.26492
