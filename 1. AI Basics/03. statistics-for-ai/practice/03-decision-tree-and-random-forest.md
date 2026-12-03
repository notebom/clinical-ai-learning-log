# Practice 03. 의사 결정 나무와 랜덤 포레스트

> 노트북 섹션 6-1 ~ 6-3. 같은 데이터에 다른 분류 모델 두 개를 학습시키고, Practice 02와 똑같은 지표로 비교합니다.

← [Practice 02. 로지스틱 회귀 평가](02-logistic-regression-evaluation.md) | 다음: [Practice 04. 지표 해석과 추가 개념](04-metric-relationships-and-beyond.md) →

📖 이론: [04. Modeling, Interpretation, and Review](../04-modeling-interpretation-and-review.md) (Decision Tree and Random Forest)

---

모델이 바뀌어도 평가 방법은 같습니다. 각 모델에서 `y_pred`(0/1 예측)와 `y_proba`(양성 확률)만 뽑으면, 혼동 행렬·AUROC·AUPRC·Calibration 코드를 그대로 다시 쓸 수 있습니다.

## 세 모델 한눈에 비교

| 지표 | 로지스틱 회귀 | 의사 결정 나무 | 랜덤 포레스트 |
|---|---:|---:|---:|
| TP / FN (실제 양성 22명) | 4 / 18 | **11 / 11** | 4 / 18 |
| FP / TN (실제 음성 178명) | 2 / 176 | 6 / 172 | **0 / 178** |
| 정확도 | 0.900 | **0.915** | 0.910 |
| 민감도 (Recall) | 0.182 | **0.500** | 0.182 |
| 특이도 | 0.989 | 0.966 | **1.000** |
| PPV (Precision) | 0.667 | 0.647 | **1.000** |
| NPV | 0.907 | **0.940** | 0.908 |
| AUROC | 0.88 | 0.73 | **0.94** |
| AUPRC | 0.55 | 0.60* | **0.81** |

<small>* 임계값 0.5 기준. 굵은 글씨는 각 행의 최고값. Decision Tree의 AUPRC는 아래 주의 참고.</small>

**한 줄 요약**

- **의사 결정 나무**: 임계값 0.5에서 환자를 가장 많이 찾지만(민감도 0.50), 순위를 매기는 능력(AUROC 0.73)은 가장 약합니다.
- **랜덤 포레스트**: 구분 능력(AUROC 0.94, AUPRC 0.81)은 가장 뛰어나지만, 임계값 0.5에서는 로지스틱 회귀와 똑같이 22명 중 4명만 찾습니다.
- 어떤 모델이 "제일 좋다"는 **어떤 지표를, 어떤 임계값에서 보느냐**에 따라 달라집니다.

---

## 6-1. 의사 결정 나무 (Decision Tree)

데이터를 "feature_x ≤ 값?" 같은 질문으로 계속 나눠 가며 분류 규칙을 **나무 모양**으로 만드는 모델입니다. 직관적이고 해석하기 쉽습니다.

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

# 의사 결정 나무 모델 학습
dt_model = DecisionTreeClassifier(random_state=42)
dt_model.fit(X_train, y_train)

# 테스트 데이터에 대한 예측
dt_y_pred = dt_model.predict(X_test)
dt_y_proba = dt_model.predict_proba(X_test)[:, 1]

# 정확도 평가
dt_accuracy = accuracy_score(y_test, dt_y_pred)
print(f"Decision Tree 모델 정확도: {dt_accuracy:.3f}")  # 0.915
```

> [!example]- 상세 지표 · ROC/PR · Calibration 코드 (펼치기)
> Practice 02 코드에서 변수 이름만 `dt_` 접두사로 바꾼 것입니다.
> ```python
> dt_cm = confusion_matrix(y_test, dt_y_pred)
> DT_TN, DT_FP, DT_FN, DT_TP = dt_cm[0, 0], dt_cm[0, 1], dt_cm[1, 0], dt_cm[1, 1]
> dt_sensitivity = DT_TP / (DT_TP + DT_FN)
> dt_specificity = DT_TN / (DT_TN + DT_FP)
> dt_ppv = DT_TP / (DT_TP + DT_FP)
> dt_npv = DT_TN / (DT_TN + DT_FN)
>
> dt_fpr, dt_tpr, _ = roc_curve(y_test, dt_y_proba)
> dt_roc_auc = auc(dt_fpr, dt_tpr)
> dt_precision, dt_recall, _ = precision_recall_curve(y_test, dt_y_proba)
> dt_pr_auc = auc(dt_recall, dt_precision)
>
> dt_fraction_of_positives, dt_mean_predicted_value = calibration_curve(y_test, dt_y_proba, n_bins=10)
> ```

**혼동 행렬**

|  | 예측 음성 (0) | 예측 양성 (1) |
|---|---:|---:|
| **실제 음성 (0)** | 172 | 6 |
| **실제 양성 (1)** | 11 | 11 |

**ROC / PR 곡선** — AUROC 0.73, AUPRC 0.60

![Decision Tree ROC / PR 곡선](images/dt-roc-pr.png)

**Calibration Plot**

![Decision Tree Calibration Plot](images/dt-calibration.png)

**해석**

- ROC·PR 곡선이 매끄럽지 않고 **꺾인 직선 하나**입니다. 깊이 제한 없이 끝까지 자란 나무는 각 잎(leaf)에 한 클래스만 남기 때문에 `predict_proba`가 거의 **0 아니면 1**만 내놓습니다. 임계값을 바꿔도 결과가 거의 바뀌지 않으니 곡선에 꺾이는 점이 하나뿐입니다.
- 같은 이유로 Calibration Plot에도 점이 두 개(0과 1)뿐입니다. "확률 100%"라고 한 환자 중 실제 양성은 약 65%에 불과해, **확신 과잉(overconfident)** 상태입니다. 이런 확률값은 위험도 점수로 그대로 쓰기 어렵습니다.

> [!warning] Decision Tree의 AUPRC 0.60은 과대평가일 수 있어요
> 노트북은 `auc(recall, precision)`으로 PR 곡선 아래 면적을 구하는데, 이 방식은 점과 점을 **직선으로 이어** 면적을 계산합니다. 점이 몇 개 없는 Decision Tree에서는 이 직선 보간이 면적을 부풀립니다. 실무에서는 `sklearn.metrics.average_precision_score(y_test, y_proba)`를 더 많이 씁니다. 그래서 "AUPRC가 로지스틱 회귀(0.55)보다 높다"고 결론 내리기는 어렵습니다.

---

## 6-2. 랜덤 포레스트 (Random Forest)

데이터와 변수를 조금씩 다르게 뽑아 **나무 여러 그루**(기본 100그루)를 만들고, 그 투표 결과를 합치는 **앙상블** 모델입니다. 나무 한 그루보다 정확하고 안정적입니다.

```python
from sklearn.ensemble import RandomForestClassifier

# 랜덤 포레스트 모델 학습
rf_model = RandomForestClassifier(random_state=42)
rf_model.fit(X_train, y_train)

# 테스트 데이터에 대한 예측
rf_y_pred = rf_model.predict(X_test)
rf_y_proba = rf_model.predict_proba(X_test)[:, 1]

# 정확도 평가
rf_accuracy = accuracy_score(y_test, rf_y_pred)
print(f"Random Forest 모델 정확도: {rf_accuracy:.3f}")  # 0.910
```

평가 코드는 Decision Tree와 같고 접두사만 `rf_`입니다.

**혼동 행렬**

|  | 예측 음성 (0) | 예측 양성 (1) |
|---|---:|---:|
| **실제 음성 (0)** | 178 | 0 |
| **실제 양성 (1)** | 18 | 4 |

**ROC / PR 곡선** — AUROC 0.94, AUPRC 0.81

![Random Forest ROC / PR 곡선](images/rf-roc-pr.png)

**Calibration Plot**

![Random Forest Calibration Plot](images/rf-calibration.png)

**해석**

- 특이도·PPV가 1.000입니다. 양성이라고 한 4명은 **모두 진짜 환자**였습니다. 대신 나머지 18명은 놓쳤습니다.
- 그런데 AUROC는 세 모델 중 가장 높은 0.94입니다. PR 곡선을 보면 Recall 약 0.55까지 Precision이 1.0을 유지합니다. 즉 **임계값만 낮추면** 오탐 없이 환자의 절반 이상을 찾을 수 있는 모델입니다.
- Calibration Plot이 점선보다 크게 **위**에 있습니다. 모델이 0.45~0.65라고 한 구간이 실제로는 100% 양성이었습니다. 랜덤 포레스트는 여러 나무의 투표를 평균 내기 때문에 확률이 0이나 1까지 잘 가지 않고 **가운데로 몰리는** 경향이 있습니다. 그래서 양성 환자의 확률이 0.5를 잘 넘지 못하고, 임계값 0.5에서 민감도가 낮게 나온 것입니다.
- 정리하면 이 모델은 **순위는 잘 매기지만 확률값이 보정되지 않은** 상태입니다. 임계값 조정이나 Recalibration(`CalibratedClassifierCV` 등)을 검토할 만합니다.

---

## 6-3. 의사 결정 나무 시각화

의사 결정 나무는 학습된 규칙을 그림으로 직접 볼 수 있다는 것이 큰 장점입니다.

```python
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt

plt.figure(figsize=(20, 10)) # 그림 크기 설정
plot_tree(dt_model, filled=True, feature_names=[f'feature_{i}' for i in range(X.shape[1])], class_names=['0', '1'], rounded=True)
plt.title("Decision Tree Classifier Visualization")
plt.show()
```

![Decision Tree 시각화](images/dt-tree.png)

**읽는 법**

| 노드 안의 항목 | 의미 |
|---|---|
| `feature_k <= 값` | 이 조건이 참이면 왼쪽, 거짓이면 오른쪽 가지로 이동 |
| `gini` | 불순도. 0이면 한 클래스만 남은 상태 |
| `samples` | 이 노드에 도달한 학습 샘플 수 |
| `value` | [클래스 0 수, 클래스 1 수] |
| `class` | 이 노드에서 다수인 클래스 (= 예측값) |
| 색 | 주황 계열 = 클래스 0, 파랑 계열 = 클래스 1. 진할수록 한쪽이 확실함 |

- 맨 위(루트) 노드는 `feature_16 <= -3.596`, `samples = 800`, `value = [714, 86]`입니다. 학습 데이터 800개 전체(음성 714, 양성 86)를 feature_16 하나로 먼저 나눈다는 뜻입니다. 가장 먼저 쓰인 변수가 꼭 가장 중요한 변수라는 보장은 없지만, 첫 분기의 기준이 된 것입니다.
- 깊이 제한(`max_depth`)을 두지 않아 나무가 매우 깊게 자랐습니다. 학습 데이터의 작은 차이까지 외운 **과적합(overfitting)** 신호이고, 앞에서 본 0/1 확률과 낮은 AUROC의 원인이기도 합니다.
- 해석하기 쉽다는 장점도 나무가 이 정도로 커지면 사라집니다. 실무에서는 `max_depth`, `min_samples_leaf` 등으로 크기를 제한합니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 모델 비교 시 같은 테스트 세트, 같은 임계값 기준으로 비교했나요?
> - AUROC가 가장 높은 모델의 임계값은 운영 목적(민감도 목표)에 맞게 조정했나요?
> - 트리 모델의 확률값을 위험도 점수로 쓴다면 Calibration은 확인했나요?
