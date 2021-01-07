# 스크랩하기 / 스크랩 취소하기

```
    PUT /exploration/scrap/:andwerId
```

<img width="190" alt="스크린샷 2021-01-07 오후 10 35 47" src="https://user-images.githubusercontent.com/59338503/103898726-b7498800-5138-11eb-9952-a3e4e5a4c0bd.png" style="zoom:150%;" >

## Request Header 

| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path

|   name    | type |       description        | required |
| :-------: | :--: | :----------------------: | :------: |
| answer_id | Int  | 스크랩하려는 answer의 id |    O     |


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
    "message": "스크랩 성공"
}
```

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "스크랩 취소 성공"
}
```