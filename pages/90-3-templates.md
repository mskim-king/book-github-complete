<!--
**상태**: 🔵 검토 중
**분류**: 90. 부록
**태그**: #부록 #설정
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

새 저장소를 시작할 때 복사해 쓰는 틀입니다. **그대로 쓰지 말고 내용을 내 프로젝트에 맞게 고치세요.**

![틀을 복사해 시작 — 만화](../assets/p90-3-comic-templates.png)

## 요약

- `.gitignore`, `README.md`, 첫 워크플로, `dependabot.yml`, `CONTRIBUTING.md` 틀을 모았습니다.
- 워크플로와 `dependabot.yml`은 **YAML 구문만 확인**했고 실제 GitHub에서 켜 보지는 않았습니다.
- 비밀은 한 줄도 넣지 않습니다. 모든 값은 가짜입니다.

[TOC]

![틀 다섯 가지 — 카드](../assets/p90-3-cards-templates.png)

## 1. .gitignore

비밀과 개인 설정이 올라가지 않게 합니다. 이 책 저장소의 `.gitignore` 앞부분을 줄인 것입니다.

```text
# 비밀 정보·개인 설정(공유하지 않음)
.env
.env.*
!.env.example
```

## 2. README.md

03-4에서 공식 문서의 항목을 바탕으로 만든 뼈대입니다.

```markdown
# 프로젝트 이름

## 무엇을 하나요
한두 문장으로 설명합니다.

## 시작하기
설치와 실행 방법을 순서대로 적습니다.

## 도움받기
질문은 이슈에 남겨 주세요.

## 만든 사람
이름 또는 팀
```

## 3. 첫 워크플로 (.github/workflows/hello.yml)

```yaml
name: hello-actions
on: [push]
jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello, Actions!"
```

## 4. dependabot.yml (.github/dependabot.yml)

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

## 5. CONTRIBUTING.md

```markdown
# 기여 안내

- 변경은 브랜치에서 하고 Pull Request로 보내 주세요.
- 큰 변경은 먼저 이슈로 제안해 주세요.
- 비밀번호·토큰은 어떤 파일에도 넣지 마세요.
```

## 👣 따라 하기

1. 필요한 틀을 복사해 연습용 저장소에 만듭니다.
2. 내용을 내 프로젝트에 맞게 고칩니다.
3. 워크플로·`dependabot.yml`은 푸시한 뒤 Actions·Insights 화면에서 동작을 확인합니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| YAML 오류 | 들여쓰기를 공백으로 맞춥니다(04-2). |
| 워크플로가 안 돈다 | 폴더 위치와 `on` 조건을 확인합니다. |
| 파일 위치가 헷갈린다 | README는 루트·`.github`·`docs`, CONTRIBUTING도 같은 위치에서 인식됩니다(03-4). |

## ➡️ 다음 단계로

- 용어 찾기: [D. 용어집](90-4-glossary.md)

## 근거·출처

| 구분 | 출처 | 위치 | 비고 |
|---|---|---|---|
| 이 책 | 01~07부의 예제 | 각 페이지 | `.gitignore`는 이 책 저장소 것을 줄임 |
| 공식 문서 | About READMEs, Setting guidelines for repository contributors | docs.github.com | 확인일 2026-12-14 |
| 직접 확인 | 워크플로·`dependabot.yml`을 파이썬 YAML 파서로 읽음 | 이 책의 작성 환경 | 실제 GitHub 실행은 아님 |
