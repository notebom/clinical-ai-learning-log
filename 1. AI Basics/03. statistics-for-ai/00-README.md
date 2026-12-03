# Statistics for AI Literacy

데이터 분포부터 임상 AI 지표, calibration과 모델 검토까지 하나의 평가 흐름으로 이해합니다.

![Statistics for AI Literacy](practice/images/lr-roc-pr.png)

## Contents

1. [Data, Probability, and Validation](./01-data-probability-and-validation.md)
   - 01. Data Distribution · 02. Probability and Conditional Probability · 03. Train/Test Split and Data Leakage
2. [Classification Metrics](./02-classification-metrics.md)
   - 04. Confusion Matrix · 05. Sensitivity and Specificity · 06. PPV, NPV, and Prevalence
3. [Discrimination and Calibration](./03-discrimination-and-calibration.md)
   - 07. AUROC and AUPRC · 08. Calibration
4. [Modeling, Interpretation, and Review](./04-modeling-interpretation-and-review.md)
   - 09. Regression, p-value, and Interpretation · 10. Decision Tree and Random Forest · 11. Summary and Evaluation Checklist

## Practice

[`03_statistics_for_ai_practice.ipynb`](practice/00-README.md) 실습 노트북 정리. 같은 가상 데이터로 로지스틱 회귀 · 의사 결정 나무 · 랜덤 포레스트를 학습하고, 위 이론 문서의 지표들을 직접 계산·비교합니다.

1. [데이터 분포와 Train/Test Split](./practice/01-distribution-and-split.md)
2. [로지스틱 회귀 모델 평가](./practice/02-logistic-regression-evaluation.md) — 혼동 행렬 · AUROC/AUPRC · Calibration
3. [의사 결정 나무와 랜덤 포레스트](./practice/03-decision-tree-and-random-forest.md) — 세 모델 비교
4. [지표 간 관계와 추가 개념](./practice/04-metric-relationships-and-beyond.md) — p-value · 회귀분석 목적 · 인과 추론

## Reading Guide

각 통합 문서는 서로 연관된 기존 장을 한 학습 단위로 묶었습니다. 문서 내부의 구분선과 장 제목을 이용하면 기존 세부 주제를 그대로 찾아볼 수 있습니다.

## 이어서 보기

- [2. AI / 01. Modeling](../../2.%20AI%20Fundamentals/01.%20modeling/0.%20README.md) — 모델 원리(선형 모델, CART, 랜덤 포레스트)와 평가 지표 심화

[전체 프로젝트로 돌아가기](../../README.md) · [Summary and Evaluation Checklist](04-modeling-interpretation-and-review.md#11.%20Summary%20and%20Evaluation%20Checklist)
