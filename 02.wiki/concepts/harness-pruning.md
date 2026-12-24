---
title: Harness Pruning
type: concept
category: pattern
tags: [harness, claude-code, model-capability, deletion, anthropic]
related: [agent-harness-design, harness-engineering, self-harness, skill-self-improvement, tools-and-context-over-harness, human-readable-folder, capability-time-window, computer-over-toolbox, prompt-debt]
first-seen: tech-bridge-claude-code-team-workflow
sources: [tech-bridge-claude-code-team-workflow, tech-bridge-bm25-agentic-search, tech-bridge-lopopolo-agent-harness, tech-bridge-runlayer-self-improving-skills-mcp, tech-bridge-lee-robinson-always-on-agents, tech-bridge-jediah-katz-harness-whats-left, tech-bridge-anthropic-fold-subagents-into-skills, tech-bridge-lance-martin-old-prompts-make-claude-worse, tech-bridge-thariq-shihipar-human-folder-unacceptable, tech-bridge-armin-ronacher-workshop-before-software-factory, tech-bridge-lauren-tan-restate-in-own-words-skills, tech-bridge-ishaan-dey-judgement-is-the-last-job, tech-bridge-philipp-schmid-deleted-90-percent-harness, tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses, tech-bridge-boris-cherny-lex-fridman-unship-claude-code]
created: 2026-09-05
updated: 2026-12-24
---

# Harness Pruning

**모델이 좋아지면 그 모델의 결함을 메우려고 만들었던 하네스 기능을 지우는 것.** [[anthropic|Anthropic]] Claude Code 팀의 1인칭 증언에서 나왔다 → [[tech-bridge-claude-code-team-workflow]].

전제가 되는 하네스관이 먼저다.

> 이러한 기능들을 하네스에 내장하는 것은 **현재 모델이 가지고 있는 몇 가지 오류 모드를 보완하기 위한 것**입니다.

이 정의를 받아들이면 결론이 따라 나온다. **결함이 사라지면 보완물도 사라져야 한다.**

> 모델이 더 좋아짐에 따라, 이제 우리는 **"이 모든 기능들은 더 이상 필요하지 않네요. 없애버릴 수 있겠어요."** 라고 말할 수 있는 **자유가 생겼습니다.**

## 사례 1 — todo 리스트

Sonnet 3.5 시절 모델은 **장기 시야가 없었다**.

> 당신이 로봇에게 다섯 가지 일을 시키면, 로봇은 **세 가지만 하고는 그냥 포기해** 버릴 거예요.

todo 리스트가 그것을 고쳤고 *"정말 잘 됐어요."* 그리고 1년 뒤:

> **1년 후에는 마치 사라진 것처럼 되어버렸죠. 이제 할 일 목록이 딱히 필요 없는 것처럼요.** 좀 더 **복잡한 메모리 상태** 같은 게 있고, 그런 것들을 믿고 의지할 수 있다는 거죠.

## 사례 2 — AskUserQuestion

설계에 *"정말 오랜 시간이 걸렸"* 고 모델이 그 도구를 제대로 부르게 만드는 것이 *"정말 어려웠"* 던 도구다. 성공한 뒤 밀려났다.

> 최근에는 **그 도구를 거의 사용하지 않게 됐어요.** 제가 **아티팩트를 생성했는데, 그 아티팩트가 저에게 질문을 하더군요.** (…) **"이 도구는 전에는 겨우 하던 일을 이제는 할 수 있게 됐네."**

**전용 도구가 범용 능력에 흡수된 사례**다. [[adaptive-response-format]]이 예측한 방향 — 형식 선택 자체가 지능의 일부가 되면 형식을 강제하는 도구는 불필요해진다.

## 원칙

> 이건 **여러분이 만들어내는 것들에 대해 너무 집착하지 말아야 한다**는 걸 보여주는 완벽한 예시 같아요. 왜냐하면 그런 것들은 **꽤 빨리 사라질** 테니까요.

전제 조건은 변화 속도다 — 기반 기술이 *"**2개월마다 근본적으로 바뀌는**"* 것 같고 *"시간이 흐를수록 그 변화가 압축"* 된다.

## 지우기만 하는 것은 아니다 — 균형추

pruning은 축소가 아니라 **재배치**다.

> 이제 우리는 (…) **훨씬 더 크고 어려운 작업**을 하고 있다는 점입니다. 그리고 **작업 범위가 바뀌면서 우리가 필요로 하는 도구들이 다르게 보이기 시작**하는 것과 같습니다.

즉 모델이 좋아질수록 하네스가 얇아지는 게 아니라, **하네스가 붙는 층이 위로 올라간다.** 토큰 수준의 교정이 사라진 자리에 목표 수준의 위임([[goal-level-delegation]])과 오케스트레이션([[dynamic-workflows]])이 들어온다.

## 조직적 함의

이 방식은 팀 구조를 요구한다.

> **권한 시스템을 재작성**하고 결과물을 만드는 등의 작업을 **동시에 진행할 수 있는 소규모 팀**이 필요합니다.

지울 수 있으려면 지울 권한이 한곳에 있어야 하고, 큰 변화를 *"아주 빠르게"* 만들 수 있어야 한다.

## 위키에서의 좌표

이 개념은 [[agent-harness-design]]과 [[harness-engineering]]에 **시간 축**을 넣는다. 기존 위키의 하네스 논의는 전부 *"무엇을 만들 것인가"* 였고 *"무엇을 언제 지울 것인가"* 는 비어 있었다.

| | 무엇이 바뀌는가 | 방향 |
|---|---|---|
| **harness-pruning** | 모델 향상 → 하네스 | **축소·상승** |
| [[self-harness]] | 하네스가 자기 자신 | 확장 |
| [[skill-self-improvement]] | 실패 관찰 → 스킬 | 확장(사람 게이트) |

[[self-harness]]와는 방향이 반대라는 점이 특히 기록할 만하다 — 그쪽은 하네스가 스스로 자라고, 여기서는 **외부(모델)의 향상이 하네스를 줄인다.**

## ⚠️ 유보

- *"과장된 시간의 방"* 이라는 자기 규정처럼, 이 팀은 **모델 개발자와 같은 조직**에 있어 모델 변화를 가장 먼저 안다. *"대부분의 제품들이 이렇게 유통기한이 짧지는 않을 것 같아요."*
- 언제 지워도 되는지 판단하는 **기준·절차는 소스에 없다.** 사후 회고로만 이야기된다.

## ⭐ 2026-09-20 — 같은 사실의 반대면

[[tech-bridge-bm25-agentic-search]]의 [[jo-bergum|Bergum]]이 **이 페이지가 비용으로 본 것을 레버로 쓴다.**

> **모든 최첨단 LLM 기업들이 코딩, Bash, 도구 사용에 맞춰 모델을 최적화하고 있기 때문입니다. 그러니까 여러분이 처음부터 끝까지 수행하는 작업을 그런 방향으로 진행시키면, 새로운 모델이 나올 때마다 그 모델이 더 나은 성능을 보여줄 거라는 걸 알 수 있잖아요?** (14:06~14:22)

→ [[ride-the-optimization-trajectory]]

| | **이 페이지** | [[ride-the-optimization-trajectory]] |
|---|---|---|
| 모델 진화는 | 하니스를 **dead weight로 만든다** | 시스템을 **공짜로 개선한다** |
| 대응 | 주기적으로 **덜어낸다** | 처음부터 **궤적 위에 얹는다** |
| 위험 | 덜어내지 않으면 짐이 된다 | **궤적이 바뀌면 통째로 틀린다** |

**같은 전제 위에 서 있다** — *모델은 계속 좋아지고 하니스의 가정은 낡는다*. 결론이 갈리는 지점은 **가정을 어느 방향에 거느냐**다: 모델이 **못 하는 것**에 걸면 낡고, 모델이 **점점 잘하게 될 것**에 걸면 자동으로 개선된다.

⚠️ 화자 스스로 이것을 **"편법(hack)"** 이라 부르고 한시적임을 명시한다 — *"AGI가 등장하면 그들은 그냥 브라우저를 쓸 수도 있겠죠"*(14:24~14:28).

## 지우는 단위가 프롬프트 문장으로 — prompt-audit (2026-11-09 · [[tech-bridge-lance-martin-old-prompts-make-claude-worse]])

한국어 해설이 전한 [[lance-martin|Lance Martin]]의 말: *"렌스마틴은 프롬프트에도 코드처럼 빚이 쌓인다고 말합니다."*(00:59~01:01) 옛 모델용 *단계별로 생각해라 · 두 번 확인해라*가 새 모델에선 *"문자 그대로 따르느라 토큰을 더 쓰죠."*(01:12~01:13) → [[prompt-debt]](신규)

- 이 페이지의 ⚠️ 유보(*지워도 되는지 판단하는 기준 · 절차는 소스에 없다*)에 대해 **도구 + 평가** 한 쌍이 처음 나왔다: 찾기는 `/claude-api prompt-audit`, 확인은 학습/시험 분할의 `hillclimb`([[climbable-eval]]).
- 수치(⚠️ 벤더 자기 실험): 모델 교체만으로 비용 약 18% ↓, audit 한 번에 9% 더 ↓, 정확도 약 2%p ↑(01:58~02:05). 손수 짠 스크래치패드가 내장 생각과 부딪혀 도구 호출을 실행하지 않은 사례는 *스캐폴드가 해가 된다*의 구체 예다.
- 같은 사람이 공저한 05-25 [[anthropic-managed-agents]]의 *하네스는 가정의 다발이고 가정은 낡는다*가 반 년 뒤 프롬프트 층으로 내려온 셈이다.

## References

- [[tech-bridge-claude-code-team-workflow]] — first-seen
- 관련: [[agent-harness-design]] · [[harness-engineering]] · [[self-harness]] · [[goal-level-delegation]] · [[adaptive-response-format]]

## 2026-09-23 — 지울 것을 애초에 만들지 않는다

[[tech-bridge-lopopolo-agent-harness]]의 [[ryan-lopopolo|Lopopolo]]가 **같은 전제에서 더 앞선 처방**을 낸다.

> **주변에 지나치게 많은 지원 체계를 구축하면, 실력이 향상될수록 불필요하게 그들의 발전을 제약하게 됩니다.** 그리고 이런 물건들을 버리기 싫다는 생각 때문에 **일종의 매몰 비용 오류**에 빠지게 됩니다. (16:26~16:36)

→ [[tools-and-context-over-harness]]. 이 페이지가 *"무엇을 언제 지울 것인가"* 라면, Lopopolo는 **지워야 할 것(모델 결함 보완)을 하네스에 넣지 말고, 낡지 않는 것(도구·문서)만 쌓으라**고 한다. 그리고 이 페이지의 ⚠️ 유보 — *지울 권한이 한곳에 있어야 한다*(Anthropic 팀은 하네스를 소유한다) — 에 대한 **사용자 쪽 답**이기도 하다: 하네스를 소유하지 않는 사람은 지울 수 없으니 **처음부터 거기에 걸지 않는다.** ⚠️ 매몰 비용이라는 **심리적** 원인을 처음 명시한 소스다.

## 반대 방향의 주장 — 스킬은 모델 교체를 견딘다? (2026-10-13 · [[tech-bridge-runlayer-self-improving-skills-mcp]])

> ⚠️ **긴장.** 이 페이지는 하네스 기능을 *"현재 모델이 가지고 있는 몇 가지 오류 모드를 보완"* 하는 것으로 보고, 모델이 좋아지면 지운다. [[rafal-wilinski|Rafal Wilinski]]([[runlayer|Runlayer]])는 반대로, 증류한 스킬이 *"resistant against model intelligence deprecation"*(17:19~17:25)이라며 지능을 빌린 동안 절차를 남기라고 한다. 그의 사례 스킬은 **Sonnet 4.6의 실패에서** 증류됐다(12:36~13:16). 다음 모델에서 그 스킬이 불필요하거나 방해가 되는지, 언제 은퇴시키는지는 다루지 않는다. 두 입장은 *모델 결함 보완물*(지운다)과 *회사 고유 절차*(남긴다)를 구분하면 양립할 수 있지만, 자동 증류는 그 둘을 구분하지 않는다.

## "delete the product" (2026-10-18 · [[tech-bridge-lee-robinson-always-on-agents]])

[[lee-robinson|Lee Robinson]]: *"one of the principles that we had at Cursor uh and now at SpaceX is to delete the product. And what we mean by this is you kind of have to internalize and assume that the models today are the worst they'll ever be. Which means that in 6 months, uh, you might need to completely rebuild the UI."*(37:45~38:04) *"you really want to try to build for the next generation of the model. like how do you build as little as possible"*(38:19~38:28) 이 페이지의 "지운다"를 **처음부터 적게 만든다**(위 2026-09-23 절)와 한 원칙으로 묶는다. 근거로 오늘 강의 내용 대부분이 6개월 전·1년 전에 했을 강의와 크게 다르다는 체감을 든다(38:04~38:17).

> ⚠️ ko는 이 가정법을 **"이 대화는 6개월에서 1년 전에 있었던 일입니다"**(38:09)로 옮긴다.

## 지웠던 것을 다시 넣는다 — 같은 회사, 두 제품 (2026-10-24 · [[tech-bridge-jediah-katz-harness-whats-left]])

[[jediah-katz|Jediah Katz]]: *"I mentioned how [at] Cursor we found ourselves removing things from the harness, removing prompting, removing guard rails as the models got smarter. But curiously in Grockbot[GrokBot] we've actually found ourselves putting back a lot of these things, adding new prompting, adding new guard rails. And that's because there's a lot of new tasks in this new way of working."*(03:50~04:09) 위 *"균형추"* 절의 **1인칭 사례**다 — pruning은 익숙한 작업에서, 재추가는 새 작업에서.

**지워지는 메커니즘**도 같은 강연이 댄다 — data flywheel: *"the harness brings harder and harder coding tasks within reach … more coding data is shared with the labs. And eventually the models learn natively how to do these skills well."*(02:12~02:31) 해설은 *보조 바퀴*로 옮긴다. 지워도 남는 것은 셋 — 오래 실행되는 인프라 · trust and security · efficiency.

> ⚠️ 해설이 전한 *"두 연구 — 하네스를 바꿔도 점수가 크게 달라지지 않았다"* 는 원음이 무캡션이라 연구명을 확인할 수 없다. 해설 스스로 *코딩·머신 러닝 시험의 맥락*으로 범위를 좁힌다.

## 지우는 단위가 에이전트 구조로 — 서브에이전트 접기 (2026-10-29 · [[tech-bridge-anthropic-fold-subagents-into-skills]])

영어 해설자가 전한 [[anthropic|Anthropic]] 권고다(2차 진술): 서브에이전트와 긴 시스템 프롬프트는 *"scaffolding for the models that we had like 6 months ago"*(01:52~01:55)이고, 새 모델에서는 *"stopped paying off"* 했다. 이 페이지의 ⚠️ 유보(*지워도 되는지 판단하는 기준 · 절차는 소스에 없다*)에 대한 한 가지 답으로 **기준선(프롬프트 10개 × 2회) → 스킬로 접기 → 같은 과제로 재측정**을 준다 → [[subagent-folding]]. 스킬 지시도 같은 질문으로 덜어낸다: *"would the current model I'm using do this anyway without being told and if yes just cut it out"*(05:28~05:37).

> ⚠️ 같은 영상이 [[grokbot|GrokBot]]의 반례(코딩 밖에서는 가드레일을 다시 넣는다)를 든다. 10-24 Katz 절과 같은 사례다.

## 2026-11-23 — 지우기의 끝점을 말한다: *대부분 머지않아 필요 없어진다* ([[tech-bridge-thariq-shihipar-human-folder-unacceptable]])

이 개념의 첫 소스였던 Claude Code 팀 대담의 한 사람 [[thariq-shihipar|Thariq Shihipar]]가 Anthropic을 떠난 뒤 단독 발표에서 한 전망(한국어 해설 전달, 원음 무캡션): *"지금 모델을 씌우는 하네스와 비계도 대부분 머지않아 필요 없어질 거라고 그는 말합니다. 완벽한 모델이라면 보안 취약점을 따로 검사하지 않아도 처음부터 맞는 코드를 쓸 거라는 겁니다."*(05:45~05:55)

- 9월 대담은 *모델이 좋아지면 기능을 하나씩 지운다* 였다. 이번은 방향은 같고 **범위가 대부분으로 넓어졌다.** 근거는 [[jagged-capability-frontier|매끈한 안쪽]] — 모델이 할 줄 아는 범위가 고르게 넓어진다는 관찰이다.
- ⚠️ **해설이 두 번 단서를 단다.** *"이건 오비 까지나 그의 전망입니다."*(05:55~05:56)[=어디까지나] *"물론 하네스가 필요 없어진다는 건 그의 전망이고 휴먼 폴더도 본인 말로 아직 초기 실험입니다."*(11:09~11:13)
- ⚠️ 위의 *지웠던 것을 다시 넣는다*([[tech-bridge-jediah-katz-harness-whats-left]])와 나란히 읽을 것. 보안 검사는 그쪽 분류로는 모델 능력이 아니라 **책임과 검증** 의 문제에 가깝고, *완벽한 모델이라면* 은 조건절이다.
- 같은 발표에서 그는 하네스를 지우는 대신 **사람 쪽에 구조를 하나 더한다** — [[human-readable-folder]]. 모델을 위한 비계는 줄고 사람을 위한 비계가 생긴다는 점에서 지우기의 반대편 짝이다.

## 2026-11-26 — 사용자 쪽의 계측: *대부분이 더 좋은 모델로 대체됐다*, 그런데 새로 넣을 것 둘 ([[tech-bridge-armin-ronacher-workshop-before-software-factory]])

[[pi-coding-agent|Pi]]를 만드는 [[armin-ronacher|Armin Ronacher]]의 Code Summit 발표 해설(해설 전달 · 원음 무캡션).

- 지우기 쪽의 증언: *"프롬프트를 잘 쓰는 요령, 하네스에 거는 묘수. 지난 1년 반 동안 쏟아진 아이디어 대부분이 더 좋은 모델로 대체됐다는 겁니다."*(01:45~01:50)
- 하네스를 고정하고 모델만 바꾼 숫자(n=1): *"오퍼스 4.6은 2.4분, 지금의 오퍼스 5.5는 14분입니다. 같은 하네스로 여섯 배 가까이 오래 일합니다."*(02:26~02:32) *"하네스는 그대로인데 모델이 바뀌니 에이전트가 일하는 방식이 통째로 바뀐 겁니다."*(02:43~02:46)
- 그런데 넣을 것도 꼽는다: *"마지막으로 그는 하네스가 바뀌어야 할 것 두 가지를 꼽았습니다."*(08:57~08:58) — 긴 작업을 견디는 실행(스스로 멈췄다 다시 일어나기 · 사람의 늦은 답 기다리기 · 할인 일정에 맞춰 재우기 → [[durable-execution]])과 코드 모드 + 분류 모델.

위키의 읽기: 위 10-24 절(*지웠던 것을 다시 넣는다*)과 같은 모양이다 — 모델이 흡수하는 것은 **모델이 일을 잘하게 돕는 요령** 이고, 새로 필요한 것은 **모델이 오래 · 싸게 · 많이 일하게 하는 실행 기반** 이다. 14분짜리 작업이 2분짜리와 다른 하네스를 요구한다는 것. ⚠️ *대체됐다* 의 예시(01:53~02:11)는 무캡션이라 어떤 요령이 사라졌는지는 모른다.

## 2026-12-22 — 스킬은 버그 수정이다: 세대마다 걷어내고, 6개월에서 1년 ([[tech-bridge-lauren-tan-restate-in-own-words-skills]])

Lauren Tan · Matt Palmer의 Latent Space 대담 한국어 해설(내레이션 전달, 대담 원음 인용 0 — 발췌 자리 아홉 곳 약 3분 24초 — 영상의 37%가 무캡션. 원본 대담 `wyM8cSv85hk` · pstack 저장소 미열람).

- *"그렇게 공들인 스킬 묶음도 로렌은 결국 지워질 거라고 봅니다."*(06:27~06:29)
- 진행자: *"진행자 스위스의 말로는 시스템 프롬프트 도 스킬도 결국 모델이 아직 못 하는 걸 메우는 버그 수정입니다."*(06:50~06:56)[=swyx] *"모델이 배우면 떼어내면 되죠."*(06:58)
- 실무: *"매트도 모델 세대가 바뀔 때마다 스킬을 걷어낸다고 했습니다."*(07:00~07:02) *"안 그러면 낡은 스킬이 쌓여 엉뚱한 내용이 컨텍스트로 들어가니까요."*(07:02~07:06)
- 시점: *"그러니까 모델을 감싸고 도구를 지워주는 틀이 모델을 업고 가는 단계라고 봅니다."*(07:10~07:14)[=쥐어주는] *"로렌은 6개월에서 1년이면 그 부분이 점점 줄 거라고 예상합니다."*(07:16~07:18)
- 남는 것: *"누구 말을 더 들어야 하는지 같은 사회적 신호입니다."*(07:26~07:28) — 여럿이 쓰는 채팅방에서 누가 말하는지 · 누구 말을 더 들을지는 아직 모델이 못 한다.

위 11-23 절(*대부분 머지않아 필요 없어진다*)에 **기한(6개월~1년)** 과 **걷어내는 주기(모델 세대마다)** 가 붙는다. 다만 같은 편이 *가장 아끼는* 스킬로 꼽은 [[restate-in-own-words]]는 모델의 빈틈이 아니라 의도 확인이라, 지워질 대상인지는 말하지 않는다.

## 2026-12-22 — 제품 쪽 실례: 지시 대기열을 걷어냈다 (Antigravity, [[tech-bridge-ishaan-dey-judgement-is-the-last-job]])

한국어 해설 + 발표 원음 영어 발췌 여덟 곳(두 트랙 일치, 무캡션 구간 없음). 원본 발표 `JNcLmpm7Gds` 미열람.

- 전: *"그래서 지시를 줄 세워두는 대기열이 있었습니다."*(02:45~02:48) *"모델이 한꺼번에 다 알아듣지 못하니 조금씩 떠먹여 주는 게 맞았습니다."*(02:48~02:52)
- 후: *"그래서 줄 세우기를 걷어내고 사용자가 원하는 걸 바로 건넵니다."*(03:06~03:08)
- 원음: *"The decision we made in the past can easily become obsolete as intelligence grows, and you need to challenge your prior assumptions."*(03:16~03:23)

하네스 안쪽이 아니라 **사용자 화면의 장치**(대기열)를 걷어낸 사례다. 화자는 이것을 지금 / 곧 / 나중의 시간축으로 일반화한다 → [[capability-time-window]].

## 2026-12-22 — 지우기의 비교 실험: 도구 16개 → bash 하나, 과제당 비용 절반 ([[tech-bridge-philipp-schmid-deleted-90-percent-harness]])

[[google-deepmind|Google DeepMind]]의 [[philipp-schmid|Philipp Schmid]] 발표 해설(내레이션 전달, 발표 원음은 캡션에 0 — 약 1분 39초, 영상의 19% 무캡션). 이 페이지의 줄기에 **처음으로 같은 과제 · 같은 모델의 하네스 비교 숫자** 가 들어왔다.

- 습관: *"필립 슈미트는 반 년 쯤마다 에이전트를 처음부터 다시 만들어 봅니다."*(01:46~01:49) *"이 중에 모델에게 아직 필요한 건 얼마나 될까?"*(01:52~01:54)
- 연표와 결과: *"슬라이드 제목 그대로 다시 만들 때마다 모델이 한 겹씩 먹어치웠습니다."*(02:07~02:10) *"정해진 순서를 먹고 계획과 할 일 목록, 파일과 검색 도구까지 먹었습니다."*(02:12~02:16)
- 숫자: *"도구 여덟 개를 준 쪽은 모델을 47번 불렀고, 배시만 준 쪽은 18번 불렀습니다."*(03:35~03:39) *"점수는 비슷한데 비용은 거의 두 배."*(05:14) *"같은 하네스에서 모델만 바꾸자 토큰이 34% 줄었습니다. 같은 모델에서 하네스만 바꿨더니 차이가 39%였습니다."*(06:32~06:38)
- 처방: *"새 모델이 나오면 하네스를 다시 만들고 한 겹을 지워 본 뒤 평가를 돌린다."*(08:12~08:16)

⚠️ 같은 편에 반례가 있다 — *"다만 배쉬 하나만 준 쪽은 오히려 비쌌습니다."*(05:22~05:24) 최종형은 bash + 이미지 보기이고, 반년 전 모델(Gemini 3.5 Flash)은 도구 수에 거의 반응하지 않았다. 지우기의 이득은 모델이 명령을 묶을 수 있을 때 나온다 → [[computer-over-toolbox]]

## 2026-12-22 — 골디락스 존: 알맞은 구조는 모델이 좋아질수록 적은 쪽으로 옮겨간다 (Anthropic · [[tech-bridge-nate-herk-anthropic-unhobbling-agent-harnesses]])

한국어 해설(내레이션 전달 + Nate Herk 원음 발췌, 무캡션 구간 없음). Anthropic 블로그 *Unhobbling agent harnesses*(2026-12-08, 위키 미열람).

- *"앤트로픽은 이걸 골디락스 존으로 설명합니다."*(01:31~01:33) *"구조가 너무 적으면 모델이 헤매고 너무 많으면 모델을 묶습니다."*(01:38~01:40) *"그리고 모델이 좋아질수록 그 알맞은 자리가 구조가 적은 쪽으로 옮겨갑니다."*(01:40~01:46)
- Anthropic 자신의 가지치기: *"그래서 엔트로픽은 오퍼스와 페이블 파이브 같은 모델에 맞춰 클로드 코드의 시스템 프롬프트를 80% 넘게 지웠습니다."*(04:25~04:30)[=Anthropic · Opus · Fable 5] *"그런데 코딩 평가 점수는 눈에 띄게 떨어지지 않았습니다."*(04:33~04:37) 그리고 평가 에이전트의 자리 이동: *"오퍼스 4.6에서는 그 평가를 중간에서 빼고 마지막 완성물을 한 번 검사하는 것으로 옮겼고요."*(03:44~03:49)
- 전용 플랫폼 대신 평범한 도구(페르마의 마지막 정리 형식화): *"그러자 리드 에이전트가 공지, 배정, 메모, 할 일, 끝난 일표를 직접 만들었고 에이전트 1,000명이 거기에 쓰고 읽었습니다."*(05:13~05:20) *"앞선 증명 일부에서 출발한 이 팀은 더 빨리 끝냈고 출력 토큰은 3분의 1만 썼습니다."*(05:22~05:26)
- **반대 방향의 균형추 — 너무 적게 줘도 문제다**: *"보이지 않는 한도에는 계획을 맞출 수 없고 너무 작은 한도는 일을 일찍 멈추게 합니다."*(07:35~07:39) *"한도를 강제하지도 않았는데 카운트다운이 줄자 클로드는 일을 멈추고 인계 메모를 썼습니다. 그 메모는 아무도 읽지 않았고요."*(07:48~07:54)
- 다시 재라: *"바꾸기 전으로 평가를 돌려 점수와 비용을 비교해 보라고요."*(10:35~10:38)

이 페이지의 *지우기만 하는 것은 아니다 — 균형추* 절에 Anthropic 스스로 **골디락스 존** 이라는 이름을 붙인 셈이다. 지울 것(중간 검토 · 방법 지정 · 강제 위임 · 대문자)과 남길 것(목표와 이유 · 완료 기준 · 진짜 한도)을 한 글에서 나눈다. ⚠️ 이 연결은 위키의 읽기이고, 수치는 내레이션이 옮긴 벤더 실험이다.

## 2026-12-24 — 끝점은 제품 자신, 그리고 반대로 더하는 힘 ([[tech-bridge-boris-cherny-lex-fridman-unship-claude-code]])

한국어 해설(내레이션 + 팟캐스트 영어 원음 발췌, 인용은 모두 ko-orig. 화자 표시가 없어 내레이션의 소개로 정했다. 원본 미열람).

- 지운 양: Opus 5에서 시스템 프롬프트의 80%, Opus 5.5에서 *"another 20, 30, 50%, something like that"*(01:47~01:50). 끝에는 *"we just delete quad code"*(02:54~02:56)[=Claude Code]
- ⭐ 두 힘으로 말한다. 지우는 힘: *"the model gets better and so it doesn't need the prompting, it doesn't need all these really special purpose tools."*(04:27~04:31) 더하는 힘: *"there's more capability that's in the model itself, and so we want to expose that to users somehow."*(04:36~04:41)
- 이 페이지의 *지우기만 하는 것은 아니다* 에 **더하는 이유** 가 붙었다. 결함을 메우는 부품은 지우고, 새 능력을 드러내는 손잡이는 더한다.
- ⚠️ 언제 지워도 되는지의 절차는 이번에도 없다.
