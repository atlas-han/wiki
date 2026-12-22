---
title: Tejas Kumar
type: entity
category: person
tags: [ibm, ai-engineer, agent-harness, coding-agent, workshop, granite]
aliases: [Tejas Kumar, 테자스 쿠마르]
links:
  - https://www.youtube.com/watch?v=hUCn9ZnXujQ
  - https://tej.as/blog/how-to-build-a-coding-agent-harness
sources: [tech-bridge-tejas-kumar-harness-before-bigger-model]
created: 2026-12-22
updated: 2026-12-22
---

# Tejas Kumar

[[ibm|IBM]]에서 AI를 연구한다고 소개된 사람. [[ai-engineer|AI Engineer]] 워크숍에서 **열 줄짜리 빈 반복문** 에 도구 · 가드레일 · 캐시와 압축 · 단계 나누기를 하나씩 붙여 코딩 에이전트의 하네스를 지어 보였고, 이 위키에는 그 워크숍의 한국어 해설 [[tech-bridge-tejas-kumar-harness-before-bigger-model]](2026-12-06 업로드)로 처음 등장한다: *"출발점은 열 줄짜리 반복문입니다. IBM에서 AI를 연구하는 테자스 쿠마르가 워크숍에서 처음 띄운 코드예요."*(00:30~00:37)[=Tejas Kumar — 철자는 설명란] ⚠️ 해설 전달이다 — **본인의 원음은 캡션에 한 줄도 없고**(발췌 자리 여덟 곳, 약 1분 45초가 두 자막 트랙 모두 무캡션) 아래는 전부 한국어 내레이션이 옮긴 것이다.

## 소스에서 확인되는 것 (해설 전달)

- **두 번의 삭제 데모.** 처음엔 모델이 말로 묻고 다 지웠고(*"그가 상관없다고 답하자 정말로 다 지웠어요."*(02:50~02:52)), 관문을 단 뒤엔 하네스가 멈췄다 → [[hard-vs-soft-enforcement]]
- **비용.** 캐시 · 긴 도구 결과 자르기 · 9만 토큰 압축 — *"이 모델은 프롬프트가 10만 토큰을 넘으면 그 요청 전체 값이 다섯 배가 된다는 게 그의 설명입니다."*(04:29~04:33) → [[prompt-caching]] · [[context-resets-and-compaction]]
- **단계.** 99% × 120단계 = 약 29%, 10단계 남짓씩 끊고 재시도하면 85% — *"다만 이건 실험 결과가 아니라 그가 자기 스타트업의 작업을 두고 낸 계산과 예측입니다."*(05:32~05:36) → [[chain-length-reliability]]
- **블로그의 한 줄.** *"압축은 비용을 고치고 성공률을 고치는 건 단계뿐이라고요."*(05:55~05:58)
- **갈아 끼우기.** 와이파이를 끄고 IBM의 작은 모델 Granite로 노트북에서, 도구를 브라우저로 바꿔 행사 발표 공모 찾기.
- **교훈 네 줄.** *"더 큰 모델을 사기 전에 사슬을 줄여라."*(07:23~07:25) *"값이 뛰기 전에 압축해라."*(07:27) *"되돌릴 수 없는 행동 앞에는 관문을 둬라."*(07:30~07:32) *"그리고 제품이란 결국 내 일의 규칙이다."*(07:32~07:34) → [[harness-engineering]] · [[agent-harness-design]]

## 미해결

- 본인의 말은 인용이 0건이다. 저장소를 지운 뒤의 장면(02:56~03:06) · 살 것에 대한 *꽤 현실적인 이유*(07:13~07:23) · 교훈 뒤의 발췌(07:37~07:56)는 내용 미상이다.
- *자기 스타트업* 이 무엇인지, IBM에서의 직함은 캡션에 없다. 위키는 원본 워크숍(`hUCn9ZnXujQ`)과 원문 글을 열지 않았다. 한글 표기는 내레이션을 따랐고 발음은 확인하지 않았다.

## References

- [[tech-bridge-tejas-kumar-harness-before-bigger-model]] · [[ibm]] · [[ai-engineer]] · [[harness-engineering]] · [[chain-length-reliability]]
