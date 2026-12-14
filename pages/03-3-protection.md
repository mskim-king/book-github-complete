<!--
**상태**: 🔵 검토 중
**분류**: 03. 협업과 프로젝트 관리
**태그**: #협업 #보호
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

`main`에 아무나 바로 올리거나 실수로 지우지 못하게 **규칙**을 걸 수 있습니다. 이것이 브랜치 보호입니다.

![main을 지키는 울타리 — 만화](../assets/p03-3-comic-protection.png)

## 요약

- 브랜치 보호 규칙은 병합 전에 **리뷰·상태 확인** 같은 조건을 요구해, 중요한 브랜치를 지킵니다.
- 공식 문서에 따르면 규칙을 만들면 기본적으로 **강제 푸시와 브랜치 삭제가 막힙니다.**
- 기능은 **플랜과 저장소 공개 범위**에 따라 쓸 수 있는지가 다릅니다. 내 계정에서 되는지는 공식 안내로 확인하세요.

[TOC]

## 고를 수 있는 설정

공식 문서가 나열한 설정 중 입문자가 먼저 볼 것입니다.

![브랜치 보호 설정 — 카드](../assets/p03-3-cards-rules.png)

| 설정 | 뜻 |
|---|---|
| Require pull request reviews before merging | 승인받은 PR로만 보호된 브랜치에 합칠 수 있음 |
| Require status checks before merging | 자동 검사(4부 Actions)를 통과해야 병합 가능 |
| Require conversation resolution before merging | 리뷰 대화를 모두 해결해야 병합 가능 |
| Allow force pushes / Allow deletions | 기본은 막힘. 켜면 허용 |
| Do not allow bypassing the above settings | 관리자에게도 규칙을 적용 |

공식 문서에 따르면 규칙은 기본적으로 **관리자 권한이 있는 사람에게는 적용되지 않으며**, 선택해서 관리자에게도 적용할 수 있습니다. 또 하나의 브랜치에는 **보호 규칙이 하나만** 적용됩니다. 공식 문서는 대안으로 **규칙 모음(rulesets)** 도 소개합니다.

## 막혔을 때의 모습

리뷰 변경 요청이 남은 PR을 보호된 브랜치에 푸시하려 하면, 공식 문서에 실린 것과 같은 오류가 나옵니다.

```text
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote: error: Changes have been requested.
```

이 책의 작성 환경에서는 보호 규칙을 켠 저장소를 만들지 않아 위 문구는 **공식 문서에서 옮긴 것**입니다.

## 👣 따라 하기

1. 저장소 **Settings**에서 브랜치 규칙(Branches 또는 Rules) 메뉴로 갑니다. 메뉴 이름은 화면 개편으로 바뀔 수 있습니다.
2. `main`을 대상으로 규칙을 만들고 **PR 리뷰 필수**를 켭니다.
3. 상태 확인 필수는 4부에서 Actions를 만든 뒤 켜는 것을 권합니다. 이름이 겹치는 작업(job)이 있으면 확인 결과가 모호해질 수 있다고 공식 문서가 경고합니다.
4. 저장한 뒤, `main`에 직접 푸시해 보고 막히는지 확인합니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 규칙 메뉴가 안 보인다 | 저장소 관리자 권한이 필요합니다. |
| 내 플랜에서 안 된다 | 공개 저장소·비공개 저장소·플랜별 제공 범위가 다릅니다. 공식 안내를 확인하세요. |
| 내가 막혀서 급한 수정을 못 한다 | 규칙을 끄기 전에 PR로 처리할 수 있는지 먼저 생각합니다. |

## ➡️ 다음 단계로

- 저장소의 얼굴을 꾸밉니다: [03-4. README·라이선스·기여 안내](03-4-readme.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | About protected branches | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches | 확인일 2026-12-14. 오류 문구 포함 |
