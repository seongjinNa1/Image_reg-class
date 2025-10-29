# Image_reg-class

#  Image Classification vs Regression

> 머신러닝과 딥러닝에서 자주 등장하는 두 가지 핵심 개념,  
> **Image Classification (이미지 분류)** 과 **Regression (회귀)** 의 차이를 정리했습니다.

---

##  개념 요약

| 항목 | **Image Classification** | **Regression** |
|------|---------------------------|----------------|
| **정의** | 입력 이미지를 보고 **어떤 클래스(범주)** 에 속하는지 예측 | 입력 데이터를 보고 **연속적인 수치 값** 을 예측 |
| **출력 형태** | 범주형(Class Label) — 예: `고양이`, `개`, `자동차` | 실수형(Continuous Value) — 예: `온도`, `거리`, `가격` |
| **문제 유형** | 분류(Classification) 문제 | 예측(Prediction) 문제 |
| **모델 예시** | CNN 기반 이미지 분류기 (예: ResNet, VGG) | CNN + 회귀층 (예: 나이 예측, 깊이 추정 등) |
| **출력 함수** | Softmax / Sigmoid | Linear (선형 출력층) |
| **손실 함수** | Cross Entropy Loss | Mean Squared Error (MSE) |
| **예시** | 사진을 보고 ‘고양이냐 개냐’ 판단 | 사진을 보고 ‘고양이의 나이(개월)’ 예측 |

---

##  예시로 이해하기

| 입력 이미지 | Classification | Regression |
|--------------|----------------|-------------|
|  강아지 사진 | → “개” | → “2.5살” |
|  자동차 사진 | → “자동차” | → “자동차 속도: 80km/h” |
|  온도계 사진 | → “온도계” | → “표시 온도: 36.7°C” |

---

##  요약 비교

| 구분 | Classification | Regression |
|------|----------------|-------------|
| **출력 값 타입** | 정해진 범주(label) | 연속적인 수치(value) |
| **모델 목표** | 입력을 카테고리에 매핑 | 입력으로부터 수치값 추정 |
| **예측 결과** | `cat`, `dog`, `car` 등 | `12.3`, `98.5`, `-5.0` 등 |
| **활용 예시** | 얼굴 인식, 질병 진단, 사물 분류 | 나이 예측, 온도 예측, 가격 추정 |

---

##  딥러닝에서의 구조 차이

| 단계 | Classification 모델 | Regression 모델 |
|------|----------------------|------------------|
| 입력층 | 이미지 픽셀 (예: 224×224×3) | 이미지 픽셀 (예: 224×224×3) |
| 은닉층 | CNN + ReLU + Pooling | CNN + ReLU + Pooling |
| 출력층 | Softmax (다중 클래스 확률) | Linear (단일 수치값) |
| 출력 예시 | `[0.8, 0.1, 0.1] → 고양이` | `3.57` |

---

##  정리 한줄 요약

> 🔹 **Classification** → “이 이미지는 무엇인가?”  
> 🔹 **Regression** → “이 이미지에 어떤 수치가 포함되어 있는가?”

---

##  참고 자료

- 🔗 [Image Classification with CNN (TensorFlow 공식 문서)](https://www.tensorflow.org/tutorials/images/classification)
- 🔗 [Regression Models in Deep Learning (PyTorch Docs)](https://pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)
-  [Wikipedia: Regression vs Classification](https://en.wikipedia)
