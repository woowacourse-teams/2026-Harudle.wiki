# [FE] 배포 자동화 환경 구축

프론트엔드 배포 자동화 환경의 완료 조건 세 가지를 실제 서버 응답과 배포 기록으로 확인한 리포트입니다. `stage`와 `main`에 병합하면 AWS 파이프라인이 배포를 자동으로 실행합니다.

| 완료 조건 | 확인 결과 |
| --- | --- |
| 1. AWS 배포 후 팀 밖에서 URL 접속 | `https://www.harudle.com`과 `https://dev.harudle.com` 모두 `200 OK`, `https://harudle.com`은 `308 Permanent Redirect`로 `www` 이동 |
| 2. `main` 병합 시 검증·배포 자동 연결 | PR 필수 검사 `Frontend Test`(E2E 포함) 통과 후 병합, 병합 2~3분 뒤 AWS 빌드·배포 자동 시작 |
| 3. 배포 직후 최신 버전 적용 | `Cache-Control: no-cache`와 `ETag` 재검증으로 새 버전(`2.7.0`) 반영, 미변경 시 `304 Not Modified` 응답 |

```text
기능 브랜치 → develop-frontend → dev → stage ──(harudle-dev-pipeline)──► dev.harudle.com
                                          └─► main ──(harudle-prod-pipeline)──► www.harudle.com

[GitHub PR: Frontend Test] → [병합] → [CodePipeline] → [CodeBuild: ARM64 이미지 빌드] → [CodeDeploy: 검증·교체·상태 확인] → [EC2]
```

## 1. AWS 배포 후 팀 밖에서 URL 접속

### 1-1. 동작 방식

코드는 기능 브랜치에서 `develop-frontend`/`develop-backend` → `dev` → `stage` → `main` 순서로 통합합니다. AWS CodePipeline은 두 개입니다. `harudle-dev-pipeline`은 `stage`를 감시해 개발 서버(`dev.harudle.com`)에, `harudle-prod-pipeline`은 `main`을 감시해 운영 서버(`www.harudle.com`)에 배포합니다.

브라우저 요청은 서울 리전(`ap-northeast-2`) EC2(Amazon Linux 2023 ARM64)의 Host Nginx(80/443 포트)가 받습니다. Host Nginx는 Certbot 인증서로 HTTPS를 처리하고 `127.0.0.1:3000`으로 넘깁니다. 프론트엔드 컨테이너의 Nginx는 React 정적 파일을 제공하고, `/api/**`, `/oauth2/**`, `/login/oauth2/**` 요청만 Docker 내부 네트워크의 `backend:8080`으로 전달합니다. 백엔드 컨테이너는 외부 포트를 열지 않습니다.

개발 서버는 검색 노출을 막기 위해 `frontend/nginx/default.conf`에서 `X-Robots-Tag: noindex, nofollow` 헤더를 붙입니다.

```nginx
map $host $robots_tag {
    default "";
    dev.harudle.com "noindex, nofollow";
}
```

### 1-2. 확인 방법과 결과

AWS 내부가 아닌 일반 인터넷 환경에서 각 도메인에 요청을 보내 응답 코드와 헤더를 확인했습니다.

| 주소 | 응답 상태 | 확인 내용 |
| --- | --- | --- |
| `https://www.harudle.com` | `200 OK` | 운영 프론트엔드 정상 접속 |
| `https://harudle.com` | `308 Permanent Redirect` | `https://www.harudle.com`으로 이동 |
| `https://dev.harudle.com` | `200 OK` | 개발 서버 정상 접속, `X-Robots-Tag: noindex, nofollow` 응답 확인 |

| 운영 `www.harudle.com` | 개발 `dev.harudle.com` |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/01-prod.png" alt="운영 서버 접속 화면" width="300"> | <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/01-dev.png" alt="개발 서버 접속 화면" width="300"> |

운영과 개발 서버 모두 팀 밖에서 HTTPS URL로 바로 접속할 수 있습니다.

## 2. `main` 병합 시 검증·배포 자동 연결

### 2-1. 동작 방식

검증은 GitHub Actions가 PR 단계에서, 배포는 AWS(CodePipeline, CodeBuild, CodeDeploy)가 맡습니다. 검증을 통과한 코드만 병합되므로 CodeBuild에서는 `pnpm install --frozen-lockfile` 뒤 `pnpm build`만 실행합니다.

GitHub 브랜치 규칙(ruleset)은 `main`과 `dev`에 PR 필수, 승인 1명, 필수 상태 검사(`Frontend Test`, `Backend Test`), 강제 푸시·삭제 금지를 적용합니다. `develop-frontend`는 `Frontend Test`가 필수입니다. `.github/workflows/test.yml`의 `Frontend Test`는 `pnpm --dir web check`로 다음 여섯 단계를 순서대로 실행하며, 하나라도 실패하면 작업이 실패합니다.

1. `tsc --noEmit` (타입 검사)
2. ESLint
3. Prettier 검사
4. Jest 단위 테스트
5. Playwright E2E (Chromium, `USE_MSW=true` 모의 API)
6. 운영 빌드 (webpack production)

`main`에 커밋이 들어오면 `harudle-prod-pipeline`의 Source 단계가 감지해 CodeBuild를 시작합니다. 사람이 EC2에 접속해 `git pull`이나 빌드를 하지 않습니다.

CodeBuild(`buildspec.yml`)는 백엔드·프론트엔드 Docker 이미지를 `linux/arm64`로 빌드하고 아키텍처를 검사합니다. 프론트엔드 입력 파일이 이전 빌드와 같으면 캐시 이미지를 재사용합니다. ECR은 쓰지 않습니다. 이미지를 `docker save`와 gzip으로 묶고 SHA-256 체크섬을 만들어 Compose 파일, `appspec.yml`, 배포 스크립트와 함께 아티팩트로 넘깁니다.

CodeDeploy(`appspec.yml`)는 네 단계로 컨테이너를 교체합니다.

| 단계 | 수행 내용 |
| --- | --- |
| BeforeInstall | ARM64 여부, Docker·Docker Compose·`jq` 설치 여부, `/opt/harudle/.env` 존재 확인 |
| AfterInstall | 이미지 SHA-256 체크섬 검증 후 `docker load` |
| ApplicationStart | `docker compose up --detach --no-build --force-recreate --remove-orphans`로 컨테이너 교체 (EC2에서 빌드하지 않음) |
| ValidateService | 5초 간격 최대 60번(5분) 확인. 두 컨테이너 `healthy`, 프론트엔드 `/health` 응답, 백엔드 관리 포트 `/actuator/prometheus` 지표 응답을 모두 통과해야 성공. 실패 시 컨테이너 상태와 최근 로그 200줄을 남기고 실패 처리 |

### 2-2. 확인 방법과 결과

가장 최근 운영 배포인 PR #613(`stage` → `main`)의 검사 결과와 배포 기록을 확인했습니다.

PR #613에서는 `Frontend Test`를 포함한 네 가지 검사가 모두 통과했습니다.

![PR #613 검사 결과](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-github-checks.png)

병합하자 `harudle-prod-pipeline`이 병합 커밋 `b46e1793`을 감지해 Source, Build, Deploy 단계를 차례로 실행했습니다. 세 단계 모두 성공했습니다.

![harudle-prod-pipeline 단계별 결과](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-codepipeline.png)

![harudle-prod-pipeline 실행 기록](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-codepipeline-history.png)

CodeDeploy에서는 운영 EC2 인스턴스의 수명 주기 이벤트가 모두 성공했습니다. ApplicationStop, DownloadBundle, Install은 CodeDeploy가 기본으로 실행하는 단계입니다.

![CodeDeploy 수명 주기 이벤트](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/02-codedeploy.png)

시간 순서로 정리하면 다음과 같습니다. (2026-11-19, 한국 시간)

| 시각 | 진행 |
| --- | --- |
| 11:27:16 | PR #613 `stage` → `main` 병합 |
| 11:27 | CodePipeline이 `b46e1793`을 감지하고 실행 시작 |
| 11:29:17 | CodeBuild에서 `bundle.js` 빌드 (서버 응답의 `Last-Modified`) |
| 11:30:06 ~ 11:31:41 | CodeDeploy가 컨테이너를 교체하고 ValidateService까지 완료 |
| 11:32 | 파이프라인 완료 (총 4분 49초) |

병합 뒤 약 5분 만에 사람 개입 없이 운영 서버까지 반영됐습니다. 개발 서버도 같은 방식으로, PR #612(`dev` → `stage`)를 2026-11-18 18:29:03에 병합하고 3분 뒤인 18:32:08에 `bundle.js`가 빌드됐습니다.

PR 검증부터 EC2 컨테이너 교체와 상태 검사까지 자동으로 이어집니다.

## 3. 배포 직후 최신 버전 적용

### 3-1. 동작 방식

웹팩 출력 파일 이름은 `bundle.js`로 고정돼 있습니다. 배포 후 브라우저가 이전 파일을 그대로 쓰지 않도록, 프론트엔드 Nginx(`frontend/nginx/default.conf`)가 `location /` 아래 모든 정적 파일(`index.html`, `bundle.js`, `bundle.css` 포함)에 `Cache-Control: no-cache`를 붙입니다.

```nginx
location / {
    try_files $uri $uri/ /index.html;
    add_header Cache-Control "no-cache";
    # ...
}
```

`no-cache`는 파일을 저장하되 쓸 때마다 서버에 바뀌었는지 물어보라는 뜻입니다. Nginx가 `ETag`와 `Last-Modified`를 함께 보내므로, 바뀌지 않았으면 본문 없이 `304 Not Modified`로 끝나고 새 배포로 파일이 바뀌었으면 새 파일을 받습니다.

웹팩은 `frontend/web/package.json`의 버전을 `__APP_VERSION__`으로 넣고, 설정 페이지에 `버전 2.7.0`처럼 표시합니다. 배포 성공과 동작 확인 뒤에는 담당자가 GitHub Actions의 `Frontend Release` 워크플로를 수동 실행해 `frontend-v2.7.0` 태그와 Release를 남깁니다.

### 3-2. 확인 방법과 결과

운영 서버의 `bundle.js` 응답 헤더와 버전 문자열을 확인했습니다.

| 확인 항목 | 요청 방식 | 결과 |
| --- | --- | --- |
| 일반 요청 | `GET /bundle.js` | `200 OK`, 약 898KB, `Cache-Control: no-cache`, `ETag: "6afe5efd-db41f"` |
| 재검증 요청 | `If-None-Match: "6afe5efd-db41f"` | `304 Not Modified` (본문 없음) |
| 버전 일치 | 운영 `bundle.js` 내부 버전 vs `main`의 `frontend/web/package.json` | 둘 다 `2.7.0`으로 일치 |

![운영 서버 HTTPS와 캐시 응답 확인](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/04-http-cache.png)

설정 페이지에서도 운영 서버에 `버전 2.7.0`이 표시되는 것을 확인했습니다.

<img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/deploy-automation/03-settings-version.png" alt="설정 페이지 버전 2.7.0 표시" width="300">

배포 뒤 사용자가 페이지에 접속하면 캐시를 지우지 않아도 최신 버전을 받습니다. 변경이 없을 때는 `304` 응답으로 본문을 다시 받지 않습니다.

---

관련 문서: 위키의 "development / production 빌드 및 배포 환경 분리", "시맨틱 버저닝 적용" / 저장소의 `buildspec.yml`, `appspec.yml`, `deploy/scripts/`, `frontend/nginx/default.conf`, `.github/workflows/test.yml`
