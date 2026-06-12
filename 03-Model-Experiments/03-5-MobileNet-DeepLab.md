# DeepLabV3+ MobileNet 기반 배터리 결함 Segmentation

AI Hub 배터리 불량 이미지 데이터를 활용하여 DeepLabV3+ 기반 Semantic Segmentation 모델을 학습하고 성능을 검증한 실험이다. CT 내부 결함 및 외관 결함 데이터를 대상으로 결함 영역을 픽셀 단위로 검출하고 시각화하는 것을 목표로 하였다.

---

## 1. 실험 목적

- DeepLabV3+ 기반 Semantic Segmentation을 활용하여 배터리 결함 영역을 픽셀 단위로 검출
- CT 및 외관 데이터를 대상으로 결함 위치 시각화 수행
- 정상/비정상 판별과 함께 결함 위치 정보를 제공하는 모델 구축

---

## 2. 착안

- Classification은 결함 위치를 확인할 수 없음
- Object Detection은 Bounding Box 기반으로 결함의 정확한 형태 표현이 어려움
- DeepLabV3+는 픽셀 단위 Segmentation이 가능하여 결함 위치를 보다 정확하게 표현 가능
- ASPP 구조를 활용하여 다양한 크기의 결함을 효과적으로 학습 가능
- MobileNet Backbone을 적용하여 학습 속도와 성능의 균형 확보

---

## 3. 학습 과정 중 이슈 및 개선

- 초기에는 DeepLabV3+ + Xception Backbone, 1024×1024 입력 크기로 학습 진행
- CPU와 GPU의 역할을 분리하여 전처리 및 Tensor 변환 최적화를 시도
- 전처리 오버헤드 증가로 인해 오히려 전체 학습 시간이 증가
- Xception Backbone의 높은 연산량으로 반복 실험이 어려움
- 최종적으로 입력 크기를 512×512로 조정하고 MobileNet Backbone 적용
- 학습 속도가 크게 개선되어 반복 실험 및 성능 검증 가능

---

## 4. 사용 데이터

| 데이터 | 설명 |
|----------|----------|
| CT Dataset | 내부 결함(Resin Overflow, Porosity) 및 Battery Outline |
| Outline Dataset | 외관 결함(Damaged, Pollution) 및 Battery Outline |

---

## 5. 테스트 과정

- 원본 이미지(최대 4000×4000) 수집
- JSON Annotation 기반 Mask 생성
- 512×512 Resize
- Train / Validation / Test 분할
- DeepLabV3+ + MobileNet 학습 수행
- Validation 성능 모니터링
- Segmentation 결과 시각화 및 성능 평가

---

## 6. 주요 결과

### CT Segmentation

#### 학습 조건

| 항목 | 설정 |
|--------|--------|
| Backbone | MobileNet |
| Input Size | 512×512 |
| Epoch | 100 |
| Batch Size | 16 |
| Learning Rate | 0.001 |
| Scheduler | Poly LR |
| Weight Decay | 0.0001 |

#### 성능 결과

| 지표 | 결과 |
|--------|--------|
| Mean IoU | 0.8226 |
| Mean Dice Score | 0.8900 |
| Pixel Accuracy | 0.9800 |

#### 정성 평가

- Battery Outline 안정적 검출
- Porosity 검출 가능
- Resin Overflow 검출 가능
- 결함 위치 Mask 시각화 가능

### Outline Segmentation

| 항목 | 결과 |
|--------|--------|
| Validation mIoU | 0.5069 |

- Battery Outline은 비교적 안정적으로 검출
- Damaged, Pollution은 검출 난도가 높음

---

## 7. 결과 해석

- CT 데이터에서 mIoU 0.8226, Dice Score 0.89를 달성
- Battery Outline과 결함 영역을 효과적으로 분리
- 결함 위치를 픽셀 단위로 시각화 가능
- 외관 데이터는 작은 결함 영역과 데이터 불균형의 영향으로 상대적으로 낮은 성능을 보임

---

## 8. 최종 적용 여부

- CT 내부 결함 분석 모델로 활용
- Segmentation Mask 기반 결함 시각화 수행
- 정상/비정상 판정 기능 적용

---

## 9. 한계 및 개선점

- 원본 이미지(최대 4000×4000)를 512×512로 Resize하여 학습함에 따라 일부 작은 결함 정보가 손실될 가능성이 존재하였다.
- 프로젝트 기간 및 GPU 자원의 한계로 인해 충분한 Epoch와 다양한 하이퍼파라미터 실험을 수행하지 못하였다.
- Xception Backbone은 높은 연산량으로 인해 반복 실험이 어려웠으며, 최종적으로 MobileNet Backbone을 적용하였다.
- Resin Overflow, Damaged 등 일부 클래스는 데이터 수가 적어 클래스 불균형 문제가 존재하였다.
- 향후 고성능 GPU 환경과 고해상도 입력 기반 학습을 수행할 경우 추가적인 성능 향상을 기대할 수 있다.
- 향후에는 고해상도 이미지를 Patch 단위로 분할하여 학습하는 방식도 검토할 수 있으며, 작은 결함에 대한 검출 성능 향상을 기대할 수 있다.

---

## 10. 관련 링크

- 참고 자료 : https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&searchKeyword=%EB%B0%B0%ED%84%B0%EB%A6%AC%20%EB%B6%88%EB%9F%89%20%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EB%8D%B0%EC%9D%B4%ED%84%B0&aihubDataSe=data&dataSetSn=71687