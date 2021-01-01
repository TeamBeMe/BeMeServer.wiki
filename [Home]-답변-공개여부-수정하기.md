# 답변 공개여부 수정하기

```
    PUT /home/public
```

## Request Header 

| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Body

|    name     | type |            description             | required |
| :---------: | :--: | :--------------------------------: | :------: |
|  answer_id  | Int  | 공개여부 수정하고자 하는 답변의 id |    O     |
| public_flag | Int  |  공개여부 flag (공개-1, 비공개-0)  |    O     |

### Sample


```js
{
    "answer_id" : 2,
    "public_flag": 1
}
```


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
    "message": "공개여부 수정 성공"
}
```