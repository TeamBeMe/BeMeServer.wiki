# 최근 아이디 검색 기록 가져오기 (전체)

```
    GET /users/search/history
```
<img width="198" alt="스크린샷 2021-01-07 오후 11 32 18" src="https://user-images.githubusercontent.com/59338503/103904459-a43ab600-5140-11eb-940a-316fc802a5de.png" style="zoom:120%;"  >

## Request Header 
| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |



## Response

|  name   |     type     | description |
| :-----: | :----------: | :---------: |
| status  |     Int      |             |
| success |   Boolean    |             |
| message |    String    |             |
|  data   | RecentSearch |             |



### RecentSearch

|     name      |  type   |                  description                  |
| :-----------: | :-----: | :-------------------------------------------: |
|      id       |   Int   |                 최근 검색 id                  |
|   nickname    | string  |            검색 기록 사용자 닉네임            |
|  profile_img  |  file   |      검색 기록 사용자들의 프로필 이미지       |
|  is_followee  | Boolean |        검색 기록 사용자들 팔로잉 여부         |



### Sample

```javascript

```