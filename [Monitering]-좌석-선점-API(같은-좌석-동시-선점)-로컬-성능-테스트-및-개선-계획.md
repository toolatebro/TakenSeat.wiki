본 문서는 `PUT /api/v1/performancehalls/seat/status` API의 최대 처리량 및 병목 구간을 식별하고, 성능 개선 방향을 도출하기 위한 테스트 결과를 정리한 보고서입니다

# 1. 테스트 로컬 환경

## 1‑1. 로컬 환경

| 구분 | 사양 |
| --- | --- |
| **CPU** | 4 Cores / 4 Threads |
| **RAM** | 16 GB |
| **OS** | 64‑bit Windows 10 Pro |

<br>

## 1‑2. 소프트웨어 & 실행 스택

| 항목 | 버전 |
| --- | --- |
| **Java JDK** | 17 |
| **Spring Boot** | 3.4.4 |
| **DB (로컬 Docker)** | MySQL 8.0 |
| **테스트 도구** | Apache JMeter 5.6.3 (CLI) |
| **모니터링** | Micrometer + Prometheus 2.51 + Grafana 10.2 |
| **IDE** | IntelliJ |

<br><br>

# 2. 테스트 시나리오 & 메트릭 정의

| 항목 | 상세 내용 |
| --- | --- |
| **대상 API** | `PUT /api/v1/performancehalls/seat/status` |
| **부하 모델** | 고정 사용자(Threads) × 단건 요청(Loop=1) |
| **Ramp‑Up** | 1초 동안 지정된 Threads를 일괄 실행 |
| **Loop Count** | 1 |
| **지속 시간(Duration)** | 단일 트랜잭션 성능 측정 목적 (총합량 기준) |
| **Think Time** | 0 ms (최대 트래픽 가정) |
| **측정 지표** | Throughput(req/s), Avg, P95, Error%, CPU%, JVM GC Pause |

<br><br>

## 1차 테스트 (JPA + FeignClient) Thread 수별 주요 지표 비교
500 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/561c3ffb-4693-42fc-b018-d8daae9cadfe)

300 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/bf17fafc-656d-454b-9d9f-6454af101865)

200 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/2c0492df-37eb-49be-8118-79ff9cefdec3)

250 Threads 테스트 지표
![image](https://github.com/user-attachments/assets/d5f5c26a-e32d-494f-8c1b-7caa276dac83)



| Threads | 평균 응답 (ms) | P95 응답 (ms) | Max 응답 (ms) | Error % | Throughput |
| --- | --- | --- | --- | --- | --- |
| **500** | 1,297 | 2,504 | 4,426 | 29.4% | 113.0/sec |
| **300** | 2,902 | 4,213 | 4,418 | 7.0% | 57.8/sec |
| **250** | 497 | 921 | 1,086 | 1.2% | 98.0/sec |
| **200** | 792 | 1,117 | 2,329 | 1.0% | 82.7/sec |

<br><br>

### 안정 구간 / 목표 구간 / 포화 구간

| 구간 | 판단 기준 | 결과 해석 |
| --- | --- | --- |
| **안정 구간** | 200 Threads | 평균 응답 1s 미만, P95 < 1.5s, Error% ≤ 1% |
| **목표 구간** | 250 Threads | Throughput > 95req/s, P95 < 1s, Error% 낮음 |
| **포화 구간** | 300 Threads 이상 | 처리량 급감, P95 > 3s, Error% 급증 |

- 현재 시스템은 250명까지 평균 응답 시간, 에러율, 처리량 모두에서 안정적인 성능을 유지하며,
실사용 기준에서도 충분히 대응 가능한 수준
- 반면, 300명 이상부터는 성능 저하가 관측
    - **처리량 감소 (약 41% 하락)**: 98 → 57 req/s
    - **P95 응답 시간 급등**: 921ms → 4,213ms (4배 이상 증가)
    - **에러율 증가**: 1.2% → 7.0%로 **즉시 조치 필요 수준**

**현 시스템의 실질적인 임계점은 300명이며**, **목표 구간은 250명 수준에서 Throughput과 안정성을 동시에 확보하는 것**이 가장 현실적이기 때문에, 이를 넘어서는 트래픽을 처리하기 위해서는 코드 최적화 및 구조 개선이 필요합니다.

<br><br>

### 병목 진단
![image](https://github.com/user-attachments/assets/8189c9a3-931a-4b7b-8879-457b16dba2c7)
![image](https://github.com/user-attachments/assets/32fe6a5c-e6ba-43cb-96ef-d9a3873e60cb)
![image](https://github.com/user-attachments/assets/9d013738-2631-4bca-840f-0af2e0a654c2)
![image](https://github.com/user-attachments/assets/6e964639-db16-4f62-88ec-9d0bf2b9f305)

| 패널/그래프 | 관찰 값 | 해석 |
| --- | --- | --- |
| **HikariCP Connections Size** | 10 (= maxPoolSize) | 풀 상한 도달로 연결 대기 발생 |
| **Pending Connections** | 최대 10 | 병목의 핵심: 커넥션 부족 → 대기 지연 발생 |
| **Acquire Time** | 최대 600ms | 커넥션 획득 지연으로 인한 응답 지연 유발 |
| **CPU Usage** | 평균 5~10% | CPU 자원 여유 충분 |
| **GC / Heap** | GC 정지시간 2.5ms 이하 | JVM 메모리 문제 없음 |

<br><br>

### 재측정 목표

| 지표 | 현재 | 목표 |
| --- | --- | --- |
| **P95 응답 시간 (ms)** | 2,504ms | **≤ 750ms** |
| **Acquire Time** | 600ms | **≤ 50ms** |
| **Throughput** | 113.0/sec | **≥ 120.0/sec** |
| **Error %** | 29.4% | **= 0%** |

→ Throughput 향상과 안정성 확보를 위해 DB 커넥션 병목 해소가 우선 필요함!

<br><br><br><br>


## 2차 테스트(QueryDSL + 도메인 내부 이벤트 적용) 

### 2차 테스트 개요
- **테스트 대상 API**: `PUT /api/v1/performancehalls/seat/status`
- **테스트 방식**: 동일한 조건 하의 JMeter 부하 테스트 (`300명 동시 사용자`)
- **테스트 목적**: 도메인 이벤트 적용 이후, 성능 병목 해소 여부 확인

<br><br>

### 성능 테스트 결과 비교

| 항목 | **1차 테스트 (300명)** | **최적화 후 (250명)** | **최적화 후 (300명)** |
|------|-------------------------|------------------------|------------------------|
| 요청 수 (# Samples) | 300 | 250 | 300 |
| 평균 응답 시간 (ms) | **2,902** | **835** | **964** |
| 중앙값 (Median) | 2,901 | 890 | 981 |
| 90% 응답 시간 | 4,102 | 1,045 | 1,212 |
| 95% 응답 시간 | 4,213 | 1,086 | 1,247 |
| 99% 응답 시간 | 4,395 | 1,160 | 1,311 |
| 최소 응답 시간 (Min) | 0 | 14 | 5 |
| 최대 응답 시간 (Max) | 4,418 | 1,198 | 1,355 |
| 에러율 (Error %) | 7.00% | 1.20% | 1.00% |
| 처리량 (Throughput) | **57.8/sec** | **118.5/sec** | **120.0/sec** |
| 수신 속도 (KB/sec) | 23.56 | 31.81 | 32.25 |
| 전송 속도 (KB/sec) | 37.96 | 84.64 | 85.84 |


#### 개선 효과 요약
- 처리량(Throughput) 2배 이상 증가: 57.8 → 120.0 req/sec
- 응답 시간(P95 기준) 대폭 감소: 4.2초 → 1.2초
- 에러율 감소: 7.0% → 1.0%
- DB 커넥션 대기 지연 해소, Acquire Time 단축 확인
- GC, CPU 사용량, 힙 사용량 등 안정적 유지

#### 성능 개선의 핵심 원인
- 도메인 이벤트 기반으로 좌석 상태 변경 흐름을 분리 → DB 트랜잭션 시간 단축
- 불필요한 동기 호출 제거 → 처리 병목 완화
- 커넥션 풀 재조정 없이도 효율적 자원 활용 가능

<br><br>

### 결론

- 기존 목표였던 **250명은 안정성과 성능 모두에서 목표 달성**
- **300명 동시 요청도 실사용에 충분한 성능 확보** → 임계치 상향 가능성 확인
- 하지만, 향후 400~500명 이상 트래픽을 감당하려면 redis나 kafka 도입이 필요하다

