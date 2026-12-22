---
title: "검토 준비를 에이전트에게 (Agent-Prepared Evaluation) — 사람이 가장 편하게 판단하도록 에이전트가 화면·증거·재현을 차려 둔다"
type: concept
category: pattern
tags: [evaluation, human-in-the-loop, code-review, verification, operator-convenience, review-fatigue, bug-repro, coding-agents]
aliases: [agent-prepared evaluation, evaluation legwork, leg work of my evaluation, convenience of the operator, 검토 준비 위임, 동시 대국]
related: [agent-visual-qa, plausible-review-findings, minimizing-reader-load, agent-attention-management, verification-bottleneck, cognitive-debt]
first-seen: tech-bridge-lucas-meijer-agent-prepares-your-evaluation
sources: [tech-bridge-lucas-meijer-agent-prepares-your-evaluation]
created: 2026-12-22
updated: 2026-12-22
---

# 검토 준비를 에이전트에게 (Agent-Prepared Evaluation)

에이전트가 일을 마친 뒤 **사람이 결과를 판단하기 직전까지의 손품** — 앱을 열고 바뀐 화면을 찾아가고, 지적이 진짜인지 재현하고, 긴 계획서를 읽는 일 — 을 에이전트에게 맡기는 방법. [[lucas-meijer|Lucas Meijer]]의 AI Engineer Code Summit 강연 해설 [[tech-bridge-lucas-meijer-agent-prepares-your-evaluation]]에서 왔다. 이름은 위키가 붙였다 — 화자의 말은 *leg work of my evaluation* · *convenience of the operator* 다.

> ⚠️ **해설 전달 · 소스 하나.** 아래 영어 인용은 캡션에 남은 강연 원음(ko-orig 표기), 한국어 인용은 내레이션이다. 효과 수치는 없다.

## 소스에 있는 것

- 출발: *"코드는 AI가 짰는데 읽어야 할 글은 오히려 늘었습니다."*(00:09~00:12) *"그럼 내가 결과를 확인할 수 있게 준비하는 일까지 AI한테 맡겨보면 어떨까요?"*(00:16~00:20)
- **지시 한 줄**: *"네가 쓸 수 있는 도구로 내가 결과를 가장 편하게 볼 방법을 찾아라."*(01:28~01:32) 원음: *"I make it do the leg work of my evaluation. So, I force it to think what would. Be convenient way for me to evaluate it"*(00:42~00:51)<!--k-->
- 같은 지시가 다른 환경에서 다르게 풀린다 — 수학 앱은 브라우저를 *그 수업* 에서 열고(*"but it opens it in the correct lesson."*(01:05~01:06)<!--k-->), 글자로 쓰는 코딩 도구는 *"AI가 방금 만든 프로그램을 띄우고 키보드로 명령을 입력해 설정 메뉴까지 열어놨습니다."*(01:19~01:23)
- **동시 대국**: *"한 사람이 테이블을 옮겨 다니면서 여러 명과 동시에 두는 경기예요."*(01:35~01:39) *"Like you optimize the whole system for the convenience of the operator"*(01:53~01:57)<!--k--> *"내 차례가 됐을 때 상대가 어떤 말을 옮겼는지 한참 찾을 필요가 없죠."*(02:04~02:06)

## 같은 편의 다른 형태

| 사람이 하던 손품 | 에이전트에게 넘긴 것 |
|---|---|
| 바뀐 화면 찾아가기 | 결과 화면을 열어 둔다 |
| 리뷰 지적이 진짜인지 확인 | 지적마다 *사용자가 실제로 겪는다는 증거*(브라우저 클릭 · 통합 테스트) |
| 질문 · 선택지 다 읽기 | 추천안만 늘어놓은 계획서(LPlan), 답은 *3B* |
| 휴대폰으로 확인하고 캡처해 보내기 | 맥 미니의 가상 아이폰 |
| 버그 설명 읽기 | 사용자처럼 주문하는 재현 영상 + 마우스에 맞춘 자막 |
| 끝났는지 기억하기 | *성공한 경우에만 이 작업 공간을 지워라* — 실패만 알려 온다 |

- 남는 것: *"색이 예쁜지, 수업에 어울리는지는 여전히 직접 봐야 합니다."*(09:20~09:25)

## 위키의 읽기

- [[agent-visual-qa]]는 에이전트가 **스스로** 화면을 보고 검증하는 쪽이다. 이 패턴은 **사람의 판단을 위해** 화면을 차려 둔다 — 최종 판단(취향 · 어울림)이 사람에게 남는 일에 맞다. ⚠️ 구분은 위키의 것이다.
- [[agent-attention-management]]가 사람의 주의를 희소 자원으로 보고 인터페이스(알림 · 상태 표시)로 답해 왔다면, 이것은 **한 번 볼 때의 비용** 을 줄인다.
- [[plausible-review-findings]]의 처방 하나가 여기 들어 있다 — 증거 없는 지적은 받지 않는다. 대가는 시간과 토큰이고, 화자도 그것을 싫어한다.

## ⚠️ 유보

- 한 사람의 방법이고 효과를 잰 수치가 없다.
- 증거 요구는 비싸다(시간 · 토큰). 언제 쓸지의 기준은 캡션에 없다(*가끔은 … 문제가 눈에 띕니다* 정도).

## References

- [[tech-bridge-lucas-meijer-agent-prepares-your-evaluation]] · [[lucas-meijer]] · [[agent-visual-qa]] · [[plausible-review-findings]] · [[minimizing-reader-load]]
