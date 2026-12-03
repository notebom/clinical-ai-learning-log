# 06. 개발 협업과 환경

> 코드 변경이 검토·빌드·배포를 거쳐 사용자에게 공개되는 흐름과, 각 개발 환경의 역할을 이해합니다.

← [05. Agile·Scrum·Kanban](05-agile-scrum-and-kanban.md) | [README](0.%20README.md) | 다음: [07. 품질·출시·운영](07-quality-release-and-operations.md) →

---

## Learning Goal

개발 구성 요소, 코드 협업 용어, Deploy와 Release, 개발·검증·운영 환경을 구분한다.

## 1. 시스템 구성과 인터페이스

| 용어 | 의미 |
|---|---|
| FE | Frontend, 사용자가 보는 화면과 상호작용 영역 |
| BE | Backend, 서버 로직·데이터 처리·인증 등을 담당하는 영역 |
| API | 시스템끼리 데이터나 기능을 주고받는 규칙 |
| Endpoint | API가 제공되는 개별 접근 주소 |
| SDK | 특정 서비스나 기능을 쉽게 개발하도록 제공하는 도구 묶음 |
| DB | Database, 데이터를 저장하고 조회하는 시스템 |
| Schema | 데이터의 구조와 관계를 정의한 설계 |
| Architecture | 시스템 구성 요소와 상호작용 방식에 대한 전체 구조 |

## 2. 코드 변경과 협업

| 용어 | 의미 |
|---|---|
| Repository / Repo | 소스 코드와 변경 이력을 저장하는 공간 |
| Branch | 독립적으로 개발하기 위해 분리한 코드 작업 흐름 |
| Commit | 코드 변경 내용을 하나의 기록으로 저장한 단위 |
| PR | Pull Request, 코드 변경을 검토하고 병합해 달라는 요청 |
| MR | Merge Request, GitLab 등에서 사용하는 PR과 유사한 개념 |
| Code Review | 코드 품질과 문제 여부를 동료가 검토하는 과정 |
| Merge | 분리된 코드 변경을 기준 코드에 합치는 작업 |
| Build | 소스 코드를 실행 또는 배포 가능한 형태로 만드는 과정 |
| Deploy | 만들어진 결과물을 특정 환경에 설치하는 작업 |
| Release | 사용자에게 기능을 실제로 공개하는 것 |
| CI | 코드 변경 시 빌드와 테스트를 자동 실행하는 체계 |
| CD | 배포 또는 출시 과정을 자동화하는 체계 |
| Technical Debt | 빠른 구현 등의 대가로 이후 해결해야 하는 기술적 부담 |
| Refactoring | 외부 기능은 유지하면서 코드 구조를 개선하는 작업 |
| Migration | 데이터·시스템·버전을 새로운 구조로 이전하는 작업 |
| Feature Flag | 배포된 기능을 설정으로 켜거나 끄는 장치 |
| Rollback | 문제가 생긴 배포를 이전 정상 버전으로 되돌리는 작업 |
| Hotfix | 운영 중인 긴급 문제를 빠르게 수정하는 작업 |

### Deploy와 Release의 차이

| 구분 | 의미 | 원문 예시 |
|---|---|---|
| Deploy | 코드를 운영 환경에 올림 | 월요일 배포 |
| Release | 사용자가 기능을 사용할 수 있도록 공개 | 수요일 공개 |

Feature Flag를 사용하면 위처럼 두 시점을 분리할 수 있습니다.

> [!tip] PR과 PRD 구분하기
> **PR**은 코드 변경 검토 요청이고, **PRD**는 제품 요구사항 문서입니다. 약어가 비슷해도 사용하는 맥락이 다릅니다.

## 3. 개발 환경

| 용어 | 의미 |
|---|---|
| Local | 개발자 개인 컴퓨터의 개발 환경 |
| Dev | 개발 중인 기능을 통합해서 확인하는 환경 |
| QA | 테스트 전용 환경 |
| Staging | 운영과 최대한 유사하게 구성한 출시 전 검증 환경 |
| Production / Prod | 실제 사용자가 이용하는 운영 환경 |
| Sandbox | 실제 데이터나 운영 시스템에 영향을 주지 않는 실험 환경 |
| Configuration | 환경별 주소·옵션 등 시스템 설정 |
| Secret | API 키·비밀번호 등 외부에 노출되면 안 되는 정보 |

환경에 따라 데이터와 설정이 다르므로 버그를 보고할 때는 **어느 환경에서 발생했는지** 명시합니다.

> [!note] QA라는 말의 맥락
> QA는 테스트 전용 환경을 가리키기도 하고, [품질 보증 활동](07-quality-release-and-operations.md)을 뜻하기도 합니다.

## Technical Literacy Check

- FE·BE·API·DB의 역할을 구분할 수 있는가?
- Commit·PR·Merge·Build의 차이를 설명할 수 있는가?
- Deploy와 Release를 분리하는 방법을 설명할 수 있는가?
- Local·Staging·Production에서 발생한 문제를 구분해 보고할 수 있는가?

## What I learned

개발 완료, 코드 병합, 배포, 사용자 공개는 서로 다른 상태다. 문제를 정확히 공유하려면 코드 변경 단계뿐 아니라 발생 환경과 설정도 함께 확인해야 한다.

## Questions I can now ask

- 변경 사항이 검토·병합·배포·공개 중 어느 단계에 있는가?
- 문제는 어느 환경과 버전에서 발생했는가?
- Feature Flag와 Rollback 수단이 준비되어 있는가?

---

출처: [Notion — 기본 용어 정리](https://app.notion.com/p/sangununa/3dc1874ed657807a9342ef04cdf4968a), 원문 8~9절. 학습 목표·점검 질문과 약어 구분 주석은 정리 과정에서 추가했습니다.
