# Practice 01. 함수와 선형식

> 노트북 섹션 1–2. AI 모델을 "입력 → 출력" 함수로 보고, 가장 기본 계산인 `y = wx + b`와 그 한계를 확인합니다.

← [Practice README](README.md) | 다음: [Practice 02. 지수·로그, Sigmoid·Softmax](02-exp-log-sigmoid-softmax.md) →

📖 이론: [Functions, Scores, and Probabilities](../01-functions-scores-and-probabilities.md) (01. Functions and Models · 02. Linear Equations, Weight, and Bias)

---

## 준비

```python
import numpy as np
import matplotlib.pyplot as plt
```

| 라이브러리 | 역할 |
|---|---|
| `numpy` (`np`) | 배열·벡터·행렬 계산 |
| `matplotlib.pyplot` (`plt`) | 그래프 그리기 |

---

## 1. 함수: AI 모델은 입력을 출력으로 바꾸는 장치

AI 모델은 본질적으로 **함수**입니다. 입력을 받아 정해진 규칙으로 출력을 만듭니다. 가장 단순한 `f(x) = 2x + 1`로 확인합니다.

```python
def simple_function(x):
    return 2 * x + 1

x_input = 3
y_output = simple_function(x_input)
print(f"입력 x = {x_input}, 함수 f(x) = 2x + 1의 출력 y = {y_output}")

# 여러 입력에 대한 시각화
x_values = np.array([-5, -2, 0, 3, 5])
y_values = simple_function(x_values)
plt.plot(x_values, y_values, marker='o', linestyle='-')
```

**실행 결과**

```text
입력 x = 3, 함수 f(x) = 2x + 1의 출력 y = 7
```

![f(x) = 2x + 1](images/simple-function.png)

- 같은 입력에는 항상 같은 출력이 나옵니다. 학습이 끝난 모델도 마찬가지로, 입력이 같으면 같은 점수를 냅니다.
- `simple_function(x_values)`처럼 **numpy 배열을 통째로 넣으면** 원소 5개가 한 번에 계산됩니다. 이 "한꺼번에 계산"은 [Practice 04](04-vectors-dot-product-and-tensors.md)의 행렬 연산으로 이어집니다.

---

## 2. 선형식: weight와 bias의 기본 구조

모델 내부의 가장 기본 계산은 **`y = wx + b`** 입니다.

| 기호 | 이름 | 역할 |
|---|---|---|
| `x` | 입력 (feature) | 환자의 나이, 혈당 등 |
| `w` | weight (가중치) | 입력이 결과에 얼마나, 어느 방향으로 영향을 주는지 |
| `b` | bias (편향) | 입력과 무관하게 더해지는 기본값 |

입력이 여러 개면 `y = w₁x₁ + w₂x₂ + ... + b`로 늘어나고, 코드에서는 **내적** `np.dot(weights, features)`으로 한 번에 계산합니다.

```python
# 단일 입력
w, x, b = 0.8, 10, 5
y = w * x + b

# 다중 입력: 나이, 혈당, 체온
weights = np.array([0.8, 1.5, 2.0])
features = np.array([60, 120, 37.5])
bias = -10
risk_score = np.dot(weights, features) + bias
```

**실행 결과**

```text
단일 입력 선형식: y = 0.8 * 10 + 5 = 13.0
다중 입력 선형식 (위험 점수): 293.0
```

계산 과정: `0.8×60 + 1.5×120 + 2.0×37.5 − 10 = 48 + 180 + 75 − 10 = 293`

> [!note] 점수 293은 확률이 아니에요
> 선형식의 결과는 어떤 실수든 될 수 있습니다. 이 값을 0~1 확률로 바꾸는 것이 [Practice 02](02-exp-log-sigmoid-softmax.md)의 Sigmoid입니다. 또 혈당(120)처럼 숫자가 큰 변수가 점수를 지배하기 쉬워서, 실무에서는 입력의 단위를 맞추는 **Feature Scaling**을 먼저 합니다.

**w와 b가 바뀌면 직선이 어떻게 변하나**

![y = wx + b 비교](images/linear-wx-b.png)

| 설정 | 변화 |
|---|---|
| `w=0.5` → `w=1.0` | 기울기가 가팔라짐 — 입력의 영향이 커짐 |
| `w=0.5, b=0` → `b=5` | 기울기는 같고 직선이 위로 평행 이동 |
| `w=-0.5` | 기울기 방향이 반대 — 입력이 커질수록 출력이 작아짐 |

학습이란 데이터를 가장 잘 설명하도록 이 **w와 b 값을 조정하는 일**입니다.

---

## 2-1. 선형식의 한계: 비선형 관계

현실 데이터는 직선으로 표현되지 않는 경우가 많습니다. 예를 들어 체온이 일정 수준을 넘으면 위험이 **급격히** 올라갑니다.

```python
def non_linear_risk(temperature):
    if temperature < 37.5:
        return 0.1
    elif temperature < 38.5:
        return 0.2
    else:
        return 0.8 + (temperature - 38.5) * 0.5 # 38.5도 이후 급격한 증가

def linear_risk(temperature, w_temp, b_temp):
    return w_temp * temperature + b_temp

# w=0.2, b=-7.0 으로 직선 근사 시도
```

![선형 vs 비선형 위험도](images/linear-vs-nonlinear.png)

**해석**

- 빨간 선(실제 위험)은 37.5℃, 38.5℃에서 **계단처럼 뛰고**, 이후 가파르게 오릅니다. 파란 점선(선형 근사)은 일정한 기울기로만 올라갑니다.
- 그 결과 **정상 체온 구간(36~38℃)에서는 위험을 과대평가**(0.2~0.6 vs 실제 0.1~0.2)하고, **고열 구간(39℃ 이상)에서는 과소평가**(0.8~1.0 vs 실제 1.05~1.55)합니다.
- 노트북의 직선은 손으로 고른 값(w=0.2, b=−7.0)이지만, 어떤 w·b를 골라도 직선 하나로 이 꺾임을 따라갈 수는 없습니다.
- 그래서 신경망은 선형식 사이에 **활성화 함수(Activation Function)** 같은 비선형 변환을 끼워 넣어 이런 곡선 관계를 학습합니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 이 모델은 선형 모델인가요? 입력과 위험 사이에 임계점 같은 비선형 관계가 있지는 않나요?
> - 입력 변수의 단위·크기를 맞추는 스케일링을 했나요?
