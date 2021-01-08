# '나와 다른 생각들' 7개 가져오기
```
    GET /exploration/another
```
<img width="295" alt="스크린샷 2021-01-05 오후 6 17 26" src="https://user-images.githubusercontent.com/59338503/103628394-47919c80-4f82-11eb-90c2-67008098656c.png" style="zoom:60%;" >



## Request Header 
| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path
| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |    x     |


## Response
|  name   |  type   |       description       |
| :-----: | :-----: | :---------------------: |
| status  |   Int   |                         |
| success | Boolean |                         |
| message | String  |                         |
|  data   | Answer  | 나와 다른 생각 7개 답변 |

### Answer
|     name      |  type  |   description    |
| :-----------: | :----: | :--------------: |
|      id       |  Int   |    답변의 id     |
|  question_id  |  Int   | 답변의 질문의 id |
|    content    | String |    답변 내용     |
| comment_count |  Int   |     댓글 수      |

### Sample
```javascript
{
    "status": 200,
    "success": true,
    "message": "상세페이지 가져오기 성공",
    "data": {
      {
        "id": 64,
        "question_id": 7,
        "content": "안녕",
        "comment_count": 0
      },
      {
        "id": 70,
        "question_id": 6,
        "content": "a",
        "comment_count": 0
      },
      {
        "id": 98,
        "question_id": 5,
        "content": "b",
        "comment_count": 3
      },
      {
        "id": 61,
        "question_id": 4,
        "content": "안녕안녕",
        "comment_count": 0
      },
      {
        "id": 54,
        "question_id": 3,
        "content": "예시답변",
        "comment_count": 0
      },
      {
        "id": 43,
        "question_id": 2,
        "content": "한글자이상",
        "comment_count": 2
      },
      {
        "id": 11,
        "question_id": 1,
        "content": "안녕안녕안녕",
        "comment_count": 7
      },
    }
}
```