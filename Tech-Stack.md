Snip 은 Python(FastAPI) 백엔드와 Next.js 프론트엔드로 구성되며, Docker 이미지로 만들어 쿠버네티스 클러스터에 배포한다. 배포는 Jenkins 가 자동으로 하고, 운영 상태는 Grafana 계열 도구로 관찰한다. 아래는 영역별로 사용한 기술과 그 용도이다.

**1. 애플리케이션**

| 영역 | 기술 | 용도 |
| --- | --- | --- |
| 백엔드 | Python 3.13, FastAPI, uvicorn | API 서버 |
| | Pydantic | 요청 · 응답 검증 |
| | SQLAlchemy, Alembic | DB 모델, 스키마 마이그레이션 |
| | redis-py | 링크 캐시, 클릭 큐 (Sentinel 접속) |
| 프론트엔드 | Next.js 16, React 19, TypeScript | 웹 화면 |
| | Tailwind CSS, Recharts | 스타일, 분석 차트 |
| API 명세 | OpenAPI 3.0 | 백엔드 · 프론트엔드 간 약속 |

**2. 데이터 저장소**

| 기술 | 용도 |
| --- | --- |
| PostgreSQL 16 | 사용자 · 링크 · 클릭 기록 저장 |
| Redis 8.2 + Sentinel | 링크 조회 캐시, 클릭 기록 큐(Redis Stream). master 장애 시 자동 승격 |
| CloudNativePG 1.30 | DB 복제용 쿠버네티스 오퍼레이터 (설치만 완료, 적용 예정) |

**3. 인프라 · 배포**

| 기술 | 용도 |
| --- | --- |
| Docker, Docker Hub | 이미지 빌드와 저장 (비공개 저장소) |
| docker compose | 초기 배포, 로컬 개발, 모니터링 스택 실행 |
| Kubernetes v1.37 (kubeadm) | 서비스 실행 환경. 서버 5대 클러스터 |
| containerd, Calico | 컨테이너 런타임, Pod 네트워크 |
| Kustomize | 운영 · 개발 환경별 매니페스트 관리 |
| NGINX Gateway Fabric (Gateway API) | 로드 밸런서 |
| local-path-provisioner | DB · Redis 저장 공간 |
| metrics-server | Pod CPU · 메모리 확인 (`kubectl top`) |
| Jenkins | CI/CD 파이프라인 |
| SonarQube | 정적 분석, 테스트 커버리지 품질 기준 |

**4. 모니터링 · 운영**

| 기술 | 용도 |
| --- | --- |
| Prometheus | 지표 수집, 알림 규칙 평가 (15일 보관) |
| Alertmanager | 알림 묶기 · 전달 |
| Loki, Grafana Alloy | 로그 저장, 로그 · 트레이스 수집 |
| Tempo, OpenTelemetry | 분산 트레이스 (요청 하나가 API · DB · 외부 API 에서 쓴 시간) |
| Grafana | 대시보드, 로그 · 트레이스 조회 |
| Claude API, MCP | AI 장애 분석 에이전트, 장애 조사용 읽기 전용 도구 |
| Discord | 알림 · 분석 보고, 롤백 승인 버튼 |

**5. 테스트**

| 기술 | 용도 |
| --- | --- |
| pytest, ruff | 백엔드 테스트, 린트 |
| Playwright | 프론트엔드 E2E 테스트 |
| k6 | 부하 테스트 |

**6. 주요 선택 이유**

- **FastAPI**: 요청 · 응답 스키마로 API 명세(OpenAPI)를 바로 만들 수 있고, 타입 검증이 기본으로 들어 있다.
- **kubeadm**: 학교 팀 서버 여러 대를 묶어야 하므로, 단일 서버용 도구가 아닌 표준 쿠버네티스 설치 도구를 선택했다.
- **Gateway API + NGINX Gateway Fabric**: 기존 ingress-nginx 는 2026-03 에 유지보수가 종료되어, 그 후속 표준인 Gateway API 를 사용했다.
- **Redis Sentinel**: 캐시 데이터가 작아 데이터를 나누는 Redis Cluster 는 필요 없고, 장애 시 자동 승격만 있으면 충분했다.
- **Grafana 계열(Loki, Tempo, Alloy)**: 지표 · 로그 · 트레이스를 하나의 Grafana 에서 서로 연결해 볼 수 있다.
