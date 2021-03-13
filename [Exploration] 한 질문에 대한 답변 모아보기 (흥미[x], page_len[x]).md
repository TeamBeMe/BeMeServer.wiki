# 한 질문에 대한 답변 모아보기 (흥미 [x] & page_len [x])

```
    GET /exploration/all/:questionId?page
```

<img width="226" alt="스크린샷 2021-01-07 오후 10 28 46" src="https://user-images.githubusercontent.com/59338503/103898067-b95f1700-5137-11eb-88ce-a34a13ba6099.png">



## Request Header 

| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path

|    name     | type |   description    | required |
| :---------: | :--: | :--------------: | :------: |
| question_id | Int  | 선택한 질문의 id |    o     |

## Request Query

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
| page | Int  | 현재 페이지 |    o     |



## Response

|  name   |           type           |               description               |
| :-----: | :----------------------: | :-------------------------------------: |
| status  |           Int            |                                         |
| success |         Boolean          |                                         |
| message |          String          |                                         |
|  data   | {user_nickname, answers} | 사용자 닉네임, 페이지 총 수와, answer들 |

### Answers

|         name         |  type   |     description     |
| :------------------: | :-----: | :-----------------: |
|          id          |   Int   |      답변의 id      |
| comment_blocked_flag | boolean |  답변의 질문의 id   |
|       content        | String  |      답변 내용      |
|     public_flag      | boolean |      공개 여부      |
|     answer_date      | string  |      답변 날짜      |
|      answer_idx      |   Int   |     답변 인덱스     |
|     question_id      |   Int   |       질문 id       |
|       user_id        |   Int   |      사용자 id      |
|      is_author       | boolean |  자신이 쓴 글인지   |
|     is_scrapped      | boolean |   스크랩한 글인지   |
|     user_profile     | string  | 사용자 프로필 사진  |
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
        "user_nickname": 1,
        "answers": [
            {
                "id": 17327,
                "comment_blocked_flag": false,
                "content": "당당히 말하기 어렵다. \n\n당당히 '나는 근처에 선한 영향력을 끼치고 있어!!!' 라고 말하기에는 마땅한 근거는 없고\n\n'나는 근처 사람들에게 악영향을 끼치고 있어' 라고 말하기에는 근처에 사람들이 있다. \n\n만약 악영향을 끼쳤다면 근처에 사람이 없을꺼다. \n\n확신을 가지며 긍정적인 영향을 끼치고 있다고 말하기도 어렵지만 \n\n반대로 악영향을 끼치고 있다고 말하기도 어렵다. \n\n단\n\n확실한건 사람을 사귈 수 있는 성격이라는 것이다.",
                "public_flag": true,
                "answer_date": "3월 9일",
                "answer_idx": 10,
                "is_routine_question": 1,
                "question_id": 39,
                "user_id": 252,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "hope",
                "question": "나는 내 주변에 어떤 영향력을 끼치고 있나요?",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            },
            {
                "id": 17247,
                "comment_blocked_flag": false,
                "content": "나도 잘 모르겠다 좋은 영향력을 끼치고있다면\n좋을텐데.",
                "public_flag": true,
                "answer_date": "3월 9일",
                "answer_idx": 9,
                "is_routine_question": 1,
                "question_id": 39,
                "user_id": 169,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "qwjert0",
                "question": "나는 내 주변에 어떤 영향력을 끼치고 있나요?",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            },
            {
                "id": 17648,
                "comment_blocked_flag": true,
                "content": "영향력을 별로 안 끼치는 것 같아요",
                "public_flag": true,
                "answer_date": "3월 7일",
                "answer_idx": 10,
                "is_routine_question": null,
                "question_id": 39,
                "user_id": 540,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1615048656527.jpeg",
                "user_nickname": "jeoooong9",
                "question": "나는 내 주변에 어떤 영향력을 끼치고 있나요?",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            },
            {
                "id": 16602,
                "comment_blocked_flag": false,
                "content": "글쎄요....",
                "public_flag": true,
                "answer_date": "3월 7일",
                "answer_idx": 10,
                "is_routine_question": 1,
                "question_id": 39,
                "user_id": 163,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1614088122533.jpeg",
                "user_nickname": "ju0712",
                "question": "나는 내 주변에 어떤 영향력을 끼치고 있나요?",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            }
        ]
    }
}
```



