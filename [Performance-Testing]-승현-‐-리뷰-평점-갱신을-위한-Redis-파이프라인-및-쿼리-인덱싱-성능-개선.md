# 목적

![image](https://github.com/user-attachments/assets/fd8d8c83-2465-4b2d-8c91-724a3735571d)


![image](https://github.com/user-attachments/assets/f30f0cc1-56d3-47e3-bcb7-52e20c252beb)

현재 시스템에서는 각 공연에 대한 리뷰 평점을 갱신하기 위해 DB에서 performanceId 별로 평점과 리뷰 수를 조회한 후, 이를 Redis에 저장하고 있습니다. <br>
그러나 이 방식은 리뷰 수가 많아질수록 성능에 문제가 발생하고, Redis에 저장할 때마다 개별적으로 요청을 보내게 되어 네트워크 통신에서 큰 오버헤드가 발생합니다. <br>
이 문제를 해결하기 위해 쿼리 인덱싱과 Redis Pipeline을 도입하여 성능을 개선하고자 합니다.

### 문제점
* 다수의 Redis 요청: 현재 방식에서는 반복문을 사용하여 각 performanceId에 대한 리뷰 평점을 Redis에 갱신할 때마다 서버에 개별 요청을 보내므로, 지나치게 많은 **RTT(Round Trip Time)**가 발생합니다.

* 성능 저하: 리뷰가 많아질수록 Redis 요청 횟수가 급증하며, 이로 인해 성능이 크게 저하됩니다.

### 해결 방안
* 쿼리 인덱싱 추가: 데이터베이스 쿼리 성능을 개선하기 위해, 인덱스를 추가하여 performanceId별로 평점과 리뷰 수를 더 효율적으로 조회합니다.

* Redis Pipeline 도입: Redis에 요청을 한 번에 묶어서 전송하는 Redis Pipeline을 도입하여, 네트워크 통신 횟수를 줄이고 처리 성능을 개선합니다.


# Query Index 도입 이유
쿼리에서 performanceId와 deletedAt을 기준으로 데이터를 조회하고 있으므로, 해당 필드에 인덱스를 추가하여 성능을 최적화할 수 있다고 생각했습니다. <br>
 인덱스를 추가함으로써 데이터베이스가 데이터를 빠르게 검색하고 조회 성능을 대폭 향상시킬 수 있습니다..


* 조회 시간 단축
* DB 부하 감소
* 대량 데이터 처리 시 성능 안정성 확보

# Redis pipline 도입 이유
기존의 방식에서는 Redis에 저장할 때마다 각각 요청을 보내고 응답을 받으므로, 매번 네트워크 통신이 이루어집니다. <br>
이로 인해 시간이 많이 소모되며 성능에 큰 영향을 미칩니다.<br><br>

반면, Redis Pipeline을 도입하면 모든 요청을 하나로 묶어 한 번에 Redis 서버로 전송할 수 있습니다. 이렇게 함으로써 다음과 같은 이점들이 발생합니다:
* 속도 향상: 네트워크 통신 횟수를 대폭 줄여 처리 속도가 크게 향상됩니다.
* 서버 부하 감소: Redis 서버에 보내는 요청을 묶어 처리하므로 부하가 줄어듭니다.
* Redis 통신 최적화: 네트워크 비용을 최소화하고 Redis 서버의 응답 시간을 단축시킬 수 있습니다.


# Before

<img width="749" alt="image" src="https://github.com/user-attachments/assets/e7586754-1c3a-42f3-8c42-2e5034e65bb1" />

* performanceId 를 기준으로 각 공연마다 30개의 리뷰를 가지고있다.
* 총 3개의 데이터를 반복문으로 직접 갱신해주고있습니다.
* 결과적으로 Redis 서버에서 같은 요청이 3번이나 반복된다.

### 문제점
* 공연 당 리뷰 갱신 시 Redis 요청이 매번 반복된다.

* 공연 수 및 리뷰 수가 증가할수록 요청 수가 기하급수적으로 증가한다.

* 성능 저하 및 네트워크 병목 발생



# After

![image](https://github.com/user-attachments/assets/d2f5bae3-f2ee-47dc-8e1d-e15c4e38d72b)


![image](https://github.com/user-attachments/assets/a8903559-f5d4-4da3-a225-a39990d5f267)


<img width="754" alt="image" src="https://github.com/user-attachments/assets/723971ad-5cc0-40fe-84cd-10f81ba19e94" />


Redis Pipeline을 도입하면서 여러 개의 Redis 요청을 하나로 묶어서 한 번에 처리할 수 있게되었습니다.
네트워크 비용을 줄이고, Redis 서버 처리 효율을 최적화했습니다.
또한 쿼리 인덱싱을 추가해 데이터베이스 조회 성능을 최적화해 성능이 조금 더 빨라진것을 확인할 수있었습니다.


# 적용 전후 비교

| 항목                  | 개선 전 (Before)                         | 개선 후 (After)                           |
|-----------------------|-------------------------------------------|-------------------------------------------|
| Redis 요청 방식         | 요청마다 개별 통신 (반복문)                | Pipeline으로 요청 일괄 처리               |
| Redis 요청 수           | N번 (`performanceId` 수 만큼)            | 1번 (모든 요청 묶음)                     |
| 네트워크 통신 비용      | 매우 높음 (RTT 매번 발생)                 | 매우 낮음 (RTT 1회 발생)                  |
| DB 조회 성능           | 인덱스 미적용, 검색 시간 증가              | 인덱스 적용, 빠른 검색 가능               |
| 처리 시간              | 느림 (리뷰 수 증가 시 급격히 악화)          | 빠름 (리뷰 수 증가에도 안정적)             |
| 서버 부하               | Redis 서버 부하 심화                      | Redis 서버 부하 감소                     |
