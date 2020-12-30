
# baseURL : 15.164.67.58:3000


# API LIST

## 홈

|url | method | 기능 |
|:---:|:---:|:---:|
|/home/public| PUT | [공개 여부 수정](https://github.com/TeamBeMe/BeMeServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-(%EC%98%88%EC%8B%9C)) |
|/home/:page| GET | [답변 정보 가져오기]() |

## 답변

|url | method | 기능 |
|:---:|:---:|:---:|
|/answers| POST | [답변 등록하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BAnswer%5D-%EB%8B%B5%EB%B3%80-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0) |
|/answers| PUT | [답변 수정하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BAnswer%5D-%EB%8B%B5%EB%B3%80-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0) |

## 탐색

|url | method | 기능 |
|:---:|:---:|:---:|
|/home/public| PUT | [공개 여부 수정](https://github.com/TeamBeMe/BeMeServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-(%EC%98%88%EC%8B%9C)) |
|/home/:page| GET | [답변 정보 가져오기]() |

## 댓글

|url | method | 기능 |
|:---:|:---:|:---:|
|/home/public| PUT | [공개 여부 수정](https://github.com/TeamBeMe/BeMeServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-(%EC%98%88%EC%8B%9C)) |
|/home/:page| GET | [답변 정보 가져오기]() |

## 팔로잉

|url | method | 기능 |
|:---:|:---:|:---:|
|/home/public| PUT | [공개 여부 수정](https://github.com/TeamBeMe/BeMeServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-(%EC%98%88%EC%8B%9C)) |
|/home/:page| GET | [답변 정보 가져오기]() |



# 에러코드
Integer 코드(statusCode) 와 String 메세지(responseMessage) 로 구성

예시 : 
```
{
    "status" : 401,
    "success" : false
    "message": "유효하지 않은 토큰입니다"
}
```

## 공통
|status | message | 설명 |
|:---:|:---:|:---:|
|400| 필요한 값이 없습니다 | 필수 파라미터가 없을 때 |
|400| 파라미터 값이 잘못 되었습니다 | 파라미터가 존재하지만 잘못 전달했을 떄 |
|401| 토큰 값이 없습니다 | header 에 토큰 값이 존재하지 않을 때 |
|401| 토큰 값이 만료되었습니다 | 토큰 값의 기한이 만료되었을 때 |

## 회원가입
|status | message | 설명 |
|:---:|:---:|:---:|
|400| 존재하는 {parameter} 입니다 | {parameter} 가 이미 db에 존재할 때|

## 로그인
|status | message | 설명 |
|:---:|:---:|:---:|
|400| 존재하지 않는 유저 id 입니다 | |
|400| 비밀번호가 일치하지 않습니다 ||

## 답변
|status | message | 설명 |
|:---:|:---:|:---:|
|400| 존재하지 않는 유저 id 입니다 | |