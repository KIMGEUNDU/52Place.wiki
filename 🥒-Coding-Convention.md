**🥒 52는 10이조의 자바스크립트 프로젝트 코딩 컨벤션입니다.**

## 1. 코딩 컨벤션
```
📕 코딩 컨벤션은 읽고, 관리하기 쉬운 코드를 작성하기 위한 일종의 코딩 스타일 규약(하나의 작성 표준)이다. 
```
- 정해진 규칙이 있기 때문에 명칭이나 구조를 빠르고 정확하게 정할 수 있다.
- 통일된 규약이 있기 때문에 모든 사람들이 코드를 이해하기 쉽고 편리하다.
- 유지보수 비용을 줄일 수 있다.
- 동일한 규칙성으로 가독성이 좋다.
<br><br>

## 2. eslintrc.js , prettier
- **eslintrc**
```javascript
module.exports = {
 env: {
  browser: true, //브라우저 환경에서 작동할지 여부를 설정
  es2021: true, //ECMAScript 2021 표준을 지원할지 여부를 설정
  node: true, //Node 환경에서 작동할지 여부를 설정한다.
 },
 extends: 'eslint:recommended', //ESLint의 권장 규칙을 사용하도록 설정
 overrides: [
  {
   env: {
   node: true, //Node.js 환경에서 이 설정을 사용
  },
   files: ['.eslintrc.{js,cjs}'], //.eslintrc.js 또는 .eslintrc.cjs 파일에 대해서만 이 설정을 적용
   parserOptions: {
   sourceType: 'script', //해당 파일이 스크립트 파일임을 나타냄
   },
  },
 ],
 parserOptions: {
  ecmaVersion: 'latest', //최신 ECMAScript 버전을 지원한다고 설정
  sourceType: 'module', //모듈 형식으로 작성된 코드를 사용한다고 설정
 },
 rules: {
  'no-unused-vars': 'warn', //사용하지 않은 변수에 대해 경고 표시
  'no-var': 'error', //변수 varA 사용시 에러 표시
  quotes: ['error', 'single'], //single quote만 사용하도록 강제
 },
};
```

- **prettier**
```javascript
module.exports = {
 plugins: ['prettier-plugin-tailwindcss'], //Tailwind CSS와 같은 플러그인을 Prettier와 함께 사용하도록 설정

 arrowParens: 'always', // 화살표 함수 식 매개변수 () 생략 여부 (ex: (a) => a)

 // html
 htmlWhitespaceSensitivity: 'css',
 bracketSameLine: false, //inline 요소 사이의 공백 제거

 bracketSpacing: true, // 객체 표기 괄호 사이 공백 추가 여부

 printWidth: 100, // 줄 길이가 100글자 넘어가면 자동 개행

 proseWrap: 'preserve', // 산문의 줄바꿈을 원본 텍스트와 동일하게 보존

 quoteProps: 'as-needed', // 객체 속성 key 값에 인용 부호 항상 사용

 semi: true, // 세미콜론(;) 사용 여부

 singleQuote: true, // 문자열일 때 싱글 인용 부호만 사용

 tabWidth: 2, // 탭 너비 2로 설정

 useTabs: true, // 탭 사용

 trailingComma: 'es5', // 객체 마지막 속성 선언 뒷 부분에 콤마 추가
};
```

## 3. Package.json 설정
- `npm`과 `npx`를 설치한다.
```javascript
{
  "name": "javascript_project",
  "version": "1.0.0",
  "description": "멋쟁이 사자처럼 자바스크립트 프로젝트",
  "main": "main.js",
  "scripts": {
    "serve:frontend": "live-server client --host=localhost --port=5500 --no-browser",
    "serve:backend": "json-server ./server/db/data.json",
    "tailwind": "tailwindcss -i ./client/css/tailwind.css -o ./client/css/main.css --watch",
    "start": "run-p serve:* tailwind"
  },
  "keywords": [
    "html",
    "css",
    "javascript",
    "시맨틱 마크업",
    "웹표준",
    "함수형 프로그래밍",
    "오이플레이스",
    "핫플레이스",
    "자바스크립트 프로젝트"
  ],
  "author": "프로젝트12조 - 52는10이조",
  "license": "ISC",
  "devDependencies": {
    "json-server": "^0.17.3",
    "live-server": "^1.2.2",
    "npm-run-all": "^4.1.5",
    "postcss-import": "^15.1.0",
    "prettier": "^3.0.0",
    "prettier-plugin-tailwindcss": "^0.4.1",
    "tailwindcss": "^3.3.3"
  },
  "dependencies": {
    "eslint": "^8.46.0"
  }
}
```

## 4. 네이밍 규칙
**4.1 html 은 BEM Pattern**
[🔗참고](https://github.com/ssafy-tech-concert/ssafy-tech-concert/blob/master/Front-end/BEM.md#3)
- 앞부분은 camelCase 가능, 뒷부분은 소문자로 작성
```html
/* 잘못된 예시 */
img
a__nav

/* 올바른 예시 */
.bookMark__img, 
.photo
.photo__img
.photo__figcaption
```

**4.2 tailwind 는 camelCase**
```css
profileBg: '#243826'
contentSecondary: '6B6B6B'

.reviewImg {
	@apply absolute right-0 top-0 h-36 w-[140px] rounded-xl;
}
```

**4.3 Javascript 함수명은 camelCase**
- 함수명이 길어지더라도 명시적으로 작성하기
- event함수의 이름은 handle로 시작하기
- gettter 역할의 이름은 get으로 시작, setter 역할의 이름은 set으로 시작
- boolean 확인 역할의 이름은 checked 들어가기
```css
function handlebookMarkChecked() {}
function handlesort() {}
```

## 5. 변수명 규칙
- 명시적으로 변수명만 보고도 역할과 목적을 알 수있게 작성
- 상수는 `const` , 변수는 `let`
- `var` 사용금지
- 헷갈릴시 의논해서 사용하기
```js
const newDateBtn
const newDateText
let newDateChecked
```

## 6. 파일 경로
```bash
├── 📂pages
│   └── 📄index.html
├── 📂assets
│   ├── 📁favicon
│   ├── 📁icons
│   └── 📁images
└── 📂js
    ├── 📁common
    └── 📄main.js
``` 
✔ pages - 메인 페이지를 제외한 나머지 페이지들<br>
✔ favicon - 파비콘 이미지<br>
✔ icons - 피그마에서 가져온 icon 이미지<br>
✔ images - 리뷰사진, 블로그사진 등 이미지<br>
✔ common - 메인페이지를 제외한 나머지 페이지들에 대한 js 파일<br>

- 이미지 이름은 전부 다 소문자로 적기
- `active` 이미지는 어떤 `active` 이미지인지 명시하기 `ex) photoactive==true`
- 특정 이미지를 제외한 나머지는 `.png`로 확장자 맞추기

## 7. 줄임말 허용 범위
- `btn`, `img`, `nav`, `bg`는 줄임말 허용
- `list`는 명시적으로 작성

## 8. 줄바꿈 설정
- 같은 분류끼리 묶어서 줄바꿈 하기
```js
function userData(){
 const user1 = '123'
 const user2 = '456'

 let pas = '123'
 let pas = '123'

 if(user === '123'){
   console.log(user)
 }
}
```

## 9. 그 외 규칙
**9.1 HTML**
- `img` 태그의 `alt`(대체텍스트) 필수 작성
- 문법검사 필수
- 웹 접근성 준수하기

**9.2 css**
- 5가지 이상의 `tailwind class`명 추가시 `apply` 활용
- 단위는 `px` 사용
- 소수점없이 정수값으로 사용
- font-family는 Pretendard 사용
```css
body {
 font-family:
  Pretendard,
  -apple-system,
  BlinkMacSystemFont,
  system-ui,
  Roboto,
  'Helvetica Neue',
  'Segoe UI',
  'Apple SD Gothic Neo',
  'Noto Sans KR',
  'Malgun Gothic',
  'Apple Color Emoji',
  'Segoe UI Emoji',
  'Segoe UI Symbol',
  sans-serif;
}
```

**9.3 JavaScript**
- 동등연산자(==) 대신 일치연산자(===) 사용

**9.4 기타사항**
- 개인 주석 `//` , 의논이 필요한 경우의 주석 `/**/`