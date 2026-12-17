# FastAPI Web App

**FastAPI + Zero-Build React 풀스택 스타터**

`npm`이나 번들러 빌드 단계 없이 즉시 구동할 수 있도록 **FastAPI** 백엔드와 단일 파일 **React 18(UMD + `htm`)** 프론트엔드를 하나로 묶은 경량 웹 애플리케이션 스타터입니다. 인메모리 CRUD API와 스모크·수명주기 테스트(`pytest`)가 기본 포함되어 있어 프로토타입이나 내부 도구의 출발점으로 바로 활용할 수 있습니다.

[아키텍처 특징](#아키텍처-특징) · [빠른 실행](#빠른-실행) · [API 명세](#api-명세) · [프로젝트 구조 및 확장](#프로젝트-구조-및-확장)

## 아키텍처 특징

```mermaid
flowchart LR
  Browser["Browser (React 18 UMD + htm)"] -- "GET /" --> Static["app/static/index.html"]
  Browser -- "REST JSON (/api/*)" --> FastAPI["FastAPI (app/main.py)"]
  FastAPI --> Health["GET /api/health"]
  FastAPI --> Items["CRUD /api/items (in-memory store)"]
  Pytest["pytest + TestClient"] -. "검증" .-> FastAPI
```

1. **프론트엔드 빌드 파이프라인 제로**: [`app/static/index.html`](app/static/index.html) 한 파일에서 UMD React 18과 `htm` 태그 템플릿을 로드해 Node.js 툴체인 없이 컴포넌트 기반 UI를 렌더링합니다.
2. **단일 프로세스 서빙**: [`app/main.py`](app/main.py)가 REST 라우터(`/api/health`, `/api/items`)와 정적 UI(`/`), 자동 생성되는 OpenAPI 문서(`/docs`)를 한 포트에서 함께 제공합니다.
3. **즉시 교체 가능한 저장소 계층**: [`app/api/items.py`](app/api/items.py)가 인프로세스 메모리 저장소로 동작해 별도 DB 설치 없이 바로 실행되며, HTTP 계약을 유지한 채 SQLAlchemy·SQLModel·PostgreSQL 등으로 내부 구현만 교체할 수 있습니다.

## 빠른 실행

Python 3.10 이상(3.14 권장) 환경에서 가상환경을 만들고 의존성을 설치한 뒤 서버를 띄웁니다.

### macOS / Linux (또는 Git Bash)

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

./run.sh                 # http://localhost:8000 (자동 리로드 활성화)
PORT=9000 ./run.sh       # 포트 변경 시
```

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\uvicorn app.main:app --reload --port 8000
```

- **웹 UI**: `http://localhost:8000/`
- **Swagger API 문서**: `http://localhost:8000/docs`
- **헬스체크**: `http://localhost:8000/api/health`

### 테스트 실행

[`tests/test_app.py`](tests/test_app.py)에서 헬스체크 및 아이템 생성·조회·수정·삭제 전체 수명주기를 검증합니다.

```bash
pytest -q
```

## API 명세

| Method | Path | 역할 |
| --- | --- | --- |
| `GET` | `/api/health` | 서비스 상태 및 버전 확인 |
| `GET` | `/api/items` | 전체 항목 목록 조회 |
| `GET` | `/api/items/{id}` | 단일 항목 상세 조회 |
| `POST` | `/api/items` | 새 항목 생성 |
| `PATCH` | `/api/items/{id}` | 항목 제목·완료 여부 수정 |
| `DELETE` | `/api/items/{id}` | 항목 삭제 |

## 프로젝트 구조 및 확장

- [`app/main.py`](app/main.py): FastAPI 앱 초기화, API 라우터 연결, 정적 파일 및 루트 인덱스 마운트
- [`app/api/health.py`](app/api/health.py) · [`app/api/items.py`](app/api/items.py): 상태 점검 엔드포인트와 인메모리 CRUD 라우터
- [`app/static/index.html`](app/static/index.html): 다크 테마 기반 Zero-Build React 할 일 관리 UI
- [`tests/test_app.py`](tests/test_app.py): FastAPI `TestClient` 기반 통합 테스트
- [`run.sh`](run.sh) · [`requirements.txt`](requirements.txt): 개발 서버 실행 스크립트 및 최소 패키지 목록(`fastapi`, `uvicorn[standard]`, `httpx`, `pytest`)
