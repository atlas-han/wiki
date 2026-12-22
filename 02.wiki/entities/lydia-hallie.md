---
title: Lydia Hallie
type: entity
category: person
tags: [anthropic, claude-code, developer-relations, best-practices, speaker]
aliases: [Lydia Hallie, 리디아 할리, 리디아, Lydia]
links:
  - https://www.youtube.com/watch?v=vlfCjWuv4es
sources: [tech-bridge-lydia-hallie-rethinking-claude-code-best-practices, tech-bridge-fable-5-2-start-with-opus, tech-bridge-lydia-hallie-best-practices-blog-login-example]
created: 2026-11-13
updated: 2026-12-22
---

# Lydia Hallie

[[anthropic|Anthropic]] [[claude-code|Claude Code]] 팀 소속(설명란 · 내레이션 근거). AI Engineer Code Summit에서 *"Rethinking Claude Code Best Practices"* 를 발표했고, [[tech-bridge|Tech Bridge]]의 한국어 해설로 위키에 들어왔다.

> ⚠️ **본인 원음은 위키에 없다.** 해설 영상의 발표 발췌는 ko-orig에 캡션이 없어 내용 미상이고, 아래는 모두 해설자의 요약이다. 직함 · 경력은 발화되지 않는다.

## 위키에서 알려진 것

- [[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]](2026-11-12 업로드) — 예전 모범 사례를 **사람이 하던 다섯 가지 일(조종 · 승인 · 거절 · 확인 · 시작)** 로 정리하고, 각각이 모델 · auto mode · 거절 규칙과 환경 · 훅과 CI · Claude로 옮겨 갔다고 말한다 → [[human-loop-roles-relocation]].
- 거절 규칙의 기준은 질문 하나 — *되돌릴 수 있는가?*(챕터 제목, 발화는 무캡션) → [[action-reversibility]].
- 본인 팀의 운영(해설 전달): 모든 PR을 Claude가 새 컨텍스트에서 먼저 리뷰하고 사람 리뷰 수를 위험도로 정한다(0 · 1 · 2명) · 지휘자 세션은 Fable, 작업 스레드는 Opus 5.5 → [[risk-proportional-human-review]] · [[model-mixing-economics]].
- 제안: *평소보다 훨씬 큰 일 하나를 클라우드에서 돌려 보고, 내가 어디서 아직 끼어드는지 보라.*

## References

- [[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]]

## 2026-11-18 — 두 번 불려 나오지만 말은 캡션에 없다 ([[tech-bridge-fable-5-2-start-with-opus]])

Fable 5.2 종합 해설이 Lydia Hallie의 발표를 두 번 끌어온다 — 출시 *이틀 뒤* 발표의 첫머리(01:35~01:37 소개), 그리고 마지막 보고서에 *"리디아는 여기에 두 가지를 보탭니다."*(07:26) ⚠️ **두 대목 모두 바로 뒤가 무캡션**(01:40~01:58 · 07:28~07:43)이라 무슨 말이었는지는 이 소스로 알 수 없다. 발표 내용은 [[tech-bridge-lydia-hallie-rethinking-claude-code-best-practices]] 쪽을 볼 것.

## 2026-12-22 — 같은 제목의 *글* 을 따라간 두 번째 해설 ([[tech-bridge-lydia-hallie-best-practices-blog-login-example]])

11-12 편이 AI Engineer Code Summit **발표** 를 따라갔다면, 이 편(12-19 업로드, 9:51)은 설명란이 링크한 claude.dev **블로그 글** *Rethinking Claude Code best practices* 를 로그인 예제 하나로 따라간다. 바탕이 글이라 본인의 목소리 자리는 없다 — 아래는 전부 내레이션이 옮긴 말이다. 내레이션은 그를 *"엔트로픽 엔지니어 리디아 할리"*(00:04~00:06)[=Anthropic · Lydia Hallie]로 소개한다.

- 완료 조건 먼저: *"그래서 리디아는 클로드가 코드를 고치기 전에 어떤 결과가 나와야 일이 끝나는지부터 테스트로 써보라고 합니다."*(01:03~01:10)
- 지침 파일에서 뺄 것: *"리디아는 이 파일에서 프로젝트가 무슨 기술을 쓰는지, 어떤 폴더부터 살펴봐야 하는지 같은 설명은 되게 빼도 된다고 합니다."*(02:21~02:29)[=대개]
- 되돌릴 수 있나: *"리디아는 이렇게 물어보라고 합니다. 한 번 잘못되면 되돌릴 수 있나?"*(04:01~04:05)
- 샌드박스의 한계: *"리디아도 악의적인 코드까지 완전히 가둘 수 있다고 믿진 말라고 합니다."*(05:02~05:07)
- 팀의 운영: *"리디아 팀은 세 번 시도하면 그만두게 해둔다고 합니다."*(07:04~07:06) *"리디아 팀에선 모든 PR을 클로드가 먼저 읽습니다. 단 코드를 짠 대화 창과는 따로 열죠."*(07:56~08:03)
- 맺음의 권고(11-12 편과 같다): *"리디아는 일단 큰 일을 맡겨보라고 권합니다. 그러고는 어디서 클로드가 멈춰 나를 다시 부르는지 살펴보라는 거예요."*(09:11~09:16)

⚠️ 위키는 원문 글을 열지 않았다. 발표 해설에 없던 것(분모 단서 · 저장된 허용 규칙 · 세 번 · 클라우드 작업이 설정 파일을 읽지 않음)이 글에 있는 것인지 해설자가 더한 것인지는 모른다.
