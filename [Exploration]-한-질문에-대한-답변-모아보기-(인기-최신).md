# 한 질문에 대한 답변 모아보기 (흥미/최신)

```
    GET /exploration/:questionId?page&sorting
```

<img width="226" alt="스크린샷 2021-01-07 오후 10 28 46" src="https://user-images.githubusercontent.com/59338503/103898067-b95f1700-5137-11eb-88ce-a34a13ba6099.png">



## Request Header 

| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path

|    name     | type |   description    | required |
| :---------: | :--: | :--------------: | :------: |
| question_id | Int  | 선택한 질문의 id |    o    |

## Request Query

|  name   |  type  |  description   | required |
| :-----: | :----: | :------------: | :------: |
|  page   |  Int   |  현재 페이지   |    o     |
| sorting | string | 흥미 또는 최신 |    o     |



## Response

|  name   |        type         |       description        |
| :-----: | :-----------------: | :----------------------: |
| status  |         Int         |                          |
| success |       Boolean       |                          |
| message |       String        |                          |
|  data   | {page_len, answers} | 페이지 총 수와, answer들 |

### Answers

|         name         |  type   |     description     |
| :------------------: | :-----: | :-----------------: |
|          id          |   Int   |      답변의 id      |
| comment_blocked_flag | boolean |  답변의 질문의 id   |
|       content        | String  |      답변 내용      |
|     public_flag      | boolean |      공개 여부      |
|     answer_date      |  string   |      답변 날짜      |
|      answer_idx      |   Int   |     답변 인덱스     |
|     question_id      |   Int   |       질문 id       |
|       user_id        |   Int   |      사용자 id      |
|      is_author       | boolean |  자신이 쓴 글인지   |
|     is_scrapped      | boolean |   스크랩한 글인지   |
|     user_profile     |  string   | 사용자 프로필 사진  |
|    user_nickname     | string  | 사용자 이름(닉네임) |
|       question       | string  |      질문 제목      |
|       category       | string  |    카테고리 이름    |
|     category_id      |   Int   |     카테고리 id     |
|     is_answered      | boolean |    답변된 글인지    |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "한 질문에 대한 답변 모아보기 성공",
    "data": {
        "page_len": 1,
        "answers": [
            {
                "id": 61,
                "comment_blocked_flag": false,
                "content": "가",
                "public_flag": false,
                "answer_date": null,
                "answer_idx": null,
                "question_id": 3,
                "user_id": 5,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "wlgus1",
                "question": "두려움을 극복해본 경험이 있나요? 어떤 상황이었나요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false
            },
            {
                "id": 68,
                "comment_blocked_flag": false,
                "content": "나",
                "public_flag": false,
                "answer_date": null,
                "answer_idx": null,
                "question_id": 3,
                "user_id": 6,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "wlgus2",
                "question": "두려움을 극복해본 경험이 있나요? 어떤 상황이었나요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false
            },
            ...
        ]
    }
}
```



