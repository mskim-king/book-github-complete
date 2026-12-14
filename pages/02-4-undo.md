<!--
**상태**: 🔵 검토 중
**분류**: 02. 기본 작업 흐름
**태그**: #기본기 #복구
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

실수는 누구나 합니다. 상황별로 **가장 안전한 되돌리기**를 정리합니다.

![실수는 누구나, 되돌릴 길이 있습니다 — 만화](../assets/p02-4-comic-undo.png)

## 요약

- 아직 커밋하지 않은 파일 변경은 `git restore 파일`로 되돌립니다. **되돌린 변경은 복구하기 어렵습니다.**
- 이미 올린 커밋은 역사를 지우지 말고 `git revert`로 **취소하는 새 커밋**을 만드는 것이 안전합니다.
- 비밀번호·토큰을 올렸다면 **먼저 그 비밀을 폐기(교체)** 합니다. 공식 문서도 이것을 첫 단계로 안내합니다.

[TOC]

## 상황별 되돌리기

![상황별 선택 — 카드](../assets/p02-4-cards-undo.png)

| 상황 | 방법 | 위험 |
|---|---|---|
| 저장만 하고 커밋 전 | `git restore 파일` | 되돌린 내용은 복구 어려움 |
| 이미 커밋·푸시함 | `git revert 커밋` | 낮음(새 커밋이 생김) |
| 병합 도중 겁남 | `git merge --abort` | 낮음 |
| 커밋 메시지·묶음 수정 | `git rebase -i` | **이미 푸시했다면 비권장** |

공식 문서는 `git rebase`로 커밋을 고치거나 합칠 수 있다고 하면서, **이미 푸시한 뒤에 역사를 바꾸는 것은 나쁜 습관**이라고 경고합니다.

## 👣 따라 하기

연습용 폴더에서 실제로 실행한 결과입니다.

1. 파일을 잘못 고쳤을 때(커밋 전)

```bash
echo "oops" >> notes.txt
git status -s
git restore notes.txt
git status -s
```

```text
 M notes.txt
```

첫 `git status -s`에서만 ` M notes.txt`(수정됨)가 나오고, `restore` 후에는 아무것도 나오지 않아 깨끗해졌습니다.

2. 올린 커밋을 취소할 때: 파일을 추가한 커밋을 `revert`했습니다.

```bash
git revert --no-edit HEAD
```

```text
[main 84f3aa2] Revert "Add extra file"
 1 file changed, 1 deletion(-)
 delete mode 100644 extra.txt
```

기록은 지워지지 않고, "취소한다"는 새 커밋이 맨 위에 쌓입니다.

[[TIP("병합 커밋은 그냥 revert되지 않습니다")]]

연습 중 병합 커밋(충돌 해결 커밋)에 `git revert`를 했더니 `is a merge but no -m option was given`라는 오류가 났습니다. 병합 커밋은 어느 쪽을 기준으로 되돌릴지 `-m` 옵션이 필요합니다. 처음에는 직접 하지 말고 도움을 구하세요.

[[/TIP]]

## 비밀 키를 올렸을 때

가짜 예시입니다: `ghp_가짜토큰_예시`. **실제 토큰은 어디에도 적지 마세요.**

1. **먼저 그 토큰·비밀번호를 폐기하거나 교체합니다.** 공식 문서는 비밀이 폐기·교체되어 더는 쓸 수 없다면 보통 역사를 다시 쓸 필요가 없다고 설명합니다.
2. 역사 다시 쓰기(`git-filter-repo` 등)는 부작용이 큽니다. 커밋 번호가 바뀌고, 협업자의 클론에서 비밀이 다시 올라올 수 있고, 닫힌 PR의 diff가 깨질 수 있습니다. 꼭 필요할 때만, 공식 문서의 절차를 따르세요.
3. 앞으로는 비밀을 코드에 넣지 않고 환경 변수·비밀 저장소(4·7부)를 씁니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| `restore` 했는데 내용이 사라졌다 | 커밋 전 변경은 복구하기 어렵습니다. 에디터의 이전 기록이 있는지 확인하세요. |
| 푸시한 커밋을 지우고 싶다 | 지우기보다 `git revert`로 취소 커밋을 만듭니다. |
| 비밀을 올렸다 | 위 순서대로 **폐기 → 확인 → 필요시 역사 정리**입니다. |

## ➡️ 다음 단계로

- 3부에서 이슈·리뷰·브랜치 보호로 협업 규칙을 세웁니다. (작성 중이라 목차에 아직 안 보일 수 있습니다.)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | About Git rebase | https://docs.github.com/en/get-started/using-git/about-git-rebase | 푸시 후 rebase 경고, 확인일 2026-12-14 |
| 공식 문서 | Removing sensitive data from a repository | https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository | 폐기 우선·부작용, 확인일 2026-12-14 |
| 직접 실행 | 연습용 폴더에서 restore·revert | 이 책의 작성 환경 | git 2.43.0 |
