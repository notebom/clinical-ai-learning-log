# Practice 03. Loss와 Gradient Descent

> 노트북 섹션 6, 10. 모델이 "얼마나 틀렸는지"를 숫자로 재고(loss), 그 숫자를 줄이는 방향으로 파라미터를 움직이는(gradient descent) 학습의 핵심 루프입니다.

← [Practice 02. 지수·로그, Sigmoid·Softmax](02-exp-log-sigmoid-softmax.md) | 다음: [Practice 04. 벡터·내적·텐서](04-vectors-dot-product-and-tensors.md) →

📖 이론: [Loss and Optimization](../02-loss-and-optimization.md) (05. Loss Functions and Cross Entropy · 08. Derivative and Gradient Descent)

---

## 학습 루프

```mermaid
flowchart LR
    A[예측<br/>forward] --> B[Loss 계산<br/>얼마나 틀렸나]
    B --> C[Gradient 계산<br/>미분]
    C --> D[파라미터 업데이트<br/>w ← w − lr × gradient]
    D --> A
```

---

## 6. Loss Function: 모델이 얼마나 틀렸는가

| 문제 유형 | 예시 | 주로 쓰는 Loss |
|---|---|---|
| 회귀 (숫자 예측) | 입원 기간, 혈당 수치 | **MSE** (평균제곱오차) |
| 분류 (클래스 예측) | 양성/음성, 질환 종류 | **Cross Entropy** |

### MSE — 회귀

```python
def mse(y_true, y_pred):
    return np.mean((y_true - y_pred)**2)

y_true_regression = np.array([10, 12, 8])  # 실제 입원 기간
y_pred_regression = np.array([8, 11, 9])   # 모델 예측 입원 기간
mse(y_true_regression, y_pred_regression)  # 2.0000
```

계산: 오차 `[2, 1, −1]` → 제곱 `[4, 1, 1]` → 평균 **2.0**. 제곱하기 때문에 크게 틀린 예측일수록 벌점이 커집니다.

### Cross Entropy — 분류

```python
def cross_entropy_loss(predictions, true_labels):
    num_samples = len(true_labels)
    epsilon = 1e-10
    predictions = np.clip(predictions, epsilon, 1. - epsilon)
    log_likelihood = -np.log(predictions[range(num_samples), true_labels])
    return np.mean(log_likelihood)
```

`predictions[range(n), true_labels]`는 각 샘플에서 **정답 클래스의 확률만** 골라내는 코드입니다.

**실행 결과**

| 예측 세트 | 각 샘플의 정답 확률 | 평균 Cross Entropy |
|---|---|---:|
| 잘 맞힌 예측 | 0.99, 0.90, 0.80 | **0.1129** |
| 확신하고 틀린 예측 | 0.01, 0.01 | **4.6052** |

확신하고 틀리면 loss가 약 40배 커집니다.

---

## 6-1. Loss 선택: 문제 유형에 맞아야 한다

- **회귀에 Cross Entropy?** Cross Entropy는 "이 클래스일 확률"을 평가합니다. 입원 기간 10일, 12일 같은 연속값 예측에는 의미가 없습니다.
- **분류에 MSE?** 계산은 되지만, 확신하고 틀린 예측에 Cross Entropy만큼 강한 벌점을 주지 못합니다. 틀린 정도가 아무리 커도 벌점이 최대 1에서 멈추기 때문입니다([Practice 02 그래프](02-exp-log-sigmoid-softmax.md#로그가-loss에서-하는-일) 참고).

**노트북 실행 결과** (정답 `[0, 1, 0]`)

| 노트북의 이름 | 예측값 | MSE |
|---|---|---:|
| `predictions_mse_test_good` | 0.9, 0.8, 0.9 | 0.5533 |
| `predictions_mse_test_bad` | 0.1, 0.2, 0.1 | 0.2200 |

> [!warning] 이 예시는 이름이 반대로 붙어 있어요
> 정답이 `[0, 1, 0]`이므로 `[0.9, 0.8, 0.9]`는 첫째·셋째 샘플을 크게 틀린 **나쁜** 예측이고, `[0.1, 0.2, 0.1]`은 첫째·셋째를 잘 맞힌 예측입니다. 그래서 "good"의 MSE가 더 큽니다. 계산 자체는 맞으니, 비교할 때 이름 대신 값으로 읽으세요.
>
> 같은 예측을 Cross Entropy로 계산하면 차이가 훨씬 커집니다:
> - `[0.9, 0.8, 0.9]` → 정답 확률 0.1, 0.8, 0.1 → 평균 약 **1.61**
> - `[0.1, 0.2, 0.1]` → 정답 확률 0.9, 0.2, 0.9 → 평균 약 **0.61**

**핵심**: 문제 유형에 맞는 loss를 고르는 것이 학습 효율과 성능을 좌우합니다.

---

## 10. 미분 직관: 모델이 좋아지는 방향 찾기

미분은 **"값이 조금 변할 때 결과가 얼마나 변하나"**(변화율, 기울기)입니다. 학습에서는 loss를 파라미터로 미분한 **gradient**가 "어느 쪽으로 움직여야 loss가 커지는지"를 알려주고, 우리는 그 **반대 방향**으로 조금씩 움직입니다. 이것이 **Gradient Descent**입니다.

```python
def f(x):           # loss 예시
    return x**2 - 4*x + 5

def df(x):          # 미분: f'(x) = 2x - 4
    return 2*x - 4

current_x = 0
learning_rate = 0.1

for i in range(10):
    gradient = df(current_x)
    current_x = current_x - learning_rate * gradient   # 기울기의 반대 방향으로 이동
```

**실행 결과**

![Gradient Descent 진행](images/gradient-descent.png)

```text
최종 x 값 (최소점에 근접): 1.7853
최종 f(x) 값: 1.0461
```

**해석**

- 이 함수의 실제 최소점은 **x = 2, f(x) = 1**입니다(`f'(x) = 0`이 되는 곳).
- x = 0에서는 기울기가 −4(왼쪽이 높음)라 오른쪽으로 0.4 이동합니다. 최소점에 가까워질수록 기울기가 작아져 **보폭도 자동으로 줄어듭니다.** 그래프에서 빨간 점 간격이 점점 좁아지는 이유입니다.
- 10번 만에 x = 1.79까지 왔고, 반복을 더 하면 2에 계속 가까워집니다.

| learning rate | 결과 |
|---|---|
| 너무 작음 (예: 0.001) | 아주 천천히 내려가 학습이 오래 걸림 |
| 적당함 (0.1) | 이 예시처럼 안정적으로 수렴 |
| 너무 큼 (예: 1.1) | 최소점을 지나쳐 오히려 발산 |

---

## 10-1. 미분 없이 최솟값을 찾으면? — Random Search

```python
search_range = np.linspace(-1, 5, 100)
for i in range(10):
    random_x = np.random.choice(search_range)   # 무작위로 x를 골라 f(x) 확인
    ...
```

**노트북 실행 결과 (10회)**

| 방법 | 최종 x | 최종 f(x) | 최소점(f=1)과의 차이 |
|---|---:|---:|---:|
| Random Search | 2.82 | 1.67 | 0.67 |
| Gradient Descent | 1.79 | 1.05 | 0.05 |

- Random Search는 `seed`를 고정하지 않아 **실행할 때마다 결과가 다릅니다.** 운이 좋으면 가까이 가고, 나쁘면 멀리 떨어집니다.
- 파라미터가 1개면 모든 값을 촘촘히 시도(Grid Search)할 수도 있지만, 수백만~수십억 개 파라미터를 가진 AI 모델에서는 불가능합니다.
- Gradient Descent는 기울기라는 **방향 정보**를 써서 체계적으로 내려갑니다. 현대 AI 학습의 기반입니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 어떤 loss로 학습했나요? 문제 유형과 맞나요? 클래스 불균형은 loss에 반영했나요?
> - learning rate와 optimizer는 무엇이고, 학습 중 loss 곡선은 안정적으로 내려갔나요?
