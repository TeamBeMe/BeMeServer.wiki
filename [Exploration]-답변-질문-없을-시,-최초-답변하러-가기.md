# 최초 답변하러 가기
```
    GET /exploration/answer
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
|data | Answer |  |


### Answer
|name | type | description |
|:---:|:---:|:--:|
|id | Int | Answer의 id|
|created_at | String |질문 생성 날짜|
|Question.id | Int |Question의 id|
|Question.title | String |질문 제목|


### Sample1 (아직 답변 안한 질문이 한개일 때, 그 질문을 답변하러 가기)
```javascript
{
    "status": 200,
    "success": true,
    "message": "답변해야 할 질문 가져오기 성공",
    "data": {
        "id": 104,
        "created_at": "2021-01-09T08:25:29.000Z",
        "Question.id": 2,
        "Question.title": "요즘 나를 웃게 만든 사람은 누구인가요?"
    }
}
```


### Sample2 (아직 답변 안한 질문이 두개 이상일 땐, 오늘의 질문을 답변하러 가기)
```javascript
{
    "status": 200,
    "success": true,
    "message": "답변해야 할 오늘 질문 가져오기 성공",
    "data": {
        "id": 103,
        "created_at": "2021-01-08T20:50:42.000Z",
        "Question.id": 1,
        "Question.title": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
        "is_today": true
    }
}
```