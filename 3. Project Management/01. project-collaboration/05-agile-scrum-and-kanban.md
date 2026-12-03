# 05. Agile·Scrum·Kanban

> 작은 단위로 만들고 검증하는 원칙, Sprint 중심의 운영, 지속적인 업무 흐름 관리를 연결해 이해합니다.

← [04. 역할과 커뮤니케이션](04-roles-and-communication.md) | [README](0.%20README.md) | 다음: [06. 개발 협업과 환경](06-development-collaboration-and-environments.md) →

---

## Learning Goal

Agile·Scrum·Kanban의 관계를 이해하고, 업무 목록·회의·작업량 지표·준비 및 완료 기준을 구분한다.

## 1. Agile은 일하는 원칙이다

Agile은 큰 계획을 한 번에 완성하는 대신 작은 단위로 만들고 사용자 피드백을 받아 반복적으로 개선하는 방식입니다. 특정 회의나 도구의 이름이 아닙니다.

- 작은 단위로 빠르게 만든다.
- 실행 결과를 사용자나 데이터로 검증한다.
- 변화된 상황에 맞게 계획을 조정한다.
- 기획·디자인·개발·QA가 지속적으로 협업한다.
- 문서 작성 자체보다 실제 가치 전달을 중요하게 본다.

| 용어 | 의미 |
|---|---|
| Agile | 짧은 주기로 만들고 검증하며 개선하는 방식 |
| Scrum | 역할·이벤트·Sprint를 사용하는 애자일 운영 프레임워크 |
| Kanban | 작업 흐름과 진행 중인 작업량을 시각적으로 관리하는 방식 |
| Sprint | Scrum에서 사용하는 고정된 반복 개발 기간 |
| Backlog | 앞으로 수행할 요구사항과 작업의 목록 |
| Epic | 여러 사용자 스토리나 작업을 포함하는 큰 기능 단위 |
| Story | 사용자 가치 중심으로 정의한 개발 단위 |

업무 계층과 Sprint의 기간 예시는 [03. 업무 계층과 프로젝트 계획](03-work-breakdown-and-project-planning.md)을 참고합니다.

## 2. Scrum의 반복 흐름

```text
Product Backlog
      ↓
Backlog Refinement
      ↓
Sprint Planning
      ↓
Sprint 진행
      ↓
Sprint Review / Demo
      ↓
Retrospective
      ↓
다음 Sprint
```

| 용어 | 의미 |
|---|---|
| Product Backlog | 제품에 필요하다고 생각되는 전체 업무 목록 |
| Sprint Backlog | 이번 Sprint에서 수행하기로 선택한 업무 목록 |
| Sprint Goal | 이번 Sprint를 통해 달성하려는 하나의 핵심 목표 |
| Sprint Planning | Sprint 목표와 수행할 업무를 결정하는 회의 |
| Daily Scrum / Daily Stand-up | 진행 상황과 Blocker를 짧게 공유하는 일일 회의 |
| Backlog Refinement | 업무를 구체화하고 우선순위와 규모를 검토하는 활동 |
| Sprint Review | 완성된 결과물을 공유하고 피드백을 받는 회의 |
| Demo | 실제로 구현된 기능을 시연하는 활동 |
| Retrospective | 협업 방식과 프로세스의 개선점을 찾는 회고 |
| Increment | Sprint를 통해 완성된 사용 가능한 제품 결과물 |
| Scrum Master | Scrum 운영을 돕고 팀의 장애 요소를 제거하는 역할 |
| Product Owner / PO | 제품 가치와 Product Backlog 우선순위에 책임지는 역할 |

> [!note] 원문의 흐름도 읽기
> 위 도식은 활동을 연결해 이해하기 위한 개요입니다. 각 활동의 구체적인 운영 방식은 팀에서 확인합니다.

## 3. 업무량과 진행 상황 측정

| 용어 | 의미 |
|---|---|
| Story Point | 작업의 복잡도·작업량·불확실성을 상대적으로 표현한 값 |
| Velocity | 팀이 한 Sprint에서 평균적으로 완료하는 작업량. 원문에서는 Story Point로 표현 |
| Capacity | 이번 Sprint에 팀이 실제로 투입할 수 있는 업무 가능량 |
| Estimation | 업무의 크기나 필요한 시간을 추정하는 활동 |
| Planning Poker | 팀원이 함께 Story Point를 추정하는 방법 |
| Burndown Chart | Sprint 종료일까지 남은 업무량이 감소하는 모습을 보여주는 차트 |
| Burnup Chart | 전체 범위와 완료된 업무량이 증가하는 모습을 보여주는 차트 |
| WIP | Work In Progress, 현재 진행 중인 업무 |
| WIP Limit | 동시에 진행할 수 있는 업무 개수를 제한하는 기준 |
| Throughput | 일정 기간 동안 완료한 업무의 개수 |
| Lead Time | 업무 요청부터 최종 완료까지 걸린 전체 시간 |
| Cycle Time | 실제 작업 시작 시점부터 완료까지 걸린 시간 |
| DoR | Definition of Ready, 업무를 시작할 수 있는 준비 기준 |
| DoD | Definition of Done, 업무가 완료됐다고 판단하는 기준 |
| Carry-over | Sprint 안에 끝내지 못해 다음 Sprint로 넘어간 업무 |
| Scope Change | Sprint 또는 프로젝트 진행 중 발생한 범위 변경 |

### Story Point는 시간을 직접 의미하지 않는다

Story Point는 다음 요소를 종합해 상대적인 크기를 나타냅니다.

- 구현해야 할 작업량
- 기술적인 복잡도
- 요구사항의 불확실성
- 외부 시스템이나 다른 팀과의 의존성
- 테스트와 검증 난이도

따라서 **다른 팀의 Story Point나 개인별 Story Point를 직접 비교하는 것은 적절하지 않습니다.**

### “완료”를 구체적으로 합의하기

“개발 완료”는 사람마다 다르게 이해할 수 있습니다. 원문에서는 다음과 같은 DoD 예시를 제시합니다.

> 개발, 코드 리뷰, 테스트, QA, 문서 반영, 운영 배포까지 완료되어야 Done으로 본다.

이 문장은 팀의 완료 기준을 구체화하는 예시입니다. 실제 DoD에 포함할 범위와 사용자 공개 시점은 팀에서 정합니다. [Deploy와 Release](06-development-collaboration-and-environments.md)는 서로 구분합니다.

## 4. Kanban으로 업무 흐름 보기

Kanban은 업무 상태를 시각화하고 동시에 진행하는 업무량을 제한해 전체 흐름을 개선합니다.

```text
Backlog → To Do → In Progress → Code Review → QA → Done
```

| 상태 | 의미 |
|---|---|
| Backlog | 앞으로 검토하거나 수행할 업무 |
| To Do | 수행하기로 확정됐지만 아직 시작하지 않은 업무 |
| In Progress | 현재 작업 중인 업무 |
| In Review | 코드·디자인·문서 등을 검토 중인 업무 |
| QA | 기능과 품질을 테스트하는 업무 |
| Blocked | 문제나 의존성 때문에 진행할 수 없는 업무 |
| Done | 합의된 완료 조건을 충족한 업무 |

### Scrum과 Kanban 비교

| 구분 | Scrum | Kanban |
|---|---|---|
| 운영 기준 | 고정된 Sprint | 지속적인 업무 흐름 |
| 업무 변경 | Sprint 중 변경을 가급적 제한 | 우선순위에 따라 수시 변경 가능 |
| 원문이 제시한 관리 기준 | Sprint Goal, Velocity | WIP, Lead Time, Cycle Time |
| 원문이 제시한 활용 예 | 제품 개발, 신규 기능 | 운영, 유지보수, 요청 대응 |

실무에서는 둘을 결합한 **Scrumban** 방식을 사용하기도 합니다. 위 비교는 원문의 개요이며 활용 분야를 배타적으로 제한하는 의미는 아닙니다.

## Technical Literacy Check

- Agile의 원칙과 Scrum·Kanban의 운영 방식을 구분할 수 있는가?
- Product Backlog와 Sprint Backlog의 차이를 설명할 수 있는가?
- Review·Demo·Retrospective의 목적을 구분할 수 있는가?
- Story Point를 개인 생산성이나 고정 시간으로 해석하면 안 되는 이유를 설명할 수 있는가?
- DoR·DoD·WIP Limit이 각각 무엇을 통제하는지 설명할 수 있는가?

## What I learned

애자일 운영의 핵심은 작은 결과물을 검증하고 계획과 협업 방식을 개선하는 반복이다. 진행 상황은 작업량 하나로 판단하지 않고 목표·완료 기준·병목·흐름을 함께 본다.

## Questions I can now ask

- 이번 Sprint의 핵심 목표와 완료 기준은 무엇인가?
- Carry-over가 반복되는 이유는 범위·추정·의존성 중 무엇인가?
- 작업이 어느 단계에 오래 머물고 있으며 WIP Limit은 있는가?
- 회고에서 정한 개선 사항이 다음 반복에 반영됐는가?

---

출처: [Notion — 기본 용어 정리](https://app.notion.com/p/sangununa/3dc1874ed657807a9342ef04cdf4968a), 원문 7·15~17절을 통합했습니다. 학습 목표·점검 질문과 예시 해석 주석은 정리 과정에서 추가했습니다.
