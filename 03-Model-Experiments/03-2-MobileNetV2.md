# 03-2. MobileNetV2

## 1. 실험 목적

MobileNetV2를 활용하여 배터리 외관 및 CT 이미지의 정상/불량 유형 분류 성능을 확인하였다.

본 실험은 최종 서비스 모델 선정을 위한 baseline classification 실험으로, 데이터가 분류 모델에서 학습 가능한 형태인지 확인하는 것을 목적으로 한다.

---

## 2. 착안

MobileNetV2는 가볍고 빠른 CNN 기반 이미지 분류 모델이다.  
모델 크기가 작고 추론 속도가 빠르기 때문에 웹 서비스나 제한된 환경에서 빠르게 baseline 성능을 확인하기에 적합하다고 판단하였다.

---

## 3. 가설 / 예상

- 외관 및 CT 이미지에서 정상/불량 유형 분류가 가능할 것으로 예상하였다.
- ResNet18보다 가볍기 때문에 추론 속도 측면에서 장점이 있을 것으로 예상하였다.
- 다만 복잡한 결함 패턴이나 소수 클래스에서는 ResNet18보다 성능이 낮을 가능성이 있다고 판단하였다.

---

## 4. 사용 데이터

| 데이터 | 규모 | 목적 |
|---|---|---|
| Exterior 5K | 외관 이미지 5,000장 | 외관 결함 유형 분류 |
| CT 5K | CT 이미지 5,000장 | 내부 결함 유형 분류 |

---

## 5. 테스트 과정

- Exterior 5K 데이터셋으로 MobileNetV2 모델 학습
- CT 5K 데이터셋으로 MobileNetV2 모델 학습
- 학습 결과를 ResNet18과 비교
- Accuracy, Macro F1, Weighted F1, 클래스별 F1-score를 기준으로 성능 확인

---

## 6. 주요 결과

### Exterior 5K / 5 Epoch

| 지표 | 값 |
|---|---:|
| Train Loss | 0.3982 |
| Train Acc | 0.8295 |
| Val Loss | 0.4128 |
| Val Acc | 0.8350 |
| Macro F1 | 0.68 |
| Weighted F1 | 0.88 |

### CT 5K / 5 Epoch

| 지표 | 값 |
|---|---:|
| Train Loss | 0.4064 |
| Train Acc | 0.8167 |
| Val Loss | 0.4272 |
| Val Acc | 0.8060 |
| Macro F1 | 0.69 |
| Weighted F1 | 0.82 |

---

## 7. 결과 해석

Exterior 데이터에서는 전체 정확도 83.5%를 기록하여 ResNet18보다 높은 Validation Accuracy를 보였다.  
normal과 Pollution 클래스는 비교적 잘 분류했지만, Damaged 클래스는 데이터 수 부족과 오분류 영향으로 성능이 낮게 나타났다.

CT 데이터에서는 전체 정확도 80.6%를 기록했으며, swelling 클래스는 잘 분류했지만 porosity와 defect_unknown 클래스에서는 상대적으로 성능이 낮게 나타났다.

---

## 8. 최종 적용 여부

MobileNetV2는 최종 서비스에 직접 적용하지 않고, classification baseline 모델로 활용하였다.

최종 서비스에서는 외관 검사에 Custom Vision Object Detection, CT 내부 검사에 MobileNet + DeepLab을 적용하였다.

---

## 9. 한계 및 개선점

- Classification 모델이므로 결함 위치를 직접 시각화하기 어렵다.
- Damaged, porosity, defect_unknown 등 일부 클래스에서 데이터 불균형의 영향을 받았다.
- 향후 데이터 증강 또는 클래스별 샘플 보강을 통해 소수 클래스 성능 개선이 필요하다.