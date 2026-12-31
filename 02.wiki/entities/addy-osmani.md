---
title: Addy Osmani
type: entity
category: person
tags: [anthropic, claude-code, software-factory, verification, code-review, accountability]
aliases: [Addy Osmani, 애디 오스마니, Addy]
links: []
sources: [tech-bridge-anthropic-30k-merges-verification, tech-bridge-addy-osmani-which-claude-model, tech-bridge-theo-fable-vs-opus-when-to-use, tech-bridge-fable-5-2-start-with-opus, tech-bridge-addy-osmani-testing-for-coding-agents, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6, tech-bridge-addy-osmani-hand-claude-code-bigger-work, tech-bridge-anthropic-claude-desktop-device-check-apology]
created: 2026-10-31
updated: 2026-12-31
---

# Addy Osmani

[[anthropic|Anthropic]] 쪽 화자로 이 위키에 처음 등장한다([[tech-bridge-anthropic-30k-merges-verification]], 2026-10-30 업로드 대담). "software factory is harnessing loops at scale"이라는 정의를 만든 사람으로 소개된다(진행 쪽이 *"this is a quote from Addy"* 라고 읽는다, 00:45).

> **신원 근거 — 강함.** 발화 안에서 두 번 호명되고(*"Adi was talking about"* 07:11, ASR · *"the same point of view, Addy"* 09:10) 제목 · 설명란에도 이름이 있다. **소속은 본인 1인칭 발화**다: *"at Anthropic, like we we think about this a little bit differently"*(08:42~08:45), *"we were merging about 2,500 changes all the way back in May"*(03:50~03:53). 진행 쪽은 *"the Claude Code team that you're working with"*(03:48~03:49)라고 묻는다. ⚠️ 직함 · 입사 시점 · 이전 경력은 발화되지 않아 적지 않는다. 설명란에 본인 블로그 글(addyosmani.com/blog/software-factories)이 링크돼 있으나 열어 보지 않았다(미확인).

## 위키에서의 진술

- **두 공장**: lights-on(사람이 판단 · taste를 루프 안에 둔다) vs dark(사람은 의도로 물러나고 예외에만 불려 온다). 대부분의 팀은 그 스펙트럼 위 → [[software-factory]]
- *"Agents can now generate ways for you to check your code much more cheaply than ever before."* — 테스트 · 벤치마크 · 스펙을 에이전트가 만든다 → [[verification-cost-asymmetry]]
- Anthropic 워크플로: Claude가 1차 리뷰, **실제 사용자처럼 시험**(브라우저 · e2e · 린트), hooks가 diff를 보고 PR을 고치는 루프, taste를 CLAUDE.md · AGENTS.md에 성문화 → [[agent-verification-skill]] · [[automated-code-review]]
- *"people are responsible for checking on the agent's evidence"* — 영상 · 스크린샷 → [[agent-change-evidence]]
- 기업의 세 걱정: 통제 · 권한 · 샌드박스, agent identity · telemetry → [[agent-sandboxing]]
- 에이전트 작성 PR은 라벨을 붙이되 *"I'm I'm still on the hook"* → [[named-human-accountability]]
- ⚠️ 숫자: 5월 *"about 2,500 changes"*(기간 단위 미발화), Claude.ai 개편 *"about 3,000 pull requests"* 와 *"three-byed the performance"*(사례 연구 미확인). 제목의 "하루 3만 건"은 본인 발화가 아니다 → [[trusted-throughput]]

## References

- [[tech-bridge-anthropic-30k-merges-verification]]
- 관련: [[manish-kapur]](같은 대담) · [[anthropic]] · [[claude-code]]

## 2026-11-13 — Claude 모델 선택 가이드 ([[tech-bridge-addy-osmani-which-claude-model]])

claude.dev 블로그 글 *"Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku"*(2026-11-09, 설명란)의 저자로 두 번째 등장. 결론 세 줄 — Opus 5.5 medium에서 시작, 모델을 바꾸기 전에 effort, 토큰 단가가 아니라 완료한 작업당 비용. 네 모델 가격 · 기본 effort 표, 작업별 배정, 계단식 재실행(전부 low · 실패만 high), 캐시가 모델에 묶이는 문제, 서브에이전트 · 워커 · 어드바이저, 모델 전환 전 400 오류 규칙을 담았다(⚠️ 해설 전달, 원 글 미열람) → [[reasoning-effort-levels]] · [[true-cost-to-perfect-answer]] · [[model-mixing-economics]].

- 10-30 편의 소속 근거(*"at Anthropic, like we"*)와 이번 글의 게재처(Claude 개발자 블로그)가 같은 방향이다.

## 2026-11-16 — Theo가 맞춰 본 공식 가이드 ([[tech-bridge-theo-fable-vs-opus-when-to-use]])

같은 가이드(claude.dev, 2026-11-09)를 두 번째 Tech Bridge 해설이 [[theo|Theo]]의 영상과 대조한다. 가이드에서 옮긴 값은 11-12 해설과 같다 — *대부분 Opus medium에서 시작*, Fable 칸은 대규모 리팩터링 · 마이그레이션 · 아키텍처 · 서브에이전트 지휘, SWE-bench Pro(medium −2.5p · 70%, xhigh +1.4p · 2.5배), Frontier Code 2.0(Opus max 45.5% · Fable high 45.3%), *high를 넘기려면 한 단계 위 모델을 낮은 effort로*. 마지막 권고 *Opus를 쓰다가 Opus가 아쉬워지는 순간에 Fable*. Theo가 붙인 단서: *절반* 은 API 가격 기준이고 구독에서는 계산이 뒤집힌다. ⚠️ 원 글 미열람.

## 2026-11-18 — 종합 해설의 뼈대로 ([[tech-bridge-fable-5-2-start-with-opus]])

Fable 5.2 종합 해설이 가이드를 세 번째로 옮긴다(⚠️ 원 글 미열람). 해설은 가이드가 출시 글과 *같은 날* 나왔다고 말한다. 다시 나온 것: 첫머리의 *Opus 5.5 medium에서 시작*, 검증 → effort → 모델 사다리, Fable로 **시작** 할 일의 표(대규모 리팩터링 · 마이그레이션 · 아키텍처 설계 · 여러 서브에이전트 지휘 · 깊이 있는 리서치와 과학 정량 분석), 일을 나누는 기준 — *"파일 찾기, 테스트 실행, 로그 읽기처럼 틀려도 금방 티가 나는 일은 작은 모델에게 줍니다. 코드 수정과 판단은 메인 모델에 남깁니다."*(03:50~03:56) 새 조각: *"어려운 일에서 오퍼스를 하이 위로 올리기 전에 페이블을 먼저 시험해 보라."*(02:35~02:39)

## 2026-12-20 업로드 — X 글 *Testing for coding agents*: 답은 사람이, 돌리는 건 에이전트가 ([[tech-bridge-addy-osmani-testing-for-coding-agents]])

Tech Bridge가 그의 X 글 하나를 100달러 쇼핑몰 예시로 풀어 쓴 한국어 해설(바탕이 글이라 원음 없음 — 아래는 내레이션의 옮김). 소속은 *Claude Code 팀* 으로 소개된다.

- *"클로드 코드 팀에선 코드의 약 90%를 AI가 씁니다. 이 팀에서 일하는 에디 오스만이 가 직접 쓴 글에 나오는 얘기입니다."*(00:00~00:06)[=Addy Osmani]
- 조언으로 명시된 것: *"이런 검사를 할 때 주문을 보관하는 데이터베이스는 가급적 진짜를 쓰라는 게 오스만의 조언입니다."*(03:02~03:06) · 린터와 빌드부터(*"오스만이는 이런 검사부터 켜라고 합니다."*(02:15~02:17)) · *"오스만도 대부분의 앱에 이 정도까진 필요하진 않다고 합니다."*(06:54~06:58)(TLA+)
- 목적: *"오스만이는 이렇게 스스로 검사하고 고칠 수 있어야 클로드를 수십 개씩 동시에 돌릴 수 있다고 설명합니다."*(08:41~08:44) → [[agent-runnable-tests]](신규) · [[property-based-testing]](신규)
- 첫 요청 순서(*"오스만이 클로드 코드에 건넬 요청을 정리해뒀습니다."*(07:03~07:08)): 사용자가 하는 중요한 일 목록 → 사람이 읽고 추림 → 브라우저 테스트 도구 · 첫 과제는 결제 → 실패하면 테스트와 앱 중 무엇이 틀렸는지 먼저 묻기 → 훅.

10-30의 *software factory is harnessing loops at scale* 정의와 11-13 · 11-18의 모델 선택 가이드에 이어, 이번엔 **루프가 혼자 돌 수 있게 하는 테스트** 쪽이다. ⚠️ 원문 X 글은 열지 않았다.

## 2026-12-22 — X 글 *How I use Claude Code to build apps*: 스노보드 게임으로 본 작업 방식 ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- 소개: *"만든 사람은 엔트로픽에서 일하는 에디 오스만입니다. 자기 방법을 글로 공개했습니다."*(00:08~00:13)[=Anthropic · Addy Osmani] — 위의 소속 근거(본인 발화 *at Anthropic*)와 같은 방향이다.
- 딱 하나의 조언: *"딱 하나만 가져간다면 이거라고 그가 콕 집은 조언입니다. 클로드가 직접 쓸 수 있게 앱을 만들어라."*(01:41~01:47) → [[agent-drivable-app]](신규)
- 세 줄 정리: *"하나, 일을 크게 맡기기. 둘, 스스로 확인할 방법을 주기. 셋, 막히면 빠진 걸 채워주기."*(08:24~08:32)
- 검토자에게 주는 정보: *"곁가지 일이면 전부 알려줍니다. 검토라면 거의 안 알려줍니다."*(05:42~05:47) *"왜 맞는지 설명을 들으면 믿어버니까요."*(05:48~05:50)[=믿어버리니까요]
- 끼어들 때의 질문: *"클로드에게 뭐가 부족했지? 그리고 다음번엔 그걸 먼저 줍니다."*(08:19~08:22)

11-13 소스가 *어느 모델을 쓸지* 였다면 이번은 *모델에게 무엇을 줄지* 다. ⚠️ 원문 X 글은 위키 미열람.

## 2026-12-26 — *Getting the most out of Opus 5.6*: 순서 대신 합격 기준 ([[tech-bridge-addy-osmani-getting-the-most-out-of-opus-5-6]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 claude.dev 글(2026-12-21)이고, 숫자는 원문을 열어 대조했다. ⚠️ 벤더의 자기 비교다.

- 이번 글은 [[claude-opus-5-6|Opus 5.6]](신규)을 쓰는 법이다. 핵심 해석은 *"순서를 정해줬다면 이런 일이 없었을 거라고 봅니다."*(01:07~01:11) — 사람이 떠올린 순서 안에 갇혔을 것이라는 뜻이다.
- 12-22 편의 *스스로 확인할 방법을 주기* 와 같은 조언에, 이번에는 **확인을 멈추게 하는 법** 이 붙었다. → [[layered-verification-every-loop]]

## 2026-12-28 — X 글 *How to hand Claude Code bigger work*: 내가 없어도 되려면 ([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 X 글이고 위키는 열지 않았다. 데모 프로젝트의 결과다.

- 일을 맡긴 뒤의 질문이 중심이다: *"다음 주엔 내가 없어도 이 일을 하려면 뭐가 더 필요해?"*(00:27~00:29)
- 열두 가지 중 하나만 고른다면 앱을 켜고 확인하는 법을 가르치는 것이다. → [[agent-verification-skill]]
- 데모의 숫자: 신고 12건 중 11건의 원인은 두 가지, 파일 생성은 3.2초에서 약 40밀리초.
- 한계도 함께 보인다. 한 건은 설명하지 못했고, 빨라진 파일은 원래의 버그를 그대로 간직했다. → [[verifiable-goals]]

## 2026-12-31 — 데스크톱 앱 기기 검사의 사과문 ([[tech-bridge-anthropic-claude-desktop-device-check-apology]])

한국어 해설(시각만 붙은 인용은 ko-orig, `도움말` 표시는 Anthropic 지원 문서 원문). ⚠️ 수집 범위는 회사의 설명이다.

이번에는 사용법이 아니라 사과다. ⚠️ 원문 X 글은 열지 않아 모두 해설의 전달이다.

- 필요한 범위보다 많은 정보를 볼 수 있게 코드를 만들었다고 인정했다.
- 정보가 어떻게 쓰이는지 알아내려고 사용자가 *"별도 프로그램까지 구해야 하는 건 잘못됐다고 했습니다."*(07:26~07:29)
- 책임의 자리: *"앱에 어떤 기능을 넣을지는 사람이 결정한다고 했습니다."*(07:31~07:33) 이 페이지 첫 절의 *I'm still on the hook* 과 같은 방향이다. → [[named-human-accountability]]
