# Classification Model Comparison

## 비교 목적

MobileNetV2와 ResNet18은 최종 서비스 모델이라기보다, 배터리 이미지 데이터가 classification 모델에서 어느 정도 학습 가능한지 확인하기 위한 baseline 모델로 활용하였다.

두 모델은 외관 이미지와 CT 이미지에 대해 각각 학습되었으며, Accuracy, Macro F1, Weighted F1을 기준으로 성능을 비교하였다.

---

## 전체 성능 비교

| 구분 | 모델 | 환경 | Val Acc | Macro F1 | Weighted F1 |
|---|---|---|---:|---:|---:|
| Exterior | MobileNetV2 | Azure | 0.8350 | 0.68 | 0.88 |
| Exterior | ResNet18 | Azure | 0.8020 | 0.67 | 0.85 |
| CT | MobileNetV2 | Local | 0.8060 | 0.69 | 0.82 |
| CT | ResNet18 | Local | 0.8550 | 0.73 | 0.87 |

---

## 비교 해석

외관 데이터에서는 MobileNetV2가 Validation Accuracy 83.5%로 ResNet18보다 높은 성능을 보였다.  
반면 CT 데이터에서는 ResNet18이 Validation Accuracy 85.5%로 MobileNetV2보다 높은 성능을 보였다.

이는 외관 데이터에서는 비교적 가벼운 MobileNetV2도 충분한 성능을 냈지만, CT 데이터처럼 내부 결함 패턴이 복잡한 경우에는 ResNet18이 더 안정적으로 특징을 학습했을 가능성을 보여준다.

---

## Classification 모델의 한계

MobileNetV2와 ResNet18은 정상/불량 또는 결함 유형을 분류할 수 있지만, 결함 위치를 직접 시각화하지는 못한다.

따라서 본 프로젝트의 최종 시연 목표인 결함 위치 표시, 마스크 시각화, 설명 가능한 결과 제공 측면에서는 segmentation 또는 object detection 모델이 더 적합하다고 판단하였다.