GitHub 에 코드를 push 하면 Jenkins 가 자동으로 이미지를 빌드하고, 테스트와 정적 분석을 거쳐 팀 서버에 배포한다. 백엔드와 프론트엔드는 각각 `Jenkinsfile` 을 가지고 있으며 단계 구성은 같다. Jenkins 는 클러스터 밖의 서버(sogang012)에서 동작한다.

**1. 브랜치별 배포 대상**

| 브랜치 | 배포 환경 | 비고 |
| --- | --- | --- |
| `main` | 개발 (`snip-dev`) | PR 이 머지될 때마다 자동 배포. 정적 분석까지 실행 |
| `deploy` | 운영 (`snip-prod`) | `main` → `deploy` PR 을 머지하면 운영 릴리스 |
| `demo/*` | 없음 | Build · Test 까지만 실행. 실패 분석 시연용 |

그 밖의 브랜치는 파이프라인이 바로 중단된다. GitHub Webhook 으로 실행되며, 같은 Job 은 동시에 하나만 돌고 20분이 넘으면 중단한다.

개발 Job(`snip-backend-dev`, `snip-frontend-dev`)은 웹훅이 끊겨도 빌드가 돌도록 5분마다 GitHub 변경을 확인한다(`pollSCM`). 폴링으로 시작한 빌드는 웹훅이 push 를 전달하지 못했다는 뜻이므로, Discord 로 웹훅 점검을 알린다. 운영 Job 은 폴링하지 않는다. 웹훅을 끊어 확인한 결과는 백엔드 이슈 #148 에 정리했다.

**2. 파이프라인 단계**

| 단계 | 내용 |
| --- | --- |
| Resolve target | 브랜치를 보고 배포 환경, 포트, 이미지 태그(`환경-빌드번호`)를 정한다 |
| Build | Docker 이미지를 빌드한다 |
| Test | 백엔드: 빌드한 이미지 그대로 pytest 와 커버리지 측정. 프론트엔드: Playwright E2E 테스트 |
| SonarQube Analysis | 정적 분석, 커버리지 업로드 (개발 브랜치만) |
| Quality Gate | SonarQube 품질 기준 결과를 기록 (개발 브랜치만) |
| Push | Docker Hub 에 이미지 업로드 |
| Deploy | 팀 서버에 접속해 쿠버네티스에 새 이미지를 배포한다 ([[Kubernetes 배포 자동화|Kubernetes-CI-CD]]) |
| 정리 | 빌드 서버에서 이미지를 지워 디스크를 확보한다 |

**3. 테스트 방식**

배포할 이미지와 똑같은 이미지로 테스트한다. 운영 이미지에는 테스트 코드가 없으므로 임시 컨테이너를 만들고 테스트 코드와 API 명세(`openapi.yaml`)를 복사해 넣은 뒤 실행한다. 테스트가 실패하면 Push 와 Deploy 로 넘어가지 않는다. 커버리지 결과는 SonarQube 로, 테스트별 결과(junit.xml)는 실패 분석에 쓴다.

**4. 정적 분석 (SonarQube)**

SonarQube Community 는 프로젝트당 한 브랜치의 결과만 보관하므로, 두 브랜치를 모두 분석하면 이력이 섞인다. 그래서 개발 브랜치(`main`) 빌드에서만 분석한다. 품질 기준에 못 미쳐도 지금은 배포를 막지 않고 결과만 남긴다.

**5. 비밀값 관리**

서버 접속 정보, Docker Hub 계정, 환경변수 파일(`.env`), API 키는 모두 Jenkins Credentials 에 저장하고 레포에 넣지 않는다. 배포할 때 환경별 `.env` 를 Credentials 에서 꺼내 서버로 보내고, 서버에서는 이를 쿠버네티스 Secret 으로 만든다. SonarQube 토큰도 `withSonarQubeEnv` 로 주입해 로그에서 가린다.

**6. 빌드 실패 AI 분석**

Build 나 Test 가 실패하면 Jenkins 가 빌드 로그와 실패한 테스트 정보를 Claude API 로 보내 원인을 분석하고, 결과를 Discord 로 보고한다. 개발자는 Jenkins 콘솔을 열지 않고도 무엇이 왜 실패했는지 바로 확인할 수 있다.

- Build · Test 를 통과한 뒤의 실패(Push, Deploy)는 코드 문제가 아니므로 분석하지 않는다.
- 테스트 컨테이너가 메모리 부족으로 죽은 경우를 구분할 수 있도록 종료 코드와 OOM 여부를 로그에 남긴다.
- 분석이나 보고가 실패해도 빌드 결과에는 영향을 주지 않는다.
