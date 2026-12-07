처음에는 팀 서버 한 대에서 docker compose 로 API 와 DB 를 실행했다. 서버를 여러 대로 늘리고 장애에 스스로 복구되는 구성을 만들기 위해, 2026-11-27 에 개발 환경과 운영 환경을 차례로 쿠버네티스로 전환했다. 서비스 중단을 최소화하기 위해 새 환경을 먼저 띄워 시험한 뒤 한 번에 넘기는 방식을 사용했다.

**1. 전환 이유**

- docker compose 는 서버 한 대 안에서만 동작해, 여러 서버로 API 를 나눠 띄울 수 없다.
- 컨테이너가 죽거나 서버가 멈추면 사람이 직접 다시 띄워야 한다.
- 배포 중에 기존 컨테이너를 내리고 새 컨테이너를 올리는 사이 서비스가 잠깐 끊긴다.

쿠버네티스는 Pod 를 여러 노드에 나눠 띄우고, 죽은 Pod 를 자동으로 다시 만들며, 새 Pod 가 준비된 뒤에 기존 Pod 를 내리는 롤링 업데이트를 지원한다.

**2. 전환 절차 (병행 시험 → 전환)**

1. 서버의 `.env` 로 쿠버네티스 Secret 을 만들고, 비공개 이미지를 받기 위한 Docker Hub 인증 정보를 등록한다.
2. 기존 docker 컨테이너가 8888 · 8081 포트를 쓰는 동안, 쿠버네티스 환경은 시험용 포트(18888 · 18081)로 띄워 동작을 확인한다.
3. Jenkins 의 배포 방식을 쿠버네티스로 바꾸는 커밋을 머지한다.
4. 전환 스크립트(`cutover.sh`)를 실행한다. 기존 컨테이너를 멈추고, DB 데이터를 마지막으로 복사한 뒤, 쿠버네티스 환경을 실제 포트로 연다.

개발 환경을 먼저 전환해 확인한 뒤 같은 절차로 운영 환경을 전환했다.

**3. DB 데이터 이전**

API 를 멈춰 새 데이터가 쓰이지 않게 한 뒤, 기존 DB 컨테이너에서 `pg_dump` 로 내보내 쿠버네티스의 DB Pod 에 `pg_restore` 로 넣는다. 한 트랜잭션으로 복원해 실패하면 아무것도 바뀌지 않는다. 복원이 끝나면 API 를 다시 켠다.

**4. compose 와 같게 맞춘 것**

기존 설정과 연동을 그대로 쓸 수 있도록 이름과 보안 설정을 맞췄다.

| docker compose | 쿠버네티스 |
| --- | --- |
| DB 서비스 이름 `db` | Service 이름 `db` → `DATABASE_URL` 그대로 사용 |
| 컨테이너 이름 `snip-api`, `snip-db` | 컨테이너 이름 동일 → 로그 · 지표 조회 쿼리 그대로 사용 |
| `no-new-privileges` | `allowPrivilegeEscalation: false` |
| `cap_drop: ALL` | `capabilities.drop: [ALL]` |
| Jenkins 가 실행하던 `alembic upgrade head` | API Pod 의 initContainer(`migrate`)가 실행 |

**5. compose 와 달라진 것**

- **헬스 체크 분리**: readiness 는 `/healthz`(DB 연결 포함), liveness 는 포트만 본다. DB 장애 때 API 가 재시작을 반복하지 않게 하기 위해서이다.
- **롤링 업데이트**: 새 Pod 가 준비된 뒤에 기존 Pod 를 내린다(`maxUnavailable: 0`). 배포 중에도 서비스가 끊기지 않는다.
- **비밀값**: `.env` 파일 대신 쿠버네티스 Secret(`snip-env`)으로 전달한다. 비밀값은 Git 에 두지 않는다.

**6. 함께 바꾼 운영 도구**

| 도구 | 변경 |
| --- | --- |
| Jenkins | `docker compose up` 대신 `kubectl set image` 로 배포 ([[Kubernetes 배포 자동화|Kubernetes-CI-CD]]) |
| 배포 이력 · 롤백(`deployctl.sh`) | 쿠버네티스 모드 추가. 명령과 이력 형식은 그대로 |
| Prometheus · Alloy | Docker 컨테이너 대신 쿠버네티스 API 로 Pod 의 지표와 로그 수집 |
| AI 장애 분석 도구 | Docker 대신 쿠버네티스에서 Pod 상태 조회 |

**7. 전환 이후 확장**

전환 직후에는 노드 1대에 API 1개, DB 1개로 기존과 같은 구성이었다. 이후 워커 노드 4대를 붙이고 로드 밸런서, API 4개, Redis, click-writer 를 더해 지금의 분산 구성으로 넓혔다 ([[서버 분산 아키텍처|Distributed Architecture]]).
