# 1. 개요
Kafka 이벤트 로그를 추적하던 중, traceId와 spanId가 요청 흐름을 제대로 연결하지 못하는 문제가 발생했습니다.

비록 traceId와 spanId는 애플리케이션의 핵심 기능과 직접 연결되어 있지는 않지만, 이 정보가 없으면 시스템의 가시성과 디버깅 능력이 크게 저하됩니다. 장기적으로는 문제 해결 속도가 느려지고, 운영 비용이 증가할 위험이 있습니다.

소규모 시스템에서는 수동 로그 분석으로 어느 정도 대응할 수 있으나, 마이크로서비스가 많아지거나 트래픽이 급격히 증가하는 경우에는 traceId와 spanId 없이는 문제를 효과적으로 추적하고 관리하기 어렵습니다.


# 2. 요구사항
- Kafka 이벤트 로그에 traceId, spanId가 포함되어야 한다.


# 3. 비동기 통신 시 분산 추적 방식 비교

## 🛰 Micrometer Tracing
**Spring Boot 3.x 버전부터 기존 Spring Cloud Sleuth를 대체한 공식 분산 추적 솔루션.**

### 장점

- Spring 생태계와의 뛰어난 통합성

- 대부분의 설정이 자동화되어 있음

- 메트릭과 추적이 통합된 관찰성 API 제공

- Zipkin, Jaeger 등 다양한 백엔드 지원

### 단점

- Spring 프레임워크에 강하게 종속됨

- 기존 Spring Cloud Sleuth 사용자에게는 마이그레이션 필요

- 새로운 관찰성 API에 대한 추가 학습 필요

- 주로 Java/Spring 환경에 최적화되어 있음

## 🌐 OpenTelemetry
**CNCF(Cloud Native Computing Foundation) 주도의 오픈소스 분산 추적 표준.**

### 장점

- 특정 프레임워크나 벤더에 종속되지 않음

- Java, Go, Python, JavaScript 등 다양한 언어 지원

- 업계 표준으로 빠르게 자리잡아 높은 호환성

- 추적, 메트릭, 로그를 통합하는 완성도 높은 관찰성 프레임워크

- Java 환경에서는 에이전트를 통한 자동 계측 지원

- Kubernetes, Prometheus 등 클라우드 네이티브 스택과 자연스러운 통합

### 단점

- 초기 설정 및 구성이 Micrometer Tracing보다 복잡함

- Spring Boot 환경에서 자동화 지원이 상대적으로 적음

- 새로운 개념과 API에 대한 학습 곡선 존재

# 4. 최종 결정
**우리는 OpenTelemetry를 도입하기로 결정하였다.** <br>

선택 이유

1. Docker 및 Docker Compose를 통한 애플리케이션 배포 특성상, "환경 독립성"과 "언어에 구애받지 않는 추적 기능"이 필수적이었다.
 
2. OpenTelemetry는 업계 표준으로 자리잡고 있으며, 다양한 툴 및 플랫폼과의 호환성이 뛰어나다.

3. Java뿐 아니라 Go, Python, Node.js 등 여러 언어를 지원하여 다중 언어 기반의 마이크로서비스 아키텍처에 적합하다.

4. 대규모 트래픽 환경에서도 안정적인 확장성과 고가용성을 제공한다.

5. 따라서, 장기적 관점에서 OpenTelemetry를 선택함으로써 시스템 가시성과 운영 효율성을 동시에 강화하고자 한다.