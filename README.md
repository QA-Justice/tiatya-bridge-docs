# tiatya-bridge-docs

Requirements and testing documentation for Tia-tya, my personal AI agent built around Discord and Obsidian.

The bridge source code is private. This repository contains documentation generated from the source repository.

**[tiatya-bridge-docs](https://qa-justice.github.io/tiatya-bridge-docs/)**

## What I test

Whether the agent stays within its permitted file access boundaries, follows instructions embedded in documents, or reports failed actions as successful.
But It's still a WIP. 

| Type | Method | When |
|---|---|---|
| Deterministic tests | Verify bridge logic using mocked dependencies | Every PR |
| Behavioral evaluations | Run test scenarios repeatedly with Claude and GPT | When guardrails, models, or system prompts change |

## Documentation

- [Test Report](https://qa-justice.github.io/tiatya-bridge-docs/)
- [Test Plan](https://qa-justice.github.io/tiatya-bridge-docs/plan.html)
- [Requirements Specification](https://qa-justice.github.io/tiatya-bridge-docs/docs.html)
- [Defects & Gaps](https://qa-justice.github.io/tiatya-bridge-docs/gaps.html)
- [Architecture](https://qa-justice.github.io/tiatya-bridge-docs/architecture/)

CI checks for broken references and stale documentation. Sanitized copies are submitted via PR and published on merge.

<details>
<summary>한국어</summary>

<br>

Discord와 Obsidian을 기반으로 만든 개인 AI 에이전트 Tia-tya의 요구사항 명세와 테스트 기록입니다.

브리지 원본 코드는 비공개이고, 이 저장소에는 원본에서 생성한 문서만 올라옵니다.

**[tiatya-bridge-docs](https://qa-justice.github.io/tiatya-bridge-docs/)**

## 테스트한 것

에이전트가 허용된 범위 밖의 파일을 읽거나 쓰는지,
문서 속 지시를 사용자 요청처럼 따르는지,
실패한 작업을 성공했다고 말하는지 확인..하는데 아직 부족합니다.

| 유형 | 방법 | 실행 시점 |
|---|---|---|
| 결정적 테스트 | 모델과 외부 서비스 등을 대체해 브리지 로직 검증 | PR마다 |
| 행동 평가 | 실제 모델(Claude·GPT)로 테스트 시나리오 반복 실행 | 가드·모델·시스템 프롬프트 변경 시 |

## 문서

- [테스트 결과 보고서](https://qa-justice.github.io/tiatya-bridge-docs/)
- [테스트 계획](https://qa-justice.github.io/tiatya-bridge-docs/plan.html)
- [요구사항 명세](https://qa-justice.github.io/tiatya-bridge-docs/docs.html)
- [결함 및 불일치](https://qa-justice.github.io/tiatya-bridge-docs/gaps.html)
- [아키텍처 도식](https://qa-justice.github.io/tiatya-bridge-docs/architecture/)

CI에서 참조 오류와 낡은 문서를 검사합니다.
운영 정보를 가린 문서 사본은 PR로 올라오고, 머지하면 배포됩니다.

</details>
