# Custom Vision Object Detection

## 1. 실험 목적

배터리 외관 이미지에서 결함 여부뿐만 아니라 결함 위치를 탐지하기 위해 Custom Vision Object Detection을 적용하였다.

## 2. 착안

Object Detection은 이미지 내 결함 위치를 bounding box 형태로 표시할 수 있어, 단순 classification보다 최종 서비스 화면에서 사용자가 결과를 직관적으로 이해하기 쉽다고 판단하였다.

## 3. 최종 적용 여부

Custom Vision Object Detection은 최종 MVP의 외관 검사 모델로 적용하였다.

## 4. 선택 이유

- Azure Custom Vision API 형태로 Streamlit 서비스와 연동하기 용이함
- 외관 결함 위치를 시각적으로 표시할 수 있음
- 빠른 프로토타입 구현에 적합함
- 최종 서비스의 외관 검사 흐름과 잘 맞음