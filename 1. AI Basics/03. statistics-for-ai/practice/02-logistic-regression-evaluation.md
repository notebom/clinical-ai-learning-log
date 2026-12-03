# Practice 02. 로지스틱 회귀 모델 평가

> 노트북 섹션 3–5. 로지스틱 회귀 모델 하나를 학습시키고 혼동 행렬 → AUROC/AUPRC → Calibration 순서로 평가합니다.

← [Practice 01. 데이터 분포와 Split](01-distribution-and-split.md) | 다음: [Practice 03. 트리 모델 비교](03-decision-tree-and-random-forest.md) →

📖 이론: [02. Classification Metrics](../02-classification-metrics.md) · [03. Discrimination and Calibration](../03-discrimination-and-calibration.md)

---

## 평가 흐름

```mermaid
flowchart LR
    A[모델 학습<br/>fit] --> B[예측<br/>y_pred · y_proba]
    B --> C[혼동 행렬<br/>민감도·특이도·PPV·NPV]
    B --> D[ROC · PR 곡선<br/>AUROC · AUPRC]
    B --> E[Calibration Plot<br/>확률 신뢰도]
```

- `y_pred`: 임계값 0.5 기준으로 자른 **0/1 예측** → 혼동 행렬에 사용
- `y_proba`: 양성일 **확률(0~1)** → 임계값 전체를 보는 AUROC/AUPRC, Calibration에 사용

---

## 3. 혼동 행렬과 민감도·특이도·PPV·NPV

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix
import pandas as pd

# 로지스틱 회귀 모델 학습
model = LogisticRegression(random_state=42, solver='liblinear')
model.fit(X_train, y_train)

# 테스트 데이터에 대한 예측
y_pred = model.predict(X_test)
y_proba = model.predict_proba(X_test)[:, 1] # 양성 클래스에 대한 예측 확률

# 혼동 행렬 계산
cm = confusion_matrix(y_test, y_pred)
cm_df = pd.DataFrame(cm,
                     index=['실제 음성 (0)', '실제 양성 (1)'],
                     columns=['예측 음성 (0)', '예측 양성 (1)'])
display(cm_df)

# 혼동 행렬 요소 추출
TN = cm[0, 0]
FP = cm[0, 1]
FN = cm[1, 0]
TP = cm[1, 1]

# 지표 계산
accuracy = (TP + TN) / (TP + TN + FP + FN)
sensitivity = TP / (TP + FN) if (TP + FN) > 0 else 0 # 민감도 (Recall)
specificity = TN / (TN + FP) if (TN + FP) > 0 else 0 # 특이도
ppv = TP / (TP + FP) if (TP + FP) > 0 else 0 # 양성예측도 (Precision)
npv = TN / (TN + FN) if (TN + FN) > 0 else 0 # 음성예측도
```

> [!note] sklearn 혼동 행렬의 배치
> `confusion_matrix`는 **행 = 실제, 열 = 예측**입니다. 그래서 `cm[0,0]=TN`, `cm[0,1]=FP`, `cm[1,0]=FN`, `cm[1,1]=TP`입니다. 이론 문서의 표는 행·열이 반대(행 = 예측)이니 위치가 아니라 축 이름으로 읽으세요.

**실행 결과: 혼동 행렬**

|  | 예측 음성 (0) | 예측 양성 (1) |
|---|---:|---:|
| **실제 음성 (0)** | TN = 176 | FP = 2 |
| **실제 양성 (1)** | FN = 18 | TP = 4 |

**실행 결과: 지표**

| 지표 | 공식 | 값 | 의미 |
|---|---|---:|---|
| 정확도 (Accuracy) | (TP+TN) / 전체 | **0.900** | 전체 중 맞힌 비율 |
| 민감도 (Sensitivity / Recall) | TP / (TP+FN) | **0.182** | 실제 환자 중 찾아낸 비율 — 질병을 놓치지 않는 능력 |
| 특이도 (Specificity) | TN / (TN+FP) | **0.989** | 실제 정상 중 정상으로 판단한 비율 |
| 양성예측도 (PPV / Precision) | TP / (TP+FP) | **0.667** | 양성 예측 중 실제 양성 비율 — 양성 알림을 얼마나 믿을 수 있나 |
| 음성예측도 (NPV) | TN / (TN+FN) | **0.907** | 음성 예측 중 실제 음성 비율 |

**해석**

- 정확도 90%는 좋아 보이지만, **실제 환자 22명 중 4명만 찾았습니다(민감도 18%).** 18명을 놓쳤습니다.
- "전부 음성"이라고만 해도 정확도는 89%(178/200)입니다. 이 모델은 그보다 겨우 1%p 나을 뿐입니다. 불균형 데이터에서 **정확도의 함정**이 그대로 드러납니다.
- 특이도(98.9%)가 높고 FP가 2명뿐인 것은 모델이 양성 판정에 매우 보수적이기 때문입니다. 임계값 0.5는 양성이 11%인 데이터에서 너무 높은 기준일 수 있습니다.
- 의료 현장이라면 FN 18명(놓친 환자)의 비용이 FP 2명(불필요한 추가 검사)보다 훨씬 클 가능성이 큽니다. 임계값을 낮춰 민감도를 올리는 것을 검토해야 합니다.

---

## 4. AUROC와 AUPRC

임계값 하나가 아니라 **모든 임계값**에서의 성능을 곡선으로 그리고 면적을 계산합니다.

```python
from sklearn.metrics import roc_curve, auc, precision_recall_curve
import matplotlib.pyplot as plt

# 1. ROC Curve 및 AUROC
fpr, tpr, thresholds = roc_curve(y_test, y_proba)
roc_auc = auc(fpr, tpr)

# 2. Precision-Recall Curve 및 AUPRC
precision, recall, _ = precision_recall_curve(y_test, y_proba)
pr_auc = auc(recall, precision)

# 불균형 데이터의 경우 baseline (양성 클래스 비율) 표시
positive_ratio = (y_test == 1).sum() / len(y_test)
# (그래프 그리기 코드는 노트북 참고: plt.subplot(1, 2, 1) ROC, plt.subplot(1, 2, 2) PR)
```

**실행 결과**

![로지스틱 회귀 ROC / PR 곡선](images/lr-roc-pr.png)

| 지표 | 값 | 기준선 (무작위 수준) |
|---|---:|---:|
| AUROC | **0.88** | 0.50 |
| AUPRC | **0.55** | 0.11 (양성 비율) |

| 곡선 | x축 | y축 | 무엇을 보나 |
|---|---|---|---|
| ROC | FPR (1 − 특이도) | TPR (민감도) | 양성과 음성을 얼마나 잘 **구분**하는가 (Discrimination) |
| PR | Recall (민감도) | Precision (PPV) | 양성을 찾을수록 양성 예측의 **신뢰도**가 어떻게 떨어지는가 |

**해석**

- AUROC 0.88은 꽤 좋은 구분 능력입니다. 임의의 환자 1명과 정상인 1명을 골랐을 때, 환자에게 더 높은 점수를 줄 확률이 약 88%라는 뜻입니다.
- 그런데 임계값 0.5에서의 민감도는 0.18이었습니다. **AUROC가 높아도 특정 임계값의 민감도는 낮을 수 있습니다.** 순위는 잘 매기지만, 0.5라는 기준선 위로 올라오는 환자가 적은 것입니다.
- AUPRC 0.55는 기준선 0.11의 5배 수준이지만, ROC 곡선만큼 좋아 보이지는 않습니다. PR 곡선을 보면 Recall을 0.7 이상으로 올리면 Precision이 0.25 안팎으로 급락합니다. 환자의 70%를 잡으려면 양성 알림 4건 중 3건은 오탐을 감수해야 한다는 뜻입니다.
- **불균형 데이터에서는 AUROC와 AUPRC를 함께 봐야 합니다.** AUPRC는 반드시 기준선(양성 비율)과 비교해서 읽습니다.

---

## 5. Calibration (확률 보정)

분류를 잘하는 것과 별개로, 모델이 말하는 **확률값이 실제 발생 비율과 맞는지** 봅니다. "위험도 80%"라고 한 환자들 중 실제로 80%가 양성이어야 잘 보정된 모델입니다.

```python
from sklearn.calibration import calibration_curve

# n_bins: 예측 확률을 나눌 구간 수
fraction_of_positives, mean_predicted_value = calibration_curve(y_test, y_proba, n_bins=10)

plt.figure(figsize=(8, 6))
plt.plot([0, 1], [0, 1], 'k:', label='Perfectly calibrated') # 완벽한 보정 라인
plt.plot(mean_predicted_value, fraction_of_positives, 's-', label=model.__class__.__name__)
plt.xlabel('Mean predicted value')
plt.ylabel('Fraction of positives')
plt.title('Calibration Plot (Reliability Curve)')
plt.legend(loc='lower right')
plt.grid(True)
plt.show()
```

**실행 결과**

![로지스틱 회귀 Calibration Plot](images/lr-calibration.png)

**읽는 법**

| 위치 | 의미 | 예시 |
|---|---|---|
| 점선 위 | 모델이 위험을 **과소평가** | 예측 0.4인데 실제 0.75 |
| 점선 위에 겹침 | 잘 보정됨 | 예측 0.3 ≈ 실제 0.3 |
| 점선 아래 | 모델이 위험을 **과대평가** | 예측 0.8인데 실제 0.6 |

**해석**

- 낮은 확률 구간(0~0.35)에서는 점선에 가깝게 붙어 있어 비교적 잘 보정되어 있습니다.
- 0.45~0.8 구간에서는 점선보다 위에 있습니다. 모델이 "45~80%"라고 한 구간에서 실제 양성 비율은 60~100%였습니다. 즉 **높은 위험군의 위험을 과소평가**하는 경향이 있고, 이것이 임계값 0.5에서 양성 판정이 적게 나온 이유와도 연결됩니다.
- 다만 테스트 세트의 양성이 22명뿐이라 높은 확률 구간에는 샘플이 몇 개 없습니다. 꺾은선이 들쭉날쭉한 것은 표본이 적은 탓도 크니, 구간별 샘플 수를 함께 확인해야 합니다.
- 의료 AI처럼 **확률값 자체가 의사결정에 쓰일 때** Calibration은 매우 중요합니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 임계값 0.5는 어떻게 정했나요? 민감도 목표에 맞춰 조정했나요?
> - AUPRC를 양성 비율 기준선과 비교하면 몇 배인가요?
> - Calibration Plot의 각 구간에 샘플이 몇 개씩 있나요?
