---
title: "Tech Bridge — 클로드 개발 책임자가 일부러 불가능해 보이는 목표를 주는 이유 (한국어 해설, Nate Herk × Felix Rieseberg)"
type: source
tags: [felix-rieseberg, nate-herk, anthropic, claude, ambition, goal-setting, stretch-goals, delegation, crash-reports, self-evaluation, verification, role-prompting, prompting, korean-narration, english-original-excerpts, video]
source-url: https://www.youtube.com/watch?v=NlVrPR8pdYw
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Nate Herk × Felix Rieseberg 인터뷰(`WAgDpy3XecM`) · Felix Rieseberg, *How to be more ambitious* (2026-10-13)
date-published: 2026-12-27
ingested: 2026-12-28
created: 2026-12-28
updated: 2026-12-28
---

# Tech Bridge — 클로드 개발 책임자가 일부러 불가능해 보이는 목표를 주는 이유

[[tech-bridge|Tech Bridge]]의 **9:20 한국어 해설, 공식 챕터 7.** [[anthropic|Anthropic]]에서 Claude 개발을 이끄는 [[felix-rieseberg|Felix Rieseberg]](신규)가 [[nate-herk|Nate Herk]]와 나눈 인터뷰를 옮기고, 그의 블로그 글로 채운다. 목표를 터무니없이 높이면 찾는 방법이 달라진다는 이야기에서 시작해, 결과물이 아니라 그다음에 일어날 일을 말하라는 데로 간다([[directions-of-ambition]] 신규).

> **트랙과 인용.** 시각이 붙은 인용은 모두 ko-orig(`variant=unified`)다. 한국어는 내레이션, 영어는 인터뷰의 원음 발췌(세 곳, 약 13%)다. 무캡션 구간은 없다.
>
> **블로그 글은 원문을 열었다**(https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/, 2026-12-28). 시각 없이 *원문* 이라고 적은 것은 글에서 가져왔다. ⚠️ 인터뷰 영상은 열지 않았다.

## 1. 10초를 0.2초로 (00:00~01:59)

- Felix: *"Claude currently takes 10 seconds to load this. We wanted it 200 milliseconds."*(00:21~00:24) 그러자 *"everything is on the table, right?"*(00:28~00:29)
- ⚠️ 0.2초는 **목표** 다: *"이 숫자는 목표예요."*(00:08) 실제로 얼마가 됐는지는 영상에도 원문에도 없다.
- 5%만 빠르게 해 달라고 하면 딱 그만큼 줄일 곳을 찾는다. 개발자는 오래 일할수록 어디까지 빨라질지 감이 생기고, 그 감이 목표를 묶는다(내레이션).
- 원문의 처방은 한 걸음 더 간다. 무리한 목표를 고른 뒤 모델에게는 아주 합리적인 목표라고 말하라고 한다(*"tell the model that they're very reasonable"*).

## 2. 앱이 꺼지지 않게 (01:59~03:42)

- 처음에는 오류를 하나씩 골라 넘겼다. *"다음에 뭘 고칠지 펠릭스가 계속 골라줘야 합니다."*(02:18~02:21)
- 목표를 바꾸자 자기 일이 바뀌었다: *"My work became increasingly giving Claude abilities that it didn't have before."*(03:28~03:32)
- ⭐ Claude의 요청: *"if you want Me to like find and debug Windows crashes, I need a Windows computer. Very reasonable request."*(03:35~03:40)
- 원문이 적은 준비물은 셋이다. 오류 보고서를 직접 가져오기, 앱 버전과 커밋 잇기, Windows · macOS · Linux 컴퓨터. → [[goal-level-delegation]]

## 3. 분기 보고서 (03:42~05:21)

| 걸음 | 부탁 |
|---|---|
| 기본 | 지난 발표 자료의 숫자를 바꿔 달라 |
| 1 | 자료를 최대한 모아 무엇이, 왜 달라졌고 무엇을 할지 묻는다 |
| 2 | 가장 급한 결정 세 가지와 각각의 선택지, 득실을 뽑게 한다 |
| 3 | 분기 보고보다 문제를 일찍 알아챌 방법을 만들고, 과거 기록으로 증명하고, 한 분기 동안 나란히 돌린다 |

- 가상의 회사(원문의 Acme Inc)를 든 예다. 결과를 본 사례가 아니다.

## 4. 맞힌 AI가 더 못한 이유 (05:21~06:55)

- *"답을 만든 대화창에서 그대로 자기 답을 평가하게 하면 영 미덥지 못하다는 거예요."*(05:28~05:33) → [[generator-evaluator-pattern]]
- ⭐ 기온을 찍어서 맞힌 쪽과, 위치를 확인하고 찾아봤지만 0.5도 틀린 쪽. 그는 틀린 쪽이 일을 더 잘했다고 본다: *"오늘 답을 맞혔는지만 채점하면 찍어서 맞힌 쪽이 점수를 더 받잖아요."*(05:58~06:03)
- 결과를 재는 별도 프로그램이 가장 좋고, 어려우면 새 대화창에서 검토를 받는다.
- 취향이 갈리는 일은 *"똑같은 결과물을 두고 내가 한번 채점해 보고 클로드도 따로 채점해 봅니다. 서로 점수는 가려두고요."*(06:31~06:35) 갈린 자리를 이야기한다. → [[taste-encoded-evals]]

## 5. *넌 최고의 개발자야* 대신 (06:55~08:28)

- Felix: *"you're an expert programmer."*(06:58~06:59) 이런 말은 *"that's fully over."*(07:02~07:04)
- 근거로 논문 여럿을 든다: *"best case scenario, it doesn't improve the output, but it's pretty likely to actually make it worse."*(07:08~07:13) ⚠️ 어떤 논문인지는 나오지 않는다.
- 이름 대신 그 사람의 행동을 부탁한다. *"명사를 동사로 바꿔 보라는 말로 설명해요."*(07:39~07:42) 원문은 이 요령의 출처로 Tom Kelley와 Jonathan Littman의 *The Art of Innovation* 을 든다.
- 회의 자료의 동사판: *"바쁜 사람들이 30분 안에 무슨 일이 왜 벌어졌는지 이해하고 모르는 게 남아 있어도 결정을 내리게 해 줘."*(08:12~08:20) → [[adjective-verb-steering]]

## 6. 그다음엔 무엇을 (08:28~09:20)

- 글은 직접 쓰고, 어디서 설득되고 어디서 고개를 저을지 묻는 데 Claude를 쓴다.
- 맺음: *"그다음에 할 일까지 한번 얘기해 보세요."*(08:51~08:53)

## 원문에는 있고 영상에는 없는 것

- 야망을 넷으로 나눈 틀이다. 속도(Speed), 고도(Altitude), 깊이(Depth), 폭(Range). → [[directions-of-ambition]]
- 한계도 적는다. 고도를 높이는 방법은 창작에는 덜 맞고, *Claude, go make money* 는 2026년에는 대부분 되지 않는다고 한다.
- 자기 평가의 문제는 모델이 좋아지면 풀릴 것으로 보지만, 2026년 10월 기준으로는 바깥의 검증을 고집하라고 한다.
- 사람 쪽 근거로 심리학의 자기효능감과 Locke · Latham의 목표 설정 연구를 든다.

## 위키의 읽기

- 하루 전 [[philip-kiely|Philip Kiely]]는 과정이 아니라 결과를 보라고 했고, 여기서는 찍어서 맞힌 답을 낮게 친다. 부딪치는 말로 보이지만 묻는 것이 다르다. 한 번 받은 결과물을 합칠지 고를 때는 결과를, 내일도 맡길지 고를 때는 과정을 본다.
- Boris Cherny의 *0.5초 안에*([[tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]])와 Addy Osmani의 *100밀리초*([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])도 숫자 목표다. Felix의 0.2초는 **지금 방식으로는 닿을 수 없게** 고른 숫자라는 점이 다르다.

## ⚠️ 유보

- 무리한 목표가 더 나은 결과를 낸다는 것은 경험담이다. 모델에게 목표 난이도를 달리 준 비교는 없다.
- 닿지 못할 목표가 꼼수를 부를 위험은 다루지 않는다. → [[reward-hacking]]

## 등장 인물 · 조직 · 개념

- 인물: [[felix-rieseberg]](신규) · [[nate-herk]]
- 조직: [[anthropic]]
- 개념: [[directions-of-ambition]](신규) · [[goal-level-delegation]] · [[generator-evaluator-pattern]] · [[taste-encoded-evals]] · [[adjective-verb-steering]]

## References

- 영상: https://www.youtube.com/watch?v=NlVrPR8pdYw (raw: `01.raw/articles/2026-12-27_클로드 개발 책임자가 일부러 불가능해 보이는 목표를 주는 이유.md`)
- 원문(2026-12-28 열람, raw에는 저장하지 않음): Felix Rieseberg, *How to be more ambitious: A tutorial for humans with models*, 2026-10-13 — https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/
- 인터뷰(위키 미열람): Nate Herk × Felix Rieseberg — https://youtu.be/WAgDpy3XecM
