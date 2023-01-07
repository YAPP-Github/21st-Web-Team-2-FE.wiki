## 1. 일반적인 유형
```js
{
  "code" : "SUCCESS",
  "message" : "성공",
  "data" : [] | {}
  }
}
```

## 2. 에러난 유형
```js
{
  "code" : "4000",
  "message" : "존재하지 않는 리소스 요청입니다."
}
```

## 3. 페이지네이션 유형
```js
{
  "code" : "SUCCESS",
  "message" : "성공",
  "data" : [],
  "hasNext" : true,
  "offsetId" : 21
}
```