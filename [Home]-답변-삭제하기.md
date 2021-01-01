# 답변 삭제하기

```
    DELETE /home/:answer_id
```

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