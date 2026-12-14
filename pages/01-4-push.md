<!--
**상태**: 🔵 검토 중
**분류**: 01. 깃허브 시작하기
**태그**: #기초 #실습
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

이제 파일을 만들고, 기록(커밋)하고, GitHub에 올리는(푸시) 한 바퀴를 돌아 봅니다.

![저장하고 올리고 확인하기 — 만화](../assets/p01-4-comic-push.png)

## 요약

- 한 바퀴는 **add(담기) → commit(기록) → push(올리기)** 세 동작입니다.
- 올리기 전에 `git status`로 지금 상태를 확인하는 습관을 들입니다.
- 푸시가 끝나면 github.com 저장소 화면에서 새 커밋이 보이는지 확인합니다.

[TOC]

## 세 동작

![커밋과 푸시의 흐름](../assets/p01-4-flow-push.png)

| 동작 | 명령 | 뜻 |
|---|---|---|
| 상태 보기 | `git status` | 바뀐 파일을 확인 |
| 담기 | `git add 파일` | 다음 기록에 넣을 파일을 고름 |
| 기록 | `git commit -m "메시지"` | 변경 내용을 한 번 기록 |
| 올리기 | `git push` | 내 기록을 원격 저장소로 보냄 |

공식 문서의 빠른 시작은 `git add README.md && git commit -m "Add README"`로 기록한 뒤 `git push --set-upstream origin HEAD`로 올리는 순서를 보여 줍니다.

## 👣 따라 하기

아래는 이 책의 작성 환경에서 **연습용 폴더와 연습용 원격**으로 실제 실행한 결과입니다. 본인은 01-2에서 만든 `my-first-repo`를 `git clone`으로 내려받아 같은 순서를 따라 하면 됩니다.

1. 새 파일을 만듭니다. 작성 환경에서는 README.md 하나를 만들었습니다.
2. 상태를 봅니다.

```bash
git status -s
```

```text
?? README.md
```

`??`는 아직 Git이 추적하지 않는 새 파일이라는 뜻입니다.

3. 담고 기록합니다.

```bash
git add README.md
git commit -m "Add README"
git log --oneline
```

```text
18f79c1 Add README
```

앞의 숫자·글자(18f79c1)는 커밋마다 다른 고유 번호의 앞부분이라, 본인 화면에서는 다른 값이 나옵니다.

4. 올립니다. 처음 올릴 때는 어느 원격 브랜치와 짝지을지 알려 줍니다.

```bash
git push -u origin main
git status -sb
```

작성 환경의 결과 중 상태 줄은 아래와 같았습니다. `main...origin/main`은 내 main과 원격 main이 같은 상태라는 뜻입니다.

```text
## main...origin/main
```

5. github.com의 저장소 화면을 새로 고침해 방금 커밋(Add README)이 보이는지 확인합니다. 실제 GitHub 화면은 이 책의 작성 환경에서 직접 올리지 않았으므로 캡처를 싣지 않았습니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| `nothing to commit` | 담은(add) 변경이 없습니다. `git status`로 확인합니다. |
| `rejected … fetch first` | 원격에 내가 모르는 변경이 있습니다. 먼저 `git pull`로 받아 온 뒤 다시 푸시합니다. (자세히는 2부) |
| 푸시 시 인증 실패 | 01-3의 인증 방법을 다시 확인합니다. |
| 브랜치 이름이 main이 아니다 | `git branch --show-current`로 이름을 확인해 그 이름으로 푸시합니다. |

## ➡️ 다음 단계로

- 2부(기본 작업 흐름)에서 브랜치로 안전하게 작업하는 법을 다룹니다. 작성 중이라 아직 목차에 보이지 않습니다.

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | Quickstart for repositories | https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories | 명령 순서, 확인일 2026-12-14 |
| 직접 실행 | 연습용 폴더·원격에서 실행 | 이 책의 작성 환경 | git 2.43.0 |
