---
title: "Tech Bridge — VPN부터 백신까지 확인한 클로드, 결국 사과했습니다 (한국어 해설, 클로드 데스크톱 기기 검사)"
type: source
tags: [anthropic, claude-desktop, device-fingerprinting, privacy, fraud-prevention, account-resale, transparency, vpn, umber-finch, korean-narration, video]
source-url: https://www.youtube.com/watch?v=AekGeDRhjRM
source-type: video
author: Tech Bridge (한국어 해설) · 바탕 Anthropic 도움말 *Removing a fraud prevention test from Claude*(원문 대조) · Addy Osmani 사과문(X, 미열람) · BleepingComputer 보도(미열람)
date-published: 2026-12-30
ingested: 2026-12-31
created: 2026-12-31
updated: 2026-12-31
---

# Tech Bridge — VPN부터 백신까지 확인한 클로드, 결국 사과했습니다

[[tech-bridge|Tech Bridge]]의 **8:47 한국어 해설, 공식 챕터 5.** [[anthropic|Anthropic]]이 2026년 12월 클로드 데스크톱 앱에서 일부 개인 계정의 **기기 정보** 를 모은 일과 그 뒤의 사과를 다룬다. 물음은 셋이다. 왜 봤나, 무엇을 가져갔나, 내 계정도 해당됐나.

> **트랙과 인용.** 시각만 붙은 인용은 이 해설의 ko-orig다. `도움말` 은 Anthropic 지원 문서 원문이다(2026-12-31 열람).
>
> ⚠️ **수집 범위와 대상은 모두 검사를 한 회사의 설명이다.** 위키는 앱의 코드를 보지 않았다. BleepingComputer 기사는 403으로 열리지 않았고 X의 사과문은 열지 않아, 두 자료의 내용은 해설의 전달이다. 이 페이지를 쓴 도구도 Anthropic의 모델이다.

## 1. 왜 확인했나 (00:23~02:31)

- 계정을 대량으로 만들어 이용이 정지된 사람이나 지원하지 않는 지역의 사람에게 파는 일이 늘었다는 설명이다.
- 이메일이 다른 두 계정이 같은 컴퓨터에서 나왔는지 보려고 기기를 구별하는 정보를 모은다. → [[device-fingerprinting]](신규)
- 한계도 짚는다: *"같은 컴퓨터를 썼다는 사실만으로 누가 계정을 팔았다고 단정할 수는 없습니다."*(01:19~01:23) 어떤 기준을 적용했는지는 공지에 없다.
- 드러난 경위: 한 개발자가 윈도우용 앱에서 Umber Finch라는 파일을 찾아 공개했다.
- ⭐ 보도의 **136** 은 결과를 적는 양식의 칸 수다. 칸이 있다는 것만으로는 *"읽은 값을 엔트로픽에 보냈는지 알 수 없습니다."*(02:15~02:19)

## 2. 무엇을 가져갔나 (02:33~05:15)

| 갈래 | 도움말의 목록 |
|---|---|
| 기기 식별자 | 기기 ID, 부품 일련번호, 보안 칩(TPM)의 공개 키 |
| 하드웨어 | 프로세서, 메모리, 그래픽카드, 디스크 모델 |
| 시스템 · 보안 | 운영체제 버전, 디스크 암호화, 백신 상태 |
| 네트워크 | 연결 종류, VPN · 프록시 사용 여부 |
| 지역 | 시간대, 언어, 국가 |
| 기기 상태 | 원격 접속 여부, 회사 · 학교의 관리 여부 |
| 특정 도구 | 기기를 위장하는 도구 등이 있는지 |

- 읽지 않았다는 것: *"we did not read your chats, your documents, or anything you typed."*(도움말)
- 식별자는 보내기 전에 컴퓨터에서 해시했다. 예외는 앱이 직접 만든 공개 키로, 받은 뒤 저장하기 전에 해시했다.
- 해시해도 구별은 된다: *"같은 번호를 같은 조건에서 같은 방식으로 바꾸면 같은 결과가 나옵니다."*(04:50~04:54)

## 3. 내 계정도 해당됐나 (05:16~08:23)

| | 검사 |
|---|---|
| Free · Pro · Max · Ultra로 데스크톱 앱 사용, 12-15~12-27 | 이 가운데 10% 미만 |
| Team · Enterprise · API 계정, 터미널의 Claude Code | 하지 않음 |
| 회사 노트북에서 개인 계정으로 로그인 | 대상이었을 수 있음 |
| iOS · Android 앱 | 비슷한 검사 코드가 있었고 중단. 비율은 밝히지 않음 |

- 기준은 기기가 아니라 계정이다: *"회사 컴퓨터를 썼다는 사실보다 어떤 계정으로 접속했지가 중요한 이유입니다."*(06:03~06:09)
- Umber Finch 파일이 있어도 검사가 돌았다는 증거는 아니다. 앱은 서버에 검사해도 되는지 물을 때, 수집 전에 파일을 만들었다.
- ⭐ *"허가를 요청받은 쪽은 컴퓨터 앞에 앉은 사용자가 아니라 엔트로픽 서버였습니다."*(07:16~07:19)

## 4. 사과와 그 뒤 (07:21~08:47)

- [[addy-osmani|Addy Osmani]]의 사과문(해설 전달): 사용자가 정보 사용을 알아내려고 *"별도 프로그램까지 구해야 하는 건 잘못됐다고 했습니다."*(07:26~07:29)
- 회사가 인정한 것: *"this code was broader than the test required, and could have allowed for access to data that we did not collect."*(도움말)
- 검사는 모든 사용자에게서 껐다. 코드까지 없애려면 업데이트한다: stable 20.3155.2, latest 20.9373.0 이상, staggered 19.39161.8 이상(도움말). 리눅스와 회사 관리 기기는 자동 업데이트가 아니다.
- 수집한 정보는 지우는 중이고 신청은 필요 없다. 법으로 보관해야 하는 일부는 예외다.

## 원문과 대조

| 해설 | 도움말 |
|---|---|
| 기기 번호와 부품 일련번호를 해시했다 | 보안 칩(TPM)의 공개 키도 함께다. 해설은 앱이 만든 키만 말한다 |
| VPN을 확인했다 | 프록시도 확인했다 |
| *화면에 보이는 번호* 가 코드를 없앤 버전 | 위의 세 버전 |
| 제대로 알리지 않았다며 사과했다 | 도움말의 표현은 코드가 *"led to confusion about what data we were collecting, and why"*(도움말)에 가깝다. 사과라는 말은 도움말에 없고 X 글의 것으로 전해진다 |

## 위키의 읽기

- 사용자가 확인할 수 있는 것과 없는 것이 갈린다. 파일의 존재와 앱 버전은 직접 볼 수 있지만, 내 기기가 10%에 들었는지와 삭제가 끝났는지는 회사의 말을 믿을 수밖에 없다. 도움말에도 계정별로 알려 준다는 안내는 없다.
- 회사가 사용자에게 알리지 않은 장치를 나중에 인정한 일은 올해 두 번째로 위키에 들어왔다. 6월의 보이지 않는 안전장치는 [[anthropic]]에 있다.

## ⚠️ 유보

- 136개 항목의 분석은 보도를 거친 해설의 전달이다.
- 검사가 계정 판매를 얼마나 찾았는지는 어디에도 없다.
- 삭제가 언제 끝나는지, 법적 예외가 무엇인지 적혀 있지 않다.

## 등장 인물 · 조직 · 개념

- 인물 · 조직: [[anthropic]] · [[addy-osmani]]
- 개념: [[device-fingerprinting]](신규) · [[hidden-harness-calls]]

## References

- 영상: https://www.youtube.com/watch?v=AekGeDRhjRM (raw: `01.raw/articles/2026-12-30_VPN부터 백신까지 확인한 클로드, 결국 사과했습니다.md`)
- 원문 대조(2026-12-31 열람): https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
- 미열람: https://x.com/addyosmani/status/2137782466043654191 · https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (403)
