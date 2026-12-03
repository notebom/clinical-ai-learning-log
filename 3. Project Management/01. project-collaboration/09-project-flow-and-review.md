# 09. 프로젝트 전체 흐름과 복습

> 용어를 따로 외우기보다 시장 이해부터 운영·개선까지 이어지는 의사결정 흐름에 놓고 복습합니다.

← [08. 시장 규모와 사업성](08-market-sizing-and-business.md) | [Project Collaboration README](0.%20README.md)

---

## Learning Goal

프로젝트 전체 흐름에 주요 용어를 배치하고, 회의에서 목표·지표·범위·책임·일정·완료 기준을 확인한다.

## 1. 프로젝트 전체 흐름에서 용어 연결하기

```text
시장 및 고객 분석
TAM · SAM · SOM · VOC · Persona · JTBD
        ↓
문제와 목표 정의
Vision · Objective · KPI · OKR · North Star Metric
        ↓
제품 요구사항 정의
PRD · Scope · User Story · Acceptance Criteria
        ↓
가능성 검증
PoC · Prototype · MVP · Pilot
        ↓
업무 분해
Initiative · Epic · Feature · Story · Task · Subtask
        ↓
일정 계획
Roadmap · WBS · Milestone · Dependency · Release
        ↓
반복 개발
Agile · Sprint · Backlog · Planning · Daily
        ↓
검토와 검증
Code Review · QA · UAT · Regression Test
        ↓
출시와 운영
Deploy · Release · Monitoring · Incident · RCA
        ↓
성과 측정과 개선
Conversion · Retention · KPI · A/B Test
```

위 흐름은 원문의 학습용 개요입니다. 실제 프로젝트에서는 검증 결과에 따라 앞 단계의 목표와 요구사항을 다시 조정할 수 있습니다.

## 2. 실무에서 꼭 확인해야 하는 7가지

| 확인 항목 | 질문 | 관련 문서 |
|---|---|---|
| 목표 | 이 프로젝트가 해결하려는 문제는 무엇인가? | [제품 기획과 검증](01-product-planning-and-validation.md) |
| 지표 | 성공했다고 판단할 수치는 무엇인가? | [목표·범위·우선순위](02-goals-scope-and-prioritization.md) |
| 범위 | In Scope와 Out of Scope는 무엇인가? | [목표·범위·우선순위](02-goals-scope-and-prioritization.md) |
| 우선순위 | P0·P1의 기준은 무엇인가? | [목표·범위·우선순위](02-goals-scope-and-prioritization.md) |
| 책임 | 최종 결정자와 업무별 담당자는 누구인가? | [역할과 커뮤니케이션](04-roles-and-communication.md) |
| 일정 | Milestone과 주요 Dependency는 무엇인가? | [업무 계층과 프로젝트 계획](03-work-breakdown-and-project-planning.md) |
| 완료 | 개발 완료·QA 완료·출시 완료의 기준은 각각 무엇인가? | [Agile·Scrum·Kanban](05-agile-scrum-and-kanban.md), [품질·출시·운영](07-quality-release-and-operations.md) |

## 3. 헷갈리기 쉬운 구분

| 비교 | 구분 기준 |
|---|---|
| PoC / MVP | 기술 가능성 / 실제 사용자 가치 |
| Priority / Severity | 처리 순서와 시급성 / 결함의 심각도 |
| ETA / Due Date | 예상 완료 시점 / 합의된 마감일 |
| Risk / Issue | 발생할 수 있는 문제 / 이미 발생한 문제 |
| Lead Time / Cycle Time | 요청부터 완료 / 작업 시작부터 완료 |
| R / A | 실제 수행 / 최종 책임·승인 |
| Sprint / Release | 반복 개발 주기 / 사용자 공개 |
| Deploy / Release | 환경에 설치 / 사용자에게 공개 |
| DoR / DoD | 시작할 준비 기준 / 완료 기준 |
| Review / Retrospective | 결과물과 피드백 / 협업 방식의 개선 |
| SLA / SLO / SLI | 고객과의 약속 / 내부 목표 / 실제 측정 지표 |

## What I learned

프로젝트 문해력은 모든 약어를 외우는 능력보다 **지금 어떤 결정을 해야 하고, 누가 어떤 근거로 완료를 판단하는지 질문하는 능력**에 가깝다.

## Questions I can now ask

- 지금 프로젝트는 어떤 단계이며 다음 단계로 넘어갈 근거는 무엇인가?
- 목표·요구사항·작업·검증 결과가 서로 연결되어 있는가?
- 아직 결정되지 않은 사항과 이를 해결할 담당자는 누구인가?

---

출처: [Notion — 기본 용어 정리](https://app.notion.com/p/sangununa/3dc1874ed657807a9342ef04cdf4968a), 원문 도입부·19절. 비교표와 복습 질문은 앞 문서의 내용을 바탕으로 재구성했습니다.
