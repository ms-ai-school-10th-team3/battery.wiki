# 08. 트러블슈팅

## 1. Streamlit 화면 백화 문제

| 항목 | 내용 |
|---|---|
| 문제 | Streamlit 화면이 정상 렌더링되지 않고 전체 화면이 하얗게 표시됨 |
| 원인 | HTML 함수에서 사용한 클래스명과 CSS 선언부의 클래스명이 일치하지 않아 DOM 렌더링 오류 발생 |
| 해결 | `exterior_inspection.py`의 CSS 클래스명과 HTML 클래스명을 대조하여 `log-table-row` 등 클래스명을 일치시킴 |
| 결과 | 화면 정상 렌더링 복구 |

---

## 2. 리팩토링 중 본문 로직 누락

| 항목 | 내용 |
|---|---|
| 문제 | 코드 정리 과정에서 결과 탭과 실시간 이력 테이블 등 주요 비즈니스 로직이 누락됨 |
| 원인 | 리팩토링 과정에서 약 100여 줄의 본문 로직이 제거됨 |
| 해결 | 기존 소스코드와 비교하여 분석 결과 생성기와 화면 구성 로직을 복구 |
| 결과 | 대시보드 기능 정상화 |

---

## 3. Custom Vision API 401 Unauthorized

| 항목 | 내용 |
|---|---|
| 문제 | Custom Vision API 호출 시 401 Unauthorized 에러 발생 |
| 원인 | Prediction Key가 아닌 Training Key를 사용했고, 이미지 파일 전송용 endpoint가 아닌 `/url` endpoint를 사용함 |
| 해결 | Azure Cloud Shell에서 CustomVision.Prediction 전용 키를 확인하고 API URL 끝을 `/image`로 수정 |
| 결과 | Custom Vision API 정상 호출 성공 |

---

## 4. 로컬 라이브러리 및 이미지 경로 미매칭

| 항목 | 내용 |
|---|---|
| 문제 | 로컬 DB 연결 및 이미지 경로 오류 발생 |
| 원인 | `pyodbc` 미설치 및 코드 내 이미지 경로가 다른 PC 경로로 고정되어 있음 |
| 해결 | `pip install`로 필요한 패키지를 설치하고 `LOCAL_IMAGE_DIR`을 현재 PC 경로로 수정 |
| 결과 | 로컬 환경에서 이미지 매칭 및 실행 정상화 |

---

## 5. GitHub 403 권한 거부

| 항목 | 내용 |
|---|---|
| 문제 | 팀 공용 레포지토리 push 시 403 권한 거부 발생 |
| 원인 | 개인 연습용 저장소 주소가 origin으로 연결되어 있었고, Windows 자격 증명에 이전 GitHub 계정 정보가 남아 있었음 |
| 해결 | `git remote remove origin` 후 팀 레포지토리 주소를 재등록하고, Windows 자격 증명 관리자에서 기존 GitHub 정보를 삭제한 뒤 브라우저 인증 진행 |
| 결과 | 개인 브랜치 push 및 Pull Request 제출 완료 |