---
title: "Tech Bridge — 클로드 코드 만든 사람이 직접 공개한 요즘 사용법 12가지 (한국어 해설, Boris Cherny의 X 글)"
type: source
tags: [boris-cherny, claude-code, claude-code-projects, claude-tag, cloud-agents, auto-mode, verification, routines, mcp, product-principles, code-review, explainer-video, korean-narration, video]
source-url: https://www.youtube.com/watch?v=ceRIXPaMvRY
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Boris Cherny의 X 글(위키 미열람)
date-published: 2026-12-27
ingested: 2026-12-28
created: 2026-12-28
updated: 2026-12-28
---

# Tech Bridge — 클로드 코드 만든 사람이 직접 공개한 요즘 사용법 12가지

[[tech-bridge|Tech Bridge]]의 **9:13 한국어 해설, 공식 챕터 14.** [[boris-cherny|Boris Cherny]]가 X에 올린 요즘 [[claude-code|Claude Code]] 사용법 열두 가지를 원문 순서대로 옮긴다. 옆에서 하나씩 시키는 대신 큰 일을 맡기고 스스로 확인할 방법을 주라는 것이 해설의 정리다.

> **트랙과 인용.** 시각이 붙은 인용은 한국어 내레이션(ko-orig, `variant=unified`)이다. 무캡션 구간도 원음 발췌도 없다.
>
> ⚠️ **X 글은 열지 않았다.** 설명란의 Anthropic 글 두 편은 2026-12-28에 열어 3번과 9번의 숫자를 대조했고 어긋난 곳은 없었다. 식당 · 화분 · 택시 비유가 원문의 것인지는 모른다.

## 열두 가지

### 1. 프로젝트 (00:20~01:19)

- *"일의 95%를 프로젝트라는 곳에서"*(00:21) 한다. 큰 일을 맡기면 매니저 역할의 Claude가 쪼개 다른 Claude들에게 나눠 준다. → [[claude-code-projects]]
- 예전 방식의 문제: *"예전에는 터미널 창을 여러 개 띄워 놓고 클로드가 멈출 때마다 찾아다녔습니다."*(00:23~00:28)
- 나머지 5%는 Slack에서 부르는 [[claude-tag|태그]]다. 터미널을 더 좋아하는 동료도 많다고 한다.

### 2. 클라우드 (01:19~02:06)

- *"노트북을 덮어도 일이 계속됩니다."*(01:46~01:48) 옮긴 지 여섯 달쯤이다. 로컬에는 작업 폴더 정리와 과부하로 멈추는 노트북이 따라왔다.
- 로컬에 남긴 일은 느린 와이파이 고치기와 디스크 정리다. → [[cloud-agent-delegation]]

### 3. auto mode (02:06~03:04)

- *"사람들은 허락 요청의 97%를 승인하고 있었습니다."*(02:16~02:18)
- 테스터 1,053명의 작업에 위험한 명령을 하나씩 끼워 넣은 실험: *"사람이 잡아낸 건 13.6% 오토 모드는 89%를 막았습니다."*(02:34~02:36)
- 사람은 오래 할수록 더 놓쳤다: *"처음에는 17%를 잡다가 나중에는 5%로 떨어졌어요."*(02:43~02:45) 원문은 앞서 본 요청이 50개를 넘은 뒤의 값이라고 적는다. → [[transcript-classifier]]
- 운영 서버를 크게 바꿀 때는 사람이 직접 보라고 권한다.

### 4. 스스로 확인할 방법 (03:04~03:57)

- ⭐ *"1년 전에도 지금도 똑같이 중요한 건 어쩌면 이것 하나일지 모른다고 했어요."*(03:07~03:11)
- 앱이면 시뮬레이터, 웹이면 브라우저다. 가장 좋은 방법으로 verify 스킬을 꼽는다. 공개한 설명서는 짧고, 일부러 망가뜨려 보라고 적혀 있다.
- 마지막 줄: *"무엇을 실행했고 무엇이 나왔는지 말할 것. 안 되면 에러를 보여 줄 것."*(03:46~03:48) → [[agent-verification-skill]]

### 5. 루틴 (03:57~04:28)

- 쓰지 않는 코드 지우기, 앱을 마구 건드려 고장 찾기, 들쭉날쭉한 테스트 고치기, 끝난 실험 정리, 앱 용량 줄이기, 자동 검사 빠르게 하기, 문서 맞추기.
- 만드는 법: *"클로드에게 말로 부탁하면 되고 완벽한 문장을 쓰려고 애쓸 필요도 없대요."*(04:22~04:26) → [[scheduled-agent-automations]]

### 6. 결과를 말한다 (04:28~05:05)

- 나쁜 예는 걸음마다 적은 지시다. 좋은 예: *"됐다 안 됐다 하는 테스트의 근본 원인을 고쳐줘. 자료는 자동 검사 기록에서 찾고 빠짐없이 매주 해줘."*(04:44~04:50)
- 그래도 적어 줄 것은 셋이다: *"어떤 자료를 볼지, 얼마나 꼼꼼히 할지, 얼마나 자주 할지요."*(04:59~05:03) → [[goal-level-delegation]]

### 7. 도구 연결 (05:05~05:37)

- Claude가 엉뚱한 판단을 하면 묻는다: *"무엇을 알았더라면 더 잘했을까?"*(05:12~05:13)
- GitHub, Slack, Google 문서, Datadog, BigQuery를 모든 세션에 연결했다. → [[model-context-protocol]]

### 8. 원칙을 코드 옆에 (05:37~06:12)

- 실험 중인 방법이다. 제품 원칙, 디자인 원칙, 무엇을 막아야 하는지 적은 보안 문서 세 가지다.
- 보안 문서가 없으면 *"최악을 상상하고 지나치게 조심할 수 있거든요."*(06:02~06:06) 적어 두면 더 조이는 것이 아니라 **덜 과하게** 판단한다는 점이 눈에 띈다.

### 9. 리뷰와 승인 (06:12~06:50)

- 리뷰, 깨진 테스트 수정, 병합 승인을 대부분 Claude가 한다.
- *"합친 코드는 석 달 사이 두 배 넘게 늘었는데 되돌림 비율은 40% 넘게 줄었습니다."*(06:37~06:42) 원문도 6월에서 9월 사이의 같은 수치다.
- *"위험이 낮으면 자동으로 넘어가고 높으면 두 사람이 확인해요."*(06:45~06:48) → [[risk-proportional-human-review]] · [[tech-bridge-anthropic-code-review-seven-layers]]

### 10. 목표 숫자 (06:50~07:19)

- *"파란 버튼을 누르면 0.5초 안에 열리게 하죠."*(06:57~06:59) 여기에 *"거기에 닿을 때까지 계속 고치고 시험해."*(07:01~07:03)를 붙인다. 자동 검사는 오래 걸리는 경우까지 5분 안이 목표다. → [[verifiable-goals]]

### 11. 설명 영상 (07:18~07:45)

- 낯선 코드는 설명 영상을 만들어 달라고 한다. 공개한 예는 코드의 변화를 *"17초도 안 되는 시간에 보여줍니다."*(07:31~07:33) 코드 리뷰와 설계 논의에도 붙인다.

### 12. 가장 많이 틀리는 것 (07:45~08:32)

- ⭐ *"너무 어려울 것 같은 일을 클로드에게 시켜 보라는 거예요."*(07:50~07:52) 모델은 몇 달마다 좋아지는데 많은 사람이 처음 배운 방식에 머문다.
- 크기를 바꾼다: *"테스트 하나를 고치는 대신 모든 테스트를 고치고 다시 깨지지 않게 계속 지키게 하세요."*(08:10~08:14)
- 안 되면 *"한두 달 뒤에 다시 시켜 보라고 합니다."*(08:28~08:30) → [[capability-time-window]]

## 위키의 읽기

- 사흘 전 편([[tech-bridge-boris-cherny-lex-fridman-thousands-of-agents-day]])에서 프로젝트의 몫은 약 90%였다. 여기서는 95%다. ⚠️ 두 말의 날짜 간격과 세는 기준(코딩 대 일)은 확인하지 못했다.
- 열두 가지는 하나의 순서로 읽힌다. 4번(확인)이 있어야 10번(목표 숫자)과 5번(루틴)이 혼자 돌고, 3번과 9번(승인 자동화)이 사람을 기다리는 시간을 없앤다.

## ⚠️ 유보

- 도구를 만든 사람이 자기 도구를 쓰는 법이다. 비용은 거의 언급되지 않는다.
- 3번과 9번의 수치는 모두 [[anthropic|Anthropic]]의 자체 연구와 집계다. auto mode 실험은 실제 업무가 아닌 시험 환경에서 했다(원문).

## 등장 인물 · 조직 · 개념

- 인물: [[boris-cherny]]
- 조직 · 제품: [[anthropic]] · [[claude-code]] · [[claude-code-projects]] · [[claude-tag]]
- 개념: [[transcript-classifier]] · [[agent-verification-skill]] · [[scheduled-agent-automations]] · [[cloud-agent-delegation]] · [[goal-level-delegation]] · [[capability-time-window]] · [[risk-proportional-human-review]] · [[verifiable-goals]]

## References

- 영상: https://www.youtube.com/watch?v=ceRIXPaMvRY (raw: `01.raw/articles/2026-12-27_클로드 코드 만든 사람이 직접 공개한 요즘 사용법 12가지.md`)
- 원문(위키 미열람): https://x.com/bcherny/status/2135821781680509089
- 2026-12-28 열람, raw에는 저장하지 않음: https://claude.com/resources/articles/auto-mode-default-in-claude-code · https://claude.dev/blog/solving-code-review-at-anthropic/
