# 03-1. Custom Vision

## 1. 실험 목적

Azure Custom Vision을 활용하여 배터리 외관 이미지 기반 결함 분류 및 객체 탐지 실험을 진행하였다.

본 실험의 목적은 대량의 외관 이미지 데이터를 Custom Vision에 업로드하고, 결함 태그 기반 학습을 통해 외관 검사 모델을 빠르게 구축하는 것이었다.

---

## 2. 착안

Custom Vision은 별도의 복잡한 모델 구현 없이 이미지 분류 및 객체 탐지 모델을 빠르게 학습할 수 있고, 학습된 모델을 API 형태로 서비스와 연동할 수 있다는 장점이 있다.

따라서 외관 검사 모델의 빠른 프로토타입 구축과 Streamlit 서비스 연동 가능성을 확인하기 위해 Custom Vision을 실험하였다.

---

## 3. 사용 데이터

- 데이터 규모: 외관 이미지 약 5,000장
- 라벨 데이터: `out_data5K.csv`
- 결함 태그: `Pollution`, `Damaged` 등
- 목적: 외관 이미지 기반 결함 분류 및 탐지

CSV 파일에 기록된 라벨 정보와 실제 로컬 이미지 파일의 매칭 여부를 검증한 뒤, Azure Custom Vision에 업로드하였다.

---

## 4. 테스트 과정

### 데이터 정제

- 대용량 이미지 데이터셋 중 학습에 사용할 5,000장 규모의 이미지 정리
- CMD 기반 CLI 명령어를 활용하여 파일 구조 확인 및 불필요한 파일 제거
- CSV 라벨 데이터와 로컬 이미지 파일 간 매칭 검증

### Custom Vision 업로드 및 학습

- 기존 Custom Vision 프로젝트 내 불필요한 이미지와 태그 삭제
- `upload_data.py` 스크립트를 수정하여 이미지와 라벨을 API 기반으로 자동 업로드
- 업로드된 이미지와 태그를 기반으로 반복 학습 진행
- 학습 Iteration을 비교하여 외관 결함 판독률이 높은 모델을 검토

---

## 5. 주요 결과

- 5,000장 규모의 외관 이미지와 CSV 라벨 데이터를 Custom Vision에 자동 업로드하는 파이프라인을 구축하였다.
- Azure Custom Vision 기반 외관 검사 모델을 학습하고, API 연동 가능성을 확인하였다.
- 최종 서비스에서는 Classification보다 결함 위치를 확인할 수 있는 Object Detection 방식을 우선 적용하였다.

---

## 6. 최종 적용 여부

| 항목 | 적용 여부 | 설명 |
|---|---|---|
| Custom Vision Classification | 미적용 | 외관 결함 분류 실험은 진행했으나, 최종 서비스에서는 결함 위치 탐지가 가능한 Object Detection을 우선 적용 |
| Custom Vision Object Detection | 적용 | 외관 검사에서 결함 위치를 탐지하고 Streamlit 서비스와 API 연동하기 위해 최종 적용 |

---

## 7. 한계 및 개선점

- Custom Vision 모델의 성능은 업로드된 데이터 품질과 라벨 정확도에 영향을 받는다.
- 소수 결함 클래스의 경우 충분한 데이터 확보가 필요하다.
- 추후에는 Object Detection 결과를 사용자 화면에서 더 직관적으로 시각화하는 방향으로 개선할 수 있다.

---

## 8. 관련 링크

- Custom Vision Classification: [03-1-1. Custom Vision Classification](03-1-1-Custom-Vision-Classification)
- Custom Vision Object Detection: [03-1-2. Custom Vision Object Detection](03-1-2-Custom-Vision-Object-Detection)