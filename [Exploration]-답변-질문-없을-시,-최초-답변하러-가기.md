# 최초 답변하러 가기
```
    GET /exploration/question
```


## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |




## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | Question |  |

### Question
|name | type | description |
|:---:|:---:|:--:|
|id | Int | 질문 id|
|title | String |질문 제목|



### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "카테고리 가져오기 성공",
    "data": 수정중

}
```