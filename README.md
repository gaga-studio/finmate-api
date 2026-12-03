# FinMate API

> 20대가 금융을 미루지 않고 **또래 구경 → 오늘의 작은 미션 → AI 그림일기**로 첫 금융 습관을 시작하는 소셜 핀테크 FinMate의 백엔드 API

[FinMate 웹앱 (React 19)](https://github.com/gaga-studio/finmate-app) · [합성 데이터셋 (finmate-data)](https://github.com/gaga-studio/finmate-data) · [포트폴리오 상세](https://sjh9714.vercel.app/projects/finmate) · [팀 발표자료](https://github.com/gaga-studio/finmate-app/blob/main/docs/FinMate-발표자료.pptx)

| 항목 | 내용 |
|---|---|
| 성과 | 하나금융그룹 × 금융감독원 **2026 청년 금융인재** 결선 진출 (팀 가가제작소 · 4인 · 2026.04 ~ 2026.08) |
| 담당 | 기획 · 리서치 · EDA(팀 협업) / **웹앱 · 백엔드 API 설계 · 구현 · 집계 정합성 검증 단독 담당** |
| 기술 | Java 21 · Spring Boot 3.5 · PostgreSQL 16 · Flyway · Testcontainers · Docker Compose |

## 제품과 API 연결

20대 청년 97명 설문에서 <b>78%</b>가 금융관리 필요성을 알면서도 "무엇부터 해야 할지 몰라서" 실행을 미뤘습니다. 108명 홈 화면 컨셉 테스트로 검증한 5개 모바일 탭이 이 백엔드의 거래 원장(`ledger_entry`)과 파생 테이블을 직접 읽고 씁니다.

<table>
  <tr>
    <td align="center" width="20%"><img src="docs/assets/screens/demo-mobile.png" alt="FinMate 마이 모바일 화면" width="160" /><br/><sub><b>1. 마이</b><br/><code>/me/overview</code></sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/feed-mobile.png" alt="FinMate 피드 모바일 화면" width="160" /><br/><sub><b>2. 피드</b><br/><code>/me/peers</code></sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/missions-mobile.png" alt="FinMate 미션 모바일 화면" width="160" /><br/><sub><b>3. 미션</b><br/><code>/me/missions</code></sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/diary-mobile.png" alt="FinMate 기록 모바일 화면" width="160" /><br/><sub><b>4. 기록</b><br/><code>/me/diary/{date}</code></sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/insights-mobile.png" alt="FinMate 분석 모바일 화면" width="160" /><br/><sub><b>5. 분석</b><br/><code>/me/projection</code></sub></td>
  </tr>
</table>

| 앱 화면 | 호출 API | 읽고 쓰는 테이블 | 핵심 규칙 |
|---|---|---|---|
| **마이** (예산 물잔 · TOP 5) | `GET /api/v1/me/overview` | `ledger_entry` | 적재 범위(`data_from` ~ `data_to`) 밖은 0원 대신 `NO_DATA` |
| **피드** (또래 비교 · 그룹) | `GET /api/v1/me/peers`, `/feed/groups` | `persona_month` | 사전 집계(1.67MB) 조회 · 무거래자 0원 포함 · 금액 구간 노출 |
| **미션** (예산 챌린지 · 포인트) | `GET /api/v1/me/missions`, `POST /settle` | `mission` · `point_ledger` | 진행률 미저장(원장 직접 판정) · 포인트 원장 멱등 적립 |
| **기록** (AI 그림일기 6화풍) | `POST /api/v1/me/diary/{date}` | `diary_entry` | `(persona_id, entry_date)` 하루 1장 · 비동기 상태 기계 |
| **분석** (6개월 습관 투영) | `GET /api/v1/me/projection` | `ledger_entry` · `persona_month` | 최근 3개월 실적을 연장해 또래 기준선과 비교 |

## 시스템 구조

거래 원장(`ledger_entry`)을 유일한 기준 데이터로 두고, 읽기 비용이 큰 또래 비교만 `persona_month` 사전 집계로 분리했습니다. 일반 인증은 JPA를, 대량 적재 · 집계는 SQL(JDBC)로 분리해 엔티티 로딩 비용을 피했습니다.

```mermaid
flowchart LR
  App["finmate-app<br/>React 19 · 5개 탭"] -->|HTTPS · JWT| API["finmate-api<br/>Spring Boot 3.5"]
  API -->|JDBC 원장 조회 · 배치 적재| Ledger["PostgreSQL · ledger_entry<br/>887,002행 기준 원장"]
  Ledger -->|단일 TX 재생성 351ms| Peer["persona_month<br/>사전 집계 1.67MB · p50 3.5ms"]
  API -->|또래 비교 조회| Peer
  API -->|비동기 상태 선점| Fal["fal.ai FLUX<br/>AI 그림일기 6화풍"]
```

## 도메인 모델과 상태 전이

실제 로그인 계정(`finmate_user`)과 비교용 합성 인구(`persona`)를 분리해, 데모 계정이 바뀌어도 2,000명 모집단 통계가 오염되지 않도록 설계했습니다.

```mermaid
erDiagram
  FINMATE_USER ||--o{ LEDGER_ENTRY : owns
  PERSONA ||--o{ LEDGER_ENTRY : synthetic_population
  PERSONA ||--o{ PERSONA_MONTH : monthly_rollup
  FINMATE_USER ||--o{ MISSION : participates
  FINMATE_USER ||--o{ POINT_LEDGER : earns_idempotent
  PERSONA ||--o{ DIARY_ENTRY : one_per_day

  FINMATE_USER {
    bigint id PK
    varchar email UK
    bigint persona_id FK
  }
  PERSONA {
    bigint id PK
    varchar income_band
  }
  LEDGER_ENTRY {
    bigint id PK
    bigint persona_id FK
    date tx_date
    int amount
    varchar category
  }
  PERSONA_MONTH {
    bigint persona_id PK
    char ym PK
    bigint total_spent
  }
  DIARY_ENTRY {
    bigint id PK
    bigint persona_id UK
    date entry_date UK
    varchar status
  }
```

```mermaid
stateDiagram-v2
  [*] --> PENDING : POST /diary (UNIQUE persona_id, entry_date 선점)
  PENDING --> GENERATING : 비동기 워커 fal.ai 호출
  GENERATING --> READY : 이미지 저장 완료
  GENERATING --> FAILED : 외부 API 오류 · 타임아웃
  FAILED --> PENDING : 재시도 요청
  READY --> [*]
```

## 주요 설계 결정과 트레이드오프

### 1. 또래 비교: 커버링 인덱스(25.5MB) 대신 `persona_month` 사전 집계(1.67MB)

같은 모집단(지출자 1,800명 + 무거래자 200명 · 6개월 432,000행)에서 싼 대안부터 4가지를 같은 조건에서 비교했습니다.

| 대안 | p50 | p95 | max | 추가 저장 | 판단 |
|---|---:|---:|---:|---:|---|
| 원장 직접 집계 · DISTINCT | 68.3ms | 87.2ms | 129.0ms | 0 | 디스크 외부 정렬(3,464kB) + 14.8만 버퍼 히트 |
| 사람별 선집계 후 그룹 평균 | 37.0ms | 46.2ms | 62.1ms | 0 | 정렬은 줄었으나 43만 행 원장 스캔 잔존 |
| 재작성 쿼리 + 커버링 인덱스 | 9.8ms | 10.0ms | 10.5ms | 25.5MB | 인덱스 크기 부담(사전 집계의 15배)으로 미채택 |
| **사람 × 월 사전 집계** | **3.5ms** | **4.7ms** | **5.0ms** | **1.67MB** | **채택 (전 대안 4개 소득대 원 단위 평균 일치)** |

- **제약 · 전환 기준**: `MonthlyRollup.rebuildAll`은 배치 적재 기반 구조에 맞춰 단일 트랜잭션 `DELETE → INSERT`(351ms)로 마지막 거래 삭제 시 잔여 집계를 0건으로 차단했습니다. 실시간 거래 쓰기 API가 늘면 원장 쓰기와 해당 사용자 월 행 증분 갱신을 같은 트랜잭션으로 전환해야 합니다.

<details>
<summary>실제 PostgreSQL EXPLAIN (ANALYZE, BUFFERS) 비교 보기</summary>

2026-10-02 로컬 Testcontainers PostgreSQL 16.15 · 432,000행 원표본 ([`distinct-plan.txt`](docs/evidence/2026-10-02/peer-comparison/distinct-plan.txt) · [`rollup-plan.txt`](docs/evidence/2026-10-02/peer-comparison/rollup-plan.txt))

```text
# 수정 전 (원장 직접 집계 · DISTINCT)
GroupAggregate (actual time=79.585..86.204 rows=4)
  Buffers: shared hit=148201, temp read=433 written=434
  -> Sort  Sort Method: external merge  Disk: 3464kB
     -> Nested Loop Left Join (Rows Removed by Join Filter: 360000)

# 채택 (persona_month 사전 집계)
Sort (actual time=3.414..3.415 rows=4)
  Sort Method: quicksort  Memory: 25kB
  Buffers: shared hit=14793   # 공유 버퍼 히트 1/10 · 디스크 temp I/O 0
```

</details>

### 2. 미션 진행률 미저장 & 포인트 잔액 UPDATE 대신 원장(`point_ledger`)

- **배경**: 챌린지 진행률을 별도 컬럼에 저장하면 원장 수정 시 값이 어긋나고, 포인트 잔액을 `UPDATE`하면 이중 지급을 사후에 추적할 수 없습니다.
- **설계**: 달성 여부는 매번 원장에서 계산하고, 보상만 `point_ledger`에 `UNIQUE(persona_id, idempotency_key)`로 append-only 기록해 이중 지급을 DB 제약으로 차단했습니다.

### 3. 외부 AI 그림일기(3~6초): DB 행 잠금 대신 상태 값 선점

- **배경**: fal.ai(FLUX) 호출이 3~6초 걸리므로 트랜잭션 안에서 외부 호출을 하거나 행 잠금을 쥐면 커넥션 풀이 고갈되고, 트랜잭션을 끊으면 두 인스턴스가 같은 날짜 그림을 중복 생성합니다.
- **설계**: `UNIQUE(persona_id, entry_date)`로 하루 1행을 보장하고, 워커가 DB 상태(`PENDING → SUBMITTED`)를 먼저 선점한 뒤 외부 API를 호출합니다. `submitted_at` 기준 무응답 작업은 회수해 최대 3회 재시도합니다.

### 4. 무거래 0원과 미적재 기간(`NO_DATA`) 경계 분리

- **설계**: `OverviewService` · `PeerCompareService`가 페르소나별 적재 완료 범위(`data_from` ~ `data_to`)를 먼저 검사해, 적재 범위 안 무거래자(200명)는 0원으로 평균에 포함하고 적재 전 기간은 `NO_DATA`(`null`)로 분리했습니다.

## 코드 읽기 지도 (Start Here)

이 저장소를 처음 열어보신다면 아래 6곳을 순서대로 확인하시면 핵심 설계와 검증을 빠르게 파악할 수 있습니다.

| 관심 주제 | 핵심 파일 | 확인할 내용 |
|---|---|---|
| 전체 API 진입점 | [`api/MeController.java`](src/main/java/com/gagastudio/finmate/api/MeController.java) | 5개 탭 전체 엔드포인트 및 `CurrentPersona` 인증 경계 |
| 또래 비교 · 재집계 | [`metrics/PeerCompareService.java`](src/main/java/com/gagastudio/finmate/metrics/PeerCompareService.java) · [`MonthlyRollup.java`](src/main/java/com/gagastudio/finmate/metrics/MonthlyRollup.java) | `data_from` ~ `data_to` 경계 검사 및 단일 트랜잭션 재집계 |
| 비동기 그림일기 | [`diary/DiaryWorker.java`](src/main/java/com/gagastudio/finmate/diary/DiaryWorker.java) · [`V4__diary.sql`](src/main/resources/db/migration/V4__diary.sql) | 상태 선점(`PENDING → SUBMITTED`) · 하루 1장 유니크 · 무응답 회수 |
| 원장 미션 · 포인트 | [`mission/MissionService.java`](src/main/java/com/gagastudio/finmate/mission/MissionService.java) · [`V7__missions.sql`](src/main/resources/db/migration/V7__missions.sql) | 진행률 미저장 원장 판정 및 `point_ledger` 멱등 키 설계 |
| 집계 정합성 테스트 | [`PeerAccuracyIntegrationTest.java`](src/test/java/com/gagastudio/finmate/metrics/PeerAccuracyIntegrationTest.java) | 100원+무거래=50원 · 미적재 월 · 마지막 거래 삭제 잔여 0건 고정 |
| 4개 대안 벤치마크 | [`PeerCompareQueryPlan.java`](src/test/java/com/gagastudio/finmate/metrics/PeerCompareQueryPlan.java) | 432,000행 결정적 시드 · 대안별 워밍업 5회 + 본측정 40회 재현 |

## 실행 및 검증

```bash
# 1. 로컬 데모 실행 (첫 실행 시 합성 원장 자동 적재)
docker compose -p finmate-rebuild -f compose.demo.yml up -d --build
curl http://localhost:18081/actuator/health

# 2. 전체 통합 테스트 & 4개 대안 벤치마크 재현 (Java 21 · Docker 필요)
./gradlew test
FINMATE_BENCHMARK=1 ./gradlew test --tests '*PeerCompareQueryPlan'

# 3. 종료 (로컬 DB 데이터 보존)
docker compose -p finmate-rebuild -f compose.demo.yml stop
```

## 한계 및 문서

- 실제 은행 계좌나 실사용자의 금융 데이터를 쓰지 않습니다. 로컬 데모는 가상 인물 24명, 벤치마크는 합성 인물 2,000명(432,000행) 기준이며 단일 클라이언트 · warm cache 관측입니다.
- 기존 2026-08-07의 `32.5ms → 0.72ms` 기록은 정렬하지 않은 백분위와 모집단 차이가 확인되어 대표 주장으로 쓰지 않으며 [과거 기록](docs/archive/PERF_RESULT-2026-08-07.md)으로만 보존합니다.
- **상세 문서**: [조회 대안 비교 결과](docs/PERF_RESULT.md) · [원표본 CSV](docs/evidence/2026-10-02/peer-comparison/samples.csv) · [코드 읽기 안내](docs/SERVICE_GUIDE.md) · [검증 기록](docs/VERIFICATION.md) · [이미지 출처](docs/assets/README.md)
