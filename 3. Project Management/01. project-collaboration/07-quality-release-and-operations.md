# 07. 품질·출시·운영

> 테스트로 기대 동작을 확인하고, 출시 후에는 서비스 상태와 사고 대응 체계를 관리합니다.

← [06. 개발 협업과 환경](06-development-collaboration-and-environments.md) | [README](0.%20README.md) | 다음: [08. 시장 규모와 사업성](08-market-sizing-and-business.md) →

---

## Learning Goal

테스트 종류와 버그 리포트 구성 요소를 이해하고, 서비스 수준·장애 대응·재발 방지 용어를 구분한다.

## 1. QA와 품질 관리

| 용어 | 의미 |
|---|---|
| QA | Quality Assurance, 제품 품질을 보증하기 위한 활동 |
| QC | Quality Control, 결과물의 결함을 찾아 품질을 통제하는 활동 |
| Test Scenario | 사용자 흐름을 기준으로 정의한 테스트 과정 |
| Test Case | 입력값·수행 단계·기대 결과를 구체적으로 기록한 테스트 |
| Unit Test | 함수나 모듈 같은 작은 단위를 검증 |
| Integration Test | 여러 구성 요소가 함께 정상 동작하는지 확인 |
| E2E Test | 사용자 시작부터 완료까지 전체 흐름을 검증 |
| Smoke Test | 배포 후 핵심 기능이 기본적으로 동작하는지 빠르게 확인 |
| Regression Test | 변경으로 기존 기능이 망가지지 않았는지 확인 |
| UAT | User Acceptance Test, 실제 업무 또는 사용자 관점의 인수 테스트 |
| Bug / Defect | 기대한 동작과 실제 동작이 다른 결함 |
| Reproduction Steps | 문제를 다시 발생시키는 구체적인 순서 |
| Expected Result | 정상적으로 기대한 결과 |
| Actual Result | 실제 발생한 결과 |
| Test Coverage | 테스트가 코드나 요구사항을 어느 정도 포함하는지를 나타내는 범위 |

### 좋은 버그 리포트에 포함할 것

- 발생 환경과 앱 버전
- 재현 절차
- 기대 결과와 실제 결과
- 발생 빈도
- 화면 캡처 또는 로그
- Severity와 Priority
- 임시 우회 방법의 유무

심각도와 처리 우선순위는 [02. 목표·범위·우선순위](02-goals-scope-and-prioritization.md)에서 구분합니다.

## 2. 배포 후 서비스 운영

| 용어 | 의미 |
|---|---|
| Monitoring | 서비스 상태와 주요 수치를 지속적으로 관찰하는 활동 |
| Logging | 시스템에서 발생한 사건과 데이터를 기록하는 것 |
| Alert | 이상 상태가 감지됐을 때 담당자에게 보내는 알림 |
| Incident | 서비스 품질이나 가용성에 영향을 주는 운영 사고 |
| Downtime | 서비스를 사용할 수 없는 시간 |
| SLA | 고객과 약속한 서비스 수준 |
| SLO | 조직 내부에서 목표로 삼는 서비스 수준 |
| SLI | 서비스 수준을 측정하는 실제 지표 |
| MTTR | 장애 발생 후 복구까지 걸린 평균 시간 |
| RCA | Root Cause Analysis, 근본 원인 분석 |
| Postmortem | 장애 이후 원인·대응·재발 방지책을 정리하는 회고 |
| Runbook | 장애나 운영 상황별 대응 절차를 기록한 문서 |
| On-call | 장애에 대응하기 위해 대기하는 담당 체계 |
| Graceful Degradation | 일부 기능에 문제가 있어도 전체 서비스는 유지되도록 하는 설계 |

> [!tip] 약속·목표·측정 구분하기
> SLA는 고객과의 약속, SLO는 내부 목표, SLI는 실제 측정 지표로 연결해 기억합니다.

## Technical Literacy Check

- Unit·Integration·E2E Test가 검증하는 범위를 구분할 수 있는가?
- Smoke·Regression·UAT의 목적을 구분할 수 있는가?
- 재현 가능한 버그 리포트에 필요한 정보를 말할 수 있는가?
- SLA·SLO·SLI와 RCA·Postmortem·Runbook을 구분할 수 있는가?

## What I learned

출시 전 테스트와 출시 후 운영은 연결되어 있다. 문제를 재현할 정보, 서비스 상태를 측정할 지표, 사고 대응 담당자와 절차, 재발 방지 기록이 모두 필요하다.

## Questions I can now ask

- 어떤 사용자 흐름과 회귀 위험을 검증했는가?
- 장애를 누가 어떤 알림으로 감지하고 대응하는가?
- 복구 절차와 담당 On-call 체계가 정해져 있는가?
- 근본 원인과 재발 방지 조치는 어디에 기록했는가?

---

출처: [Notion — 기본 용어 정리](https://app.notion.com/p/sangununa/3dc1874ed657807a9342ef04cdf4968a), 원문 10~11절. 학습 목표·점검 질문은 정리 과정에서 추가했습니다.
