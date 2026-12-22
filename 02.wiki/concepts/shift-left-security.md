---
title: 시프트 레프트 보안 (Shift-Left Security)
type: concept
category: pattern
tags: [security, sdlc, devsecops, validation, ai-assisted-development]
aliases: [shift left, 보안을 왼쪽으로, 시프트 레프트]
related: [continuous-security-validation, generated-dependency-scrutiny, behavior-validated-trust, ai-native-sdlc, executable-standards, decision-quality, verification-bottleneck, agent-governance-layers, shift-left-interventions, ai-data-exposure, row-level-security]
first-seen: tech-bridge-shift-left-security-ai-code
sources: [tech-bridge-shift-left-security-ai-code, tech-bridge-legacy-code-modernization-ai, tech-bridge-ai-data-exposure-hidden-risk, tech-bridge-rob-shocks-how-hackers-get-into-your-app]
created: 2026-09-17
updated: 2026-12-22
---

# 시프트 레프트 보안

**보안 검증을 개발 주기의 끝이 아니라 코드가 만들어지는 순간으로 옮기고, 검증 대상을 "코드가 작동하는가"에서 "결과가 안전한가"로 바꾸는 것.** [[jeff-crume|Jeff Crume]]([[ibm|IBM]])이 [[tech-bridge-shift-left-security-ai-code]]에서 다섯 원칙으로 편다.

> **보안은 개발의 가장 이른 단계에서 시작해 소프트웨어 개발 주기 전체에 걸쳐 계속됩니다 — 우리가 제대로 하고 있다면요.**

용어 자체는 새것이 아니다. 화자도 인정한다 — *"이러한 개념들은 새로운 것이 아닙니다. 솔직히 말해 우리가 해야 할 만큼 늘 실천해 오지는 않았지만요."*

## 왜 지금 다시 문제가 되는가 — 생성 속도

전제가 바뀐 지점은 **코드가 만들어지는 속도**다.

> **사람이 작성한 코드와 느린 개발 주기를 고려하여 설계된 보안 관행은 AI 지원 개발 환경에 자동으로 적용되지 않습니다.**

> **코드 생성이 몇 초 만에 이루어질 수 있는 상황에서, 마지막까지 기다리는 것은 병목을 만들고 위험을 키웁니다.**

그래서 사후 검토 모델은 두 방향으로 깨진다 — **품질이 떨어지고**(검토가 형식이 되고), **프로세스가 멈춘다**(검토가 처리량을 못 따라간다). 이것이 [[verification-bottleneck|검증 병목]]이 **보안 쪽에서 나타난 형태**다.

## AI 시대의 시프트 레프트는 "도구를 앞당기는 것" 이상이다

> **AI 시대에 '시프트 레프트'는 단순히 몇 가지 보안 도구를 프로세스 초기에 실행하는 것 이상을 뜻합니다.**

세 질문으로 압축된다:

> **무엇을 검증할 것인가? 언제 검증하는가? 그리고 AI가 생성한 솔루션에 대한 신뢰를 어떻게 구축하는가?**

## 다섯 원칙

| # | 원칙 | 무엇이 바뀌는가 |
|---|---|---|
| ① | **결과를 믿어라, 생성만이 아니라** | 검증 대상이 *컴파일·실행·테스트 통과* → **권한·유출·실패 모드** |
| ② | **보안은 개발 중에 시작된다** | 검증 시점이 *커밋 이후* → **생성과 동시** |
| ③ | **생성된 의존성도 같은 검토를** | 검증 범위가 *작성된 코드* → **들여온 공급망** ([[generated-dependency-scrutiny]]) |
| ④ | **구현이 아니라 의도를 검증한다** | 검증 질문이 *잘 짰는가* → **올바른 문제를 풀었는가** |
| ⑤ | **최종 관문이 아니라 지속적 실천** | 검증 구간이 *왼쪽* → **전 구간** ([[continuous-security-validation]]) |

> ⚠️ 원 소스에서 **③④에는 번호가 붙지 않는다**(자막 기준). 번호는 설명란 근거다.

## ① 생성이 아니라 결과 — 잘 보인다는 것의 함정

> AI가 생성한 코드의 **가장 기만적인 점 중 하나는 종종 올바르게 보인다는 것**입니다. **컴파일도 되고, 실행도 되고, 모든 보안 테스트도 통과합니다.**

> **기술적 구현이 성공적으로 보인다고 해서 솔루션이 안전하다는 뜻은 아닙니다.**

실제로 물어야 할 것 — **권한**, **데이터 유출**, **실패 모드**:

> **시스템이 안전하게 고장나는가(fail safe), 아니면 위험하게 열린 채로 고장나는가(fail open)?**

예시는 [[least-privilege-connectors|최소 권한]]과 같은 자리를 찌른다 — *"AI가 생성한 서비스는 고객 정보를 정확하게 검색할 수 있습니다. 하지만 데이터베이스에 있는 **모든 정보에 접근할 수 있게 하는 것이 적절할까요**?"*

**이것은 [[behavior-validated-trust]]의 보안판이다.** 그쪽이 *"작성자가 아니라 행동이 신뢰의 근거"* 라면, 여기는 *"통과한 테스트가 아니라 실제 조건에서의 결과가 근거"* 다. **두 소스 모두 [[ibm]]에서 왔다.**

## ② 개발 중 — 사후 체크박스는 처음부터 작동한 적이 없다

> **그 모델은 애초에 제대로 작동한 적이 없고, AI 지원 개발 환경에서는 더욱 어려움을 겪습니다.**

논거는 오래된 것이다 — *"버그를 일찍 발견할수록 수정 비용이 싸다. 보안 버그도 그 점에서 전혀 다르지 않습니다."* ⚠️ **수치는 없다.**

생성 중에 자동 실행할 것:

- **정적 소스 분석**
- **동적 침투 테스트**
- **내장 비밀키(embedded secrets) 스캔**
- **정책 유효성 검사**
- **규정 준수 검사**

> **목표는 왼쪽으로 옮겨서 생애주기 후반의 불쾌한 놀라움을 줄이는 것입니다.**

[[ai-native-sdlc]]와 배치가 다르다 — 그쪽은 **단계마다 아티팩트를 남겨 연결**하고, 이쪽은 **생성과 동시에 실행**한다. 두 방식 모두 [[executable-standards|실행 가능한 표준]]을 전제한다.

⚠️ **도구 이름이 하나도 없다.** 무엇으로 정적 분석을 하고 무엇으로 비밀키를 스캔하는지 소스가 말하지 않는다 — IBM 제품도 포함해서.

## ④ 의도 — 잘못된 코딩이 아니라 잘못된 가정

> **많은 심각한 보안 문제는 나쁜 코딩 관행 때문이 아닙니다. 잘못된 가정(incorrect assumptions)에서 옵니다.**

> **AI 모델은 기술적으로 우아하고 개발 모범 사례를 따르는 코드를 생성할 수 있습니다. 하지만 요구 사항을 잘못 이해했다면 그 솔루션은 여전히 보안 정책을 위반할 수 있습니다.**

결정적인 예:

> **생성된 워크플로가 재무 데이터를 올바르게 처리하면서, 동시에 그 정보를 애초에 봐서는 안 되는 사용자에게 노출시킬 수도 있습니다. 그건 코딩 문제라기보다 의도 문제입니다.**

미다스 왕이 비유다 — *"만지는 모든 것이 금이 되기를 빌었고, 소원을 이뤄 거의 굶어 죽을 뻔했다."* **명세를 정확히 이행하는 것이 곧 재앙일 수 있다**는 형태이고, 이 위키에서는 [[reward-hacking]]·[[agentic-misbehavior]]와 같은 계열이다.

> 우리는 더 이상 **코드 품질만 검토하는 것이 아닙니다. AI가 올바른 문제를 올바른 방식으로 풀었는지를 검토하고 있습니다.**

[[intent-alignment]]과 같은 축의 다른 층이다 — 그쪽은 *모델이 사용자 의도를 따르는가*, 이쪽은 **리뷰어가 요구사항 전달을 검증 대상으로 올린다.**

## 맺음 — 복잡성이 적이다

> **코드가 많을수록 기능이 많아지고 복잡성도 커집니다. 그리고 복잡성은 보안의 적입니다.**

> **속도만으로는 가치를 만들어내지 못합니다. 신뢰가 만듭니다.**

이 명제가 [[trusted-throughput]]과 짝을 이룬다 — 그쪽은 *처리량의 값은 신뢰에서 온다*, 이쪽은 *처리량 자체가 위험 표면을 키운다.*

> 성공하는 조직은 **보안을 일상적인 개발 워크플로에 직접 심는** 조직일 것입니다 — **규정 준수 활동으로도, 릴리스 게이트로도 아니고, 지속적 검증 실천으로.**

## 미해결 사항

- **도구·제품이 하나도 특정되지 않는다.**
- *"일찍 찾으면 싸다"* 의 **수치 근거 없음**(*"역사가 가르쳐 준다"* 로만).
- *"복잡성은 보안의 적"* 은 **격언으로만** 제시된다.
- 이 다섯 원칙을 **누가 수행하는가** — 개발자인지 보안팀인지 에이전트인지 소스가 나누지 않는다.

## References

- [[tech-bridge-shift-left-security-ai-code]] · [[jeff-crume]] · [[ibm]]
- 같은 묶음: [[generated-dependency-scrutiny]] · [[continuous-security-validation]]
- 관련: [[behavior-validated-trust]] · [[ai-native-sdlc]] · [[executable-standards]] · [[intent-alignment]] · [[decision-quality]] · [[verification-bottleneck]] · [[trusted-throughput]] · [[reward-hacking]] · [[agentic-misbehavior]] · [[agent-governance-layers]]

## 하루 뒤, 같은 벤더의 반복 (2026-09-18 · [[tech-bridge-legacy-code-modernization-ai]])

[[anna-gutowska|Anna Gutowska]]([[ibm|IBM]])의 레거시 현대화 편이 원칙 ①을 **마이그레이션 문맥에서 되풀이한다**:

> 인공지능은 일부 보안 문제를 식별하거나 해결하는 데 도움을 줄 수 있지만, **기존의 취약점을 자동으로 제거하거나 안전한 코드를 보장할 것으로 기대해서는 안 됩니다.** (07:51~08:05)

그리고 이 페이지에 없던 방향을 하나 더한다 — **옛 코드의 나이가 위험 표면**이라는 것: *"보안 패치를 받지 못하므로 최신 규정 준수 기준을 충족하지 못합니다. 기다리는 해가 길어질수록 취약점 표면은 더 커집니다"*(03:24~03:33). 이 페이지의 *"복잡성은 보안의 적"* 이 **새 코드의 양**을 말했다면, 그쪽은 **옛 코드의 방치**를 말한다. → [[legacy-code-modernization]] · [[technical-debt]]

## 같은 이름, 다른 대상 (2026-09-23 · [[tech-bridge-lopopolo-agent-harness]])

[[ryan-lopopolo|Ryan Lopopolo]]가 **에이전트 교정**에 같은 이름을 쓴다 — 프롬프트에 텍스트를 붙이는 것이 *"가장 [오른쪽 끝]"*, 문서 → AGENTS.md → 정적 검증기·테스트 → eval로 갈수록 왼쪽(06:24~06:46). → [[shift-left-interventions]]. **구조는 이 페이지와 같다**(늦고 수동이고 한 번뿐인 것 → 이르고 자동이고 반복되는 것). ⚠️ 두 소스는 서로를 모르고, **Lopopolo 쪽은 보안을 한 번도 말하지 않는다.** (ko는 그 정의 문장을 *"극우적인 방향 / 좌파적인 접근"* 으로 옮겼다.)

## 같은 화자, 코드에서 데이터로 (2026-10-01 · [[tech-bridge-ai-data-exposure-hidden-risk]])

[[jeff-crume|Jeff Crume]]의 두 번째 소스는 이 페이지의 원칙 ②·⑤를 **데이터 흐름**에 적용한다 — AI 인지 분류·발견은 *"continuous because the system is changing constantly"*(09:31~09:35), 위험 식별은 *"proactively, not just after all of the data has escaped"*(07:50~07:53). 원인 진단도 같다 — *"AI adoption is moving faster than traditional security approaches can actually protect"*(00:16~00:22). 다만 이번 편은 *왼쪽으로 옮기기* 보다 **끝까지 따라가기**(lineage)에 무게가 있다 → [[ai-data-exposure]] · [[lineage-driven-risk-visibility]].

## 2026-12-22 — 커밋 직전과 머지 직전: 개인 개발자의 시프트 레프트 ([[tech-bridge-rob-shocks-how-hackers-get-into-your-app]])

[[rob-shocks|Rob Shocks]]의 앱 보안 영상 해설. 한국어 해설(내레이션 전달, 원본 영상의 소리는 캡션에 0 — 발췌 자리로 보이는 여덟 곳 약 3분 5초 — 영상의 32%가 무캡션). 이 페이지의 원칙이 도구 이름이 붙은 두 지점으로 나온다.

- 커밋 직전: *"그래서 깃릭스 같은 도구를 씁니다. 커밋하기 직전에 비밀 키가 섞였는지 보고 섞였으면 커밋을 멈춥니다."*(01:33~01:38)[=Gitleaks]
- 머지 직전: *"둘째, 머지하기 전에 편집기에 있는 보안 리뷰를 돌립니다."*(08:10~08:12) *"클로드 코드와 커서에 보안 리뷰 명령이 있어서 이번 브랜치에서 바뀐 부분부터 봅니다."*(08:15~08:18)[=Claude Code · Cursor]
- 새는 일이 생긴 뒤: *"찾으면 지우는 걸로 끝내지 말고 폐기하고 새로 발급하세요."*(08:05~08:09)
- 규칙을 테스트로: *"코드가 바뀔 때마다 밥이 앨리스 기록을 못 읽는지 다시 확인되더라고요."*(04:03~04:06) — 접근 제어 규칙을 일회성 점검이 아니라 테스트로 남긴다.

⚠️ 명령 이름과 도구 설정은 캡션에 없다.
