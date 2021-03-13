# baseURL : 15.164.67.58:3000


# API LIST

## 유저관리

|      url      | method |                             기능                             |
| :-----------: | :----: | :----------------------------------------------------------: |
| /users/signup |  POST  | [회원가입](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) |
| /users/signin |  POST  | [로그인](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8) |
| /users | GET | [닉네임 중복 검사](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-%EB%8B%89%EB%84%A4%EC%9E%84-%EC%A4%91%EB%B3%B5-%EA%B2%80%EC%82%AC) |
| /users/fb-token | POST | [파이어베이스 토큰 등록](https://github.com/TeamBeMe/BeMeServer/wiki/%5BPush-Alarm%5D-%EC%9C%A0%EC%A0%80-%ED%8C%8C%EC%9D%B4%EC%96%B4%EB%B2%A0%EC%9D%B4%EC%8A%A4-%ED%86%A0%ED%81%B0-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0)|



## 홈 

| url             | method | 기능                                                         |
| --------------- | ------ | ------------------------------------------------------------ |
| /home/public    | PUT    | [공개 여부 수정](https://github.com/TeamBeMe/BeMeServer/wiki/%5BHome%5D-답변-공개여부-수정하기) |
| /home/all/:page | GET    | [답변 정보 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BHome%5D-답변-정보-가져오기) |
| /home           | GET    | [새로운 질문 더 받기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BHome%5D-새로운-질문-더-받기) |
| /home/:answerId | GET    | [질문 변경하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BHome%5D-질문-변경하기) |
| /home/:answerId | DELETE | [답변 삭제하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BHome%5D-답변-삭제하기) |



## 답변

|            url             | method |                             기능                             |
| :------------------------: | :----: | :----------------------------------------------------------: |
|          /answers          |  POST  | [답변 등록하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BAnswer%5D-%EB%8B%B5%EB%B3%80-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0) |
|          /answers          |  PUT   | [답변 수정하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BAnswer%5D-%EB%8B%B5%EB%B3%80-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0) |
| /answers/detail/:answer_id |  GET   | [답변 상세 페이지 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BAnswer%5D-%EC%83%81%EC%84%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-%EB%B3%B4%EA%B8%B0) |



## 탐색

| url                          | method | 기능                                                         |
| ---------------------------- | ------ | ------------------------------------------------------------ |
| /exploration/?page&category&sorting  | GET    | [다른글 둘러보기 (인기/최신)](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-다른글-둘러보기-(인기-최신)) |
| /exploration/:questionId?page&sorting    | GET    | [한 질문에 대한 답변 모아보기 (인기/최신)](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-한-질문에-대한-답변-모아보기-(인기-최신)) |
| /exploration/another                 | GET    | [''나와 다른 생각들'' 답변 7개 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-'나와-다른-생각들'-7개-가져오기) |
| /exploration/:answerId | PUT   | [답변 스크랩하기 / 스크랩 취소하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-스크랩하기---스크랩-취소하기) |
| /exploration/category | GET   | [카테고리 리스트 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-카테고리-가져오기) |
| /exploration/answer | GET   | [최초 답변하러 가기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-답변-질문-없을-시,-최초-답변하러-가기) |

### 탐색탭 Sorting 삭제 및 page_len 삭제 API (다른글 둘러보기 & 한 질문에 대한 답변 모아보기)

| url                                       | method | 기능                                                         |
| ----------------------------------------- | ------ | ------------------------------------------------------------ |
| /exploration/all/?page&category           | GET    | [다른글 둘러보기 (new)](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-다른글-둘러보기-(흥미%5Bx%5D,-page_len%5Bx%5D)) |
| /exploration/all/:questionId?page&sorting | GET    | [한 질문에 대한 답변 모아보기 (new)](https://github.com/TeamBeMe/BeMeServer/wiki/%5BExploration%5D-한-질문에-대한-답변-모아보기-(흥미%5Bx%5D,-page_len%5Bx%5D)) |



## 댓글

|              url              | method |                             기능                             |
| :---------------------------: | :----: | :----------------------------------------------------------: |
|       /answers/comments       |  POST  | [댓글 등록하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BComment%5D-%EB%8C%93%EA%B8%80-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0) |
|       /answers/comments       |  PUT   | [댓글 수정하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BComment%5D-%EB%8C%93%EA%B8%80-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0) |
| /answers/comments/:comment_id | DELETE | [댓글 삭제하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BComment%5D-%EB%8C%93%EA%B8%80-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0) |



## 팔로잉

| url                           | method | 기능                                                         |
| ----------------------------- | ------ | ------------------------------------------------------------ |
| /follow                       | GET    | [팔로워, 팔로이 리스트 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BFollow%5D-%ED%8C%94%EB%A1%9C%EC%9B%8C,-%ED%8C%94%EB%A1%9C%EC%9D%B4-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0) |
| /follow                       | PUT    | [팔로잉하기, 팔로잉 취소하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BFollow%5D-%ED%8C%94%EB%A1%9C%EC%9A%B0%ED%95%98%EA%B8%B0--%ED%8C%94%EB%A1%9C%EC%9A%B0-%EC%B7%A8%EC%86%8C%ED%95%98%EA%B8%B0) |
| /follow/answers?category&page | GET    | [팔로이, 팔로워 공개 답변 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BFollow%5D-%ED%8C%94%EB%A1%9C%EC%9D%B4-%ED%8C%94%EB%A1%9C%EC%9B%8C-%EA%B3%B5%EA%B0%9C-%EB%8B%B5%EB%B3%80-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0) |
| /follow/:user_id              | DELETE | [팔로워 삭제하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BFollow%5D-팔로워-삭제하기) |
|/answers/question | POST | [답변 생성하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BFollow%5D-%EB%8B%B5%EB%B3%80-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0) |



## 아이디 검색

| url                    | method | 기능                                                         |
| ---------------------- | ------ | ------------------------------------------------------------ |
| /users/search?query&range    | GET    | [아이디 검색하기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-아이디-검색) |
| /users/search/history  |    GET    | [최근 아이디 검색 기록 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-최근-아이디-검색-기록-가져오기) |
| /users/search/:searchId | DELETE    | [최근 아이디 검색 기록 삭제](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-최근-아이디-검색-기록-삭제) |



## 알림

| url               | method | 기능                                                         |
| ----------------- | ------ | ------------------------------------------------------------ |
| /users/activities | GET    | [최근 활동 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BUser%5D-%EC%B5%9C%EA%B7%BC-%ED%99%9C%EB%8F%99-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0) |



## 마이페이지

|                          url                           | method |                             기능                             |
| :----------------------------------------------------: | :----: | :----------------------------------------------------------: |
|               /profiles/answers/:user_id               |  GET   | [타인이 쓴 글 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BProfile%5D-%ED%83%80%EC%9D%B8%EC%9D%B4-%EC%93%B4-%EA%B8%80-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0) |
|                   /profiles/:user_id                    |  GET   |                   [타인 프로필 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BProfile%5D-%ED%83%80%EC%9D%B8-%ED%94%84%EB%A1%9C%ED%95%84-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)                   |
| /profiles/answers?public=String&category=Int&page=Int&query=String |  GET   |              [마이페이지 내가 쓴 글 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BProfile%5D-%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-%EB%82%B4%EA%B0%80-%EC%93%B4-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)              |
| /profiles |  GET   | [마이페이지 프로필 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BProfile%5D-마이페이지-프로필-가져오기) |
|/profiles/scraps?public=String&category=Int&page=Int&query=String       |  GET   | [마이페이지 스크랩 가져오기](https://github.com/TeamBeMe/BeMeServer/wiki/%5BProfile%5D-마이페이지-스크랩-가져오기) |
|      /profiles    |  PUT   | [프로필 사진 변경](https://github.com/TeamBeMe/BeMeServer/wiki/%5BProfile%5D-프로필-사진-변경하기) |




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

| status |            message            |                  설명                  |
| :----: | :---------------------------: | :------------------------------------: |
|  400   |     필요한 값이 없습니다      |        필수 파라미터가 없을 때         |
|  400   | 파라미터 값이 잘못 되었습니다 | 파라미터가 존재하지만 잘못 전달했을 떄 |
|  401   |      토큰 값이 없습니다       |  header 에 토큰 값이 존재하지 않을 때  |
|  401   |   토큰 값이 만료되었습니다    |     토큰 값의 기한이 만료되었을 때     |

## 회원가입

| status |           message           |                설명                |
| :----: | :-------------------------: | :--------------------------------: |
|  400   | 존재하는 {parameter} 입니다 | {parameter} 가 이미 db에 존재할 때 |

## 로그인

| status |           message            |                   설명                   |
| :----: | :--------------------------: | :--------------------------------------: |
|  400   |   존재하지 않는 유저입니다   | nickname에 해당하는 유저가 존재하지 않음 |
|  400   | 비밀번호가 일치하지 않습니다 |                                          |

## 답변

| status |            message             |           설명           |
| :----: | :----------------------------: | :----------------------: |
|  400   |  존재하지 않는 유저 id 입니다  |                          |
|  400   | 이미 답변이 등록된 질문입니다  |                          |
|  400   | 존재하지 않는 답변 id 값입니다 | 존재하지 않는 답변 id 값 (해당 유저가 수정/등록 불가능한 답변일 경우에도)|
| 400 | 해당 유저에게 권한이 없습니다 | 다른 사람의 unpublic 답변에 접근하려고 할 때 |

## 댓글

| status |            message             |                             설명                             |
| :----: | :----------------------------: | :----------------------------------------------------------: |
|  400   |    잘못된 parent_id 입니다     | parent_id 에 해당하는 댓글이 존재하지 않거나, parent 가 아닌 댓글을 지정하고 있을 때 |
|  400   | 존재하지 않는 답변 id 값입니다 |                                                              |
|  400   | 해당 유저에게 권한이 없습니다  |            자신의 댓글이 아닌 댓글을 수정할 때, 대댓글을 달 권한이 없을 때            |
|  400   | 존재하지 않는 댓글 id 입니다.  |                                                              |

## 팔로잉

| status |             message              |                       설명                       |
| :----: | :------------------------------: | :----------------------------------------------: |
|  400   |   존재하지않는 유저 id 입니다.   |                                                  |
|  400   | 자기 자신은 팔로우할 수 없습니다 | 팔로잉하려는 id 로 자기 자신의 id 를 보내왔을 때 |
|  400   |     이미 팔로우한 유저입니다     |                                                  |
|  400   |        팔로워가 아닙니다         |      팔로워가 아닌 사람을 팔로우 삭제 할 때      |

## 마이페이지

| status |                message                 |                 설명                  |
| :----: | :------------------------------------: | :-----------------------------------: |
|  200   | 유저가 작성한 답변이 존재하지 않습니다 | 유저가 작성한 답변이 존재하지 않을 때 |



# 전체 API 로직 구현 진척도

4,5순위는 앱잼 후

<img width="1426" alt="스크린샷 2021-01-05 오후 3 58 19" src="https://user-images.githubusercontent.com/59338503/103618212-ea421f00-4f72-11eb-8cc7-4636ff7f7e4c.png">

<img width="1426" alt="스크린샷 2021-01-05 오후 4 00 00" src="https://user-images.githubusercontent.com/59338503/103618216-eb734c00-4f72-11eb-9a14-9861f375d84c.png">

<img width="1426" alt="스크린샷 2021-01-05 오후 4 00 13" src="https://user-images.githubusercontent.com/59338503/103618247-f75f0e00-4f72-11eb-8ba5-0406995128d2.png">

