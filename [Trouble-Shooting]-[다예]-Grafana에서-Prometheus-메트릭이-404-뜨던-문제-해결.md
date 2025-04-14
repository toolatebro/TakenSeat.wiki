<h3>원인</h3>
<ul>
<li>
<p>Prometheus는 <code inline="">http://host.docker.internal:19091/actuator/prometheus</code> 를 통해 <strong>Gateway에서 메트릭을 수집</strong>하고 있었음.</p>
</li>
<li>
<p>하지만 <strong>Grafana의 Prometheus Data Source를 Gateway 주소(19091)</strong> 로 설정해버림.</p>
</li>
<li>
<p>Grafana는 Prometheus에 직접 붙어야 하는데, <strong>게이트웨이에 잘못 연결</strong>되어 있었던 것.</p>
</li>
</ul>

<br><br>
<h3>문제</h3>
<ul>
<li>
<p>Grafana Explore 탭, Alert 설정 등에서 <strong>모든 쿼리 요청이 404 Not Found로 실패</strong></p>
</li>
<li>
<p>대표적인 오류 메시지:</p>
</li>
</ul>
<pre><code class="language-text">unexpected response with status code 404: {"path":"/api/v1/query","error":"Not Found"}
</code></pre>
<ul>
<li>
<p>Prometheus 자체는 정상 작동하고 있었고 <code inline="">/actuator/prometheus</code> 접근도 가능했으나,
Grafana가 <strong>잘못된 주소</strong>로 요청을 보냄.</p>
</li>
</ul>
<br><br>
<h3>해결</h3>

구성 요소 | 역할 | 연결 주소
-- | -- | --
Prometheus | 메트릭 수집기 | http://host.docker.internal:19091 (Spring App의 actuator)
Grafana | 메트릭 조회 및 시각화 | http://host.docker.internal:9090 (Prometheus 서버)


<blockquote>
<p><strong>Grafana는 Prometheus에게 직접 메트릭을 요청</strong>해야 한다.</p>
</blockquote>


<h4>설정 방법</h4>
<h5><code inline="">prometheus.yml</code></h5>
<pre><code class="language-yaml">global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'gateway-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: [ 'host.docker.internal:19091' ]
</code></pre>
<h5>Grafana 설정 (Data Source)</h5>

![image](https://github.com/user-attachments/assets/5b0f2a05-cf01-48e8-aa63-67e07b7a5f38)


<ul>
<li>
<p>Name: <code inline="">prometheus</code></p>
</li>
<li>
<p>Type: Prometheus</p>
</li>
<li>
<p>URL: <code inline="">http://host.docker.internal:9090</code> (게이트웨이 ❌ 아님)</p>
</li>
<li>
<p>Save &amp; Test → 성공 확인</p>
</li>
</ul>
<br><br>
<h3>결과</h3>

![image](https://github.com/user-attachments/assets/097c9cb4-be9c-4951-874a-7f9ee78ba76e)

<ul>
<li>
<p>Grafana에서 Explore 쿼리 정상 실행됨</p>
</li>
<li>
<p>Alert 조건 구성도 404 없이 잘 작동함</p>
</li>
<li>
<p>대시보드 패널에서도 실시간 지표 확인 가능</p>
</li>
</ul>
<br><br>
<h3>정리</h3>
<ul>
<li>
<p>Prometheus는 <strong>메트릭 수집기</strong>, Grafana는 <strong>그 메트릭을 조회하는 시각화 도구</strong></p>
</li>
<li>
<p>둘의 포트, 역할을 혼동하지 말자!</p>
</li>
<li>
<p>Prometheus가 수집하는 대상은 게이트웨이(19091)일 수 있지만, Grafana는 반드시 Prometheus 서버(9090)로 붙어야 한다</p>
</li>
</ul>
</body>
</html>