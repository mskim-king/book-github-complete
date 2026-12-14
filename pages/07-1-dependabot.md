<!--
**상태**: 🔵 검토 중
**분류**: 07. 보안과 운영
**태그**: #보안 #Dependabot
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

내가 쓰는 패키지(라이브러리)에 보안 구멍이 알려지면 깃허브가 알려 주고, 고친 버전으로 올리는 PR까지 만들어 주는 기능이 Dependabot입니다.

![알림이 오면 읽고 고치기 — 만화](../assets/p07-1-comic-dependabot.png)

## 요약

- 공식 문서에 따르면 **Dependabot 알림**은 취약점이 알려진 패키지에 의존할 때 알려 주며, 기본 브랜치를 검사해 **새 취약점이 등록되거나 의존성이 바뀔 때** 알림을 보냅니다.
- 알림에는 영향받는 파일, 취약점 **심각도**, 고쳐진 버전(있으면)이 들어 있습니다.
- Dependabot은 **보안 업데이트**(취약점 해결 PR)와 **버전 업데이트**(최신 유지 PR) 두 종류의 자동 PR을 만들 수 있고, 버전 업데이트는 `dependabot.yml`을 저장소에 넣어 켭니다.

[TOC]

## 알림 읽는 법

알림은 저장소의 **Security and quality** 탭(화면 이름은 바뀔 수 있음)과 의존성 그래프에 나타납니다.

![알림에 들어 있는 것 — 카드](../assets/p07-1-cards-alert.png)

| 항목 | 뜻 |
|---|---|
| 영향받는 파일 | 어느 파일의 어떤 패키지인가 |
| 심각도 | 취약점이 얼마나 위험한가 |
| 고쳐진 버전 | 올리면 해결되는 버전(없을 수도 있음) |

공식 문서는 우선순위를 정할 때 **심각도, EPSS 점수, 의존성 범위, 의존 관계**를 함께 보고, 선택 기능인 **도달 가능성 분석**(공개 미리보기 단계)을 쓰라고 안내합니다. 이 기능이 지원하는 언어는 바뀔 수 있어 공식 문서에서 확인하세요.

## 처리 순서

![알림 처리 흐름](../assets/p07-1-flow-handle.png)

## 버전 업데이트 설정 예

`dependabot.yml` 파일을 저장소에 넣으면 버전 업데이트가 켜진다고 공식 문서가 안내합니다. 아래는 GitHub Actions의 액션 버전을 매주 점검하게 하는 최소 예입니다. 파이썬으로 구문만 읽어 구조를 확인했을 때 아래처럼 해석되었습니다. 실제 GitHub에서 켜 본 것은 아닙니다.

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

```text
{'version': 2, 'updates': [{'package-ecosystem': 'github-actions', 'directory': '/', 'schedule': {'interval': 'weekly'}}]}
```

각 옵션(`package-ecosystem`, `directory`, `schedule` 등)의 정확한 뜻과 지원 목록은 공식 옵션 문서에서 확인하세요. 이 예는 04-3에서 말한 "태그로 지정한 액션 버전 관리"를 돕는 용도로도 쓸 수 있습니다.

## 👣 따라 하기

1. 연습용 저장소의 **Security** 관련 탭에서 Dependabot 설정이 켜져 있는지 확인합니다.
2. `.github/dependabot.yml`을 만들고 위 예를 넣어 푸시합니다.
3. 저장소의 **Insights → Dependency graph → Dependabot**에서 상태를 확인합니다. 공식 문서가 안내한 위치이며 화면 이름은 바뀔 수 있습니다.
4. Dependabot이 PR을 열면 02-2·06-3처럼 **diff와 테스트를 확인하고** 병합합니다.

이 책의 작성 환경에서는 실제로 Dependabot을 켜지 않았으므로 알림·PR 화면은 싣지 않았습니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 알림이 안 온다 | 의존성 그래프와 알림 설정이 켜져 있는지, 지원하는 패키지 관리자인지 확인합니다. |
| PR이 너무 많이 열린다 | `dependabot.yml`의 열린 PR 개수·일정 옵션을 조정합니다(옵션 이름은 공식 문서 확인). |
| 고쳐진 버전이 없다 | 대체 패키지를 찾거나, 영향 범위를 평가하고 위험을 감수할지 사람이 판단합니다. |

## ➡️ 다음 단계로

- 비밀 정보를 점검합니다: [07-2. 비밀 정보 점검 체크리스트](07-2-secrets-check.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | About Dependabot alerts | https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts | 확인일 2026-12-14 |
| 공식 문서 | About Dependabot version updates | https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/about-dependabot-version-updates | 확인일 2026-12-14 |
| 공식 문서 | Dependabot options reference | https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference | 확인일 2026-12-14 |
| 직접 확인 | 파이썬 YAML 파서로 구문 확인 | 이 책의 작성 환경 | 실제 GitHub 실행은 아님 |
