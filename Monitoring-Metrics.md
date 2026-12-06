서비스 상태를 지표(Prometheus), 로그(Loki), 트레이스(Tempo) 세 가지로 수집한다. 모니터링 스택은 sogang004 에서 Docker compose 로 동작하며, 쿠버네티스 API 를 통해 모든 노드의 Pod 를 수집한다. 정해 둔 조건을 넘으면 알림이 울리고, AI 에이전트가 원인을 분석해 Discord 로 보고한다.

**1. 수집 구성**

```
API Pod (모든 노드) ──/metrics──▶ Prometheus ──▶ Alertmanager ──▶ AI 에이전트 ──▶ Discord
      │ 로그 ───────────────────▶ Alloy ──▶ Loki          │
      └ 트레이스(OTLP) ─────────▶ Alloy ──▶ Tempo          └──▶ Grafana (지표 · 로그 · 트레이스)
```

| 구성요소 | 역할 | 보관 기간 |
| --- | --- | --- |
| Prometheus | Pod 마다 15초 간격으로 지표 수집, 알림 규칙 평가 | 15일 |
| Alertmanager | 알림을 묶고 반복을 조절해 AI 에이전트로 전달 | |
| Loki + Alloy | API · DB 로그 수집과 저장 | 15일 |
| Tempo | 요청별 트레이스 저장 | 7일 |
| Grafana | 대시보드, 로그 · 트레이스 조회 | |

**2. 쿠버네티스 Pod 수집 방식**

API 가 여러 노드에 4개씩 뜨면서, 하나의 포트로 지표를 받으면 Pod 별 값이 섞이고 워커 노드의 로그가 빠지는 문제가 생겼다. 그래서 수집 방식을 바꿨다.

- **지표**: Prometheus 가 쿠버네티스 API 로 API Pod 목록을 찾고, API 서버를 거쳐(`pods/proxy`) Pod 마다 `/metrics` 를 수집한다.
- **로그**: Alloy 가 쿠버네티스 API 로 모든 노드의 Pod 로그를 읽는다.
- **트레이스**: 워커 노드의 Pod 가 sogang004 의 노드 IP 로 보낸다. 이 포트는 방화벽으로 클러스터 노드에만 열었다.
- 모니터링 전용 계정은 snip namespace 안에서 Pod 조회와 로그 · 지표 읽기만 할 수 있다(RBAC). Secret 이나 다른 namespace 에는 접근할 수 없다.

수집 job 은 환경별로 나눠 운영 알림과 섞이지 않게 한다.

| job | 대상 |
| --- | --- |
| `snip-api` / `snip-api-dev` | 운영 / 개발 API Pod |
| `snip-click-writer` / `snip-click-writer-dev` | 운영 / 개발 클릭 저장 작업자 |
| `snip-db` | 운영 DB |
| `snip-chaos-api` | 장애 실험 환경 API |

**3. 애플리케이션 지표**

API 와 click-writer 가 직접 내보내는 지표이다.

| 지표 | 의미 |
| --- | --- |
| `snip_http_requests_total` | 경로 · 상태 코드별 요청 수 |
| `snip_http_request_duration_seconds` | 경로별 응답 시간 |
| `snip_analytics_duration_seconds` | 분석 집계에 걸린 시간 |
| `snip_db_pool_connections_in_use` / `_max` | API 의 DB 연결 사용 수 / 최대 |
| `snip_redirect_cache_total` | 링크 캐시 적중 · 미적중 수 |
| `snip_click_queue_total` | 클릭을 큐에 넣은 결과별 건수 |
| `snip_click_stream_length` / `_pending` | 클릭 큐에 쌓인 건수 / 처리 중인 건수 |
| `snip_click_writer_events_total` | click-writer 가 저장한 클릭 수 |
| `snip_click_writer_batch_seconds` | 묶음 저장 한 번에 걸린 시간 |
| `snip_click_record_failures_total` | 클릭 저장 실패 수 |
| `snip_unhandled_exceptions_total` | 처리되지 않은 예외 수 |
| `snip_rate_limited_total` | IP 별 요청 제한으로 거부된 수 |
| `snip_build_info` | 실행 중인 이미지 태그 |

**4. 알림 규칙**

| 알림 | 조건 | 심각도 |
| --- | --- | --- |
| `SnipApiDown` | 지표 수집 실패 1분 | critical |
| `SnipHigh5xxRate` | 5xx 비율 5% 초과 2분 | critical |
| `SnipRedirectLatencyHigh` | 리다이렉트 p95 300ms 초과 5분 | warning |
| `SnipAnalyticsLatencyHigh` | 분석 API p95 1초 초과 5분 | warning |
| `SnipClickRecordFailures` | 클릭 저장 실패 발생 | warning |
| `SnipClickBacklog` | 클릭 큐에 5000건 이상이 5분 넘게 남음 (click-writer 또는 DB 쓰기 장애) | warning |
| `SnipOpsAgentUnreachable` | AI 에이전트로 알림 전달 실패. Discord webhook 으로 직접 보냄 | critical |

응답 시간 기준은 부하 테스트의 합격 기준과 같다. `SnipApiDown` 이 울리는 동안에는 나머지 알림을 보내지 않아 알림이 쏟아지지 않게 한다.

**5. 리소스 지표 (metrics-server)**

클러스터에 metrics-server 를 설치해 `kubectl top pods` 로 Pod 별 CPU · 메모리를 확인한다. 부하 테스트 중에는 5초마다 Pod CPU, DB 연결 수, 클릭 큐 길이를 기록해 병목이 어디인지 확인했다.

**6. 공용 서버에서의 수집 범위**

팀 서버는 다른 팀 컨테이너가 함께 도는 공용 서버이다. 그래서 수집 대상을 이름으로 `snip-api`, `snip-db` 등 우리 서비스로만 제한했다. 방문자 IP 는 트레이스에서도 내보내기 전에 지운다.
