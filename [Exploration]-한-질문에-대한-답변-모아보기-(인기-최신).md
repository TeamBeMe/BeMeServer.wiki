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
|  data   | {user_nickname, page_len, answers} | 사용자 닉네임, 페이지 총 수와, answer들 |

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
        "user_nickname": "wlgus",
        "page_len": 1,
        "answers": [
            {
                "id": 39,
                "comment_blocked_flag": false,
                "content": "내가 좋아하는 사람들은 바보같아요 !🤣\n생각,말투,행동 다 어수룩하고 빈틈이 많아요\n완벽하지 못해서 실수투성이에요\n그래서 더 챙겨주고 싶고 눈길이 가는 사람들이네요.\n바보같아서 손해를 보고 사는 편인 친구들이 많고, 나도 그런 편이에요. 남에게 피해 끼치는 것 보단 내가 손해보는게 나아요.\n\n내가 좋아하는 사람들은 나와 비슷해요. 나는 나와 비슷한 사람들이랑 쉽게 친해져요. 나와 너무 다른 사람은 다른 대로의 매력이 있겠지만 친해지려면 아무래도 노력이 필요해요. 근데 내가 좋아하는 나와 같은 결의 사람들은 큰 노력 없이도 관계가 잘 유지돼요 :)\n그들을 보면서 그안에서 나를 보고, 그들은 나를 보면서 그들을 볼거에요 ㅎㅎ",
                "public_flag": true,
                "answer_date": "12월 1일",
                "answer_idx": 1,
                "question_id": 1,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "내가 좋아하는 사람들은 어떤 공통점이 있나요? 생각, 말투, 행동 등을 생각해봐요!",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            }, .....
        ]
    }
}
```



