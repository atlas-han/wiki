---
title: 레거시 코드 현대화 (Legacy Code Modernization)
type: engineering
category: pattern
tags: [legacy, modernization, migration, architecture, cicd, technical-debt, agents]
aliases: [레거시 현대화, 현대화의 세 축]
related: [technical-debt, legacy-skills-gap, syntactically-correct-behaviorally-wrong, risk-proportional-human-review, greenfield-vs-brownfield-agent-risk, refactoring, ai-native-sdlc, shadow-traffic-verification, zero-cost-language-migration]
first-seen: tech-bridge-legacy-code-modernization-ai
sources: [tech-bridge-legacy-code-modernization-ai, tech-bridge-sdd-enterprise-lessons, tech-bridge-sourcegraph-codebase-visibility, tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code, tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code, tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]
created: 2026-09-18
updated: 2026-12-23
---

# 레거시 코드 현대화

**레거시 코드는 여전히 돌아가지만 아무도 완전히 이해하지 못하는 핵심 인프라이고, 현대화는 그것을 새 언어로 번역하는 일이 아니라 아키텍처·기술·프로세스를 점진적으로 바꾸는 일이다.** [[anna-gutowska|Anna Gutowska]]([[ibm|IBM]])가 [[tech-bridge-legacy-code-modernization-ai]]에서 정리했다.

## 정의 — 오래됨이 아니라 이해의 부재

> **레거시 코드는 여전히 작동하지만 유지 관리 측면에서 상당한 복잡성을 수반하는 소프트웨어입니다.** (…) **구식 프로그래밍 언어**, **노후화되었거나 지원되지 않는 인프라**, **자동화된 테스트 부족**, **문서 부재**. (00:53~01:13)

> **문서화되지 않아 아무도 완전히 이해하지 못하는 중요한 도메인별 논리**가 포함되어 있기도 합니다. (01:16~01:23)

> **변경할 때마다 위험 부담이 느껴지기 때문에 아무도 손대고 싶어하지 않습니다.** (01:29~01:34)

네 속성 중 **뒤의 둘(테스트 없음·문서 없음)이 결정적**이다 — 앞의 둘(옛 언어·옛 인프라)은 위험이 아니라 비용이고, 위험은 *바꿨을 때 무엇이 깨지는지 알 수 없다* 는 데서 온다.

## 왜 지금 더 나빠지는가

| 추세 | 내용 |
|---|---|
| **사람** | 옛 시스템을 아는 개발자가 은퇴하고 신입은 다른 스택을 배운다 → [[legacy-skills-gap]] |
| **생산성** | 부채·유지보수·디버깅이 새 것을 만드는 시간을 먹는다 |
| **보안** | 패치·규정 준수 불가, *"기다리는 해가 길어질수록 취약점 표면은 더 커집니다"* (03:31~03:33) |

셋째가 [[technical-debt]]에 없던 차원이다 — 부채의 이자가 **변경 비용**만이 아니라 **보안 노출**로도 붙는다.

## AI가 들어오는 두 자리, 그리고 에이전트

| 단계 | 옛 방식 | AI |
|---|---|---|
| **발견** | *"몇 달씩"* 코드를 읽는다 — 문서와 원저자가 없으므로 | 코드베이스 전체를 읽어 **모듈 기능·데이터 흐름·도메인 로직 위치**를 요약, *"몇 달 → 몇 주"* (04:15~04:36) ⚠️ 근거 없음 |
| **번역** | 구성 요소를 **하나씩 손으로**, *"안 깨지길 바라며"* | COBOL→Java · C→Python · 배치→이벤트 기반/서버리스, *"논리와 의도는 유지"* (04:38~04:56) |
| **에이전트** | — | 분석 → 계획 → 번역 → **테스트 작성** → 문서화를 *"최소한의 사람 개입으로 순차적으로"* (05:12~05:26) |

발견 단계는 이 위키가 도구 층위에서 이미 가진 것의 일반 서술이다 — [[tech-bridge-cursor-legacy-refactoring]]의 `/canvas`, [[code-knowledge-graph]], [[file-discovery-tax]]. 에이전트 단계는 [[tech-bridge-cursor-legacy-refactoring]]의 네 단계(감사 → 계획 → 티켓 → 위임)와 같은 구조를 **제품 없이** 말한 것이다.

## 현대화 ≠ 번역 — 세 축

> 목표는 **수십 년간 축적된 핵심 논리를 유지하면서 시스템을 더 쉽게 발전시킬 수 있도록** 하는 것입니다. (05:59~06:04)

| 축 | 에서 | 로 | 얻는 것 |
|---|---|---|---|
| **아키텍처** | 긴밀히 결합된 모놀리스 | 독립 서비스 | *"전체 플랫폼을 중단하지 않고 업데이트·확장"* |
| **기술** | 옛 언어·프레임워크·온프레미스 | 현대 플랫폼 | 보안 업데이트 · 클라우드 통합 · 최신 도구 |
| **개발 프로세스** | 수개월 수동 테스트, 연 몇 회 출시 | 자동 테스트 + 지속 배포 | *"더 작고 안전한 변경을 더 자주"* |

> **핵심은 현대화는 기존 프로세스를 유지하면서 그 아래에서 기술이 발전하는 점진적인 과정이라는 점입니다.** (07:21~07:29)

셋째 축이 [[ai-native-sdlc]]·[[trusted-throughput]]이 말해 온 처방과 같고, 이 소스는 그것을 **현대화의 목적지**로 둔다 — 즉 레거시를 옮기는 이유 중 하나가 *자주 안전하게 바꿀 수 있는 상태* 가 되기 위해서다. ⚠️ **세 축의 순서·의존은 없다.**

## 한계와 처방

> AI 모델은 **매우 복잡하게 얽힌 도메인별 논리**에 어려움을 겪을 수 있습니다. 또한 **문법적으로는 올바르지만 동작상으로는 잘못된 번역**을 생성할 수도 있습니다. (07:34~07:51) → [[syntactically-correct-behaviorally-wrong]]

> **기존의 취약점을 자동으로 제거하거나 안전한 코드를 보장할 것으로 기대해서는 안 됩니다.** (07:57~08:05) → [[shift-left-security]]

> 효과는 **모델 자체뿐만 아니라 (…) 테스트, 사람 검토 및 검증을 통합하는 잘 설계된 워크플로**에도 달려 있습니다. (08:07~08:23)

> **AI를 자동화의 승수(force multiplier)로** (…) **가장 큰 위험을 수반하는 결정에 경험 많은 엔지니어들이 가까이** (08:26~08:39) → [[risk-proportional-human-review]]

## [[greenfield-vs-brownfield-agent-risk]]와의 관계

[[lauren-tan]]은 *브라운필드가 안전하다 — **이미 잘 세팅돼 있다면***이라고 했다. 이 페이지의 레거시 정의(테스트 없음·문서 없음·이해 없음)는 **그 조건을 갖추지 못한 브라운필드**다. 두 소스는 모순이 아니라 **가드레일의 유무**로 갈린다 — 옛 코드가 위험한지는 나이가 아니라 가드레일이 정한다는 결론에 양쪽이 각자 도달한다.

## 표시해 둔 것

> ⚠️ **수치 근거 없음** — *몇 달 → 몇 주*, *시간의 절반*. **도구·제품·사례 0개.** *"의도는 유지된다"*(번역)와 *"동작이 틀릴 수 있다"*(한계)가 같은 영상 안에서 정리되지 않는다. **"가장 큰 위험을 수반하는 결정"의 예시가 없다.**

## 스펙 역설계로 현대화 — 번역은 lift and shift (2026-10-02 · [[tech-bridge-sdd-enterprise-lessons]])

[[simon-martinelli|Simon Martinelli]](엔터프라이즈 현대화 8년, 스위스 최대 도매업체 ERP 현대화 중)는 코드·테스트·문서에서 **use case + entity model을 역설계**하고, 업무 담당자가 검토한 뒤 새 코드를 생성한다(10:09~10:32). → [[ai-unified-process]]

> *"there are a lot of ids that we can directly transform maybe from cobalt[=COBOL] to Java. So that's also something that anthropic is is telling us but that never worked. So we did that like 30 years ago cobalt to C or cobalt to C++"* (10:32~10:46) · *"modernization is not lift and shift modernization is rethinking how people are working with the software"* (10:52~10:59)

- 스펙을 거치므로 **현대화 중 새 기능**이 가능하다 — 2년 전 원칙은 *"the exact same system just in another technology"*(11:27~11:30)였다.
- 리뷰 양은 모듈 criticality에 비례 → [[risk-proportional-human-review]]
- 아키텍처 목적지: 마이크로서비스 500개도 거대 모놀리스도 아닌 [[self-contained-systems|self-contained system]].

> ⚠️ **Contradiction: AI 번역의 자리.** 위 IBM 편은 AI의 두 자리 중 하나로 **번역**(COBOL→Java, *"논리와 의도는 유지"*)을 든다. Martinelli는 같은 예를 *"that never worked"* 라 한다. 두 소스 모두 *현대화 ≠ 번역* 에서는 같고, 갈리는 것은 번역이 **쓸모 있는 중간 단계**인가다. *"anthropic is telling us"* 가 무엇을 가리키는지는 발화되지 않는다. 또 IBM 편의 아키텍처 축 *모놀리스 → 독립 서비스* 에 대해 Martinelli는 **과도한 분할(distributed big ball of mud)** 을 경고하고 서비스 크기를 AI 컨텍스트로 정하라고 한다.

## 새 코드가 처음부터 레거시가 되는 경로 (2026-10-09 · [[tech-bridge-sourcegraph-codebase-visibility]])

이 페이지의 정의 *"아무도 완전히 이해하지 못하는 핵심 인프라"* 에 [[dan-adler|Dan Adler]]([[sourcegraph|Sourcegraph]])가 **새 경로**를 붙인다. 상위 10위 자동차 제조사 임원(익명)이 엿들은 개발자의 말:

> *"I don't know what this code does. AI wrote it for me."* (04:23~04:26)

**이해의 부재**가 시간이 흘러서(원저자 은퇴 — [[legacy-skills-gap]])가 아니라 **작성 시점부터** 생긴다. Adler의 진단은 *"the problem here is actually the volume of code"*(03:46~03:52) — 에이전트마다 다른 표준, 이미 있는 라이브러리를 모르는 중복(*"You you already have a library that does this, but your agent doesn't know that."* 03:07~03:10), 서비스 간 의존성 취약화, 매일 발견되는 취약점(03:00~03:36).

**"왜 지금 더 나빠지는가" 표에 넷째 줄**: 사람·생산성·보안에 이어 **양** — *"The very tools that are speeding all of us up (…) are also the tools that are creating the conditions"*(03:54~04:02).

⚠️ 72% 통계(00:28~00:30)를 빼면 **데이터가 없다**. 자동차 회사 인용은 이중 전언이고 화자는 코드베이스 가시성 벤더다. 또 ko 자막이 이 인용을 *"저는 이 코드가 무슨 일을 하는지 알고 있습니다"* 로 **뒤집었다**(raw 보정 목록).

## References

- [[tech-bridge-legacy-code-modernization-ai]] · [[anna-gutowska]] · [[ibm]]
- 관련: [[technical-debt]] · [[legacy-skills-gap]] · [[syntactically-correct-behaviorally-wrong]] · [[risk-proportional-human-review]] · [[greenfield-vs-brownfield-agent-risk]] · [[tech-bridge-cursor-legacy-refactoring]] · [[refactoring]] · [[ai-native-sdlc]]

## 2026-11-28 — 반례에 가까운 사례: 조각내기를 버리고 통째로, 대신 그림자로 견준다 ([[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]])

이 페이지의 정의는 현대화가 *새 언어로 번역하는 일이 아니라 점진적으로 바꾸는 일* 이라고 한다. [[anthropic|Anthropic]]의 메시지 API 재작성([[katelyn-lesse|Katelyn Lesse]] 인터뷰의 한국어 해설, 내레이션 전달)은 그 반대쪽으로 간 사례다.

- 점진 계획을 버렸다: *"처음 계획은 시스템을 조각조각 내어 러스트로 옮기는 것이었습니다. 너무 느렸습니다."*(02:21~02:25) (챕터 제목 *한 번에 전부, 그림자로 검증* — ⚠️ 대안을 고른 말은 무캡션)
- 대신 전환을 점진으로 했다: *"새 구조에서 요청은 얇은 파이썬 앞문으로 들어와 원래 파이썬 시스템에서 처리됩니다. 동시에 같은 요청이 러스트 시스템에도 그림자처럼 흘러가고 두 결과를 비교합니다."*(03:11~03:20) *"그 차이를 줄이고 줄이고 또 줄여서 거의 완벽해졌을 때 러스트를 실제로 켜기 시작했습니다."*(03:43~03:47) *"그 뒤에도 한 동안 파이썬 앞문을 남겨뒀습니다. 러스트가 에러를 내면 파이썬으로 돌아가게요."*(03:50~03:53)
- 기간: *"예전에 2년 걸린 프로젝트를 이끌었다면 그 자체로 복잡한 일을 했다는 증거였습니다. 그런데 2년 짜리로 보이던 이번 이전은 다섯에서 여섯 달에 끝났습니다."*(09:15~09:25)
- 도중에 갈아엎기도 했다: *"프로젝트 중간에 처음부터 다시 하자는 결정은 이전엔 하기 힘든 일이었습니다. 구현이 빨라지니 감당할 만한 선택이 된 겁니다."*(06:16~06:22)

⚠️ Contradiction(범위 차이): 구현을 한 번에 옮긴 것은 이 페이지의 점진 원칙과 부딪히지만, **전환의 위험** 은 그림자 비교 · 폴백 앞문으로 점진적으로 걷어 냈다. 그리고 대상이 *아무도 이해하지 못하는* 오래된 시스템이 아니라 3년쯤 된 Python 모놀리스다. 미해소로 둔다. → [[shadow-traffic-verification]]

## 2026-12-01 — 재작성의 가부를 가르는 것: 테스트가 밖에서 보느냐 ([[tech-bridge-jarred-sumner-bun-aot-compiler-trusting-unreadable-code]])

한국어 해설(내레이션 전달, 본인 원음 인용 0 — 발표 원음 일곱 곳(약 3분 47초 — 영상의 32%)이 무캡션, 원본 발표 `TvsF67C2F54` 미열람).

- 옮길 수 있었던 쪽: *"번의 테스트는 번을 밖에서 실행하고 결과만 봅니다. 그래서 지그 버전에도, 러스트 버전에도 같은 테스트를 그대로 돌렸습니다."*(01:34~01:40) *"건너뛴 테스트도, 지운 테스트도 없었습니다."*(01:40~01:41)
- 옮길 수 없었던 쪽: *"클라우드 코드의 테스트는 다릅니다. 소스 코드를 직접 불러와서 러스트로 옮기면 테스트부터 다시 써야 합니다."*(01:44~01:48)[=Claude Code]
- 세 과제의 비교: *"세 가지를 비교했습니다. 러스트로 옮긴 번은 테스트가 이미 있었고 러스트로 옮긴 클로드 코드는 테스트부터 새로 써야 했습니다."*(03:33~03:39) *"번 컴파일러는 테스트가 이미 있고 비교할 정답인 JIT도 있고 어떤 프로그램이든 퍼징할 수 있습니다."*(03:41~03:45)

**마이그레이션 전에 볼 것은 코드가 아니라 테스트의 꼴** 이라는 기준이 된다 — 테스트가 공개 동작만 보면 구현 언어를 바꿔도 같은 자로 잴 수 있고, 테스트가 소스를 직접 불러오면 자부터 다시 만들어야 한다. 그리고 다시 쓰는 일 자체에 대해서는: *"테스트가 있다고 처음부터 잘 된 건 아닙니다. 46일 동안 컴파일러는 다섯 번 바뀌었습니다."*(05:10~05:13) 교훈의 한 줄: *"테스트는 나쁜 설계를 잡지 못한다. 고쳐쓰기보다 다시 써라."*(10:48~10:52) → [[model-proof-tests]].

## 2026-12-23 — 번역 비용이 0에 가까워졌다는 주장 ([[tech-bridge-katelyn-lesse-boris-cherny-language-migration-cost-zero]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]: *"the migrations are much lower cost and so you use it as a tool even more often"*(04:22~04:25) 언어 사이의 이전은 *"essentially zero zero cost now"*(05:56~05:57)
- 이 페이지의 정의(현대화는 새 언어로 번역하는 일이 아니다)와 부딪히지 않는다. 싸졌다는 것은 번역이고, 두 사례 모두 만든 팀이 이해하고 있는 살아 있는 코드였다(위키의 읽기). → [[zero-cost-language-migration]](신규)
