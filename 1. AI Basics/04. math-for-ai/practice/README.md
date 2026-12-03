# Math for AI — Practice

`04_math_for_ai_practice.ipynb` 실습 노트북을 정리한 문서입니다. 상위 폴더의 이론 문서와 짝을 이루며, numpy 코드로 **함수 → 점수 → 확률 → loss → 학습 → 벡터·행렬 계산**을 직접 따라가 봅니다.

## 실습 흐름

```mermaid
flowchart LR
    A[01 함수 · 선형식<br/>y = wx + b] --> B[02 지수·로그<br/>Sigmoid · Softmax]
    B --> C[03 Loss<br/>Gradient Descent]
    C --> D[04 벡터 · 내적<br/>행렬 · 텐서]
```

## Contents

| # | 문서 | 노트북 섹션 | 짝이 되는 이론 문서 |
|---|---|---|---|
| 01 | [함수와 선형식](01-functions-and-linear-equations.md) | 1–2 | [Functions, Scores, and Probabilities](../01-functions-scores-and-probabilities.md) |
| 02 | [지수·로그, Sigmoid·Softmax](02-exp-log-sigmoid-softmax.md) | 3–5 | [Functions, Scores, and Probabilities](../01-functions-scores-and-probabilities.md) |
| 03 | [Loss와 Gradient Descent](03-loss-and-gradient-descent.md) | 6, 10 | [Loss and Optimization](../02-loss-and-optimization.md) |
| 04 | [벡터·내적·행렬·텐서](04-vectors-dot-product-and-tensors.md) | 7–9 | [Vectors, Matrices, Tensors, and Review](../03-vectors-matrices-tensors-and-review.md) |

## 핵심 수식 한눈에 보기

| 개념 | 수식 / 코드 | 실습 결과 예시 |
|---|---|---|
| 선형식 | `y = w·x + b` | 위험 점수 `0.8×60 + 1.5×120 + 2.0×37.5 − 10 = 293` |
| Sigmoid | `1 / (1 + e⁻ˣ)` | 점수 0 → 0.5, 3 → 0.953 |
| Softmax | `eˣⁱ / Σeˣʲ` | `[2.0, 1.0, 0.1]` → `[0.659, 0.242, 0.099]` |
| Cross Entropy | `−log(정답 확률)` | 정답 확률 0.9 → 0.105, 0.01 → 4.605 |
| MSE | `mean((y − ŷ)²)` | 입원 기간 예측 → 2.0 |
| Gradient Descent | `x ← x − lr × f′(x)` | 10회 만에 x = 0 → 1.785 (최소점 2) |
| 내적 | `Σ aᵢbᵢ` | `[1,2,3]·[4,5,6] = 32` |
| 코사인 유사도 | `a·b / (‖a‖‖b‖)` | 고양이·강아지 0.998, 고양이·자동차 −0.230 |
| 행렬곱 shape | `(n, k) @ (k, m) → (n, m)` | `(32, 128) @ (128, 64) → (32, 64)` |

## 노트북을 읽을 때 주의할 점

- **섹션 6 MSE 예시**: `good` / `bad` 예측의 이름이 반대로 붙어 있습니다 → [Practice 03](03-loss-and-gradient-descent.md#6-1-loss-선택-문제-유형에-맞아야-한다)
- **섹션 9 이미지 배치**: 주석은 "3차원 텐서"지만 shape `(4, 32, 32, 3)`은 4차원입니다 → [Practice 04](04-vectors-dot-product-and-tensors.md#9-행렬-텐서-shape)
- **섹션 10 Random Search**: seed가 없어 실행할 때마다 결과가 달라집니다.

그래프 이미지는 `images/` 폴더에 있습니다.

[Math for AI로 돌아가기](../README.md)
