<!--
**상태**: 🔵 검토 중
**분류**: 01. 깃허브 시작하기
**태그**: #기초 #인증
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

내 컴퓨터의 Git이 GitHub에 글을 올리려면 "나 맞아요"를 증명해야 합니다. 이 페이지에서는 그 방법 두 가지를 정리합니다.

![내 컴퓨터를 GitHub에 연결하기 — 만화](../assets/p01-3-comic-connect.png)

## 요약

- 먼저 Git에 **사용자 이름과 커밋 이메일**을 설정합니다.
- 인증은 **HTTPS**(공식 문서 권장) 또는 **SSH** 중에서 고릅니다. HTTPS는 GitHub CLI나 Git Credential Manager로 로그인 정보를 기억시키는 방법이 쉽습니다.
- 계정 비밀번호로 Git을 인증하는 방식은 지원이 끝났습니다. 개인 액세스 토큰(PAT) 또는 자격 증명 도우미를 씁니다.

[TOC]

## 1. 내 이름 알려 주기

커밋에는 만든 사람의 이름과 이메일이 기록됩니다. 아래 명령은 이름과 이메일을 설정합니다. 값은 **연습용 가짜**이니 본인 정보로 바꾸세요.

```bash
git config --global user.name "Dummy User"
git config --global user.email "dummy@example.com"
```

[[TIP("이메일 공개가 걱정된다면")]]

커밋에 적힌 이메일은 공개 저장소에서 보일 수 있습니다. 공식 문서는 커밋에 쓸 이메일을 설정하는 방법을 안내합니다. 실제 개인 이메일을 쓸지는 계정의 이메일 설정을 확인하고 정하세요.

[[/TIP]]

## 2. 인증 방법 고르기

![인증 방법 선택 — 흐름](../assets/p01-3-flow-auth.png)

| 방법 | 설명 | 이 책의 권장 |
|---|---|---|
| HTTPS + GitHub CLI | `gh auth login`으로 브라우저 로그인, 자격 증명 저장 | 처음이라면 가장 쉬움 |
| HTTPS + Git Credential Manager | 로그인·2FA를 대신 관리해 주는 도구 | 설치가 쉬운 환경 |
| SSH | 키 쌍을 만들어 GitHub에 공개 키를 등록 | 익숙해진 뒤 |

공식 문서의 "Caching your GitHub credentials in Git"에 따르면, HTTPS로 클론한다면 GitHub CLI 또는 Git Credential Manager로 자격 증명을 기억시키는 것을 권장합니다. GitHub CLI는 `gh auth login`을 실행해 안내를 따르다가, 선호 프로토콜에서 **HTTPS**를 고르고 Git 인증 여부에 **Y**라고 답하면 자격 증명을 자동으로 저장합니다.

```bash
gh auth login
```

## 3. 원격 주소(remote)

원격 저장소는 URL로 가리킵니다. 공식 문서는 원격의 기본 이름이 `origin`이며 아래 명령으로 추가한다고 설명합니다.

```bash
git remote add origin <원격 URL>
git remote -v
```

주소는 저장소 화면의 **Code** 버튼에서 복사할 수 있습니다. 푸시는 HTTPS 또는 SSH 주소로만 가능합니다.

## 👣 따라 하기

1. `git config --global user.name`과 `user.email`을 설정합니다.
2. GitHub CLI를 설치한 뒤 `gh auth login`을 실행해 안내를 따릅니다. 이때 **토큰이나 비밀번호를 채팅·문서에 붙여 넣지 않습니다.**
3. 아래 명령으로 로그인 상태를 확인합니다.

```bash
gh auth status
```

4. 이 책의 작성 환경에서는 `gh auth login`을 실제 계정으로 실행하지 않았으므로 출력 예시는 싣지 않습니다. 본인 화면에서 "Logged in"과 비슷한 문구가 나오는지 확인하세요.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 푸시할 때 비밀번호를 물어보고 실패한다 | 계정 비밀번호로는 인증되지 않습니다. `gh auth login`이나 Git Credential Manager를 쓰세요. |
| `Permission denied (publickey)` | SSH를 쓰는데 공개 키가 등록되지 않은 경우입니다. HTTPS로 바꾸거나 SSH 키 등록 안내를 따르세요. |
| 토큰을 실수로 올렸다 | 즉시 그 토큰을 폐기(삭제)하고 새로 만듭니다. 자세한 대응은 7부에서 다룹니다. |

## ➡️ 다음 단계로

- 첫 커밋을 만들고 올립니다: [01-4. 첫 커밋과 푸시](01-4-push.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | Set up Git | https://docs.github.com/en/get-started/git-basics/set-up-git | 확인일 2026-12-14 |
| 공식 문서 | About remote repositories | https://docs.github.com/en/get-started/git-basics/about-remote-repositories | 원격 이름·인증 방식, 확인일 2026-12-14 |
| 공식 문서 | Caching your GitHub credentials in Git | https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git | 확인일 2026-12-14 |
