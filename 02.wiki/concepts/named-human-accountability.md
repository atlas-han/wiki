---
title: 모든 변경에 사람의 이름 (Named Human Accountability)
type: concept
category: pattern
tags: [accountability, attribution, wiki, governance, audit, authorship]
aliases: [사람 이름 규칙, human-backed changes]
related: [no-silent-write, company-brain, behavior-validated-trust, agent-action-record, decision-quality, agentic-misbehavior, cognitive-debt]
first-seen: tech-bridge-company-brain-security
sources: [tech-bridge-company-brain-security, tech-bridge-three-level-agent-review, tech-bridge-anthropic-30k-merges-verification, tech-bridge-anthropic-code-review-seven-layers, tech-bridge-zechner-ronacher-verification-is-overrated, tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code, tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead]
created: 2026-09-10
updated: 2026-11-29
---

# 모든 변경에 사람의 이름

**공유 지식 저장소의 모든 변경은 사람의 이름으로 뒷받침되어야 하며, "에이전트가 추가했다"는 항목은 허용되지 않는다.** [[tech-bridge-company-brain-security]]의 두 규칙 중 둘째.

> 위키 안에 *"Claude가 이걸 추가했다"*, *"당신의 AI 에이전트가 추가했다"*, *"Hermes가 추가했다"* 는 **허용되지 않습니다.** 아니, **"Tan이 이걸 추가했다."** 그 이름이 있어야 **"이 사람이 실수해서 모두의 급여를 모두에게 보이게 했다"** 로 되돌아갈 수 있습니다. 그러면 시정 조치를 취할 수 있죠 — 개선 계획(PIP)에 넣든, *"위키 편집하는 법을 몰랐군요"* 하든.

## 목적은 신뢰가 아니라 귀속이다

이 규칙은 [[tech-bridge-ai-era-code-quality|IBM 편]]의 [[behavior-validated-trust]] — *"작성자(authorship)가 아니라 검증된 행동(evidence)을 신뢰하라"* — 와 **정면으로 마주 본다.** 하지만 묻는 것이 다르다.

| | [[behavior-validated-trust]] | 이 개념 |
|---|---|---|
| 질문 | 이 변경을 **믿어도 되는가** | 이 변경이 문제였을 때 **누구에게 가는가** |
| 근거 | 테스트·검증 | 이름 |
| 시점 | 머지 전 | 사고 후 |

둘은 양립한다 — 검증으로 믿고, 이름으로 책임진다. **어느 소스도 그 구분을 짓지 않는다.** 그리고 이 개념이 전제하는 것이 하나 있다: 공유 지식에는 **테스트가 없다**(사실의 정확성은 코드처럼 실행해 검증할 수 없다). 그래서 코드에서는 evidence가 authorship을 대체할 수 있어도 위키에서는 **사람 이름이 마지막 보루**가 된다.

## 규칙의 순서

> 하나, 모든 것이 하나의 전사 위키로. 둘, 모든 변경에 사람 이름. **그렇게 정하면** 둘째 범위로 갈 수 있습니다 — **그들이 그렇게 하기 쉽게** 만들어야 하고, 그래서 **스코프**가 필요합니다.

즉 이름 규칙이 **먼저**이고 스코프·UX([[no-silent-write]])는 그것을 **가능하게 하는 수단**이다. 사람이 이름을 걸 수 있으려면 승인이 가벼워야 한다.

## 이 위키의 다른 기록 논의와의 관계

- [[agent-action-record]] — Composio는 *에이전트가 무엇을 했는가* 를 기록한다. 이 개념은 *어느 사람이 승인했는가* 를 기록한다. 감사 로그의 **두 열**이다. 같은 날 [[tech-bridge-agent-to-agent-as-search|Greze 편]]이 던진 *"누가 무엇을 승인하고, 무엇이 로깅되고, 무엇이 되돌릴 수 있는가"* 의 첫째 항에 대한 답이다.
- [[decision-quality]] — IBM이 *판단은 사람 몫* 이라 한 것의 **행정적 형태**다: 판단에 이름이 붙는다.
- [[agentic-misbehavior]] — 인턴이 모두의 급여를 보게 되는 사고는 [[agent-governance-layers]]의 메일 200통 사고와 달리 **에이전트가 아니라 승인한 사람의 실수**로 분류된다. 이 규칙은 그 분류를 가능하게 하는 장치다.

## ⚠️ 한계

- **징벌의 역효과** 미논의 — 이름이 붙으면 사람들이 승인을 피하고, 그러면 두뇌가 자라지 않는다(발표자 자신의 *일일 업데이트 수* 지표가 떨어진다). 소스는 이 긴장을 말하지 않는다.
- 여러 사람이 논쟁으로 만든 지식([[multiplayer-agent-context]])에는 **누구의 이름**이 붙는가 — 없다.
- 당사자 진술.

## "누가 타이핑했든 배포한 사람이 책임진다" (2026-11-08 · [[tech-bridge-anthropic-code-review-seven-layers]])

- 해설(Anthropic 글 전달): *"누가 타이핑했든 배포한 사람이 책임져요."*(05:53~05:55)
- [[john-kim|John Kim]] 발췌(ko-orig의 영어 ASR뿐, 판독 불확실): *"But if you're the one who shipped it, if you're the one who put it into production, then it's your fault at the end of the day."*(06:07~06:13)
- 팀 구호: 원음 *"유랜드 유오운"*(06:15~06:18) — *you land it, you own it* 음차로 추정 — 풀이 *내가 머지했으면 내가 고친다.*
- ⭐ 책임을 지탱하는 장치: 변경을 작게 쪼개고 몇 분 안에 되돌릴 수 있게 해 *"책임이 두려움이 되지 않도록 했죠."*(06:25~06:27) → [[action-reversibility]].

## References

- [[tech-bridge-company-brain-security]] (first-seen) · [[tanmai-gopal]]
- 관련: [[no-silent-write]] · [[behavior-validated-trust]] · [[agent-action-record]] · [[company-brain]]

## 2026-10-20 — 검토자 자리에서 빠지는 사람 ([[tech-bridge-three-level-agent-review]])

[[corey-gallon|Corey Gallon]](⚠️ 이름 *추정*)의 *"not by me"*(12:03)는 검토를 에이전트에게 넘긴다. 그러나 법적 요구서를 보낼지 결정한 사람이 누구인지는 발화되지 않는다(*"Our litigator's verdict, though, was do not send the letter."* 10:44~10:46의 litigator는 persona 에이전트다). 이 페이지의 축(이름 붙은 사람의 귀속)에서 보면 **검토와 귀속이 분리될 수 있는가**라는 질문을 남긴다. → [[risk-proportional-human-review]] · [[three-level-agent-review]]

## 2026-10-31 — 작성자 라벨과 책임자 라벨은 다르다 ([[tech-bridge-anthropic-30k-merges-verification]])

질문 *"Should agent-written code be labeled in the PR?"*(08:28~08:30)에 [[addy-osmani|Addy Osmani]]([[anthropic|Anthropic]] 쪽)는 *"I personally think it should"*(08:32)라고 답하며 소유 의식의 이동을 말한다: *"We've evolved to the point where we don't really mind so much if Claude is like labeled as hey, I'm I'm the one that wrote this thing, because we're a little bit more focused on the outcomes"*(08:45~08:54). 라벨은 *"what are some of the constraints and extra checks that we need to keep in place"*(09:08~09:10)를 정하는 데도 쓴다. 그러나 **책임은 옮기지 않는다**: *"we still label like who's the owner for this change. I might have kicked off a Claude a Claude run to complete a piece of work, but I'm I'm still on the hook. If something goes wrong, I have to go and fix it."*(09:35~09:44) [[manish-kapur]](추정)는 같은 입장에 기한을 붙인다 — *"6 to 9 months, we should label the PRs till we are confident enough in our factories"*(09:14~09:20), 금융권 고객의 *"auditability"*(09:25) 때문. → 이 페이지의 규칙에 **작성자(에이전트일 수 있음)와 책임자(반드시 사람)를 따로 표기한다**는 구분이 붙는다.

## 2026-11-21 — 코드 쪽의 같은 말: *책임지는 건 에이전트가 아니라 나다* ([[tech-bridge-zechner-ronacher-verification-is-overrated]])

[[armin-ronacher|Armin Ronacher]](한국어 해설의 전달): *"일이 터지면 책임지는 건 에이전트가 아니라 나다."*(10:17~10:39) 2월 블로그 글에서는(내레이션이 옮김) *"지각 없는 기계는 결코 책임을 질 수 없다. 그러니 사람은 기계가 낸 결과를 이해할 수 있어야 한다고요."*(10:43~10:49)

이 페이지의 규칙은 *변경에 사람의 이름을 붙인다* 였다. Ronacher는 한 단계를 더 요구한다 — 이름을 건 사람이 **결과를 이해할 수 있어야** 이름이 뜻을 가진다(→ [[cognitive-debt]]). ⚠️ 원음은 캡션에 없고 블로그 글은 미열람.

## 2026-11-28 — 변경이 아니라 시스템에 사람이 붙는다 ([[tech-bridge-katelyn-lesse-anthropic-engineers-barely-read-code]])

[[anthropic|Anthropic]] 플랫폼 팀([[katelyn-lesse|Katelyn Lesse]] 인터뷰의 한국어 해설, 내레이션 전달). PM이 직접 배포하고 일부 변경은 사람 없이 병합되는 곳에서 책임을 어디에 두는가.

- *"문제가 생기면 누가 책임질까요? 답은 예전과 같습니다. 그 시스템을 맡은 팀이 호출을 받습니다."*(08:22~08:26)
- *"PM이 만들었던 사람 없는 에이전트가 고쳤든 시스템을 지키는 건 결국 사람으로 된 팀이라는 겁니다."*(08:26~08:33)[=PM이 만들었든 사람 없이 에이전트가 고쳤든]

이 페이지의 규칙은 *모든 변경은 사람의 이름으로* 였다. 여기서는 사람 없이 병합되는 변경이 있으므로 그 규칙을 따르지 않는다 — 대신 **시스템을 맡은 팀** 이 호출을 받는다. 변경 단위의 서명이 아니라 소유 단위의 책임이다. ⚠️ 지식 저장소와 프로덕션 코드라는 대상 차이가 있어 모순으로 적지 않는다.

## 2026-11-29 — *만드는 건 우리*: 도구가 아니라 사람이 지는 품질 ([[tech-bridge-jason-liu-unlimited-tokens-what-he-grew-instead]])

[[jason-liu|Jason Liu]]([[openai|OpenAI]] 개발자 경험 팀)의 [[ai-engineer|AI Engineer]] Code Summit 발표의 한국어 해설(내레이션 전달, 본인 원음 인용 0). 변경 단위의 책임 장치가 아니라 태도로서의 책임이다.

- *"사진처럼 그리는 솜씨는 더 이상 귀하지 않을 수 있습니다. 하지만 붓도, 카메라도, 코드도, 점토도 결국 도구이고 만드는 건 우리라는 겁니다."*(02:59~03:06)
- *"탁자를 만들고 나서 공구에서 디월트가 만들었다고 하지 않습니다."*(03:07~03:10)[=공구 회사 DeWalt가] *"촬영장에 천 명이 있어도 영화는 감독의 것이고요."*(03:11~03:13)
- *"오픈 소스의 기여자수가 수천 명, 이제는 에이전트까지 있어도 품질을 책임지는 건 핵심 메인테이너입니다."*(03:15~03:18)
- *"그래서 슬롭에 대한 그의 답은 하나입니다. 이 일이 내 것이라고 믿는 것."*(04:17~04:20)

오픈 소스의 예만이 이 페이지의 주제(누가 이름을 걸고 책임지는가)에 곧게 닿는다 — 기여자와 에이전트가 늘어도 품질은 핵심 메인테이너가 진다. ⚠️ 어떤 프로젝트를 가리켰는지는 캡션에 없다.
