---
title: "사람보다 나으면 기본값으로 (Beats-Human Default Switch) — 과거의 모든 사고에서 배운 시스템이 사람을 넘는 순간 전환한다"
type: concept
category: pattern
tags: [automated-code-review, bug-detection, incident-learning, security, privacy, reliability, human-parity, default, anthropic]
aliases: [사람보다 나으면 기본값, outperform-then-default, switch to the system as the default, 사람 엔지니어보다 잘하는가]
related: [automated-code-review, risk-proportional-human-review, verification-bottleneck, production-trace-eval-flywheel, review-model-inversion]
first-seen: tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents
sources: [tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]
created: 2026-12-22
updated: 2026-12-22
---

# 사람보다 나으면 기본값으로 (Beats-Human Default Switch)

코드를 지키는 일(리뷰 · 머지 결정 · 버그 · 보안 · 개인정보 · 신뢰성)을 칸마다 나눠, **그 칸의 자동 시스템이 사람 엔지니어보다 낫다고 확인되는 순간 그 시스템을 기본값으로 바꾸는** 전환 규칙. 시스템은 과거의 모든 사고 · 버그에서 배워 새 코드를 검사한다. [[boris-cherny|Boris Cherny]]가 Lex Fridman Podcast #507에서 [[claude-code|Claude Code]] 팀의 방식으로 말한 것이 한국어 해설 [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]]로 들어왔다. 이름은 위키가 붙였다.

> ⚠️ **해설 전달이다.** 영어 인용은 팟캐스트 원음(en-orig 발췌 자리), 한국어 인용은 내레이션(ko-orig)이다. 위키는 원본(`Ghu6Od2nCuA`)과 전사를 열지 않았다. 각 시스템이 무엇인지(모델 · 도구), *낫다* 를 어떻게 재는지는 캡션에 없다.

## 소스에 있는 것

- 전제 — 사람이 안 읽어도 신경 쓰지 않는 게 아니다: *"Exactly. And it's systems that are better at it than I am."*(05:09~05:11)
- **과거의 모든 사고**: *"their systems that look for bugs, they look against every past incident."*(05:17~05:21) *"every past bug, these bug detection systems have learned from it and they look for different stuff in the future."*(05:24~05:30)
- **칸마다**: *"And it's the same thing for the privacy enforcement systems, for security enforcement systems, for everything, reliability system."*(05:31~05:36)
- **규칙**: *"And so the bar for us is does this outperform what a human engineer would have done? And at the point where it does, we just switch to the system as the default."*(05:36~05:45)
- 이미 넘은 칸: 리뷰 — *"This is now fully automated."*(02:31) 아직 넘지 못한 칸: *"Maintaining the code."*(02:41) *"This is not yet fully automated, but we're definitely on the way there."*(02:49~02:50)
- 결과로 말하는 것: *"And I would attribute that to letting the model do more in a way that is well controlled and well studied to make sure that it's doing the right thing."*(06:39~06:46) 해설: *"코드는 약 10배로 늘었는데 장애는 오히려 줄었습니다."*(00:00~00:02)
- 해설의 비유: *"한 번 당한 수법을 하나도 잊지 않는 경비원을 떠올려 보세요."*(05:46~05:48)

## 위키에서의 좌표

- [[risk-proportional-human-review]]는 위험에 따라 **사람 리뷰의 양** 을 조절한다. 이 규칙은 칸마다 **누가 기본인지** 를 바꾼다 — 사람과 시스템을 같은 잣대(*what a human engineer would have done*)로 비교하고, 넘으면 사람은 기본에서 빠진다.
- [[production-trace-eval-flywheel]]이 트레이스를 eval로 바꾸듯, 이 시스템들은 **사고를 탐지 규칙으로** 바꾼다(*every past incident*). ⚠️ 학습 방식은 캡션에 없다.
- [[automated-code-review]]의 여러 사례가 *사람 리뷰어를 돕는* 쪽이라면, 이 편은 리뷰와 머지 결정 자체가 *fully automated* 라고 말한다.

## ⚠️ 유보

- 한 팀(Claude Code)의 진술이다. *outperform* 을 어떤 지표로 판정했는지, 전환을 되돌린 적이 있는지는 소스에 없다.
- 장애 감소가 이 규칙 때문인지는 본인의 귀인(*I would attribute that to*)이다. 측정 방법은 캡션에 없다.

## References

- [[tech-bridge-boris-cherny-lex-fridman-unread-code-fewer-incidents]] · [[boris-cherny]] · [[automated-code-review]] · [[risk-proportional-human-review]]
