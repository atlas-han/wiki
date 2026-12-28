---
title: Hook-Enforced Workflow
type: concept
category: pattern
tags: [hooks, harness, enforcement, agent-skills]
related: [agent-skills, agent-harness-design, hard-vs-soft-enforcement, self-harness, no-silent-write, deny-and-continue, human-loop-roles-relocation, ontology-guardrails, agent-runnable-tests, review-loop-termination]
first-seen: tech-bridge-graft-code-knowledge-graph
sources: [tech-bridge-graft-code-knowledge-graph, tech-bridge-skill-engineering-dark-arts, tech-bridge-rails-harness-engineering, tech-bridge-cooking-with-codex, tech-bridge-ai-labs-claude-code-verification-review-loop, tech-bridge-lydia-hallie-rethinking-claude-code-best-practices, tech-bridge-frank-coyle-ontologies-as-guardrails, tech-bridge-lydia-hallie-best-practices-blog-login-example, tech-bridge-addy-osmani-testing-for-coding-agents, tech-bridge-addy-osmani-hand-claude-code-bigger-work]
created: 2026-09-15
updated: 2026-12-28
---

# Hook-Enforced Workflow

**스킬은 에이전트에게 무엇을 할지 *알려 준다*. 훅은 하지 않을 선택지를 *없앤다*.**

[[tech-bridge-graft-code-knowledge-graph]]에서 [[graft]]의 `init`은 프로젝트에 **스킬 하나 + 훅 셋**을 함께 설치한다.

| 훅 | 시점 | 하는 일 |
|---|---|---|
| 세션 시작 | 세션이 열릴 때 | 모델에게 **인덱스 사용 지침** 주입 |
| 프롬프트 | 메시지를 보낼 때마다 | 단어를 인덱스와 맞춰 **최대 3개 위치 첨부** |
| 편집 후 | 파일이 수정된 뒤 | **인덱스 갱신** → [[incremental-index-freshness]] |

화자의 표현이 이 패턴의 정의다 — ***"이 훅들이 에이전트가 [그] 워크플로를 따르도록 강제합니다."***

## 왜 스킬만으로는 부족한가

스킬·플레이북·`CLAUDE.md`는 전부 **컨텍스트에 놓이는 지시**다. 모델은 그것을 **무시할 수 있고**, 컨텍스트가 길어지면 **잊는다**([[context-resets-and-compaction]]). 훅은 **하네스가 실행하는 코드**라서 모델의 협조에 의존하지 않는다.

이 위키의 [[hard-vs-soft-enforcement]]가 **정책 층**에서 세운 구분 — 규칙을 말해 두는 것과 통과하지 못하게 막는 것 — 이 **하네스 층에서 그대로 반복된다.**

## 세 훅의 성격이 다르다

- **세션 시작·편집 후**는 **불변식 유지**다(지침이 늘 있고, 인덱스가 늘 최신이다).
- **프롬프트 훅은 조달이다** — 그리고 **낭비를 감수하는 쪽**이다. 에이전트가 필요로 했든 아니든 붙인다 → [[push-vs-pull-context-retrieval]].

> ⚠️ 훅이 강제하는 만큼 **틀렸을 때도 강제한다.** 프롬프트 훅이 엉뚱한 위치를 붙였을 때 무슨 일이 생기는지 **소스는 말하지 않는다.** 매 메시지에 자동으로 내용을 주입하는 구조가 [[prompt-injection]]·[[lethal-trifecta]] 관점에서 어떤 표면을 여는지도 **논의되지 않는다.**

## References

- [[tech-bridge-graft-code-knowledge-graph]] · [[graft]] · [[agent-skills]] · [[hard-vs-soft-enforcement]]

## Pre 대 Post, 그리고 ignore 규칙 — 배포되는 훅 (2026-09-28 · [[tech-bridge-skill-engineering-dark-arts]])

[[impeccable|Impeccable]]도 [[graft]]처럼 **스킬 + 훅**을 함께 배포한다 — 설치 시 Claude Code·Cursor·Codex·GitHub Copilot에 **디자인 린트 훅**이 들어가고 *"It's a guardrail that fires on every edit"*(30:36~30:55). 동기는 이 페이지의 첫 문장 그대로다: 하나로 묶인 스킬을 하네스가 *"forget to simply call (…) when you don't explicitly mention it"*(30:00~30:06). *"passive guardrails beat a command no one remembers to run"*(32:18~32:21).

새로 더해지는 것 셋:

| 항목 | 내용 |
|---|---|
| **Pre 대 Post는 모델 강도의 함수** | 기본은 PostToolUse — 위반을 알리면 *"The model just course corrects and fixes itself"*(33:43~33:50). 그러나 *"slightly weaker models like composer and cursor"* 는 지시를 잘 안 따라 **PreToolUse로 쓰기 자체를 막았다** — *"a much more heavy-handed approach, but we needed to do that for certain models and certain har[ness]es"*(31:09~31:56) |
| **하네스마다 문법·동작이 다르다** | *"the hook syntax for codex and clot[Claude] code is not the same (…) the behavior is not the same"*(31:02~31:09) → [[cross-harness-skill-compilation]] |
| **ignore 규칙이 필수** | *"oftentimes these hooks have false positives as well and you want a way to configure those hooks. Um, otherwise gets really annoying very quickly"*(34:01~34:10). Impeccable은 파일 단위부터 CSS 규칙 안까지 여러 수준의 ignore를 준다(34:13~34:21) |

이 페이지의 기존 경고(*"훅이 강제하는 만큼 틀렸을 때도 강제한다"*)에 대한 **실무 처방이 처음 나왔다** — 오탐을 전제하고 사용자가 끌 수 있게 하라. 다만 PreToolUse 차단의 오탐은 **쓰기 자체를 막으므로** 비용이 더 크다는 점은 소스가 따로 말하지 않는다. ⚠️ **훅까지 설치하는 스킬**의 신뢰·업데이트 경로도 논의되지 않는다(화자는 자체 설치기가 *"the hooks in the right part of the system"* 에 넣는다고만 한다, 1:03:56~1:04:02).

## Stop 훅과 쓰기 차단 훅 + 거부 사유 — Rails 사례 (2026-10-09 · [[tech-bridge-rails-harness-engineering]])

[[joel-quenneville|Joël Quenneville]]의 두 훅(⚠️ 코드는 슬라이드에만, 자막은 구조 설명):

| 훅 | 시점 | 하는 일 |
|---|---|---|
| **Stop** | Claude가 에이전틱 루프를 빠져나가려 할 때 | RuboCop 실행, 실패면 *"you're not allowed to exit. You must run again."* (11:22~11:44) |
| **새 파일 쓰기** | 파일을 새로 쓰려 할 때 | Ruby 스크립트가 `db/migrate` 쓰기를 차단하고 거부 사유 *"Instead of writing here, I want you to run the generator."* (14:17~14:45) |

두 번째 훅이 이 페이지에 새로 더하는 것은 **거부 사유의 설계**다 — *"agents have a goal. (…) you block them, they're going to try to find a way to hack around it. (…) by giving it an error message and making its easy path the right thing to do"*(14:48~15:02). *막는 것* 만으로는 우회를 부르고, **옳은 대안을 쉬운 길로 제시**해야 한다. → [[deny-and-continue]] · [[reward-hacking]]. 화자는 훅 문법이 하네스마다 다르고 자주 바뀐다며 *"the idea"* 를 강조한다(11:05~11:14).

## 하네스 제작사의 권고 — 자율이 길수록 훅이 가드레일 (2026-10-11 · [[tech-bridge-cooking-with-codex]])

[[codex|Codex]]의 hooks: *"in your config.toml file uh in your codeex home directory"*(47:44~47:49), *"deterministic behavior at specific checkpoints"*(47:50~47:55). [[charlie-guo|Charlie Guo]]가 든 용도(48:00~48:50): 대화를 로깅 엔진으로 · 입출력 스캔 · 프롬프트에 API 키가 붙었는지 · 호출할 도구가 승인 목록에 있는지 · **턴이 끝날 때 맞춤 검증**.

- 이 페이지의 *"스킬은 알려 주고 훅은 선택지를 없앤다"* 와 같은 선: AGENTS.md로 린터를 시키면 *"it's really good about doing that, but if there are things that are a little bit more sophisticated (…) you can use hooks"*(48:43~48:51).
- [[gabriel-chua|Gabriel Chua]]: 매 턴 끝 정리 스크립트 — *"some of these housekeeping that maybe you want a language model to do you can run it deterministically with a hook"*(49:42~49:48). ⭐ *"you're giving the agent more autonomy it's going to work (…) longer and longer without your supervision (…) hooks become useful in getting the guardrail."*(49:52~50:01)

> ⚠️ ko: *"approved white list"* → **"백인들이 승인한"**(48:24~48:26), *"housekeeping … you want a language model to do"* → **"모델에게 맡기고 싶지 않아요"**(49:44, 부정 삽입).

## 완료 차단 훅과 코드 읽기 차단 훅 — 터미널 우회까지 (2026-11-02 · [[tech-bridge-ai-labs-claude-code-verification-review-loop]])

[[ai-labs|AI Labs]](설명란 근거)가 Claude에게 만들게 한 훅 둘:

- **완료 차단**: *"a hook that makes sure agent doesn't mark the task as done until the evals have passed."*(03:50~03:56) review-loop 안에서도 builder 중 *"stops the main agent from calling the feature done too early"*(07:49~07:53). 10-09 Rails 사례의 Stop 훅과 같은 자리.
- **읽기 차단**: first-time user 에이전트가 앱 코드를 못 읽게 — *"The agent would normally get around that block with terminal commands. So, the hook stops it from reading the code that way, too."*(12:37~12:42) 파일 읽기 도구만 막으면 셸로 우회한다는 관찰(발표자 진술)이 **도구 단위가 아니라 행동 단위로 막아야 한다**는 근거가 된다. → [[code-blind-first-user-test]]

## 2026-11-13 — 프롬프트는 보장이 아니다 · exit 2 ([[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]])

[[lydia-hallie|Lydia Hallie]] 발표 해설은 *확인* 의 일을 프롬프트와 훅으로 나눈다. 완료 기준 · 작업별 테스트 · 실제 출력 요구는 프롬프트로 쉽게 하지만 *"하지만 프롬프트는 보정이 아니죠."*(06:32~06:34)[=보장] 반드시 돌아야 하는 검사는 훅으로 — 파일을 고칠 때마다 린트, 작업을 완료로 표시할 때마다 그 부분의 테스트, Claude가 멈추려 할 때 전체 테스트.

- ⭐ **함정**: *"종류 코드가 1이면 작업은 그냥 완료 처리됩니다. 2를 돌려 줘야 클로드가 돌아가서 고칩니다."*(07:05~07:09)[=종료 코드] — 검사가 실패해도 exit 1이면 되먹임이 걸리지 않는다. ⚠️ 해설자 요약이고 위키는 hooks 문서를 열지 않았다. 앞뒤 발표 원음(06:45~07:05)은 무캡션.
- 여러 세션을 띄울 때의 보장은 CI로 올라간다 — 세션 설정과 무관하게 모든 PR에 같은 검사가 돈다 → [[human-loop-roles-relocation]].

## 2026-12-22 — 훅은 가드레일이 들어갈 자리: Frank Coyle의 온톨로지 가드레일 ([[tech-bridge-frank-coyle-ontologies-as-guardrails]])

한국어 해설(내레이션 전달, 발표 원음은 캡션에 0 — 발췌 자리 일곱 곳 약 2분 52초, 영상의 29% 무캡션).

- 자리 두 곳: *"LLM이 도구를 부르겠다고 하면 실행하기 전에 한 번, 호출의 모양이 맞는지 보는 입력 검사입니다."*(03:55~03:58) *"도구가 돌고 난 뒤에 또 한 번. 이번에는 결과가 우리 업무에서 말이 되는지를 보는 출력 검사입니다."*(04:01~04:04)
- *"클로드 코드는 이 자리를 훅이라는 이름으로 열어 둡니다."*(04:23~04:25)[=Claude Code] *"프롬프트가 제출될 때 도구를 쓰기 직전과 직후에 이벤트가 나고 거기에 내 검사 코드를 걸 수 있습니다."*(04:25~04:32)
- *"다만 코일은 이 목록이 자주 바뀌니 조심하라고 덧붙였습니다."*(04:36~04:39)

이 편은 훅을 **어디에** 거는지보다 **무엇을 기준으로** 검사할지에 무게를 둔다 — 답은 합의한 용어에서 쌓은 온톨로지와 Pydantic · SHACL · SPARQL · SWRL 검사다 → [[ontology-guardrails]]. ⚠️ 이벤트 목록은 내레이션의 요약이고 위키는 Hooks 문서를 열지 않았다.

## 2026-12-22 — Stop 훅의 exit 1 vs 2, 그리고 세 번에서 멈추기 (Lydia Hallie 글 해설, [[tech-bridge-lydia-hallie-best-practices-blog-login-example]])

한국어 해설(내레이션 전달, 원문 미열람). 11-12 발표 해설의 *exit 2* 를 이 편이 까닭과 상한까지 풀어 준다.

- *"꼭 실행해야 하는 검사라면 클로드가 이를 끝내려는 순간에 맞춰서 검사 프로그램이 자동으로 돌게 할 수 있습니다. 이게 스톱 훅입니다."*(06:17~06:24)
- 왜 1이면 안 되나: *"테스트에 실패하면 흔히 숫자 1로 끝납니다."*(06:28~06:30) *"클로드 코드는 검사 장치 자체에 문제가 생겼다고 보고 그냥 작업을 끝낼 수 있습니다."*(06:32~06:37) — 그래서 *"실패했을 때 훅이 돌려주는 값을 숫자 2로 바꿉니다. 어디서 실패했는지도 오류 메시지가 나가는 통로로 보내줍니다."*(06:43~06:49)
- 상한: *"리디아 팀은 세 번 시도하면 그만두게 해둔다고 합니다."*(07:04~07:06) *"그럼 작업이 끝났다는 표시만 보고는 통과했는지 세 번 다 실패했는지 모르겠죠? 그래서 코드를 합치기 직전에 다시 확인합니다."*(07:06~07:14)
- 훅이 *완료* 를 보증하지 않는다는 점이 새롭다 — 상한에 걸려 멈춘 세션과 통과한 세션이 겉으로 같아 보이므로 CI가 마지막 관문으로 남는다. → [[review-loop-termination]]

## 2026-12-20 — 훅의 빈틈을 벤더 쪽 사람이 적었다: *일부 편집 도구에만* ([[tech-bridge-addy-osmani-testing-for-coding-agents]])

[[claude-code|Claude Code]] 팀 [[addy-osmani|Addy Osmani]]의 X 글 *Testing for coding agents* 의 한국어 해설(내레이션 전달, 글 미열람).

- 왜 훅인가: *"클로드가 읽는 지침 파일에 적습니다. 글로만 써 두면 건너뛸 수도 있으니 자동으로 실행할 장치도 붙입니다. 이 장치를 훅이라고 합니다."*(08:07~08:15)
- 두 가지: *"작업을 마칠 때 검사를 돌리고 허락 없이 테스트를 고치려 하면 막도록 설정하는 거죠."*(08:17~08:21)
- ⭐ **빈틈**: *"다만 이 훅은 일부 편집 도구에만 적용됩니다. 다른 명령으로 테스트 파일을 고칠 수도 있습니다."*(08:21~08:27)
- 메우는 법: *"그래서 코드를 합치기 전에도 자동으로 검사를 돌리고 테스트 파일을 바꾼 부분은 사람이 꼭 검토하도록 합니다."*(08:28~08:32) *"너무 느리다면 평소엔 결제처럼 중요한 것만 돌리고 나머지는 코드를 합치기 전에 확인하면 됩니다."*(08:34~08:38)

11-02 절은 터미널 우회까지 막는 훅을 만들어 이 빈틈을 *조이는* 쪽이었다. 이 글은 훅 하나로 막지 않고 **층을 하나 더** 둔다 — 머지 전 CI와 테스트 파일 변경에 대한 사람의 검토. 11-13 절의 *프롬프트는 보장이 아니다* 에 *훅도 전부는 아니다* 가 덧붙은 셈이다. ⚠️ 어떤 편집 도구에 적용되는지는 캡션에 없고, 문서와 대조하지 않았다.

## 2026-12-28 — Stop 훅이 지시와 부딪칠 때 ([[tech-bridge-addy-osmani-hand-claude-code-bigger-work]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[addy-osmani|Addy Osmani]]의 X 글이고 위키는 열지 않았다. 데모 프로젝트의 결과다.

- 일을 끝내려 할 때마다 시험을 보고, 하나라도 떨어지면 돌아가 고친다(자막 *스터프기*, Stop 훅으로 판독).
- 막다른 길: 사람은 파일 하나만 고치라고 했고 테스트는 옆 파일까지 고쳐야 통과했다. *"결국 클로드 코드가 개입해 반복을 끊었습니다."*(05:47~05:49)
- 훅을 걸기 전에 볼 것: *"내가 내린 지시를 지키면서도 통과할 수 있는지부터 살펴봐야겠죠."*(05:50~05:54) 12-22 절의 *세 번에서 멈추기* 가 왜 필요한지 보여 주는 사례다.
