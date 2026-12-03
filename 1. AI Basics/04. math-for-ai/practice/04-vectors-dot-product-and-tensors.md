# Practice 04. 벡터·내적·행렬·텐서

> 노트북 섹션 7–9. 데이터를 숫자 묶음(벡터)으로 표현하고, 내적으로 유사도를 재고, 행렬·텐서로 대량 데이터를 한 번에 계산합니다.

← [Practice 03. Loss와 Gradient Descent](03-loss-and-gradient-descent.md) | [Practice README](README.md) →

📖 이론: [Vectors, Matrices, Tensors, and Review](../03-vectors-matrices-tensors-and-review.md) (06. Vector, Embedding, and Dot Product · 07. Matrix, Tensor, and Shape)

---

## 차원으로 보는 데이터

| 이름 | 차원 | 예시 | numpy shape |
|---|---|---|---|
| 스칼라 | 0 | 나이 `35` | `()` |
| 벡터 | 1 | 환자 1명 `[65, 140, 90, 38.2]` | `(4,)` |
| 행렬 | 2 | 환자 3명 × 변수 3개 | `(3, 3)` |
| 텐서 | 3 이상 | 이미지 4장 × 32 × 32 × RGB | `(4, 32, 32, 3)` |

---

## 7. 벡터: 데이터를 숫자 묶음으로

```python
age = 35                                      # 스칼라
patient_info = np.array([65, 140, 90, 38.2])  # 나이, 수축기혈압, 이완기혈압, 체온
```

AI는 텍스트·이미지 같은 데이터도 모두 벡터로 바꿔 처리합니다. 특히 **임베딩(Embedding)**은 의미가 비슷한 대상을 벡터 공간에서 가까이 놓이게 만든 표현입니다.

```python
word_embedding_cat = np.array([0.12, -0.44, 0.87, 0.31])  # 고양이
word_embedding_dog = np.array([0.15, -0.40, 0.85, 0.35])  # 강아지
word_embedding_car = np.array([0.90, 0.70, -0.10, 0.05])  # 자동차
```

고양이와 강아지는 숫자가 거의 비슷하고, 자동차는 전혀 다릅니다. (실제 임베딩은 신경망이 학습으로 만들고 수백~수천 차원이지만, 여기서는 설명용 4차원 예시입니다.)

### 원-핫 인코딩 vs 임베딩

```python
# 원-핫: 단어마다 한 자리만 1
one_hot_apple  = np.array([1, 0, 0, 0, 0])
one_hot_banana = np.array([0, 1, 0, 0, 0])
one_hot_red    = np.array([0, 0, 0, 1, 0])

# 임베딩: 의미를 담은 밀집 벡터
embed_apple  = np.array([0.8, 0.2, 0.1])
embed_banana = np.array([0.7, 0.3, 0.15])
embed_red    = np.array([0.1, 0.9, 0.05])
```

**실행 결과 (내적으로 유사도 비교)**

| 비교 | 원-핫 | 임베딩 |
|---|---:|---:|
| 사과 · 바나나 | 0 | **0.6350** |
| 사과 · 빨강 | 0 | 0.2650 |

- 원-핫은 서로 다른 단어끼리 내적이 **항상 0**이라, "사과와 바나나가 비슷하다"는 관계를 전혀 담지 못합니다. 단어 수만큼 차원이 늘어나는 것도 단점입니다.
- 임베딩은 같은 과일인 사과·바나나를 빨강보다 더 가깝게 표현합니다. LLM, 추천, 의미 검색(RAG)의 기반입니다.

---

## 8. 내적: 유사도와 Attention의 기본 연산

**내적(dot product)** = 같은 위치끼리 곱해서 모두 더한 값 하나.

```python
vec_a = np.array([1, 2, 3])
vec_b = np.array([4, 5, 6])
np.dot(vec_a, vec_b)   # 1×4 + 2×5 + 3×6 = 32
```

### 내적 vs 코사인 유사도

```python
def cosine_similarity(vec1, vec2):
    return np.dot(vec1, vec2) / (np.linalg.norm(vec1) * np.linalg.norm(vec2))
```

**실행 결과**

| 비교 | 내적 | 코사인 유사도 |
|---|---:|---:|
| 고양이 · 강아지 | 1.0420 | **0.9980** |
| 고양이 · 자동차 | −0.2715 | **−0.2301** |

| 지표 | 보는 것 | 범위 |
|---|---|---|
| 내적 | 방향 + **크기**(벡터 길이) | 제한 없음 |
| 코사인 유사도 | **방향만** (길이로 나눠 정규화) | −1 ~ 1 |

- 코사인 1에 가까우면 같은 방향(매우 유사), 0이면 무관, 음수면 반대 방향입니다. 고양이·강아지는 0.998로 거의 같은 방향입니다.
- 내적은 벡터가 길수록 값이 커지므로, 길이가 제각각인 벡터를 비교할 때는 코사인 유사도가 더 공정합니다.
- **Transformer의 Attention**도 Query 벡터와 Key 벡터의 내적으로 "어떤 단어가 어떤 단어와 관련이 깊은가"를 계산합니다. 검색·추천도 같은 원리입니다.

---

## 9. 행렬, 텐서, Shape

```python
matrix_a = np.array([[1, 2, 3],
                     [4, 5, 6]])
matrix_a.shape                          # (2, 3) → 2행 3열

image_batch = np.random.rand(4, 32, 32, 3)
image_batch.shape                       # (4, 32, 32, 3)
```

> [!note] 이미지 배치는 4차원 텐서예요
> 노트북 주석에는 "3차원 텐서"라고 되어 있지만, shape `(batch, height, width, channels)`는 축이 4개라 **4차원** 텐서입니다. 이미지 한 장 `(32, 32, 3)`이 3차원입니다.

### 행렬곱과 Shape 규칙 — 레이어 계산의 기본

```python
input_matrix  = np.random.rand(32, 128)   # 배치 32개 × 입력 특성 128
weight_matrix = np.random.rand(128, 64)   # 입력 128 → 출력 64
output_matrix = np.dot(input_matrix, weight_matrix)
output_matrix.shape                       # (32, 64)
```

```text
(32, 128) @ (128, 64) → (32, 64)
      ↑______↑  안쪽 숫자가 같아야 곱할 수 있고, 바깥 숫자가 결과 shape
```

- 신경망 레이어 하나가 바로 이 계산(`Output = Input @ Weight + Bias`)입니다. 입력 특성 128개를 64개로 바꾸는 층입니다.
- 안쪽 숫자가 다르면(예: `(32, 128) @ (256, 64)`) `ValueError: shapes not aligned` 같은 **shape 불일치 오류**가 납니다. 개발자 대화에서 가장 자주 듣는 오류 중 하나입니다.

---

## 9-1. 행렬이 필요한 이유: 한꺼번에 계산

환자 3명에게 [Practice 01](01-functions-and-linear-equations.md)과 같은 위험 점수식(`0.8×나이 + 1.5×혈당 + 2.0×체온 − 10`)을 적용합니다.

```python
patient_data = [[60, 120, 37.5],   # 환자 1
                [70, 150, 38.0],   # 환자 2
                [50, 110, 37.0]]   # 환자 3
weights_list = [0.8, 1.5, 2.0]
bias_scalar = -10

# 1. 반복문으로 하나씩
scores_manual = []
for patient in patient_data:
    score = 0
    for j in range(len(patient)):
        score += patient[j] * weights_list[j]
    scores_manual.append(score + bias_scalar)

# 2. 행렬 연산 한 줄
scores_matrix = np.dot(np.array(patient_data), np.array(weights_list)) + bias_scalar
```

**실행 결과**

```text
수동 계산된 환자별 점수: [293.0, 347.0, 269.0]
행렬 계산된 환자별 점수: [293. 347. 269.]
```

- 결과는 같지만, 행렬 연산은 **한 줄**이고 GPU에서 **병렬로** 처리됩니다. 환자가 3명이 아니라 300만 명이어도 코드는 그대로입니다.
- 노트북은 bias를 `np.full(3, -10)`으로 늘려서 더했지만, numpy는 스칼라 `-10`을 그대로 더해도 자동으로 모든 원소에 적용합니다(**broadcasting**).
- 수백만 개 파라미터와 대규모 데이터를 다룰 수 있는 것은 이 행렬·텐서 연산 덕분입니다.

> [!tip] 모델 리뷰에서 물어볼 질문
> - 입력 데이터의 shape은 어떻게 되나요? 배치·시퀀스·특성 축은 각각 무엇인가요?
> - 임베딩은 어떤 모델로 만들었고, 유사도는 내적과 코사인 중 무엇으로 계산하나요?
