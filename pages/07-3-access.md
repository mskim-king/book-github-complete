<!--
**상태**: 🔵 검토 중
**분류**: 07. 보안과 운영
**태그**: #보안 #권한
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

누가 내 저장소를 볼 수 있고, 고칠 수 있는지를 정하는 일입니다. 필요한 만큼만 주는 것이 원칙입니다.

![필요한 만큼만 열어 주기 — 만화](../assets/p07-3-comic-access.png)

## 요약

- 개인 계정이 소유한 저장소는 **소유자 한 명**이 모든 권한을 갖고, **협업자**를 초대할 수 있습니다. 공개 범위 변경·삭제 같은 일은 소유자만 할 수 있다고 공식 문서가 안내합니다.
- 조직 저장소에는 **역할**이 있습니다. 낮은 쪽부터 **Read·Triage·Moderate·Write·Maintain·Admin** 입니다.
- 원칙은 **최소 권한**: 사람이 하는 일에 꼭 필요한 역할만 줍니다.

[TOC]

## 개인 저장소: 소유자와 협업자

공식 문서에 따르면 개인 계정이 소유한 저장소에서 소유자만 할 수 있는 일은 다음과 같습니다.

| 소유자만 | 설명 |
|---|---|
| 협업자 초대 | 다른 사람을 저장소에 초대 |
| 공개 범위 변경 | Public ↔ Private |
| 저장소 삭제 | 되돌리기 어려운 일 |
| 보안·분석 설정 관리 | Dependabot 알림 접근 제어 등 |
| 보호된 브랜치에 리뷰 없이 병합 | 보호 규칙의 예외 |

더 세밀한 권한이 필요하면 저장소를 **조직으로 옮기는 것**을 고려하라고 공식 문서가 안내합니다.

## 조직 저장소: 역할

![조직 저장소 역할 — 카드](../assets/p07-3-cards-roles.png)

| 역할 | 추천 대상 (공식 문서) |
|---|---|
| Read | 보거나 논의만 하는 비코드 기여자 |
| Triage | 쓰기 없이 이슈·PR을 관리하는 기여자 |
| Moderate | 이슈·토론을 중재·편집하고 PR을 관리 |
| Write | 프로젝트에 직접 푸시하는 기여자 |
| Maintain | 민감하거나 파괴적인 작업 없이 저장소를 관리하는 프로젝트 관리자 |
| Admin | 보안 관리·삭제 등 **전체 권한**이 필요한 사람 |

[[TIP("04-4와 연결: 쓰기 권한 = 시크릿 읽기")]]

04-4에서 본 것처럼 공식 문서는 **쓰기 권한이 있는 사람은 저장소의 모든 시크릿을 읽을 수 있다**고 안내합니다. Write를 주는 일은 시크릿을 보여 주는 일이기도 합니다.

[[/TIP]]

## 공개 범위

01-2에서 정한 Public·Private도 접근 관리의 일부입니다. 05-2에서 본 것처럼 Pages 사이트는 저장소가 비공개여도 공개될 수 있습니다.

## 👣 따라 하기

1. 연습용 저장소의 **Settings**에서 협업자(Collaborators) 관련 메뉴를 찾아 현재 누가 있는지 확인합니다.
2. 초대한 사람마다 **정말 필요한 권한인지** 점검합니다. 이 책의 작성 환경에서는 계정 설정 화면을 직접 열지 않아 캡처는 싣지 않았습니다.
3. 오래 쓰지 않는 협업자를 정리합니다.
4. 보호 규칙(03-3)으로 `main`에 직접 푸시하지 못하게 합니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| 협업자 메뉴가 안 보인다 | 소유자·관리자 권한이 필요합니다. |
| 권한을 어디까지 줘야 할지 모르겠다 | 낮은 역할부터 시작해 필요할 때 올립니다. |
| 개인 저장소로 부족하다 | 조직으로 옮겨 역할을 세분화하는 것을 공식 문서가 안내합니다. |

## ➡️ 다음 단계로

- 8부에서 별이 많은 저장소를 활용별로 소개합니다. (작성 중이라 목차에 아직 안 보일 수 있습니다)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | Permission levels for a personal account repository | https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-user-account-settings/permission-levels-for-a-personal-account-repository | 확인일 2026-12-14 |
| 공식 문서 | Repository roles for an organization | https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization | 확인일 2026-12-14 |
| 공식 문서 | Secure use reference | https://docs.github.com/en/actions/reference/security/secure-use | 쓰기 권한과 시크릿, 확인일 2026-12-14 |
