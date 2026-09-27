# Webpack 기반의 React & TypeScript 개발 환경 세팅

---

# 배운점

https://frontend-fundamentals.com/bundling/

토스의 번들링 Fundamental을 보고 학습한 내용입니다.

# 번들링이란?

JS, CSS, 이미지 같은 웹 개발에 필요한 리소스 파일들을 1개의 파일 또는 몇 개의 파일로 묶는 작업이다.

이렇게 묶인 파일을 번들이라고 부른다.

개발을 하다보면, 파일이 너무 많아진다.

이 파일 수만큼 네트워크 요청을 보내게 된다면 네트워크 비용이 커지고 이로인해 로딩 속도도 느려짐

파일을 하나로 묶으면 네트워크 요청을 한 번만 보내도 모든 파일을 받아올 수 있음

번들링의 목적을 정리하면 아래와 같다.

1. 네트워크 요청 수 감소
2. 캐싱 최적화 -> 묶인 파일 하나만 캐시하면 됨
3. 유지보수 및 배포 효율성 -> 개발할 때는 모듈화를 유지하고 배포할 때는 성능 최적화 가능

간단한 번들링 과정

```
├── index.js
├── utils.js
├── auth.js
└── dashboard.js
```

위 모듈들이 서로 의존하고 있음

번들러가 파일 관계를 분석해서 누가 누구한테 의존하고 있는지 의존성 그래프를 그린다 -> 의존성 순서에 맞춰서 하나의 파일로 묶는다

번들러는 아래와 같은 추가 최적화 작업도 진행해준다

1. 트리 셰이킹 (사용되지 않는 코드 제거)
2. 코드 스플리팅 (여러 개의 작은 번들로 나눈다)
3. 코드에서 공백, 주석을 없애서 크기를 줄인다

대표적인 번들러는 아래와 같다.

1. Webpack
2. Rollup
3. Vite
4. esbuild

우테코 프로젝트로는 번들러로 Webpack을 사용하라고 되어있으므로 Webpack을 사용한다.

> 그냥 받아들이는 것은 아니고, Vite에 익숙해져서 Vite가 어떤 것들을 수행해주고 있었는지 알아보는 좋은 학습 기회이므로 Webpack을 적극적으로 사용해보자
> 

---

## Webpack이 뭐지?

대표적인 번들러 중 하나이고, 안정성이 높아서 안정성을 중요하게 생각하는 기업에서는 아직 Webpack을 사용하고 있다.

기본적으로 JS와 JSON 파일만 이해할 수 있기 때문에 TS, css 같은 다양한 파일들을 처리하기 위해서는 loader라는 통역사 역할을 하는 도구를 추가로 설치해야한다.

### Loader란?

Webpack이 기본적으로 처리하지 못하는 파일을 **처리 가능한 형태로 변환하거나, 다른 변환 도구에 연결해주는 역할**을 한다.

예를 들어 TypeScript는 `babel-loader`를 통해 Babel에 전달된다.

```
.tsx
 ↓
babel-loader
 ↓
Babel
 ↓
JavaScript
 ↓
Webpack
```

설정은 이런 식이다.

```jsx
{
  test: /\.(ts|tsx)$/,
  use: "babel-loader",
}
```

즉,

> `.ts`, `.tsx` 파일은 `babel-loader`로 처리해줘.
> 

라는 의미다.

한 줄로 정리하면:

> **Loader는 Webpack이 다양한 파일 형식을 처리할 수 있도록 중간에서 변환하거나 연결해주는 도구다.**
> 

## 웹팩이 지원하는 3가지 모드

1. development: 디버깅이 쉬운 환경을 제공한다. 소스맵이 포함되고, 최소한의 압축(공백 제거, 변수명 단순화 등)만 적용된다
2. production: 파일 크기를 줄이는 데 집중한다. 트리 셰이킹같은 최적화가 자동으로 적용된다
3. none: 아무 최적화도 적용하지 않음, 설정을 전부 커스터마이징 해야함

config 파일에 모드를 설정하지 않으면 자동으로 production이 된다.

또한 모드가 설정되지 않았다고 경고문이 뜨게된다

```
mode: "development"
```

를 추가해서 개발모드로 설정하고 에러도 지울 수 있다

# 프로젝트에 TypeScript 적용하기

> 일단 내 프로젝트에서는 ts-loader가 아니라 Babel-loader를 사용할 것이라서 이 정보는 학습용
> 

`ts-loader`라는 로더가 ts 파일을 Webpack이 이해할 수 있는 js로 변환해준다.

### ts 개발 환경 설정하기

먼저 ts를 웹팩이 사용할 수 있도록 관련 패키지를 설치해주자

`npm install --save-dev typescript ts-loader`

### ts 설정 파일 만들기

웹팩 설정 파일이 있듯이 ts도 컴파일러에게 코드를 어떻게 처리할지 알려주는 설정 파일이 존재하는데 그게 `tsconfig.json`이다.

```json
{

"compilerOptions": {
"target": "es6", // 어떤 버전의 js로 변환할지 결정
"module": "esnext", // commonjs, es2015, es2020, esnext -> esnext는 최신 ESM 사용
"strict": true, // 엄격한 타입 체크를 킨다
"skipLibCheck": true // 라이브러리 파일의 타입 검사를 건너뛴다
},
"include": ["./**/*.ts"], // 컴파일러가 처리할 파일 지정 .**.*.ts로 지정하면 모든 ts 파일을 포함
"exclude": ["node_modules", "dist"] // 컴파일러가 무시할 파일을 지정한다.
}
```

!ts공부.jpeg

### 웹팩에 로더 설정 추가하기

아직 ts 자체 설정만 진행했기 때문에, webpack에게도 `.ts` 파일을 어떻게 처리할지 알려주어야 한다.

```agda

  module: {
    rules: [
      {
        test: /\.ts$/, // .ts 파일들은
        use: 'ts-loader', // ts-loader를 거쳐 처리돼요.
        exclude: /node_modules/ // 외부 모듈은 제외해요.
      }
    ]
  },
```

---

# React 적용하기

React에서는 jsx 문법을 사용하지만, 브라우저는 jsx를 이해하지 못하기 때문에, 이를 일반 js로 변환해야 한다.

일단 기존까지는 미션 진행할 때 React가 깔린채로 했지만 이번에는 그렇지 않아서 아래처럼 직접 설치를 해야한다.

```bash
npm install react react-dom
npm install --save-dev @types/react @types/react-dom
```

### tsconfig.json에 jsx 설정 추가하기

ts도 JSX를 모르기 때문에 아래와 같이 설정을 해야한다.

```json
{
  "compilerOptions": {
    // ... 기존 설정 유지
    "jsx": "react", // JSX를 React 문법으로 변환해요
    "esModuleInterop": true // React를 ESM으로 import할 수 있게 해줘요
  }
}
```

jsx : react -> jsx를 react문법으로 변환시켜준다.

jsx -> createElement(...) 이런 식으로

-> 이 방식대로 하면 `import React from 'react';`를 적어주어야 했음. 근데 요즘에는 jsx : react-jsx로 써서 따로 import 안 해줘도 된다.

esModuleInterop -> 이 옵션은 React를 esm으로 import할 수 있게 도와주는 옵션이다.

> 여기서 의문이 하나 들었다
> 

jsx를 createElement 같은 React 문법으로 왜 바꾸는거지?

이건 Babel같은 도구가 해주는 것이 아니던가?

-> 일단 tsc(ts 컴파일러)가 하는 일은 2가지 정도이다.

1. type 검사
2. ts 코드를 브라우저가 읽을 수 있는 js로 변환
이 2번 역할때문에 ts가 jsx도 처리할 수 있는 것이다

그리고 사실 JSX를 js로 변환하는 도구는 여러개이다.

- tsc
- Babel
- esbuild / swc
이 도구들 모두 jsx를 js로 변환할 수 있다.

그래서 JSX 변환을 ts한테 맡길 수도 있고, 다른 도구한테 맡길 수도 있다.

---

### Webpack에 Babel Loader 설정 추가하기

ts를 webpack에서 다뤄야할 때 ts-loader를 사용했던 것처럼

webpack이 react의 jsx를 이해해야 하기 때문에

Babel을 사용한다.

`npm install --save-dev @babel/core babel-loader @babel/preset-env @babel/preset-react @babel/preset-typescript`

babel/core: JS 코드를 변환해주는 도구

babel-loader: 웹팩에서 바벨을 사용할 수 있도록 연결

babel/preset-react: 바벨에게 jsx를 어떻게 변환할지 알려줌

babel/preset-typescript: 바벨에게 ts를 어떻게 변환할지 알려주는 설정

babel/preset-env: 최신 js 문법을 구버전 브라우저에서도 작동하게 변환해줌

바벨이 하는 일

- 화살표 함수 -> function 키워드가 붙은 함수
- class 문법 -> 프로토타입 기반 생성자 함수
- 템플릿 리터럴 -> 문자열을 + 기호로 이어붙여줌
- 구조분해 할당 -> 하나씩 값을 꺼내는 일반 변수
- JSX 문법 -> React.createElement() 함수 호출 코드

---

# 더 학습해야 할 점

- React + TS + Webpack에서 개발에 꼭 필요한 플러그인들
- 패키지 매니저 트레이드 오프, pnpm의 특징
- 다양한 loader들의 트레이드 오프

# 궁금한 점

- Vite가 나왔음에도 Webpack이 선호되는 이유가 안정성 하나 때문인가?
    - Vite는 안전성이 정말 떨어지나?