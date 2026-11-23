<h1>리팩터링을 위한 테스트 전략 수립</h1>
<h2>1. 테스트를 도입한 이유</h2>
<p>하루들은 지금까지 제품을 빠르게 만드는 것을 우선했습니다. 그 결과 기능은 빠르게 구현했지만, 프론트엔드에서 의도적으로 설계하고 관리한 테스트는 사실상 없었습니다. ( 유틸, 통합 등등 전부 )</p>
<p>현재는 어느정도 사용자를 확보하고 서비스도 안정기로 접어들기 시작했기 때문에 이제 코드의 책임을 분리하고 구조를 개선하는 리팩터링이 필요다고 생각했습니다.</p>
<p>하지만 테스트 없이 리팩터링하면 로그인, 일기 조회, 일기 작성 같은 기존 사용자 행동이 그대로 유지되는지 확인하기 어렵습니다.</p>
<p>특히 현재 일기 생성 중 홈 화면으로 나왔을 때 스켈레톤 UI가 표시되거나 refetch를 하는 등 복잡한 시나리오가 많기 때문에 이런 것들을 다 유지하면서 리팩터링을 진행해야 했습니다.</p>
<p>따라서 리팩터링 전에 현재 동작을 테스트로 고정하고, 코드 변경 후에도 기존 기능이 정상적으로 동작하는지 빠르게 확인하기 위해 테스트를 적극적으로 도입하게 되었습니다.</p>
<blockquote>
<p>MSW는 이번 요구사항에서 새로 도입한 것이 아닙니다. 백엔드 API가 완성되기 전에도 프론트엔드를 빠르게 개발할 수 있도록 프로젝트 초기부터 사용하고 있었습니다.</p>
</blockquote>
<h2>2. 테스트 전략</h2>

도구 | 역할
-- | --
Jest | 유틸 함수, 타입 가드, 데이터 변환 등 작은 로직 검증
React Testing Library | 조건에 따른 컴포넌트 상태와 사용자 입력 검증
Playwright | 실제 브라우저에서 핵심 사용자 흐름 검증


<p>RTL과 E2E는 모두 사용자 관점에서 테스트하지만 범위가 다릅니다.</p>
<ul>
<li>RTL은 로딩, 성공, 실패, 빈 상태 등 컴포넌트의 세부 상태를 빠르게 검증합니다.</li>
<li>E2E는 라우팅, API, 브라우저가 연결된 상태에서 사용자가 목적을 달성할 수 있는지 검증합니다.</li>
<li>핵심 사용자 흐름은 E2E로, 컴포넌트의 세부 상태와 예외 상황은 RTL로 검증합니다.</li>
</ul>
<h2>3. Jest를 선택한 이유</h2>
<p>Vitest는 Vite 프로젝트가 아니어도 사용할 수 있긴 합니다.</p>
<p>하지만 현재 프로젝트는 Webpack과 Babel을 사용하고 있습니다. Jest는 <code>babel-jest</code>를 통해 기존 Babel 설정을 활용할 수 있습니다.</p>
<p>테스트를 위해 Vite 기반 설정을 새로 추가하기보다 현재 빌드 환경에 자연스럽게 연결되는 Jest를 선택했습니다.</p>
<h2>4. Playwright를 선택한 이유</h2>
<p>Cypress 대신 Playwright를 선택한 가장 큰 이유는 모바일 환경 검증을 위함입니다.</p>
<p>하루들은 웹보다 모바일 사용 비중이 높은 서비스입니다. Playwright는 Chromium뿐 아니라 WebKit을 지원하고, 모바일 화면 크기와 터치 환경을 에뮬레이션할 수 있습니다.</p>
<p>또한 카카오 OAuth와 공유 기능처럼 다른 도메인이나 새 페이지로 이동하는 시나리오를 확장하기 쉽습니다. 여러 브라우저와 테스트를 병렬로 실행할 수 있어 이후 CI에서도 활용하기 좋다고 판단했습니다.</p>
<h2>5. 적용 내용</h2>
<p>Playwright를 설치하고 Webpack 애플리케이션을 실제 Chromium 브라우저에서 테스트할 수 있도록 구성했습니다.</p>
<p>첫 번째 E2E 대상으로 카카오 로그인 흐름을 선택했습니다.</p>
<ol>
<li>로그인 버튼을 누르면 카카오 OAuth 경로로 이동한다.</li>
<li>Access Token 발급에 성공하면 홈 화면으로 이동한다.</li>
<li>Access Token 발급에 실패하면 경고를 표시하고 로그인 화면으로 돌아간다.</li>
</ol>
<p>테스트를 작성하는 과정에서 Jest가 Playwright의 <code>*.spec.ts</code> 파일까지 실행하는 문제도 발견했습니다. Jest는 <code>src/</code>의 <code>*.test.ts(x)</code>, Playwright는 <code>e2e/</code>의 <code>*.spec.ts</code>를 실행하도록 범위를 분리했습니다.</p>
<h2>6. 결과 및 이후 계획</h2>
<p>로그인 E2E 시나리오 3개가 실제 Chromium에서 통과했습니다. 이제 로그인 코드를 리팩터링하더라도 기존 사용자 흐름이 유지되는지 자동으로 확인할 수 있습니다.</p>
<p>앞으로 리팩터링할 기능의 현재 동작을 먼저 테스트로 작성합니다.</p>
<ol>
<li>월별 일기 조회</li>
<li>일기 작성 및 생성</li>
<li>일기 상세 조회와 삭제</li>
<li>하단 네비게이션</li>
<li>API 오류와 재시도</li>
</ol>
<p>테스트가 통과하는 상태를 만든 후 리팩터링하고, 같은 테스트가 계속 통과하는지 확인하는 방식으로 진행할 예정입니다.</p>
<!-- notionvc: 557c59d7-2784-4866-b8d1-ea90c623f7f6 -->

## 7. CI에서 E2E를 실행하고 실패 원인 남기기

9월에 정한 테스트 전략에서는 E2E를 로컬에서만 실행했습니다. 이번에는 E2E를 PR 검사에 넣고, 실패했을 때 원인을 바로 볼 수 있게 했습니다.

### 출발점

[9월 27일에 작성한 이전 문서](https://github.com/woowacourse-teams/2026-Harudle/wiki/%5BFE%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5-%EC%88%98%EB%A6%BD-%EB%B0%8F-%EC%A7%80%EA%B8%88%EA%B9%8C%EC%A7%80-%EA%B5%AC%ED%98%84%ED%95%9C-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9E%90%EB%8F%99%ED%99%94%EB%90%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1/53003d6303bd7a9f775afe39f90b52773252f10c)에서는 Jest와 Playwright를 고르고, 카카오 로그인 흐름의 시나리오 3개를 실제 Chromium 브라우저로 검증했습니다. Playwright가 "이후 CI에서도 활용하기 좋다"고 적었지만 CI 연결은 계획으로만 남아 있었습니다.

돌아보면 세 가지가 부족했습니다.

| 부족했던 점 | 생긴 문제 |
| --- | --- |
| E2E를 개발자 PC에서만 실행 | PR 검사인 `pnpm check`에 E2E가 없어서, E2E가 깨져도 PR을 병합할 수 있었습니다. |
| 실행을 강제하지 않음 | 테스트가 실제 화면과 점점 어긋났습니다. CI에 넣을 때 스펙 파일 9개를 먼저 고쳐야 했습니다. |
| 실패하면 텍스트 로그만 남음 | 어떤 화면에서 실패했는지 알기 어려웠습니다. |

### 이번에 더한 것

#### 1. PR 검사에서 E2E 실행

테스트가 다시 화면과 어긋나지 않도록 E2E 통과를 병합 조건으로 만들었습니다. ([#596](https://github.com/woowacourse-teams/2026-Harudle/pull/596))

`check` 스크립트의 Jest와 빌드 사이에 `pnpm test:e2e`를 넣었습니다.

```json
"check": "pnpm typecheck && pnpm lint && pnpm format:check && pnpm test --ci --runInBand && pnpm test:e2e && pnpm build"
```

워크플로는 Chromium을 설치하고 `USE_MSW=true`를 설정합니다. 실제 백엔드 없이 MSW 모의 API로 실행하므로 서버 상태에 영향을 받지 않습니다. `develop-frontend`, `dev`, `main`은 `Frontend Test`가 통과해야 병합할 수 있어서, 이제 E2E가 실패하면 병합할 수 없습니다.

#### 2. 로컬과 CI의 워커 수 통일

Playwright의 기본 워커 수는 CPU 코어 수의 절반입니다. 10코어 노트북에서는 워커 5개가, 4코어 CI 러너에서는 워커 2개가 개발 서버 하나에 동시에 요청을 보내 실행 조건이 달랐습니다. 조건을 맞추기 위해 `playwright.config.ts`에 `workers: 2`를 고정했습니다. ([#600](https://github.com/woowacourse-teams/2026-Harudle/pull/600))

#### 3. 실패한 순간의 화면과 실행 기록 남기기

로컬에서 다시 재현하지 않아도 실패 원인을 볼 수 있도록 기록을 남겼습니다. ([#620](https://github.com/woowacourse-teams/2026-Harudle/pull/620))

```ts
// frontend/web/playwright.config.ts
use: {
  screenshot: 'only-on-failure',
  trace: 'retain-on-failure',
},
```

실패한 테스트만 스크린샷과 트레이스를 남깁니다. 통과한 테스트는 보고서 크기를 줄이기 위해 아무것도 남기지 않습니다. CI에서는 `github` 리포터를 추가했고, 실패하면 HTML 보고서를 `playwright-report` 아티팩트로 올려 7일간 보관합니다.

아래는 E2E 2개가 실패한 [#623](https://github.com/woowacourse-teams/2026-Harudle/pull/623)의 첫 실행 화면입니다. 실패한 테스트 이름이 Annotations에 바로 표시되고, 아래 Artifacts에 `playwright-report`가 올라와 있습니다.

![E2E가 실패한 GitHub Actions 실행의 Annotations와 Artifacts](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/01-actions-failure.png)

보고서를 열면 실패한 줄과 오류 내용이 보입니다.

![Playwright 보고서의 실패한 테스트 오류 화면](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/02-report-error.png)

트레이스에서는 테스트가 진행된 순서와 실패한 순간의 화면을 함께 볼 수 있습니다. 이 테스트는 스켈레톤이 보이기를 기다렸지만, 그 순간 화면에는 스켈레톤이 없었습니다.

![Playwright 트레이스에서 본 실패 순간의 화면](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/03-report-trace.png)

이 PR은 버전 번호와 변경 내역만 바꾼 작업이었습니다. 그래서 변경과 무관한 실패로 판단했고, 재실행에서 통과했습니다.

#### 4. 모바일 화면 레이아웃 회귀 테스트

이전 문서에서 Playwright를 고른 가장 큰 이유는 모바일 환경 검증이었습니다. 이번에는 실제 모바일 버그에 활용했습니다. ([#621](https://github.com/woowacourse-teams/2026-Harudle/pull/621))

모바일에서 피드 화면 전체가 위로 밀리는 문제를 고치면서, 390x844 터치 화면 기준의 `e2e/feed-layout.spec.ts`를 추가했습니다. 피드의 문서 높이가 화면 높이와 같은지 검사하며, 수정 전에는 `Expected: 844, Received: 9012`로 실패했습니다.

아래는 Chromium 모바일 에뮬레이션에서 페이지를 350px 민 뒤 일기를 제출한 화면입니다. 수정 전에는 화면이 밀린 채 남고, 수정 후에는 제자리를 유지합니다.

| 수정 전 | 수정 후 |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/04-mobile-before.png" alt="수정 전: 화면 전체가 위로 밀려 하단 탭바가 화면 중간에 떠 있음" width="260"> | <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/05-mobile-after.png" alt="수정 후: 헤더와 하단 탭바가 제자리에 있음" width="260"> |

### 달라진 것

| 구분 | 이전 문서 (9월 27일) | 현재 (`main` 기준) |
| --- | --- | --- |
| E2E 테스트 수 | 로그인 시나리오 3개 | 스펙 파일 22개, 테스트 180개 |
| 실행 위치 | 개발자 PC에서만 직접 실행 | PR마다 GitHub Actions에서 실행, 실패하면 병합 불가 |
| `pnpm check` 단계 | 타입 검사, 린트, 형식 검사, Jest, 빌드 | 타입 검사, 린트, 형식 검사, Jest, E2E, 빌드 |
| 실패했을 때 | 텍스트 로그만 확인 | 실패한 테스트 이름 표시, 스크린샷과 트레이스가 담긴 보고서를 7일간 보관 |

이전 문서에 적었던 이후 계획도 대부분 채웠습니다.

| 이후 계획 | 현재 |
| --- | --- |
| 월별 일기 조회 | E2E (`album.spec.ts`) |
| 일기 작성 및 생성 | E2E (`diary-generation.spec.ts`) |
| 일기 상세 조회와 삭제 | E2E (`diary-detail.spec.ts`) |
| API 오류와 재시도 | E2E (여러 스펙의 재시도 시나리오) |
| 하단 네비게이션 | Jest (`BottomNavigation.test.tsx`) |

### 아직 남은 것

`diary-generation.spec.ts`의 테스트 2개는 실행 속도에 따라 CI에서 가끔 실패합니다. 위 #623의 실패가 이 경우입니다. 원인은 페이지 경로가 바뀔 때마다 `DiaryGenerationNotice.tsx`의 폴링 타이머가 다시 시작되는 앱 코드 문제로 파악했습니다. 별도 변경으로 수정할 예정입니다.
