
# 질문 변경하기
```
    GET /home/:answerId
```

<img width="272" alt="스크린샷 2021-01-05 오후 10 26 57" src="https://user-images.githubusercontent.com/59338503/103667951-e5ed2480-4fb9-11eb-867b-93dfaf3e0c02.png">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Path
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|answer의 id (id) | Int | 변경하고자 하는 답변 전 answer(질문)의 id | O |


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data|Answer|변경된 질문(question->answer)에 대한 모든 정보|

### Answer

|    name     |  type  |           description           |
| :---------: | :----: | :-----------------------------: |
|     id      |  Int   |            답변의 id            |
| answer_idx  |  Int   | 카테고리에 대한 몇번째 질문인지 |
|   content   | String |            답변 내용            |
| created_at  | String |        Answer 생성 시간         |
| answer_date | String |        Answer 답변 시간         |

### Question

| name  |  type  | description |
| :---: | :----: | :---------: |
|  id   |  Int   |  질문의 id  |
| title | String |  질문 제목  |

### Category

| name |  type  |    description     |
| :--: | :----: | :----------------: |
|  id  |  Int   |   카테고리의 id    |
| name | String | 카테고리 종류 name |

### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "질문 변경하기 성공",
    "data": {
        "id": 80,
        "answer_idx": null,
        "content": "d",
        "public_flag": 0,
        "comment_blocked_flag": null,
        "created_at": "2021-01-02T12:33:19.000Z",
        "answer_date": null,
        "Question.id": 24,
        "Question.title": "나는 마음이 답답할 때 어떻게 행동하나요?",
        "Question.Category.id": 1,
        "Question.Category.name": "일상",
        "is_today": false
    }
}
```

### Sample (fail - 더 이상 질문이 없을 때)
```javascript
{
    "status": 400,
    "success": false,
    "message": "새로운 질문이 없습니다"
}
```
