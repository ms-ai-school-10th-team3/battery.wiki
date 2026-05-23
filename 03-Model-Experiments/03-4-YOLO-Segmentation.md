# 03-4. YOLO Segmentation

## 1. 실험 목적

YOLO Segmentation을 활용하여 배터리 이미지에서 결함 여부뿐만 아니라 결함 위치를 mask 형태로 시각화하는 것을 목표로 하였다.

본 실험에서는 CT 데이터와 Outline 데이터를 대상으로 segmentation 기반 결함 검출을 수행하였다.

---

## 2. 착안

본 프로젝트에서는 단순히 정상/불량을 분류하는 것뿐만 아니라, 사용자가 이미지에서 결함 위치를 확인할 수 있는 시각화가 중요했다.

YOLO Object Detection은 결함 위치를 bounding box로 표시할 수 있지만, 결함 영역의 픽셀 단위 윤곽을 표현하는 데는 한계가 있다.  
따라서 객체 탐지와 segmentation 기능을 함께 활용할 수 있는 YOLO Segmentation을 실험하였다.

---

## 3. 사용 데이터

| 데이터 | 설명 |
|---|---|
| CT Dataset | 내부 결함, battery outline, porosity, resin overflow, swelling 관련 데이터 |
| Outline Dataset | 외관 결함, pollution, damaged 관련 데이터 |

---

## 4. 테스트 과정

- YOLO-seg 라벨 변환 함수 구현
- 변환된 라벨의 역변환 및 이미지 overlay 시각화 검증
- CASE1 데이터로 학습 파이프라인 sanity check
- CASE2 데이터로 resin overflow 등 소수 클래스 추가 확인
- CASE3 full dataset 기반 학습 및 검증 진행
- CT 데이터에서는 battery outline mask를 활용한 swelling 후처리 로직 실험
- Outline 데이터에서는 pollution, damaged 등 작은 결함 영역 검출 실험

---

## 5. 주요 결과

### CT Segmentation

| 영역 | 모델/방법 | Validation 성능 |
|---|---|---|
| 배터리 외곽선 검출 | YOLO11s-seg | Mask mAP 0.938 / mAP50-95 0.893 |
| Porosity 검출 | YOLO11s-seg | Mask mAP 0.825 / mAP50-95 0.590 |
| Resin overflow 검출 | YOLO11s-seg | Mask mAP 0.661 / mAP50-95 0.655 |
| Swelling 판정 | 외곽선 PCA + str_mean 집계 | ROC-AUC 0.837 / Accuracy 0.77 |

### Outline Segmentation

| Class | Box mAP50 | Box mAP50-95 | Mask mAP50 | Mask mAP50-95 |
|---|---:|---:|---:|---:|
| battery_outline | 0.995 | 0.994 | 0.995 | 0.983 |
| pollution | 0.095 | 0.049 | 0.087 | 0.036 |
| damaged | 0.035 | 0.022 | 0.032 | 0.020 |
| total | 0.375 | 0.355 | 0.371 | 0.346 |

---

## 6. 결과 해석

CT 데이터에서는 battery outline과 porosity 검출에서 의미 있는 성능을 확인하였다.  
resin overflow는 데이터 수가 적어 상대적으로 낮은 성능을 보였고, swelling은 slice 단위보다 battery 단위 집계가 더 적합하다는 결론을 얻었다.

Outline 데이터에서는 battery outline은 잘 검출되었으나, pollution과 damaged 결함은 크기가 작아 resize 과정에서 시각적 정보가 손실되었고 성능이 낮게 나타났다.

---

## 7. 최종 적용 여부

YOLO Segmentation은 최종 MVP 서비스에는 직접 적용하지 않았다.

결함 위치를 mask로 시각화할 수 있다는 장점은 있었지만, 프로젝트 일정과 서비스 통합 범위를 고려하여 최종 서비스에서는 외관 검사에 Custom Vision Object Detection, CT 내부 검사에 MobileNet + DeepLab을 적용하였다.

---

## 8. 한계 및 개선점

- resin overflow 데이터 수가 부족하여 성능 개선에 한계가 있었다.
- Outline 데이터의 작은 결함은 resize 과정에서 정보 손실이 발생하였다.
- swelling은 단일 CT slice 단위보다 배터리 단위 집계 방식이 더 적합했다.
- 향후 충분한 학습 시간과 고해상도 데이터 기반 재학습을 통해 segmentation 성능 개선이 가능하다.