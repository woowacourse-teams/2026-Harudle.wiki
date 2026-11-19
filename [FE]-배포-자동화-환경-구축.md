# [FE] 배포 자동화 환경 구축

프론트엔드 배포 자동화 환경의 완료 조건 세 가지를 실제 서버 응답과 배포 기록으로 확인한 리포트입니다. `stage`와 `main`에 병합하면 AWS 파이프라인이 배포를 자동으로 실행합니다. 최근 병합 기록에서 확인된 검증 우회 한계도 함께 정리했습니다. (2026-11-19 기준)

| 완료 조건 | 충족 여부 | 확인 결과 |
| --- | --- | --- |
| 1. AWS 배포 후 팀 밖에서 URL 접속 | 충족 | `https://www.harudle.com`과 `https://dev.harudle.com` 모두 `200 OK`, `https://harudle.com`은 `308 Permanent Redirect`로 `www` 이동 |
| 2. `main` 병합 시 검증·배포 자동 연결 | 충족 | PR 필수 검사 `Frontend Test`(E2E 포함)와 병합 후 AWS 자동 배포 동작 확인. 관리자 bypass 관련 한계는 4절 참고 |
| 3. 배포 직후 최신 버전 적용 | 충족 | `Cache-Control: no-cache`와 `ETag` 재검증으로 새 버전(`2.7.0`) 반영, 미변경 시 `304 Not Modified` 응답 |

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

> 📷 캡처: 팀 밖 기기에서 `https://www.harudle.com`, `https://dev.harudle.com`에 접속한 화면과 개발자 도구의 `X-Robots-Tag` 응답 헤더

운영과 개발 서버 모두 팀 밖에서 HTTPS URL로 바로 접속할 수 있습니다.

## 2. `main` 병합 시 검증·배포 자동 연결

### 2-1. 동작 방식

GitHub Actions는 배포에 쓰지 않고 PR 검증에만 씁니다. 배포는 전부 AWS(CodePipeline, CodeBuild, CodeDeploy)가 수행합니다. 예전 페이지에는 CodeBuild에서 `pnpm check`를 실행할 예정이라고 적었습니다. 실제로는 PR 필수 검사로 막고, CodeBuild에서는 `pnpm install --frozen-lockfile` 뒤 `pnpm build`만 실행합니다.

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

최근 배포 두 건의 PR 병합 시각과 서버 `bundle.js`의 `Last-Modified`(CodeBuild 빌드 시각)를 비교했습니다.

| 배포 | 병합 시각 (UTC) | 서버 `bundle.js` `Last-Modified` (UTC) |
| --- | --- | --- |
| PR #612 `dev` → `stage` (dev 서버) | 2026-11-18 09:29:03 | 2026-11-18 09:32:08 |
| PR #613 `stage` → `main` (운영) | 2026-11-19 02:27:16 | 2026-11-19 02:29:17 |

병합 2~3분 뒤 사람 개입 없이 빌드가 시작됐습니다. `Last-Modified`는 빌드 시각이므로, 배포 완료 시각은 AWS 콘솔 기록 캡처로 보완합니다.

> 📷 캡처: GitHub PR의 `Frontend Test` 통과 화면, CodePipeline 실행 기록, CodeDeploy 단계별(BeforeInstall ~ ValidateService) 성공 화면

PR 검증부터 EC2 컨테이너 교체와 상태 검사까지 자동으로 이어집니다. 다만 검증 완료 전에 병합된 사례는 4절에 적었습니다.

## 3. 배포 직후 최신 버전 적용

### 3-1. 동작 방식

웹팩 출력 파일 이름은 해시 없이 `bundle.js`로 고정돼 있습니다. 이미지 같은 `asset/resource` 파일만 기본 규칙으로 해시가 붙습니다. 그래서 최신 버전 적용은 프론트엔드 Nginx(`frontend/nginx/default.conf`)가 `location /` 아래 모든 정적 파일(`index.html`, `bundle.js`, `bundle.css` 포함)에 붙이는 `Cache-Control: no-cache`에 기대고 있습니다.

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

> 📷 캡처: 설정 페이지의 `버전 2.7.0` 표시 화면, 개발자 도구 Network 탭의 `bundle.js` `304 Not Modified` 응답 및 `Cache-Control: no-cache` 헤더

배포 뒤 사용자가 페이지에 새로 접속하거나 새로고침하면 캐시를 지우지 않아도 최신 버전을 받습니다. 변경이 없을 때는 `304` 응답으로 본문을 다시 받지 않습니다. 이미 열어 둔 탭은 새로고침 전까지 이전 버전을 계속 실행합니다.

## 4. 확인된 한계

1. `main` 규칙에는 필수 검사를 건너뛸 수 있는 관리자 2명(bypass)이 등록돼 있습니다. 최근 `main` 병합 12건 중 4건(#564, #589, #595, #613)이 `Frontend Test`가 끝나기 전에 병합됐습니다. 예를 들어 #613은 PR을 연 지 26초 만에 병합됐습니다. 운영 빌드는 02:29(UTC)에 이미 시작됐고, `Frontend Test`는 그 뒤 02:35:37(UTC)에 성공으로 끝났습니다. 4건 모두 결과적으로 검사는 통과했지만, 배포가 검증 완료를 기다리지 않았습니다.
2. 같은 코드는 앞 단계인 `develop-frontend`·`dev` PR에서 필수 검사를 이미 통과했습니다. 그래서 승격 PR(`stage` → `main`)을 빨리 병합하는 운영 관행이 생겼습니다. `stage` 브랜치에는 규칙이 없고, `dev` → `stage` PR에서는 검사가 돌지 않습니다.
3. CodePipeline은 GitHub 검사 결과와 연결돼 있지 않습니다. `main`에 커밋이 들어오면 검사 결과와 상관없이 배포를 시작합니다.
4. 개선 방향(아직 적용하지 않음): bypass를 없애거나 승격 PR도 검사 완료 후 병합하도록 규칙을 지키는 방법, 원래 계획대로 CodeBuild에서 `pnpm check`를 실행해 배포 파이프라인 안에서도 막는 방법이 있습니다. `bundle.js` 파일 이름에 `[contenthash]`를 붙이고 해시 파일은 오래 캐시하는 방식도 후보입니다.

---

관련 문서: 위키의 "development / production 빌드 및 배포 환경 분리", "시맨틱 버저닝 적용" / 저장소의 `buildspec.yml`, `appspec.yml`, `deploy/scripts/`, `frontend/nginx/default.conf`, `.github/workflows/test.yml`
