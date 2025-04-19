
본 문서는 `GET /api/v1/performancehalls/seats/{performanceScheduleId}` API의 최대 처리량 및 병목 구간을 식별하고, 성능 개선 방향을 도출하기 위한 테스트 결과를 정리한 보고서입니다.

## 1. 테스트 로컬 환경

### 1‑1. 로컬 환경

| 구분 | 사양 |
| --- | --- |
| **CPU** | 4 Cores / 4 Threads |
| **RAM** | 16 GB |
| **OS** | 64‑bit Windows 10 Pro |

<br>

### 1‑2. 소프트웨어 & 실행 스택

| 항목 | 버전 |
| --- | --- |
| **Java JDK** | 17 |
| **Spring Boot** | 3.4.4 |
| **DB (로컬 Docker)** | MySQL 8.0 |
| **테스트 도구** | Apache JMeter 5.6.3 (CLI) |
| **모니터링** | Micrometer + Prometheus 2.51 +Grafana 10.2 |
| **IDE** | IntelliJ  |

<br><br>

## 2. 테스트 시나리오 & 메트릭 정의

| 항목 | 상세 내용 |
| --- | --- |
| **대상 API** | `GET /api/v1/performancehalls/seats/{performanceScheduleId}` |
| **부하 모델** | 고정 사용자(Threads) × 지속 요청(Loop) |
| **Ramp‑Up** | 60초 동안 0→250 Threads를 점진적으로 띄워 **대기열 없이 안정 구간** 확보 |
| **Loop Count** | **Infinite** (Duration이 끝날 때까지 무한 루프) |
| **지속 시간(Duration)** | 5 분 (스테디‑스테이트 구간만 평균) |
| **Think Time** | 0 ms (별도 Timer 없음) → 사용자 대기 없이 최대 트래픽 가정 |
| **측정 지표** | Throughput(req/s), Avg, P95, Error%, CPU%, JVM GC Pause |

<br>

**메트릭 정의**

- **Throughput** : 스테디‑스테이트 5 분 동안 초당 요청 처리량
- **Avg / P95 응답** : HTTP 200 응답만 집계
- **Error %** : 4xx + 5xx 비율 (0%이면 *정상*)

즉, 60초 동안 사용자를 올린 뒤, 5분 동안 쉬지 않고 최대 속도로 요청을 반복 진행

<br><br>

## 3. Thread 수별 주요 지표 비교
####  500 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/e4c11cb4-00c7-4ee5-9ef3-b7a32f667169)

####  300 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/76aceb2d-c46f-4100-9ae2-f7bae2726c8e)

####  200 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/f3a2251b-c388-4bfb-a33e-cfdbb32d706f)

####  250 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/9f3e10d9-9881-4921-a19a-0a9e22ed5703)


| Threads | Throughput (req/s) | 평균 응답 (ms) | P95 응답 (ms) | Error % | CPU Avg % | Acquire Time (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| **200** | **243.6** | **738** | **1 538** | 0.00 % | 58 % | 320 |
| 250 | 246.9 | 910 | 2 467 | 0.00 % | 78 % | 620 |
| 300 | 226.9 | 1 187 | 2 925 | 0.00 % | 92 % | 640 |
| 500 | 222.8 | 1 861 | 3 914 | 0.00 % | 95 % | 700 |

<br><br>

## 4. 안정 구간 / 목표 구간 / 포화 구간

| 구간 | 판단 기준 | 결과 해석 |
| --- | --- | --- |
| **안정 구간** | 200 Threads | P95 < 2 s, Throughput > 240req/s & CPU 60 % ↓ |
| **목표 구간** | 250 Threads | Throughput max(247req/s)**P95 2.47 s → 750 ms로 단축 필요** |
| **포화 구간** | ≥ 300 Threads | Throughput 감소(‑8 %), P95 급등(> 3 s) → **임계점** |
- 로컬 준 실질 최대 처리량은 평평하나 응답 지연만 증가 현상이 발생한다

<br><br>

## 5. 병목 진단
![image](https://github.com/user-attachments/assets/e14fd28b-d0a3-4437-9314-03d776e92db5)
![image](https://github.com/user-attachments/assets/c3fe4f4f-81a7-4e37-9f1f-df82ce7afcd8)
![image](https://github.com/user-attachments/assets/c772cff9-c169-4878-9ef5-59ba47821174)
![image](https://github.com/user-attachments/assets/385ff344-5085-4e49-bbb2-400dc83dc5c3)
![image](https://github.com/user-attachments/assets/1a95448b-18c0-4593-951b-7763484383f3)



<br>

| 패널/그래프 | 관찰 값 | 해석 |
| --- | --- | --- |
| **HikariCP Connections Size** | **10 (= maxPoolSize)** | 풀 최대치 도달로 인해 연결 대기 발생 |
| **Pending Connections** | 최대 **189** | **병목의 핵심:** 커넥션 부족으로 인해 대기 큐가 형성되어 전체 응답 지연 유발 |
| **Acquire Time** | 평균 620 ms | 커넥션 풀에서 DB 커넥션을 얻는 데 걸리는 평균 대기 시간 |
| **CPU Usage %** | 90 % 이상 (MySQL 프로세스) | CPU 바운드 쿼리 |

<br><br>

## 5. 1차 개선 계획

### 5-1 **QueryDSL** 도입 (현 JPA Specification → DSL로 전환)

1. **쿼리 성능 개선**
    - 필요한 컬럼만 `select`하여 전송량과 처리 시간 단축
2. **N+1 문제 해결**
    - 명시적 fetch join 또는 DTO projection으로 해결
3. **동적 쿼리 유연화**
    - `BooleanBuilder` 기반으로 Join 조건 및 필터 분리

<br>

### 5-2 Performance‑Facade 구현

공연(Performance) ↔ 공연장(PerformanceHall) 결합도 완화

1. 서비스 계층 코드 단순화
2. 두 도메인 쿼리를 개별 실행 →DB 락 경합 & I/O 병렬화 기대

<br><br>

## 6. 재측정 목표
![image](https://github.com/user-attachments/assets/d33319b4-c36d-479f-9fdc-a3c76c6be379)

| 지표 | 현재 | 목표 |
| --- | --- | --- |
| **P95 응답 시간 (ms)** | 2 467 ms | **≤ 750 ms** |
| **Hikari Pending** | 140 | **< 5** |
| **Acquire Time** | 620 ms | **≤ 50 ms** |
| **Throughput** | 246 req/s | **≥ 260 req/s** |
- **P95 ≤ 750 ms**
- Error % = 0 %
- CPU Avg ≤ 80 %
- Hikari Pending < 5
- Acquire Time ≤ 50 ms

