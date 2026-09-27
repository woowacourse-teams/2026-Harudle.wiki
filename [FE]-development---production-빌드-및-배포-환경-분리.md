<h1><strong>개발 및 운영 빌드, 배포 환경 분리</strong></h1>
<h2><strong>1. 환경을 구분한 이유</strong></h2>
<p>하루들은 이미 AWS에서 <code>dev</code> 브랜치와 <code>main</code> 브랜치의 배포 환경을 분리하고 있습니다.</p>
<ul>
<li><code>dev</code> 브랜치에 반영하면 <code>dev.harudle.com</code>으로 배포됩니다.</li>
<li><code>main</code> 브랜치에 반영하면 <code>harudle.com</code>으로 배포됩니다.</li>
</ul>
<p>하지만 클라이언트 코드에서는 로컬 개발 환경과 배포 환경에서 어떤 동작이 달라지는지 명확하게 정리되어 있지 않았습니다.</p>
<p>특히 MSW는 로컬 개발에서는 필요하지만 <code>dev.harudle.com</code>에서는 실제 개발 서버와 통신해야 하므로 비활성화되어야 합니다. 또한 로컬에서도 Mock API만 사용하면 실제 API와 정상적으로 연결되는지 확인하기 어렵기 때문에 필요에 따라 MSW를 끌 수 있어야 했습니다.</p>
<p>따라서 이번 요구사항에서는 새로운 배포 서버를 만드는 대신, 이미 분리된 AWS 환경을 기준으로 클라이언트의 빌드 모드와 MSW 실행 조건을 명확하게 정리했습니다.</p>
<h2><strong>2. 환경 구분 기준</strong></h2>

실행 환경 | NODE_ENV | USE_MSW
-- | -- | --
localhost:5173 | development | 선택 가능
dev.harudle.com | production | false
harudle.com | production | false


<p><code>dev.harudle.com</code>은 개발 중인 기능을 QA하는 환경이지만, 사용자에게 정적 파일을 제공하는 배포 환경이므로 Webpack의 production 모드로 빌드합니다.</p>
<p>이번에 사용한 환경 변수의 역할은 다음과 같습니다.</p>
<ul>
<li><code>NODE_ENV</code>: Webpack의 빌드 및 최적화 기준</li>
<li><code>USE_MSW</code>: 로컬에서 MSW를 사용할지 결정하는 기준</li>
</ul>
<p>처음에는 <code>APP_ENV</code>를 추가해 로컬, 개발 서버, 운영 서버를 구분하는 방법도 고려했습니다.</p>
<p>하지만 현재 클라이언트에서는 <code>dev.harudle.com</code>과 <code>harudle.com</code>에 따라 달라지는 동작이 없습니다. API도 <code>/api/v1</code> 상대 경로를 사용하기 때문에 AWS 환경에 연결된 서버로 요청하며, PostHog 역시 요청이 발생한 도메인을 기준으로 개발, 운영 이벤트를 구분할 수 있습니다.</p>
<p>따라서 현재 필요하지 않은 <code>APP_ENV</code>는 추가하지 않고, 실제로 동작 차이가 필요한 <code>USE_MSW</code>만 관리했습니다.</p>
<h2><strong>3. Webpack의 development와 production 모드</strong></h2>
<p>Webpack의 <code>mode</code>는 단순한 이름표가 아니라 환경별 설정 묶음입니다.</p>
<pre><code class="language-bash">webpack --mode development
</code></pre>
<p>위 명령을 실행하면 Webpack이 <code>process.env.NODE_ENV</code>를 <code>development</code>로 치환하고, 개발과 디버깅에 적합한 설정을 적용합니다.</p>
<pre><code class="language-bash">webpack --mode production
</code></pre>
<p>production 모드에서는 <code>process.env.NODE_ENV</code>를 <code>production</code>으로 치환하고, 번들 크기와 실행 성능을 위한 최적화를 적용합니다.</p>
<p>현재 하루들의 명령어는 다음과 같습니다.</p>
<pre><code>pnpm dev
→ webpack serve --mode development

pnpm build
→ webpack --mode production
</code></pre>
<p><code>webpack serve</code>는 development 모드로 번들링하면서 Webpack Dev Server를 실행합니다. 번들은 기본적으로 메모리에서 제공되며, 파일 변경을 감지해 다시 번들링하고 브라우저에 반영합니다.</p>
<p>production 모드에서는 다음과 같은 최적화가 적용됩니다.</p>
<ol>
<li>공백, 줄바꿈과 불필요한 주석 제거</li>
<li>변수와 함수 이름 축약</li>
<li>사용하지 않는 코드 제거</li>
<li>실행될 수 없는 분기 제거</li>
<li>상수 표현식 미리 계산</li>
<li>표현식 단순화</li>
<li>사용하지 않는 export 제거</li>
<li>안전하게 합칠 수 있는 모듈 결합</li>
<li>중복된 청크 병합</li>
</ol>
<p>이번 변경에서는 Webpack 설정을 함수로 변경해 CLI로 전달된 <code>mode</code>를 확인하도록 구성했습니다.</p>
<pre><code class="language-jsx">export default function createWebpackConfig(_env, argv) {
  const isProduction = argv.mode === 'production';

  return {
    // Webpack 설정
  };
}
</code></pre>
<p>첫 번째 인자인 <code>_env</code>에는 <code>--env</code>로 전달한 값이 들어가며, 두 번째 인자인 <code>argv</code>에는 <code>--mode production</code>과 같은 CLI 옵션이 들어갑니다.</p>
<p>환경별 차이는 다음과 같이 설정했습니다.</p>
<pre><code class="language-jsx">devtool: isProduction ? false : 'eval-cheap-module-source-map',

optimization: {
  minimize: isProduction,
},
</code></pre>
<p>development 모드에서는 원본 TypeScript와 TSX 코드의 오류 위치를 찾기 쉽도록 Source Map을 활성화했습니다.</p>
<p>production 모드에서는 Source Map을 비활성화하고 코드 압축을 적용했습니다. <code>minimize</code>는 production 모드에서 기본으로 활성화되는 설정이지만, 운영 빌드에서 압축한다는 의도를 설정 파일에 명시하기 위해 작성했습니다.</p>
<h2><strong>4. <code>dotenv-webpack</code>의 역할</strong></h2>
<p>브라우저는 Node.js처럼 실행 중에 <code>.env</code> 파일이나 <code>process.env</code>를 직접 읽을 수 없습니다.</p>
<p><code>dotenv-webpack</code>은 빌드할 때 <code>.env</code> 파일을 읽고, 코드에서 사용한 환경 변수 표현식을 실제 값으로 치환합니다.</p>
<p>예를 들어 <code>.env</code>에 다음 값이 있으면:</p>
<pre><code>USE_MSW=true
</code></pre>
<p>Webpack이 빌드하면서 다음 표현식을 치환합니다.</p>
<pre><code class="language-tsx">process.env.USE_MSW
</code></pre>
<p>환경 변수는 브라우저 실행 시점이 아니라 빌드 시점에 코드에 포함됩니다. 따라서 클라이언트 환경 변수에는 외부에 노출되면 안 되는 비밀값을 넣어서는 안 됩니다.</p>
<h2><strong>5. MSW 실행 환경 분리</strong></h2>
<p>기존에는 <code>NODE_ENV === 'development'</code>인지만 확인해 MSW와 Mock 로그인을 활성화했습니다.</p>
<p>이번 변경에서는 Webpack 빌드 모드와 MSW 사용 여부의 역할을 구분했습니다.</p>
<pre><code class="language-tsx">export const isMswEnabled =
  process.env.NODE_ENV === 'development' &amp;&amp;
  process.env.USE_MSW === 'true';
</code></pre>
<p>두 조건을 함께 확인하기 때문에 production 빌드에서는 <code>USE_MSW</code> 값과 관계없이 MSW가 실행되지 않습니다.</p>
<p>development 빌드에서는 <code>.env</code>의 값을 변경해 MSW 사용 여부를 선택할 수 있습니다.</p>
<pre><code>USE_MSW=true  # Mock API 사용
USE_MSW=false # MSW 비활성화
</code></pre>
<p>MSW 사용 여부에 맞춰 로그인 동작도 함께 변경했습니다.</p>
<pre><code>MSW 활성화
→ 실제 카카오 로그인을 생략
→ /auth/callback으로 이동

MSW 비활성화
→ /oauth2/authorization/kakao로 이동
→ 실제 인증 요청 수행
</code></pre>
<h2><strong>6. 인증 Mock 범위</strong></h2>
<p>MSW가 활성화되면 다음 인증 응답을 모킹합니다.</p>
<h3><strong>카카오 OAuth</strong></h3>
<p>실제 카카오 로그인을 생략하고 <code>/oauth2/authorization/kakao</code> 요청을 <code>/auth/callback</code>으로 돌려보냅니다.</p>
<h3><strong>CSRF Token</strong></h3>
<p><code>/api/v1/auth/csrf</code> 요청에 다음 값을 반환합니다.</p>
<pre><code>mock-csrf-token
</code></pre>
<p>프론트엔드는 이 값을 <code>X-XSRF-TOKEN</code> 헤더에 담아 Refresh와 로그아웃 요청을 보냅니다.</p>
<h3><strong>Refresh Token</strong></h3>
<p>실제 Refresh Token과 HttpOnly Cookie는 생성하지 않습니다.</p>
<p><code>/api/v1/auth/refresh</code> 요청이 오면 Cookie 검사 없이 Mock Access Token을 반환합니다.</p>
<h3><strong>Access Token</strong></h3>
<p>다음 Access Token을 반환합니다.</p>
<pre><code>mock-access-token
</code></pre>
<p>프론트엔드는 이 값을 메모리에 저장합니다. 인증이 필요한 MSW API는 다음 Authorization 헤더가 있는지 검사합니다.</p>
<pre><code>Authorization: Bearer mock-access-token
</code></pre>
<h3><strong>로그아웃</strong></h3>
<p>Access Token이 올바르면 <code>204 No Content</code>를 반환합니다.</p>
<p>실제 서버 세션이나 Refresh Cookie는 존재하지 않기 때문에 프론트엔드에서 메모리의 Access Token과 <code>localStorage</code>의 로그인 이력을 제거해 로그아웃 상태를 만듭니다.</p>
<h2><strong>7. 결과 및 이후 계획</strong></h2>
<p>development 번들과 production 번들의 크기를 비교한 결과는 다음과 같습니다.</p>
<pre><code>development: 6,148,408 bytes
production:    630,959 bytes
</code></pre>
<p>production 번들은 development 번들보다 약 89.7% 작았습니다.</p>
<p>development 번들에는 디버깅을 위한 Source Map 정보가 포함되고 코드가 압축되지 않습니다. 반면 production 번들에는 코드 압축과 사용하지 않는 코드 제거 등의 최적화가 적용되기 때문에 큰 차이가 발생했습니다.</p>
<p>이번 변경으로 환경별 역할을 다음과 같이 정리했습니다.</p>
<pre><code>로컬 개발
→ development 빌드
→ USE_MSW로 Mock API 사용 여부 선택

dev.harudle.com
→ production 빌드
→ MSW 비활성화
→ 실제 개발 서버에서 QA

harudle.com
→ production 빌드
→ MSW 비활성화
→ 검증된 기능을 사용자에게 제공
</code></pre>
<p>앞으로 클라이언트에서 개발 서버와 운영 서버에 따라 API 주소, 기능 플래그 또는 외부 서비스 설정을 다르게 관리해야 하는 요구사항이 생기면 <code>APP_ENV</code> 도입을 다시 검토할 예정입니다.</p>
<!-- notionvc: 216e2542-4493-48f5-9b07-0caa579ccf26 -->