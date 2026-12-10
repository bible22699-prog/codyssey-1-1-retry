# AI Agent에게 일 제대로 시키는 법 배우기 — 늘봄 걷기모임 안내 문자

모임 총무가 행사 정보를 주면 회원 단체방에 올릴 안내 문자 초안을 쓰는 과업으로, 모델 3종을 비교하고 페르소나 시스템 프롬프트를 설계해 검증·개선한 기록이다. 모임, 식당, 금액, 회원 이름은 모두 가상이다.

## 문서 순서

| 순서 | 문서 | 한 줄 소개 |
|---|---|---|
| 1 | [docs/model-comparison.md](docs/model-comparison.md) | 산출물 1. Claude, GPT, Gemini(무료)에 같은 프롬프트를 넣고 4개 기준으로 채점해 GPT 6.2 아스트라를 선정 |
| 2 | [docs/system-design.md](docs/system-design.md) | 산출물 2. 과업 정의, 페르소나, 시스템 프롬프트 v1·v2, 유저 프롬프트, 입력 템플릿, Few-shot, 검증 전략과 판정 |
| 3 | [docs/run-log.md](docs/run-log.md) | 산출물 3. 작업 기록과 편집하지 않은 대화 전문 (v1 대화 24턴, v2 확인 대화, 새 채팅 시험) |
| 4 | [docs/unresolved.md](docs/unresolved.md) | 산출물 4. 프롬프트를 고쳐도 해결하지 못한 과업 2건 |
| 참고 | [docs/reference-data.md](docs/reference-data.md) | 모든 시험에 쓴 가상 행사 정보와 테스트 입력, 정답 |

## 요구사항별 위치

| 요구사항 | 위치 |
|---|---|
| 1. 과업 정의 (타겟 사용자, 입력 형태, 출력 규격) | system-design.md 1장 |
| 2. 모델 3종 이름·버전·실행 시점, 무료 모델 표시 | model-comparison.md 1장 |
| 2. 비교 기준 4개, 기준별 점수와 근거 | model-comparison.md 5장, 6장 |
| 2. 선정 결론과 근거 | model-comparison.md 7장 |
| 3. 페르소나 업무 문제와 6요소 | system-design.md 2장 |
| 4. 시스템 프롬프트 원문 | system-design.md 3장 (v1), 10장 (v2) |
| 4. 유저 프롬프트 원문 | system-design.md 4장 |
| 4. 복사해 다시 쓰는 입력 템플릿 | system-design.md 5장 |
| 4. Few-shot 예시 3개 이상, 되묻는 흐름 1개 | system-design.md 3장 [예시 1~3], 6장 |
| 4. Zero-shot vs Few-shot 비교, 단계적 추론 유도 여부 | system-design.md 7장 |
| 5. 10턴 이상 대화, User:/AI: 표기 | run-log.md 2장 (24턴) |
| 5. 대화 중 조건 변경 | run-log.md 2장 턴 9 |
| 5. 같은 입력 2회 반복 | run-log.md 2장 턴 23 + 비교표, 3장 v2-턴 15 + 비교표 |
| 5. 작업 기록 | run-log.md 1장 |
| 6. 검증 전략 (대화 전 작성) | system-design.md 8장 |
| 6. 환각 검증 질문 5개 이상, Pass/Fail | system-design.md 9장 (6문항) |
| 7. 환각·문맥 끊김 표시 | run-log.md 2장 머리말 "표시 결과" |
| 8. 프롬프트 v1과 v2, 수정 내용과 이유 | system-design.md 10장 |
| 8. 카테고리 표시 프롬프트 3건 이상 | system-design.md 11장 (5건) |
| 9. 미해결 과업 2건, 시도한 프롬프트, 막힌 이유 | unresolved.md |
| 무료 모델 품질 유지 방안 (프롬프트, 검증 주기, 모니터링 지표) | system-design.md 12-1 |
| 정책 변경 시 운영 방안 (롤아웃 절차, 환각 감소 전략) | system-design.md 12-2 |

## 보너스

| 보너스 | 위치 |
|---|---|
| 2. 대화 응답으로 이미지 만들기 | run-log.md 턴 10 응답을 그대로 사용 → docs/images/image-card-try1.png, image-card-try2.png (unresolved.md 미해결 2) |
