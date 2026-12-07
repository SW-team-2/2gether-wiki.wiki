담당: 김동헌 (rerorn2021) · 최종 갱신 2026-12-06

Snip 의 테스트는 **개발 단계**와 **운영 단계**로 나뉜다. 개발 단계 테스트는 코드가 바뀔 때마다 배포 전에 돌아 결함 있는 코드가 배포되지 않게 막고, 운영 단계 테스트는 배포된 환경에 일부러 장애를 넣어 감지 · 분석 · 복구가 제대로 되는지 본다. 이 페이지는 개발 단계 테스트(테스트 코드) 전체를 정리하고, 세부 내용은 [[단위 테스트|Unit Test]] · [[통합 테스트|Integration Test]] 페이지에 나눠 적는다.

**1. 테스트 전략**

| 구분 | 언제 | 무엇으로 판단 | 페이지 |
| --- | --- | --- | --- |
| 개발 단계 | 코드 변경 시, 배포 전 (로컬, Jenkins Test 단계) | pytest · Playwright 통과 여부 | 이 페이지, 단위 · 통합 테스트 |
| 성능 검증 | 구성 변경 전후 | k6 응답 시간 · 처리량 | 부하 테스트 |
| 운영 단계 | 배포된 쿠버네티스 환경 (`snip-chaos`) | 경보 → AI 분석 → Discord → 복구 | [[장애 실험 (c1-c5)|Chaos Experiments]] |

운영 단계에서 찾은 문제의 해결책은 결국 코드 변경이므로 다시 개발 단계(PR → 테스트 → 배포)를 거친다. 예를 들어 장애 실험 c3(X-User-Id 위조)의 해결책인 무작위 사용자 id 는 `tests/test_users.py` 의 테스트와 함께 머지됐다.

**2. 단위 · 통합 구분 기준**

**HTTP 요청부터 시작하면 통합, 함수를 직접 부르면 단위**로 나눈다. 인메모리 SQLite · fakeredis · 가짜 Claude 는 테스트 도구로 보고 단위 테스트에서도 쓴다.

| 구분 | 범위 | 예 | 개수 |
| --- | --- | --- | --- |
| 단위 | 검증 규칙 · 서비스 함수 · 캐시 · 클릭 큐 | `test_link_request`, `test_clicks`, `test_cache`, `test_click_writer`, `test_properties` | 약 190 |
| 통합 | API 요청 → 검증 → 서비스 → DB → 응답 | `test_links_*`, `test_redirect`, `test_analytics`, `test_api_fuzz`, `test_failure_paths` | 약 350 |
| E2E | 브라우저 화면 흐름 (프론트엔드) | Playwright 3개 파일 | 5 |
| 운영 도구 | AI 장애 분석 에이전트 · MCP 도구 · failover | `ops/monitoring/*/tests` | 189 |

백엔드 테스트 대부분이 통합 쪽인 이유는, 실제로 깨지면 문제가 되는 것이 API 응답(상태 코드 · 에러 형식 · 집계 값)이기 때문이다. 함수 하나보다 요청 하나를 단위로 검사하는 편이 명세(`openapi.yaml`)와 바로 비교된다.

**3. 테스트 환경**

| 항목 | 방식 | 이유 |
| --- | --- | --- |
| DB | 테스트마다 새 인메모리 SQLite (`tests/conftest.py`) | 테스트끼리 데이터가 섞이지 않고 빠르다 |
| Redis | fakeredis | 캐시 · 클릭 큐 동작을 Redis 서버 없이 확인 |
| Claude API | 가짜 클라이언트 (`fake_claude` fixture) | 비용 없이 요약 · 실패 경로 확인. 호출 인자도 검사 |
| 시각 | 함수 인자 · monkeypatch 로 고정 | KST 주 경계, 지난주 같은 기간 계산 |
| Hypothesis | 예제 DB 는 쓸 수 있는 폴더에서만, 시간 제한 없음 | Jenkins 의 테스트 컨테이너는 `/app` 쓰기 불가, 실행 속도 편차 큼 |

SQLite 와 운영 DB(PostgreSQL)는 다르게 동작하는 부분이 있다(NUL 문자 저장, NULL 정렬 순서). 이 차이로 놓친 결함은 property test 로 찾았다([[단위 테스트|Unit Test]] 3절).

**4. 실행**

| 어디서 | 명령 | 비고 |
| --- | --- | --- |
| 로컬 | `python -m pytest -q` | `--cov=app` 로 커버리지 |
| Jenkins Test 단계 | 배포할 이미지로 임시 컨테이너를 만들어 실행 | 실패하면 Push · Deploy 안 함, AI 실패 분석 ([[Jenkins CI/CD 파이프라인|Jenkins-CI-CD]]) |
| SonarQube | 커버리지 업로드 · 품질 기준 | 개발 브랜치(`main`)만 |
| mutation (mutmut) | `TZ=UTC HYPOTHESIS_PROFILE=mutmut mutmut run` | 오래 걸려 push 마다 돌리지 않음. WSL · Docker 에서 수동 실행. 수동 Jenkins Job 용 `ci/Jenkinsfile.mutmut` 은 있으나 Job 은 아직 만들지 않음 |
| 프론트 E2E | Jenkins Test 단계에서 Playwright (mock 모드) | 백엔드 없이 화면 흐름만 |
| 운영 도구 | 각 폴더에서 `pytest` (컨테이너) | CI 에 포함되지 않음 |

**5. 현재 수치 (2026-12-06, `main`)**

| 항목 | 값 |
| --- | --- |
| 백엔드 테스트 | 537 통과, 0 실패 |
| 라인 커버리지 | 97% (1686줄 중 59줄 미실행) |
| mutation 점수 | 93.3% (기존 대상 8개 파일, 2026-12-08 `main`). 새 모듈 3개 포함 85.8% (7절) |
| 프론트 E2E | 5 시나리오 |

커버리지는 테스트 보강(#87) 직후 99.9% 였고, 이후 Redis 캐시 · 클릭 워커 · 트레이싱이 추가되며 97% 가 됐다. 빠진 줄은 대부분 클릭 워커의 실행 루프와 프로세스 진입점이다.

**6. 테스트 보강 (#87)**

커버리지가 98% 였지만, "실행된 줄" 이 "검증된 동작" 을 뜻하지는 않는다. 그래서 커버리지가 놓치는 결함을 찾는 기법 네 가지를 추가했다.

| 기법 | 도구 | 무엇을 찾나 | 페이지 |
| --- | --- | --- | --- |
| property-based | Hypothesis | 예제로 떠올리지 못한 입력에서 규칙이 깨지는 경우 | [[단위 테스트|Unit Test]] |
| 스펙 퍼징 | Schemathesis | 명세(`openapi.yaml`)와 실제 응답의 불일치 | [[통합 테스트|Integration Test]] |
| mock 장애 경로 | pytest monkeypatch | 외부 API · DB 실패 시 응답과 지표 | [[통합 테스트|Integration Test]] |
| mutation | mutmut | 코드를 일부러 바꿔도 통과하는 약한 테스트 | 7절 |

| 단계 | 테스트 | 커버리지 | mutation |
| --- | --- | --- | --- |
| 시작 | 328 | 98% (22줄 미실행) | - |
| property · 퍼징 · mock 추가 후 | 376 (+6 xfail) | 99.9% | 82.0% |
| mutation 보강 후 | 406 (+6 xfail) | 99.9% | 94.5% |

보강 과정에서 찾은 결함은 같은 PR 에서 고치지 않았다. 재현 테스트를 `xfail(strict=True)` 로 남기고 별도 Fix 이슈로 고친 뒤 xfail 을 지웠다. `strict` 이므로 누가 고치면 테스트가 바로 깨져 xfail 을 지우라고 알려 준다.

| 이슈 | 결함 | 찾은 기법 | 해결 |
| --- | --- | --- | --- |
| #93 | URL · 닉네임에 제어 문자 허용, NUL 포함 시 운영 DB 저장 500 | property | 제어 문자 거부 (400 · 422) |
| #95 | 405 응답에 `Allow` 헤더 없음, 같은 경로의 다른 메서드 누락 | 퍼징 | 경로의 모든 메서드로 `Allow` 생성 |
| #96 | 목록 조회 422 가 명세에 없음, 닉네임 공백 규칙 설명 없음 | 퍼징 | 명세 수정 |
| - | 동시 가입 테스트가 실제로는 IntegrityError 경로를 타지 않음 | mock | 테스트 수정 |

**7. mutation test**

mutmut 이 서비스 코드의 연산자 · 상수 · 조건을 하나씩 바꾼 "변이" 를 만들고, 테스트가 그 변이를 잡는지(실패하는지) 본다. 잡지 못한 변이는 테스트가 그 동작을 검사하지 않는다는 뜻이다.

| 모듈 | 보강 전 | 보강 후 |
| --- | --- | --- |
| services/analytics | 381 / 419 | 403 / 419 |
| services/summary | 200 / 311 | 293 / 311 |
| services/links | 160 / 189 | 173 / 189 |
| services/clicks | 64 / 69 | 64 / 69 |
| services/users | 22 / 23 | 22 / 23 |
| schemas/link | 9 / 9 | 9 / 9 |
| 합계 (killed / 전체) | 836 / 1020 (82.0%) | 964 / 1020 (94.5%) |

살아남은 56개는 보강하지 않았다: 로그 문구 13, 결과가 같은 변이(동치) 35, UTC 환경에서 동치인 시간대 변이 7, SQLite 한계 1. 시스템 시간대가 KST 인 PC 에서는 시간대 변이 일부가 잡히지 않아 `TZ=UTC` 로 실행한다.

**재측정 (2026-12-08, `main` 9d16de2)**

#88 이후 users · links · clicks 에 기능이 더해졌고, Redis 캐시 · 클릭 큐 · 요청 제한 모듈이 새로 생겼다. 같은 대상 8개 파일과, 새 모듈 3개를 더한 범위를 따로 쟀다 (WSL, `TZ=UTC`, `HYPOTHESIS_PROFILE=mutmut`).

| 모듈 | 12/2 | 12/8 |
| --- | --- | --- |
| services/analytics | 403 / 419 | 421 / 437 |
| services/summary | 293 / 311 | 291 / 311 |
| services/links | 173 / 189 | 223 / 242 |
| services/clicks | 64 / 69 | 90 / 100 |
| services/users | 22 / 23 | 36 / 46 |
| schemas/link | 9 / 9 | 25 / 28 |
| 기존 대상 합계 | 964 / 1020 (94.5%) | 1086 / 1164 (93.3%) |
| services/click_queue (새로 포함) | - | 57 / 102 (55.9%) |
| core/rate_limit (새로 포함) | - | 172 / 233 (73.8%) |
| core/cache (새로 포함) | - | 78 / 124 (62.9%) |
| 전체 합계 | - | 1393 / 1623 (85.8%) |

- 기존 대상은 새 기능이 더해지며 살아남은 변이가 56 → 78 로 늘었다.
- 새 모듈 3개는 66.9% 로, 보강(#88)을 거친 코드보다 낮다. `rate_limit` 은 테스트가 닿지 않는 변이가 14개 있다.
- 12/8 에 새로 살아남은 변이는 아직 분류하지 않았다 (로그 문구 · 동치 변이가 섞여 있을 수 있다).
- 새 모듈을 측정 대상에 넣으려면 `pyproject.toml` 의 `[tool.mutmut] only_mutate` 에 추가한다 (12/8 측정은 사본에서만 추가).
