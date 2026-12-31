---
title: "기기 지문 (Device Fingerprinting) — 계정이 아니라 컴퓨터를 알아본다"
type: concept
category: technique
tags: [privacy, fraud-prevention, security, telemetry, hashing, account-abuse, transparency]
aliases: [device fingerprinting, device fingerprint, 기기 지문, 디바이스 핑거프린팅, Umber Finch]
related: [hidden-harness-calls, ai-data-exposure, privacy-auto-mode]
first-seen: tech-bridge-anthropic-claude-desktop-device-check-apology
sources: [tech-bridge-anthropic-claude-desktop-device-check-apology]
created: 2026-12-31
updated: 2026-12-31
---

# 기기 지문 (Device Fingerprinting)

**기기 번호, 부품, 설정을 모아 같은 컴퓨터인지 알아보는 방법.** 이메일만 바꿔 만든 여러 계정을 한 기기로 묶는 데 쓴다. 위키에는 [[anthropic|Anthropic]]이 클로드 데스크톱에서 돌린 부정 이용 방지 검사([[tech-bridge-anthropic-claude-desktop-device-check-apology]])로 들어왔다. *"손가락 지문을 읽는다는 뜻은 아닙니다."*(01:39~01:40)

> ⚠️ 이 페이지의 사례는 하나이고, 수집 범위는 그 회사의 도움말에서 왔다.

## 무엇으로 구별하나

| 신호 | 구별하는 힘 |
|---|---|
| 기기 ID, 부품 일련번호, 보안 칩의 공개 키 | 강하다. 같은 날 산 같은 노트북도 갈린다 |
| 프로세서, 메모리, 그래픽카드, 디스크 모델 | 약하다. 같은 제품이면 같다 |
| 시간대, 언어, 국가 | 약하다. 어디서 쓰는지에 가깝다 |
| VPN, 원격 접속, 위장 도구 | 기기를 구별하기보다 숨기려는지를 본다 |

힘의 구분은 해설의 *같은 노트북 두 대* 예를 위키가 넓힌 것이다.

## 해시는 이름을 가리지만 연결은 남긴다

- 번호를 보내기 전에 해시하면 원래 값은 넘어가지 않는다. 그래도 같은 입력은 같은 값이 되므로 *"처음 번호를 직접 주고받지 않고도 결과를 비교할 수 있습니다."*(04:54~04:58)
- 그래서 해시는 **익명화가 아니다.** 같은 기기라는 연결이 이 검사의 목적이고, 해시는 그 목적을 그대로 살린다(위키의 읽기).

## 세 가지를 구별해서 읽기

앱을 뜯어 본 분석과 회사의 설명이 어긋나 보일 때 나눠 볼 것들이다.

1. **읽을 수 있다**: 코드에 칸이 있다. 보도의 136개가 이것이다.
2. **읽었다**: 검사가 실제로 돌았다. 대상 계정의 10% 미만이라고 한다.
3. **보냈다**: 서버가 값을 받았다. 도움말의 목록이 이것이다.

기기에 남은 파일은 어느 것도 증명하지 않는다. Umber Finch 파일은 검사 허가를 서버에 물을 때 생겼다. 회사는 첫째가 셋째보다 넓었다고 인정했다: *"this code was broader than the test required"*(도움말)

## 쓰는 쪽의 숙제

- 같은 기기라는 사실은 정황일 뿐이다. 가족이 컴퓨터를 같이 쓸 수 있다.
- 부정 이용을 막는 검사는 미리 자세히 알리면 피하기 쉬워진다. 알리지 않으면 이번처럼 사용자가 먼저 찾아낸다. 회사는 앞으로 더 투명하게 할 방법을 찾겠다고만 적었다(도움말).

## References

- [[tech-bridge-anthropic-claude-desktop-device-check-apology]] · [[anthropic]]
- https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
