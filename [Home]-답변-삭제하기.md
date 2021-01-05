# 답변 삭제하기

```
    DELETE /home/:answer_id
```

<img width="231" alt="스크린샷 2021-01-06 오전 12 58 03" src="https://user-images.githubusercontent.com/59338503/103668272-4da36f80-4fba-11eb-96f8-569f3e092b43.png">

## Request Header 

| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Parameters

|   name    | type |       description       | required |
| :-------: | :--: | :---------------------: | :------: |
| answer_id | Int  | 삭제하고자 하는 답변 id |    O     |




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
    "message": "답변 삭제 성공"
}
```