# 새로운 질문 더 받기
```
    GET /home
```
<img width="274" alt="스크린샷 2021-01-05 오후 10 28 39" src="https://user-images.githubusercontent.com/59338503/103667940-e38aca80-4fb9-11eb-86ac-36330ad582d2.png">

## Request Header 
| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Path
| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |    X     |


## Response
|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |
|  data   | Answer  |  더 받은 질문에 대한 모든 정보  |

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

```javascript
{
    "status": 200,
    "success": true,
    "message": "질문 받아오기 성공",
    "data": {
        "id": 84,
        "answer_idx": null,
        "content": null,
        "created_at": "2021-01-05T13:33:26.000Z",
        "answer_date": null,
        "Question": {
            "id": 13,
            "title": "오늘 나를 웃게 한 사람은 누구인가요?",
            "Category": {
                "id": 1,
                "name": "일상"
            }
        }
    }
}
```