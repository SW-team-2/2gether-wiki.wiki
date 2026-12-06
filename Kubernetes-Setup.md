팀 서버 5대를 kubeadm 으로 묶어 쿠버네티스 클러스터를 구성했다. sogang004 를 컨트롤 플레인으로 두고, sogang011 · 013 · 014 · 015 를 워커 노드로 붙였다. 공용 서버이므로 설치 스크립트가 다른 팀의 컨테이너에 영향을 주지 않는지 확인하며 진행한다.

**1. 클러스터 구성**

| 항목 | 값 |
| --- | --- |
| 설치 도구 | kubeadm (Kubernetes v1.37, 패키지 버전 고정) |
| 노드 | 컨트롤 플레인 1 (sogang004) + 워커 4 (sogang011 · 013 · 014 · 015) |
| 컨테이너 런타임 | containerd 2.x (Docker 와 같은 containerd 사용) |
| Pod 네트워크(CNI) | Calico v3.33.1 (VXLAN), Pod 대역 `10.244.0.0/16` |
| 저장소 | local-path-provisioner (각 노드의 디스크를 볼륨으로 사용) |
| NodePort 범위 | `3000-32767` (기존 호스트 포트 8000 · 8080 등을 그대로 쓰기 위해 넓힘) |

**2. 설치 과정**

컨트롤 플레인 설치는 스크립트(`install-kubeadm.sh`) 하나로 진행한다.

1. swap 을 끈다 (kubelet 요구 사항).
2. 커널 모듈과 네트워크 설정을 켠다.
3. containerd 의 쿠버네티스 연동(CRI)을 켠다. 재시작 전후로 Docker 컨테이너 수를 비교해, 줄어들면 즉시 중단한다.
4. 쿠버네티스 패키지를 설치하고 버전을 고정한다.
5. `kubeadm init` 으로 클러스터를 만들고 Calico, local-path-provisioner 를 설치한다.

바꾼 시스템 파일은 백업해 두며, 제거 스크립트(`uninstall-kubeadm.sh`)로 설치 전 상태로 되돌릴 수 있다.

**3. 워커 노드 추가**

1. 각 서버에서 다른 노드 IP 를 방화벽(ufw)에 허용한다. 노드끼리는 API 서버(6443), kubelet(10250), Calico(VXLAN) 등으로 통신한다.
2. 컨트롤 플레인에서 참여 명령을 만들고(`kubeadm token create --print-join-command`), 워커가 될 서버에서 `join-worker.sh` 로 참여한다. 이 스크립트는 설치 스크립트의 1~4단계를 똑같이 한 뒤 `kubeadm join` 을 실행한다.
3. 모든 노드가 Ready 인지, 다른 노드의 Pod 에 닿는지 확인한다.
4. 노드에 역할 라벨을 붙인다 (`snip.io/ingress`, `snip.io/redis`, `snip.io/db`, `snip.io/backup`). 자세한 내용은 [[서버 인프라 구성|Server Infrastructure]] 참고.

부하 테스트를 보내는 Jenkins 서버(sogang012)는 워커로 붙이지 않는다. 부하를 만드는 서버와 받는 서버가 같으면 측정이 틀어지기 때문이다.

**4. 추가 설치 구성요소**

| 구성요소 | 용도 |
| --- | --- |
| NGINX Gateway Fabric v2.9.1 | 로드 밸런서 (Gateway API) |
| metrics-server | Pod 별 CPU · 메모리 확인 (`kubectl top`) |
| CloudNativePG 1.30.2 | DB 복제 오퍼레이터 (설치만 완료, 복제는 이후 적용) |

**5. namespace 구성**

| namespace | 용도 |
| --- | --- |
| `snip-prod` | 운영 환경 |
| `snip-dev` | 개발 환경, 부하 테스트 대상 |
| `snip-chaos` | 장애 실험 환경 |
| `nginx-gateway` | 로드 밸런서 컨트롤러 |

**6. 모니터링 접근 권한**

Docker 로 도는 모니터링 스택이 클러스터를 볼 수 있도록 전용 계정과 권한(RBAC)을 만들었다. 각 계정은 필요한 것만 할 수 있다.

| 사용처 | 권한 |
| --- | --- |
| Prometheus | Pod 조회, Pod 의 `/metrics` 읽기 |
| Alloy | Pod 조회, Pod 로그 읽기 |
| AI 장애 분석 도구(MCP) | Pod 조회 |
| 롤백 실행 서버 | Deployment 조회, API · click-writer 이미지 변경, DB 마이그레이션 버전 조회 |

Secret, 다른 namespace 에는 접근할 수 없도록 했고 `kubectl auth can-i` 로 확인했다.
