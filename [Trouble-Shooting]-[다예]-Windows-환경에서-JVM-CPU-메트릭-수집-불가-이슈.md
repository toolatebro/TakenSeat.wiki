
## 이슈

- **문제**: 로컬 환경에서 Prometheus + Grafana 기반 JVM 모니터링 시 `process_cpu_usage`, `system_cpu_usage` 메트릭이 수집되지 않음
- **현상**: 해당 메트릭이 `-1.0` 로 고정되어 있고, Grafana에서도 그래프가 그려지지 않음
- **환경**:
    - 문제가 발생한 환경: Windows 10 (로컬 실행)
    - 정상 동작한 환경: Windows 11, macOS
    - JVM: OpenJDK 17
    - Spring Boot Actuator + Micrometer + Prometheus

**해당 현상이 Windows 10에만 국한된 것인지 확정할 수는 없으나, JVM이 OS 시스템 메트릭을 읽지 못하는 환경적 제한일 가능성이 있음!**

<br><br>

## 발생한 에러 및 증상
![image](https://github.com/user-attachments/assets/45357318-6139-47d0-9903-216d2e94e62b)

- **문제 위치**: Prometheus → Spring Boot `/actuator/prometheus` → Grafana
- **UI 증상**
    - Grafana에서 `process_cpu_usage`, `system_cpu_usage` 값이 항상 `-1.0` 로 고정
- **로그/출력**
    - Prometheus `/metrics` 확인 시 해당 지표는 항상 `-1.0`로 표시
- **기타**
    - Prometheus scrape 상태는 `UP`
    - Grafana 쿼리 정상
    - Spring Boot 앱 자체는 정상 구동

<br><br>

## 원인 분석 과정

### 1. 예상 원인

- JVM 또는 Micrometer 설정 누락
- Prometheus scrape 설정 오류
- Grafana 시각화 쿼리 문제

<br>

### 2. 확인 및 디버깅 흐름

| 시도 항목 | 결과 | 비고 |
| --- | --- | --- |
| Prometheus `/targets` 상태 확인 | UP 상태 | 수집 시도는 정상 |
| `/actuator/prometheus` 출력 확인 | 메트릭 출력은 있음 | 단, 값은 `-1.0` 고정 |
| Grafana 쿼리 조정 | 무효 | 메트릭 자체가 이상 |
| Prometheus scrape_interval, relabel 추가 | 무효 | 수집 타이밍 문제 아님 |
| JVM 옵션 `-XX:+UseContainerSupport` 등 추가 | JVM 실행 불가 | Windows JVM에서 미지원 |
| Node Exporter 도입 | 효과 없음 | `process_cpu_usage`는 JVM 내부 메트릭 |
| OS 변경 (Mac, Windows 11) | 정상 작동 | 동일 설정으로 메트릭 수집 성공 |
| Docker로 실행 | 정상 작동 | 메트릭 값이 제대로 수집됨 |

<br><br>

## 도출된 결론

- `process_cpu_usage`, `system_cpu_usage` 메트릭은 JVM이 **OS의 시스템 리소스(CPU 사용량 등)** 을 직접 읽어와야 함
- 일부 로컬 환경에서는 JVM이 이를 **읽지 못하거나 지원하지 않음**
- Micrometer 또는 underlying JVM native API가 OS에서 필요한 정보를 반환하지 않으면, 해당 지표는 `-1.0`으로 고정됨

이 현상은 **Windows 10만의 문제가 아닐 수도 있음**

→ 특정 환경 조건(로컬, JVM 벤더, 실행 방식 등)에 의해 발생하는 것으로 보임

<br><br>

## 최종 해결 방법

### Docker 컨테이너 기반으로 실행

JVM이 시스템 정보를 못 읽는 환경이라면, 환경을 바꿔봄

```bash
# 이미지 빌드
docker build -t taken_gateway:0.1 .

# 실행
docker run -d -p 19091:19091 taken_gateway:0.1

```

<br>

### 실행 결과
![image](https://github.com/user-attachments/assets/5fe15eed-9fcd-41a6-b103-472f5313b10b)


| 메트릭 | 상태 |
| --- | --- |
| `process_cpu_usage` | 정상 값 출력 |
| `system_cpu_usage` | 실시간 변화 감지 |
| Grafana 시각화 | 정상 그래프 출력 |

 Docker 환경에서는 JVM이 내부 리눅스 커널을 통해 시스템 정보를 안정적으로 수집할 수 있었다!

<br><br>

## 해결 과정 요약

| 시도 | 결과 | 요약 |
| --- | --- | --- |
| Micrometer & Spring 설정 점검 | 실패 | 설정 문제 아님 |
| JVM 실행 옵션 변경 | 실패 | 일부 옵션은 지원하지 않음 |
| Prometheus & Grafana 설정 튜닝 | 실패 | 메트릭 자체가 이상 |
| Node Exporter 도입 | 실패 | JVM 내부 메트릭엔 영향 없음 |
| OS 변경(macOS, Win11) | 성공 | 동일 설정으로 정상 수집됨 |
| Docker 기반 실행 | 성공 | JVM 메트릭 정상 수집됨 |
- JVM 시스템 메트릭(`process_cpu_usage` 등) 수집이 필요하다면, **Docker 기반 또는 리눅스 기반 OS 환경**에서 실행하는 것이 안정적이다
- 개발 환경에서도 가능한 한 **Docker Compose 기반 실행**을 권장








































