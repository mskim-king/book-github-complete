<!--
**상태**: 🔵 검토 중
**분류**: 02. 기본 작업 흐름
**태그**: #기본기 #충돌
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

같은 줄을 두 사람(또는 두 브랜치)이 다르게 고치면 Git이 어느 쪽을 쓸지 정하지 못합니다. 이것이 **충돌**이며, 고장이 아니라 사람에게 묻는 신호입니다.

![같은 줄을 두 곳에서 고치면 — 만화](../assets/p02-3-comic-conflict.png)

## 요약

- 공식 문서에 따르면 충돌은 **같은 파일의 같은 줄을 다르게 고쳤을 때**, 또는 한쪽은 파일을 고치고 다른 쪽은 지웠을 때 자주 생깁니다.
- 충돌이 있으면 PR의 **병합 버튼이 비활성화**되고, 해결해야 병합할 수 있습니다.
- 해결이란 **최종적으로 남길 내용을 직접 고르는 것**입니다.

[TOC]

## 충돌이 나는 모습

연습용 폴더에서 실제로 만든 충돌입니다. `main`과 `feature/intro`가 `notes.txt`의 같은 줄을 서로 다르게 고쳤고, 합쳐 보았습니다.

```bash
git merge feature/intro
```

```text
Auto-merging notes.txt
CONFLICT (content): Merge conflict in notes.txt
Automatic merge failed; fix conflicts and then commit the result.
```

상태를 보면 충돌한 파일이 `UU`로 표시됩니다.

```bash
git status -sb
```

```text
## main
UU notes.txt
```

파일을 열면 Git이 **표시(마커)** 를 넣어 두었습니다.

```text
line1
<<<<<<< HEAD
line2 from main
=======
line2 from feature
>>>>>>> feature/intro
```

![충돌 표시 읽는 법 — 카드](../assets/p02-3-cards-markers.png)

## 해결하는 순서

![충돌 해결 흐름](../assets/p02-3-flow-resolve.png)

1. 충돌 표시(`<<<<<<<`, `=======`, `>>>>>>>`)가 있는 곳을 찾습니다.
2. 남길 내용을 정해 **표시 줄을 모두 지우고** 파일을 저장합니다.
3. 담고(`git add`) 커밋합니다.

공식 문서는 간단한 줄 충돌은 GitHub 화면에서, 복잡한 충돌은 내 컴퓨터에서 해결해 푸시하라고 안내합니다.

## 👣 따라 하기

위의 충돌을 해결한 실제 순서입니다. 두 내용을 합친 `line2 merged`로 정했습니다.

```bash
git add notes.txt
git commit -m "Resolve conflict"
git log --oneline --graph
```

```text
*   ba5371f Resolve conflict
|\  
| * a1aed73 Edit line2 on feature
* | fb68c81 Edit line2 on main
|/  
* ba00208 Add notes
```

두 갈래가 하나로 합쳐진 것이 그래프에 보입니다. 커밋 번호는 본인 화면에서 다르게 나옵니다.

[[TIP("자동 도구에 맡겨도 확인은 내 몫")]]

공식 문서는 Copilot이 병합 상자에서 충돌 해결을 도울 수 있다고 안내합니다(사용 가능하고 켜져 있을 때). AI가 고른 결과도 **어느 쪽 내용이 남았는지 직접 읽어 확인**하세요. 6부에서 자세히 다룹니다.

[[/TIP]]

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 합치다가 겁이 난다 | `git merge --abort`로 합치기 전 상태로 돌아갈 수 있습니다. |
| 표시 줄을 지우지 않고 커밋했다 | 파일에 `<<<<<<<`가 남아 있는지 `git grep`으로 찾아 고치고 다시 커밋합니다. |
| 어느 쪽이 맞는지 모르겠다 | 고친 사람에게 물어봅니다. 혼자 고르지 않습니다. |

## ➡️ 다음 단계로

- 실수를 되돌립니다: [02-4. 실수 되돌리기](02-4-undo.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | About merge conflicts | https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts | 확인일 2026-12-14 |
| 직접 실행 | 연습용 폴더에서 충돌 만들기·해결 | 이 책의 작성 환경 | git 2.43.0 |
