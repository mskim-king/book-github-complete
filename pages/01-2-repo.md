<!--
**상태**: 🔵 검토 중
**분류**: 01. 깃허브 시작하기
**태그**: #기초 #저장소
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

계정을 만들고, 저장소를 하나 만들어 봅니다. 화면 이름은 바뀔 수 있으므로 아래 단계는 공식 문서(확인일 2026-12-14)를 기준으로 합니다.

![가입하고 저장소 만들기 — 만화](../assets/p01-2-comic-repo.png)

## 요약

- 깃허브를 쓰려면 **개인 계정**과 **인증된 이메일**이 필요합니다. 공식 문서는 **2단계 인증(2FA)** 을 강하게 권장합니다.
- 저장소는 github.com에서 **New repository**로 만들고, 이름·공개 범위·README 추가 여부를 정합니다.
- 처음에는 **Private**으로 연습하고, 공개해도 되는 내용만 **Public**으로 둡니다. (Private 선택은 이 책의 권장입니다.)

[TOC]

## 1. 계정 만들기

| 항목 | 내용 (공식 문서) |
|---|---|
| 필요한 것 | 개인 계정, 인증된 이메일 주소 |
| 가입 주소 | github.com/signup |
| 간편 가입 | 무료 계정은 Google·Apple 소셜 로그인을 쓸 수 있음 |
| 보안 | 2단계 인증(2FA)을 강하게 권장 |

가입 화면의 항목과 요금제는 바뀔 수 있으므로 이 책은 숫자나 가격을 적지 않습니다. 요금은 공식 안내를 직접 확인하세요.

## 2. 저장소 만들기

![저장소 만드는 순서 — 흐름](../assets/p01-2-flow-create.png)

1. 로그인한 뒤 github.com/new로 갑니다. 화면 오른쪽 위 메뉴의 **New repository**로도 갈 수 있습니다.
2. **Repository name**에 이름을 적습니다. 연습용이면 `my-first-repo` 같은 이름이 좋습니다.
3. 필요하면 설명(description)을 적습니다.
4. 공개 범위(visibility)를 고릅니다.
5. **Add a README file**를 켭니다. 첫 파일이 생겨 연습이 쉬워집니다.
6. **Create repository**를 누릅니다.

## 3. Public과 Private

| 선택 | 누가 보나 | 이 책의 권장 |
|---|---|---|
| Public | 누구나 볼 수 있음 | 공개해도 되는 내용만 |
| Private | 허용한 사람만 볼 수 있음 | 연습·초안·개인 자료는 여기서 시작 |

공식 문서는 저장소가 공개(public) 또는 비공개(private)일 수 있다고 설명하며, 조직 계정에서는 internal 같은 선택이 더 있을 수 있습니다. 한 번 공개했던 내용은 복사·보관되었을 수 있다고 생각하고, **비밀번호·키·개인정보는 어떤 저장소에도 올리지 않습니다.**

## 👣 따라 하기

1. github.com에서 계정을 만들고 이메일 인증을 마칩니다.
2. 설정에서 2단계 인증을 켭니다.
3. `my-first-repo`라는 **Private** 저장소를 README와 함께 만듭니다.
4. 저장소 화면에서 README 파일을 눌러 내용을 확인합니다.
5. 연필 아이콘으로 README에 한 줄을 적고 **Commit changes**를 눌러 저장해 봅니다. 공식 문서는 기본 브랜치에 바로 저장할지, 새 브랜치를 만들지 묻는 화면이 나올 수 있다고 설명합니다. 연습에서는 기본 브랜치에 저장해도 됩니다.

명령줄을 쓴다면 GitHub CLI로도 만들 수 있습니다. 아래는 공식 문서의 명령 형태이며, 이 책의 작성 환경에서는 로그인하지 않은 상태로 실행하지 않았습니다.

```bash
gh repo create my-first-repo --private --clone
```

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 가입 중 오류가 난다 | 이메일 오타·이미 쓰는 이름인지 확인하고, 공식 문서의 가입 문제 해결 안내를 봅니다. |
| 이름이 이미 있다고 나온다 | 내 계정 안에서 같은 이름이 있는 것입니다. 다른 이름을 씁니다. |
| Public으로 잘못 만들었다 | 저장소 Settings의 공개 범위에서 바꿀 수 있습니다. 이미 올린 비밀 정보는 바뀐 뒤에도 안전하지 않다고 보고 7부 방법으로 대응하세요. |

## ➡️ 다음 단계로

- 내 컴퓨터와 연결합니다: [01-3. 내 컴퓨터와 연결하기](01-3-connect.md)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | Creating an account on GitHub | https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github | 확인일 2026-12-14 |
| 공식 문서 | Quickstart for repositories | https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories | 확인일 2026-12-14 |
| 공식 문서 | About repositories | https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories | 공개 범위, 확인일 2026-12-14 |
