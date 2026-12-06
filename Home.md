Snip 은 긴 URL 을 짧은 주소로 바꿔 주고, 그 주소로 들어온 방문을 모아 분석해 보여 주는 URL 트래킹 서비스다. 이 위키는 Snip 을 팀 서버에 배포하고 운영하기 위해 구축한 인프라, 배포 자동화, 모니터링, 쿠버네티스 전환, 성능 개선 과정을 정리한다.

**1. 서비스 소개**

사용자는 닉네임으로 들어와 원본 URL 을 입력하고 단축 주소를 발급받는다. 단축 주소에 접속하면 원본 URL 로 이동(302)하고, 그 순간의 방문 정보(시각, 유입 경로, 기기, 브라우저)가 클릭 기록으로 저장된다. 분석 화면에서는 전체 클릭 수, 순 방문자 수, 유입 경로, 시간대별 방문을 확인할 수 있다.

방문자의 원본 IP 는 저장하지 않는다. 주 단위로 바뀌는 salt 로 해시한 값만 남겨 순 방문자를 센다.

**2. 프로젝트 목표**

서비스 기능 구현과 함께, 실제 운영 환경에서 필요한 DevOps 과정을 직접 구축하는 것을 목표로 한다.

- 코드를 올리면 자동으로 테스트하고 배포한다 (Jenkins CI/CD)
- 서비스 상태를 지표 · 로그 · 트레이스로 관찰하고, 장애가 나면 알림을 받는다 (Prometheus · Loki · Tempo · Grafana)
- 장애 원인을 AI 가 1차로 분석하고, 사람이 승인하면 롤백한다 (AI 장애 분석 에이전트)
- 단일 서버 구성을 쿠버네티스 클러스터로 옮기고, 서버 5대로 확장한다
- 로드 밸런싱, 캐싱으로 처리량과 장애 내성을 높이고, 부하 테스트로 효과를 측정한다

**3. 진행 경과**

| 시기 | 내용 |
| --- | --- |
| 2026-09 말 | Docker 이미지, docker compose, Jenkins 파이프라인으로 팀 서버 자동 배포 시작 |
| 2026-11 중순 | 운영 모니터링 스택(Prometheus · Loki · Grafana · Alertmanager), 배포 이력 · 롤백 스크립트 |
| 2026-11 중순 | AI 장애 분석 에이전트, Discord 롤백 승인, Jenkins 빌드 실패 AI 분석 |
| 2026-11-27 | 개발 · 운영 환경을 docker compose 에서 쿠버네티스로 전환 |
| 2026-11-30 ~ 12-06 | 워커 노드 4대 추가, 로드 밸런서 · Redis 캐시 · 클릭 Write-behind 적용, 단계별 부하 테스트 |
| 2026-12-06 | 운영 환경에 확장 구성 적용 완료 |

**4. 위키 구성**

- **Project Overview**: 프로젝트 소개, [[아키텍처 구성도|Architecture]], [[기술 스택|Tech Stack]], [[팀 운영방안|Team Management]]
- **Infrastructure & Deployment**: [[서버 인프라|Server Infrastructure]], [[Docker|Docker]], [[Jenkins CI/CD|Jenkins-CI-CD]], [[배포 프로세스|Deployment Process]]
- **Monitoring & Observability**: [[Grafana 대시보드|Grafana Dashboard]], [[모니터링 지표|Monitoring Metrics]], [[장애 및 로그 분석|Log & Troubleshooting]]
- **Kubernetes**: [[환경 구축|Kubernetes Setup]], [[Kubernetes 전환|Kubernetes Migration]], [[Pod 및 Deployment|Pod & Deployment]], [[Service 및 Ingress|Service & Ingress]], [[배포 자동화|Kubernetes-CI-CD]]
- **Performance Optimization**: [[캐싱|Caching]], [[로드 밸런싱|Load Balancing]], [[서버 분산 아키텍처|Distributed Architecture]]

**5. 저장소**

- 백엔드 (API, DB 마이그레이션, 인프라 · 모니터링 설정, 부하 테스트): [SW-team-2/Snip-Backend](https://github.com/SW-team-2/Snip-Backend)
- 프론트엔드 (웹 화면): [SW-team-2/Snip-Frontend](https://github.com/SW-team-2/Snip-Frontend)
