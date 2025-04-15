# 성능 모니터링 통합 설정 가이드

## 1. 목적
이 문서는 프로젝트의 성능 테스트 및 부하 테스트를 실시간으로 관찰하고 분석할 수 있도록 Prometheus, Grafana, Loki, Zipkin, JMeter를 활용해 모니터링 체계를 구축하는 가이드입니다.

<br>

- 서비스 메트릭 수집 (Prometheus)
- 실시간 시각화 (Grafana)
- 로그 수집 및 검색 (Loki)
- 트랜잭션 추적 (Zipkin)
- 부하 시나리오 작성 및 실행 (JMeter)

<br><br>

## 2. Docker 기반 인프라 실행

```bash
docker-compose up -d
```

`docker-compose.common.yml` 파일 실행

| 서비스 | 설명 |
| --- | --- |
| Prometheus | 메트릭 수집 |
| Grafana | 시각화 대시보드 |
| Loki | 로그 수집 및 검색 |
| Zipkin | Trace 기반 분산 트랜잭션 추적 |
| Kafka/Redis 등 | 도메인 기능과 연동되는 인프라 구성 |

<br><br>

## 3. 의존성 추가 (각 서비스 도메인의 build.gradle)

```
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'
implementation 'com.github.loki4j:loki-logback-appender:1.5.1'
implementation 'io.micrometer:micrometer-tracing-bridge-brave'
implementation 'io.zipkin.reporter2:zipkin-reporter-brave'
```

<br><br>

## 4. `logback-spring.xml` 로그 설정

각 서비스의 `src/main/resources/logback-spring.xml`에 파일 생성

```
<configuration>
    <appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
        <http>
            <url>http://host.docker.internal:3100/loki/api/v1/push</url>
        </http>
        <format>
            <label>
                <pattern>app=performance-service,host=${HOSTNAME}</pattern>
            </label>
            <message class="com.github.loki4j.logback.JsonLayout"/>
        </format>
    </appender>

    <encoder>
        <pattern>
            %d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - [%X{traceId}] %msg%n
        </pattern>
    </encoder>

    <root level="DEBUG">
        <appender-ref ref="LOKI"/>
    </root>
</configuration>
```

- `app` 값은 각 서비스별로 설정 필요
    - ex: app=performance-service
    - 어떤 서비스에서 발생한 로그인지 명확하게 구분하기 위해서 사용합니다.

- `${HOSTNAME}`은 Docker 환경에서 `container_name`이 자동으로 이 값이 되므로, 각 인스턴스를 식별하는 데 유용합니다.
- `%X{traceId}`는 Micrometer + Brave 연동 시 동기 흐름에서는 자동으로 traceId가 전달됩니다
    - 분산 환경에서 요청 흐름을 추적하는 데 사용
    - ex. Gateway → A 서비스 → B 서비스로 전달되는 하나의 사용자 요청을 동일한 traceId로 식별할 수 있습니다.

- 도커 URL 설정 주의
    - `http://host.docker.internal:포트번호` 는 **로컬 Docker 환경**에서만 사용 가능합니다.
    - **운영/서버 환경에서는** `host.docker.internal` 대신 **실제 IP, 도메인, 또는 서비스 이름**을 사용해야 합니다.
        - 예시: `http://gateway-service:19091` (같은 Docker Compose 네트워크 안)

<br><br>

## 5. Grafana 연동 및 알림 조건

### 1. url: [http://localhost:3000](http://localhost:3000/)
<br>

### 2. 기본 로그인: `admin / admin`

<br>

### 3. Data Source 등록

![image](https://github.com/user-attachments/assets/16e7d6b7-7371-45f1-8f0d-cfeb79722cc4)

- Prometheus: `http://host.docker.internal:9090`
- Loki: `http://host.docker.internal:3100`

<br>

### 4. Explore 탭 → 로그 확인 쿼리

![image](https://github.com/user-attachments/assets/dd248220-cd24-43df-986b-0e19de06ad93)

```
{app="performance-service"} |~ "INFO|ERROR" |~ "PerformanceController|PerformanceHallController"
```

<br>

#### 단일 쿼리
1) `app=performance-service`:  
   - 이 로그는 `performance-service` 컨테이너(서비스)에서 발생한 로그입니다.  
    - `logback-spring.xml`에서 `label`에 지정한 `app=서비스명` 값을 기준으로 필터링됩니다.

<br>

2) `|~ "INFO|ERROR"`:  
    - 로그 레벨이 `INFO` 또는 `ERROR`인 메시지만 추출합니다.  
    - `DEBUG`, `TRACE` 같은 저수준 로그는 제외합니다.

<br>

3) `|~ "PerformanceController|PerformanceHallController"`:  
    - 로그 메시지 중 `PerformanceController` 또는 `PerformanceHallController` 클래스명(또는 라벨)이 포함된 경우만 출력됩니다.  

<br>

> 상황에 따라 필요한 것만 골라서 적용하고, Controller 같은 경우에는 로그 확인하고 싶은 것 추가하시면 돼요.
> 
> 쿼리 조건은 순서에 관계없이 자유롭게 조합 가능하며, OR 조건을 추가할 때는 `|~ "A|B"` 와 같이 정규식 기반으로 적용하면 됩니다.

<br>

#### 멀티 쿼리 (다중 서비스 동시에 분석해야 할 때 적용)
![image](https://github.com/user-attachments/assets/15f7a720-be88-426f-bfa8-a201a90a2c0b)

- Grafana의 Explore 탭에서 A, B, C 등 쿼리를 여러 개 추가하여 각기 다른 서비스의 로그를 동시에 조회할 수 있습니다.
- 위처럼 각 쿼리를 별도 블록으로 추가하면, 서로 다른 서비스 로그도 동시에 분석 가능하며, 동일한 traceId를 공유하는 경우 서비스 간 호출 흐름도 자연스럽게 연결됩니다.


<br>

### 5. Alert 조건 설정
    
설정해두면 슬랙 알림으로 장애나 이상 징후를 **사전 감지하고 대응**할 수 있습니다.
    
특히 부하 테스트 중에는 **성능 한계치를 넘는 시점을 정확히 캐치**할 수 있기 때문에 사용하면 좋습니다.
    
<br>

- 필요한 설정만 동일하게 적용

![image](https://github.com/user-attachments/assets/876dfd18-23c0-41d1-9fe4-2791d3b6dc39)



<br>
    
#### 1. CPU 사용률 50% 초과 경보
![image](https://github.com/user-attachments/assets/2d4137c3-2c4e-403d-8e87-0712f09d8c70)


```
process_cpu_usage > 0.5
```

- 현재 JVM 프로세스의 CPU 사용률이 50%를 초과할 경우 경보 발생
    
    → 점진적인 과부하 감지 목적
    
<br>
    
#### 2. CPU 사용률 80% 초과 경보
![image](https://github.com/user-attachments/assets/3b81cf40-4d63-49de-b826-968ed81d60fc)
   
```
process_cpu_usage > 0.8
```
    
- CPU 사용률이 80% 이상으로 급등하면 경고
    
    → 자원 한계 또는 병목 발생 가능성 판단
    
<br>
    
#### 3. GC Pause Time 경보 (1초 이상 지연)
![image](https://github.com/user-attachments/assets/3e4e3ce4-df0e-43db-b34f-3201f0eae3c2)

```
rate(jvm_gc_pause_seconds_sum[1m]) > 1
```
    
- 최근 1분 동안의 GC 총 정지 시간 합이 1초를 초과할 경우 경고
    
    → GC가 지나치게 자주 오래 발생한다면 메모리 문제 가능성
    
<br>
    
#### 4. 에러율 경보 (에러 요청 비율 > 10%)
![image](https://github.com/user-attachments/assets/4d01f5d0-646a-4e83-8156-21185108a8aa)

```
sum(rate(http_server_requests_seconds_count{status!~"2.."}[1m]))
/
sum(rate(http_server_requests_seconds_count[1m])) > 0.1
```
      
- 최근 1분 동안 2xx가 아닌 응답의 비율이 전체 요청 중 10% 초과할 경우 경보

    → HTTP 4xx, 5xx 에러가 급증하고 있는 상황

    → 서버 불안정 또는 API 오류 추정 가능
    


<br><br>

- 1~4 동일하게 적용 (단, IS ABOVE는 상황에 맞게 변경 필요)
![image](https://github.com/user-attachments/assets/4699e3a5-caa2-4650-b8d1-e0b4fa8bc70b)
![image](https://github.com/user-attachments/assets/e20183cf-27a7-4e23-8546-5a64cb7284e6)


- IS ABOVE는 특정 지표 값이 설정한 임계값을 초과했을 때 알림을 발생시키는 트리거입니다.
   - 예: CPU 사용률이 50%를 초과하면 알림 → `process_cpu_usage > 0.5` 쿼리를 기준으로, IS ABOVE 0.5 설정
   - 상황에 따라 IS BELOW, IS OUTSIDE RANGE 등으로 변경할 수 있으며, 값의 급증/급감 상황을 감지하는 데 유용합니다.


> 쿼리문의 종류나 임계값이 달라질 수 있으므로, 아래 연산자 설명을 참고하여 상황에 맞게 사용하시면 됩니다.

<br>

| 연산자       | 의미 |
|--------------|------|
| IS ABOVE     | 값이 지정 수치 초과 |
| IS BELOW     | 값이 지정 수치 미만 |
| IS OUTSIDE RANGE | 값이 지정된 범위를 벗어남 |
| IS WITHIN RANGE | 값이 지정된 범위 안에 있음 |
| IS NOT NULL  | 값이 존재함 (null 아님) |

<br><br>

## 6. JMeter 설정 및 시나리오 설계 (부하 테스트)

- 사용자 시나리오 기반 요청을 다량으로 보내며, 시스템의 **성능 한계 및 문제 발생 지점** 파악하기 위해 사용

<br>

### 테스트 시나리오 예시

실제 유저가 **좌석을 선점하거나 예매할 때 발생하는 트래픽**을 가정한 시나리오

| 항목 | 설정 예시 |
| --- | --- |
| 사용자 수 | 100명/1000명 |
| 반복 횟수 | 10회 (총 1000 요청/ 10000 요청) |
| 요청 경로 | http://localhost:19091/api/performancehalls/seat/status |
| HTTP 헤더 | Content-Type: application/json, Authorization |
| 결과 확인 | 리스너 → 결과 트리 / 요약 보고서 |

<br><br>

## 7. 주요 모니터링 지표 의미 설명

| 항목 | 지표  | 의미 |
| --- | --- | --- |
| CPU 사용률 | `process_cpu_usage`  | CPU 과부하 감지 |
| 요청 지연 시간 | `http_server_requests_seconds_*`  | 응답 지연 원인 파악
| GC 동작 | `jvm_gc_pause_seconds_count`, `jvm_gc_memory_allocated_bytes_total` | GC 튜닝 필요성 확인 |
| Thread 수 | `jvm_threads_live`  | 비정상적인 스레드 누수 감지 |
| 에러율 | `http_server_requests_seconds_count{status!~"2.."}`  | 시스템 불안정 경보 지표 |
| Trace 추적 | Zipkin에서 `traceId` 기반 트랜잭션 흐름 분석 | 요청 흐름 파악, 문제 구간 확인 |

<br>

- 모니터링을 통해 서비스 운영 중 **성능 병목**, **에러 증가**, **GC 문제**, **사용자 요청량 증가** 등 이상 징후를 실시간으로 파악할 수 있습니다.
- 이 설정을 통해 **JMeter → Gateway → 각 서비스 → 로그/Trace 기록 → Grafana 모니터링**의 관찰 루프 구축 완료

<br><br>

## 8. 이 모니터링 구성을 통해 할 수 있는 일

- 부하 테스트 중 **병목 구간 추적**
- 장애 발생 시 **정확한 원인 서비스와 구간 분석**
- 트래픽 급증 시 **GC 문제 / CPU 한계점 파악**
- 로그 기반으로 **사용자 요청 흐름, 상태 변화 기록 확인**
- 실시간 알림으로 **운영 중 사전 대응 체계 구축**

위 구성으로 **시스템 성능 진단부터 이슈 감지, 로그 기반 디버깅까지 모든 과정이 자동화된 모니터링 체계**를 갖출 수 있습니다.
<br><br>