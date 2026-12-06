장애가 발생하면 알림을 받고, 로그와 트레이스로 원인을 찾아 조치한다. 반복되는 1차 조사는 AI 에이전트가 맡아 Discord 로 보고하고, 조치(롤백)는 사람이 승인한다. 알림별 확인 순서는 RUNBOOK 문서에 정리해 두어 누구든 같은 순서로 대응할 수 있게 했다.

**1. 로그 형식**

API 로그는 한 줄에 JSON 하나로 남긴다. 운영 환경은 JSON, 로컬 개발은 읽기 쉬운 텍스트 형식이다.

- 모든 요청에 요청 ID(`request_id`)를 붙이고, 응답 헤더 `X-Request-Id` 로도 돌려준다. 같은 요청에서 남긴 로그를 이 값으로 모을 수 있다.
- 트레이스가 켜져 있으면 로그에 `trace_id` 가 함께 남아, 로그에서 그 요청의 트레이스로 바로 이동할 수 있다.
- 방문자의 원본 IP 는 로그와 트레이스에 남기지 않는다.

**2. 로그 조회 (Loki)**

Grafana → Explore → Loki 에서 조회한다.

```
{container="snip-api"} |= "<request_id>"          # 특정 요청의 로그
{container="snip-api"} | json | level="error"     # 에러 로그
```

**3. 장애 대응 흐름**

```
알림 발생 ─▶ Alertmanager ─▶ AI 에이전트 ─▶ 원인 조사 (MCP 읽기 도구) ─▶ Discord 보고
                                                                         │ 롤백 권장 시
                                                                         ▼
                                                        [롤백 승인] 클릭 ─▶ 롤백 실행 서버 ─▶ deployctl.sh rollback
```

- **AI 에이전트**: 알림을 받으면 Claude 가 MCP 도구로 Pod 상태, 에러 로그, 서비스 지표, 배포 이력을 조사하고 원인과 권장 조치를 Discord 로 보고한다. 알림이 해결되면 해결 메시지도 보낸다.
- **MCP 도구**: `get_pod_status`, `search_error_logs`, `get_service_metrics`, `get_deployment_history` 네 가지이며 모두 읽기 전용이다. AI 는 서비스를 바꿀 수 없다.
- **롤백 승인**: 최근 배포가 원인이면 보고에 승인 버튼이 붙는다. 지정한 역할의 팀원이 승인해야만 별도의 실행 서버가 롤백한다.
- **안전망**: AI 에이전트가 응답하지 않으면 `SnipOpsAgentUnreachable` 알림이 Discord webhook 으로 직접 온다.
- 장애 실험 환경(`snip-chaos`)의 알림에는 롤백 버튼을 붙이지 않아 운영이 실수로 바뀌지 않게 한다.

**4. RUNBOOK (알림별 대응 순서)**

`ops/monitoring/RUNBOOK.md` 에 알림마다 먼저 볼 것과 조치 순서를 적었다.

| 알림 | 주요 확인 |
| --- | --- |
| `SnipApiDown` | Pod 상태 · 재시작 횟수, 최근 배포 여부 |
| `SnipHigh5xxRate` | 에러 로그, 최근 배포 → 필요하면 롤백 |
| `SnipRedirectLatencyHigh` | DB 연결 사용 수, 느린 요청 트레이스 |
| `SnipAnalyticsLatencyHigh` | 분석 집계 시간, DB 부하 |
| `SnipClickRecordFailures` | 클릭 저장 실패 로그, DB 상태 |
| `SnipClickBacklog` | click-writer 상태 · 로그 |

공통으로 먼저 Pod 상태, 최근 에러 로그, 현재 이미지, 최근 배포 이력을 확인한다. DB 를 백업에서 되살리는 절차도 RUNBOOK 에 있다.

**5. 빌드 실패 분석**

CI 에서 빌드나 테스트가 실패하면 Jenkins 가 로그를 Claude API 로 분석해 Discord 로 보고한다 ([[Jenkins CI/CD 파이프라인|Jenkins-CI-CD]] 참고). 운영 장애와 같은 Discord 채널에서 원인을 바로 확인할 수 있다.

**6. 로그로 원인을 찾은 사례**

| 상황 | 로그 · 지표에서 본 것 | 결론과 조치 |
| --- | --- | --- |
| DB 장애 실험 뒤 측정 도구가 "클릭 2건 유실"로 보고 | click-writer 로그에 `step failed`(DB 접속 실패) → `recovered` → 81초 뒤 `reclaimed 2 pending click events` | 유실이 아니라 처리 중이던 2건이 60초 뒤 다시 처리된 것. 측정 도구가 큐가 빌 때까지 기다리도록 고치고, click-writer 가 자기 미처리 건을 먼저 다시 시도하게 개선 |
| 로드 밸런서 적용 직후 외부 접속 실패 | Gateway nginx Pod 가 입구 노드(sogang004)가 아닌 다른 노드에 1개만 뜸 | nginx 설정(NginxProxy)보다 Gateway 가 먼저 생긴 것이 원인. 컨트롤러를 재시작해 맞추고, 적용 스크립트가 순서를 지키고 어긋나면 경고하도록 수정 |
| API 가 워커 노드로 옮겨진 뒤 트레이스 수집 주소에 닿지 않음 | 워커 노드 Pod 에서 수집 주소(sogang004 의 Docker 내부 주소 `172.17.0.1:4318`)로 접속 시험 | Docker 내부 주소는 같은 서버에서만 닿음. 노드 IP(`163.239.77.77:4318`)로 보내도록 바꾸고, 방화벽으로 클러스터 노드만 허용 |
