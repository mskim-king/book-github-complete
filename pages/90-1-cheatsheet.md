<!--
**상태**: 🔵 검토 중
**분류**: 90. 부록
**태그**: #부록 #명령
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

자주 쓰는 명령을 한곳에 모았습니다. ✅는 이 책에서 연습용 폴더에서 실제로 실행한 것, 📖는 공식 문서에서 옮긴 것입니다.

![한 장으로 찾기 — 만화](../assets/p90-1-comic-cheat.png)

## 요약

- 하루의 흐름은 **상태 보기 → 담기 → 기록 → 올리기**, 협업의 흐름은 **브랜치 → PR → 병합**입니다.
- 되돌릴 때는 **커밋 전 `restore`, 올린 뒤 `revert`** 입니다.
- 명령 옆의 표시(✅·📖)로 이 책이 확인한 정도를 알 수 있습니다.

[TOC]

![명령 묶음 — 카드](../assets/p90-1-cards-groups.png)

## 시작·설정

| 목적 | 명령 | 표시 | 페이지 |
|---|---|---|---|
| Git 버전 | `git --version` | ✅ | 01-1 |
| 이름·이메일 설정 | `git config --global user.name "이름"` / `user.email "이메일"` | 📖 | 01-3 |
| GitHub 로그인 | `gh auth login`, 상태는 `gh auth status` | 📖 | 01-3 |
| 원격 연결 | `git remote add origin <URL>`, 확인은 `git remote -v` | ✅(`-v`) | 01-3, 08-3 |

## 기록하고 올리기

| 목적 | 명령 | 표시 | 페이지 |
|---|---|---|---|
| 상태 | `git status -s` / `git status -sb` | ✅ | 01-4 |
| 담기 | `git add 파일` | ✅ | 01-4 |
| 기록 | `git commit -m "메시지"` | ✅ | 01-4 |
| 이력 | `git log --oneline` / `--graph` | ✅ | 01-4, 02-3 |
| 올리기 | `git push -u origin main` | ✅ | 01-4 |

## 브랜치·충돌·되돌리기

| 목적 | 명령 | 표시 | 페이지 |
|---|---|---|---|
| 브랜치 만들며 이동 | `git switch -c 이름` | ✅ | 02-1 |
| 브랜치 목록 | `git branch` | ✅ | 02-1 |
| 이동 | `git switch main` | ✅ | 02-1 |
| 합치기 | `git merge 브랜치` | ✅ | 02-3 |
| 합치기 취소 | `git merge --abort` | 📖 | 02-3 |
| 커밋 전 되돌리기 | `git restore 파일` | ✅ | 02-4 |
| 올린 커밋 취소 | `git revert --no-edit HEAD` | ✅ | 02-4 |
| 원본 변경 가져오기 | `git fetch upstream`, `git merge --ff-only upstream/main` | ✅ | 08-3 |

## GitHub CLI

| 목적 | 명령 | 표시 |
|---|---|---|
| 저장소 만들기 | `gh repo create 이름 --private --clone` | 📖 |
| PR 만들기 | `gh pr create` | 📖 |
| 이슈 만들기 | `gh issue create` | 📖 |
| 실행 기록 보기 | `gh run list` | ✅ |
| 저장소 조회 | `gh api -X GET search/repositories -f q="repo:소유자/이름"` | ✅ |

## 👣 따라 하기

1. 오늘 하는 일에 맞는 표 하나만 고릅니다.
2. ✅ 표시 명령은 연습용 폴더에서 한 줄씩 실행해 봅니다.
3. 📖 표시 명령은 실행하기 전에 공식 문서에서 옵션을 확인합니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 명령이 안 먹힌다 | 오타와 현재 폴더(`pwd`)를 확인합니다. |
| 증상별로 찾고 싶다 | [B. 막힘 사전](90-2-stuck-dict.md)을 봅니다. |

## ➡️ 다음 단계로

- 증상에서 찾기: [B. 막힘 사전](90-2-stuck-dict.md)

## 근거·출처

| 구분 | 출처 | 위치 | 비고 |
|---|---|---|---|
| 이 책 | 01~08부의 실행 기록 | 각 페이지 | ✅ 표시는 연습용 폴더에서 실제 실행 |
| 공식 문서 | Set up Git, Quickstart for repositories 등 | docs.github.com | 📖 표시, 확인일 2026-12-14 |
