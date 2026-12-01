# FinMate API

> 금융이 막막한 20대의 첫 금융 온보딩 서비스 FinMate의 원장 조회 · 집계 백엔드

FinMate는 또래의 금융 생활을 구경하고, 내 소비를 돌아보고, 오늘 할 수 있는 작은 미션으로 이어지는 모바일 웹 서비스입니다. 하나금융그룹 × 금융감독원 **2026 청년 금융인재** 결선 진출작(가가제작소 4인 팀)이며, 이 저장소는 금융 원장 조회와 또래 비교 집계를 담당하는 백엔드입니다.

[FinMate 웹앱](https://github.com/gaga-studio/finmate-app) · [데이터 프로젝트](https://github.com/gaga-studio/finmate-data) · [포트폴리오 상세](https://sjh9714.vercel.app/projects/finmate) · [팀 발표자료](https://github.com/gaga-studio/finmate-app/blob/main/docs/FinMate-발표자료.pptx)

| 문제 | 한 일 | 결과 |
|---|---|---|
| [또래 평균 조회가 43만 행 원장을 매번 훑는다](#1-또래-평균-조회가-43만-행-원장을-매번-훑는다) | 원장 집계 · 쿼리 재작성 · 커버링 인덱스 · 사람 × 월 사전 집계 4종을 같은 조건에서 비교 | `p50 68.3ms → 3.5ms` (`p95 87.2ms → 4.7ms`), 인덱스(25.5MB) 대비 저장 1/15(1.67MB) |
| [무거래 0원과 미적재 기간이 섞여 평균이 왜곡된다](#2-무거래-0원과-미적재-기간이-섞여-평균이-왜곡된다) | 적재 완료 구간(`data_from` ~ `data_to`) 검사로 `NO_DATA`와 `0원`을 분리 | 무거래자 200명 0원 포함 · 미적재 월 `NO_DATA` 분리, 전 대안 원 단위 평균 일치 |
| [마지막 거래 삭제 뒤 월 집계에 잔여 금액이 남는다](#3-마지막-거래-삭제-뒤-월-집계에-잔여-금액이-남는다) | `MonthlyRollup.rebuildAll`에서 `DELETE`와 `INSERT`를 단일 트랜잭션으로 재집계 | 삭제 후 잔여 집계 0건, 전체 재생성 351ms |

## 측정 조건

| 항목 | 값 |
|---|---|
| 환경 | Java 21.0.8 · PostgreSQL 16.15 · macOS aarch64 · Testcontainers |
| 데이터 | 결정적 SQL 시드 2,000명(지출자 1,800명 + 무거래자 200명) · 6개월 × 월 40거래 = 432,000행 |
| 반복 | 대안별 워밍업 5회 · 본측정 40회 (총 160회, 실패 0건), 정렬된 표본의 nearest-rank 백분위 |
| 기준 | JDBC 호출부터 결과 수신까지 (단일 클라이언트 · warm cache) · 원본 [`docs/PERF_RESULT.md`](docs/PERF_RESULT.md) |

## 1. 또래 평균 조회가 43만 행 원장을 매번 훑는다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-peer-compare-dark.svg"><img src="docs/assets/architecture/story-peer-compare-light.svg" alt="또래 평균 조회 대안 4종 비교 (원장 직접 집계 68.3ms vs 사람 × 월 사전 집계 3.5ms)" width="880"/></picture>

**문제**

- 또래 비교는 같은 소득대 사용자 전체의 월평균 소비를 계산하므로 한 번 조회할 때마다 수십만 행 원장을 가로질러 집계해야 합니다.
- 기존 `DISTINCT` 원장 직접 집계는 전체 스캔과 정렬 비용이 커서 응답 지연이 누적됐습니다.

**해결**

- 같은 모집단과 평균 정의(무거래자 0원 포함)를 고정한 뒤, 싼 대안부터 4가지를 같은 조건에서 비교했습니다.
- 쿼리 재작성만으로 `DISTINCT` 정렬을 덜어 내도 원장 스캔이 남았고, 커버링 인덱스는 9.8ms까지 줄었지만 인덱스 크기만 25.5MB가 들었습니다.
- 원장을 유일한 기준 데이터로 두고 `persona_month` 사전 집계 테이블(1.67MB)을 채택했습니다.

**결과**

| 대안 | p50 | p95 | max | 추가 저장 | 판단 |
|---|---:|---:|---:|---:|---|
| 원장 직접 집계 · DISTINCT | 68.3ms | 87.2ms | 129.0ms | — | 기준 |
| 사람별 집계 후 그룹 평균 | 37.0ms | 46.2ms | 62.1ms | 0 | 원장 스캔 잔존 |
| 재작성 쿼리 + 커버링 인덱스 | 9.8ms | 10.0ms | 10.5ms | 25.5MB | 미채택 |
| **사람 × 월 사전 집계** | **3.5ms** | **4.7ms** | **5.0ms** | **1.67MB** | **채택** |

네 대안 모두 4개 소득대의 인원수와 원 단위 반올림 평균이 일치하는 것을 확인했습니다. 원표본은 [`docs/evidence/2026-10-02/peer-comparison/samples.csv`](docs/evidence/2026-10-02/peer-comparison/samples.csv)에, 전체 조건은 [`docs/PERF_RESULT.md`](docs/PERF_RESULT.md)에 보존했습니다.

## 2. 무거래 0원과 미적재 기간이 섞여 평균이 왜곡된다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-data-boundary-dark.svg"><img src="docs/assets/architecture/story-data-boundary-light.svg" alt="적재 완료 구간을 기준으로 무거래 0원과 미적재 NO_DATA를 구분하는 흐름" width="880"/></picture>

**문제**

- 거래 행이 없는 달을 모두 0원으로 취급하면, 아직 데이터를 적재하지 않은 기간까지 0원으로 잡혀 개인 요약과 또래 평균이 함께 낮아집니다.
- 반대로 거래가 있는 사람만 집계하면, 실제로 소비가 0원이었던 무거래자가 빠져 또래 평균이 부풀려집니다.

**해결**

- `OverviewService`와 `PeerCompareService`가 페르소나별 적재 완료 범위(`data_from` ~ `data_to`)를 먼저 검사합니다.
- 적재 범위 안의 무거래는 0원으로 포함하고, 범위 밖 기간은 `NO_DATA`(금액 `null`)로 응답해 프론트가 0원과 자료 없음을 구분하도록 계약을 맞췄습니다.

**결과**

- 지출자 1,800명과 무거래자 200명이 섞인 데이터에서 `PeerAccuracyIntegrationTest`(100원 지출자 + 무거래자 = 평균 50원, 미적재 월, 부분 적재 월)로 정확성을 고정했습니다.

## 3. 마지막 거래 삭제 뒤 월 집계에 잔여 금액이 남는다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-rollup-tx-dark.svg"><img src="docs/assets/architecture/story-rollup-tx-light.svg" alt="원장과 월 집계를 단일 트랜잭션으로 재집계해 잔여 집계를 방지하는 구조" width="880"/></picture>

**문제**

- 사전 집계 테이블을 둘 때, 특정 월의 마지막 거래가 삭제되었는데 기존 집계 행을 지우지 않으면 원장은 0원인데 집계에는 예전 금액이 남습니다.

**해결**

- 원장(`ledger_entry`)을 유일한 진실로 두고 `MonthlyRollup.rebuildAll`이 한 트랜잭션 안에서 기존 집계를 `DELETE`한 뒤 원장 집계로 다시 `INSERT`합니다.
- 일반 인증은 JPA를, 대량 적재와 월 집계는 SQL로 분리해 엔티티 로딩 비용을 피했습니다.

**결과**

- 마지막 거래 삭제 후 잔여 집계 0건을 통합 테스트로 고정했고, 432,000행 기준 전체 재집계는 351ms(단일 관측)에 끝납니다.

## 서비스 화면

![FinMate의 마이 화면과 하단 탭](docs/assets/screens/demo-desktop.png)

서버 모드에서는 마이 탭의 예산 카드 · 소비 탑 5, 피드의 더보기(월별 소득대 평균), 기록 탭의 월별 요약 · 날짜별 거래가 이 API의 합성 원장에 연결됩니다.

<details>
<summary>모바일 화면</summary>

<img src="docs/assets/screens/demo-mobile.png" alt="FinMate 마이 모바일 화면" width="320" />

</details>

## 실행 방법

Docker가 실행 중인 환경에서 바로 띄울 수 있습니다. 첫 실행에서 저장소의 합성 데이터를 적재합니다.

```bash
docker compose -p finmate-rebuild -f compose.demo.yml up -d --build
curl http://localhost:18081/actuator/health
```

```bash
# 통합 테스트 (Java 21 · Docker 필요)
./gradlew test

# 또래 비교 4대안 재현
FINMATE_BENCHMARK=1 ./gradlew test --tests '*PeerCompareQueryPlan'

# 종료 (로컬 DB 데이터 보존)
docker compose -p finmate-rebuild -f compose.demo.yml stop
```

## 한계

- 실제 은행 계좌나 실사용자의 금융 데이터를 쓰지 않습니다. 로컬 데모는 가상 인물 24명과 2026년 1~7월 합성 거래를 사용합니다.
- 조회 대안 비교는 단일 클라이언트 · warm cache 로컬 관측이며 운영 부하 · HTTP 응답시간 주장이 아닙니다. 기존 2026-08-07의 `32.5ms → 0.72ms`는 정렬하지 않은 백분위와 모집단 차이가 확인되어 대표 주장으로 쓰지 않으며 [과거 기록](docs/archive/PERF_RESULT-2026-08-07.md)으로만 보존합니다.
- `rebuildAll` 전체 재집계는 배치 적재 기반 읽기 중심 데모에 맞춘 선택이며, 실시간 원장 쓰기와 동시 재집계 규칙은 범위 밖입니다.

## 사용 기술

Java 21 · Spring Boot · Spring MVC · JPA · PostgreSQL 16 · Flyway · Testcontainers · Docker Compose

## 문서

- [조회 대안 비교 조건과 결과](docs/PERF_RESULT.md) · [코드 읽기와 실행 구조](docs/SERVICE_GUIDE.md) · [검증 기록](docs/VERIFICATION.md)
- [FinMate 웹앱](https://github.com/gaga-studio/finmate-app) · [데이터 프로젝트](https://github.com/gaga-studio/finmate-data) · [화면 이미지 출처](docs/assets/README.md)

기획 · 리서치와 데이터 EDA는 팀 작업이며, 백엔드 API 설계 · 구현 · 집계 정합성 보강을 담당했습니다.
