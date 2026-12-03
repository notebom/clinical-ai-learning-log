# Practice 01. 데이터 분포와 Train/Test Split

> 노트북 섹션 1–2. 평균·분산·표준편차를 직접 계산하고, 불균형 이진 분류 데이터를 만들어 학습/테스트로 나눕니다.

← [Practice README](00-README.md) | 다음: [Practice 02. 로지스틱 회귀 평가](02-logistic-regression-evaluation.md) →

📖 이론: [01. Data, Probability, and Validation](../01-data-probability-and-validation.md) (Data Distribution, Train/Test Split and Data Leakage)

---

## 1. 데이터 분포 이해하기: 평균, 분산, 표준편차

통계의 출발점은 **데이터가 어떻게 퍼져 있는지** 아는 것입니다. `numpy`로 환자 5명씩 두 그룹의 혈당 수치를 비교합니다.

```python
import numpy as np

# 예시 데이터: 환자 5명의 혈당 수치
blood_sugar_a = np.array([118, 119, 120, 121, 122])
blood_sugar_b = np.array([60, 90, 120, 150, 180])

print("--- 그룹 A 혈당 수치 ---")
print(f"데이터: {blood_sugar_a}")
print(f"평균: {np.mean(blood_sugar_a):.2f}")
print(f"분산: {np.var(blood_sugar_a):.2f}")
print(f"표준편차: {np.std(blood_sugar_a):.2f}")

print("\n--- 그룹 B 혈당 수치 ---")
print(f"데이터: {blood_sugar_b}")
print(f"평균: {np.mean(blood_sugar_b):.2f}")
print(f"분산: {np.var(blood_sugar_b):.2f}")
print(f"표준편차: {np.std(blood_sugar_b):.2f}")
```

**실행 결과**

| 그룹 | 데이터 | 평균 | 분산 | 표준편차 |
|---|---|---:|---:|---:|
| A | 118, 119, 120, 121, 122 | 120.00 | 2.00 | 1.41 |
| B | 60, 90, 120, 150, 180 | 120.00 | 1800.00 | 42.43 |

**해석**

- 두 그룹 모두 평균은 120으로 같지만 퍼짐 정도는 완전히 다릅니다. A는 모두 비슷한 값에 모여 있고, B에는 저혈당(60)과 고혈당(180) 환자가 섞여 있습니다.
- **평균만 보고 판단하면 위험합니다.** 분산·표준편차를 함께 봐야 데이터의 실제 모습이 보입니다.
- 표준편차는 분산의 제곱근이라 원래 단위(mg/dL)로 읽을 수 있습니다. "평균에서 대략 ±42 정도 벌어져 있다"처럼 말할 수 있습니다.

> [!note] `np.var` / `np.std`는 모분산 기준
> numpy는 기본값이 `ddof=0`이라 n으로 나눕니다. 표본분산(n−1로 나눔)이 필요하면 `np.var(x, ddof=1)`을 씁니다. pandas의 `.var()`는 기본이 n−1이라 같은 데이터라도 값이 다르게 나올 수 있습니다.

---

## 2. 평가 지표 실습 준비: 가상 데이터 생성과 Train/Test Split

이후 실습에 쓸 **불균형 이진 분류 데이터**를 `sklearn`으로 만들고, 80:20으로 나눕니다.

```python
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split

# 가상 데이터셋 생성
X, y = make_classification(n_samples=1000, n_features=20, n_informative=10, n_redundant=5,
                           n_classes=2, weights=[0.9, 0.1], random_state=42)

print(f"전체 데이터셋 X 형태: {X.shape}")
print(f"전체 데이터셋 y 형태: {y.shape}")
print(f"원본 데이터셋의 클래스 0 비율: {(y == 0).sum() / len(y):.2f}")
print(f"원본 데이터셋의 클래스 1 비율: {(y == 1).sum() / len(y):.2f}")

# Train/Test Set 분할 (80% 학습, 20% 테스트)
# stratify=y: 클래스 비율을 유지하며 분할 (불균형 데이터에 중요)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)
```

**`make_classification` 주요 인자**

| 인자 | 값 | 의미 |
|---|---|---|
| `n_samples` | 1000 | 샘플(환자) 수 |
| `n_features` | 20 | 입력 변수 수 |
| `n_informative` | 10 | 실제로 예측에 도움이 되는 변수 수 |
| `n_redundant` | 5 | 다른 변수의 선형 조합으로 만든 중복 변수 수 |
| `n_classes` | 2 | 이진 분류 (0 = 음성, 1 = 양성) |
| `weights` | [0.9, 0.1] | 클래스 비율을 90:10으로 불균형하게 설정 |
| `random_state` | 42 | 누가 실행해도 같은 결과가 나오도록 고정하는 시드 |

**실행 결과**

| 데이터 | 형태 (행, 열) | 클래스 0 비율 | 클래스 1 비율 |
|---|---|---:|---:|
| 전체 `X`, `y` | (1000, 20), (1000,) | 0.89 | 0.11 |
| 학습 `X_train` | (800, 20) | 0.89 | 0.11 |
| 테스트 `X_test` | (200, 20) | 0.89 | 0.11 |

**해석**

- 양성(클래스 1)이 약 11%뿐인 **불균형 데이터**입니다. 희귀 질환, 패혈증 발생처럼 실제 의료 데이터와 비슷한 상황입니다.
- 지정한 비율은 10%인데 0.11이 나온 것은 `make_classification`이 라벨 일부를 무작위로 뒤집는 노이즈(`flip_y`, 기본 1%)를 섞기 때문입니다.
- `stratify=y` 덕분에 학습·테스트 세트 모두 원본과 같은 0.89 : 0.11 비율을 유지했습니다. 지정하지 않으면 테스트 세트의 양성 수가 우연히 너무 적거나 많아져 평가가 흔들릴 수 있습니다.
- 테스트 세트의 실제 양성은 **22명**입니다(이후 혼동 행렬의 FN + TP). 다음 실습은 모델이 이 22명을 얼마나 찾아내는지 봅니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 학습/테스트를 나눌 때 클래스 비율을 유지했나요? (`stratify`)
> - 테스트 세트의 양성 샘플은 몇 개인가요? 너무 적으면 지표가 크게 흔들립니다.
> - 전처리(스케일링 등)는 분할 **이후** 학습 세트 기준으로만 했나요? (Data Leakage)
