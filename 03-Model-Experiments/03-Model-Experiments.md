# 03. 모델 실험 기록

본 문서는 프로젝트 과정에서 실험한 모델들의 착안점, 가설, 테스트 과정, 결과, 최종 채택 여부를 정리하기 위한 페이지입니다.

최종 서비스에 적용된 모델뿐만 아니라, 적용되지 않은 모델도 실험 의미와 미채택 이유를 함께 기록합니다.

---

## 작성 기준

각 모델은 아래 흐름으로 정리합니다.

**착안 → 가설/예상 → 사용 데이터 → 테스트 과정 → 주요 결과 → 최종 적용 여부 → 한계 및 개선점**

---

## 모델 목록

| 모델 | 담당 내용 | 문서 |
|---|---|---|
| Custom Vision | Classification / Object Detection | [03-1. Custom Vision](03-1-Custom-Vision) |
| MobileNetV2 | Classification | [03-2. MobileNetV2](03-2-MobileNetV2) |
| ResNet18 | Classification | [03-3. ResNet18](03-3-ResNet18) |
| YOLO Segmentation | Segmentation | [03-4. YOLO Segmentation](03-4-YOLO-Segmentation) |
| MobileNet + DeepLab | Segmentation | [03-5. MobileNet + DeepLab](03-5-MobileNet-DeepLab) |

---

## 작성 안내

각 모델 페이지에는 아래 내용을 중심으로 작성합니다.

| 항목 | 작성 내용 |
|---|---|
| 착안 | 해당 모델을 선택하거나 실험한 이유 |
| 가설 / 예상 | 실험 전 기대했던 장점 또는 예상 결과 |
| 사용 데이터 | 사용한 데이터셋, 이미지 종류, 라벨 구조 |
| 테스트 과정 | 학습 방식, 주요 설정, 실험 흐름 |
| 주요 결과 | Accuracy, F1-score, mAP, IoU, Dice Score 등 |
| 최종 적용 여부 | 최종 서비스 적용 / 미적용 / 비교 실험용 여부 |
| 한계 및 개선점 | 데이터 불균형, 성능 한계, 추후 개선 방향 |