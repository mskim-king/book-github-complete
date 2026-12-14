<!--
**상태**: 🔵 검토 중
**분류**: 02. 기본 작업 흐름
**태그**: #기본기 #브랜치
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

본줄기(main)를 건드리지 않고 따로 작업하는 방법이 **브랜치**입니다. 팀 작업이 아니어도 실수를 줄여 주므로 처음부터 익혀 두면 좋습니다.

![본줄기는 그대로, 따로 작업하기 — 만화](../assets/p02-1-comic-branch.png)

## 요약

- 공식 문서에 따르면 브랜치는 저장소 안의 **격리된 작업 공간**에서 기능 개발·버그 수정·실험을 하게 해 줍니다.
- 브랜치는 항상 **기존 브랜치에서 만들고**, 보통 기본 브랜치(대개 `main`)에서 갈라집니다.
- 이름은 `feature/…`처럼 용도를 알 수 있게 짓는 것을 권합니다. (이 책의 권장이며 공식 규칙은 아닙니다.)

[TOC]

## 브랜치란

| 낱말 | 뜻 (공식 문서 기준) |
|---|---|
| 기본 브랜치 | 저장소를 열면 GitHub가 보여 주는 브랜치. 새 저장소에서는 기본적으로 `main` |
| 기능(토픽) 브랜치 | 기능 하나를 만들려고 따로 만든 브랜치 |
| 쓰기 권한 | 브랜치 생성·PR 열기에는 저장소에 대한 **쓰기(write) 권한**이 필요 |

![브랜치를 따는 모습 — 흐름](../assets/p02-1-flow-branch.png)

## 👣 따라 하기

아래는 연습용 폴더에서 실제로 실행한 결과입니다. 처음에 `main`에 `notes.txt` 커밋이 하나 있는 상태에서 시작했습니다.

1. 새 브랜치를 만들며 이동합니다.

```bash
git switch -c feature/intro
git branch
```

```text
Switched to a new branch 'feature/intro'
* feature/intro
  main
```

`*` 표시가 지금 있는 브랜치입니다.

2. 파일을 고치고 커밋한 뒤, `main`으로 돌아옵니다.

```bash
git commit -am "Edit line2 on feature"
git switch main
```

```text
Switched to branch 'main'
```

`main`으로 돌아오면 방금 고친 내용은 보이지 않습니다. 그 내용은 `feature/intro` 안에 안전하게 있습니다.

3. 원격에 올릴 때는 `git push -u origin feature/intro`를 씁니다. 이 책의 작성 환경에서는 실제 GitHub에 올리지 않았습니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 브랜치를 옮기려는데 오류가 난다 | 아직 커밋하지 않은 변경이 충돌할 수 있습니다. 먼저 커밋하거나 되돌린 뒤 옮깁니다. |
| 내가 어느 브랜치인지 모르겠다 | `git branch --show-current` 또는 `git status`로 확인합니다. |
| 브랜치 만들기가 막힌다 | 저장소 쓰기 권한이 있는지, 보호 규칙이 있는지 확인합니다. (3부) |

## ➡️ 다음 단계로

- 만든 브랜치를 합쳐 달라고 요청합니다: [02-2. Pull Request](02-2-pr.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | About branches | https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches | 확인일 2026-12-14 |
| 직접 실행 | 연습용 폴더에서 `git switch -c`·`git branch` | 이 책의 작성 환경 | git 2.43.0 |
