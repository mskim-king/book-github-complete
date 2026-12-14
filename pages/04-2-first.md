<!--
**상태**: 🔵 검토 중
**분류**: 04. 자동화: Actions
**태그**: #Actions #실습
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

YAML 파일 하나를 `.github/workflows/` 폴더에 넣고 푸시하면 첫 자동화가 돌아갑니다.

![파일 하나로 시작 — 만화](../assets/p04-2-comic-first.png)

## 요약

- 워크플로 파일은 **`.github/workflows/`** 폴더에 `.yml` 파일로 둡니다.
- 핵심 줄은 `on`(언제), `jobs`(무엇을), `runs-on`(어디서), `steps`(어떤 순서로) 네 가지입니다.
- 만든 뒤에는 **Actions 탭**에서 실행 기록과 로그를 확인합니다.

[TOC]

## 가장 작은 워크플로

공식 문서의 예제를 이 책이 쓰기 쉽게 줄인 것입니다. 푸시할 때마다 러너에서 문장 하나를 출력합니다.

```yaml
name: hello-actions
on: [push]
jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello, Actions!"
```

파이썬의 YAML 파서로 읽어 구조를 확인했을 때 아래처럼 해석되었습니다. (문법 확인이며, 실제 Actions 실행은 아닙니다.)

```text
['name', True, 'jobs']
```

위에서 `on` 키가 `True`로 보이는 것은 파이썬 YAML 파서의 특징일 뿐이고 깃허브에서는 `on`으로 정상 인식됩니다.

![줄마다 하는 일 — 흐름](../assets/p04-2-flow-file.png)

| 줄 | 뜻 |
|---|---|
| `name` | Actions 탭에 보일 이름(선택) |
| `on: [push]` | 푸시할 때 실행 |
| `jobs` → `say-hello` | 잡 이름 |
| `runs-on: ubuntu-latest` | 깃허브가 제공하는 Ubuntu 러너에서 실행 |
| `steps` → `run` | 셸 명령 실행 |

코드를 내려받아야 하는 작업은 보통 첫 스텝에서 `actions/checkout` 액션을 씁니다. 공식 예제는 `actions/checkout`과 `actions/setup-node`에 버전을 붙여 쓰는데, 버전 숫자는 계속 바뀌므로 복사 전에 공식 문서의 최신 예제로 확인하세요.

## 👣 따라 하기

1. 연습용 저장소에서 `.github/workflows/hello.yml` 파일을 만들고 위 내용을 붙여 넣습니다.
2. 커밋하고 푸시합니다.
3. 저장소의 **Actions** 탭을 엽니다. 방금 푸시한 커밋에 대한 실행이 보입니다.
4. 실행을 눌러 `say-hello` 잡의 로그에서 `Hello, Actions!`가 찍혔는지 확인합니다.

이 책의 작성 환경에서는 이 파일을 새로 푸시해 돌려 보지는 않았습니다. 대신 04-1의 저장소 실제 워크플로가 같은 방식으로 돌아 성공한 기록을 확인했습니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| Actions 탭에 아무것도 안 나온다 | 파일이 `.github/workflows/` 안에 있는지, 확장자가 `.yml`인지, 푸시한 브랜치인지 확인합니다. |
| 노란 줄/빨간 X가 뜬다 | 실행을 눌러 어느 스텝에서 실패했는지 로그의 빨간 줄을 읽습니다. |
| YAML 오류가 난다 | 들여쓰기는 **공백**으로, 같은 깊이를 맞춥니다. 탭은 쓰지 않습니다. |

## ➡️ 다음 단계로

- 실용적인 자동화 예: [04-3. 자주 쓰는 자동화](04-3-recipes.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | Creating an example workflow | https://docs.github.com/en/actions/tutorials/create-an-example-workflow | 폴더·YAML 구조, 확인일 2026-12-14 |
| 직접 확인 | 파이썬 YAML 파서로 구문 확인 | 이 책의 작성 환경 | 실제 Actions 실행은 아님 |
