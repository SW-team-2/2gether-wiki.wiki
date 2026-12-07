# 장애 실험 (c1-c4)

담당: 배한솔 (hansol00) · 최종 갱신 2026-12-07

일부러 장애를 만들고, 경보 → AI 분석(ops-agent) → Discord 보고 → 복구가 어떻게 돌아가는지 본 뒤, 해결책을 넣고 같은 실험을 다시 돌려 전후 수치를 비교한다. 실험 형식은 #31 장애 시나리오(s1-s3)를 따르고, 이름은 c1-c5 로 구분한다(c5 는 김동헌).

## 실험 환경

운영(snip-prod)이나 개발(snip-dev)이 아니라, 같은 팀 서버 쿠버네티스에 따로 띄운 **실험 전용 namespace `snip-chaos`** 에서 돌린다.

| 항목 | 내용 |
| --- | --- |
| 구성 | 운영과 같은 base(api · db · web), overlay 만 다름 (`ops/k8s/app/overlays/chaos`) |
| DB | snip-chaos 전용 StatefulSet. 운영 · 개발 데이터와 분리 |
| 포트 | API NodePort 5005 (web 은 외부 노출 없음) |
| 이미지 | before = 해결 코드 머지 직전 main 빌드 `dev-53`, after = 해결 코드가 들어간 main 빌드 `dev-57` |
| 경보 | 실험 전용 규칙 10개(`rules/snip-chaos.yml`, 모두 `namespace: snip-chaos` 라벨). 운영 경보와 섞이지 않음 |
| AI 분석 | 운영과 같은 ops-agent. 운영이 아닌 경보에는 롤백 버튼이 붙지 않음(#76) |
| 스크립트 | `ops/chaos/` (c1-c4 스크립트, 실행 전 대상 namespace · 라벨 · 포트 확인, 결과는 서버 `~/snip-chaos-results/`) |

## 진행 상황

| 실험 | 내용 | 해결책 | 상태 |
| --- | --- | --- | --- |
| c1 (#71) | 목록 API DB 병목: 링크 1만 · 클릭 50만 개에서 k6 로 목록 API 부하 | 클릭 수 집계 쿼리 범위 축소 | **완료 (12/7)** |
| c2 (#72) | k8s 자가 복구: API · DB Pod 강제 삭제, 메모리 상한 초과 | API 2개 + PDB | **완료 (12/2)** |
| c3 (#73) | X-User-Id 위조로 남의 링크 조회 · 삭제 | 새 사용자 id 무작위 발급 | 코드 머지, 실행 전 |
| c4 (#74) | DB 테이블 삭제 · 볼륨 삭제 후 복구 (RTO/RPO) | 10분마다 pg_dump 백업 + 복원 Job | 코드 · 백업 적용, 실행 전 |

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
