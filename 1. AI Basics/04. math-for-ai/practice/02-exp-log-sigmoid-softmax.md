# Practice 02. 지수·로그, Sigmoid·Softmax

> 노트북 섹션 3–5. 모델의 점수(score)를 확률로 바꾸는 도구들입니다. 지수는 점수를 양수로 만들고 차이를 키우며, 로그는 loss에서 "확신하고 틀린" 예측에 큰 벌점을 줍니다.

← [Practice 01. 함수와 선형식](01-functions-and-linear-equations.md) | 다음: [Practice 03. Loss와 Gradient Descent](03-loss-and-gradient-descent.md) →

📖 이론: [Functions, Scores, and Probabilities](../01-functions-scores-and-probabilities.md) (03. Exponential and Logarithm · 04. Sigmoid and Softmax)

---

## 점수가 확률이 되는 흐름

```mermaid
flowchart LR
    A[선형식 점수<br/>-∞ ~ +∞] --> B{클래스 수}
    B -- 2개 이진 분류 --> C[Sigmoid<br/>0~1 확률 1개]
    B -- 3개 이상 --> D[Softmax<br/>합이 1인 확률분포]
    C --> E[Cross Entropy Loss<br/>-log 정답 확률]
    D --> E
```

---

## 3. 지수와 로그

| 함수 | 성질 | AI에서의 쓰임 |
|---|---|---|
| 지수 `eˣ`, `2ˣ` | 값이 빠르게 커짐, 항상 양수 | Softmax로 점수를 확률처럼 변환 |
| 로그 `log` | 곱셈을 덧셈으로, 0 근처에서 급격히 −∞로 | Cross Entropy loss 계산 |

```python
x_exp = np.arange(0, 5)
y_exp = 2**x_exp            # [1 2 4 8 16]
log_val = np.log2(8)        # 3.0  (2를 3번 곱하면 8)
```

![지수 함수 2^x](images/exponential.png)

x가 1씩 늘 때 값은 2배씩 커집니다. 로그는 그 반대 질문("몇 번 곱해야 이 값이 되나")에 답합니다.

### 로그가 loss에서 하는 일

정답이 클래스 0일 때, 정답 확률 `p`에 대한 Cross Entropy는 **`−log(p)`** 입니다.

```python
def calculate_cross_entropy(predictions, true_label_idx):
    epsilon = 1e-10                       # log(0) = -무한대 방지
    p = predictions[true_label_idx] + epsilon
    return -np.log(p)
```

**실행 결과**

| 정답 클래스에 준 확률 | Cross Entropy Loss |
|---:|---:|
| 0.9 (잘 맞힘) | 0.1054 |
| 0.1 (틀림) | 2.3026 |
| 0.01 (확신하고 틀림) | **4.6052** |

정답 확률이 0.1 → 0.01로 줄었을 뿐인데 loss는 2배가 됩니다. 확률이 0에 가까워질수록 loss는 무한대로 커집니다.

![Log vs No Log loss 비교](images/loss-log-vs-no-log.png)

- 빨간 선 `−log(p)`와 파란 점선 `(1 − p)²`를 비교한 그래프입니다(세로축이 로그 스케일).
- `(1 − p)²`는 아무리 틀려도 최대 1에서 멈춥니다. `−log(p)`는 p가 0에 가까울수록 계속 커져 **"확신하고 틀린" 예측을 강하게 벌합니다.** 모델이 이런 실수를 피하도록 학습시키는 힘이 여기서 나옵니다.

---

## 3-1. 지수 함수가 필요한 이유: 점수를 확률처럼

모델의 raw score는 음수일 수도 있고 합이 1도 아닙니다. 고양이·강아지·토끼 점수 `[2.0, 1.0, 0.1]`로 비교합니다.

```python
raw_scores = np.array([2.0, 1.0, 0.1])
expon_scores = np.exp(raw_scores)

def softmax(x):
    e_x = np.exp(x - np.max(x))   # 오버플로우 방지
    return e_x / e_x.sum(axis=0)
```

**실행 결과**

| 단계 | 고양이 | 강아지 | 토끼 | 합계 |
|---|---:|---:|---:|---:|
| Raw score | 2.0 | 1.0 | 0.1 | 3.10 |
| `exp` 적용 | 7.389 | 2.718 | 1.105 | 11.21 |
| Softmax (합으로 나눔) | **0.659** | 0.242 | 0.099 | **1.00** |

- 점수 비율은 2.0 : 1.0 (2배)이었지만, 확률은 0.659 : 0.242 (약 2.7배)입니다. 지수 함수가 **차이를 증폭**해 가장 높은 점수에 더 큰 비중을 줍니다.
- `x - np.max(x)`는 결과를 바꾸지 않고 `exp`가 너무 커져 계산이 터지는 것(overflow)만 막는 요령입니다.

---

## 4. Sigmoid: 이진 분류 확률 만들기

**`σ(x) = 1 / (1 + e⁻ˣ)`** — 어떤 실수든 0과 1 사이로 압축합니다.

```python
def sigmoid(x):
    return 1 / (1 + np.exp(-x))
```

**실행 결과**

| 입력 점수 | −5 | −3 | −1 | 0 | 1 | 3 | 5 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sigmoid 출력 | 0.0067 | 0.0474 | 0.2689 | **0.5** | 0.7311 | 0.9526 | 0.9933 |

![Sigmoid 함수](images/sigmoid.png)

- 점수 0은 정확히 0.5, 양수는 0.5 이상, 음수는 0.5 미만이 됩니다.
- 점수가 ±5를 넘어가면 출력이 거의 0이나 1에 붙어 변화가 거의 없습니다(**포화, saturation**).
- **필요한 이유**: Sigmoid 없이 선형 점수를 그대로 쓰면 "발생 확률 500%", "−10%" 같은 말이 안 되는 값이 나옵니다. [Practice 01](01-functions-and-linear-equations.md)의 위험 점수 293도 Sigmoid를 거쳐야 확률이 됩니다.

---

## 5. Softmax: 여러 클래스의 확률분포

여러 점수를 받아 **합이 항상 1인 확률분포**로 바꿉니다. 다중 클래스 분류에 씁니다.

### Softmax vs 각 클래스에 독립적인 Sigmoid

```python
raw_scores_multi = np.array([2.0, 1.0, 0.1])
softmax(raw_scores_multi)
sigmoid(raw_scores_multi)
```

| 방법 | 고양이 | 강아지 | 토끼 | 합계 |
|---|---:|---:|---:|---:|
| Softmax | 0.659 | 0.242 | 0.099 | **1.0000** |
| 독립 Sigmoid | 0.881 | 0.731 | 0.525 | **2.1368** |

- 독립 Sigmoid는 "고양이일 확률 88%, 강아지일 확률 73%"처럼 합이 1을 넘어, **하나를 골라야 하는 문제**에서는 해석이 모호해집니다.
- Softmax는 클래스끼리 **경쟁**시켜 상대적인 확률을 줍니다.

| 상황 | 사용 |
|---|---|
| 이진 분류 (양성/음성) | Sigmoid 1개 |
| 여러 클래스 중 **하나** (고양이/강아지/토끼) | Softmax |
| 여러 라벨이 **동시에** 가능 (예: 한 환자에게 여러 진단) | 라벨마다 독립 Sigmoid |

### 2-클래스 Softmax와 Sigmoid의 관계

```python
scores_two_classes = np.array([1.0, -1.0])
softmax(scores_two_classes)        # [0.8808, 0.1192]
sigmoid(scores_two_classes[0])     # 0.7311
```

노트북 결과에서 두 값이 다르게 나온 이유: 2-클래스 Softmax는 **두 점수의 차이**에 Sigmoid를 적용한 것과 같습니다. 즉 `softmax([1, −1])[0] = sigmoid(1 − (−1)) = sigmoid(2) = 0.8808`입니다. `sigmoid(1)`은 첫 점수만 본 것이라 값이 다릅니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 출력층은 Sigmoid인가요, Softmax인가요? 문제 유형(이진/다중/다중 라벨)과 맞나요?
> - 모델이 내놓는 확률은 보정(Calibration)되어 있나요? Softmax 확률이 높다고 실제 정답률이 그만큼 높은 것은 아닙니다.
