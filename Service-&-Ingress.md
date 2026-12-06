외부 요청은 sogang004 의 고정 포트로 들어와 Gateway(nginx)를 거쳐 API Pod 들로 나뉜다. 기존 Ingress 대신 그 후속 표준인 **Gateway API** 를 사용했고, 구현체로 NGINX Gateway Fabric 을 설치했다. 클러스터 안의 구성요소끼리는 Service 이름으로 서로를 찾는다.

**1. Ingress 대신 Gateway API 를 쓴 이유**

쿠버네티스에서 많이 쓰던 ingress-nginx 는 2026-03 에 유지보수가 종료되었다. 그래서 공식 후속 표준인 Gateway API 와 그 구현체인 NGINX Gateway Fabric 을 선택했다. Gateway API 는 입구(Gateway)와 경로 규칙(HTTPRoute)을 나눠 정의할 수 있어 구성이 더 명확하다.

**2. 외부 요청 경로**

```
사용자 ─▶ 163.239.77.77:8000 ─▶ Gateway nginx (sogang004, 2개) ─▶ snip-api Pod 4개 (요청마다 분산)
사용자 ─▶ 163.239.77.77:8080 ─▶ snip-web Pod (Gateway 를 거치지 않음)
```

| 리소스 | 역할 |
| --- | --- |
| `NginxProxy` | nginx 를 어떻게 만들지 정한다 (개수 2, sogang004 에 배치, NodePort, 방문자 IP 유지) |
| `Gateway` | 환경마다 하나. NginxProxy 설정으로 nginx 를 띄운다 |
| `HTTPRoute` | 모든 경로를 `snip-api` 로 보낸다 |

**3. 포트 구성**

| 환경 | API (Gateway) | 웹 |
| --- | --- | --- |
| 운영 `snip-prod` | 8000 | 8080 |
| 개발 `snip-dev` | 8888 | 8081 |

웹 화면은 Pod 가 1개라 나눌 대상이 없고, Gateway 로 바꾸면 프론트 주소와 CORS 설정까지 바꿔야 해서 기존처럼 NodePort 로 직접 받는다.

**4. 방문자 IP 유지**

순 방문자 집계와 IP 별 요청 제한을 위해 API 가 실제 방문자 IP 를 알아야 한다.

- Gateway Service 에 `externalTrafficPolicy: Local` 을 설정해 들어온 노드에서 바로 처리하게 한다. 다른 노드를 거치면 출발지 IP 가 바뀌기 때문이다. 이 설정 때문에 nginx 는 반드시 외부 IP 가 있는 sogang004 에 있어야 한다.
- nginx 가 `X-Forwarded-For` 헤더에 방문자 IP 를 붙이고, API 는 Pod 대역(`10.244.0.0/16`)에서 온 이 헤더만 신뢰한다.

**5. 클러스터 내부 Service**

| Service | 종류 | 사용처 |
| --- | --- | --- |
| `snip-api` | ClusterIP | Gateway 가 요청을 보내는 대상 (외부에 직접 열지 않음) |
| `db` | ClusterIP | API 와 click-writer 의 DB 접속 주소 |
| `snip-redis-sentinel` | ClusterIP | 앱이 Sentinel 에 현재 master 주소를 묻는 곳 |
| `snip-redis-headless` | Headless | Redis Pod 마다 고정 주소 (복제 · Sentinel 이 사용) |
| `snip-web` | NodePort | 웹 화면 |

**6. 운영 · 개발 Gateway 분리**

Gateway 를 환경마다 하나씩 둔다. 하나를 같이 쓰면 nginx 수를 줄일 수 있지만, 개발 설정을 고치다가 운영 입구까지 끊길 수 있다. 약간의 메모리보다 운영 격리를 택했다.

**7. 적용 시 주의사항**

NginxProxy 가 Gateway 보다 먼저 있어야 한다. Gateway 가 먼저 생기면 컨트롤러가 nginx 를 기본값(1개, 아무 노드)으로 만들고, nginx 가 sogang004 에 없으면 외부 요청이 끊긴다. 개발 환경 적용 때 실제로 이 문제가 있었고, 컨트롤러를 재시작해 해결했다. 이후 적용 스크립트(`scale-out.sh`)가 NginxProxy 를 먼저 적용하고, nginx 의 개수와 위치가 설정과 다르면 경고하도록 고쳤다.
