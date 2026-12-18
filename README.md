# Sentencify

Bookend 문장교정 서비스에 개인화 추천을 붙인 팀 프로젝트 (2025.10–12, 팀 5명, 이어드림스쿨 기업 연계, 최우수상).
사용자가 카테고리를 고르지 않아도 문장만으로 카테고리와 교정 강도를 판단해, 카테고리 6개 × 교정 강도 3단계에 맞춘 교정안 3개를 제시한다.

## 내 역할 (김기재)

- **로그 분석 → 기능 제안**: Bookend 서비스 로그에서 카테고리를 고른 사용자의 사용량이 10배, 접속일수가 +20일인 것을 확인하고 카테고리 자동 추천을 제안
- **기준 데이터**: 기사 24만 건, 보고서·논문 4천 건을 수집·정제해 카테고리 판단 기준 데이터 구축
- **프롬프트 설계**: 카테고리 6개 × 교정 강도 3단계 가이드를 코드와 분리해 설계
- **파이프라인 단순화 제안·설계**: 데이터 규모에 비해 과한 Kafka를 실행 구성에서 빼고 ETL 워커로 바꾸는 구조를 제안·설계 (구현은 팀원 담당). 구성 요소 4개→3개, 팀 전원 로컬 실행 가능
- **사용자 평가**: 기자·마케터·공무원 7명 평가에서 긍정 5명(71%), 평균 4.0/5점. 긴 학술 텍스트가 기사체로 교정되는 한계도 기록

기술 스택: FastAPI, MongoDB, Qdrant, Redis, Docker, Streamlit, Vite, OpenAI/Gemini

## 실행 방법

### 1. Prerequisites
* **Docker Desktop**이 설치되어 있어야 합니다.

### 2. Setup Data
* 제공된 `data` 폴더를 프로젝트 루트 디렉토리(sentencify-mvp/)에 위치시켜 주세요.

### 3. Run Application
API 키는 `.env.example`을 `.env`로 복사해 넣거나, 실행 스크립트가 물어볼 때 입력하세요. 실제 키를 코드나 README에 적어 커밋하지 마세요.

OS 환경에 맞는 스크립트를 실행해 주세요.

* **Windows** (약 10분 소요)
  ```powershell
  ./run_local_docker.ps1
  ```
* **macOS / Linux** (약 5분 소요)
  ```Bash
  ./run_local_docker.sh
  ```
  
### 4. 사용 시작
API 서버 로그에 다음 메시지가 출력되면 사용이 가능합니다.

* Application startup complete.
  
### 5. Access Services
| Service      | URL                     | Description              |
|-------------|-------------------------|--------------------------|
| Frontend    | http://localhost:5173    | 문장 교정 에디터 메인     |
| Dashboard   | http://localhost:8501    | 데이터 모니터링 대시보드  |
| Backend Docs| http://localhost:8000/docs | API 명세서 (Swagger) |
