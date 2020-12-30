# baseURL
 15.164.67.58:3002


# REST API

## 회원가입, 로그인 (예시)

|url | method | 기능 |
|:---:|:---:|:---:|
|/user/signup| GET | [회원가입](https://github.com/TeamBeMe/BeMeServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-(%EC%98%88%EC%8B%9C)) |
|/user/signin| GET | [로그인]() |


# 에러코드
Integer 코드(code) 와 String 메세지(msg) 로 구성

예시 : 
```
{
    "code" : 401,
    "msg" : "유효하지 않은 토큰입니다"
}
```

## 공통
|code | 설명 | HTTP 상태 코드 |
|:---:|:---:|:---:|
|-1|서버내부에서 처리 중에 에러|400|
|-2|필수인자가 포함되지 않은 경우| 400|