백엔드와 프론트엔드는 각각 Docker 이미지로 만들어 배포한다. 처음에는 팀 서버에서 docker compose 로 API 와 DB 를 실행했고, 현재는 같은 이미지를 쿠버네티스에서 실행한다. 모니터링 스택은 지금도 docker compose 로 운영한다.

**1. 백엔드 이미지**

`python:3.13-slim` 을 기반으로 FastAPI 서버(uvicorn)를 실행하는 이미지이다.

- 의존성(`requirements.txt`)을 먼저 설치하고 소스를 나중에 복사한다. 코드만 바뀌면 의존성 설치 단계를 캐시에서 재사용해 빌드가 빨라진다.
- root 가 아닌 전용 사용자(`appuser`)로 실행하고, 소스 파일은 root 소유로 두어 실행 중에 코드가 바뀌지 않게 한다.
- 테스트 코드는 이미지에 넣지 않는다(`.dockerignore`). CI 에서는 임시 컨테이너에 테스트를 복사해 넣고 실행한다.
- 같은 이미지가 API 서버와 click-writer(클릭 저장 작업자) 두 역할을 한다. 실행 명령만 다르다.

**2. 프론트엔드 이미지**

Next.js 앱을 3단계(multi-stage)로 빌드한다.

| 단계 | 내용 |
| --- | --- |
| deps | `package.json` 이 바뀔 때만 `npm ci` 를 다시 실행 |
| builder | 앱 빌드. API 주소(`NEXT_PUBLIC_API_URL`)를 빌드 인자로 받아 넣음 |
| runner | 빌드 결과(standalone)만 복사해 이미지 크기를 줄이고, 비 root 사용자(`node`)로 실행 |

API 주소는 브라우저용 코드에 빌드 시점에 들어가므로, 운영과 개발 이미지를 따로 빌드한다.

**3. docker compose 구성 (초기 배포)**

쿠버네티스로 옮기기 전에는 팀 서버에서 아래 구성으로 운영했다.

| 서비스 | 내용 |
| --- | --- |
| `fastapi-app` | 백엔드 이미지. DB 가 준비된 뒤 시작(`depends_on: service_healthy`) |
| `db` | PostgreSQL 16. 데이터는 볼륨에 보관하고 외부 포트는 열지 않음 |

- 운영과 개발은 compose 프로젝트 이름(`snip`, `snip-dev`)과 포트(8000, 8888)만 바꿔 같은 파일로 실행했다. 프로젝트 이름이 다르면 컨테이너, 네트워크, DB 볼륨이 모두 따로 생긴다.
- 컨테이너 안에서 권한 상승을 막고(`no-new-privileges`), 불필요한 커널 권한을 모두 제거(`cap_drop: ALL`)했다. 쿠버네티스로 옮긴 뒤에도 같은 설정을 유지한다.
- 서버 재부팅이나 오류 시 자동으로 다시 시작한다(`restart: unless-stopped`).

**4. 로컬 개발 환경**

`docker-compose.override.yml` 은 각자 PC 에서만 적용되는 설정이다. 소스를 마운트하고 `--reload` 를 붙여 코드를 저장하면 바로 반영되고, DB 포트(5432)를 열어 DB 도구로 접속할 수 있다. 로그는 읽기 쉬운 한 줄 형식으로 출력한다. 배포에는 이 파일을 복사하지 않는다.

**5. 이미지 저장소와 태그**

이미지는 Docker Hub 의 비공개 저장소(`hjkim18/snip-backend`, `hjkim18/snip-frontend`)에 올린다. 태그는 `환경-빌드번호`(예: `prod-31`, `dev-120`) 형식이라, 운영과 개발 이미지가 섞이지 않고 어떤 Jenkins 빌드에서 만들어졌는지 바로 알 수 있다. 롤백도 이 태그를 기준으로 한다.

**6. 모니터링 스택 (docker compose)**

Prometheus, Alertmanager, Loki, Alloy, Tempo, Grafana 와 AI 장애 분석 에이전트(ops-agent, MCP 서버, 롤백 실행 서버)를 sogang004 에서 하나의 compose 로 실행한다. 비밀값(토큰, Discord webhook)은 파일로 분리해 레포에 넣지 않는다. 자세한 구성은 [[모니터링 지표 및 수집 환경|Monitoring Metrics]] 에 정리했다.
