담당: 김동헌 (rerorn2021) · 최종 갱신 2026-12-06

HTTP 요청을 보내 **요청 → 검증 → 서비스 → DB → 응답** 전체를 함께 검사하는 테스트다. FastAPI 의 `TestClient` 로 앱을 직접 호출하고, DB 는 테스트마다 새로 만드는 인메모리 SQLite 를 쓴다. 응답 상태 코드 · 에러 형식 · 집계 값이 API 명세(`docs/api/openapi.yaml`)와 같은지가 핵심이다. 구분 기준과 전체 수치는 [[테스트 코드 문서|Test Documentation]] 참고.

**1. API 별 테스트**

| API | 파일 | 개수 | 검사 내용 |
| --- | --- | --- | --- |
| `POST /api/users` | `test_users.py` | 15 | 신규 201 · 재진입 200, 닉네임 공백 정리 · 길이, 동시 가입 시 기존 사용자로 재진입, 무작위 id(이웃 id 로 남의 링크 조회 불가) |
| `X-User-Id` 확인 | `test_deps.py` | 13 | 헤더 없음 · 없는 사용자 · 범위 밖 · 정수 아님 → 401 |
| `POST /api/links` | `test_links_create.py` | 28 | 자동 · 지정 코드 201, 중복 코드 409(다른 사용자 것 포함, 대소문자 구분), 코드 충돌 시 재시도 · 예약어 건너뛰기, 이름 · 만료 시각 저장 |
| `GET /api/links` | `test_links_list.py` | 25 | 내 링크만, 삭제 제외, 페이지 · 정렬(클릭 수 포함), 잘못된 쿼리 422 |
| `PATCH /api/links/{linkId}` | `test_links_update.py` | 14 | 링크 이름 수정 · 삭제, 목록 반영, 남의 링크 · 삭제된 링크 거부, 길이 422 |
| `DELETE /api/links/{linkId}` | `test_links_delete.py` | 16 | 소프트 삭제 204, 삭제 후 목록 · 분석 404, 리다이렉트 410 |
| `GET /{code}` | `test_redirect.py` | 22 | 302 리다이렉트, 없는 코드 404 · 만료 · 삭제 410 안내 페이지, 클릭 저장 |
| `GET /api/links/{linkId}/analytics` | `test_analytics.py` | 80 | 전체 클릭 · 순 방문자 · 증감률, 7일 추이, 유입 경로 · 기기 · 브라우저 비율, 시간대별 방문, 활성 방문자 |
| `POST /api/links/{linkId}/summary` | `test_summary.py` | 14 | 가짜 Claude 로 요약 생성, 링크별 캐시 · 만료, 프롬프트에 집계만 있고 개인 값 없음, 클릭 없으면 호출 안 함, 키 없음 · 실패 503 |
| 요청 제한 | `test_rate_limit.py` | 16 | 한도 초과 429(리다이렉트는 HTML, API 는 에러 형식), 404 연속 시 IP 차단 · 해제, 프록시 뒤 IP 판별, 기본 꺼짐 |
| 공통 응답 · CORS | `test_common.py`, `test_cors.py` | 19 | 성공 `data` 래핑 · camelCase, 에러 형식, 잘못된 JSON, 프론트 주소 CORS |
| 운영 엔드포인트 | `test_ops.py` | 16 | `/healthz`(DB 장애 503), `/metrics` 지표 · 경로 템플릿 · 지연 시간 · DB 풀 |
| 로그 · 트레이스 | `test_logging.py`, `test_tracing.py` | 28 | JSON 로그, 요청 id 생성 · 전달, 접근 로그, 트레이스 span 과 로그 trace_id |

**2. API 명세 계약**

백엔드와 프론트엔드는 `openapi.yaml` 을 약속으로 삼는다. 명세와 구현이 어긋나지 않도록 두 단계로 검사한다.

| 테스트 | 검사 내용 |
| --- | --- |
| `test_openapi_contract.py` | 명세의 모든 연산이 구현돼 있고, 구현된 모든 경로가 명세에 있으며, 명세 버전과 앱 버전이 같다 |
| `test_api_fuzz.py` (Schemathesis, #91) | 명세로 요청을 자동 생성해 응답이 명세와 맞는지 본다 |

**Schemathesis 스펙 퍼징**

Schemathesis 는 명세의 스키마를 읽어 **명세에 맞는 요청과 일부러 어긋난 요청**을 연산마다 최대 50개 만들어 보낸다. 그리고 응답이 명세와 맞는지(상태 코드 · 응답 스키마 · 헤더), 잘못된 요청은 거부되는지, 500 이 없는지 확인한다.

- 앱을 ASGI 로 직접 호출하므로 서버를 띄우지 않는다. 9개 연산 전체에 약 9초.
- 명세에 맞게 만든 `X-User-Id` · `linkId` · `code` 는 실제 사용자 · 링크로 바꿔 넣는다. 무작위 값만 쓰면 대부분 401 · 404 로 끝나 성공 경로를 검사하지 못하기 때문이다. 일부러 어긋나게 만든 값은 그대로 둬야 거부 검사가 의미 있다.
- JSON Schema 로 표현할 수 없는 서버 규칙(만료 시각은 "현재 이후", 닉네임은 공백을 지운 뒤 길이 검사)은 테스트에서 맞춰 준다.

찾은 결과:

| 이슈 | 내용 | 해결 |
| --- | --- | --- |
| #95 | 405 응답에 `Allow` 헤더 없음. 헤더를 넣고 나니 같은 경로의 다른 메서드가 빠지는 문제도 드러남(`/api/links` 가 `Allow: POST` 만 표시) | 경로의 모든 라우트를 확인해 `Allow: GET, POST` 생성 |
| #96 | 목록 조회의 422 응답이 명세에 없음, 닉네임 공백 규칙 설명 없음 | 명세 수정 |
| #93 | 제어 문자를 막은 뒤, 명세상 올바른 닉네임 `"0\u001b"` 이 거부됨 | 명세의 닉네임에 제어 문자 금지 `pattern` 추가 |

**3. 장애 경로 (mock, #89)**

외부 의존(Claude API, DB, 시각)을 가짜로 바꿔, 실제로 만들기 어려운 실패 상황에서 API 가 어떻게 응답하는지 본다(`test_failure_paths.py`, 23개).

| 상황 | 기대 동작 |
| --- | --- |
| Claude API 401(키 만료) · 429 · 시간 초과 · 연결 실패 | 503 `SUMMARY_UNAVAILABLE` 공통 형식, 실패 결과는 캐시하지 않음(복구 후 다시 호출) |
| DB 커밋 실패 · 연결 끊김 (목록, 리다이렉트 조회) | 500 `INTERNAL_ERROR`, `snip_unhandled_exceptions_total{exc_type="OperationalError"}` 1 증가 |
| 클릭 기록 DB 실패 | 리다이렉트는 302 로 정상, `snip_click_record_failures_total` 1 증가 |
| 요약 캐시가 가득 참 | 가장 먼저 만료되는 항목부터 삭제 |
| 요청 중 · 오류 시 DB 세션 | 항상 close |
| 월요일 새벽 방문(KST) | 같은 방문자는 순 방문자 1 (#57) |
| 지난주 같은 기간 비교 | 7일 전 정각 제외 · 1초 전 포함, 월 00:00 정각 클릭은 이번 주 (#19) |

실패 시 지표가 올라가는지까지 보는 이유는, 운영에서 이 지표로 경보가 울리기 때문이다. 응답만 맞고 지표가 안 오르면 장애가 나도 아무도 모른다.

이 작업 중 기존 테스트의 결함도 찾았다. 동시 가입 테스트(`test_concurrent_registration_falls_back_to_existing`)는 이름과 달리, 가짜 조회 함수가 첫 호출부터 실제 사용자를 돌려줘 "동시 가입 → UNIQUE 위반 → 재조회" 경로를 한 번도 타지 않았다. 커버리지 보고서에서 그 줄이 미실행으로 나온 것을 따라가 발견했다.

**4. 프론트엔드 E2E (Playwright)**

프론트엔드 저장소([Snip-Frontend](https://github.com/SW-team-2/Snip-Frontend))의 `e2e/` 에서 실제 브라우저로 화면 흐름을 검사한다. 백엔드 없이 mock 모드로 돌아 Jenkins 프론트엔드 Test 단계에서 실행된다.

| 파일 | 시나리오 |
| --- | --- |
| `shorten-link.spec.ts` | 닉네임으로 입장 → URL 단축 → 결과 표시 |
| `link-name.spec.ts` | 코드 지정 단축 후 이름 붙이기 → 대시보드 목록 반영, 중복 코드 안내, 대시보드에서 이름 수정 |
| `dashboard-refresh.spec.ts` | 새로고침 버튼 → 목록 · 통계 다시 받기, 선택한 링크 유지 |

**5. 운영 도구 테스트**

AI 장애 분석 에이전트와 MCP 도구도 각자 테스트가 있다. 서비스 이미지와 별개로 돌아가므로 Jenkins 에는 포함되지 않고, 각 폴더에서 컨테이너로 실행한다.

| 대상 | 위치 | 개수 | 검사 내용 |
| --- | --- | --- | --- |
| AI 장애 분석 에이전트 | `ops/monitoring/agent/tests` | 116 | 경보 수신 · 분석 흐름, Discord 보고 형식, 롤백 승인(서명 토큰 10분 만료, 권한 없는 사용자 거부, 중복 클릭 무시) |
| MCP 도구 서버 | `ops/monitoring/mcp/tests` | 64 | 읽기 전용 조회 도구(Pod 상태 · 에러 로그 · 배포 이력 · 지표), 롤백 실행기(승인 토큰 1회 사용, 출력의 비밀값 가림) |
| failover 측정 스크립트 | `loadtest/test_failover.py` | 9 | 장애 복구 시간(RTO) · 데이터 손실 계산, 운영 주소 대상 실행 거부 |
