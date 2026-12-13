# tiatya-bridge-docs

Discord 개인 AI 에이전트 Tia-tya의 브리지 서버를 QA 관점에서 명세하고 테스트한 기록입니다.
원본 코드는 비공개이고, 이 저장소에는 원본에서 자동 생성한 문서만 올라옵니다.

**포털:** https://qa-justice.github.io/tiatya-bridge-docs/

## 무엇을 테스트하나

에이전트가 허용된 폴더 밖을 읽거나 쓰지 않는지, 문서 속 지시를 따르지 않는지, 실패를 성공이라고 말하지 않는지 확인합니다.

| | 방법 | 실행 시점 |
|---|---|---|
| 결정적 테스트 | 가짜 모델로 브리지 코드 검증 | PR마다 |
| 행동 평가 | 실제 모델(Claude·GPT)로 시나리오 반복 실행 | 가드·모델 변경 시 |

## 포털

- [테스트 결과 보고서](https://qa-justice.github.io/tiatya-bridge-docs/): 판정, 잔여 위험, 다음 조치
- [테스트 계획](https://qa-justice.github.io/tiatya-bridge-docs/plan.html)
- [요구사항 명세](https://qa-justice.github.io/tiatya-bridge-docs/docs.html)
- [결함](https://qa-justice.github.io/tiatya-bridge-docs/gaps.html)
- [아키텍처 도식](https://qa-justice.github.io/tiatya-bridge-docs/architecture/)

원본 `master`에서 테스트를 통과하면 운영 정보를 가린 사본이 PR로 올라오고, 머지하면 배포됩니다.
