# Battery Defect Detection AI Project

> AI 기반 배터리 외관 및 CT 이미지 결함 분석 프로젝트  
> 배터리 이미지 데이터를 활용하여 정상/불량 여부를 판단하고, 모델별 실험 결과와 서비스 적용 과정을 정리합니다.

---

## Project Summary

본 프로젝트는 배터리 품질 검사 과정에서 발생할 수 있는 외관 결함과 내부 CT 결함을 AI 모델로 분석하는 것을 목표로 합니다.

외관 이미지와 CT 이미지를 기반으로 다양한 모델을 실험하였으며, 각 모델의 성능과 한계를 비교하여 최종 서비스 적용 모델을 선정했습니다.  
또한 Streamlit 기반 웹 서비스와 Azure 연동을 통해 사용자가 이미지를 업로드하고 검사 결과를 확인할 수 있는 프로토타입을 구현했습니다.

---

## Key Features

| Category | Description |
|---|---|
| Exterior Inspection | 배터리 외관 이미지 기반 정상/불량 및 결함 유형 분석 |
| CT Inspection | CT 이미지 기반 내부 결함 분석 |
| Model Experiments | Custom Vision, MobileNetV2, ResNet18, YOLO Segmentation, MobileNet + DeepLab 실험 |
| Model Comparison | Classification 모델과 Segmentation 모델을 구분하여 성능 비교 |
| Web Service | Streamlit 기반 검사 서비스 구현 |
| Deployment | GitHub 연동 및 Azure 기반 배포/통합 과정 정리 |

---

## Wiki Structure

### 1. Project & Dataset

- [01. Project Overview](01-Project-Overview)
- [02. Dataset](02-Dataset)

### 2. Model Experiments

- [03. Model Experiments](03-Model-Experiments)
  - [03-1. Custom Vision](03-1-Custom-Vision)
  - [03-2. MobileNetV2](03-2-MobileNetV2)
  - [03-3. ResNet18](03-3-ResNet18)
  - [03-4. YOLO Segmentation](03-4-YOLO-Segmentation)
  - [03-5. MobileNet + DeepLab](03-5-MobileNet-DeepLab)

### 3. Final Selection & Comparison

- [04. Final Model Selection](04-Final-Model-Selection)
- [05. Model Comparison](05-Model-Comparison)
  - [Classification Model Comparison](05-1-Classification-Model-Comparison)
  - [Segmentation Model Comparison](05-2-Segmentation-Model-Comparison)

### 4. Service & Deployment

- [06. Service Architecture](06-Service-Architecture)
- [07. Deployment & Integration](07-Deployment-Integration)
- [08. Troubleshooting](08-Troubleshooting)

### 5. Results & Retrospective

- [09. Demo & Results](09-Demo-Results)
- [10. Retrospective](10-Retrospective)

---

## Model Experiment Summary

| Model | Main Purpose | Status |
|---|---|---|
| Custom Vision | 외관 이미지 기반 Classification / Object Detection 실험 | 실험 및 서비스 연동 검토 |
| MobileNetV2 | 외관/CT 이미지 Classification 베이스라인 | 실험 완료 |
| ResNet18 | 외관/CT 이미지 Classification 비교 모델 | 실험 완료 |
| YOLO Segmentation | 결함 위치 mask 시각화 및 segmentation 실험 | 실험 완료, 최종 MVP 미반영 |
| MobileNet + DeepLab | Segmentation 기반 결함 영역 분석 | 실험 완료, 최종 MVP 미반영 |

---

## Documentation Goal

이 Wiki는 단순한 결과 정리가 아니라, 프로젝트 과정에서 진행한 모델 실험과 선택 근거를 구조화하기 위한 문서입니다.

각 모델은 다음 흐름을 기준으로 정리합니다.

```text
착안 → 가설/예상 → 테스트 → 결과 → 채택 여부 → 한계 및 개선점

| Type              | Link                                                          |
| ----------------- | ------------------------------------------------------------- |
| GitHub Repository | [battery](https://github.com/ms-ai-school-10th-team3/battery) |
| Wiki Home         | [Home](Home)                                                  |
| Demo Service      | 추후 추가                                                         |
| Presentation      | 추후 추가                                                         |
| Demo Video        | 추후 추가                                                         |
