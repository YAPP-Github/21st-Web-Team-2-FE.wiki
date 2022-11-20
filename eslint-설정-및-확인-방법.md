## ESLint 확인

## eslint 설정 속성
```js
{
  "parser": "@typescript-eslint/parser", // 타입스크립트 parser
  "extends": [
    "eslint:recommended", // eslint 등록
    "next/core-web-vitals", // next strict lint 등록
    "plugin:@typescript-eslint/recommended", // typescript eslint
    "plugin:prettier/recommended" // prettier 와 eslint 적용 ()
  ],
  "env": {
    "browser": true,
    "es2021": true,
    "node": true
  },
  "parserOptions": {
    "ecmaVersion": 12,
    "sourceType": "module"
  },
  "plugins": ["@typescript-eslint"],
  "ignorePatterns": ["dist/", "node_modules/"],
  "rules": {}
}
```
- "plugin:prettier/recommended" 을 적용하기 위해 `eslint-config-prettier`, `eslint-plugin-prettier` 설치 필요
  - `eslint-config-prettier` :  prettier 의 설정 중 eslint 의 설정과 충돌이 나는 설정들을 비활성화 해주는 라이브러리
  - `eslint-plugin-prettier` :  Prettier의 규칙을 eslint에 적용시킬 수 있게끔 해주는 plugin

## 참고 
- https://nextjs.org/docs/basic-features/eslint (nextjs eslint docs)
- https://velog.io/@njh7799/Eslint-Prettier-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95 (plugin:prettier 참고)
