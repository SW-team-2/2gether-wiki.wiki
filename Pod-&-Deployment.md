Snip 의 각 구성요소는 역할에 맞는 쿠버네티스 워크로드로 실행한다. 상태가 없는 API 와 웹은 Deployment, 데이터를 가진 DB 와 Redis 는 StatefulSet 을 사용한다. 매니페스트는 Kustomize 로 관리하며, 공통 정의(`base`)에 운영 · 개발 환경별 값(`overlays`)을 덮어쓴다.

**1. 워크로드 구성**

| 이름 | 종류 | 개수 | 역할 |
| --- | --- | --- | --- |
| `snip-api` | Deployment | 4 | API 서버. 시작 전 initContainer 가 DB 마이그레이션 실행 |
| `snip-click-writer` | Deployment | 2 | 클릭 큐(Redis Stream)를 묶어서 DB 에 저장 |
| `snip-web` | Deployment | 1 | Next.js 웹 화면 |
| `snip-redis` | StatefulSet | 3 | Redis(master 1 + replica 2) + Sentinel. Pod 마다 두 컨테이너 |
| `snip-db` | StatefulSet | 1 | PostgreSQL 16 |
| `snip-gateway-nginx` | Deployment | 2 | 로드 밸런서. Gateway 설정을 보고 컨트롤러가 만든다 |

API 와 click-writer 는 같은 이미지를 쓰고 실행 명령만 다르다.

**2. 리소스 설정**

| 이름 | 요청(request) | 상한(limit) |
| --- | --- | --- |
| API | CPU 100m, 메모리 128Mi | 메모리 512Mi |
| click-writer | CPU 50m, 메모리 96Mi | 메모리 256Mi |
| 웹 | CPU 50m, 메모리 96Mi | 메모리 384Mi |
| Redis | CPU 50m, 메모리 128Mi | 메모리 640Mi (데이터 400MB + 복제 여유) |

CPU 는 상한을 두지 않아 남는 CPU 를 쓸 수 있게 했고, 메모리는 상한을 두어 한 Pod 가 서버 메모리를 다 쓰지 못하게 했다.

**3. 헬스 체크**

| 종류 | 설정 | 이유 |
| --- | --- | --- |
| readiness | API: `/healthz` (DB 연결 확인), 웹: `/` | 준비되지 않은 Pod 로는 요청을 보내지 않는다 |
| liveness | API: 포트 연결만 확인 | DB 장애 때 API 가 계속 재시작되지 않게 |
| Redis | `redis-cli ping` | Redis 와 Sentinel 각각 확인 |

**4. 배치 규칙**

| 대상 | 규칙 | 효과 |
| --- | --- | --- |
| API, click-writer | topologySpreadConstraints (노드 간 차이 최대 1) | 워커 노드에 고르게 퍼져, 노드 하나가 죽어도 나머지가 처리 |
| Redis | podAntiAffinity (필수) + 노드 라벨 | 3개가 반드시 서로 다른 노드에 뜬다 |
| Gateway nginx | 노드 라벨 `snip.io/ingress` | 외부 IP 가 있는 sogang004 에만 뜬다 |
| 앱 Pod 전체 | 컨트롤 플레인 회피 (preferred) | 평소에는 워커에만 뜨고, 워커가 여럿 죽었을 때만 sogang004 에도 띄워 서비스를 유지 |

**5. 롤링 업데이트**

API 와 웹은 `maxSurge: 1, maxUnavailable: 0` 으로 설정했다. 새 Pod 하나를 먼저 띄우고, 준비가 끝나면 기존 Pod 하나를 내리는 방식을 반복한다. 배포 중에도 처리할 수 있는 Pod 수가 줄지 않는다.

**6. 보안 설정**

- 모든 Pod 는 root 가 아닌 사용자로 실행한다 (`runAsNonRoot`).
- 권한 상승을 막고, 커널 권한을 모두 제거하며, 기본 seccomp 프로필을 적용한다.
- 환경변수 중 비밀값은 Secret(`snip-env`)으로 전달한다. 서버의 `.env` 에서 스크립트로 만들며 Git 에 두지 않는다.
- Docker Hub 이미지는 비공개이므로 imagePullSecret 으로 받는다.

**7. 앱 설정 값**

| 설정 | 값 | 의미 |
| --- | --- | --- |
| DB 연결 풀 | Pod 당 5 + 추가 10 (최대 15) | API 4개 + click-writer 2개 = 최대 90 연결 |
| `FORWARDED_ALLOW_IPS` | `10.244.0.0/16` (Pod 대역) | 로드 밸런서가 전달한 방문자 IP 를 신뢰 |
| `REDIS_SENTINELS` | `snip-redis-sentinel:26379` | Sentinel 에 현재 master 주소를 물어 접속 |
| `CLICK_WRITE_MODE` | `stream` | 클릭을 Redis Stream 에 넣는다 (Write-behind) |
| `WEB_CONCURRENCY` | 1 (기본) | Pod 당 uvicorn 프로세스 수. 처리량을 더 늘릴 때 조정 |
