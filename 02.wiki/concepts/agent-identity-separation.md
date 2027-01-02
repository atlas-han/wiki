---
title: 세 신원의 분리 — 사용자·애플리케이션·에이전트 (Agent Identity Separation)
type: concept
category: pattern
tags: [identity, access-control, least-privilege, security, agent-safety, parameters]
aliases: [3대 Identity 분리, 에이전트 신원, 에이전트 파라미터 vs 애플리케이션 파라미터]
related: [confused-deputy-attack, lethal-trifecta, bound-parameters, credential-injection-outside-sandbox, agent-governance-layers, multiplayer-agent-context, agent-distributed-systems, secure-tool-evolution, agent-trust-curve, persistent-agent-teams]
first-seen: tech-bridge-build-time-vs-runtime-tools
sources: [tech-bridge-build-time-vs-runtime-tools, tech-bridge-tailscale-aperture-ai-without-lock-in, tech-bridge-ibm-eight-ai-predictions-2027, tech-bridge-matt-palmer-assistant-to-software-factory-three-levels, tech-bridge-jeff-crume-cybersecurity-trends-2027]
created: 2026-09-11
updated: 2027-01-02
---

# 세 신원의 분리

**에이전트 기반 애플리케이션에서는 사용자·애플리케이션(워크로드)·에이전트의 신원을 따로 두고, 에이전트에게는 그중 가장 좁은 접근을 준다**는 설계. 그리고 도구 입력을 **에이전트가 만든 것**과 **에이전트 밖에서 고정한 것**으로 가른다. [[tech-bridge-build-time-vs-runtime-tools]]([[google-cloud|Google Cloud]])에서.

## 왜 — 전통 아키텍처의 전제가 깨졌다

> 전통적 아키텍처에서는 (…) **애플리케이션이 접근을 조금 더 가져도 괜찮았습니다 — 무슨 행동을 할지 정확히 알았으니까.** 하지만 에이전트 기반 애플리케이션에서는 이 규칙이 그렇게 명확하지 않습니다.

애플리케이션은 행동이 고정돼 있어 넓은 권한이 남용되지 않았다. 에이전트는 행동을 고르므로 **애플리케이션의 권한을 에이전트에게 그대로 물려주면** [[confused-deputy-attack|혼동된 대리인]]이 된다.

## 세 신원

| 신원 | 접근 범위 | 근거 |
|---|---|---|
| **사용자** | **애플리케이션에만** | 사용자는 앱을 쓸 뿐 |
| **애플리케이션 (워크로드)** | *"좀 더 넓게"* — 여러 서비스와 통신 | 앱은 무슨 행동을 할지 정해져 있다 |
| **에이전트** | **최종 사용자가 처음에 필요로 하는 데이터에만** | 행동을 스스로 고르므로 가장 좁게 |

> 그 애플리케이션 안에서 도는 **에이전트는 최종 사용자가 처음에 필요로 하는 데이터에만** 접근하면 됩니다.

핵심은 **에이전트 ≠ 애플리케이션**이다. 에이전트가 앱 *안에서* 돌더라도 앱의 워크로드 신원을 쓰면 안 된다. 최소 권한 원칙의 에이전트 판이며, [[agent-distributed-systems]]가 *scoped 권한* 으로 언급한 것의 구체적 형태다.

## 두 종류의 파라미터

신원을 갈랐으면 **도구 입력**도 가른다:

| | 누가 만드나 | 성질 |
|---|---|---|
| **에이전트 파라미터** | 에이전트가 **동적으로 도출** | **신뢰할 수 없는 입력** |
| **애플리케이션 파라미터** | 애플리케이션이 고정 | **사실적 제약(factual constraints)** — 에이전트 통제 **밖**에 둔다 |

> 에이전트 파라미터는 **에이전트가 동적으로 도출하는 신뢰할 수 없는 입력**입니다. 애플리케이션 파라미터는 **에이전트의 통제 밖에 두어야 하는 사실적 제약**입니다.

*사용자 ID* 가 대표 예다 — 에이전트가 *"나는 Avery다"* 라고 도출하면 신뢰할 수 없고, 애플리케이션이 인증으로 확정하면 사실적 제약이다. 이것을 도구에 묶는 기법이 [[bound-parameters]]다.

이 구분은 [[agentic-misbehavior]]의 차단 패턴 *Agent-inferred parameters*(*"cancel my job"* → 이름 유사도로 임의 선택)와 정확히 맞물린다 — 그 패턴은 **에이전트 파라미터를 애플리케이션 파라미터 자리에 쓴 것**이다.

## 이 위키의 다른 접근 제어와의 관계

- [[credential-injection-outside-sandbox]]([[promptql]]) — *에이전트가 말하는 사람의 자격증명으로 행동* 은 **에이전트 신원 = 사용자 신원**으로 놓는 선택이다. 이 개념은 에이전트 신원을 **따로** 두되 사용자 범위로 좁힌다. 결과는 비슷하고(에이전트의 유효 접근 ≤ 사용자), 구현이 다르다(프록시 주입 / 신원 3분할 + 파라미터 바인딩). 두 소스는 서로를 모른다.
- [[multiplayer-agent-context]] — 여러 사람이 한 에이전트를 쓸 때 에이전트가 **자기 신원**을 가지면 권한 상승이 난다. 이 개념의 "에이전트 신원은 최종 사용자 범위로"가 그 대응책이다.
- [[agent-governance-layers]] ①층(결정론적 접근 제어)의 **신원 축**이다.

## ⚠️ 미해결

- **에이전트 신원을 누가 발급·관리하는가** — 소스는 개념만 말하고 IAM 구현은 없다.
- 에이전트가 **여러 사용자를 순차로** 대리할 때 신원 전환은? ([[multiplayer-agent-context]]와 같은 빈자리)
- 애플리케이션 파라미터가 **틀렸을 때** — 사실적 제약이 사실이 아니면? 소스에 없다.

## References

- [[tech-bridge-build-time-vs-runtime-tools]] (first-seen) · [[averi-kitsch]]
- 관련: [[bound-parameters]] · [[confused-deputy-attack]] · [[credential-injection-outside-sandbox]] · [[agent-governance-layers]] · [[agentic-misbehavior]]

## 네트워크 연결 층에서 붙는 신원 — 에이전트 인스턴스별 node ID (2026-10-17 · [[tech-bridge-tailscale-aperture-ai-without-lock-in]])

[[remy-guercio|Remy Guercio]]([[tailscale|Tailscale]]): *"every connection that's now made over that tailnet uh comes with the identity of the machine or the user on the other side."*(09:58~10:05) 신원은 두 종류다. 하나는 기기 태그와 그 아래 인스턴스다: *"Hey, this is a machine ID. This is a PR review bot. (…) a separate node ID underneath that says the instantiation of that PR review bot."*(10:07~10:15) 다른 하나는 사용자다: *"it's just me using Cloud Code[=Claude Code] on my laptop"*(10:17~10:20).

이 페이지의 세 신원(사용자·애플리케이션·에이전트)을 **네트워크 연결 층에서** 붙이는 판본이다. 에이전트 신원이 *인스턴스* 단위까지 내려간다는 점이 새롭다. [[ai-gateway]]가 이 신원으로 모델 접근·예산·커넥터 권한을 정한다. ⚠️ 벤더 진술이고 위협 모델(신원 위조, 사용자 대리 실행 시의 confused deputy)은 다루지 않는다.

## 2026-12-26 — 신분증에 더해 자격증 ([[tech-bridge-ibm-eight-ai-predictions-2027]])

한국어 해설(내레이션 + IBM 영상 영어 원음 발췌, 인용은 모두 ko-orig). ⚠️ 예측이고, 원본 영상은 열지 않았다.

- [[aaron-baughman|Aaron Baughman]](신규)의 예측(내레이션 전달). 회사 한 곳의 AI 신분이 수만 개 규모로 는다. 지금은 *"문이 열려도 누가 열었는지 가려내기 어렵죠."*(07:49~07:51)
- 신분증이 답하는 것: *"주인이 누구인지, 어떤 도구를 만질 수 있는지, 무슨 일까지 되는지가 확인됩니다."*(07:55~08:00)
- 새로운 것은 신원과 **실력** 을 가르는 층이다: *"그런데 신분증만 봐서는 실력을 알 수 없습니다."*(08:00~08:03) 업무 기록으로 자격증을 주고, 기록이 쌓이면 더 큰 일을 맡긴다. → [[agent-trust-curve]]
- ⚠️ 누가 발급하고 무엇을 기준으로 삼는지, 모델이 바뀌면 자격이 이어지는지는 나오지 않는다.

## 2026-12-29 — 봇이 봇을 부를 때 누구의 계정으로 실행하나 ([[tech-bridge-matt-palmer-assistant-to-software-factory-three-levels]])

한국어 해설(인용은 ko-orig, `원본` 표시는 [[matt-palmer|Matt Palmer]] 영상의 영어 자동 자막). 만든 회사 사람의 시연이다.

- 봇마다 신원과 주인이 다르다. 원본: *"We have different identities for these bots. They're actually owned and maintained by different teams"*(원본 16:04~16:09)
- 해설이 화면에서 읽은 조건: *"여기선 코드를 고치는 AI를 사람의 계정으로 실행해야 합니다."*(08:58~09:02) 그래서 오류 담당 봇이 시작해도 되는지 묻는다.
- 봇의 호출은 **요청** 이고 실행 권한은 사람 계정에서 나온다. 손님 글이 봇 둘을 거쳐 코드 수정까지 가는 길을 여기서 끊는다(위키의 읽기). ⚠️ 원본의 말에는 이 조건이 없다.

## 2027-01-02 — 내 계정으로 에이전트 열을 돌리지 말라 ([[tech-bridge-jeff-crume-cybersecurity-trends-2027]])

한국어 해설(시각만 붙은 인용은 ko-orig, `원본` 표시는 IBM Technology 영상의 영어 자동 자막, 그 밖의 표시는 웹 원문).

[[jeff-crume|Jeff Crume]]의 비유는 관리자와 팀원이다. 열 사람이 한 관리자 밑에서 일한다고 해서 *"that doesn't mean that all 10 of those people should be able to do everything that that manager is authorized to do."*(04:21~04:26)

- 해설의 예: 메일을 읽는 AI에는 메일만 연다. 속더라도 돈을 보낼 수는 없다.
- 원본이 더한 것: 이런 신원은 대개 잠깐 쓰고 버리는 것이라 만들고 없애는 일이 쉬워야 한다.
- 프로그램에 적어 둔 비밀번호는 그 프로그램을 본 사람이 가져간다.

이 페이지의 *에이전트 ≠ 애플리케이션* 에 더해 **에이전트 ≠ 나** 를 말하는 판본이다.
