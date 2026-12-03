# Statistics for AI — Practice

`03_statistics_for_ai_practice.ipynb` 실습 노트북을 정리한 문서입니다. 상위 폴더의 이론 문서와 짝을 이루며, 같은 가상 데이터로 **모델 학습 → 평가 지표 계산 → 모델 비교 → 해석**까지 직접 따라가 봅니다.

## 실습 흐름

```mermaid
flowchart LR
    A[01 데이터 분포<br/>Train/Test Split] --> B[02 로지스틱 회귀<br/>혼동 행렬 · AUROC · Calibration]
    B --> C[03 Decision Tree<br/>Random Forest 비교]
    C --> D[04 지표 간 관계<br/>p-value · 인과 추론]
```

## Contents

| # | 문서 | 노트북 섹션 | 짝이 되는 이론 문서 |
|---|---|---|---|
| 01 | [데이터 분포와 Train/Test Split](01-distribution-and-split.md) | 1–2 | [01. Data, Probability, and Validation](../01-data-probability-and-validation.md) |
| 02 | [로지스틱 회귀 모델 평가](02-logistic-regression-evaluation.md) | 3–5 | [02. Classification Metrics](../02-classification-metrics.md) · [03. Discrimination and Calibration](../03-discrimination-and-calibration.md) |
| 03 | [의사 결정 나무와 랜덤 포레스트](03-decision-tree-and-random-forest.md) | 6-1 ~ 6-3 | [04. Modeling, Interpretation, and Review](../04-modeling-interpretation-and-review.md) |
| 04 | [지표 간 관계와 추가 개념](04-metric-relationships-and-beyond.md) | 6-4, 7 | [04. Modeling, Interpretation, and Review](../04-modeling-interpretation-and-review.md) |

## 실습 결과 한눈에 보기

테스트 세트 200명 (실제 양성 22명, 양성 비율 0.11), 임계값 0.5 기준입니다.

| 모델 | 정확도 | 민감도 | 특이도 | PPV | NPV | AUROC | AUPRC |
|---|---:|---:|---:|---:|---:|---:|---:|
| 로지스틱 회귀 | 0.900 | 0.182 | 0.989 | 0.667 | 0.907 | 0.88 | 0.55 |
| 의사 결정 나무 | 0.915 | 0.500 | 0.966 | 0.647 | 0.940 | 0.73 | 0.60 |
| 랜덤 포레스트 | 0.910 | 0.182 | 1.000 | 1.000 | 0.908 | 0.94 | 0.81 |

## 사용 라이브러리

`numpy` · `pandas` · `scikit-learn` (`make_classification`, `train_test_split`, `LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`, `metrics`, `calibration`) · `matplotlib`

그래프 이미지는 `images/` 폴더에 있습니다.

[Statistics for AI로 돌아가기](../00-README.md)
