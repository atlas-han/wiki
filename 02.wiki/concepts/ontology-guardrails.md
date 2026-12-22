---
title: "온톨로지 가드레일 (Ontology as Guardrails) — 도구 호출 앞뒤의 논리 검사를 합의한 용어 위에 세운다"
type: concept
category: pattern
tags: [agents, guardrails, ontology, neuro-symbolic-ai, tool-call-validation, knowledge-graph, pydantic, shacl, sparql, swrl, prov-o, agent-loop]
aliases: [Ontologies as Guardrails, 온톨로지 가드레일, 뉴로 심볼릭 가드레일, neuro-symbolic guardrails, 안쪽은 확률 바깥쪽은 논리]
related: [hook-enforced-workflow, just-in-time-ontology, deterministic-agent-pipeline]
first-seen: tech-bridge-frank-coyle-ontologies-as-guardrails
sources: [tech-bridge-frank-coyle-ontologies-as-guardrails]
created: 2026-12-22
updated: 2026-12-22
---

# 온톨로지 가드레일 (Ontology as Guardrails)

에이전트 루프의 **도구 호출 앞뒤** 에 논리 검사를 세우고, 그 검사의 기준을 **여럿이 합의한 용어** 에서 출발해 쌓는 방식. [[frank-coyle|Frank Coyle]]의 [[ai-engineer|AI Engineer]] 발표 *Ontologies as Guardrails for Agents* 가 한국어 해설 [[tech-bridge-frank-coyle-ontologies-as-guardrails]]로 들어왔다. 이름은 발표 제목에서 왔다.

> ⚠️ **해설 전달이다.** 아래 인용은 전부 ko-orig 캡션(한국어 내레이션)이다. 발표 원음은 캡션에 없고(발췌 자리 일곱 곳 약 2분 52초 — 영상의 29% 무캡션), 위키는 원본 발표(`438fSpJ-FjE`)를 열지 않았다.

## 소스에 있는 것

- **출발점**: *"코드는 뇌가 시킨 대로만 움직입니다. 문제는 그 지시가 우리 업무 규칙에 맞는지를 이 안에 누구도 보지 않는다는 겁니다."*(03:24~03:30)
- **뉴로 심볼릭**: *"이 둘을 합친 것이 뉴로 심볼릭 AI입니다. 에이전트가 제안하고 온톨로지가 허락합니다."*(00:49~00:53) 온톨로지는 *"여럿이 합의한 개념을 형식에 맞춰 적은 명세입니다."*(00:43~00:45)
- **자리 두 곳**: *"LLM이 도구를 부르겠다고 하면 실행하기 전에 한 번, 호출의 모양이 맞는지 보는 입력 검사입니다."*(03:55~03:58) *"도구가 돌고 난 뒤에 또 한 번. 이번에는 결과가 우리 업무에서 말이 되는지를 보는 출력 검사입니다."*(04:01~04:04) — [[claude-code|Claude Code]]는 이 자리를 훅으로 열어 둔다 → [[hook-enforced-workflow]]
- **먼저 말의 뜻**: *"웃자고 한 얘기지만 요점은 온톨로지를 세우려면 먼저 말의 뜻을 정하고 모두가 거기에 합의해야 한다는 겁니다."*(05:36~05:41) (핫도그는 샌드위치인가)
- **사다리 네 칸**: 택소노미(합의한 용어집) → 온톨로지(계층 · 속성, 추론) → 지식 그래프(실제 사실) → 가드레일. *"규칙은 맨 나중에 얻는 겁니다."*(06:06~06:08)
- **빌려 쓰기**: *"코일의 조언은 처음부터 만들지 말라는 겁니다."*(06:12~06:14) — schema.org · FOAF · SKOS.
- **추론은 거절이 아니다**: *"이 단계는 추론만 할 뿐 틀린 데이터를 거절하지 않습니다."*(07:28~07:30)
- **네 검사**(환불 에이전트 예시)

| 도구 | 시점 | 예시에서 막는 것 |
|---|---|---|
| Pydantic | 도구 실행 전, 호출의 모양 | 주문 번호 형식 · 금액 500 초과 · 허용되지 않은 사유 — 오류 세 개 |
| SHACL | 데이터 쓰기 전, 데이터의 모양 | 주문 없는 환불 기록 · 허용되지 않은 사유 — 위반 두 건 |
| SPARQL | 답하기 전, 그래프에 묻기 | 주문자 불일치(라지 대 아나) |
| SWRL | 정책 결정 | 규칙에서 나오지 않는 자동 승인 → 사람에게 |

- **기록**: PROV-O로 누가 어떤 정책으로 처리했는지 남긴다 — *"감사 담당자가 환불 7번은 누가 승인했냐고 물으면 어느 실행에서 어떤 정책으로 누구를 대신해 처리했는지 답할 수 있습니다."*(09:10~09:17)

## 위키의 읽기

- [[deterministic-agent-pipeline]]은 계획을 결정론 골격이 쥐고 LLM을 노드에 가둔다. 이 패턴은 루프를 LLM에게 두고 **호출과 결과만** 논리로 거른다 — 통제의 단위가 다르다.
- [[just-in-time-ontology]]와는 *큰 온톨로지를 미리 짓지 말라* 는 데서 만나고, 출발점(기존 어휘를 빌린다 대 결정이 필요할 때 세운다)에서 갈린다.
- 표의 검사들은 [[hook-enforced-workflow]]의 *강제* 를 무엇으로 채울지에 대한 한 가지 답이다.

## ⚠️ 유보

- 시연 수준의 예시다. 실제 운영 · 비용 · 지연은 소스에 없다.
- SHACL은 ASR *체크* · 더빙 *Check* 를 tags 표기로 판독한 것이다.

## References

- [[tech-bridge-frank-coyle-ontologies-as-guardrails]] · [[frank-coyle]] · [[hook-enforced-workflow]] · [[just-in-time-ontology]] · [[deterministic-agent-pipeline]]
