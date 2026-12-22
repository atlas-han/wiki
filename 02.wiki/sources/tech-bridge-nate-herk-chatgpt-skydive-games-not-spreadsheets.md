---
title: "Tech Bridge — 챗GPT Skydive 실사용 테스트, 게임보다 표가 답답했던 이유 | Nate Herk (한국어 해설): 말로 맥을 조작해 게임 만들기 · 고쳐 말하기 · 두 갈래 일 맡기기 · 표와 차트 · 긴 문서에서 드러난 느림 · 재시작 · API와 CLI가 먼저"
type: source
tags: [nate-herk, openai, chatgpt, skydive, computer-use, voice-control, codex, google-sheets, canva, game-building, live-steering, api-first, cli, commentary-format, korean-narration, english-dub, video]
source-url: https://www.youtube.com/watch?v=cFJ_SNWsL2Y
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Nate Herk의 실사용 영상 (원본 링크 설명란에 없음)
date-published: 2026-12-16
ingested: 2026-12-22
created: 2026-12-22
updated: 2026-12-22
---

# Tech Bridge — 챗GPT Skydive 실사용 테스트, 게임보다 표가 답답했던 이유 (Nate Herk)

[[tech-bridge|Tech Bridge]]의 **9:08 한국어 해설, 공식 챕터 8.** [[nate-herk|Nate Herk]]가 [[openai-skydive|ChatGPT Skydive]](신규 — 화면을 보고 말을 들으며 맥을 직접 조작하는 기능)로 도시 건설 게임을 만들고([[codex|Codex]] 병행) 최근 영상 다섯 편의 성적을 구글 시트로 정리한 장면을 따라간다. 줄기는 첫 문장 그대로다 — **게임은 추천, 표는 비추천.** 화면을 같이 보며 중간에 고쳐 말할 일이 있으면 편하고, 완성본만 받으면 되는 일은 느리고 비싸다. 위키는 이 판단 기준을 [[live-steering-vs-delegation]](신규)으로 정리했다.

해설의 질문: *"그럼 컴퓨터로 하는 일 가운데 뭘 맡겨야 시간을 아낄 수 있을까요?"*(00:15~00:19)

해설의 답: *"일을 맡기기 전에 한번 생각해 보세요. 완성된 걸 받아보면 되는 일인가? 화면을 보면서 중간중간 내가 할 말이 있나?"*(09:00~09:06)

> **트랙과 인용.** `ko` = `ko-orig`(`kind=asr&lang=ko&variant=unified`)는 한국어 내레이션, `en-orig`는 내레이션 자리에서 영어 **더빙의 ASR** 이다(인용하지 않음). **한국어 인용은 ko-orig, 영어 인용은 두 트랙에 같은 영어로 잡힌 Nate Herk의 원음 여섯 자리다.** ⚠️ 이 회차에도 영상 포맷 목록을 받지 못해 오디오 트랙 구성을 info.json으로 확인하지 못했다.
>
> ⭐ **무캡션 구간이 없다.**
>
> ⚠️ **ASR 표기.** 인용 안에서는 ASR 그대로 두고 `[=판독]` 을 붙였다.
>
> ⚠️ **해설이고 2차 전달이다.** 설명란에 원본 영상 링크가 없어 위키는 원본을 확인하지 못했다. Skydive의 사양은 캡션에 없다.

## 1. Skydive 실사용 테스트 (00:00~00:20)

- 첫 문장: *"스카이다이브로 게임은 추천, 표는 비추천입니다."*(00:00~00:02)[=Skydive] *"똑같이 말로 부탁했더니 표에 색도 입히고 차트도 그려줍니다."*(00:07~00:11)
- *"그런데 직접 써 둔 사람은 표 작업은 말립니다."*(00:13~00:15)[=써 본 사람]

## 2. 게임을 직접 해보라고 했다 (00:20~01:32)

- 게임 테스트: *"지켜보던 허크는 마음이 급해져요. 게임에 이상한 데가 없는지 구석구석 좀 빨리 눌러봤으면 좋겠거든요."*(00:26~00:32)[=Herk]
- 원음: *"Can you go faster? Like test features faster, click around, try things, just move a lot quicker than this."*(00:36~00:41) *"Okay, so it's fast forwarding. But can you yourself try things faster?"*(00:44~00:47) *"try to find the edge cases"*(00:52)
- **고쳐 말하기**: *"빨리 하랬더니 게임 속 시계를 빨리 돌린 겁니다."*(00:54~00:56) *"같이 보고 있으니 곧장 고쳐 말할 수 있죠."*(00:56~00:58)
- 처음 말을 걸 때도: *"어디에 글을 쓰면 되는지 알려달라고 하자 화면에 직접 표시해 줘요."*(01:04~01:08) 크롬 계정도 *"그걸로 하자고 했다가 아, 잠깐 다른 걸로 바꿔줘 하고 말을 바꿉니다."*(01:10~01:15)
- 비유: *"어느 골목 앞에 서 있는지 보이면 거기 말고 바로 다음 골목 이 한마디면 되잖아요."*(01:17~01:22)

## 3. 말로 도시를 짓는 순서 (01:32~02:27)

- *"그런데 처음부터 어느 골목으로 갈지 나도 모르면 어떨까요? 이 게임도 처음에 도시를 만들자는 얘기조차 없었습니다."*(01:25~01:31) *"재미로 뭘 만들어볼까 물었더니 구슬이 굴러가는 장치도 나오고 작은 도시도 나와요."*(01:31~01:35)
- 원한 것: *"원하는 건 일하다가 잠깐씩 열어볼 수 있는 게임이에요. 인공지능한테 일을 시켜놓고 답을 기다리는 그 짧은 틈에 말이죠."*(01:40~01:46)
- **두 갈래**: *"코덱스에서 한쪽은 게임을 계속 만들고 다른 쪽은 건물이나 자동차를 어떻게 그릴지 시안을 뽑는 겁니다."*(02:05~02:10)[=Codex] *"허크는 스카이다이브한테만 말하면 돼요."*(02:12~02:14) → [[codex]]

## 4. 도시 한복판에 내 얼굴을 (02:27~03:41)

- 일부러 어려운 주문: *"컴퓨터에서 내 사진을 찾아서 어떤 걸 쓸지 나한테 먼저 보여 줘. 사진을 보면서 캔바의 그리기 도구로 최대한 똑같이 그려달랍니다."*(02:38~02:47)[=Canva] *"마우스로 그림 그리는 속도가 얼마나 빨라졌는지도 보려고요."*(02:48~02:50)
- 원음 — 두 갈래를 잊지 않는다: *"It's doing such a good job at managing those two threads and then also coming back over here and not forgetting about the goal of painting this picture."*(03:02~03:08) *"It feels like you're literally Just talking to a human."*(03:11~03:12)
- 결과: *"허크도 이걸 보고 잘 그렸다는 말은 차마 못 해요."*(03:24~03:26) *"마음에 안 들면 그 자리에서 바꿔 달라고 하면 됩니다. 허크는 게임이나 웹사이트를 만들 때 이 점이 좋대요."*(03:34~03:40)

## 5. 표도 잘 만들었는데 (03:41~05:09)

- 부탁: *"최근 영상 다섯 편을 놓고 비교해 달라고 합니다."*(03:53~03:55) 원음: *"could you throw this all in a quick Google sheet for me just so I can actually look at the data?"*(04:05~04:08)
- *"보기 좋게 색깔도 좀 넣어 줘."*(04:18~04:21) *"차트에 쓸 데이터만 따로 모으는 겁니다. 차트는 또 다른 탭에 들어가고요."*(04:23~04:28)
- 결론 한 문장: *"클릭률도 높고 평균 시청 시간도 긴 영상이 하나 눈에 띕니다. 다만 영상마다 공개 시점이 달라 비교할 때 조심해야 해요."*(04:38~04:44)
- *"표를 보며 그때그때 말로 물어보니 꽤 편해 보이죠."*(04:56~04:59)

## 6. 아이디어를 내고 문서에 옮기는 일 (05:09~06:46)

- *"표를 보면서 묻고 답하는 동안엔 잘 안 보이던 게 긴 문서를 하나 써달라고 하니까 드러납니다."*(05:03~05:08) — 초보자 일주일 과정 개편: 마지막 날까지 간 사람들의 이야기를 찾고, *"그래서 날마다 완료 기준을 붙여달라고 해요."*(05:38~05:40)
- *"여기서부터는 호크도 화면을 보면서 할 말이 별로 없어요. 글자가 채워지길 기다릴 뿐이죠."*(05:50~05:55)[=Herk]
- **원음 — 무엇이 빠르고 무엇이 느린가**: *"But look how slow this is. Like truthfully, the typing is not very fast. It's the video vision, it's the real time listening. That's what's fast."*(05:57~06:02) *"a CLI could do much more efficient and also cheaper."*(06:07~06:09)
- 내레이션의 풀이: *"프로그램끼리 데이터를 한꺼번에 주고받을 수 있는 통로가 있을 때는 그쪽으로 보내면 됩니다."*(06:20~06:24) *"이때 쓰는 게 명령줄 도구입니다."*(06:30~06:32)
- 판정: *"그래도 자기가 쓰던 방식보다 표가 눈에 띄게 빨리 완성되는지는 모르겠다는 겁니다."*(06:41~06:45)

## 7. 같은 부탁을 두 번 했다 (06:46~07:42)

- 파일 위치를 보여 달라는 부탁에 *"이번에는 반응 자체가 굼떠요."*(06:51~06:53) 원음: *"Yeah, this is really slow right now. I'm going to stop this and then I'm just going to go ahead and start it again"*(07:03~07:06) → *"Oh my gosh. Yeah, it feels a lot quicker now."*(07:22~07:24)
- **내레이션의 유보**: *"다른 사람도 그런지 찾아봤지만 당장 같은 사례는 못 찾았어요."*(07:28~07:32) *"오래 켜둔 탓인지 동시에 벌린 일이 많아서인지 이 장면만으론 가릴 수 없습니다. 얼마마다 껐다 켜야 한다고 정할 근거도 없고요."*(07:34~07:40)

## 8. 화면을 꼭 눌러야 하는 일 (07:42~09:08)

- 맞는 일: *"예전에 동영상 설정을 100개나 손으로 바꿨던 적이랍니다. 한꺼번에 바꾸는 버튼이 없어서요."*(07:46~07:51) *"대신 클릭해 주기만 해도 시간이 남습니다."*(07:59~08:00)
- **원음 — 규칙**: *"is there an API? Is there a CLI? If yes, use those a hundred times out of a hundred. If you need to be steering real time and it it's not very automation friendly"*(08:11~08:20) *"then that's when you would reach for something like this."*(08:21~08:23)
- 스스로 깨달음: *"이거 그냥 코덱스에 부탁했으면 사용량이 훨씬 적게 들었을 텐데."*(08:40~08:44) *"앱을 많이 오간다고 꼭 쓸 필요는 없죠."*(08:44~08:45)
- 맺음: *"반대로 표를 다 채울 때까지 옆에서 할 말이 딱히 없다면 굳이 그 과정을 지켜볼 이유도 없겠죠."*(08:54~09:00) → [[live-steering-vs-delegation]]

## 위키의 읽기

- **빠른 것은 눈과 귀, 느린 것은 손** 이라는 Herk의 진단(*the typing is not very fast. It's the video vision, it's the real time listening. That's what's fast*)이 이 편의 축이다. 그래서 가치는 *대신 해 주는 것* 이 아니라 **같이 보며 바로 고쳐 말할 수 있는 것** 에 있다 — 게임 속 시계를 빨리 돌린 오해를 한마디로 바로잡은 장면이 그 예다.
- 규칙(*API · CLI가 있으면 100번 중 100번 그쪽*)은 [[agent-native-interface]]가 말하는 *에이전트에게 맞는 입구* 와 같은 방향이다 — 화면 조작은 그 입구가 없을 때의 대안이다. ⚠️ 이 연결은 위키의 읽기다.
- 사용량 비용: 앱을 여러 번 오가는 일도 Codex에 맡겼으면 *사용량이 훨씬 적게* 들었으리라는 자각은 화면 조작의 비용이 속도만이 아님을 보여 준다(토큰 · 사용량 수치는 캡션에 없다).

## ⚠️ 유보

- 한 사람의 하루치 실사용이다. 속도 비교(*눈에 띄게 빨리 완성되는지는 모르겠다*)는 체감이고 측정이 없다.
- 재시작 뒤 빨라진 까닭은 정해지지 않았다(내레이션 스스로 유보).
- Skydive의 사양(출시 시점 · 요금 · OS · 사용량 한도)은 이 소스에 없다.
- 원본 영상 링크가 설명란에 없다.

## 등장 인물 · 조직 · 개념

- 인물: [[nate-herk]]
- 조직 · 제품: [[openai]] · [[openai-skydive]](신규) · [[codex]] · Google Sheets · Google Docs · Google Drive · Canva · Chrome
- 개념: [[live-steering-vs-delegation]](신규) · [[agent-native-interface]]

## References

- 영상: https://www.youtube.com/watch?v=cFJ_SNWsL2Y (raw: `01.raw/articles/2026-12-16_챗GPT Skydive 실사용 테스트, 게임보다 표가 답답했던 이유 Nate Herk.md`)
- 설명란: 원본 링크 없음
- [[tech-bridge]] · [[nate-herk]] · [[openai-skydive]] · [[live-steering-vs-delegation]]
