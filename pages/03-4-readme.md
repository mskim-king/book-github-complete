<!--
**상태**: 🔵 검토 중
**분류**: 03. 협업과 프로젝트 관리
**태그**: #협업 #문서
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

처음 방문한 사람이 가장 먼저 보는 것이 README입니다. 여기에 라이선스와 기여 안내까지 갖추면 저장소가 훨씬 믿음직해집니다.

![저장소의 얼굴, README — 만화](../assets/p03-4-comic-readme.png)

## 요약

- 공식 문서에 따르면 README는 프로젝트의 **무엇·왜·시작 방법·도움받을 곳·관리자**를 알려 주는 파일입니다.
- README는 저장소의 **`.github`, 루트, `docs` 폴더** 중 하나에 두면 자동으로 보입니다. 여러 개면 `.github` → 루트 → `docs` 순으로 하나가 선택됩니다.
- 라이선스(`LICENSE`)와 기여 안내(`CONTRIBUTING.md`)도 같은 방식으로 추가합니다.

[TOC]

## 갖추면 좋은 파일 세 가지

![README·LICENSE·CONTRIBUTING — 카드](../assets/p03-4-cards-files.png)

| 파일 | 역할 | 공식 문서 안내 |
|---|---|---|
| README.md | 프로젝트 소개 | 저장소 첫 화면에 보임. 500 KiB를 넘는 부분은 잘림 |
| LICENSE | 남이 쓸 수 있는 조건 | 감지되는 라이선스가 있으면 저장소 상단에 표시됨 |
| CONTRIBUTING.md | 기여 방법 안내 | PR·이슈를 만들 때 링크가 보이고, 사이드바에도 표시됨 |

## README 뼈대

공식 문서가 README에 담는 내용으로 든 항목을 그대로 뼈대로 쓰면 됩니다.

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

[[TIP("README에 비밀을 넣지 않습니다")]]

토큰·비밀번호·개인 연락처는 README에도, 어떤 파일에도 넣지 않습니다. 예시가 필요하면 `YOUR_TOKEN_HERE`처럼 **누가 봐도 가짜인 글자**를 씁니다.

[[/TIP]]

## 라이선스 고르기

공식 문서의 순서는 **Add file → Create new file**에서 파일 이름을 `LICENSE`로 적고, **Choose a license template**에서 목록을 검토해 고르는 것입니다. 이 책은 어떤 라이선스가 좋은지 **추천하지 않습니다.** 코드를 남이 어떻게 쓰게 할지는 내가 정할 일이므로 목록의 설명을 읽고 정하세요. 라이선스가 없으면 남이 쓸 수 있는 조건이 불분명해진다는 점만 알아 두면 충분합니다.

## 👣 따라 하기

1. 연습용 저장소의 README를 위 뼈대로 고칩니다.
2. 웹에서 `LICENSE` 파일을 만들고 템플릿 목록을 읽어 봅니다. 연습용이면 만들지 않고 목록만 확인해도 됩니다.
3. `CONTRIBUTING.md`에 "이슈로 먼저 제안해 주세요" 같은 한두 줄을 적어 봅니다.
4. 저장소 첫 화면에서 README와 안내 링크가 보이는지 확인합니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| README가 안 보인다 | 위치(`.github`·루트·`docs`)와 파일 이름을 확인합니다. |
| 이미지가 깨진다 | 상대 경로를 확인합니다. 공식 문서에 상대 링크·이미지 경로 안내가 있습니다. |
| 목차가 필요하다 | 렌더된 README 오른쪽 위의 "Outline" 아이콘으로 자동 목차를 볼 수 있습니다. |

## ➡️ 다음 단계로

- 자동화를 시작합니다: 4부 GitHub Actions (작성 중이라 목차에 아직 안 보일 수 있습니다)

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | About READMEs | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes | 확인일 2026-12-14 |
| 공식 문서 | Adding a license to a repository | https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-a-license-to-a-repository | 확인일 2026-12-14 |
| 공식 문서 | Setting guidelines for repository contributors | https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors | 확인일 2026-12-14 |
