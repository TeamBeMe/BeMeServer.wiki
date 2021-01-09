# 최근 아이디 검색 기록 삭제
```
  DELETE /users/search/:searchedId
```
<img width="198" alt="스크린샷 2021-01-07 오후 11 32 18" src="https://user-images.githubusercontent.com/59338503/103904459-a43ab600-5140-11eb-940a-316fc802a5de.png" style="zoom:120%;" >

## Request Header 

| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path

|   name   | type |       description       | required |
| :------: | :--: | :---------------------: | :------: |
| searchedId | Int  | 삭제하고자 하는 최근 기록의 사용자 id |    O     |



## Response

|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "최근 검색 기록 삭제 완료"
}
```