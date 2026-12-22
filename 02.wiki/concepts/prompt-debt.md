---
title: "프롬프트 부채 (Prompt Debt) — 옛 모델용 주문이 새 모델의 비용과 성능을 깎는다"
type: concept
category: pattern
tags: [prompt-engineering, prompt-debt, prompt-audit, model-upgrade, cost, claude-code, claude-md, anthropic, harness-pruning]
aliases: [prompt debt, 프롬프트 부채, 프롬프트 빚, prompt audit, prompt-audit, /claude-api prompt-audit, 옛날 프롬프트, legacy prompt instructions]
related: [harness-pruning, prompt-caching, skill-evals, climbable-eval, model-mixing-economics, tools-and-context-over-harness, agent-harness-design, reasoning-effort-levels, human-loop-roles-relocation]
first-seen: tech-bridge-lance-martin-old-prompts-make-claude-worse
sources: [tech-bridge-lance-martin-old-prompts-make-claude-worse, tech-bridge-chase-ai-fable-5-2-prompting-rules, tech-bridge-lydia-hallie-rethinking-claude-code-best-practices, tech-bridge-fable-5-2-start-with-opus, tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses]
created: 2026-11-09
updated: 2026-12-22
---

# 프롬프트 부채 (Prompt Debt)

**옛 모델의 약점을 메우려고 넣은 프롬프트 문장이 모델이 바뀐 뒤에도 남아, 새 모델의 비용을 올리고 성능을 깎는 현상.** [[tech-bridge-lance-martin-old-prompts-make-claude-worse]]에서 해설자가 [[lance-martin|Lance Martin]]([[anthropic|Anthropic]])의 말로 전한다:

> *"렌스마틴은 프롬프트에도 코드처럼 빚이 쌓인다고 말합니다."*(00:59~01:01)

> ⚠️ **소스 하나, 벤더 자기 실험의 2차 전달.** 이름 *prompt debt*는 위키가 붙인 것이다(해설은 *프롬프트에도 빚이 쌓인다*). 수치는 Anthropic이 자사 명령으로 잰 것을 해설자가 옮겼고, 원 발표 · 블로그는 열지 않았다.

## 빚의 종류 (해설이 든 예)

| 유형 | 예 | 해설이 전한 결과 |
|---|---|---|
| 과잉 지시 | *단계별로 생각해라 · 두 번 확인해라 · 최대한 꼼꼼하게* | 문자 그대로 따르느라 토큰을 더 씀. *두 번 검증* 한 줄 → 티켓당 비용 +48%, 정확도 그대로. 같은 주문 조회를 환불마다 두 번 |
| 모순된 규칙 | 몇 달 간격으로 붙은 *정책에 맞으면 환불* + *에스컬레이션 없이 환불 금지* | 새 모델이 환불 4건을 붙잡고 확인만 요청. 정확도 약 9점 하락 |
| 낡은 설정 | 옛날 생각(thinking) 설정 | API가 요청을 전부 거절 |
| 손수 만든 스캐폴드 | 직접 짠 스크래치패드 | 내장 생각과 충돌 → 티켓 3건에서 도구 호출을 생각 속에만 쓰고 실행 안 함 |

공통 원인: *"지금 모델은 언제 생각할지 스스로 고르고 알아서 검증합니다."*(01:08~01:10)

## 갚는 방법 — audit

- [[claude-code|Claude Code]]의 `/claude-api prompt-audit`(설명란 표기)가 스킬 · CLAUDE.md · 프롬프트 · 도구 설명을 훑어 이런 패턴을 지운다.
- 해설 수치: Opus 4.8 → 5.5 교체만으로 비용 약 18% ↓, auditor 한 번에 9% 더 ↓, 정확도 약 2%p ↑. 한 개발자는 자기 Claude Code 설정에서 약 70곳을 찾았다.
- ⚠️ 지운 뒤 나빠지지 않았는지는 **평가로** 본다 — 같은 영상이 [[climbable-eval]](학습/시험 분할)을 바로 뒤에 놓는다.

## 위키 안의 연결

- [[harness-pruning]] — *하네스의 가정은 낡는다*를 하네스 · 서브에이전트 단위로 다룬 페이지. 프롬프트 부채는 **같은 논리의 문장 단위 판**이고, 지울 곳을 찾는 도구(audit)까지 갖춘 첫 소스다.
- [[prompt-caching]] — 시스템 프롬프트의 타임스탬프 하나도 일종의 부채다(캐시를 깬다). 같은 영상 3절.
- [[skill-evals]] — 스킬 문서도 audit 대상에 들어간다.

## 미해결

- audit가 *무엇을* 패턴으로 보는지(규칙 목록인지 모델 판단인지), 오탐으로 필요한 지시까지 지울 위험.
- 48% · 9점 · 18% + 9%의 표본 크기와 과제. 고객센터 시뮬레이션 하나로 보인다.

## References

- [[tech-bridge-lance-martin-old-prompts-make-claude-worse]] (1절 · 2절) — first-seen
- [[lance-martin]] · [[anthropic]] · [[claude-code]]
- 관련: [[harness-pruning]] · [[prompt-caching]] · [[climbable-eval]] · [[skill-evals]]

## 두 번째 소스 — 이유가 모델 성질로 바뀐다 (2026-11-12 · [[tech-bridge-chase-ai-fable-5-2-prompting-rules]])

[[chase-ai|Chase AI]]의 Fable 5.2 프롬프트 규칙 10가지 중 넷째 — 화자가 *"arguably the most important"*(04:06) 라고 부른다.

- *"You need to go back and take a hard look at your current claw.md files and your instructions because chances are they are not built for Fable 5.2."*(04:09~04:19)[=CLAUDE.md] Boris의 *"Delete all your claw.md files or even delete your skills."*(04:24~04:26)를 같은 맥락으로 든다([[boris-cherny]] 추정, 성 미발화).
- ⭐ 이유가 이 페이지의 첫 소스와 다르다: Lance Martin 편은 *옛 지시가 토큰 · 정확도를 깎는다* 를 실험 수치로 보였고, 이 소스는 **새 모델이 규칙을 *거의 글자 그대로* 따른다** 는 성질로 설명한다 — *"Fable 5.2 very diligently follows whatever rules you give it almost to a T."*(04:42~04:48)
- 지울 것(화자): 꼭 필요하지 않은 엄격한 지침, 엄격한 스타일 규칙, **서브에이전트 위임 규칙**(규칙 8 — 그대로 따르느라 *"you are going to rip through your usage"*(08:26~08:28)).
- 위키의 관찰: 같은 영상이 새 지시도 *더하라* 고 한다(증명하라 · 끝까지 하라 · 코드의 주인 · 중간 보고). 이것들은 5.2의 약점을 메우는 지시라서, 이 페이지의 정의대로라면 **다음 모델의 프롬프트 부채 후보** 다.

## 2026-11-13 — Claude Code 팀의 CLAUDE.md 정리 기준 ([[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]])

세 번째 소스. [[lydia-hallie|Lydia Hallie]] 발표 해설: [[claude-opus-5-5|Opus 5.5]]가 의도와 코드베이스를 더 잘 이해하니 지시문도 달라져야 한다 — CLAUDE.md에 *깊이 생각해라 · 끝날 때까지 계속해라 · 중요 · 반드시 인증 헬퍼를 써라* 같은 줄이 남아 있지 않나. 공식 문서: *"강조를 쌓으면 클로드가 그 규칙을 과하게 적용한다고요."*(02:12~02:14)

- ⭐ 기준: *"클로드가 저장소를 읽어서 알 수 없는 것만 적으라는 겁니다."*(02:18~02:20) 스택 · 볼 곳은 코드에 있으니 지우고, 코드에 드러나지 않는 사실(레거시 폴더를 아직 모바일 앱이 쓴다)은 남긴다.
- 모델에 맞춰 CLAUDE.md · 스킬의 지시를 찾아 수정안을 내는 명령어가 있다고 한다 — ⚠️ 이름은 ASR이 *닥터 프롬프트 오* 로 적어 판독하지 못했다.
- 11-09 Lance Martin(옛 주문이 비용을 키운다) · 11-12 Chase AI(Fable 5.2는 규칙을 글자 그대로 따른다)에 이어 **도구를 만드는 팀이 같은 정리를 권한다.**

## 2026-11-18 — 처방이 문장 수준으로 내려온다: never · 메모 · go ([[tech-bridge-fable-5-2-start-with-opus]])

Fable 5.2 종합 해설(⚠️ 공식 프롬프트 문서의 해설 전달). 빚이 되는 이유: *"페이블은 지시를 아주 꼼꼼하게 따르기 때문입니다. 예를 들어 네버가 들어간 지시는 예외 없는 절대 규칙으로 받아들입니다."*(05:58~06:04)

- **금지를 승인 절차로 바꿔 쓴다** — *파일을 절대 지우지 마라* 대신 *지우기 전에 승인을 받아라*.
- **쌓인 메모도 빚이다** — 예전 세션의 *절대 재시도하지 마라* 같은 지시를 계속 따른다. *"필요 없어진 메모는 지우고 승인 없이 해도 되는 단계는 하나하나 이름을 적어 주라고 합니다."*(06:19~06:23)
- **승인의 말도 범위를 적는다** — *go* 한마디 대신 무엇을 허락하는지.
- **넓게 쓴 승인 규칙은 과잉 보류를 낳는다** — *대화 밖 사람에게 메시지 보내기* 를 승인 대상으로 적자 *"그러자 모델은 동료와 다른 팀에 보내는 일상적인 요청까지 절반쯤은 보류했습니다."*(06:39~06:43)

위 표의 *모순된 규칙* (환불을 붙잡고 확인만 요청)과 같은 모양의 실패다 — 규칙이 틀려서가 아니라 **모델이 규칙을 글자 그대로 넓게 지켜서** 일이 멈춘다. 빚의 범위가 시스템 프롬프트 · CLAUDE.md에서 **에이전트가 스스로 쌓은 메모** 로 넓어진 것이 이 편의 새 조각이다.

## 2026-12-22 — Anthropic 공식 글 *Unhobbling agent harnesses*: 문장에서 하네스 구조로 ([[tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses]])

한국어 해설(내레이션 전달 + [[nate-herk|Nate Herk]] 영상의 영어 원음 발췌 여덟 곳, 무캡션 구간 없음). 원문은 Anthropic 블로그 2026-12-08 글(설명란 표기, 위키 미열람).

- 줄기: *"그런데 앤트로픽 블로그의 새 글은 이 덧댐 상당수가 이제 오히려 클로드를 묶는다고 말합니다."*(00:57~01:01)
- **버릴 습관 여섯과 수치**(고객 상담 벤치마크, 내레이션이 옮긴 대로):

| 습관 | 실험 | 결과 |
|---|---|---|
| 두 번 확인해 | 환불 · 이관마다 주문을 한 번 더 조회 | 성능 그대로, 티켓당 비용 +23% |
| 단계마다 검토 | 도구 호출마다 검토 모델 | 정확도 그대로, 1.82 → 3.4x센트(+89%) |
| 푸는 방법 지정 | Claude Code 시스템 프롬프트 80% 넘게 삭제 | 코딩 평가 점수 눈에 띄는 하락 없음 |
| 서브에이전트 강제 | 사실 확인을 전문가 에이전트에 강제 위임 | 쓸 수 있게만 둔 경우보다 비용 +55% |
| 예산 숨기기 · 너무 작게 | 티켓 12개 근무에 6,000 토큰 카운트다운 | 마지막 다섯 티켓 해결률 41%(4만 토큰에서는 100%) |
| 대문자 강조 | *특히 조심해서 처리해라* 한 줄 | 환불 이력 재조회, 비용 +11% |

- **갚는 방법 — 점검 명령**: *"클로드 코드를 업데이트하고 닥터 프롬프트 오디트를 실행하면 됩니다."*(06:13~06:17) ⚠️ 명령 이름 판독 미정(더빙 *Dr. Prompt Audit*). 위 *갚는 방법* 의 `/claude-api prompt-audit` 과 같은 것인지 확인하지 못했다. Anthropic의 점검 실험: *"티켓당 비용은 평균 23% 줄었고 정확도는 조금 올랐습니다."*(07:20~07:23) — *"직접 심은 패턴이라 참고용으로 도라는 단서도 달았습니다."*(07:25~07:27)[=보라는]
- 한 사용자의 점검 결과(Nate Herk 원음): *"But what it did find is that I force sub agents. So the 55% pattern from the article, three skills always split their work across sub agents. Instead of letting Claude decide."*(06:38~06:47)<!--k--> 내레이션: *"500자가 넘는 스킬 설명이 서른세 개. 클로드 엠디에 쌓인 한 줄짜리 교훈이 100개. 매 세션 전부 불러옵니다."*(06:51~06:57)[=CLAUDE.md]
- **남길 것 셋**: *"첫째, 목표와 그 이유."*(09:35~09:37) *"둘째, 다 됐는지 판단할 완료 기준."*(09:38) *"셋째, 진짜 시간과 토큰 한도."*(09:41)

위 표의 11-09 수치(*두 번 검증* 한 줄 → 티켓당 +48%)와 이 편의 *한 번 더 조회* +23%는 다르다 — 같은 실험의 다른 조건인지 다른 실험인지는 캡션으로 알 수 없어 둘 다 둔다. 이 편이 더한 것은 **빚이 문장에만 있지 않다** 는 점이다: 중간 검토 단계 · 서브에이전트 강제 · 숨긴 예산도 옛 모델용 구조다. ⚠️ 모두 벤더 자기 실험의 2차 전달이다.
