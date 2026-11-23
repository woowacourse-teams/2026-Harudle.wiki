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

### 바꾸게 된 이유

이전에는 E2E를 각자 PC에서만 실행했습니다. ([9월 27일에 작성한 이전 문서](https://github.com/woowacourse-teams/2026-Harudle/wiki/%5BFE%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5-%EC%88%98%EB%A6%BD-%EB%B0%8F-%EC%A7%80%EA%B8%88%EA%B9%8C%EC%A7%80-%EA%B5%AC%ED%98%84%ED%95%9C-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9E%90%EB%8F%99%ED%99%94%EB%90%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1/53003d6303bd7a9f775afe39f90b52773252f10c)) PR 검사인 `pnpm check`에 E2E가 없어서 E2E가 깨져도 PR을 병합할 수 있었습니다.

그러다 보니 테스트가 실제 화면과 어긋나 있었고, CI에 넣으려고 보니 스펙 파일 9개를 먼저 고쳐야 했습니다. 테스트가 실패해도 텍스트 로그만 남아 어떤 화면에서 실패했는지 알기 어려웠습니다. 이번에는 E2E를 PR 검사에 넣고, 실패한 순간의 화면을 남기기로 했습니다.

### 보완한 부분

`check` 스크립트의 Jest와 빌드 사이에 `pnpm test:e2e`를 넣었습니다 ([#596](https://github.com/woowacourse-teams/2026-Harudle/pull/596)). 워크플로는 Chromium을 설치하고 `USE_MSW=true`로 MSW 모의 API를 씁니다. `Frontend Test`가 통과해야 병합할 수 있어서 E2E가 실패하면 병합할 수 없습니다.

Playwright 기본 워커 수는 CPU 코어의 절반이라 10코어 노트북은 5개, 4코어 CI 러너는 2개로 돌아 실행 조건이 달랐습니다. `workers: 2`로 고정해 조건을 맞췄습니다 ([#600](https://github.com/woowacourse-teams/2026-Harudle/pull/600)).

실패한 테스트만 스크린샷과 트레이스를 남기도록 설정했습니다 ([#620](https://github.com/woowacourse-teams/2026-Harudle/pull/620)).

```ts
// frontend/web/playwright.config.ts
use: {
  screenshot: 'only-on-failure',
  trace: 'retain-on-failure',
},
```

CI에서는 `github` 리포터로 실패한 테스트 이름이 Actions 화면에 표시되고, HTML 보고서를 `playwright-report` 아티팩트로 7일간 보관합니다.

아래는 E2E 2개가 실패한 실행 화면입니다. 실패한 테스트 이름과 `playwright-report` 아티팩트가 보입니다.

![E2E가 실패한 GitHub Actions 실행의 Annotations와 Artifacts](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/01-actions-failure.png)

보고서를 열면 실패한 줄과 오류 내용이 보입니다.

![Playwright 보고서의 실패한 테스트 오류 화면](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/02-report-error.png)

트레이스에서는 테스트가 진행된 순서와 실패한 순간의 화면을 함께 볼 수 있습니다.

![Playwright 트레이스에서 본 실패 순간의 화면](https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/03-report-trace.png)

Playwright를 고른 이유가 모바일 검증이었고, 이번에 실제 모바일 버그에 썼습니다 ([#621](https://github.com/woowacourse-teams/2026-Harudle/pull/621)). 피드 화면 전체가 위로 밀리는 문제를 고치면서 390x844 터치 화면 기준 `e2e/feed-layout.spec.ts`를 추가했습니다. 피드의 문서 높이가 화면 높이와 같은지 검사하고, 수정 전에는 `Expected: 844, Received: 9012`로 실패했습니다.

수정 전에는 화면이 위로 밀린 채 남았고, 수정 후에는 제자리를 유지합니다.

| 수정 전 | 수정 후 |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/04-mobile-before.png" alt="수정 전: 화면 전체가 위로 밀려 하단 탭바가 화면 중간에 떠 있음" width="260"> | <img src="https://raw.githubusercontent.com/wiki/woowacourse-teams/2026-Harudle/images/test-strategy/05-mobile-after.png" alt="수정 후: 헤더와 하단 탭바가 제자리에 있음" width="260"> |

### 이전/이후 비교

이전 문서에서는 E2E가 로그인 시나리오 3개였습니다. 지금은 스펙 파일 22개, 테스트 180개입니다. 이전에는 각자 PC에서만 실행했고, 지금은 PR마다 GitHub Actions에서 실행해 실패하면 병합할 수 없습니다. `pnpm check`는 타입 검사, 린트, 형식 검사, Jest, 빌드였고, 지금은 Jest와 빌드 사이에 E2E가 들어갑니다.

이전에는 실패하면 로그만 봤지만, 지금은 실패한 테스트 이름이 바로 보이고 스크린샷과 트레이스가 담긴 보고서를 7일간 받을 수 있습니다. 이전 문서에서 이후 계획으로 적었던 월별 일기 조회, 일기 작성과 생성, 일기 상세 조회와 삭제, API 오류와 재시도도 지금은 E2E로 검증합니다.
