---
title: "비개발자가 만드는 소프트웨어의 다수화 (Non-Engineer Software Majority) — 필경사와 인쇄기"
type: concept
category: theory
tags: [non-engineers, personal-software, future-of-software, vibe-coding, capability-gap, printing-press, prediction, anthropic]
aliases: [non-engineer software, 나만을 위한 소프트웨어, 필경사와 인쇄기, scribes and the printing press, 한 집만을 위한 앱]
related: [disposable-vs-durable-software, vibe-vs-agentic-coding, automated-code-review, capability-discovery-burden, claude-artifact-apps]
first-seen: tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers
sources: [tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers, tech-bridge-google-cloud-five-developer-predictions-2027]
created: 2026-12-24
updated: 2026-12-27
---

# 비개발자가 만드는 소프트웨어의 다수화

**곧 소프트웨어의 양 대부분을 엔지니어가 아닌 사람이 만들 것이라는 예측.** [[boris-cherny|Boris Cherny]]가 Lex Fridman Podcast #507에서 말했고, 한국어 해설 [[tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers]]로 들어왔다. ⚠️ 이름은 위키가 붙였다.

> *"I think software written by non-engineers will vastly outnumber the amount of software written by engineers. And this is going to happen really quick."*(03:06~03:13)

> ⚠️ **해설 전달이다.** 영어 인용은 팟캐스트 원음 발췌, 한국어 인용은 내레이션이다(모두 ko-orig). 위키는 원본(`Ghu6Od2nCuA`)과 전사를 열지 않았다.

## 논리

1. 만들 줄 아는 사람이 적었다: *"there's what, like 50 million of us in the world."*(00:55~00:57)
2. 그래서 돈이 되는 문제만 풀렸다: *"프로그래머에 시간을 쓸 만큼 가치가 없으면 그 문제는 그냥 남겨둡니다."*(00:44~00:48)
3. 만드는 비용이 말로 설명하는 비용으로 내려가면, 한 사람만의 문제도 풀 값이 생긴다.

## 소스의 사례

| 사례 | 누가 | 무엇이 받쳐 주나 |
|---|---|---|
| 한 집만을 위한 전구 앱 | 기능은 코딩을 모르는 아내가 요청 | Boris가 세운 고리: 양식 → Claude → TestFlight, 약 30분 |
| 해커톤 우승자 | 의사 · 전기 기술자 · 목수(화자의 기억) | 새 모델 |
| 비영리단체의 친구 | 엔지니어링 배경 없음 | 자동 코드 리뷰와 좋아진 모델 |

## 틈

[[katelyn-lesse|Katelyn Lesse]]는 모델 능력의 지수 곡선 아래에 실제로 쓰는 수준의 선을 긋는다. 두 선 사이가 *"the problem you have the models could solve."*(05:24~05:27) 인 영역이다. [[capability-discovery-burden]]은 이 틈의 원인을 제품에서 찾고, Lesse는 세상 · 사람 · 조직의 복잡함에서 찾는다.

## 필경사와 인쇄기

프로그래머는 1400년의 필경사다. 인쇄기 뒤에 베끼는 일은 사라졌고 일은 바뀌었다: *"Now we're figuring out how do we use a printing press in order to mass produce the books that we used to Copy."*(06:52~06:58) 그다음의 르네상스가 무엇일지는 *"I don't know the answer."*(08:20~08:22) 로 남긴다.

## 위키에서의 좌표

- [[disposable-vs-durable-software]]: 양이 늘어나는 쪽은 대부분 실패의 피해가 작은 소프트웨어일 가능성이 크다(위키의 추론). 여럿이 쓰는 시스템에 비개발자가 코드를 넣을 때는 [[automated-code-review]] 같은 받침이 필요하다.
- [[claude-artifact-apps]]: 대화로 만든 것을 앱으로 설치하는 제품 쪽 통로다.
- 개발자의 자리는 *"큰 구조를 정하는 사람"*(03:29~03:31) 으로 남는다고 한다.

## ⚠️ 유보

- 도구를 파는 회사 사람의 예측이고 근거는 일화 셋이다. *very soon* 의 시점도 없다.
- **양** 의 예측이다. 가치 · 수명 · 안전의 비율은 말하지 않는다.
- 인쇄기 비유의 역사 수치(책값 100분의 1, 글의 양 100배)는 내레이션의 값이며 확인하지 않았다.

## References

- [[tech-bridge-boris-cherny-lex-fridman-most-software-by-non-engineers]] · [[boris-cherny]] · [[katelyn-lesse]] · [[lex-fridman]]

## 2026-12-27 — 두 번째 목소리: 시점이 붙었다 ([[tech-bridge-google-cloud-five-developer-predictions-2027]])

한국어 해설(내레이션 + Google Cloud Tech 영상의 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 원본 영상은 열지 않았다.

- [[google-cloud|Google Cloud]] 영상의 진행자 루크: *"I think 2027 will be the year where more code is shipped by non-developers than developers."*(08:00~08:06)
- [[boris-cherny|Boris Cherny]]의 예측에는 시점이 없었다. 여기에는 2027년이 붙고, 단위는 소프트웨어의 양이 아니라 **내보낸 코드** 다. ⚠️ 개인 예측이고 세는 방법은 없다.
- 해설의 결론은 개발자 쪽이다: *"코드를 쓸 줄 안다는 것만으로는 돋보이기 어렵습니다."*(08:12~08:16)
