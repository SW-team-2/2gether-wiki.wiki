# 장애 실험 (c1-c5)

담당: 배한솔 (hansol00, c1-c4) · 김동헌 (rerorn2021, c5) · 최종 갱신 2026-12-07

일부러 장애를 만들고, 경보 → AI 분석(ops-agent) → Discord 보고 → 복구가 어떻게 돌아가는지 본 뒤, 해결책을 넣고 같은 실험을 다시 돌려 전후 수치를 비교한다. 실험 형식은 #31 장애 시나리오(s1-s3)를 따르고, 이름은 c1-c5 로 구분한다(c5 는 김동헌).

## 실험 환경

운영(snip-prod)이나 개발(snip-dev)이 아니라, 같은 팀 서버 쿠버네티스에 따로 띄운 **실험 전용 namespace `snip-chaos`** 에서 돌린다.

| 항목 | 내용 |
| --- | --- |
| 구성 | 운영과 같은 base(api · db · web), overlay 만 다름 (`ops/k8s/app/overlays/chaos`) |
| DB | snip-chaos 전용 StatefulSet. 운영 · 개발 데이터와 분리 |
| 포트 | API NodePort 5005 (web 은 외부 노출 없음) |
| 이미지 | before = 해결 코드 머지 직전 main 빌드, after = 해결 코드가 들어간 main 빌드. c1-c4 는 `dev-53` / `dev-57`, c5 는 `dev-61` / `dev-64` |
| 경보 | 실험 전용 규칙 10개(`rules/snip-chaos.yml`, 모두 `namespace: snip-chaos` 라벨). 운영 경보와 섞이지 않음 |
| AI 분석 | 운영과 같은 ops-agent. 운영이 아닌 경보에는 롤백 버튼이 붙지 않음(#76) |
| 스크립트 | `ops/chaos/` (c1-c4 스크립트, 실행 전 대상 namespace · 라벨 · 포트 확인, 결과는 서버 `~/snip-chaos-results/`) |

## 진행 상황

| 실험 | 내용 | 해결책 | 상태 |
| --- | --- | --- | --- |
| c1 (#71) | 목록 API DB 병목: 링크 1만 · 클릭 50만 개에서 k6 로 목록 API 부하 | 클릭 수 집계 쿼리 범위 축소 | **완료 (12/7)** |
| c2 (#72) | k8s 자가 복구: API · DB Pod 강제 삭제, 메모리 상한 초과 | API 2개 + PDB | **완료 (12/2)** |
| c3 (#73) | X-User-Id 위조로 남의 링크 조회 · 삭제 | 새 사용자 id 무작위 발급 | **완료 (12/7)** |
| c4 (#74) | DB 테이블 삭제 · 볼륨 삭제 후 복구 (RTO/RPO) | 10분마다 pg_dump 백업 + 복원 Job | 코드 · 백업 적용, 실행 전 |
| c5 (#75) | 짧은 단축 코드 무작위 대입으로 남의 링크 찾기 | IP 별 요청 제한 | **완료 (12/3)** |

---

# c1 결과: 목록 API DB 병목

실험 2026-12-07 15:39-16:28 KST · 이미지 before `dev-53`(0.4.3) / after `dev-57`(0.4.4, 해결 코드 PR #102) · 이슈 #71 (Epic #70)

## 요약

목록 API 의 클릭 수 계산을 고치자, DB 가 1코어일 때 초당 20건 부하에서 p95 가 **25.4초 → 8.6ms**, 실패율이 **69% → 0%** 로 줄었다. 개선 전 코드는 요청마다 클릭 50만 건을 모두 읽어, 목록 요청만으로 API 전체가 응답을 멈췄다.

## 방법

| 항목 | 값 |
| --- | --- |
| 환경 | snip-chaos, API 1개(메모리 상한 512Mi), DB 1개(postgres:16), API · DB 모두 ubtvd04 에 고정 |
| 데이터 | `loadtest/seed.sql`: 링크 1만 개, 클릭 50만 건 (실행마다 다시 채움) |
| 부하 | k6 로 `GET /api/links?pageSize=100` 초당 20건 고정 × 8분, 요청자는 링크 1개인 실험 사용자 |
| 배경 트래픽 | 초당 2건(리다이렉트 + 통계) |
| DB 자원 | CPU 상한 1코어, 메모리 상한 1Gi |

- 원인(해결 전 코드): 클릭 수를 셀 때 `clicks` 전체를 링크별로 묶은 뒤 내 링크와 조인했다. 링크가 1개인 사용자도 요청마다 클릭 50만 건을 읽는다.
- 해결(PR #102): 생성일 정렬은 그 페이지 링크의 클릭만, 클릭 수 정렬은 내 링크의 클릭만 세도록 범위를 줄였다(`app/services/links.py`).
- DB 를 1코어로 묶은 이유: 제한 없이 시험하자 8코어 서버가 부하를 흡수해 개선 전 코드도 p95 75ms 였다. 작은 DB 서버를 가정하고 공용 서버도 보호하려고 실험 DB 에만 상한을 걸었다(before · after 같은 조건).

## 결과

| 지표 (목록 API, 8분) | before `dev-53` | after `dev-57` |
| --- | --- | --- |
| 요청 수 | 9,510 | 9,601 |
| 실패 | 6,560 (68.98%) | 0 (0%) |
| 처리 못 한 요청 | 91 | 0 |
| p50 (성공한 요청) | 23.42초 | 6.78ms |
| p95 (성공한 요청) | 25.42초 | 8.62ms |
| p99 (성공한 요청) | 26.47초 | 10.53ms |
| 경보 | ApiDown, ListLatencyHigh(2번) | 없음 |

참고 측정(시험 실행 2분, dev-53, 초당 20건): DB 제한 없음 p95 75ms · 실패 0%, DB 1코어 성공 요청 p95 29.29초 · 실패 64.31%.

## 경보와 AI 판단

![부하와 경보 타임라인](images/c1/c1-timeline.png)

| 시각 (KST) | 경보 · 보고 | AI 판단 · 신뢰도 |
| --- | --- | --- |
| 16:01 | ApiDown (critical), 부하 1분 1초 뒤 | 관찰 필요 · 보통 ("실험 중 의도적 중단 추정") |
| 16:02 | ListLatencyHigh (warning), p95 4.8초 | 관찰 필요 · 낮음 ("원인 확인 못 함") |
| 16:05 | ListLatencyHigh 해결 (부하가 계속되는 중) | - |
| 16:08 | ApiDown 해결 (부하 종료) | - |
| 16:11 | ListLatencyHigh 재발 (부하 종료 뒤), p95 "10s" | 관찰 필요 · 보통 ("namespace 가 snip-chaos 라 실험일 가능성") |
| 16:14 | ListLatencyHigh 해결 | - |

- 맞은 점: 롤백을 권하지 않았고, 운영이 아닌 경보라 롤백 버튼도 없었다(#76).
- 한계: 근거가 전부 운영(snip-prod) Pod · DB 풀 · 로그 · 배포 이력이라 원인인 DB 병목을 한 번도 짚지 못했다. 조회 도구(ops-mcp)가 경보의 namespace 를 따라가지 않는다(c2 와 같은 문제).

### Discord #monitoring 보고 원문

**본 실행 (16:00-16:14)**

16:01 ApiDown AI 분석

![16:01 ApiDown](images/c1/c1-01.png)

16:02 ListLatencyHigh AI 분석

![16:02 ListLatencyHigh](images/c1/c1-02.png)

16:05 ListLatencyHigh 해결 · 16:08 ApiDown 해결

![16:05 16:08 해결](images/c1/c1-03.png)

16:11 ListLatencyHigh 재발 AI 분석

![16:11 ListLatencyHigh 재발](images/c1/c1-04.png)

16:14 해결

![16:14 해결](images/c1/c1-05.png)

**시험 실행 (DB 1코어, 2분, 15:52-15:57)**: 15:53 ApiDown · 15:54 ListLatencyHigh · 15:55 ApiDown 해결 · 15:57 ListLatencyHigh 해결

![15:53 ApiDown](images/c1/c1-06.png)

![15:54 ListLatencyHigh](images/c1/c1-07.png)

![15:55 해결](images/c1/c1-08.png)

![15:57 해결](images/c1/c1-09.png)

## 추가 발견

1. **목록 요청만으로 API 전체가 멈춤**: 부하 1분 만에 ApiDown 이 울렸다. 목록 요청이 DB 연결 풀(15개)과 작업 스레드를 붙잡아 `/metrics` · `/healthz` 도 기다린 것으로 본다(추정). 같은 API 의 리다이렉트도 영향을 받는다.
2. **수집이 끊기면 다른 경보가 꺼졌다 켜짐**: ListLatencyHigh 가 부하 중(16:05)에 "해결" 로 바뀌고 부하가 끝난 뒤(16:10) 다시 울렸다. DbPoolSaturated 는 풀이 찬 순간 지표를 읽을 수 없어 끝내 울리지 않았다.
3. **경보의 p95 는 10초에서 멈춤**: 실제 25초 안팎이었지만 응답 시간 지표의 가장 큰 구간이 10초라 경보에는 "10s" 로 찍혔다.

## 결론과 개선 제안

| 제안 | 담당 |
| --- | --- |
| DB 질의 시간 제한(`statement_timeout`), c2 의 연결 시간 제한과 같이 | 한솔 |
| `/metrics` · `/healthz` 를 업무 요청과 다른 경로로(별도 스레드 또는 비동기) | 한솔 |
| 수집이 끊기면 해결로 보지 않는 경보 조건, RUNBOOK 에 ApiDown 과 함께 읽는 법 | 한솔 · 호정 |
| 응답 시간 히스토그램 구간에 15 · 30 · 60초 추가 | 한솔 |
| ops-mcp 가 경보의 namespace 로 조회 | 호정 |

결과 파일: 팀 서버 `~/snip-chaos-results/c1-list-db-{before-20261207T065851Z,after-20261207T071621Z}.*`

---

# c2 결과: k8s 자가 복구

실험 2026-12-02 14:18-15:10 KST · 이미지 `dev-53`(0.4.3) · 이슈 #72 (Epic #70)

## 요약

API 를 2개로 늘리고 PDB(최소 1개 유지)를 걸자 API Pod 를 강제로 지워도 응답이 끊기지 않았다(before 7.7초 → after 0초). k8s 는 DB Pod 강제 삭제와 메모리 상한 초과에서도 사람 손 없이 복구했지만, 실험 중 **DB 가 사라질 때 진행 중이던 요청이 약 16분 동안 매달리는 문제**를 새로 찾았다.

- 경보와 AI 분석은 메모리 초과에서만 울렸고(장애 후 34초 경보, 58초 Discord 보고), 판단은 "관찰 필요" 로 맞았다. 근거는 운영 환경 정보뿐이었다.

## 방법

| 단계 | 만든 장애 | 확인한 것 | 기대한 경보 |
| --- | --- | --- | --- |
| a | API Pod 강제 삭제 | 응답이 끊긴 시간, 실패 비율 | SnipChaosApiDown (30초 이상 다운) |
| b | DB Pod(snip-db-0) 강제 삭제 | API 가 재시작 없이 DB 연결을 다시 잡는지 | SnipChaosHigh5xxRate (2분 5xx 5% 초과) |
| c | API 메모리 상한을 64Mi 로 낮추고 부하(동시 20개, 120초) | 메모리 초과 종료, 재시작, 서비스 끊김 | SnipChaosOOMKilled, SnipChaosPodRestarting |

- 측정: 0.5초마다 실험 링크를 요청해(2초 시간 제한) 302 가 아니면 실패로 셌다. "응답 끊김" 은 단계 안 첫 실패부터 마지막 실패까지의 시간이다.
- 배경 트래픽: 초당 2건(리다이렉트 + 통계). 각 단계 사이에 정상 트래픽 60초.
- before: API 1개(replicas 1). after: API 2개 + PodDisruptionBudget(minAvailable 1). 메모리 상한(512Mi) · 요청(128Mi)과 이미지는 같다.
- c 의 상한은 128Mi · 80Mi 로 먼저 돌렸으나 최대 사용량이 87 · 75MiB 로 상한에 닿지 않아(리눅스가 캐시를 먼저 회수) 64Mi 로 정했다. 64Mi 는 평소 사용량(66-68MiB)보다 낮아 새 Pod 가 시작하자마자 종료된다.
- 각 조건을 한 번씩 실행했다.

## 결과

| 단계 | before 응답 끊김 | before 실패 | after 응답 끊김 | after 실패 | 비고 |
| --- | --- | --- | --- | --- | --- |
| a. API Pod 강제 삭제 | 7.7초 | 16/24 (66.7%) | 0초 | 0/25 (0%) | before 는 새 Pod 가 Ready 될 때까지 9초 |
| b. DB Pod 강제 삭제 | 3.8초 | 4/12 (33.3%) | 0.5초 | 2/33 (6.1%) | API 재시작 0회(두 경우 모두) |
| c. 메모리 상한 64Mi | 0초 | 0/231 (0%) | 0초 | 0/429 (0%) | 새 Pod OOMKilled 반복, after 는 재시작 5회 |

- **a**: API 가 1개면 새 Pod 가 뜰 때까지 응답이 끊긴다. 2개면 남은 Pod 가 받아 끊김이 없다. 해결 효과가 가장 분명한 단계다.
- **b**: DB 는 6초 안에 다시 떴고, API 는 재시작 없이 연결을 다시 잡았다(`pool_pre_ping=True`). after 수치가 더 좋지만 한 번씩 잰 값이라 API 증설 효과로 단정하지 않는다. DB 가 1개인 구조는 그대로다.
- **c**: 상한이 시작 메모리보다 낮으면 새 Pod 는 시작하자마자 메모리 초과로 종료되고 재시작을 반복한다(CrashLoopBackOff). k8s 는 새 Pod 가 준비되지 않으면 기존 Pod 를 내리지 않으므로(rolling update) before 와 after 모두 서비스가 끊기지 않았다.
- 메모리: 평소 66-72MiB, 이번 부하에서 최대 87MiB. 지금 상한 512Mi 는 약 6배 여유다.

## 경보와 AI 판단

| 시각 (KST) | 경보 | 상황 | AI 판단 · 신뢰도 |
| --- | --- | --- | --- |
| 15:06 | SnipChaosOOMKilled (critical) | after c, 장애 15:05:45 → 경보 34초 → Discord 58초 | 관찰 필요 · 보통 |
| 15:06 | SnipChaosPodRestarting (warning) | after c | 관찰 필요 · 보통 |
| 14:49 | SnipChaosOOMKilled (critical) | before c(64Mi) | 관찰 필요 · 보통 |
| 14:49 | SnipChaosPodRestarting (warning) | before c(64Mi) | "다른 알림 분석 중" 으로 분석 건너뜀 |
| 14:32 | SnipChaosRedirectLatencyHigh (warning) | before c(128Mi) 부하 중 p95 341.6ms | 관찰 필요 · 낮음 |

- **울리지 않은 경보**: a · b 는 규칙 기준(다운 30초, 2분 5xx 5%)보다 빨리 복구돼 경보가 없었다. k8s 가 경보 기준보다 빨리 스스로 복구한 것 자체가 결과다.
- **맞은 점**: 롤백을 권하지 않았고, 운영이 아닌 경보라 롤백 버튼도 붙지 않았다(#76). 같은 장애의 두 번째 경보는 분석을 건너뛰어 비용을 아꼈다.
- **한계**: 근거가 운영 Pod(`prod-9`), 운영 로그 · 지표, 운영 배포 이력뿐이었다. 조회 도구(ops-mcp)가 운영 namespace(그것도 compose 시절 대상)만 보기 때문이다. 결론은 맞았지만 "추정" 에 머물렀다.
- **알림 중복**: 같은 경보의 "해결됨" 알림이 두 번씩 왔다(OOMKilled 14:52 · 15:06, PodRestarting 14:56 · 15:07).

### Discord #monitoring 보고 원문

**before c (64Mi), 14:49-14:56**: 메모리 초과 경보는 분석, 재시작 경보는 "다른 알림 분석 중" 으로 건너뜀. 근거 마지막 줄에 "알림 Pod 는 도구 대상 범위 밖".

![14:50 재시작 경보 분석 건너뜀](images/c2/c2-01.png)

![14:50 OOMKilled AI 분석](images/c2/c2-02.png)

![14:52 OOMKilled 해결](images/c2/c2-03.png)

![14:56 재시작 경보 해결](images/c2/c2-04.png)

**after c (64Mi), 15:06-15:13**: 두 경보 모두 분석. 근거에 "docker compose 운영 대상에 없어 도구로 조회할 수 없습니다". 15:06 · 15:07 의 해결 알림은 14:52 · 14:56 에 이미 온 것의 중복이다.

![15:06 OOMKilled AI 분석](images/c2/c2-05.png)

![15:06 재시작 경보 AI 분석](images/c2/c2-06.png)

![15:06 이전 OOMKilled 해결 알림 중복](images/c2/c2-07.png)

![15:07 이전 재시작 경보 해결 알림 중복](images/c2/c2-08.png)

![15:10 · 15:13 after 경보 해결](images/c2/c2-09.png)

**before c (128Mi) 부하 중, 14:32-14:34**: 리다이렉트 지연. 근거는 운영 지표뿐이라 "원인 불분명, 실험 트래픽으로 추정".

![14:32 리다이렉트 지연 AI 분석](images/c2/c2-10.png)

![14:34 리다이렉트 지연 해결](images/c2/c2-11.png)

## 추가 발견

### 1. DB 강제 삭제 때 요청이 16분 매달림

- 접근 로그: `GET /765fgz`, `duration_ms 951414.2`(15분 51초), 시작 15:01:28 = after b 단계 DB Pod 강제 삭제(15:01:25) 3초 뒤.
- 원인: 강제 삭제는 연결 종료 신호를 보내지 않는다. 리눅스는 응답 없는 TCP 연결을 재전송 한도(`tcp_retries2=15`, 약 15.5분)까지 기다린다. 측정값과 맞는다.
- 영향: 측정 요청은 2초에 끊어서 "0.5초 끊김" 으로 보였지만, 서버 안에서는 DB 연결 하나와 작업 스레드 하나가 16분 묶여 있었다. 연결 풀은 최대 15개라, 장애 순간 요청이 많으면 풀이 막혀 API 전체가 멈출 수 있다. 운영에서 노드 장애나 네트워크 단절이 나도 같다.
- `pool_pre_ping` 은 연결을 풀에서 꺼낼 때만 확인해, 이미 쓰고 있는 연결은 막지 못한다.

### 2. API 2개일 때 지표 수집이 엉킴

after 동안 리다이렉트 누적 요청 수가 143 → 51 → 105 → 162 → 398 → 284 처럼 오르내렸다. Prometheus 가 NodePort 하나로 수집해 두 Pod 의 카운터를 번갈아 읽었기 때문이다. 이 상태에서는 오류율 · 지연 경보를 믿을 수 없다.

### 3. 요청 1건으로 울린 지연 경보

15:19 SnipChaosRedirectLatencyHigh(p95 10s)는 아무 실험도 돌지 않을 때 울렸다. 최근 5분 리다이렉트가 위의 16분짜리 요청 1건뿐이었다. 규칙에 최소 요청 수 조건이 없어 요청 1건으로 경보가 울렸다.

![15:20 실험 없이 울린 리다이렉트 지연 경보 (p95 10s)](images/c2/c2-12.png)

![15:23 리다이렉트 지연 해결](images/c2/c2-13.png)

## 실험 중 고친 스크립트 문제

| # | 증상 | 원인 | 고침 | 반영 |
| --- | --- | --- | --- | --- |
| 1 | 모든 실험이 시작 직후 "라벨이 없다" 로 중단 | `kubectl get ns NAME -l ...` 는 이름과 라벨 조건을 함께 쓸 수 없음 | 라벨 값을 jsonpath 로 읽어 비교 | main (#106) |
| 2 | c 상한 80Mi 가 거부됨 | 메모리 요청 128Mi 가 상한보다 큼 | 요청도 같이 낮추고 끝나면 둘 다 복원 | 반영 예정 |
| 3 | c 가 측정 전에 스크립트 종료 | 재시작 중인 Pod 에서 메모리 읽기가 실패하면 `set -e` 로 종료 | 읽기 실패는 빈 값으로 두고 계속 | 반영 예정 |
| 4 | 정리 때 실험 데이터 삭제 실패(FK 오류) | 클릭은 응답 뒤 백그라운드로 기록돼 지우는 사이 새로 들어옴 | `clicks` 를 잠그고 한 트랜잭션으로 삭제 | 반영 예정 |

## 결론과 개선 제안

k8s 자가 복구는 사람 손 없이 동작했고, API 2개 + PDB 로 API Pod 장애의 끊김을 없앴다. 남은 약점은 DB 가 1개인 구조, DB 연결 시간 제한 부재, 실험 환경을 못 보는 AI 조회 도구다.

| 제안 | 내용 | 근거 | 담당 |
| --- | --- | --- | --- |
| DB 연결 시간 제한 | `app/core/db.py` 에 `connect_timeout`, TCP keepalive, `tcp_user_timeout`(약 10초), `statement_timeout` → 죽은 DB 연결이 16분 대신 10초 안에 오류로 끝남 | 추가 발견 1 | 한솔 |
| API 여러 개 + PDB 운영 적용 | 운영(base)에 replicas 2 · PDB. 단, Pod 별 수집을 먼저 바꾼다 | 결과 a, 추가 발견 2 | 팀 |
| Pod 별 지표 수집 | NodePort 하나가 아니라 Pod 마다 수집 | 추가 발견 2 | 호정 |
| 지연 경보에 최소 요청 수 조건 | "최근 5분 요청 N건 이상일 때만" 을 규칙에 추가 | 추가 발견 3 | 한솔 |
| AI 조회 도구가 경보 namespace 를 따름 | ops-mcp 가 경보의 namespace 로 Pod · 로그 · 지표를 조회 | AI 판단 | 호정 |
| "해결됨" 알림 중복 제거 | 같은 경보의 해결 알림은 한 번만 게시 | AI 판단 | 호정 |
| 운영 메모리 상한 검토 | 최대 87MiB 대비 512Mi 는 약 6배. 256Mi 로 낮춰도 충분한지 논의 | 결과 c | 팀 |

## 재현

결과 파일은 팀 서버 `~/snip-chaos-results/c2-self-heal-*` (`.md` 측정표, `.events.tsv` 타임라인, `.probe.tsv` 0.5초 측정 기록).

```bash
cd ~/snip-ops/chaos
# before
nohup env MODE=before YES=1 MEM_LIMIT=64Mi ./c2-self-heal.sh > ~/snip-chaos-results/c2-before.log 2>&1 &
# after
kubectl -n snip-chaos scale deploy/snip-api --replicas=2
kubectl -n snip-chaos apply -f c2-after-pdb.yaml
nohup env MODE=after YES=1 MEM_LIMIT=64Mi ./c2-self-heal.sh > ~/snip-chaos-results/c2-after.log 2>&1 &
# 되돌리기
kubectl -n snip-chaos delete -f c2-after-pdb.yaml
kubectl -n snip-chaos scale deploy/snip-api --replicas=1
```

---

# c3 결과: X-User-Id 권한 우회

실험 2026-12-07 16:54-17:16 KST · 이미지 before `dev-53`(0.4.3, 순번 id) / after `dev-57`(0.4.4, 무작위 id, 해결 코드 PR #101-#104) · 이슈 #73 (Epic #70)

## 요약

새 사용자 id 를 순번에서 무작위로 바꾸자, X-User-Id 위조로 남의 링크를 지우는 공격 성공률이 **100%(50/50) → 0%** 로 줄었다. 순번 id 에서는 자기 id 에서 숫자 하나만 바꿔도 다른 사용자의 링크 목록을 읽고 지울 수 있었다.

- 경보(SnipChaosDeleteSpike)는 before 에서만 울렸지만, 피해자 링크 50개가 **다 지워지고 약 50초 뒤**였다.
- AI 판단은 롤백을 권하지 않았지만 "관찰 필요 · 신뢰도 낮음" 에 그쳤다. 근거가 전부 운영 정보였다.
- 남은 위험: 닉네임을 알면 `POST /api/users` 로 그 사용자의 id 를 받을 수 있다(이번에는 시험하지 않음).

## 방법

| 항목 | 값 |
| --- | --- |
| 환경 | `snip-chaos`, API 1개 · DB 1개, c1 조건 그대로(DB CPU 1코어, API · DB ubtvd04 고정) |
| 시험 사용자 | 공격자 1명을 먼저, 피해자 5명(각 링크 10개, 모두 50개)을 그 뒤에 만든다 |
| 공격 | X-User-Id 를 자기 id 앞뒤 20개로 바꿔 가며 목록 조회 → 읽힌 사용자가 피해자면 링크를 1초 간격으로 삭제. 피해자가 아닌 사용자는 조회만 |
| 배경 트래픽 | 초당 2건(리다이렉트 + 통계), 공격 전 60초 |
| 끝나면 | 지운 링크를 DB 에서 되살리고(`deleted_at` 되돌림) 실험 사용자 삭제 |
| 경보 기준 | SnipChaosDeleteSpike: 삭제가 2분 평균 분당 10건을 넘는 상태가 1분 |

- 원인: 사용자 식별이 클라이언트가 보내는 숫자 `X-User-Id` 하나뿐이고 인증이 아니다. id 가 순번이라 바로 옆 번호가 다른 사용자다.
- 해결(12/1 결정): 프론트 변경 없이 새 사용자 id 를 1억 이상 무작위로 발급. 옆 번호가 비어 번호를 훑어도 다른 사용자를 찾기 어렵다.

## 결과

| 지표 | before `dev-53` | after `dev-57` |
| --- | --- | --- |
| 공격자 id / 피해자 id | 13 / 14-18 (바로 다음 번호) | 733686541 / 2.8억-18.6억에 흩어짐 |
| 훑은 id | 32개 | 40개 |
| 목록이 읽힌 사용자 | 6명 (피해자 5 + 실험 밖 사용자 1) | 0명 |
| 응답 코드 | 200 6건, 401 26건 | 401 40건 |
| 지운 피해자 링크 (공격 성공률) | **50/50 (100%)** | **0/50 (0%)** |
| 경보 | DeleteSpike, 공격 시작 1분 41초 뒤 | 없음 (600초 대기) |
| 끝난 뒤 피해자 링크 | 50/50 (복원 후) | 50/50 |

- before 에서 읽힌 6번째 사용자는 c1 의 부하 시험용 사용자 `loadtest`(id 6)다. 첫 페이지 100개를 읽기만 했다.
- 무작위 id 는 번호를 맞히기 어렵게 할 뿐, 위조 자체를 막지는 않는다. 위조한 id 가 실제 id 와 같으면 서버는 그 사용자로 본다.

## 경보와 AI 판단

![삭제 · 경보 · 보고 타임라인](images/c3/c3-timeline.png)

| 시각 (KST) | 경보 · 보고 | AI 판단 · 신뢰도 |
| --- | --- | --- |
| 16:58 | DeleteSpike 해결 | - |
| 16:57 | DeleteSpike (critical) AI 분석. firing 16:57:29, 보고 16:57:56 | 관찰 필요 · 낮음. "X-User-Id 위조 여부는 도구로 확인하지 못함(추정)" |
| 16:56:19 | DeleteSpike pending (공격 시작 31초 뒤) | - |
| 16:55:48 | 공격 시작 · 첫 삭제 | - |

- 맞은 점: 배포와 관련이 낮다고 보고 롤백을 권하지 않았다. 원인 칸에 "X-User-Id 위조" 를 적었다(경보 설명문에서 가져온 것으로 보인다).
- 한계: 기대한 판단은 "비정상 접근, 차단 · 조사" 였지만 "관찰 필요" 였다. 근거가 전부 운영 정보다. "DELETE 로그 0건", "200 만 0.8 req/s" 는 실험(204 50건, 401 26건)과 맞지 않고, "마지막 배포 prod-19" 는 운영 배포 이력이다. 조회 도구(ops-mcp)가 경보의 namespace 를 따라가지 않는 문제가 c1 · c2 에 이어 세 번째로 나왔다.
- AI 보고 값은 "분당 25.37건", 해결 알림의 "처음 알림" 값은 "분당 15.43건" 이다(pending 때 값으로 보임).
- 분석 비용: 도구 호출 4회, 출력 699 토큰(claude-sonnet-5-5).

### Discord #monitoring 보고 원문

16:57 DeleteSpike AI 분석

![16:57 DeleteSpike AI 분석](images/c3/c3-01.png)

16:58 해결

![16:58 해결](images/c3/c3-02.png)

## 추가 발견

1. **경보는 삭제가 끝난 뒤에 울림**: 첫 삭제는 16:55:48, 마지막 삭제는 약 16:56:40(추정)이었다. 경보는 16:57:29 firing 이었다. "2분 평균이 1분 넘김" 조건이라 가장 빨라도 1분 이상 걸린다. 사후 확인용이고, 막으려면 요청 단계의 제한이나 인증이 필요하다.
2. **번호 훑기로 실험 밖 사용자 데이터도 노출**: 순번 id 에서는 1부터 훑기만 해도 모든 사용자의 목록이 읽힌다. 읽기는 경보가 없다(401 26건이 몰렸지만 이를 보는 경보가 없다).
3. **남은 위험: 닉네임 재진입**: `POST /api/users` 는 이미 있는 닉네임이면 그 사용자를 돌려준다. 무작위 id 는 "번호 추측" 만 막고, 식별이 인증이 아니라는 근본 문제는 남는다.

## 결론과 개선 제안

| 제안 | 담당 |
| --- | --- |
| 닉네임 재진입 막기: 이미 있는 닉네임은 409, 또는 처음 받은 비밀 값이 있어야 기존 사용자 반환 (프론트 변경, 팀 논의) | 한솔 |
| 사용자별 삭제 속도 제한 (IP 별 요청 제한 #99 와 같은 방식) | 한솔 · 동헌 |
| X-User-Id 401 몰림 경보 (번호 훑기 탐지) | 한솔 (snip-chaos.yml), 호정 (운영 규칙) |
| ops-mcp 가 경보의 namespace 로 조회 | 호정 |
| 해결 알림의 "처음 알림" 값을 firing 때 값으로 | 호정 |
| c3 스크립트: 마지막 삭제 시각 기록, 머리 주석 정정 | 한솔 |

결과 파일: 팀 서버 `~/snip-chaos-results/c3-user-spoof-{before-20261207T075447Z,after-20261207T080259Z}.*`

## 재현

```bash
cd ~/snip-ops/chaos
OLD=$(kubectl -n snip-chaos get pods -o name | grep snip-api)
kubectl -n snip-chaos set image deploy/snip-api '*=hjkim18/snip-backend:dev-53'   # after: dev-57
kubectl -n snip-chaos rollout status deploy/snip-api --timeout=180s
kubectl -n snip-chaos wait --for=delete $OLD --timeout=120s
nohup env MODE=before YES=1 ./c3-user-spoof.sh > ~/snip-chaos-results/c3-before.log 2>&1 &   # after: MODE=after
```

---

# c5 결과: 단축 코드 대입

담당: 김동헌 (rerorn2021) · 이슈 #75 (Epic #70) · 해결 PR #99

| | 실험 시각 (KST) | 이미지 | 요청 제한 |
| --- | --- | --- | --- |
| before | 2026-12-02 20:11-20:17 | `dev-61` (0.4.4, #99 머지 직전 main) | 없음 |
| after | 2026-12-03 10:25-10:31 | `dev-64` (0.4.5, #99 포함) | `RATE_LIMIT_ENABLED=true` |

## 요약

짧은 단축 코드를 차례로 넣는 대입 공격을 5분 동안 보냈다. 요청 제한이 없던 before 에서는 실험 링크 **100개를 모두** 찾아냈다. IP 별 요청 제한을 넣은 after 에서는 공격 IP 가 404 를 20번 받은 직후 차단되어 **1개**만 찾았다. 같은 시간 정상 사용자의 요청은 두 경우 모두 전부 성공했다.

- before 경보는 대입 시작 1분 21초 뒤 울렸고, Discord 보고는 2분 1초 뒤 왔다. AI 는 롤백을 권하지 않았지만 원인(대입 공격)은 짚지 못했다. c2 와 같은 이유(운영 환경만 조회)다.
- after 는 404 가 20건에서 멈춰 경보가 울리지 않았다. 해결이 동작했다는 뜻이다.

## 공격 가정

- 자동 발급 코드는 영문 · 숫자 6자(62^6 ≈ 568억 개)라 무작위 대입은 사실상 성공하지 않는다. 그래서 전후 비교가 되지 않는다.
- 그래서 **짧은 사용자 지정 코드를 쓰는 링크**를 노리고, 공격자가 코드 형태를 안다고 가정했다.
- 실험 링크: `c5` + 소문자 · 숫자 2자(36^2 = 1,296개 공간) 중 100개.

## 방법

| 단계 | 내용 |
| --- | --- |
| 1 | 실험 링크 100개 생성, 배경 트래픽 초당 2건으로 60초 |
| 2 | k6 로 1,296개 코드를 초당 30건씩 300초 대입 (공격 IP `203.0.113.10`) |
| 3 | 같은 k6 안에서 정상 사용자가 실험 링크를 초당 1건 요청 (사용자 IP `198.51.100.7`, 응답 시간 측정) |
| 4 | 경보 · AI 보고를 기다리되, 보고가 와도 300초 끝까지 대입 (찾아낸 수를 같은 조건으로 비교) |
| 5 | 대입 중지 → 정상 응답 확인 → 실험 데이터 삭제 |

- 공격자와 정상 사용자는 같은 서버에서 들어오므로 API 에는 같은 IP 로 보인다. 프록시 뒤의 서로 다른 사용자를 재현하려고 k6 가 서로 다른 `X-Forwarded-For` 를 보냈다.
- `SCAN_SEED=75` 로 실험 링크와 대입 순서를 고정해 before 와 after 의 조건을 같게 했다.
- 시작 전에 요청 제한 상태가 `MODE` 와 맞는지 확인한다. after 확인 결과: 리다이렉트 22번째 요청에서 429, 다른 IP 는 302, `/api` 46번째 요청에서 429.

## 해결: IP 별 요청 제한 (`app/core/rate_limit.py`, v0.4.5)

| 규칙 | 값 |
| --- | --- |
| `GET /{code}` | IP 당 초당 10건 (순간 20) |
| `/api/*` | IP 당 초당 20건 (순간 40) |
| 연속 404 차단 | 1분 안에 `/{code}` 404 를 20번 받은 IP 는 10분 동안 `/{code}` 차단 |
| 제외 | `/healthz`, `/metrics` |
| 응답 | 429 + `Retry-After`. `/{code}` 는 HTML 안내 페이지, `/api/*` 는 공통 에러 형식 `RATE_LIMITED` |
| 메트릭 | `snip_rate_limited_total{reason="rate\|scan_block"}` |

- 방문자 IP 는 uvicorn `FORWARDED_ALLOW_IPS` 가 믿는 프록시의 `X-Forwarded-For` 를 따른다. 클릭 기록 · 순 방문자와 같은 기준이다.
- 서버 설정 `RATE_LIMIT_ENABLED` 로 켜며 기본은 꺼져 있다. 방문자 IP 를 구분하지 못하는 환경에서 켜면, 깨진 링크 20번에 모든 방문자가 함께 막히기 때문이다.

## 결과

| 항목 | before | after |
| --- | --- | --- |
| 찾아낸 링크 | **100 / 100** | **1 / 100** |
| 대입 요청 302 / 404 / 429 | 697 / 8,304 / 0 | 1 / 20 / 8,980 |
| 정상 사용자 302 / 429 | 301 / 0 | 301 / 0 |
| 정상 사용자 리다이렉트 p95 | 7.3ms | 6.0ms |
| 대입 중지 후 정상 응답까지 | 4초 | 4초 |

- before 는 공간 1,296개를 5분 안에 거의 7번 훑어 실험 링크를 모두 찾았다.
- after 는 처음 20번의 404 안에 링크 1개를 찾은 뒤 차단됐고, 나머지 8,980건은 모두 429 였다.
- 429 는 모두 연속 404 차단(`scan_block`)이다. 서버 카운터 `snip_rate_limited_total{reason="scan_block"}` 도 0 → 8,980 으로 k6 집계와 같다. 초당 한도(`rate`)로 막힌 대입 요청은 없다(`rate` 2건은 시작 전 확인 요청).
  - 결과 파일의 "scan_block 9107" 은 Prometheus `increase()` 가 구간 끝을 추정으로 늘린 값이다. 스크립트는 대입 직전 값과 끝 값을 직접 빼도록 고쳤다(Snip-Backend PR #122).
- 정상 사용자는 다른 IP 로 세어져 한 번도 막히지 않았다. 응답 시간도 늘지 않았다.

## 경보와 AI 판단

| 시각 (KST) | 이벤트 |
| --- | --- |
| 20:12:18 | before 대입 시작 |
| 20:13:39 | SnipChaosCodeScan firing (+1분 21초). `/{code}` 404 비율 78% |
| 20:14:19 | Discord 보고 (+2분 1초) |
| 20:17:20 | 대입 종료 |
| after | 경보 없음 (기대한 결과) |

- 경보 조건: 최근 2분 `/{code}` 요청 중 404 비율 50% 초과 + 404 초당 1건 초과, 1분 유지.
- after 는 404 가 20건(2분 평균 초당 약 0.17건)에서 멈추고, 분모에 429 가 수천 건 들어가 비율도 1% 미만이라 두 조건 모두 넘지 못한다.
- **AI 판단 (before)**: 원인 미특정, "운영 정상" 이라 관찰 필요, 신뢰도 보통, 롤백 없음.
  - 맞은 점: 롤백을 권하지 않았고, 롤백 버튼도 붙지 않았다(#76).
  - 기대와 다른 점: 기대한 판단은 "대입 공격 → 요청 제한 · 차단" 이었다. 조회 도구(ops-mcp)가 운영(`job="snip-api"`, `snip-prod`)만 보기 때문에 snip-chaos 의 404 급증을 근거로 쓰지 못했다. c2 의 "한계" 와 같은 문제다.

## 추가 발견

### 1. API 가 여러 개면 요청 제한이 느슨해짐

요청 제한 상태는 Pod 메모리에 있다. 실험은 API 1개에서 했다. 운영은 이제 API 4개에 nginx 가 요청을 번갈아 보내므로, 같은 IP 라도 Pod 마다 따로 센다.
- 초당 한도가 사실상 4배(리다이렉트 초당 40건)가 된다.
- 404 차단도 Pod 마다 20번씩, 모두 막히려면 약 80번이 필요하다.
- 그래서 운영에서는 꺼 두었다. 켜려면 상태를 Redis(운영에 이미 있음)로 옮겨야 한다.

### 2. 실험 환경의 방문자 IP

실험 API(NodePort 5005)로 들어온 접속 주소가 Pod 대역(`10.244.0.0/16`) 밖이라, `FORWARDED_ALLOW_IPS='*'` 로 두어야 `X-Forwarded-For` 를 믿었다. 5005 는 외부에 공개하지 않아 허용했다. 공개된 곳에서 `'*'` 를 쓰면 누구나 헤더로 IP 를 바꿔 제한을 피할 수 있다. 운영은 nginx 가 헤더를 붙이고 Pod 대역만 믿는다([[Service 및 Ingress 구성|Service & Ingress]]).

### 3. 실험을 겹쳐 돌리면 결과가 오염됨

after 를 두 번 띄운 적이 있다. 한 실행의 정리 단계가 다른 실행의 실험 링크를 지웠고, 정상 사용자가 404 를 20번 받아 차단됐다. 차단 상태는 Pod 메모리에 남아, 다음 실행은 시작부터 공격자와 정상 사용자 모두 429 를 받았다. Pod 를 재시작한 뒤 한 번만 다시 돌렸다. 스크립트에 동시 실행 잠금(`flock`)이 없다.

## 실험 중 겪은 문제

| # | 증상 | 원인 | 조치 |
| --- | --- | --- | --- |
| 1 | after 시작 전 확인이 "60번째 요청에 429 없음" 으로 중단 | `dev-62` 를 #99 빌드로 잘못 앎 (0.4.4) | Jenkins 빌드 번호 재확인, `dev-64`(0.4.5)로 교체. 시작 전 확인이 잘못된 이미지를 걸러냄 |
| 2 | 시작 전 확인이 "다른 X-Forwarded-For 도 429" 로 중단 | NodePort 접속 주소가 `10.244.0.0/16` 밖 | 실험 환경만 `FORWARDED_ALLOW_IPS='*'` |
| 3 | 실험 링크 생성이 409 로 실패, 이후 결과 오염 | 실행 두 개가 겹침 | 남은 실행 종료, `cleanup.sh`, Pod 재시작 후 한 번만 실행 |

## 결론과 개선 제안

IP 별 요청 제한으로 대입 성공을 100 → 1 로 줄였고, 정상 사용자에는 영향이 없었다. 남은 문제는 API 여러 개에서의 상태 공유와, 실험 환경을 못 보는 AI 조회 도구다.

| 제안 | 내용 | 근거 | 담당 |
| --- | --- | --- | --- |
| 요청 제한 상태를 Redis 로 | Pod 메모리 대신 운영 Redis 에 IP 별 카운터 저장 → API 4개에서도 같은 한도로 운영에 켜기 | 추가 발견 1 | 동헌 |
| AI 조회 도구가 경보 namespace 를 따름 | c2 와 같음. 고친 뒤 c5 before 를 다시 돌려 AI 판단만 갱신 | AI 판단 | 호정 · 동헌 |
| 실험 스크립트 동시 실행 잠금 | `lib.sh` 에 `flock`. 정리 단계가 자기 실행 데이터만 지우게 | 추가 발견 3 | 동헌 |

## 재현

결과 파일은 팀 서버 `~/snip-chaos-results/c5-code-scan-before-20261202T111105Z.*` · `c5-code-scan-after-20261203T012518Z.*` (`.md` 결과, `.events.tsv` 타임라인, `.k6.json` k6 요약, `.429.md` 429 응답 형식).

```bash
cd ~/snip-ops/chaos
# before: 해결 직전 이미지
kubectl -n snip-chaos set image deploy/snip-api snip-api=hjkim18/snip-backend:dev-61 migrate=hjkim18/snip-backend:dev-61
nohup env MODE=before YES=1 ./c5-code-scan.sh > ~/snip-chaos-results/c5-before.log 2>&1 &
# after: 해결 이미지 + 설정
kubectl -n snip-chaos set image deploy/snip-api snip-api=hjkim18/snip-backend:dev-64 migrate=hjkim18/snip-backend:dev-64
kubectl -n snip-chaos set env deploy/snip-api RATE_LIMIT_ENABLED=true FORWARDED_ALLOW_IPS='*'
nohup env MODE=after YES=1 ./c5-code-scan.sh > ~/snip-chaos-results/c5-after.log 2>&1 &
# 되돌리기
kubectl -n snip-chaos set env deploy/snip-api RATE_LIMIT_ENABLED- FORWARDED_ALLOW_IPS-
```
