<!--
**상태**: 🔵 검토 중
**분류**: 04. 자동화: Actions
**태그**: #Actions #레시피
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

자주 쓰는 자동화 세 가지를 소개합니다. 실제로 돌려 본 것과 아닌 것을 구분해 적었습니다.

![자주 쓰는 자동화 — 만화](../assets/p04-3-comic-recipes.png)

## 요약

- 가장 흔한 자동화는 **테스트 실행**, **문서·구조 검사**, **정해진 날짜의 점검**입니다.
- 이 책 저장소의 워크플로 세 개를 근거로 설명합니다. 이 중 `구조 자동 생성`과 `코드 검사`는 실제로 성공한 기록이 있습니다.
- 서드파티 액션을 쓸 때는 **내용을 읽어 보고, 가능하면 커밋 SHA로 고정**하라고 공식 문서가 안내합니다.

[TOC]

## 레시피 세 가지

![자동화 세 가지 — 카드](../assets/p04-3-cards-recipes.png)

### ① 파이썬 예제를 푸시할 때마다 실행하기 (코드 검사)

이 책 저장소의 `코드 검사` 워크플로 일부입니다. `code/` 폴더가 바뀌어 푸시되면 파이썬을 설치하고 예제를 실행합니다. 실제로 `success` 기록이 있습니다.

```yaml
on:
  push:
    paths: ["code/**"]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r code/requirements.txt
```

`paths` 덕분에 **원하는 폴더가 바뀔 때만** 돕니다.

### ② 원고 구조를 자동으로 만들기 (구조 자동 생성)

`main`에 푸시되면 목차·README를 만들어 다시 커밋합니다. 이를 위해 `permissions: contents: write`로 **쓰기 권한이 필요한 이유를 밝혀 둡니다.** 실제로 `success` 기록이 있습니다.

### ③ 정해진 날 점검하고 이슈로 알리기 (갱신 점검)

```yaml
on:
  schedule: [{ cron: "17 0 1 * *" }]
  workflow_dispatch:
permissions:
  contents: read
  issues: write
```

매월 1일 실행하고, 문제가 있으면 이슈를 만듭니다. 수동 실행(`workflow_dispatch`)도 켜 두었습니다. 이 워크플로의 실행 결과는 이 페이지에서 확인하지 않았습니다.

## 안전하게 쓰는 세 가지 원칙

| 원칙 | 이유 (공식 문서) |
|---|---|
| 권한은 필요한 만큼만 (`permissions`) | 기본 권한을 읽기로 두고 잡마다 늘리라고 권장 |
| 서드파티 액션은 내용을 읽고 쓰기 | 작성자를 믿더라도 소스를 점검하라고 안내 |
| 커밋 SHA로 고정이 가장 안전 | 태그는 옮겨지거나 지워질 수 있음 |

[[TIP("이 책 저장소의 솔직한 한계")]]

이 책 저장소의 워크플로는 `actions/checkout@v4`처럼 **태그로** 액션을 지정합니다. 공식 문서는 SHA 고정이 더 안전하다고 안내하므로, 중요한 저장소라면 SHA로 바꾸는 것을 권합니다. 이 책의 저장소에서는 아직 바꾸지 않았습니다.

[[/TIP]]

## 👣 따라 하기

1. 연습용 저장소에 `code/` 폴더와 간단한 파이썬 파일을 만듭니다.
2. ①의 워크플로 내용으로 `.github/workflows/test.yml`을 만들되, 마지막에 `- run: python code/hello.py` 같은 한 줄을 더합니다.
3. 푸시한 뒤 Actions 탭에서 성공(초록 체크)을 확인합니다.
4. `code/` 밖의 파일만 바꿔 푸시했을 때는 실행되지 않는지도 확인해 보세요.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 워크플로가 안 돈다 | `paths`·`branches` 조건에 내 푸시가 해당하는지 확인합니다. |
| `Permission denied`·쓰기 실패 | `permissions`에 필요한 권한(예: `contents: write`)이 있는지 확인합니다. |
| 예약 실행이 안 보인다 | 예약(`schedule`) 실행 조건은 공식 문서의 "Events that trigger workflows"에서 확인하세요. 이 책에서는 확인하지 못했습니다. (이 책 저장소의 cron 주석은 UTC 기준으로 적었습니다.) |

## ➡️ 다음 단계로

- 비밀 정보를 안전하게 쓰는 법: [04-4. 비밀 정보 다루기](04-4-secrets.md)

<!-- crosslinks:start -->
[[TIP("📚 시리즈 함께 보기")]]

- 『AI 300% 활용법』 [07-3. 반복 업무 자동화 설계](https://wikidocs.net/496536) — 반복 업무를 자동화하기 전에 무엇을 정해 둘지

[[/TIP]]
<!-- crosslinks:end -->

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | Secure use reference | https://docs.github.com/en/actions/reference/security/secure-use | 서드파티·SHA 고정·최소 권한, 확인일 2026-12-14 |
| 직접 확인 | 이 책 저장소 `.github/workflows/*.yml`와 `gh run list` | 이 책 저장소 | 구조 자동 생성·코드 검사 success 확인 |
