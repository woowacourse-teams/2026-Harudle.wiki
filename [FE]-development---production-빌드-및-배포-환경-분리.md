<h1>AWS 공부 자료</h1>
<h1>프론트엔드 배포 구조 및 운영 가이드</h1>
<p>이 문서는 하루들 프론트엔드가 <strong>어떻게 빌드되고, AWS에 배포되고, 사용자에게 전달되는지</strong>를 팀원이 빠르게 이해하고 운영할 수 있도록 정리한 문서입니다!</p>
<h2>1. 전체 구조</h2>
<p>사용자가 서비스에 접속했을 때의 흐름은 다음과 같습니다.</p>
<pre><code>사용자
  ↓ HTTPS
harudle.com
  ↓
EC2 Host Nginx
  ↓ 127.0.0.1:3000
Frontend Docker Container
  ↓
Frontend Nginx
  ├─ React 정적 파일 제공
  └─ /api/** → Backend Container :8080
</code></pre>
<p>배포 흐름은 다음과 같습니다.</p>
<pre><code>GitHub main
  ↓
CodePipeline
  ↓
CodeBuild
  ↓
Frontend / Backend Docker Image 생성
  ↓
CodeDeploy
  ↓
EC2
  ↓
Docker Compose로 Container 교체
</code></pre>
<hr>
<h2>2. Nginx가 두 개인 이유</h2>
<p>현재 Nginx는 EC2 Host와 Frontend Container 내부에 각각 하나씩 존재합니다.</p>
<h3>EC2 Host Nginx</h3>
<p>외부 요청의 진입점입니다.</p>
<p>주요 역할:</p>
<ul>
<li><code>harudle.com</code>으로 들어오는 요청 수신</li>
<li>HTTPS 인증서 처리</li>
<li>요청을 <code>127.0.0.1:3000</code>의 Frontend Container로 전달</li>
</ul>
<pre><code>Internet
→ Host Nginx
→ 127.0.0.1:3000
</code></pre>
<h3>Frontend Container Nginx</h3>
<p>실제 프론트엔드 애플리케이션을 제공하는 역할입니다.</p>
<p>주요 역할:</p>
<ul>
<li>React 빌드 결과물인 HTML, JS, CSS 제공</li>
<li>SPA 라우팅 처리</li>
<li><code>/api/**</code>, <code>/oauth2/**</code> 등의 요청을 Backend로 전달</li>
</ul>
<p>즉 역할을 나누면 다음과 같습니다.</p>
<pre><code>Host Nginx
= 외부 요청 및 HTTPS 처리

Frontend Nginx
= React 정적 파일 제공 및 내부 요청 분기
</code></pre>
<hr>
<h2>3. Docker 구성</h2>
<p>프론트엔드는 다음 흐름으로 실행됩니다.</p>
<pre><code>frontend/Dockerfile
  ↓
Frontend Docker Image
  ↓
Docker Compose
  ↓
Frontend Container
</code></pre>
<h3>Dockerfile</h3>
<p><code>frontend/Dockerfile</code>은 Frontend Docker Image를 만드는 방법을 정의합니다.</p>
<p>현재 이미지는 크게 다음 두 단계로 만들어집니다.</p>
<pre><code>Node 환경
→ pnpm을 이용해 React 빌드

Nginx 환경
→ 빌드된 dist를 복사
→ 운영 Frontend Image 생성
</code></pre>
<p>운영 환경에서는 Vite 개발 서버나 Node 서버를 실행하지 않고, <strong>Nginx가 React 정적 파일을 제공합니다.</strong></p>
<h3>Docker Compose</h3>
<p><code>deploy/compose.prod.yaml</code>은 만들어진 Image를 EC2에서 어떻게 실행할지 정의합니다.</p>
<p>Frontend 포트는 다음과 같이 연결되어 있습니다.</p>
<pre><code>EC2 127.0.0.1:3000
        ↓
Frontend Container :80
</code></pre>
<p>Backend는 EC2에 직접 포트를 공개하지 않고 Docker 내부 네트워크에서만 접근합니다.</p>
<pre><code>Frontend Container
→ backend:8080
</code></pre>
<hr>
<h2>4. 자동 배포 흐름</h2>
<p>현재 GitHub Actions는 사용하지 않고 AWS의 CodePipeline, CodeBuild, CodeDeploy를 사용합니다.</p>
<h3>배포 Trigger</h3>
<p><code>main</code> 브랜치에 변경이 생기면 CodePipeline Source 단계가 변경을 감지합니다.</p>
<pre><code>PR Merge
→ main 변경
→ CodePipeline 실행
</code></pre>
<p>따라서 운영 배포를 위해 EC2에 접속해 직접 <code>git pull</code>이나 <code>pnpm build</code>를 실행할 필요는 없습니다.</p>
<h3>CodeBuild</h3>
<p>CodeBuild에서는 Frontend와 Backend Docker Image를 생성합니다.</p>
<pre><code>frontend/Dockerfile
→ Frontend Image

backend/Dockerfile
→ Backend Image
</code></pre>
<p>운영 EC2가 ARM64 환경이므로 최종 Image도 <code>linux/arm64</code>로 생성합니다.</p>
<p>생성된 Image는 현재 ECR에 Push하지 않고 배포 Artifact로 전달합니다.</p>
<h3>CodeDeploy</h3>
<p>CodeDeploy는 CodeBuild에서 만들어진 Image를 EC2에 적용합니다.</p>
<p>EC2에서 다시 React나 Spring을 빌드하지 않습니다.</p>
<p>배포 단계는 다음과 같습니다.</p>
<pre><code>BeforeInstall
→ 서버 환경 확인

AfterInstall
→ Image 검증 및 docker load

ApplicationStart
→ Docker Compose로 Container 교체

ValidateService
→ Container 및 /health 확인
</code></pre>
<hr>
<h2>5. 프론트엔드 검증</h2>
<p>현재 프론트엔드에서는 다음 통합 검증 명령을 사용합니다.</p>
<pre><code>pnpm check
</code></pre>
<p><code>pnpm check</code>에는 다음 검사가 포함되어 있습니다.</p>
<ul>
<li>ESLint</li>
<li>Prettier</li>
<li>Type Check</li>
<li>Build</li>
</ul>
<p>배포 전 CodeBuild에서 <code>pnpm check</code>를 실행하도록 구성할 예정입니다.</p>
<p>최종 흐름은 다음과 같습니다.</p>
<pre><code>main 병합
↓
pnpm check
↓
검증 성공
↓
Docker Image 생성
↓
CodeDeploy
↓
EC2 배포
</code></pre>
<p><code>pnpm check</code>가 실패하면 이후 Image 생성과 운영 배포가 진행되지 않도록 구성합니다.</p>
<hr>
<h2>6. 주요 설정 파일</h2>

파일 | 역할
-- | --
frontend/Dockerfile | Frontend Docker Image 생성
buildspec.yml | CodeBuild에서 수행할 작업 정의
appspec.yml | CodeDeploy Lifecycle 정의
deploy/compose.prod.yaml | EC2 Container 실행 설정
deploy/scripts/* | Image Load, Container 교체, Healthcheck
Host Nginx 설정 | HTTPS 및 Frontend Container Proxy
Frontend Nginx 설정 | React 서빙 및 Backend Proxy


<p>이 문서를 기준으로 특정 담당자가 없어도 팀원이 <strong>배포 구조를 파악하고, 실패 지점을 찾고, 필요한 설정을 수정할 수 있는 상태</strong>를 유지하는 것을 목표로 합니다.</p>
<!-- notionvc: f05b19e1-323a-4200-b7dc-fdeb6e6cfd0a -->