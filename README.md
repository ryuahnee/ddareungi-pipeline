# ddareungi-pipeline

출근 시간에 자전거가 부족해지는 따릉이 대여소를 찾고, 비가 이용량에 주는 영향을 본 프로젝트.
서울 공공 API로 대여소 현황, 날씨, 공휴일, 지하철역 데이터를 모아 집계하고 REST API와 Grafana로 서빙한다.

---

## 분석 결과

### 출근 시간에 부족해지는 대여소

부족이 반복된 대여소 11곳 중, 주변 대여소까지 같이 부족한 4곳을 우선 점검 후보로 골랐다.

| 우선 점검 후보 | 부족해진 날 | 주변 평균 보유 | 주변 고갈 비율 |
|---|---|---|---|
| 충정로역 1번 출구 | 8 / 11일 | 3.2대 | 38.9% |
| 잠실주공5단지1 | 8 / 11일 | 4.1대 | 38.5% |
| 우장초등학교 앞 | 7 / 11일 | 2.0대 | 44.4% |
| 구의문주차장 앞 | 7 / 11일 | 5.6대 | 29.3% |

- 주변: 반경 500m 안의 대여소
- 선정 기준: 부족해진 날 7일 이상, 주변 평균 보유 6대 미만, 주변 고갈 비율 25% 이상
- 구의문주차장 앞은 기준값을 조금 바꾸면 빠지기도 하는 경계 후보

#### 부족을 어떻게 볼 것인가

| 기준 | 골라 보면 | 판단 |
|---|---|---|
| 고갈이 잦은 곳 | 13곳 중 12곳이 07시에 이미 평균 2대 미만 | 평소에도 부족한 곳이라 제외 |
| 가장 많이 줄어드는 곳 | 1위 마곡13단지는 68대 → 25대, 09시 고갈은 11일 중 1일 | 많이 빠져도 부족하지는 않아 제외 |
| 07시 거치율 10% 이상 → 09시 10% 미만 | 11곳 | 출근 시간에 새로 생기는 부족이라 채택 |

거치율 = 주차 자전거 ÷ 거치대 × 100

### 비 오는 날의 이용량

하루 강수량이 5mm를 넘으면 이용이 44% 이상 줄고, 그 뒤로는 비가 더 와도 비슷했다.

| 하루 강수량 | 일평균 이용 | 비 없는 날 대비 | 일수 |
|---|---|---|---|
| 비 없음 | 116,189건 | | 269일 |
| 5mm 미만 | 95,073건 | -18% | 65일 |
| 5~20mm | 64,610건 | -44% | 32일 |
| 20mm 이상 | 62,003건 | -47% | 28일 |

### 분석 범위

- 부족 대여소와 이용량은 서로 다른 데이터로 봤다. 비 오는 날 부족한 대여소가 줄어드는지는 확인하지 않음
- 이용량: 2025년 1월 이후 일별 이용 기록 394일에 기상청 ASOS 일 강수량을 붙임. 계절 차이는 따로 떼어 보지 않음
- 부족 대여소: 2026.09.27까지 수집한 데이터 중 07시와 09시가 모두 있는 평일 11일
- 관측일이 일부 기간에 몰려 있어 다른 기간까지 일반화하지 않음
- 부족의 원인은 확인하지 않음

---

## 아키텍처

```
외부 API
  ├── 따릉이 실시간    (10분 주기 설계*)
  ├── 기상청 ASOS     (매시)
  ├── 공휴일          (매월)
  └── 지하철역 마스터  (매일)
         │
         ▼
  Airflow (BashOperator → Kotlin jar)
         │
         ▼
  MySQL (NAS)          ← 원장 (raw data)
  ├── bike_status           실시간 대여소 스냅샷  (10분 주기 설계*, 결측 있음)
  ├── bike_use_daily        일별 이용현황 (백필 전용, 스케줄 DAG 없음)
  ├── bike_use_monthly      월별 이용현황 (백필 전용)
  ├── weather_asos          기상청 ASOS 시간 관측
  ├── holiday               공휴일 (한국천문연구원)
  ├── bike_station          대여소 마스터 (SCD Type 2)
  ├── subway_station        지하철역 마스터 (1~9호선)
  └── bike_station_subway_map   대여소 ↔ 역 반경 500m 매핑
         │
         │  집계 (Kotlin jar)
         ▼
  PostgreSQL (로컬 SSD) ← mart (집계 결과)
  ├── mart_station_snapshot      현재 대여소 전체 현황
  ├── mart_depletion_alert       고갈 경보 (shared < 10%)
  ├── mart_congestion_alert      혼잡 경보 (shared > 90%)
  ├── mart_weather_depletion     날씨별 고갈 카운트 (run_id별)
  ├── mart_depletion_with_weather  고갈 대여소 + 날씨 조인
  ├── mart_station_version_usage   SCD 버전별 평균 거치율
  ├── mart_subway_rush_depletion   역 반경 내 시간대별 고갈율
  └── mart_depletion_transition    부족 전환 대여소-일 (07시대→09시대)
         │
         ├── Grafana (port 3000)   시각화 대시보드
         └── Ktor REST API (port 8090)   7개 엔드포인트
```

---

## 파이프라인 (DAG)

### ddareungi_pipeline `*/10 * * * *`
```
ddareungiRealtimeSync  →  martRealtimeSync            →  martReconciliationCheck
     따릉이 수집               snapshot / depletion_alert /      원천-mart 고갈 건수 대조
  → MySQL bike_status          congestion_alert /                불일치 시 태스크 실패
                               weather_depletion /
                               depletion_with_weather → PostgreSQL
```

### weather_pipeline `0 * * * *`
```
asosCollect
  기상청 ASOS 당일 시간 자료 → MySQL weather_asos (upsert, 자가복구)
```

### station_master_pipeline `0 0 * * *`
```
stationMasterSync  →  martStationScdSync
  대여소 마스터 SCD 갱신      버전별 거치율 mart → PostgreSQL
```

### subway_pipeline `0 4 * * *`
```
subwayStationSync  →  martSubwayRushDepletion
  역 수집 + 500m 매핑          역×시간대별 고갈율 → PostgreSQL
```

### holiday_pipeline `0 0 15 * *`
```
holidayCollect
  다음 달 공휴일 → MySQL holiday (한국천문연구원 API, upsert)
```

### depletion_transition_pipeline `0 16 * * *` (01:00 KST)
```
martDepletionTransition
  전날(논리적 실행일) 07·09시대 → 부족 전환 mart → PostgreSQL
```
10분 파이프라인과 분리해 하루 1회만 실행(불필요한 반복·실패 혼입 방지).

---

## 설계 결정

**원장 / mart 이중 레이어**
- MySQL(NAS)에 raw를 쌓고, PostgreSQL(로컬 SSD)에 집계 결과만 적재
- Grafana는 PostgreSQL만 바라봄 → 원장 쿼리 부하 없음

**멱등성**
- bike_status: `(station_id, collected_at)` unique → 재실행 시 UPDATE
- weather_asos: `(observed_at, stn)` unique → 재실행 시 UPDATE
- holiday: `(locdate, seq)` unique → 재수집 시 UPDATE
- 고갈·혼잡 경보 mart(백필 포함): **run 단위** DELETE 후 INSERT
- 부족 전환 mart: **날짜 단위** DELETE 후 INSERT
- 스냅샷·날씨 mart: 최신 run만 보관하는 전체 교체

**SCD Type 2 (bike_station)**
- 대여소 이전·통폐합 이력 보존
- `is_current=1` 행이 현재 유효 버전
- 변경 감지 시 이전 행 `valid_to` 마감 후 신규 행 삽입

**MySQL NAS 제약**
- IOPS 제한 (~200–1000 rows/sec) → 대량 작업은 daily chunk 단위 처리
- 장기 집계 쿼리 연결 끊김 → `socketTimeout=0` 설정
- 집계 부하 큰 mart(subway)는 매시간 대신 매일 04:00 별도 파이프라인으로 분리

**\* 수집 주기와 결측**
- 로컬 스케줄러 중단 구간은 소급 수집 불가 → **영구 결측**
- 결측은 보간하지 않음
- 시간대 비교 지표는 두 시간대가 모두 관측된 날만 사용

**원천-mart 대조 체크** (`martReconciliationCheck`)
- 매 run 원천 `bike_status`와 `mart_depletion_alert`의 고갈 건수를 비교
- 불일치 시 태스크를 실패시켜 적재 누락을 검출

**부족 전환 지표** (`mart_depletion_transition`)
- **Grain**: 대여소 × 날짜 (07·09시대가 모두 관측된 경우만 적재)
- **Key**: (transition_date, station_id)
- **is_transition**: 07시대 평균 거치율 ≥10% AND 09시대 평균 <10%

---

## 트러블슈팅

**1. mart 적재 누락**
- 증상: Grafana 고갈 빈도가 원천 `bike_status` 직접 계산과 다름
- 조치: 공통 run 비교로 로직 차이가 아닌 적재 누락임을 확인 → 누락 run 백필 + 대조 체크 추가
- 결과: 전체 run 원천=mart 일치

**2. 조회 성능**
- 증상: `WHERE DATE(collected_at)=?`가 컬럼에 함수를 씌워 파티션 프루닝을 막고 풀스캔
- 조치: `collected_at >= ? AND < DATE_ADD(?,1 DAY)` 범위 조건으로 변경
- 결과: 4.7초 → 1.4초 (결과 동일)

---

## 개발 방식

AI 에이전트 2개로 작업과 리뷰를 분리해 운영한다.

- 브랜치: `main`(큰 단위) ← `develop`(작은 단위) ← `feature/*`
- 흐름: 작업 에이전트(Codex)가 feature 브랜치에서 구현 → PR → 리뷰 에이전트(Claude Code)가 체크리스트 기준 리뷰·원천-mart 대조 검증 → `develop` 병합
- 리뷰 체크리스트: 멱등성, 파티션 프루닝, Freshness / Lineage / Validation, 결측 처리, 문서 반영
- AI 리뷰 PR은 `ai-review` 라벨로 표시

---

## 기술 스택

| 역할 | 기술 |
|---|---|
| 오케스트레이션 | Apache Airflow 2.x |
| 배치 실행 | Kotlin JVM (`ddareungi-batch.jar`) |
| REST API | Ktor 2.x (port 8090) |
| 원장 DB | MySQL 8 (NAS) |
| mart DB | PostgreSQL 15 (로컬 SSD) |
| 시각화 | Grafana (port 3000) |
| 컨테이너 | Docker Compose |

---

## REST API

PostgreSQL mart를 직접 조회하는 읽기 전용 API. `port 8090`.

### 엔드포인트

| 메서드 | 경로 | 설명 | mart 테이블 |
|---|---|---|---|
| GET | `/api/stations/snapshot` | 현재 전체 대여소 현황 | `mart_station_snapshot` |
| GET | `/api/stations/depletion` | 현재 고갈 대여소 (shared < 10%) | `mart_depletion_alert` |
| GET | `/api/stations/congestion` | 현재 혼잡 대여소 (shared > 90%) | `mart_congestion_alert` |
| GET | `/api/stations/depletion-weather` | 현재 고갈 대여소 + 날씨 정보 | `mart_depletion_with_weather` |
| GET | `/api/stations/version-usage` | 대여소 주소 이전 전후 거치율 비교 | `mart_station_version_usage` |
| GET | `/api/stats/weather-depletion` | run_id별 날씨×고갈 카운트 | `mart_weather_depletion` |
| GET | `/api/subway/rush` | 지하철역 반경 500m 내 시간대별 고갈율 | `mart_subway_rush_depletion` |

### 쿼리 파라미터

`GET /api/subway/rush?hour=8` — 특정 시간대(0~23) 필터. 생략 시 전체 시간대 반환.

### 응답 예시

```bash
# 현재 고갈 대여소
curl http://localhost:8090/api/stations/depletion

# 출근시간(8시) 역 주변 고갈율
curl "http://localhost:8090/api/subway/rush?hour=8"
```

```json
[
  {
    "station_id": "ST-154",
    "station_name": "338. 세운스퀘어 앞",
    "parking_bike_tot_cnt": 0,
    "shared": 0,
    "collected_at": "2026-09-10T08:40:01.000+00:00",
    "run_id": "scheduled__2026-09-10T08:30:00+00:00"
  }
]
```

---

## 실행

```bash
# 인프라 실행
cd infra/docker && docker compose up -d

# batch jar 빌드
./gradlew :batch:shadowJar

# API 서버
GRAFANA_DB_URL=jdbc:postgresql://localhost:5433/grafana \
GRAFANA_DB_USER=grafana \
GRAFANA_DB_PASSWORD=grafana \
./gradlew :api:run

# nlsql: infra/docker/.env의 OPENAI_*, NL_READER_*, GRAFANA_DB_URL, GRAFANA_DB_USER/PASSWORD, TELEGRAM_*를 환경변수로 로드한 뒤 실행
./gradlew :nlsql:run
./gradlew :nlsql:run --args='--ask "지금 고갈된 대여소 몇 개야?"'
```

### Text-to-SQL 평가·로그

질문별 생성 SQL·검증·실행 지표는 `nl_query_log`에 기록한다. `infra/sql/create_nl_query_log.sql`을 grafana 계정으로 먼저 실행하며, 결과 행과 chat id는 기록하지 않는다.

`./gradlew :nlsql:run --args='--eval'`로 평가하며, `--args='--eval --model <id>'`로 모델을 지정한다. strict(컬럼 수·위치 포함)와 relaxed(서로 다른 컬럼 대응·보조 컬럼 허용)를 함께 비교한다. [최신 모델별 평가 결과](nlsql/eval-results/README.md)를 참고한다.

---

## 디렉토리 구조

```
ddareungi-pipeline/
├── batch/
│   ├── client/      외부 API 클라이언트 (따릉이, ASOS, 공휴일, 지하철)
│   ├── job/         잡 단위 실행 로직
│   ├── db/          MySqlClient / PostgresClient
│   └── model/       데이터 모델
├── api/             Ktor REST API (port 8090)
├── nlsql/           텔레그램 Text-to-SQL 읽기 전용 봇
└── infra/
    ├── airflow/dags/  DAG 정의 (6개)
    ├── docker/        docker-compose, Dockerfile
    └── sql/           운영 SQL (고아 mart run 정리)
```
