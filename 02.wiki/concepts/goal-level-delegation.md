---
title: Goal-Level Delegation
type: concept
category: pattern
tags: [delegation, abstraction, slack-agent, claude-code, trust]
related: [harness-pruning, dynamic-workflows, persistent-agent-teams, token-roles, intent-alignment, openai-astra, flaky-tests, software-factory, bare-model-baseline, directions-of-ambition]
first-seen: tech-bridge-claude-code-team-workflow
sources: [tech-bridge-claude-code-team-workflow, tech-bridge-altman-astra-hardware, tech-bridge-altman-agi-superintelligence, tech-bridge-one-designer-plus-ai, tech-bridge-zuckerberg-muse-in-daily-use, tech-bridge-knowledge-agents-not-coding-agents, tech-bridge-sandeep-swadia-personal-ai-agent, tech-bridge-codex-agents-that-dont-quit, tech-bridge-karpathy-hackertube-two-hours-five-words, tech-bridge-walden-yan-cognition-no-laptop-development, tech-bridge-simon-willison-coding-solved-why-harder, tech-bridge-owain-lewis-deleted-all-claude-code-skills, tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps, tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day, tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now, tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious]
created: 2026-09-05
updated: 2026-12-28
---

# Goal-Level Delegation

**개별 도구 호출과 녹취록을 지켜보는 대신 목표를 통째로 맡기고, 에이전트가 언제 무엇을 보고할지 스스로 정하게 하는 위임 수준.** [[anthropic|Anthropic]] Claude Code 팀의 증언에서 나왔다 → [[tech-bridge-claude-code-team-workflow]].

> 우리가 예전에는 **녹취록에 너무 신경을 쓰고, 개별 도구 호출이나 모델이 내리는 모든 결정에 신경**을 썼지만, 이제는 좀 더 넓은 시각으로 **"나는 목표가 있고, 이 목표를 달성하고 싶다"** 라고 생각하며 그 목표를 **모델에게 맡겨** 달성하게 된 것 같습니다.

## 측정된 형태

- 팀 업무의 **70~80%** 가 [[claude-tag|Claude Tag]]에서 일어난다.
- 나머지 20%는 *"세부적인 부분을 수정하거나 Claude를 **세밀하게 관리**하고 싶을 때"* 다른 표면으로 간다.
- 문제의 크기가 바뀌었다 — *"**'이 클래스를 구현하세요'와 같은 단순한 문제들과는 차원이 다릅니다.**"*

즉 완전 위임이 아니라 **기본값이 위임이고 예외적으로 내려간다.**

## 무엇을 포기하는가

이 패턴의 비용이 솔직하게 기록돼 있다.

> 본질적으로 **내면의 독백은 Slack에서 여러분에게 보이지 않습니다.** (…) 그 추상화 때문에 **처음에는 좀 어렵게 느껴졌어요. Claude가 생각하는 모든 것을 내가 직접 볼 수 있는 게 아니라는 걸** 깨달았죠.

전체 녹취록은 **링크로 따로** 남아 있지만 기본 표면에서는 빠진다.

## 무엇을 얻는가

> 하지만 **Claude가 언제, 무슨 말을 할지 스스로 선택한다는 점에서 정말 자유로워진 것 같기도** 해요. 그리고 저는 그 도구가 어떤 도구를 호출하는지, 어떤 매개변수를 보내는지와 같은 **세부적인 사항은 생각하지 않고** 있습니다.

**보고의 타이밍과 형식을 에이전트가 정한다**는 것이 핵심이다. [[adaptive-response-format]]이 응답 형식 선택을 지능의 일부로 본 것과 같은 발상이, 여기서는 *언제 말할지*까지 확장된다.

## 전환의 조건 — 모델 품질

이것은 취향의 문제가 아니라고 못 박는다.

> **지금 모델들이 충분히 좋다**는 걸 알았어요. (…) **녹취록을 자세히 검토할 필요 없이.** 마치 '아, 이 모델들이 이제 정말 좋아지고 있구나'라는 생각이 들면서 **강제적으로** 그렇게 된 것 같아요.

즉 위임 수준은 설계 선택이 아니라 **모델 능력의 함수**다. [[harness-pruning]]과 같은 논리의 다른 면이다 — 모델이 좋아지면 하네스는 줄고 위임 단위는 커진다.

## 무엇이 신뢰를 대신하는가

녹취록을 안 보는 대신 **다른 곳에서 확신을 얻는다.**

| 대체물 | 형태 |
|---|---|
| **검증 산출물** | *"PR을 생성하면, **테스트를 거쳐 결과물이 어떻게 보일지 스크린샷**을 보내줍니다"* |
| **결정론적 구조** | 에이전트가 오케스트레이션을 **for 루프 코드**로 쓰면 *"항목 중 하나라도 건너뛰지 않겠구나"* |
| **test-time compute** | *"**자신감을 키우는 방법은 바로 test-time compute를 문제에 투입하는 것**"* |
| **맥락의 근접성** | Slack에 팀의 *"모든 결정들"* 이 이미 있어 에이전트가 스스로 찾아본다 |

**녹취록 감시를 없앤 자리를 산출물 검증이 메운다**는 것이 이 패턴의 실제 구조다. 감시를 그냥 없앤 게 아니다.

## 위임 수준이 한 번 더 오르는 순간

소스에 기록된 장면이 이 개념의 상한을 보여준다.

> 처음에는 '**내 아이디어가 있으니 이걸 실행해 달라고 요청**해야겠다'라고 생각했지만, '잠깐, **Claude에게 퍼널을 개선해 달라고 요청**해 보자'라고 생각했습니다. (…) **좀 더 높은 차원에서 논의해 보고 싶습니다.**

*해결책을 지시*하는 것에서 *문제를 넘기는* 것으로 한 층 더 올라간다.

## 위키에서의 좌표

[[token-roles]]가 토큰이 하는 일을 역할로 나눴다면, 이 개념은 **사람이 보는 층위**를 올린다. [[tech-bridge-grokbot-agent-teams]]의 "엔지니어=에이전트 매니저"가 조직 비유였다면 여기는 **인터페이스 수준의 구체적 형태**다.

⚠️ 전제 조건이 있다 — 맥락이 이미 쌓인 표면(Slack)과 강한 검증 문화. *"특히 저희 팀은 **검증에 많은 신경을 써왔거든요.**"* 이 둘 없이 위임 단위만 키우면 신뢰의 대체물이 없다.

## 소비자판 — "게으른 사용자" (2026-09-06 · [[tech-bridge-altman-astra-hardware]])

이 패턴이 팀 안에서 측정된 것(70~80%)이었다면, [[sam-altman|Sam Altman]]은 같은 것을 **소비자 요구 사양**으로 말한다.

> 저는 **굉장히 게으른 사용자**라서 *'사용자 컴퓨터 연결'* 같은 걸 클릭하고 싶지 않아요. 설정을 복잡하게 하거나 **커넥터를 여러 개 연결하는 것도 싫어요.** 그냥 내 컴퓨터를 써서 그 일을 해.

> 모델에게 원하는 작업을 지시하고 **아이들과 놀다가 30분 후에 돌아오면 모든 게 준비되어** 있더라고요.

Claude Code 팀이 *녹취록을 안 본다*고 했다면 여기서는 *모드·탭도 안 고른다* — *"지금 어떤 탭에 있는지 생각할 필요도 없고, 어떤 모드인지 생각하고 싶지도 않아요. AI가 새로운 수학을 발견할 만큼 똑똑하다면, 스스로 직관적으로 무엇을 해야 하는지 알 수 있을 거예요."* [[adaptive-response-format]]이 응답 형식을, 이 페이지가 보고 타이밍을 모델에 넘겼다면, 이제 **작업 표면의 선택**까지 넘어간다.

위임 단위의 또 다른 척도가 **세션 길이**다 — [[tech-bridge-altman-agi-superintelligence]]: *"ChatGPT 작업 세션을 34시간 동안 돌리고 논문 2,000편"*, *"많은 사람들이 하루 이상 작동하도록 만들 수 있습니다."* 그리고 반대쪽 끝의 **20분짜리 승리**(우체국 양식을 [[codex|Codex]]에 맡기기). 위임 단위가 커지는 것과 작은 위임이 흔해지는 것이 동시에 일어난다.

**전제 조건이 같다.** 이 페이지는 *모델 품질*을 전환 조건으로 두었고, Altman도 컴퓨터 사용이 [[openai-astra|Astra]]에서 *"인간 수준에 도달한 것 같은"* 뒤에야 이렇게 됐다고 한다 — *"항상 너무 느리거나 제대로 작동하지 않았어요."* ⚠️ 체감 진술. 그리고 이 페이지의 *"녹취록 감시를 없앤 자리를 산출물 검증이 메운다"* 에 해당하는 것이 소비자 쪽에는 **없다** — Altman은 무엇이 신뢰를 대신하는지 말하지 않는다. [[intent-alignment]]에서 그가 *"의도를 이해하고 안정적으로 실행하는 능력이 병목"* 이라 한 것이 그 빈칸의 이름이다.

## ⭐ 2026-09-20 — "목표"조차 사람이 한 번 쪼갠 결과다

[[benjamin-clavie|Benjamin Clavié]]가 [[tech-bridge-knowledge-agents-not-coding-agents]]에서 이 페이지가 세운 사다리 밑에 **한 칸을 더 그린다.**

> 우리가 인지하지 못하는 사이에 **코딩 에이전트와 상호작용할 때, 에이전트에게 매우 [좁은] 작업만 부여하기 때문입니다.** (…) **모든 것이 항상 특정 티켓의 기능이나 당면 과제에 관한 것입니다.** (04:24~04:41)

> **코드에서는, [Claude Code]를 사용할 때 여러분이 그 작업을 직접 하고 있습니다. 여러분은 이미 쿼리를 쪼개 놓았고, 무엇을 하고 싶은지 알고 있으며, [Linear] 티켓 같은 걸 가지고 있죠.** (12:06~12:19)

**즉 "목표 수준 위임"의 목표는 이미 분해의 산출물이다.** [[plan-to-ticket-pipeline]]·[[sprint-contract]]·[[intent-md]]가 전부 **사람이 하는 그 분해 노동의 형태**이고, 이 위키는 그것을 *에이전트에게 잘 건네는 법*으로만 읽어 왔다.

**그리고 개방형 문제에는 그 산출물이 없다** — *"현실에서는 아주 개방적인 문제를 가진 고객이 있고, 여러분이 직접 그것을 쪼개야 하고, 여러분의 에이전트도 스스로 그것을 쪼개야 합니다"*(12:19~12:28). → [[orchestrator-searcher-split]]이 그 분해를 **에이전트 안으로 옮기는** 처방이고, [[knowledge-agents-vs-coding-agents]]가 왜 코딩에서만 그것이 불필요했는지를 설명한다.

## References

- [[tech-bridge-claude-code-team-workflow]] — first-seen
- 관련: [[claude-tag]] · [[harness-pruning]] · [[dynamic-workflows]] · [[adaptive-response-format]] · [[token-roles]]
- [[tech-bridge-altman-astra-hardware]] · [[tech-bridge-altman-agi-superintelligence]] — 소비자판 (Sam Altman, 2026-09-06)

## 개인 생활에서의 형태 — 준비 완료 상태를 맡긴다 (2026-09-17)

[[tech-bridge-zuckerberg-muse-in-daily-use]]가 같은 위임 수준을 **업무가 아니라 생활**에서 보여 준다. 네 사례(베이킹·로봇·등산 허가·MMA 코칭)의 공통 구조는 이렇다:

**목표 → 조사 → 외부 서비스에서 실물 조달 → 사람이 할 순간에 준비 완료.**

> 저는 그저 **그게 다 배송돼 있어서, 딸과 베이킹하러 앉을 때 모든 게 준비돼 있기를** 바랄 뿐입니다. (03:26~03:34)

앞 편([[tech-bridge-zuckerberg-muse-personal-agent]])이 같은 사례를 **지시문**으로 재현한 것(*"매 주말마다 …세팅해 줘"*)과 대비하면 차이가 보인다 — **이 편은 산출물이 아니라 상태를 위임의 단위로 말한다.** [[outcome-engineering]]과 같은 방향이되 대상이 코드가 아니다.

MMA 사례가 한 칸 더 간다 — *"카메라를 지켜보다가 **라운드 사이에** 피드백을 달라"* 는 **트리거 시점까지 맡긴 것**이고, 화자는 결과를 통제하지 않는다(*"좀 더 동기 부여가 되는 장면을 골라 줄 순 없었어?"*).

⚠️ **실패 사례가 없어 위임의 경계가 어디서 깨지는지 알 수 없다.**

## 일상 프롬프트의 목표 수준 (2026-11-06 · [[tech-bridge-sandeep-swadia-personal-ai-agent]])

[[sandeep-swadia|Sandeep Swadia]](설명란 근거)가 임대차 계약 검토 프롬프트를 설명하며 이 패턴을 그대로 말한다: *"you're giving objectives, not just instructions, goals, not just guidance."*(10:28~10:33) 같은 프롬프트의 *"And show me the exact clauses."*(10:36~10:39)는 목표만 주지 않고 **확인할 근거를 함께 요구**한다. 위임의 경계를 둔 작은 사례다(위키의 읽기). ⚠️ 위 절의 유보대로 실패 사례는 여기에도 없다.

## 같은 사람의 1년 비교 — 절차형 7시간 vs 목표 · 규칙 · 한계형 6주 (2026-11-15 · [[tech-bridge-codex-agents-that-dont-quit]])

[[aaron-friel|Aaron Friel]](OpenAI, 철자 추정)은 DevDay 2025에서 [[codex|Codex]]를 7시간 일하게 한 프롬프트에 예시 코드 · 라이브러리 · 구현 순서를 다 적고 계획서 검토 후에야 시작시켰다. DevDay 2026의 6주 실험은 약 200단어 — 코드도 고치는 법도 없이 **일하는 규칙**(근무 시간 외 메시지는 모아 두기 · CI는 시간당 1회 이하 · 테스트 돌리는 법은 직접 알아내기)만 있었다. *"목표와 원하는 결과, 그리고 무엇을 아끼고 무엇을 포기할지만 말해주고 단계는 모델이 알아서 찾게 합니다."*(01:48~01:52) (해설) 맺음: *방법이 아니라 목표와 규칙 그리고 한계.*

⚠️ 그 사이 모델도 바뀌었다(GPT-5.6 Sol → GPT-6.x Sol, 판독 추정) — 이 비교는 **프롬프트 방식만의 효과** 를 분리하지 않는다. → [[flaky-tests]]

## 2026-11-19 — 낱말 다섯 개의 위임과 그 조건 ([[tech-bridge-karpathy-hackertube-two-hours-five-words]])

Karpathy 해설(⚠️ 2차 전달). 목표 수준 위임의 가장 짧은 형태: 서버 주소를 주고 *"업데이트, 배포, 보안 강화, 최적화."*(04:29~04:31) — *"그러자 클로드가 전부 해냈다고 적었습니다."*(04:32~04:33)

- 왜 짧게: *"내 프롬프트는 점점 짧고 멍청해진다. 말을 덜해도 모델이 내가 뭘 하려는지 알아듣기 때문이다."*(04:05~04:10) *"너무 많이 주면 오히려 요구 사항으로 모델을 묶어버린다고 했습니다."*(04:12~04:13) — 요구를 적는 일이 정보가 아니라 **제약** 으로 작동한다는 주장이다.
- ⭐ 위 *전환의 조건 — 모델 품질* 에 붙는 문장: *"이렇게 짧게 맡기는 건 오퍼스 5.5 이상에서만 한다고 했습니다. 더 약한 모델은 이만큼 믿지 않겠다고요."*(04:57~05:02)
- 맡긴 뒤 사람이 하는 일은 지켜보기가 아니라 **이해** 다: *"모델이 잡일을 더 많이 맡을수록 사람의 일은 감독과 이해 쪽으로 올라간다."*(05:46~05:50)

⚠️ 맥락은 혼자 쓰는 사이트다. 같은 주의 Fable 5.2 종합편([[tech-bridge-fable-5-2-start-with-opus]])이 전한 처방 — 승인의 범위를 정확히 적어라 — 과는 방향이 반대로 보이지만, 그쪽은 되돌리기 어려운 행동의 승인이고 이쪽은 버려도 되는 결과물이다(위키의 읽기).

## 2026-11-22 — *일감이 아니라 직무*: 숫자 하나로 줄일 수 있는 일 ([[tech-bridge-walden-yan-cognition-no-laptop-development]])

[[cognition|Cognition]]의 [[walden-yan|Walden Yan]]이 다음 단계로 꼽은 것(한국어 해설 전달): *"에이전트에게 일감이 아니라 직무를 준다."*(05:32~05:34)

- 슬라이드의 예: 사람은 *"우리 API에 P99 응답 시간을 빠르게 해 줘."*(05:37~05:39)만 말하고, [[devin|Devin]]이 목표 수치(840ms → 500ms)를 정하고 이슈 14개와 경보 · 주간 보고를 건 뒤 *"아침마다 휴대폰으로 보고합니다."*(05:50~05:51)
- ⭐ 조건: *"숫자 하나로 줄일 수 있는 일이면 에이전트를 붙여 24시간 그 숫자를 밀게 하라는 겁니다."*(06:15~06:19)
- 사례 둘: [[nvidia|NVIDIA]] Vera Rubin 추론 튜닝(*"GPU 하나가 1분에 내는 토큰 수를 끝까지 올려라."*(06:38~06:43)) · 안드로이드 앱(*"이 기능을 옮겨라가 아니라 안드로이드를 iOS와 똑같이 유지하라."*(09:25~09:28)).
- 제품화: [[devin-bots|Devin Bots]] 출시 글의 구분 — *"일감은 바꿀 내용을 말하고 책임은 결과를 말한다고 적었습니다."*(09:21~09:23)

이 페이지의 정의(목표를 통째로 맡기고 보고 시점을 에이전트가 정한다)에 **기간이 없는 목표** 가 더해진다 — 끝나는 과제가 아니라 계속 지켜야 하는 수치 · 상태다. 사흘 전 [[grokbot|Grok Bot]] 팀의 *작업 → 목표 → 일자리* ([[tech-bridge-grok-bot-team-lightcone-ai-coworkers]])와 같은 사다리다. ⚠️ *감시를 없앤 자리를 산출물 검증이 메운다* 는 이 페이지의 조건에 대해 발표가 내놓은 것은 스크린샷 테스트 2,800여 개와 녹화 영상이고, Vera Rubin 사례에서는 *"잘 먹힌 방법은 사람 엔지니어가 마지막에 확인했습니다."*(06:48~06:50) 숫자 하나를 미는 에이전트가 재지 않는 것을 버리는 문제([[reward-hacking]] — 어제의 *시작 시간 100% 단축*)는 발표에 나오지 않는다.

## 2026-12-01 — Simon Willison: 목표를 정해 주고 도구를 쥐여 주면 닿을 때까지 돈다 ([[tech-bridge-simon-willison-coding-solved-why-harder]])

한국어 해설(내레이션 전달, 대담 원음의 글자는 캡션에 0 — 원음 자리 세 곳은 한국어 번역 투 캡션으로만 남았고 나머지 발췌 자리 열세 곳 약 5분 25초 — 영상의 45%가 무캡션).

- 루프: *"개발자의 하루는 루프입니다. 만들 것을 정하고 만들고 테스트하고 고칩니다."*(01:19~01:23) *"이 루프를 이제 AI가 몇 시간이고 지치지 않고 돌립니다."*(01:23~01:25)
- **목표 + 도구**: *"그래서 목표를 정해주고 도구만 쥐어주면 AI는 거기 닿을 때까지 돕습니다."*(01:27~01:31) ⚠️ *돕습니다* 는 *돕니다* 로 읽힐 만하다(판독 미정).
- 재미를 목표로: *"사이먼이 넣은 프롬프트는 이 한 줄이 전부였습니다. 이거 재미없어. 재밌게 만들어."*(05:00~05:04) *"목표는 재미, 도구는 플레이 테스트. 아까 그 루프가 그대로 돈 겁니다."*(05:05~05:07) ⚠️ 그 사이 무엇이 벌어졌는지(04:01~05:00)는 무캡션.
- 경계: *"스펙을 받아 코드로 옮기는 일. 정해진 목표가 있는 AI가 가장 잘하는 루프입니다."*(09:56~09:59) *"하지만 무엇을 바꾸고 싶은지, 왜 바꾸고 싶은지는 스스로 정하지 않습니다."*(11:27~11:30)

목표가 *재미* 처럼 검증하기 어려운 것이어도 도구(플레이 테스트)가 있으면 루프가 돈다는 사례이고, 동시에 **목표가 이미 정해진 일이 가장 먼저 넘어간다** 는 경고다 — 위임의 반대편에 남는 것은 목표를 정하는 일이다.

## 2026-12-22 — 마이크로매니지먼트는 모델의 창의를 묶는다 (Owain Lewis · [[tech-bridge-owain-lewis-deleted-all-claude-code-skills]])

한국어 해설(내레이션 + 원음 발췌 네 곳 약 55초가 두 트랙에 영어로 잡힘, 무캡션 구간 없음).

- 원음: *"So the bad way to manage people is to micromanage them and tell them exactly how to do every single task."*(02:18~02:22) *"As models get more capable and as people get more capable, this is a terrible way to to basically manage things in general because you're constraining the creativity of that person or that model"*(02:24~02:32) *"and you're missing out on potential ways to solve the problem that you didn't think of yourself."*(02:34~02:38)
- 맥락: 모델이 이미 아는 일(git worktree)까지 절차를 적은 스킬을 붙이는 대신, 알려줄 것은 *"우리 팀이 그 폴더를 어디에 두기로 했는지 같은 사정"*(02:10~02:13)이라는 대목.

방법이 아니라 사정과 목표를 주라는 쪽 — 스킬 설계에 적용된 형태다 → [[bare-model-baseline]](신규)

## 2026-12-22 — 쪼개는 버릇을 버려라: 느낌을 적은 한 문단 ([[tech-bridge-addy-osmani-how-i-use-claude-code-to-build-apps]])

[[addy-osmani|Addy Osmani]]의 X 글 해설. 한국어 해설(내레이션 전달 — 원본이 X 글이라 원음 발췌는 없다. 무캡션은 예고편 장면 한 곳뿐).

- *"사람들은 대부분 클로드가 할 수 있는 일의 일부만 시킨다고 합니다."*(00:22~00:25) *"예전 AI는 약해서 일을 잘게 쪼개줘야 했습니다. 모델은 좋아졌는데 쪼개는 버릇은 그대로 남았다는 거죠."*(00:25~00:32)
- 한 문단: *"햇빛 비치는 정상에서 출발해 오로라 아래 마을로 들어갈 것. 큰 점프는 정말 크게 느껴질 것."*(00:39~00:43) *"프레임워크나 물리 엔진 이야기는 한 마디도 없습니다. 대신 놀 때 어떤 느낌이어야 하는지를 적었죠."*(00:49~00:56)
- 막히면: *"클로드에게 나를 인터뷰해 달라고 하면 됩니다. 내가 답하지 못한 질문이 만들기 전에 정해야 할 일이거든요."*(01:35~01:41)
- 맡길 때의 기준: *"결과를 보며 자꾸 바꾸고 싶으면 옆에 있고 무엇이 끝인지 말할 수 있으면 넘깁니다."*(07:10~07:16)

목표를 *느낌* 으로 적고 구현 결정은 모델이 채우게 한다 — *"이런 자잘한 결정을 클로드가 알아서 채운 겁니다."*(01:01~01:06) 단, 끝을 말할 수 있어야 넘긴다는 단서가 붙는다.

## 2026-12-25 — *영원히 건강하게*: 끝이 없는 목표 ([[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- [[boris-cherny|Boris Cherny]]: *"now my prompts are things like keep the codebase healthy and keep doing it forever."*(01:47~01:51) 계획도 함께 세우지 않는다: *"I just tell it broadly to do stuff."*(02:28~02:29)
- 이 페이지의 목표는 대개 닿으면 끝난다. 이것은 **유지** 하는 목표라 완료 조건이 없다. ⚠️ 무엇을 건강으로 보는지, 누가 확인하는지는 캡션에 없다.

## 2026-12-28 — 목적지는 말하고 핸들은 맡긴다 ([[tech-bridge-boris-cherny-twelve-ways-i-use-claude-code-now]])

한국어 해설(내레이션 전달, 인용은 ko-orig). 바탕은 [[boris-cherny|Boris Cherny]]의 X 글이고 위키는 열지 않았다.

- 나쁜 예는 걸음을 적은 지시, 좋은 예는 *"됐다 안 됐다 하는 테스트의 근본 원인을 고쳐줘."*(04:44~04:48)로 시작하는 두 문장이다.
- ⭐ 목표 말고도 적어 줄 것이 남는다: *"어떤 자료를 볼지, 얼마나 꼼꼼히 할지, 얼마나 자주 할지요."*(04:59~05:03) 12-25 절의 *넓게 말한다* 를 좁혀 주는 단서다.

## 2026-12-28 — 고르는 일에서 능력을 갖춰 주는 일로 ([[tech-bridge-felix-rieseberg-unreasonable-goals-more-ambitious]])

한국어 해설(내레이션 + 인터뷰의 영어 원음 발췌, 인용은 모두 ko-orig). 인터뷰는 열지 않았고 [[felix-rieseberg|Felix Rieseberg]]의 블로그 글(2026-10-13)은 원문을 열었다.

- 오류를 하나씩 넘기던 때에는 다음 일을 늘 사람이 골랐다. 목표를 앱이 꺼지지 않는 것으로 올리자: *"My work became increasingly giving Claude abilities that it didn't have before."*(03:28~03:32)
- Claude가 요청한 것: *"I need a Windows computer. Very reasonable request."*(03:37~03:40) 원문의 준비물은 오류 보고서 접근, 버전과 커밋의 연결, 세 운영체제의 컴퓨터다.
- 위임이 거저가 아니라는 말도 있다: *"it ended up being a decent amount of work on my part, right?"*(03:18~03:21)
- 한계(원문): *Claude, go make money* 같은 부탁은 2026년에는 대부분 되지 않는다. → [[directions-of-ambition]](신규)
