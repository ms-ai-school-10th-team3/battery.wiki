# 03-3. ResNet18

## 1. 실험 목적

ResNet18을 활용하여 배터리 외관 및 CT 이미지의 정상/불량 유형 분류 성능을 확인하고, MobileNetV2와 비교하였다.

---

## 2. 착안

ResNet18은 Residual Block 구조를 사용하는 CNN 기반 이미지 분류 모델이다.  
MobileNetV2보다 무겁지만 이미지 특징을 안정적으로 학습할 수 있어, 복잡한 결함 패턴이 포함된 CT 데이터에서 더 좋은 성능을 낼 가능성이 있다고 판단하였다.

---

## 3. 가설 / 예상

- MobileNetV2보다 추론 속도는 느릴 수 있으나, 결함 특징 학습은 더 안정적일 것으로 예상하였다.
- CT 이미지처럼 내부 결함 패턴이 복잡한 데이터에서 MobileNetV2보다 높은 성능을 보일 가능성이 있다고 판단하였다.

---

## 4. 사용 데이터

| 데이터 | 규모 | 목적 |
|---|---|---|
| Exterior 5K | 외관 이미지 5,000장 | 외관 결함 유형 분류 |
| CT 5K | CT 이미지 5,000장 | 내부 결함 유형 분류 |

---

## 5. 테스트 과정

- Exterior 5K 데이터셋으로 ResNet18 모델 학습
- CT 5K 데이터셋으로 ResNet18 모델 학습
- MobileNetV2와 동일한 기준으로 성능 비교
- Accuracy, Macro F1, Weighted F1, 클래스별 F1-score 확인

---

## 6. 주요 결과

| 구분 | 환경 | Val Acc | Macro F1 | Weighted F1 |
|---|---|---:|---:|---:|
| Exterior 5K | Azure | 0.8020 | 0.67 | 0.85 |
| CT 5K | Local | 0.8550 | 0.73 | 0.87 |

---

## 7. 결과 해석

Exterior 데이터에서는 MobileNetV2보다 Validation Accuracy가 낮았지만, CT 데이터에서는 ResNet18이 더 높은 성능을 보였다.

CT 데이터는 내부 구조와 결함 패턴이 복잡하기 때문에, ResNet18의 특징 학습 능력이 MobileNetV2보다 유리하게 작용했을 가능성이 있다.

---

## 8. 최종 적용 여부

ResNet18은 최종 서비스에 직접 적용하지 않고, MobileNetV2와 비교하기 위한 classification baseline 모델로 활용하였다.

최종 서비스에서는 결함 위치 시각화와 서비스 통합 목적을 고려하여 다른 모델을 적용하였다.

---

## 9. 한계 및 개선점

- Classification 모델이므로 결함 위치를 직접 표시할 수 없다.
- MobileNetV2보다 모델이 무거워 서비스 추론 속도 측면에서는 부담이 있을 수 있다.
- 클래스 불균형이 있는 데이터에서는 accuracy뿐 아니라 precision, recall, F1-score를 함께 해석해야 한다.