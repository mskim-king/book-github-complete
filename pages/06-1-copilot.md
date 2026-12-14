<!--
**상태**: 🔵 검토 중
**분류**: 06. AI와 함께 쓰기
**태그**: #AI #Copilot
**작성일**: 2026-12-14
-->
> 📅 **최종 확인**: 2026-12-14

GitHub Copilot은 깃허브에 들어 있는 AI 도우미입니다. 무엇을 도와주고 어디까지가 사람의 몫인지 정리합니다.

![AI는 제안, 결정은 사람 — 만화](../assets/p06-1-comic-copilot.png)

## 요약

- 공식 문서는 Copilot을 코드를 쓰고, 이해하고, 배포하도록 돕는 **AI 어시스턴트**로 소개합니다. 입력하는 동안 코드를 **제안**하고, 코드베이스에 대한 질문에 답하고, 변경을 **리뷰**하고, 맡긴 **작업**을 수행합니다.
- 기능은 **보조(Assistive)·에이전트(Agentic)·맞춤 설정(Customizations)·외부 AI 도구** 네 갈래로 나뉩니다.
- 어느 경우든 공식 문서는 **검토하고 승인하는 책임은 사용자에게 있다**고 설명합니다.

[TOC]

## 네 갈래

![Copilot 네 갈래 — 카드](../assets/p06-1-cards-kinds.png)

| 갈래 | 뜻 (공식 문서) |
|---|---|
| 보조 | 작업하는 동안 코드 제안, 질문 답변, 설명. 각 제안을 **내가 검토하고 적용** |
| 에이전트 | 목표를 말하면 여러 단계를 진행. 저장소 조사, 계획, 파일 수정, PR 리뷰 등. 검토·승인은 사용자 책임 |
| 맞춤 설정 | 지침·재사용 프롬프트·저장소 문맥 등으로 응답을 내 프로젝트에 맞춤 |
| 외부 AI 도구 | 다른 제공업체의 코딩 에이전트·모델·MCP 서버가 함께 동작 |

공식 문서가 그리는 흐름은 "이슈로 시작 → 에이전트가 맡음 → PR로 돌아옴 → 품질·보안 리뷰 → 병합"입니다. 같은 곳에서 같은 문맥으로 일한다는 것이 깃허브 안에서 쓰는 장점입니다.

## 내 프로젝트에 맞추기: 지침 파일

공식 문서에 따르면 **저장소 전체 지침**은 `.github/copilot-instructions.md` 파일에, **경로별 지침**은 `.github/instructions/` 아래 `NAME.instructions.md`에, **에이전트 지침**은 `AGENTS.md`(또는 루트의 `CLAUDE.md`·`GEMINI.md`)에 둡니다. 다만 공식 문서는 AI의 비결정적 특성 때문에 **지침을 매번 똑같이 따르지는 않을 수 있다**고 명시합니다.

지원되는 지침의 종류는 화면(github.com, VS Code, JetBrains 등)마다 다르므로, 내 환경에서 되는지는 공식 안내를 확인하세요. 요금제와 사용 한도도 바뀌므로 이 책은 숫자를 적지 않습니다.

## 👣 따라 하기

1. 사용 가능한 Copilot 기능이 내 계정에 있는지 공식 문서와 계정 설정에서 확인합니다.
2. 있다면 연습용 저장소에서 파일 하나를 열고 Copilot에게 "이 파일이 하는 일을 설명해 줘"라고 물어봅니다.
3. 답이 **맞는지 코드와 대조**해 봅니다.
4. 저장소에 `.github/copilot-instructions.md`를 만들고 "한국어로 설명해 줘" 같은 한 줄 지침을 적어 응답이 달라지는지 봅니다.

이 책의 작성 환경에는 Copilot이 없어서 직접 써 보지 못했습니다. 위 단계는 공식 문서 설명을 바탕으로 한 안내입니다.

## 🆘 막힐 때

| 증상 | 해 볼 것 |
|---|---|
| Copilot 메뉴가 안 보인다 | 플랜·조직 설정에 따라 다릅니다. 공식 안내와 조직 관리자 확인이 필요합니다. |
| 지침을 안 따른다 | 공식 문서의 안내대로 매번 같게 따르지 않을 수 있습니다. 요청에 직접 적어 주세요. |
| 제안이 틀렸다 | 그대로 쓰지 말고 06-3의 검증 순서를 따릅니다. |

## ➡️ 다음 단계로

- 클로드에게 커밋·PR을 맡기는 법: [06-2. 클로드로 커밋·PR 만들기](06-2-claude.md)

<!-- crosslinks:start -->
[[TIP("📚 시리즈 함께 보기")]]

- 『AI 300% 활용법』 [04-6. 코딩·자동화 스크립트](https://wikidocs.net/496527) — AI에게 코드·스크립트를 부탁하는 질문 요령

[[/TIP]]
<!-- crosslinks:end -->

## 근거·출처

| 구분 | 출처 | 위치(URL) | 비고 |
|---|---|---|---|
| 공식 문서 | What is GitHub Copilot? | https://docs.github.com/en/copilot/get-started/what-is-github-copilot | 확인일 2026-12-14 |
| 공식 문서 | About customizing Copilot responses | https://docs.github.com/en/copilot/concepts/about-customizing-github-copilot-chat-responses | 확인일 2026-12-14 |
| 공식 문서 | Adding repository custom instructions | https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions | 확인일 2026-12-14 |
