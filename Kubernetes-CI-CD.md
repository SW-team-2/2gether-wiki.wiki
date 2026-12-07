Jenkins 는 빌드한 이미지를 Docker Hub 에 올린 뒤, 팀 서버에 접속해 쿠버네티스 Deployment 의 이미지를 바꾸는 방식으로 배포한다. 새 Pod 가 준비되지 않으면 자동으로 이전 버전으로 되돌린다. 이미지 배포와 별개로, 쿠버네티스 구성 자체를 바꿀 때는 지금 실행 중인 이미지를 유지한 채 매니페스트만 적용하는 스크립트를 사용한다.

**1. 배포 흐름**

```
GitHub push ─▶ Jenkins (Build · Test · Push) ─ssh─▶ 팀 서버 (sogang004)
                                                     │ 1) .env → Secret snip-env 갱신
                                                     │ 2) kubectl set image (API, migrate)
                                                     │ 3) rollout status 대기 (최대 7분)
                                                     │ 4) click-writer 이미지 교체
                                                     └ 5) 배포 이력 기록
```

**2. 단계별 내용**

1. **Secret 갱신**: Jenkins Credentials 의 환경별 `.env` 를 서버로 보내고, 배포 전용 값을 뺀 나머지로 Secret `snip-env` 를 갱신한다. 새로 뜨는 Pod 가 새 값을 읽는다.
2. **이미지 교체**: API 컨테이너와 마이그레이션 initContainer 의 이미지를 함께 새 태그로 바꾼다. 새 Pod 는 DB 마이그레이션을 먼저 실행한 뒤 시작한다.
3. **롤아웃 대기**: 새 Pod 가 헬스 체크(`/healthz`)를 통과해 롤링 업데이트가 끝날 때까지 기다린다. API 4개를 하나씩 바꾸므로 서비스는 멈추지 않는다.
4. **click-writer 교체**: API 가 정상이면 같은 이미지로 바꾼다. 실패하면 click-writer 만 되돌린다.
5. **이력 기록**: 성공하면 이미지, 커밋, 빌드 번호, DB 마이그레이션 버전을 배포 이력에 남긴다. 롤백은 이 이력을 기준으로 한다.

**3. 실패 시 자동 복구**

제한 시간 안에 롤아웃이 끝나지 않으면, 실패 원인을 볼 수 있도록 Pod 로그를 출력한 뒤 `kubectl rollout undo` 로 이전 버전으로 되돌리고 빌드를 실패로 처리한다. 롤링 업데이트 중에는 기존 Pod 가 계속 요청을 처리하므로, 실패한 배포가 사용자에게 영향을 주지 않는다.

프론트엔드도 같은 방식으로 `snip-web` 의 이미지를 바꾸고, 실패하면 되돌린다.

**4. 동시 실행 방지**

Jenkins 배포, 수동 롤백(`deployctl.sh`), 구성 변경(`scale-out.sh`)은 같은 잠금 파일(`.deploy.lock`)을 쓴다. 한쪽이 진행 중이면 다른 쪽은 기다려, 두 작업이 서로의 변경을 덮어쓰지 않는다.

**5. 롤백 (deployctl.sh 쿠버네티스 모드)**

`deployctl.sh rollback <태그>` 는 이력 확인, 마이그레이션 버전 확인을 거쳐 API 와 click-writer 의 이미지를 지정한 태그로 바꾸고 헬스 체크를 한다. docker compose 시절과 명령, 이력 형식, 안전 검사가 같아 팀원이 같은 방법으로 롤백할 수 있다. Discord 의 롤백 승인 버튼도 이 스크립트를 실행한다.

**6. 구성 변경 배포 (scale-out.sh)**

매니페스트의 이미지 태그는 처음 적용할 때의 값이라 오래되었다. `kubectl apply -k` 를 그대로 쓰면 운영이 그 옛 이미지로 되돌아간다. 그래서 `scale-out.sh` 는 다음 순서로 동작한다.

1. 지금 실행 중인 API · 웹 이미지를 읽는다.
2. Kustomize 로 만든 매니페스트의 이미지 태그를 현재 이미지로 바꿔 넣는다.
3. nginx 설정(NginxProxy)을 Gateway 보다 먼저 적용하도록 순서를 나눈다. DB 복제를 아직 적용하지 않았다면 DB 관련 리소스는 뺀다.
4. 바뀌는 내용(`kubectl diff`)을 보여 주고, 확인을 받은 뒤 적용한다.
5. Redis, API, click-writer, nginx 의 롤아웃을 기다리고 nginx 가 설정대로 배치됐는지 확인한다.

이 스크립트로 개발 환경을 먼저 확장해 측정한 뒤, 같은 순서로 운영 환경을 확장했다.
