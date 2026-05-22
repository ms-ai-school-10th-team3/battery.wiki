<p align="center">
  <img src="assets/wiki-banner.png" width="900" alt="Battery Defect Detection AI Banner">
</p>

<div align="center">

# Battery Defect Detection AI

### AI-based Exterior & CT Battery Defect Inspection System

배터리 외관 이미지와 CT 이미지를 기반으로 결함을 분석하고,  
모델 실험 결과와 최종 서비스 적용 과정을 정리한 프로젝트 Wiki입니다.

<br>

![Python](https://img.shields.io/badge/Python-3.11-3776AB)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B)
![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4)
![Custom Vision](https://img.shields.io/badge/Azure-Custom_Vision-0078D4)
![MobileNetV2](https://img.shields.io/badge/Model-MobileNetV2-43A047)
![ResNet18](https://img.shields.io/badge/Model-ResNet18-1E88E5)
![YOLO](https://img.shields.io/badge/Segmentation-YOLO-FBC02D)
![DeepLab](https://img.shields.io/badge/Segmentation-DeepLab-8E24AA)

<br>

[Repository](https://github.com/ms-ai-school-10th-team3/battery) ·
[Model Experiments](03-Model-Experiments) ·
[Model Comparison](05-Model-Comparison) ·
[Demo & Results](09-Demo-Results)

</div>

---

## Project Summary

본 프로젝트는 배터리 품질 검사 과정에서 발생할 수 있는 **외관 결함**과 **내부 CT 결함**을 AI 모델로 분석하는 것을 목표로 합니다.

외관 이미지와 CT 이미지를 기반으로 다양한 모델을 실험하였으며, 각 모델의 성능과 한계를 비교하여 최종 서비스 적용 모델을 선정했습니다.

또한 **Streamlit 기반 웹 서비스**와 **Azure 연동**을 통해 사용자가 이미지를 업로드하고 검사 결과를 확인할 수 있는 프로토타입을 구현했습니다.

---

## Key Features

| Feature | Description |
|---|---|
| Exterior Inspection | 배터리 외관 이미지 기반 정상/불량 및 결함 유형 분석 |
| CT Inspection | CT 이미지 기반 내부 결함 분석 |
| Model Experiments | Custom Vision, MobileNetV2, ResNet18, YOLO Segmentation, MobileNet + DeepLab 실험 |
| Model Comparison | Classification 모델과 Segmentation 모델을 구분하여 성능 비교 |
| Web Service | Streamlit 기반 이미지 업로드 및 검사 결과 확인 서비스 |
| Deployment & Integration | GitHub 연동, Azure 배포, Custom Vision API 연동 과정 정리 |

---

## Wiki Navigation

### Project & Dataset

| Page | Description |
|---|---|
| [01. Project Overview](01-Project-Overview) | 프로젝트 배경, 목표, 전체 흐름 |
| [02. Dataset](02-Dataset) | 데이터셋 구성, 전처리, 라벨 구조 |

### Model Experiments

| Model | Page | Description |
|---|---|---|
| Custom Vision | [03-1. Custom Vision](03-1-Custom-Vision) | Azure Custom Vision 기반 분류 및 탐지 실험 |
| Custom Vision Classification | [Classification](03-1-1-Custom-Vision-Classification) | 외관 이미지 기반 결함 분류 실험 |
| Custom Vision Object Detection | [Object Detection](03-1-2-Custom-Vision-Object-Detection) | 외관 결함 위치 탐지 실험 |
| MobileNetV2 | [03-2. MobileNetV2](03-2-MobileNetV2) | 외관/CT 이미지 분류 베이스라인 |
| ResNet18 | [03-3. ResNet18](03-3-ResNet18) | MobileNetV2와 비교하기 위한 분류 모델 |
| YOLO Segmentation | [03-4. YOLO Segmentation](03-4-YOLO-Segmentation) | 결함 위치 mask 시각화 및 segmentation 실험 |
| MobileNet + DeepLab | [03-5. MobileNet + DeepLab](03-5-MobileNet-DeepLab) | segmentation 기반 결함 영역 분석 실험 |

### Final Selection & Service

| Page | Description |
|---|---|
| [04. Final Model Selection](04-Final-Model-Selection) | 최종 서비스 적용 모델과 미적용 모델의 선택 근거 |
| [05. Model Comparison](05-Model-Comparison) | 모델별 성능 비교 및 해석 |
| [Classification Model Comparison](05-1-Classification-Model-Comparison) | Classification 모델 성능 비교 |
| [Segmentation Model Comparison](05-2-Segmentation-Model-Comparison) | Segmentation 모델 성능 비교 |
| [06. Service Architecture](06-Service-Architecture) | 전체 서비스 구조 및 데이터 흐름 |
| [07. Deployment & Integration](07-Deployment-Integration) | Streamlit, Azure, GitHub 연동 및 배포 과정 |
| [08. Troubleshooting](08-Troubleshooting) | 개발 및 배포 과정에서 발생한 문제와 해결 방법 |
| [09. Demo & Results](09-Demo-Results) | 최종 데모 화면, 결과 이미지, 시연 자료 |
| [10. Retrospective](10-Retrospective) | 프로젝트 회고 및 개선 방향 |

---

## Model Experiment Summary

| Model | Type | Main Purpose | Status |
|---|---|---|---|
| Custom Vision | Classification / Object Detection | 외관 이미지 기반 결함 분류 및 탐지 실험 | 실험 및 서비스 연동 검토 |
| MobileNetV2 | Classification | 외관/CT 이미지 분류 베이스라인 | 실험 완료 |
| ResNet18 | Classification | MobileNetV2와 비교하기 위한 분류 모델 | 실험 완료 |
| YOLO Segmentation | Segmentation | 결함 위치 mask 시각화 및 segmentation 실험 | 실험 완료, 최종 MVP 미반영 |
| MobileNet + DeepLab | Segmentation | 결함 영역 분석 및 segmentation 실험 | 실험 완료, 최종 MVP 미반영 |

---

## Documentation Flow

각 모델은 다음 흐름을 기준으로 정리합니다.

```text
착안 → 가설/예상 → 테스트 → 결과 → 채택 여부 → 한계 및 개선점