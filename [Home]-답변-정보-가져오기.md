# 답변 정보 가져오기
```
    GET /home/all/:page
```
<img width="203" alt="스크린샷 2021-01-05 오후 10 47 51" src="https://user-images.githubusercontent.com/59338503/103667933-e1c10700-4fb9-11eb-88c1-c35110000e3e.png">



## Request Header 
| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path
| name | type |          description          | required |
| :--: | :--: | :---------------------------: | :------: |
| page | Int  | 페이징 해야하는 페이지 int 값 |    O     |


## Response
|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |
|  data   | Answer  |  페이징 된 답변 내용  |


### Answer

|    name     |  type  |           description           |
| :---------: | :----: | :-----------------------------: |
|     id      |  Int   |            답변의 id            |
| answer_idx  |  Int   | 카테고리에 대한 몇번째 질문인지 |
|   content   | String |            답변 내용            |
|   public_falg   | Boolean |            공개 여부            |
|   comment_blocked_flag   | Boolean |        댓글 막기 여부      |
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

```javascript
{
    "status": 200,
    "success": true,
    "message": "답변 불러오기 성공",
    "data": [
        {
            "id": 87,
            "answer_idx": null,
            "content": null,
            "public_flag": 0,
            "comment_blocked_flag": null,
            "created_at": "2021-01-07T06:37:37.000Z",
            "answer_date": null,
            "Question.id": 21,
            "Question.title": "산타가 있다면 크리스마스에 받고 싶은 선물은 무엇인가요?",
            "Question.Category.id": 4,
            "Question.Category.name": "가치관",
            "is_today": true
        },
        {
            "id": 86,
            "answer_idx": null,
            "content": null,
            "public_flag": 0,
            "comment_blocked_flag": null,
            "created_at": "2021-01-07T06:36:31.000Z",
            "answer_date": null,
            "Question.id": 20,
            "Question.title": "오늘 들었던 말 중 기억에 남는 것은 무엇인가요?",
            "Question.Category.id": 1,
            "Question.Category.name": "일상",
            "is_today": true
        },
        {
            "id": 84,
            "answer_idx": null,
            "content": "d",
            "public_flag": 0,
            "comment_blocked_flag": null,
            "created_at": "2021-01-05T13:33:26.000Z",
            "answer_date": null,
            "Question.id": 13,
            "Question.title": "오늘 나를 웃게 한 사람은 누구인가요?",
            "Question.Category.id": 1,
            "Question.Category.name": "일상",
            "is_today": false
        },
        {
            "id": 80,
            "answer_idx": null,
            "content": "d",
            "public_flag": 0,
            "comment_blocked_flag": null,
            "created_at": "2021-01-02T12:33:19.000Z",
            "answer_date": null,
            "Question.id": 23,
            "Question.title": "나는 내 주변에 어떤 영향력을 끼치고 있나요?",
            "Question.Category.id": 1,
            "Question.Category.name": "일상",
            "is_today": false
        },
        {
            "id": 79,
            "answer_idx": null,
            "content": "d",
            "public_flag": 0,
            "comment_blocked_flag": null,
            "created_at": "2021-01-02T12:33:17.000Z",
            "answer_date": null,
            "Question.id": 9,
            "Question.title": "올해 1월과 가장 달라진 점은 무엇인가요?",
            "Question.Category.id": 3,
            "Question.Category.name": "이야기",
            "is_today": false
        }
    ]
}
```

### Sample (fail - 더 이상 페이지가 없을 때)

```javascript
{
    "status": 400,
    "success": false,
    "message": "더이상 페이지가 없습니다"
}
```