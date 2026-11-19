# 하루들 배포 자동화

PR을 `main`에 병합하면 검사부터 운영 서버 반영까지 사람 손을 거치지 않고 진행됩니다. 하루들 프론트엔드가 어떤 순서로 배포되는지 정리했습니다.

```text
기능 브랜치 → develop-frontend → dev → stage ──(harudle-dev-pipeline)──► dev.harudle.com
                                          └─► main ──(harudle-prod-pipeline)──► www.harudle.com
```

## 1. 서버 구성과 접속 주소

운영 서버는 `https://www.harudle.com`, 개발 서버는 `https://dev.harudle.com`입니다. `https://harudle.com`으로 들어오면 `308` 응답으로 www 주소로 보냅니다.

두 서버 모두 서울 리전 EC2(Amazon Linux 2023 ARM64)에서 동작합니다. 요청은 EC2의 Host Nginx가 먼저 받아 Certbot 인증서로 HTTPS를 처리하고, `127.0.0.1:3000`의 프론트엔드 컨테이너로 넘깁니다. 프론트엔드 컨테이너의 Nginx는 React 빌드 파일을 내려주고, `/api/**`, `/oauth2/**`, `/login/oauth2/**` 요청은 Docker 내부 네트워크의 `backend:8080`으로 전달합니다. 백엔드 컨테이너는 외부에 포트를 열지 않습니다.

개발 서버가 검색 결과에 나오지 않도록 `dev.harudle.com` 응답에는 `X-Robots-Tag: noindex, nofollow`를 붙였습니다.

```nginx
map $host $robots_tag {
    default "";
    dev.harudle.com "noindex, nofollow";
}
```

| 운영 `www.harudle.com` | 개발 `dev.harudle.com` |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/01-prod.png" alt="운영 서버 접속 화면" width="300"> | <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/01-dev.png" alt="개발 서버 접속 화면" width="300"> |

## 2. main에 병합하면 배포되기까지

### 2-1. PR에서 검사하기

`main`과 `dev` 브랜치는 PR로만 병합할 수 있고, 승인 1명과 `Frontend Test`, `Backend Test` 통과가 필요합니다. `develop-frontend`는 `Frontend Test`가 필요합니다.

`Frontend Test`는 `pnpm --dir web check`를 실행합니다. 아래 단계를 차례로 돌고, 하나라도 실패하면 병합할 수 없습니다.

1. `tsc --noEmit` 타입 검사
2. ESLint
3. Prettier 검사
4. Jest 단위 테스트
5. Playwright E2E (Chromium, `USE_MSW=true` 모의 API)
6. 운영 빌드 (webpack production)

### 2-2. CodePipeline으로 빌드하고 배포하기

배포는 AWS CodePipeline이 맡습니다. `harudle-dev-pipeline`은 `stage`, `harudle-prod-pipeline`은 `main` 브랜치를 지켜보다가 새 커밋이 들어오면 실행됩니다. EC2에 접속해 `git pull`이나 빌드를 할 일은 없습니다.

CodeBuild(`buildspec.yml`)는 백엔드와 프론트엔드 Docker 이미지를 `linux/arm64`로 빌드합니다. 프론트엔드 파일이 이전 빌드와 같으면 저장해 둔 이미지를 다시 씁니다. 이미지는 ECR에 올리지 않고 `docker save`로 묶어 SHA-256 체크섬과 함께 배포 파일에 넣습니다.

CodeDeploy(`appspec.yml`)는 EC2에서 아래 순서로 컨테이너를 바꿉니다.

| 단계 | 하는 일 |
| --- | --- |
| BeforeInstall | ARM64인지, Docker와 Docker Compose, `jq`가 설치됐는지, `/opt/harudle/.env`가 있는지 확인 |
| AfterInstall | 이미지 체크섬을 확인하고 `docker load` |
| ApplicationStart | `docker compose up --detach --no-build --force-recreate --remove-orphans`로 컨테이너 교체 |
| ValidateService | 5초 간격으로 최대 60번 확인. 두 컨테이너가 `healthy`이고 프론트엔드 `/health`, 백엔드 `/actuator/prometheus`가 응답해야 성공. 실패하면 컨테이너 상태와 최근 로그 200줄을 남기고 배포 실패 |

### 2-3. PR #613 배포 기록

2026-11-19에 `stage`를 `main`에 병합한 PR #613의 기록입니다. PR 검사 네 개가 모두 통과했습니다.

![PR #613 검사 결과](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-github-checks.png)

병합 커밋 `b46e1793`이 들어오자 `harudle-prod-pipeline`이 Source, Build, Deploy를 차례로 실행했습니다.

![harudle-prod-pipeline 단계별 결과](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-codepipeline.png)

![harudle-prod-pipeline 실행 기록](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-codepipeline-history.png)

CodeDeploy의 수명 주기 이벤트입니다. ApplicationStop, DownloadBundle, Install은 CodeDeploy가 기본으로 실행하는 단계입니다.

![CodeDeploy 수명 주기 이벤트](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-codedeploy.png)

| 시각 (한국 시간) | 진행 |
| --- | --- |
| 11:27:16 | PR #613 병합 |
| 11:27 | CodePipeline 실행 시작 |
| 11:29:17 | CodeBuild에서 `bundle.js` 빌드 |
| 11:30:06 ~ 11:31:41 | CodeDeploy 컨테이너 교체부터 ValidateService까지 |
| 11:32 | 파이프라인 종료 (총 4분 49초) |

병합하고 약 5분 뒤 운영 서버에 새 버전이 올라갔습니다. 개발 서버도 PR #612(`dev` → `stage`)를 11월 18일 18:29:03에 병합하고 3분 뒤 `bundle.js`가 새로 빌드됐습니다.

## 3. 배포한 버전이 바로 보이게 하기

웹팩 출력 파일 이름은 `bundle.js`로 고정입니다. 브라우저가 예전 파일을 계속 쓰지 않도록, 프론트엔드 Nginx에서 `index.html`, `bundle.js`, `bundle.css`를 포함한 정적 파일에 `Cache-Control: no-cache`를 붙였습니다.

```nginx
location / {
    try_files $uri $uri/ /index.html;
    add_header Cache-Control "no-cache";
    # ...
}
```

`no-cache`가 붙은 파일은 브라우저가 저장해 두더라도 쓸 때마다 서버에 바뀌었는지 묻습니다. 바뀌지 않았으면 서버가 본문 없이 `304 Not Modified`만 돌려주고, 배포로 파일이 바뀌었으면 새 파일을 내려줍니다. 비교 기준은 Nginx가 보내는 `ETag`와 `Last-Modified`입니다.

운영 서버에 요청해 보면 `bundle.js`는 `Cache-Control: no-cache`와 `ETag`를 함께 보내고, 같은 `ETag`로 다시 요청하면 `304`가 옵니다.

![운영 서버 HTTPS와 캐시 응답](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/04-http-cache.png)

설정 페이지 하단에는 `package.json`의 버전을 표시합니다. 운영 서버에서 `버전 2.7.0`이 보이고, `main`의 `frontend/web/package.json`도 `2.7.0`입니다.

<img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/03-settings-version.png" alt="설정 페이지 버전 2.7.0 표시" width="300">

배포가 끝나면 담당자가 GitHub Actions의 `Frontend Release`를 실행해 `frontend-v2.7.0` 같은 태그와 Release를 남깁니다.

---

관련 문서: [development / production 빌드 및 배포 환경 분리](https://github.com/woowacourse-teams/2026-Harudle/wiki/%5BFE%5D-development---production-%EB%B9%8C%EB%93%9C-%EB%B0%8F-%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EB%B6%84%EB%A6%AC), [시맨틱 버저닝 적용](https://github.com/woowacourse-teams/2026-Harudle/wiki/%5BFE%5D-%EC%8B%9C%EB%A7%A8%ED%8B%B1-%EB%B2%84%EC%A0%80%EB%8B%9D-%EC%A0%81%EC%9A%A9)
