# Custom Vision Classification

## 1. 실험 목적

외관 이미지 기반으로 배터리 결함 유형을 분류하기 위해 Custom Vision Classification을 실험하였다.

## 2. 최종 적용 여부

Custom Vision Classification은 실험은 진행했으나, 최종 서비스에는 적용하지 않았다.

최종 외관 검사에서는 단순 분류보다 결함 위치 확인이 가능한 Object Detection 방식이 더 적합하다고 판단하여 Custom Vision Object Detection을 적용하였다.

## 3. 미적용 이유

- 결함 유형 분류는 가능하지만 결함 위치를 직접 표시하기 어렵다.
- 최종 서비스에서는 사용자가 이미지에서 결함 위치를 확인하는 것이 중요했다.
- 따라서 외관 검사에서는 Object Detection 방식을 우선 적용하였다.