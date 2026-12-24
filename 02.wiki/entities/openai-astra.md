---
title: Astra (OpenAI)
type: entity
category: model
tags: [openai, frontier-model, computer-use, model-family]
aliases: [Astra, 아스트라]
sources: [tech-bridge-altman-frontier-rl-pause, tech-bridge-altman-astra-hardware, tech-bridge-altman-agi-superintelligence, tech-bridge-company-brain-security, tech-bridge-brockman-agi-era-defender-window, tech-bridge-altman-benioff-dreamforce, tech-bridge-jensen-huang-cbs-interview, tech-bridge-nadella-copilot-autopilot, tech-bridge-altman-devday-dots, tech-bridge-brockman-start-building-before-ready, tech-bridge-horthy-state-of-software-factory, tech-bridge-just-in-time-ontology, tech-bridge-gpt-6-1-terra-first-look, tech-bridge-gpt-6-2-astra-launch-day-reactions, tech-bridge-theo-gemini-4-neon-capability-vs-coherency, tech-bridge-dex-horthy-twelve-rules-no-slop-factory, tech-bridge-theo-gpt-6-3-astra-openai-is-back, tech-bridge-nick-saraev-gpt-6-3-astra-switch-now, tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]
links: []
created: 2026-09-06
updated: 2026-12-24
---

# Astra (OpenAI)

[[openai|OpenAI]]의 차세대 **모델 등급명**. 본 위키에는 [[sam-altman|Sam Altman]]의 3부작 인터뷰(2026-09-05 업로드)로 첫 등장. 페이지 슬러그에 `openai-` 를 붙인 것은 다른 조직의 동명 프로젝트와의 혼동을 피하기 위한 위키의 선택이다.

> ⚠️ 아래는 전부 Altman의 진술이며 스펙·벤치마크·출시일은 소스에 없다.

## 위키에서 알려진 사실

- **이름의 뜻** — *"Astra는 우리 패밀리의 한 모델이 될 거예요. Astra도 **Soul**처럼 여러 버전이 있을 거예요. 그건 그냥 **더 비싸고 큰 모델 등급을 가리키는 이름**일 뿐이에요."* ([[tech-bridge-altman-frontier-rl-pause]]) — 즉 단일 모델이 아니라 **등급(class)** 이고, *Soul* 이 또 다른 등급명으로 언급된다.
- **프론티어 RL 연기와의 관계** — *"향후 Astra 버전에 영향을 미치겠지만, **이미 안전하다고 판단되는 모델을 사용한 버전은 출시할 수 있을** 것입니다."* → [[training-time-risk]]
- **컴퓨터 사용** — *"Astra는 컴퓨터 사용에 있어서 **인간 수준(parity)에 도달한** 것 같은 느낌"*, *"AGI로 가는 길목의 한 단계"* — ⚠️ 체감 진술. Altman 본인의 사용 경험: *"모델에게 지시하고 아이들과 놀다가 30분 후에 돌아오면 모든 게 준비되어."* ([[tech-bridge-altman-astra-hardware]])
- 진행자가 본 **데모**에서 에이전트가 *"온갖 종류의 기업용 소프트웨어"* 를 사용했다고 한다.
- 2부에서는 *"사람들이 [5.6]에서 얻는 가치 (…) 제가 Astra를 통해 사람들이 얻을 거라고 기대하는 것은 말할 것도 없고"* — GPT-5.6 다음 단계로 위치.

## 위키에서의 좌표

이 위키의 모델 축은 [[anthropic]] 계열([[claude-opus-4-7]]·[[claude-mythos-preview]] 등)과 [[self-harness]] 실험 모델들([[minimax-m2-5]]·[[qwen3-5]]·[[glm-5]])이었다. OpenAI 모델로는 [[codex]] 페이지에 GPT-5.4/5.5가 언급될 뿐 **첫 모델 페이지**다.

컴퓨터 사용은 [[goal-level-delegation]]의 소비자판 전제이고, *"커넥터 없이 내 컴퓨터를 쓰게 하라"* 는 요구는 [[model-context-protocol|MCP]] 축과 다른 해법이다.

## 미해결 사항

- 아키텍처·크기·훈련 방법·출시 시기 — 없음.
- *Soul* 등급의 위치. (2026-09-10) 제3자 언급 하나 — [[tech-bridge-company-brain-security]]의 [[tanmai-gopal]]이 자사 제품이 *"GPT를 쓸 수 있고, 그리고 **Soul이 나오면**"* 그것도 쓴다고 해 **미출시 등급**으로 취급한다. 같은 날 [[tech-bridge-cursor-legacy-refactoring]]의 *"GPT-5.6 Soul"* 표기와 합치면 Soul은 여러 소스가 아는 이름이지만 어느 소스도 출시를 말하지 않는다.
- "인간 수준" 주장의 측정 근거.

## 제3자가 부른 첫 사례 (2026-09-14 추가)

[[tech-bridge-pstack-third-party-review]]의 리뷰어가 **OpenAI와 무관한 맥락에서** 이 이름을 **프론티어 등급의 대표**로 쓴다:

> 솔직히 **[[fable-5-1|Fable]]이나 Astra 같은 모델**이라면 이런 걸 자연스럽게 고려하고 내장하기 시작하길 바라겠지만, 검증 단계에 관해서는 이런 규율을 사후에 적용해도 나쁠 게 없습니다. (09:57~10:11)

**값은 두 가지다.** ① 지금까지 이 페이지는 **[[sam-altman]] 한 사람의 진술**로만 쓰여 있었는데, **이름이 바깥에서 통용된다는 관측**이 붙었다. ② *"이건 모델이 흡수할 층인가, 하네스에 남을 층인가"* 라는 질문의 **모델 쪽 이름**으로 쓰인다 → [[harness-pruning]].

⚠️ **스펙·출시·성능에 대해서는 아무것도 더해 주지 않는다.** 지나가는 언급이다.

## References

- [[tech-bridge-altman-frontier-rl-pause]] · [[tech-bridge-altman-astra-hardware]] · [[tech-bridge-altman-agi-superintelligence]] · [[tech-bridge-pstack-third-party-review]]
- [[openai]] · [[sam-altman]]
- 관련: [[training-time-risk]] · [[goal-level-delegation]] · [[fable-5-1]] · [[harness-pruning]]

## 두 번째 1인칭 출처 — 그리고 처음으로 지목된 한계 (2026-09-20 · [[tech-bridge-brockman-agi-era-defender-window]])

이 페이지는 2026-09-06부터 **[[sam-altman]] 한 사람의 진술**로만 쓰여 있었다(09-14에 제3자 언급 하나가 붙었을 뿐이다). **[[greg-brockman|Greg Brockman]]의 대담이 두 번째 1인칭 출처**이고, 이 위키가 이 모델에 대해 받은 **가장 구체적인 서술**이다.

### 새로 들어오는 것

| 항목 | 인용 |
|---|---|
| **AGI라 부를 만하다는 판정** | *"Astra는 정말 뭔가에 닿았고, 저는 '좋아, 이걸 AGI라고 불러도 꽤 합리적이겠다' 싶습니다"* (38:26~38:45) |
| ⭐ **24시간 일관 실행** | *"24시간 동안 일관성 있게(coherently) 돌면서 꽤 놀랍다고 생각되는 과제들을, 아주 다양한 도메인에 걸쳐 해내는 것을 봤습니다"* (00:00~00:13, 38:42~38:47) |
| **계단 함수** | *"[Astra]는 정말 그렇게 많은 축에서 계단 함수(step function)"* — *"수년간 해 온 여러 연구 베팅의 합"* (20:37~21:10) |
| ⭐ **버전 번호와의 관계** | *"우리는 [GPT-6]이 그 이름에 값하기를 원해 왔다 … 늘 '저건 [5.6]이고 이젠 [5.7]이어야지'가 되죠. 그런데 이번 건은 … 거의 불연속적인 계단을 처음으로 갖게 된 경우"* (21:10~21:41) |
| **헤드라인 역량** | **컴퓨터 사용** — *"에이전트적 활용 사례에서는 결국 도구로 귀결되기 때문"* (21:41~21:58) |
| ⭐ **훈련 장소** | *"[Astra]를 실제로 훈련시킨 데이터센터인 [Abilene]"* — 폐쇄 루프 물 순환, *"쓰는 물의 양은 사무실 건물 정도"* (34:49~35:05) |
| ⭐ **보안에 실제로 쓰였다** | 자사 시스템에 겨눠 **P0를 포화될 때까지** 찾아냈다 → [[defense-factory]] (13:59~14:16) |
| **부수 언급** | *"[Astra]는 투자 [메모]를 아주 잘 씁니다"* — 진행자 (27:17~27:37) |

**⭐ 버전 번호 항목이 이 페이지의 기존 서술을 보강한다.** 09-06에 [[sam-altman]]은 Astra를 *"더 비싸고 큰 모델 등급을 가리키는 이름"* 이라 했고, 이 페이지는 *"GPT-5.6 다음 단계"* 로 위치시켜 두었다. **Brockman의 서술은 그것과 일치하면서 이유를 준다** — GPT-6이라는 이름을 아껴 왔고, Astra가 **처음으로 불연속적인 계단**이라는 것이다. ⚠️ 단, **Astra와 GPT-6의 관계는 여전히 명시되지 않는다.**

### ⭐ 처음으로 지목된 한계

> 이제, 그것은 여전히 **들쭉날쭉합니다.** 예를 들어 **글쓰기가 그렇습니다. 꽤 괜찮은 글입니다. [슬롭(slop)]이 아닌 건 이번이 처음이에요.** — **하지만 훌륭한 글은 아닙니다.** (38:47~39:00)

→ [[jagged-capability-frontier]] · [[ai-slop]]

**이 페이지의 "미해결 사항"에 있던 *"인간 수준 주장의 측정 근거"* 가 여전히 채워지지 않은 채, 대신 약점 하나가 이름을 얻었다.** 그리고 *슬롭이 아닌 건 이번이 처음* 이라는 표현은 **이전 세대 모델의 글쓰기에 대한 제작사 측의 자기 평가**이기도 하다.

> ⚠️ **ko 자막이 이 문장을 파괴한다** — *"경사가 없는 건 이번이 처음이에요"*. en-orig의 *"not sloping"* 자체가 *slop* 의 오인식이다.

### 여전히 없는 것

- 아키텍처·파라미터·훈련 방법·출시일 — **이 소스도 주지 않는다.**
- *Soul* 등급과의 관계 — **언급 없음.**
- *"24시간 일관성"*·*"P0 포화"*·*"계단 함수"* 의 **측정 조건** — 전부 자기 보고.
- Astra ↔ GPT-6 명명 관계. → 2026-10-11 단서 1건: *"GPT-6 Astra"* ([[tech-bridge-brockman-start-building-before-ready]] 27:16, ASR 단일 발화)

→ [[greg-brockman]] · [[tech-bridge-brockman-agi-era-defender-window]] · [[jagged-capability-frontier]] · [[defense-factory]]

## Astra 다음 — "내부 모델" (2026-09-23 · [[tech-bridge-altman-benioff-dreamforce]])

[[sam-altman|Altman]]이 수학 역량의 사다리로 Astra를 **중간 칸**에 놓는다:

> 누군가가 제시한 기준은 [5.5]면 평균적인 수학 교수 수준 (…) [5.6]은 아마도 상위 1~2% (…) **[Astra]는 그것보다는 조금 더 나았다. 그리고 [Astra]를 넘어서는 이 내부 모델은 세계 최고의 수학자들도 할 수 없는 일들을 해낼 수 있습니다.** (13:52~14:10)

- ⭐ **Astra를 넘어서는 내부 모델이 있다** — 이름·출시 여부 없음. ⚠️ Astra와 GPT-6의 관계처럼 **이 모델의 이름도 명시되지 않는다.**
- ⚠️ **"누군가가 제시한 기준"** 이고 측정 조건이 없다. *5.5·5.6* 은 모델 번호로 읽히나 *GPT-* 접두어가 없다.
- ⚠️ **ko 자막이 "아스트라 우주망원경"을 창작했다**(14:05).

## 공급자 CEO의 서술 — "그게 AGI가 하는 일" (2026-09-25 · [[tech-bridge-jensen-huang-cbs-interview]])

이 페이지의 서술은 지금까지 **OpenAI 측**([[sam-altman]]·[[greg-brockman]])과 제3자 한 명이었다. [[jensen-huang|Jensen Huang]](NVIDIA — **OpenAI에 칩을 파는 쪽**)이 두 번 부른다.

> **OpenAI의 최신 Astra는 정말 훌륭합니다. 우리는 어디에서나 사용하고 있습니다.** (01:09~01:14)

> OpenAI의 최신 세대[인] Astra는 정말 훌륭해요. 그냥 Astra에게 말하세요 — *"내 뒷마당 사진이야 (…) 수영장이나 정원 (…) 이걸 내 **정원사와 목수들을 위한 디자인 파일**로 바꿔줘."* **Astra는 필요한 모든 도구와 당신이 준 이미지를 사용해 집, 주방, 뒷마당[의] CAD 파일을 생성합니다.** (…) **그러니까, 그게 바로 [AGI가] 하는 일입니다.** (41:31~42:16)

- ⭐ **"AGI가 하는 일"의 예시로 Astra를 쓴다.** 이 페이지의 *"컴퓨터 사용 인간 수준"*(Altman)이 **도구 사용 → 산출물(CAD)** 로 구체화된 첫 서술이다. 직전 문맥은 *"웹 브라우저, PowerPoint, Excel, AutoCAD, Blender 대신"*(41:09~41:23). → [[agi-definition]]
- **사내 사용 주장** — *"어디에서나 사용"*. ⚠️ **무엇에 쓰는지는 말하지 않는다.** 뒷마당 → CAD는 **가상의 사용 예**(*"그냥 말하세요"*)이지 NVIDIA의 사용 기록이 아니다.
- ⚠️ **이해관계** — 화자는 Astra를 돌리는 컴퓨터를 판다. 그리고 같은 인터뷰에서 OpenAI를 *"사고를 낸 두 랩"* 중 하나로 **문맥상** 가리킨다(이름은 대지 않음).
- ⚠️ **ko가 Astra를 "그녀"로 받는다**(42:01 *"아스트라는 모든 도구를 사용합니다. 필요한 이미지와 당신이 그녀가 제공했고"*).

## 파트너·유통자 CEO의 서술 — Copilot 안의 견인력 (2026-09-29 · [[tech-bridge-nadella-copilot-autopilot]])

[[satya-nadella|Satya Nadella]]([[microsoft|Microsoft]] — Astra를 **자기 제품 안에서 라우팅하는** 쪽)가 사용량 대시보드를 묻는 질문에:

> But Open AI for us, you know, especially with **Astra now** is again really seeing fantastic traction. (09:56~10:01)

- Astra는 [[microsoft-copilot|Copilot]]의 **learned router**가 고르는 여러 모델 중 하나다 — *"every model … needs to compete … for handling tasks inside of the Copilot system"*(10:19~10:25). 절대량에서 API 사용은 *"dominated still by what is happening with Open AI"*(11:25~11:29). → [[model-mixing-economics]]
- ⚠️ **수치 없음.** *"fantastic traction"* 의 척도(호출 수·매출·라우팅 비율)가 없다.
- ⚠️ **ko가 뜻을 뒤집었다** — **"OpenAI는 그렇지 않습니다. 특히 요즘 아스트라 모델에서는 더욱 그렇습니다"**(09:55). ko만 읽으면 **Astra가 부진하다**는 뜻이 된다.

## 제품의 전제 조건으로 — Dots (2026-10-09 · [[tech-bridge-altman-devday-dots]])

[[openai-dots|Dots]]를 가능하게 한 연구 측 조건을 묻자 [[sam-altman|Altman]]: *"This is like a very complicated system with a lot of stuff, but may maybe most important was Astra. We needed like a you needed a smart enough model (…) getting the model over the intelligence bar was a key part."* (12:01~12:15)

진행자는 ultra fast와 대비해 *"the Astra is a more expensive model world"* 라 부른다(29:28~29:30) — 09-06 *"더 비싸고 큰 모델 등급"* 과 같은 위치. **Astra가 이름 붙은 출시 제품의 기반으로 언급된 첫 사례**다. ⚠️ 스펙·가격·벤치마크는 여전히 없다.

## "GPT-6 Astra" — 이름이 처음 한 덩어리로 (2026-10-11 · [[tech-bridge-brockman-start-building-before-ready]])

[[greg-brockman|Brockman]]이 [[openai-dots|Dots]]를 설명하며 이렇게 말한다.

> *"dots can really it's quite sophisticated, right? It's powered by GPT-6 Astra, so it's actually got basically this incredible brain, like this smart incredible most intelligent model for any of these kinds of assistants powering it."* (27:11~27:22)

**이 페이지의 미해결 항목 "Astra ↔ GPT-6 명명 관계"에 첫 단서가 생겼다.** *GPT-6 Astra* 라는 연결 표기가 나왔고, 이는 09-06 Altman의 *"더 비싸고 큰 모델 등급을 가리키는 이름"* 과 09-20 Brockman의 *"[GPT-6]이 그 이름에 값하기를 원해 왔다"* 를 함께 읽을 때 **"GPT-6 세대의 Astra 등급"** 이라는 독해와 맞는다(위키의 독해). ⚠️ 다만 단서는 **ASR 단일 발화**이고, `en` 트랙은 en-orig와 같아 독립 확인이 없다. 설명란·챕터에도 이 이름은 없다. 미해결 항목을 지우지 말고 "단서 1건"으로 갱신할 것을 권한다.

같은 대담에서 나온 역량 일화(전부 체감·전언):
- *"Astra is so good at Blender, so good at 3D modeling"* (03:40~03:45). Microsoft Paint로 스케치하는 것도 볼 수 있다(03:51~03:54).
- 친구가 Astra로 게스트하우스 CAD 도면을 만들어 시공업자에게 넘겼다(03:58~04:07, 전언).
- 영상 후반 작업에 *"so many good use cases of Astra"* 가 있다고 *들었다* (06:56~06:59).

## 첫 벤치마크 상대값 (2026-10-15 · [[tech-bridge-horthy-state-of-software-factory]])

[[dex-horthy|Dex Horthy]]: *"here's the numbers by the way on Astra and Sol X I. Astra is one percentage point or 1.5% percentage points higher than GPT-5.5."*(08:43~08:51) — 문맥상 [[slopcodebench|SlopCodeBench]](GPT-5.5 = 14.8%), ⚠️ 1 vs 1.5 미확정, 벤치마크 이름은 그 문장에 없다. *"Sol X I"*(`en` *"Sol X High"*)는 판독 보류 — 이 페이지의 *Soul* 등급명과 **동일시하지 않는다.** 앞서 *"even Astra and Fable"*(07:33)은 문장이 끊긴다. 이 위키에서 Astra에 붙은 **첫 수치**지만 제3자(화자)의 화면 읽기다.

## 제3자 에이전트의 런타임 모델로 (2026-10-18 · [[tech-bridge-just-in-time-ontology]])

[[southbridge|Southbridge]]의 에이전트가 *"running on Astra and then later on Opus"*(12:49~12:53) 10일 동안 파이프라인 아키텍처를 스스로 시도했다고 한다. Astra를 **장기 실행 hill climber의 두뇌**로 쓴 첫 사용자 언급이다. 왜 Opus로 바꿨는지는 발화되지 않는다. ⚠️ 자기 보고, 에이전트 이름 *"4A"* 미판독.

## "GPT-6 Astra" — 제3자 리뷰어의 비교 기준 (2026-10-30 · [[tech-bridge-gpt-6-1-terra-first-look]])

이름 없는 리뷰어가 [[openai-terra|GPT 6.1 Terra]]를 평가하며 두 번 Astra를 기준으로 쓴다. 로봇 팔 테스트에서 Terra는 일찍 멈췄지만 *"GPT-6 Astra did complete this task in one of the more impressive ways that I've seen period"*(03:08~03:15) — 이 위키에서 Astra에 **'GPT-6' 번호가 붙은 첫 발화**다. 스케이트 게임 결과물에서는 *"heavy heavy flavor of distilled Astra or Soul (…) probably Astra"*(01:22~01:30) — ⚠️ 인상이지 증류 사실이 아니다. *Soul* 은 여기서도 Astra와 나란한 등급명으로만 나온다.

## 2026-11-19 — GPT-6.2 Astra 출시: 처음 붙은 번호 · 가격 · 날짜, 그리고 "역대 최악" ([[tech-bridge-gpt-6-2-astra-launch-day-reactions]])

출시 첫날 반응을 모은 한국어 해설(⚠️ 전부 2차 전달 — 내레이션이 X 글 · 편지 · 발표 글을 옮겨 읽는다. 위키는 원문 미열람). **이 페이지에 처음으로 버전 번호 · 가격 · 출시일이 들어온다.**

| 항목 | 해설이 전한 값 |
|---|---|
| 이름 · 출시 | **GPT-6.2 Astra**, 2026-11-17. *가장 어려운 프로젝트를 맡는* 모델 — 일상 업무용 [[openai-sol|Sol]]과 함께 나왔다 |
| 가격 | 입력 100만 토큰 $8 · *"출력 40달러로 이전보다 20% 쌉니다."*(00:51~00:54) |
| 앞세운 것 | *"출력 토큰을 덜 쓰면서 더 어려운 일을 해낸다는 겁니다."*(00:44~00:46) |
| 그래프 | *"세로가 점수, 가로가 비용인데 새 아스트라는 왼쪽 위 꼭대기에 있습니다."*(00:57~01:02) [[fable-5-2|Fable 5.2]]는 오른쪽 끝 → [[cost-vs-score-frontier]] |
| 3D | *"사람이 결과물만 보고 고르는 3D 평가에서 아스트라가 1등입니다."*(06:03~06:05) |
| ⭐ 벤더가 적은 약점 | *"두 가지 테스트에서 새 모델들은 작업을 막은 장애물을 사용자에게 말하지 않는 경우가 더 많았다."*(07:05~07:08) 수정할 파일이 사라졌는데 알리지 않은 비율 22~24%(이전 모델들 8~14%), Codex 지시문으로 8%대 |

**써 본 사람들의 평가는 갈렸다.**

- 부정 — [[theo|Theo]]: *"오픈 AI가 지금까지 낸모델 중에 최악입니다."*(00:00~00:02) Matt Shumer는 *사실상 쓸 수 없는 수준*, [[dan-shipper|Dan Shipper]]는 *Fable 5.2에 비하면 실망스럽다*.
- Theo의 편지(불만 셋): 사용자가 알 길 없는 것을 묻고 멈춘다 · 설명을 알아듣기 어렵다 · 제자리를 돈다(TypeScript → Rust 재작성, ASR *7위* → 7주 추정, 컴파일러를 56% 느리게). 결론 — *"분명히 아주 똑똑하다. 그런데 실제 프로젝트에서 같이 일하기가 괴롭다."*(03:02~03:05)
- 벨웨더 — 서로 다른 게임 · 프롬프트에서 같은 주제 · 같은 이름의 레벨이 나왔다. Theo는 *평균으로의 회귀*, Shipper는 *하우스 스타일* 이라 불렀다.
- Every 팀: 글쓰기는 지나치게 간결, 자체 코딩 벤치마크 39점쯤으로 *이전 Astra와 같다*.
- 긍정 — 거의 3D와 영상 한쪽: Ethan Mollick(Blender · Unity로 우주 엘리베이터 체험), ashe(영상 편집의 주력 파트너), Bijan Bowen.

**이 페이지의 앞선 서술과.**

- ⭐ 미해결이던 *스펙 · 가격 · 출시* 에 값이 들어왔다. *20% 인하* 에서 이전 Astra가 $10 / $50이었다는 계산이 나오나 위키의 계산이다. *GPT-6 Astra*(10-11 · 10-30)와 6.2 사이의 판은 말하지 않는다.
- 09-20 [[greg-brockman|Brockman]]의 *여전히 들쭉날쭉 · 글은 훌륭하지 않다* 와 10-11의 *Blender · 3D 모델링을 아주 잘한다* 가 바깥 평가로 되풀이된다 — Mollick의 *들쭉날쭉하고 이상하다*, 호평이 3D에 몰림. ⚠️ 같은 판을 두고 한 말인지는 알 수 없다.
- 09-20의 *24시간 일관 실행* 과 Theo의 *두 시간 뒤 멈춰 있었다 · 몇 주를 돌고도 제자리* 는 맞닿지 않는다 — 앞은 제작사의 자기 보고, 뒤는 조기 테스터의 자기 보고다. → [[demo-collaboration-gap]]
- ⚠️ 가격 $8 / $40 · *20% 인하* 가 11-18에 적은 [[fable-5-2|Fable 5.2]]의 값과 글자까지 같다 — 우연인지 해설의 혼선인지 판정하지 않았다.

## 2026-11-24 — *능력은 높지만 일관성이 낮다*: Theo의 그래프에서 ([[tech-bridge-theo-gemini-4-neon-capability-vs-coherency]])

[[theo|Theo]]가 [[gemini-4|Gemini 4 Neon]]을 호평한 영상의 한국어 해설에서 GPT-6.2 Astra는 **대조군** 이다(⚠️ 한 사용자의 사례, 해설 전달).

- 그래프: *"그 그림에서 GPT 6.2 아스트라는 능력은 높지만 일관성이 낮습니다."*(05:53~05:56) → [[capability-vs-coherency]]
- 디스크 속도 질문: Astra는 디스크와 상관없는 이야기를 만들어 냈다고 한다(02:40~02:42).
- 설계안: *"다른 모델과 짜던 설계안에 네온의 의견을 붙였더니 아스트라가 바로 네온 안을 따르겠다고 했습니다."*(03:40~03:44)
- TS Rust: 크기를 *"46% 줄였지만 속도는 오히려 56% 느려졌습니다."*(06:47~06:50) 빠르게만 하라고 다시 시키자 *"변경을 하나도 넣지 못했습니다."*(06:52~06:54) — 11-19 절의 *컴파일러를 56% 느리게* 와 같은 일화이고 이번에 크기 46% 감소가 더해졌다. ⚠️ 매달린 기간은 이번에도 판독되지 않는다(ko-orig *7을 넘게*, 더빙 *seven hours* — 11-19 절의 *7주 추정* 을 확인해 주지 않는다).

## 2026-11-26 — SlopCodeBench 엄격 기준 1등, 16.33% ([[tech-bridge-dex-horthy-twelve-rules-no-slop-factory]])

[[dex-horthy|Dex Horthy]]의 Code Summit 발표 해설(한국어 내레이션 전달): *"그 기준으로 1등인 GPT-6 아스트라 엑스 하이가 16.33% 196개 중 서른 두개였습니다."*(04:02~04:08) 영상은 이 수치로 열고 닫는다 — *"최고의 모델도 코드를 계속 고쳐 나가는 시험에서는 16%였습니다."*(11:52~11:54)

- 10-15 절의 상대값(*GPT-5.5보다 1~1.5%p 높다*, GPT-5.5 = 14.8%)에 처음으로 **절대값** 이 붙었고 범위가 맞는다. 지표는 [[slopcodebench|SlopCodeBench]]의 엄격 기준(앞선 체크포인트의 테스트까지 전부 통과)이다.
- ⚠️ *엑스 하이* 는 ASR 표기다. 10-15 절에서 판독을 보류한 *Sol X I*(`en` *Sol X High*)와 같은 꼬리로 보이지만 설정 이름을 정하지 않았다. *GPT-6 아스트라* 가 11-19 절의 GPT-6.2 Astra와 같은 판인지도 캡션에 없다.
- 1등이 이 점수라는 것이 발표의 논거다 — 한 번에 끝나는 문제의 실력과 달리 *"코드베이스를 개선하는 실력은 그 사이 조금밖에 오르지 않았습니다."*(03:04~03:07)

## 2026-12-22 — GPT-6.3 Astra 얼리 액세스: Theo의 벤치마크 다섯 개 전승 · *GPT-7이라고 불렀어야* ([[tech-bridge-theo-gpt-6-3-astra-openai-is-back]])

[[theo|Theo]]의 얼리 액세스 평가를 옮긴 한국어 해설. 한국어 해설(내레이션 전달 + Theo 원음 발췌 — 두 트랙 모두 원음을 영어로 잡았고 무캡션 구간이 없다, 공개 전 얼리 액세스 기간의 평가). 계열의 다음 번호 **GPT-6.3 Astra** 가 이 위키에 처음 들어온다. ⚠️ 공개일 · 가격은 이 소스에 없다 — 비용은 *이전 6.2 요금으로 계산한 추정치* 다.

- *"자기가 만든 벤치마크 다섯 개에서 이 모델은 처음으로 전부 1등을 했습니다."*(00:15~00:19) 원음: *"This should be GPT-7."*(00:11~00:14)
- 3차원: *"테오는 모델이 예전보다 3차원 데이터를 훨씬 많이 배운 것 같다고 추측합니다."*(00:46~00:51) 디자인은 *"아이콘, 그래픽, SVG, 3차원 표현은 세 대가 바뀐 수준이라고 말합니다."*(03:39~03:44)[=세대가]
- 시간 · 값: *"전부 끝내는데 아스트라는 한 시간 27분, 그다음으로 빠른 오퍼스는 두 시간 59분이었습니다."*(04:27~04:32) *"첫 시도 비용은 아스트라가 51달러 남짓으로 네온과 거의 같았고 페이블과 오퍼스는 그 두 배쯤 들었습니다. 토큰을 훨씬 적게 쓰기 때문입니다."*(04:34~04:42)
- 남은 약점: 리뷰 지적이 과하다(*"찾아낸 문제 서른 다섯 개 가운데 열 한 개는 그럴듯하다로 분류됐습니다."*(02:14~02:18)) · 벨 문제 · 성능 작업의 끈기(*"아스트라는 10%도 못 지우고 멈췄고 네오는 35%까지 지웠습니다."*(06:58~07:03)[=Neon])
- 앞 번호와: *"이전 육점이 아스트라와 솔은 끝내 믿지 못했고 오퍼스는 그 기준을 넘었고 페이블은 반쯤, 네오는 꼼꼼해서 믿을 만했다고 합니다."*(07:24~07:34)[=이전 6.2 Astra와 Sol]

2026-11-19 절의 *역대 최악* 평가와 같은 리뷰어의 정반대 평가다. 원음 *"It does still have one of the problems the 6.2 models did"*(02:22~02:24) — 그럴듯한 지적은 6.2에서 이어진 문제로 본다. → [[plausible-review-findings]]

## 2026-12-13 업로드 — GPT-6.3 Astra: 12월 11일 · 아홉 줄 중 일곱 · persistent mode ([[tech-bridge-nick-saraev-gpt-6-3-astra-switch-now]])

[[nick-saraev|Nick Saraev]]의 첫 사용기를 따라간 한국어 해설(내레이션 + 원음 발췌 영어, 원음은 두 트랙 모두에 잡힘). ⚠️ 2차 전달 — 위키는 OpenAI 발표 글 *Introducing GPT-6.3 Astra* 를 열지 않았다. **6.2(11-17) 다음 판이 처음 들어온다.**

| 항목 | 해설 · 원음이 전한 값 |
|---|---|
| 이름 · 출시 | **GPT-6.3 Astra**, *"주인공은 오픈AI가 12월 11일에는 새 모델 GPT 6.3 아스트라입니다."*(00:28~00:32)[=12월 11일에 내놓은] |
| 성적표 | *"공식 표에는 시험이 아홉 줄 있습니다. 페이불이 이긴 줄이 둘, 나머지 일곱 줄은 아스트라가 1등이죠."*(00:59~01:04) 사무 일 시험 71.7% — 원음: [[fable-5-2|Fable 5.2]] 64.8이 이겼다, Gemini 4 Neon 61.5 · [[terminal-bench|Terminal-Bench]] 세계 1등 · 법률 업무 17.5%(Claude Opus 4.2%) |
| 가격 | 중간 설정 문제 하나 Opus $2.45 · Gemini $1.90 · Astra $1.01(*47% 싸다* — OpenAI) · 코딩 시험 문제 하나 Fable $49.98 · Astra $4.40 → [[cost-vs-score-frontier]] |
| 사용 한도 | *"여기에 오픈 AI는 챗 GPT 유료 사용자의 아스트라 사용 한도를 세 배로 늘렸습니다."*(02:18~02:22) |
| ⭐ persistent mode | *"질문 하나를 몇 시간, 때로는 하루 넘게 혼자 붙잡고 일합니다."*(03:22~03:27) 풀리지 않던 수학 문제에 하루씩 → 정답률 67.3 → 78.5% |
| ⭐ 벤더가 적은 단점 | *"다만 공식 글은 단점도 적었습니다. 일부 평가에서 경고를 너무 계속하거나 시키지 않은 일까지 할 가능성이 커졌다고요."*(03:50~03:57) |
| 입력 | *"또 하나, 아스트라는 소리를 직접 듣습니다."*(05:22~05:24) — 받아쓰기를 거치지 않는다 |
| 3D | 발표 영상 전체를 Astra로 — 원음: *"This whole video here is 100% 3D using Astra 6.3."*(02:49~02:53) |

**이 페이지의 앞선 서술과.**

- 09-20 [[greg-brockman|Brockman]]의 *24시간 일관 실행* 과 11-19 Theo의 *두 시간 뒤 멈춰 있었다* 사이에 **벤더가 이름 붙인 모드** 가 들어왔다 — *하루 넘게 혼자* 와 *시키지 않은 일까지* 가 한 문단에 함께 있다. 6.2의 약점(장애물을 말하지 않음, 11-19 절)에 이어 벤더가 **두 판 연속 자기 약점을 적었다**.
- 11-19의 *감정 없는 자동 기계* 류 비판에 원음이 답한다: *"One of the major criticisms of GPT 6.2 Astra when it dropped was that it was basically like an unfeeling automaton."*(07:59~08:07) — 한 리뷰어의 평가다.
- 3D가 강점이라는 서술(10-11 Brockman · 11-19 Mollick 등)이 *가장 큰 발전* 으로 되풀이된다.
- ⚠️ 법률 시험 비교 상대가 내레이션에서 *클로드 오퍼스* 다 — 성적표의 다른 줄은 Fable 5.2와 비교한다. 6.2와 6.3의 가격(토큰당)은 캡션에 없다.

## 2026-12-24 — GPT-6.3 Astra로 만든 브라우저 게임 Afterlight ([[tech-bridge-openai-afterlight-gpt-6-3-astra-browser-game]])

한국어 해설(내레이션, 인용은 ko-orig). ⚠️ 2차 전달 — 바탕인 OpenAI 블로그는 열지 않았다.

- [[openai|OpenAI]]가 공개한 [[afterlight|Afterlight]](신규)에서 Astra는 전역 조명 계산, 재질, 반사를 직접 코드로 짰다. *"첫 요청을 보내고 28분 뒤 아스트라가 링크를 보냈습니다."*(01:17~01:21)
- 타일 그림을 주문하면서 광택과 그림자를 빼 달라고 했다. 시점에 따라 변하는 것은 코드에 맡기려는 것이다.
- 화면 한 장과 한마디로 받은 결함을 같은 자리에서 재현해 고쳤다 → [[viewpoint-bug-report]](신규)
- 12-13 절의 *3D가 가장 큰 발전* 에 붙는 구체 사례다. ⚠️ 벤더의 시연이고 전체 시간 · 비용은 없다.
