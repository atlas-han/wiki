---
title: "말 없는 선택 (Silent Tool Choice) — 둘 다 맞는 답을 가진 도구가 겹칠 때 에이전트가 하나를 말없이 고르는 문제와 세 심판"
type: concept
category: pattern
tags: [tool-conflict, connectors, mcp, enterprise-ai, ownership, evals, ci, clarifying-questions, governance, netflix]
aliases: [silent choice, 말 없는 선택, 말없는 선택, 도구 충돌, tool conflict, 세 심판, owner evidence intuition, build the court]
related: [model-context-protocol, least-privilege-connectors, risk-proportional-human-review, action-reversibility, usage-based-tool-pruning, deferred-tool-context, agent-tool-design-practices, just-in-time-ontology, mcp-elicitation]
first-seen: tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts
sources: [tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts]
created: 2026-12-22
updated: 2026-12-22
---

# 말 없는 선택 (Silent Tool Choice)

**같은 질문에 답할 수 있는 도구(커넥터)가 둘 이상이고 둘 다 맞는 답을 가졌을 때, 에이전트가 그중 하나를 이름표 없이 골라 사용자는 다른 답이 있다는 것조차 모르게 되는 문제.** Netflix 사내 AI 엔지니어링을 이끄는 [[utkarsh-shrivastava|Utkarsh Shrivastava]]가 [[ai-engineer|AI Engineer]] Code Summit 발표에서 붙인 이름이다. 위키에는 한국어 해설 [[tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts]](2026-12-01 업로드)로 들어왔다. 페이지 이름의 영어(*silent tool choice*)는 위키가 붙였다 — 내레이션의 말은 *말 없는 선택* 이다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 한국어 내레이션(ko-orig)이고, 발표 원음은 끝 문장 하나만 캡션에 있다. 발췌 자리 다섯 곳(약 2분 31초 — 영상의 25%)이 무캡션이다. 위키는 원본 발표(`CPFzXqnxIfk`)를 열지 않았다.

## 소스에 있는 것

- **장면**: *"넷플릭스 직원이 사내 AI에게 물었습니다. 이 격투기 경기 몇 명이 봤어? 답은 1,240만."*(00:02~00:08) *"몇 주 뒤 같은 질문에는 1,700만 가까이라고 했습니다."*(00:09~00:11) *"그런데 둘 다 맞는 답이었습니다."*(00:12)
- **까닭**: *"처음에는 분석 커넥터만 연결돼 있었고 답은 거기서 나왔습니다."*(01:54~01:56) *"몇 주 뒤에는 생중계 데이터를 커넥터가 하나 더 붙어 있었습니다."*(01:58~02:00) *"에이전트는 둘 중 하나를 골랐을 뿐입니다. 그런데 사용자는 다른 답이 있다는 사실조차 몰랐습니다."*(02:35~02:38)
- **이름**: *"그는 이걸 말 없는 선택이라고 부릅니다."*(02:46~02:47)
- **뿌리**: *"도구를 하나 붙일 때마다 에이전트가 틀리게 고를 길도 하나 넣어 놨다는 겁니다."*(01:39~01:42) — Netflix는 기존 API 위 계층에 MCP를 얹어 *기본 커넥터로 한꺼번에 열었습니다* (→ [[model-context-protocol]]).

### 충돌의 세 경우

1. **같은 단어, 다른 뜻** — *"봤다는 평균일 수도, 최고일 수도 있습니다."*(02:53~02:55) *"이건 회사마다 다른 맥락이라 LLM이 대신 풀어주지 못합니다. 회사가 용어를 정해야 합니다."*(02:56~03:00)
2. **범위가 겹친다** — *"둘째, 범위가 겹칩니다. 두 도구 모두 그 정보 우리한테 있다고 하고"*(03:01~03:03)
3. **주인이 없다** — *"MCP 덕에 정보를 여는 값은 싸졌지만 누구 답이 기준인지는 정한 적이 없습니다."*(03:07~03:11)

### 처방의 순서

- **RBAC(임시 방편)** — 누구냐에 따라 보이는 도구를 줄인다. *"하지만 부서를 넘나드는 질문은 여전히 부딪힙니다."*(04:27~04:29) → [[least-privilege-connectors]]
- **eval과 CI** — *"새 커넥터를 붙일 때, 도구 설명이나 프롬프트를 고칠 때, 모델을 바꿀 때마다 전부 다시 돌립니다."*(05:12~05:17) *"이벨이 없으면 디버깅은 뒷북이 됩니다."*(04:57~04:59)[=eval]
- **세 심판**:
  - 소유자 — *"소유자는 겹친 도구의 주인들을 불러 말뜻을 정하게 합니다."*(07:02~07:04) (슬라이드 예: 생중계 최고 시청자 수 도구를 추가하려 하자 검사가 막아섰다)
  - 증거 — *"증거는 미리 돌려본 문제로 가립니다."*(07:06) 정해 두지 않으면 *"최근에 붙은 도구라서, 설명을 더 잘 써놔서, 아니면 오래 써온 도구라서요."*(06:16~06:19)
  - 직관 — *"직관은 질문이 들어온 그 순간에 판단합니다."*(07:08~07:10) 누가 묻느냐 → 가장 흔한 때 → 확신이 없을 때의 행동 순.
  - *"앞에 둘은 배포 전에 일하고 직관만 실시간으로 일합니다."*(07:12~07:14)
- **나쁜 행동은 하나**: *"이름표 없이 자신있게 답 하나만 내 놓는 것."*(06:22~06:24) 좋은 행동은 *"어느 쪽이냐고 되묻거나 둘 다 주고 그렇다고 밝히는 겁니다."*(06:26~06:28) — *"다만 이건 규칙이 아닙니다. 맥락으로 정할 수 없을 때 쓰는 차선책입니다."*(06:31~06:34)
- **깐깐함은 걸린 것에 비례** — 읽기는 이름표, 되돌릴 수 있는 쓰기는 주인 하나와 기록, *"되돌릴 수 없는 일이라면 멈추고 사람에게 묻습니다."*(07:39~07:41) → [[risk-proportional-human-review]] · [[action-reversibility]]
- **결론**: *"양쪽이 함께 판정 절차를 만들어야 한다는 게 그의 결론입니다."*(10:03~10:07) 원음 끝 문장 *"So to end, don't crown a winner, but build the court."*(10:09~10:13)

## 아직 못 푼 것 (소스가 스스로 적은 한계)

- *"기준이 되는 데이터의 주인일 누구냐고 물으면 의견이 강한 팀도 있지만 한 번도 논의해 본 적 없다는 팀도 있습니다."*(08:23~08:28)
- *"이별도 만능이 아닙니다. 시험해 본 것만 잡아내니까요."*(08:30~08:32)[=eval]
- *"커넥터를 붙이는 일은 잘해 왔지만 걷어내는 일은 아직입니다."*(08:33~08:35) → [[usage-based-tool-pruning]]

## 위키의 읽기

- 위키의 도구 관련 페이지들은 도구가 많을 때의 비용을 **컨텍스트** 와 **선택 정확도** 로 다뤘다([[deferred-tool-context]] · [[agent-tool-design-practices]]). 말 없는 선택은 그 어느 쪽도 아니다 — 에이전트가 **틀리지 않았는데도** 문제가 된다. 고칠 대상이 모델이나 도구 설명이 아니라 **누구의 답이 기준인지 정하는 조직의 절차** 라는 점이 다르다. ⚠️ 이 구분은 위키의 읽기다.
- *crown a winner* (이긴 도구 하나를 정한다) 대신 *build the court* (판정하는 자리를 만든다)는 대비는, 세 심판 중 둘(소유자 · 증거)이 배포 **전** 에 일한다는 설계와 맞물린다 — 충돌을 런타임에 모델이 풀게 두지 않고 배포 파이프라인([[model-swap-acid-test|모델을 바꿀 때마다 다시 돌리는 CI]])으로 당겨 온다.
- 첫 경우(같은 단어, 다른 뜻)는 [[just-in-time-ontology]]와 같은 문제를 다른 처방으로 다룬다 — 그쪽은 결정 시점에 병합하고, 이쪽은 회사가 용어를 미리 정한다.

## ⚠️ 유보

- 한 회사(Netflix)의 사내 플랫폼 경험이고 해설을 거친 2차 전달이다. 세 심판의 구현 방식과 효과 수치는 캡션에 없다.
- 두 답이 무엇을 셌는지(평균 / 최고치)는 설명란과 챕터 제목에 있고, 그 장면을 보여 주는 발표 자리(02:06~02:35)는 무캡션이다.
- Q&A의 *기본 순서를 뒤집은 일* 의 내용(08:46~09:30)은 무캡션이다.

## References

- [[tech-bridge-utkarsh-shrivastava-netflix-tool-conflicts]] · [[utkarsh-shrivastava]] · [[model-context-protocol]] · [[least-privilege-connectors]] · [[risk-proportional-human-review]]
