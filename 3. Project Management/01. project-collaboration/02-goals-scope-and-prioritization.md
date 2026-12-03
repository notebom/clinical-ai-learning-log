# 02. 목표·범위·우선순위

> 성공 기준을 수치로 정하고, 이번에 할 일과 하지 않을 일을 구분한 뒤, 처리 순서에 합의합니다.

← [01. 제품 기획과 검증](01-product-planning-and-validation.md) | [README](0.%20README.md) | 다음: [03. 업무 계층과 프로젝트 계획](03-work-breakdown-and-project-planning.md) →

---

## Learning Goal

목표와 지표, 요구사항과 완료 기준, 심각도와 우선순위를 구분해 프로젝트 범위를 설명한다.

## 1. 목표와 성과 관리

| 용어 | 의미 |
|---|---|
| Vision | 제품이나 조직이 장기적으로 만들고자 하는 미래 |
| Goal | 달성하고자 하는 목표 |
| Objective | 정성적이고 방향성을 가진 목표 |
| KPI | Key Performance Indicator, 핵심 성과 지표 |
| OKR | Objective and Key Results, 목표와 측정 가능한 핵심 결과 |
| North Star Metric | 제품이 고객에게 제공하는 핵심 가치를 대표하는 최상위 지표 |
| Metric | 측정 가능한 수치 |
| Baseline | 개선 전 비교 기준값 |
| Target | 달성하려는 목표 수치 |
| Conversion Rate | 특정 행동까지 완료한 사용자의 비율 |
| Retention | 일정 기간 후에도 계속 사용하는 사용자 비율 |
| Churn | 고객이나 사용자가 이탈하는 비율 |
| Funnel | 유입부터 구매·전환까지 단계별 사용자 흐름 |
| A/B Test | 두 가지 안을 나누어 제공하고 성과를 비교하는 실험 |
| Guardrail Metric | 특정 지표를 개선하는 과정에서 악화되면 안 되는 보호 지표 |

> [!example] 목표를 측정 가능한 문장으로 바꾸기
> “가입률을 높인다”는 모호합니다. 원문 예시인 “회원가입 완료율을 42%에서 50%로 높인다”에는 Baseline과 Target이 있습니다. 여기에 **달성 기간**까지 명시해야 관리할 수 있습니다.

## 2. 범위와 요구사항

| 용어 | 의미 |
|---|---|
| Scope | 프로젝트에서 수행하기로 합의한 범위 |
| In Scope | 이번 프로젝트에 포함되는 항목 |
| Out of Scope | 이번에는 하지 않기로 명시한 항목 |
| Requirement | 제품이나 시스템이 충족해야 하는 요구사항 |
| Functional Requirement | 검색·결제처럼 시스템이 제공해야 하는 기능 |
| Non-functional Requirement | 성능·보안·접근성·안정성 등의 품질 요구사항 |
| Business Rule | 할인 조건·가입 제한 등 업무상 적용되는 규칙 |
| Policy | 서비스 운영과 의사결정에 적용되는 정책 |
| Constraint | 예산·일정·기술·법률 등 반드시 지켜야 하는 제약 |
| Assumption | 사실이라고 가정하고 계획을 세운 조건 |
| Acceptance Criteria | 요구사항이 완료됐다고 판단하는 구체적인 인수 기준 |
| Edge Case | 일반적이지 않지만 발생할 수 있는 경계 상황 |
| Happy Path | 오류 없이 사용자가 의도대로 진행하는 대표 흐름 |
| Scope Creep | 합의 없이 프로젝트 범위가 계속 늘어나는 현상 |
| Change Request | 일정·범위·비용 등의 공식 변경 요청 |

### 좋은 요구사항에 포함할 것

- 왜 필요한가?
- 누가 사용하는가?
- 어떤 동작을 해야 하는가?
- 예외 상황은 무엇인가?
- 완료 여부를 어떻게 확인하는가?
- 성공을 어떤 지표로 판단하는가?

## 3. 우선순위

| 용어 | 일반적인 의미 |
|---|---|
| P0 | 즉시 대응이 필요한 최상위 우선순위 |
| P1 | 매우 중요하며 빠른 처리가 필요한 항목 |
| P2 | 중요하지만 일정 조정이 가능한 항목 |
| P3 | 낮은 우선순위의 개선 또는 편의 기능 |
| Must Have | 없으면 출시나 목표 달성이 불가능 |
| Should Have | 중요하지만 불가피하면 다음 단계로 미룰 수 있음 |
| Could Have | 여유가 있을 때 수행 |
| Won’t Have | 이번 범위에서는 하지 않기로 합의 |

> [!note] 팀의 기준 확인하기
> P0~P3는 원문에 제시된 일반적인 예시입니다. 실제 대응 기한과 등급 판정은 팀에서 합의한 기준을 확인합니다.

### Priority와 Severity

| 구분 | 질문 |
|---|---|
| Severity — 심각도 | 장애나 결함이 얼마나 심각한가? |
| Priority — 우선순위 | 얼마나 빨리 처리해야 하는가? |

작은 오타는 심각도가 낮아도 광고 캠페인의 메인 문구라면 우선순위가 높을 수 있습니다.

### 우선순위 판단 방법

| 방법 | 기준 |
|---|---|
| MoSCoW | Must, Should, Could, Won’t |
| RICE | Reach × Impact × Confidence ÷ Effort |
| ICE | Impact × Confidence × Ease |
| Impact–Effort Matrix | 효과와 작업량을 기준으로 분류 |

## 관련 작성 가이드

[PRD 작성 가이드 — 목표·비목표·성공 지표](../02.%20project-documents/04-prd-product-requirements.md)

## Technical Literacy Check

- Baseline·Target·기간을 포함해 목표를 표현할 수 있는가?
- 기능 요구사항과 비기능 요구사항을 구분할 수 있는가?
- Priority가 높지만 Severity가 낮은 사례를 설명할 수 있는가?
- Out of Scope와 Won’t Have를 명시하는 이유를 설명할 수 있는가?

## What I learned

프로젝트를 관리하려면 목표를 측정 가능한 지표로 표현하고, 범위·예외·완료 조건을 명확히 해야 한다. 우선순위는 단순한 중요도 표시가 아니라 처리 순서에 대한 합의다.

## Questions I can now ask

- 이번 목표의 기준값·목표값·측정 기간은 무엇인가?
- 개선 중 악화되면 안 되는 Guardrail Metric은 무엇인가?
- 추가 요구사항을 반영하면 일정과 범위는 어떻게 바뀌는가?
- 이 항목을 P0 또는 P1로 판단한 근거는 무엇인가?

---

출처: [Notion — 기본 용어 정리](https://app.notion.com/p/sangununa/3dc1874ed657807a9342ef04cdf4968a), 원문 2~4절. 학습 목표·점검 질문과 일부 주석은 정리 과정에서 추가했습니다.
