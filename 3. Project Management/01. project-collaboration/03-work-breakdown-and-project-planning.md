# 03. 업무 계층과 프로젝트 계획

> 큰 목표를 실행 가능한 작업으로 나누고, 산출물·담당자·선후 관계·일정을 연결합니다.

← [02. 목표·범위·우선순위](02-goals-scope-and-prioritization.md) | [README](0.%20README.md) | 다음: [04. 역할과 커뮤니케이션](04-roles-and-communication.md) →

---

## Learning Goal

업무의 계층과 시간 단위를 구분하고, WBS·Dependency·Risk를 사용해 계획과 진행 상황을 설명한다.

## 1. 업무 진행 단위와 작업 계층

```text
Vision / Business Goal
└─ Initiative
   └─ Epic
      └─ Feature
         └─ User Story
            └─ Task
               └─ Subtask
```

| 단위 | 의미 | 원문의 일반적인 규모 예시 |
|---|---|---|
| Vision | 제품이나 사업이 장기적으로 도달하려는 방향 | 수년 |
| Business Goal | 매출·사용자 수·비용 절감 등 사업 목표 | 분기~연간 |
| Initiative | 여러 프로젝트나 Epic을 묶는 전략적 추진 과제 | 수개월~1년 |
| Epic | 하나의 큰 사용자 가치나 목표를 이루는 대형 업무 | 여러 Sprint |
| Feature | 사용자가 인식할 수 있는 하나의 기능 | 1개 이상 Sprint |
| User Story | 사용자 관점에서 표현한 작은 요구사항 | 보통 1개 Sprint 내 |
| Task | User Story를 구현하기 위한 구체적인 작업 | 수시간~수일 |
| Subtask | Task를 더 작게 나눈 실행 단위 | 수시간~1일 |
| Bug | 기대 결과와 실제 동작이 다른 결함 | 규모에 따라 다름 |
| Spike | 기술적 불확실성을 줄이기 위한 조사·실험 작업 | 짧은 Timebox 내 |

> [!note] 계층과 기간은 조직별로 다릅니다
> 원문의 계층은 이해를 돕는 예시입니다. 회사와 도구에 따라 Feature를 생략하고 **Epic → Story → Task** 구조를 사용하기도 합니다. Bug와 Spike는 별도의 작업 유형으로 볼 수 있습니다.

### 업무 단위 예시 — 간편결제

```text
Vision: 온라인 구매 경험을 더 간편하게 만든다
└─ Initiative: 결제 전환율 개선
   └─ Epic: 간편결제 시스템 도입
      └─ Feature: 카카오페이 결제 지원
         └─ User Story: 사용자는 카드번호 입력 없이 카카오페이로 결제할 수 있다
            ├─ Task: 카카오페이 결제 API 연동
            ├─ Task: 결제수단 선택 화면 개발
            ├─ Task: 결제 성공·실패 화면 개발
            └─ Task: QA 테스트 케이스 작성
```

Epic은 큰 목표, Feature는 인식 가능한 기능, User Story는 개발·검증할 수 있을 만큼 작게 나눈 사용자 요구사항, Task는 이를 구현하는 개발·디자인·기획 작업입니다.

## 2. 프로젝트 계획과 진행 관리

| 용어 | 의미 |
|---|---|
| WBS | Work Breakdown Structure, 프로젝트 작업을 실행 가능한 단위로 분해한 구조 |
| Roadmap | 제품이나 프로젝트의 중장기 방향과 주요 일정 |
| Milestone | 출시·개발 완료 등 중요한 중간 도달점 |
| Deliverable | 프로젝트에서 최종 제출하거나 제공해야 하는 산출물 |
| Task | 실제로 수행해야 하는 개별 작업 |
| Dependency | 다른 작업의 선행 또는 완료 여부에 영향을 받는 관계 |
| Critical Path | 지연되면 전체 일정이 바로 늦어지는 핵심 작업 경로 |
| Gantt Chart | 작업 기간과 의존 관계를 시간축으로 표현한 일정표 |
| ETA | Estimated Time of Arrival, 예상 완료 시점 |
| Due Date | 합의된 마감일 |
| Lead Time | 요청부터 최종 완료까지 걸린 전체 시간 |
| Cycle Time | 실제 작업 시작 후 완료까지 걸린 시간 |
| Capacity | 일정 기간 동안 팀이 처리할 수 있는 작업량 |
| Resource | 투입되는 인력·시간·예산·장비 |
| Buffer | 지연이나 불확실성에 대비한 여유 |
| Blocker | 작업을 더 진행할 수 없게 만드는 장애 요소 |
| Bottleneck | 전체 흐름을 느리게 만드는 병목 지점 |
| Risk | 아직 발생하지 않았지만 문제가 될 가능성이 있는 사건 |
| Issue | 이미 발생해 해결이 필요한 문제 |
| Mitigation | 위험의 발생 가능성이나 영향을 줄이는 조치 |
| Contingency Plan | 위험이 실제 발생했을 때 실행하는 대응 계획 |
| RAID Log | Risk·Assumption·Issue·Dependency를 함께 관리하는 목록 |

### WBS 작성 예 — 회원가입

```text
회원가입 기능
├─ 요구사항 확정
├─ 화면 설계
├─ API 설계
├─ 프론트엔드 개발
├─ 백엔드 개발
├─ QA
└─ 배포 및 모니터링
```

WBS는 할 일 목록에 **담당자·일정·선후 관계·완료 조건**까지 연결해야 실무에서 유용합니다.

## 3. 업무를 운영하는 시간 단위

```text
연간·분기 Roadmap
└─ Release / Milestone
   └─ Sprint 또는 Iteration
      └─ Daily Work
```

| 단위 | 의미 | 원문의 기간 예시 |
|---|---|---|
| Roadmap | 중장기 방향과 주요 과제를 시간축으로 정리한 계획 | 분기~수년 |
| Program Increment | 여러 팀이 공동 목표를 수행하는 비교적 긴 개발 주기 | 보통 8~12주 |
| Release | 기능이나 제품을 사용자에게 공개하는 단위 | 수주~수개월 |
| Milestone | 개발 완료·QA 완료·출시 등 중요한 중간 목표 | 프로젝트별 상이 |
| Iteration | 제품을 만들고 검증하는 반복 주기 | 보통 1~4주 |
| Sprint | Scrum에서 사용하는 고정된 반복 개발 기간 | 1~2주 예시; 원문 다른 절에서는 1~4주로 설명 |
| Timebox | 특정 활동에 미리 정해 둔 최대 시간 | 수시간~수주 |
| Daily | 하루 단위의 업무 진행과 공유 | 1일 |

> [!tip] Sprint와 Release 구분하기
> Sprint는 팀이 작업하는 개발 주기이고, Release는 기능을 사용자에게 공개하는 시점입니다. 원문 예시처럼 **2주 Sprint를 세 번 진행한 뒤 6주 차에 한 번 Release**할 수 있습니다. 기간은 운영 예시이며 모든 팀에 동일하게 적용되는 규칙은 아닙니다.

## 관련 작성 가이드

[WBS 작성 가이드](../02.%20project-documents/01-wbs-work-breakdown.md) · [RAID Log 작성 가이드](../02.%20project-documents/03-raid-log.md)

## Technical Literacy Check

- Initiative·Epic·Feature·Story·Task를 예시로 연결할 수 있는가?
- ETA와 Due Date, Risk와 Issue를 구분할 수 있는가?
- Lead Time과 Cycle Time의 시작점 차이를 설명할 수 있는가?
- 업무 계층과 Sprint·Release 같은 시간 단위를 구분할 수 있는가?

## What I learned

계획은 큰 목표를 작은 작업으로 쪼개는 것과 작업 사이의 관계를 연결하는 일을 함께 포함한다. 작업 크기, 시간 단위, 예상 완료일, 합의된 마감일은 서로 다른 정보다.

## Questions I can now ask

- 이 작업의 선행 조건과 완료 기준은 무엇인가?
- 어떤 작업이 늦어지면 전체 일정이 밀리는가?
- 현재 Risk와 이미 발생한 Issue는 각각 무엇인가?
- 이번 Sprint 완료와 사용자 Release는 같은 시점인가?

---

출처: [Notion — 기본 용어 정리](https://app.notion.com/p/sangununa/3dc1874ed657807a9342ef04cdf4968a), 원문 5·13·14절. 학습 목표·점검 질문과 조직별 차이 주석은 정리 과정에서 추가했습니다.
