<div align="center">

# skala_python

**SKALA Python 데이터 처리·분석과 PostgreSQL SQL 실습 모음**

스트리밍 집계, 데이터 검증, 비동기 수집, 데이터 정제, 처리 엔진 비교를 차례로 익히고 종합실습과 SQL 튜닝까지 이어 간 기록이다

<img alt="pandas 3.0" src="https://img.shields.io/badge/pandas-3.0.3-150458?style=flat-square&logo=pandas&logoColor=white">
<img alt="Polars 1.42" src="https://img.shields.io/badge/Polars-1.42.1-CD792C?style=flat-square&logo=polars&logoColor=white">
<img alt="DuckDB 1.5" src="https://img.shields.io/badge/DuckDB-1.5.4-111113?style=flat-square&logo=duckdb&logoColor=FFF000">
<img alt="Pydantic 2.13" src="https://img.shields.io/badge/Pydantic-2.13.4-E92063?style=flat-square&logo=pydantic&logoColor=white">
<img alt="scikit-learn 1.9" src="https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img alt="pytest 9.1" src="https://img.shields.io/badge/pytest-9.1.1-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-SQL%20실습-4169E1?style=flat-square&logo=postgresql&logoColor=white">

[소개](#소개) · [실습 구성](#실습-구성) · [화면](#화면) · [데이터 모델](#데이터-모델) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [검증](#검증) · [측정 기록](#측정-기록) · [상세 문서](#상세-문서) · [개발 타임라인](#개발-타임라인)

</div>

## 소개

SKALA 교육 과정에서 진행한 Python 데이터 처리·분석 실습과 PostgreSQL SQL 실습을 모은 저장소다. 앞 실습에서 익힌 방법을 뒤 실습에서 다시 쓰기도 했다. 예를 들어 종합실습 1은 실습 2의 데이터 검증과 실습 3의 비동기 수집을 ETL(추출·변환·적재) 파이프라인 하나로 묶고 pytest로 확인한 것이다.

실습마다 폴더를 나누었다. Python 실습·종합실습·추가 과제는 폴더의 README에 실행 방법과 결과를, SQL 실습은 보고서에 쿼리와 설명을 적었다. 추가 과제 1을 뺀 나머지 README에는 잘된 점과 아쉬운 점도 남겼다.

> [!NOTE]
> - 수업 실습 결과물이며 운영 서비스가 아니다.
> - 실습 1·2·4·5와 종합실습 2·3의 입력은 `python_data/generate_data.py`가 seed 42로 만든 합성 데이터다. 실습 3과 종합실습 1은 스크립트 안의 모의 데이터를 쓴다. 그래서 외부 네트워크 없이 같은 데이터로 다시 실행할 수 있다.
> - 저장소에 넣지 않은 입력 파일이 두 개 있다. `data-project/sales_100k.csv`는 GitHub 권장 용량 50MB를 넘고, 추가 과제 2의 넷플릭스 시청 기록은 개인 데이터다. 이 파일을 쓰는 스크립트는 파일을 따로 준비해야 실행된다.

## 실습 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/python-labs-dark.png">
  <img src="docs/images/python-labs.png" alt="Python 실습의 데이터와 재사용 관계. python_data의 합성 데이터가 실습 1·2·4·5와 종합실습 2의 입력이 되고, 실습 2·3이 종합실습 1로, 실습 4의 정제 규칙이 종합실습 3으로 이어진다" width="100%">
</picture>

| 묶음 | 폴더 | 내용 | 문서 |
| --- | --- | --- | --- |
| Python 실습 | [`ex01_streaming_agg`](ex01_streaming_agg/) | 제너레이터로 `web_logs.csv`(20만 행)를 한 번만 순회하며 상태코드·경로·시간대·IP별 집계 | [README](ex01_streaming_agg/README.md) |
| | [`ex02_pydantic_validation`](ex02_pydantic_validation/) | Pydantic v2 중첩 스키마로 `api_response.json`을 검증해 유효·오염 데이터 분리 | [README](ex02_pydantic_validation/README.md) |
| | [`ex03_async_collector`](ex03_async_collector/) | asyncio와 Semaphore(동시 요청 수 제한)를 쓴 비동기 수집기. 타임아웃, 간격을 늘려 가는 재시도(지수 백오프), 끝내 실패한 항목을 따로 저장하는 dead-letter 처리 | [README](ex03_async_collector/README.md) |
| | [`ex04_pandas_cleaning`](ex04_pandas_cleaning/) | pandas로 `sales_raw.csv` 정제(타입 정규화, 결측·이상치 처리) 후 집계, Copy-on-Write 확인 | [README](ex04_pandas_cleaning/README.md) |
| | [`ex05_polars_duckdb`](ex05_polars_duckdb/) | 같은 질의를 pandas·Polars·DuckDB로 실행해 결과 일치를 검증한 뒤 실행 시간 비교 | [README](ex05_polars_duckdb/README.md) |
| 종합실습 | [`capstone01_async_etl`](capstone01_async_etl/) | 비동기 수집과 Pydantic 검증을 ETL 파이프라인으로 묶고 pytest로 확인 | [README](capstone01_async_etl/README.md) |
| | [`capstone02_eda_ml`](capstone02_eda_ml/) | `telco_churn.csv` 이탈 예측: EDA → 시각화 → 통계 검정 → scikit-learn Pipeline | [README](capstone02_eda_ml/README.md) |
| | [`capstone03_automation`](capstone03_automation/) | 정제·집계 결과로 Jinja2 HTML 리포트 생성. 한 번 실행, 일정 간격 반복, `schedule` 예약 실행 중에서 고른다 | [README](capstone03_automation/README.md) |
| 추가 과제 | [`advanced01_text_rpg`](advanced01_text_rpg/) | 표준 라이브러리만 쓰는 텍스트 RPG. 밸런스 값은 `data/*.json`으로 조절 | [README](advanced01_text_rpg/README.md) |
| | [`advanced02_netflix_analysis`](advanced02_netflix_analysis/) | 본인 넷플릭스 시청 기록 분석(pandas·Polars 교차검증, 시각화, 통계 검정, 리포트) | [README](advanced02_netflix_analysis/README.md) |
| SQL 실습 | [`db01_academic_management`](db01_academic_management/) | 학사관리시스템 DB 설계(5개 테이블, ERD)와 DDL·DML·조회 쿼리 | [보고서](db01_academic_management/report/academic_report.md) |
| | [`db02_campushub_join_lab`](db02_campushub_join_lab/) | JOIN, 서브쿼리, 윈도우 함수, `WITH RECURSIVE` 등 25개 문항 | [보고서](db02_campushub_join_lab/report/campushub_report.md) |
| | [`db03_ecommerce_lab`](db03_ecommerce_lab/) | E-Commerce 스키마에서 분석 쿼리 10개의 튜닝 전후 `EXPLAIN ANALYZE` 비교, Materialized View(결과를 저장해 두는 뷰), DBMS별 옵티마이저 조사 | [보고서](db03_ecommerce_lab/report/report.md), [옵티마이저](db03_ecommerce_lab/report/optimizer_report.md) |
| 수업 실습 | [`data-project`](data-project/) | 수업 실습 1~4와 Day1 종합실습 스크립트, 입력 데이터와 산출물 | [아래 표](#data-project) |

### data-project

스크립트 상단 docstring에 실습 목표가 있다.

| 파일 | 내용 |
| --- | --- |
| `광주_3반_박상명_Practice_1.py` | 실습 1. JSON 판매 데이터를 컴프리헨션, `Counter`, `defaultdict`, 제너레이터로 집계 |
| `광주_3반_박상명_Practice_2.py` | 실습 2. 예외 처리와 Pydantic 검증으로 정상·오류 데이터 분리, `valid_records.csv`·`errors.json` 저장 |
| `광주_3반_박상명_Practice_3.py` | 실습 3. `sales_100k.csv` EDA와 IQR 이상치 제거, pandas·Polars·DuckDB 집계 시간 비교 |
| `광주_3반_박상명.py` | 실습 4. 실습 3 결과를 이어받아 EDA 시각화 4종, t-검정·카이제곱, Ridge Pipeline 저장, Plotly 차트 |
| `광주_3반_박상명_Comprehensive_Practice_1.py` | Day1 종합실습. 공개 API 3개를 asyncio + httpx로 수집, Pydantic 검증, CSV·Parquet 저장 및 속도 비교 |
| `Python_Practice1_Data.json`, `Python_Practice2_Data.json` | 실습 1·2 입력 데이터 |
| `valid_records.csv`, `errors.json`, `weather.csv`, `weather.parquet`, `eda_4panel.png`, `regional_category_sales.html`, `sales_ridge_pipeline.joblib` | 스크립트 실행 산출물 |
| `requirements.txt` | 버전을 고정한 패키지 목록(`pip freeze` 형식) |

## 화면

각 폴더에 저장한 실행 결과 화면 가운데 네 장을 골랐다.

<table>
  <tr>
    <td width="50%"><img src="ex05_polars_duckdb/screenshot.png" alt="실습 5 실행 결과: 세 엔진 결과 일치 검증과 실행 시간"></td>
    <td width="50%"><img src="capstone01_async_etl/screenshot_pytest.png" alt="종합실습 1 pytest 실행 결과"></td>
  </tr>
  <tr>
    <td><b>실습 5</b> · pandas·Polars·DuckDB 결과 일치 검증과 실행 시간</td>
    <td><b>종합실습 1</b> · pytest 6개 통과</td>
  </tr>
  <tr>
    <td width="50%"><img src="capstone02_eda_ml/screenshot.png" alt="종합실습 2 실행 결과: EDA, 통계 검정, 모델 평가"></td>
    <td width="50%"><img src="advanced01_text_rpg/screenshot.png" alt="텍스트 RPG 실행 화면"></td>
  </tr>
  <tr>
    <td><b>종합실습 2</b> · EDA, 통계 검정, Pipeline 평가</td>
    <td><b>추가 과제 1</b> · 텍스트 RPG</td>
  </tr>
</table>

나머지 실습(실습 1~4, 종합실습 3)의 화면은 각 폴더의 `screenshot.png`에, SQL 실습 화면은 db01의 `report/screenshots/`와 db03의 `report/screenshot/`에 있다.

## 데이터 모델

SQL 실습은 모두 PostgreSQL에서 했고, 실습마다 스키마를 따로 만들었다.

| 실습 | 스키마 | 표 |
| --- | --- | --- |
| `db01` | `app` | `majors`, `professors`, `students`, `courses`, `enrollments` |
| `db02` | `lab` | `student`, `enroll`, `customers`, `orders`, `emp`(문항 중에 `course_owner`를 만든다) |
| `db03` | `ecom` | `country`, `customers`, `addresses`, `categories`, `products`, `product_prices`, `suppliers`, `product_suppliers`, `inventory`, `orders`, `order_items`, `payments`, `shipments`, `reviews` |

<p align="center"><img src="db01_academic_management/report/screenshots/erd.png" alt="db01 학사관리시스템 ERD. 학과, 교수, 학생, 과목, 수강 다섯 테이블과 관계" width="90%"></p>
<p align="center"><sub>db01 학사관리시스템 ERD(<a href="db01_academic_management/report/academic_report.md">보고서</a> 1.4절)</sub></p>

db03에서 쿼리 10개를 튜닝하며 쓴 방법이다. fan-out은 1:N 조인으로 행이 불어나는 것을 말한다.

| 패턴 | 해당 문항 |
| --- | --- |
| 인덱스 컬럼에 연산 적용 금지 → 원본 컬럼 비교 + 복합 인덱스 | Q1, Q3 |
| 상관 서브쿼리(N+1) → 윈도우 함수(Q4, Q6)나 `GROUP BY` 집계(Q8)로 단일 스캔 전환 | Q4, Q6, Q8 |
| 반복 조회되는 집계를 Materialized View로 사전 계산 | Q2 |
| 불필요한 fan-out·중복 스캔 제거(선집계, 서브쿼리 제거, UNION→CASE) | Q5, Q7, Q9 |
| 전체 스캔 후 필터링 → 대상 집합을 먼저 좁힌 뒤 재조회 | Q10 |

<sub>출처: [`db03_ecommerce_lab/report/report.md`](db03_ecommerce_lab/report/report.md). 문항마다 튜닝 전후 `EXPLAIN ANALYZE` 화면이 `report/screenshot/`에 있다.</sub>

## 저장소 구조

| 폴더 | 내용 |
| --- | --- |
| `ex01_*` ~ `ex05_*` | Python 실습 1~5. 폴더마다 `solution.py`, `README.md`, `screenshot.png` |
| `capstone01_*` ~ `capstone03_*` | 종합실습 1~3 |
| `advanced01_*`, `advanced02_*` | 추가 과제 |
| `db01_*` ~ `db03_*` | SQL 실습. `sql/`에 SQL 파일, `report/`에 보고서와 결과 화면(db02는 보고서만) |
| `data-project/` | 수업 실습 스크립트와 산출물, `requirements.txt` |
| `python_data/` | 실습 1·2·4·5와 종합실습 2·3이 쓰는 합성 데이터, 생성 스크립트 `generate_data.py` |
| `docs/images/` | 이 README의 그림. 원본 HTML은 `docs/images/diagrams/`에 있다 |

루트의 `.claude/`, `.vscode/`는 편집기·도구 설정 파일이다.

## 시작하기

저장소 루트에 가상환경 `.venv`를 만들고 그 안의 Python으로 실행한다. 하위 README의 실행 명령도 대부분 이 가상환경을 기준으로 적었다.

```bash
git clone https://github.com/SangMyeong5426/skala_python.git
cd skala_python
python3 -m venv .venv
.venv/bin/pip install -r data-project/requirements.txt
.venv/bin/pip install jinja2 schedule markdown
```

의존성 목록은 `data-project/requirements.txt` 하나뿐이다. 여기에 없는 `jinja2`(종합실습 3, 추가 과제 2), `schedule`(종합실습 3 schedule 모드), `markdown`(db03 보고서 빌드)은 따로 설치한다.

### Python 실습

저장소 루트에서 실행한다. 폴더별 옵션과 기대 결과는 각 README에 있다.

```bash
.venv/bin/python ex01_streaming_agg/solution.py          # ex02~ex05도 같은 형식
.venv/bin/python capstone01_async_etl/pipeline.py
.venv/bin/python capstone02_eda_ml/analysis.py
.venv/bin/python capstone03_automation/run_scheduler.py --mode once   # loop, schedule 모드도 있다
(cd advanced01_text_rpg && python3 text_rpg.py)
```

- 종합실습과 추가 과제 2의 결과 파일은 각 스크립트 폴더의 `output/`에 생긴다(커밋하지 않는다).
- `python_data/`의 CSV·JSON은 저장소에 들어 있다. 다시 만들려면 `.venv/bin/python python_data/generate_data.py`를 실행한다. 같은 폴더의 기존 파일을 덮어쓴다.

### data-project

입력·출력 파일을 상대 경로로 읽고 쓰므로 폴더 안에서 실행한다.

```bash
cd data-project
../.venv/bin/python 광주_3반_박상명_Practice_2.py
```

### SQL 실습

PostgreSQL에서 아래 순서대로 실행한다. 실행 위치와 주의사항은 각 SQL 파일 상단 주석에 있다.

- `db01`: `academic_ddl.sql` 상단 주석대로 DB와 `app` 스키마를 만든 뒤 `academic_ddl.sql` → `academic_dml.sql` → `academic_query.sql`
- `db02`: `01_role_db_setup.sql`(postgres DB에 관리자 계정으로 접속해, 파일 안의 비밀번호 자리를 바꾼 뒤 실행) → `02_schema_tables_data.sql`(`skala_db`에서) → `03_queries.sql`
- `db03`: `01_schema.sql` → `02_seed.sql` → `03_queries.sql`. `citext`, `btree_gist` 확장을 쓴다(스키마 파일 주석은 PostgreSQL 14 이상을 전제로 한다).

### 실행 후 자주 막히는 곳

| 증상 | 원인과 해결 |
| --- | --- |
| `python_data/generate_data.py 를 먼저 실행하세요.` | 입력 CSV·JSON이 없다. `python_data/generate_data.py`를 실행한다 |
| `Practice_3`, `광주_3반_박상명.py`가 파일을 못 찾음 | `sales_100k.csv`가 저장소에 없다. 따로 준비해 `data-project/`에 둔다 |
| `Comprehensive_Practice_1` 실패 | Open-Meteo, Countries.dev, ip-api를 호출하므로 인터넷 연결이 필요하다 |
| 그래프 한글이 깨짐 | 종합실습 2, 추가 과제 2, `광주_3반_박상명.py`는 한글 글꼴을 `AppleGothic`(macOS)으로 고정했다. 다른 OS에서는 글꼴 설정을 바꾼다 |
| 추가 과제 2가 CSV를 못 찾음 | 넷플릭스 계정의 프로필 > 시청 활동 > 다운로드에서 받아 `advanced02_netflix_analysis/data/NetflixViewingHistory.csv`로 둔다 |

## 검증

| 대상 | 명령 | 확인하는 것 |
| --- | --- | --- |
| 종합실습 1 | `(cd capstone01_async_etl && ../.venv/bin/python -m pytest -v)` | 테스트 6개. 카테고리 소문자 변환, 음수 가격 거부, 유효·무효 건수 합계, Parquet으로 저장한 뒤 다시 읽은 값, 요청한 id를 모두 가져오는지, 실행 요약 값 |
| 실습 1 | `.venv/bin/python ex01_streaming_agg/solution.py` | `reduce`로 센 총 요청 수가 `for` 루프로 센 값과 같은지 `assert`로 확인 |
| 실습 5 | `.venv/bin/python ex05_polars_duckdb/solution.py` | 세 엔진 결과가 같은지 `assert_frame_equal`로 확인한 뒤 시간을 잰다 |

## 측정 기록

각 폴더의 `README.md`에 기록한 실행 결과다. 시간은 실행하는 컴퓨터에 따라 달라진다.

| 실습 | 측정 | 값 |
| --- | --- | --- |
| 실습 1 | 전체 읽기(`readlines`) 대 제너레이터 메모리(`tracemalloc`) | 26.01MB 대 0.05MB |
| 실습 2 | 40건 검증 결과 | 유효 36건, 오염 4건 |
| 실습 3 | 60건 수집 시간, 동기 대 비동기 | 6.20초 → 1.73초(약 3.6배) |
| 실습 5 | 같은 질의 실행 시간(3회 중 최솟값) | Polars 15ms, DuckDB 78ms, pandas 291ms |
| 종합실습 1 | 파이프라인 요약 / pytest | 60건 중 유효 57, 무효 3, 저장 57 / `6 passed in 0.30s` |
| 종합실습 2 | 통계 검정 / 모델 | t-검정 p≈1.23e-20, 카이제곱 p≈1.32e-70 / ROC-AUC 0.632 |
| 종합실습 3 | `--mode loop --interval 2`로 5초 실행 | 리포트 파일 3개 생성 |

## 상세 문서

| 문서 | 내용 |
| --- | --- |
| 폴더별 `README.md`(실습 1\~5, 종합실습 1\~3, 추가 과제 1·2) | 실행 방법과 결과. 폴더에 따라 체크포인트 충족 여부, 잘된 점과 아쉬운 점도 적었다 |
| [`db01 보고서`](db01_academic_management/report/academic_report.md) | 요구사항, 테이블 구성, ERD, 접속 확인, 쿼리 결과 |
| [`db02 보고서`](db02_campushub_join_lab/report/campushub_report.md) | 25개 문항의 쿼리와 간단한 설명 |
| [`db03 보고서`](db03_ecommerce_lab/report/report.md), [`옵티마이저 조사`](db03_ecommerce_lab/report/optimizer_report.md) | 문항별 튜닝 전후 비교, 조인 방식과 Materialized View 정리, DBMS별 옵티마이저 비교. 두 문서를 합친 `종합실습4_보고서`가 HTML·PDF로 같은 폴더에 있다 |

`.gitignore`는 `.venv/`, `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, `.DS_Store`, 실행 산출물(`output/`, `dead_letter.json`, `advanced01_text_rpg/savegame.json`), `data-project/sales_100k.csv`, 넷플릭스 시청 기록 CSV를 제외한다.

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 2026-07-20 첫 커밋부터 07-27까지 수업 실습, Python 실습, 종합실습, 추가 과제, SQL 실습 커밋이 이어지고, 112일 뒤 11-17에 정리 커밋과 README. 커밋 22건" width="100%">
</picture>

- main 브랜치 git 기록으로 그렸다(2026-11-17 17:20, 커밋 `7a0aecfe` 기준). 커밋은 22건이고, 작성자는 모두 박상명이다.
- 레인(그림의 가로줄)은 커밋이 바꾼 파일의 최상위 폴더로 나눴다. Python 실습 레인에는 `python_data`, 추가 과제 레인에는 예전 폴더 이름 `advanced_text_rpg`도 넣었다. 루트 파일(`.gitignore`, `README.md`, `.claude`, `.vscode` 등)은 설정·문서 레인에 넣었다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다. 커밋 한 건이 여러 레인을 바꾸면 레인마다 센다. 커밋이 없던 112일은 날짜 축에서 접었다.
