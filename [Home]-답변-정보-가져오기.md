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
|  data   | Answer  |  답변 내용  |

## Response

|  name   |  type   |                  description                   |
| :-----: | :-----: | :--------------------------------------------: |
| status  |   Int   |                                                |
| success | Boolean |                                                |
| message | String  |                                                |
|  data   |   {}    | 해당 page에 해당하는 페이징된 모든 답변의 정보 |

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
    "message": "답변 불러오기 성공",
    "data": [
        {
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
        },
        {
            "id": 80,
            "answer_idx": null,
            "content": null,
            "created_at": "2021-01-02T12:33:19.000Z",
            "answer_date": null,
            "Question": {
                "id": 12,
                "title": "나에게 성공이란 어떤 건가요?",
                "Category": {
                    "id": 4,
                    "name": "가치관"
                }
            }
        },
        {
            "id": 79,
            "answer_idx": null,
            "content": null,
            "created_at": "2021-01-02T12:33:17.000Z",
            "answer_date": null,
            "Question": {
                "id": 9,
                "title": "올해 1월과 가장 달라진 점은 무엇인가요?",
                "Category": {
                    "id": 3,
                    "name": "이야기"
                }
            }
        },
        {
            "id": 78,
            "answer_idx": null,
            "content": null,
            "created_at": "2021-01-02T12:33:16.000Z",
            "answer_date": null,
            "Question": {
                "id": 8,
                "title": "나는 요즘 무엇을 사랑하고 있나요?",
                "Category": {
                    "id": 5,
                    "name": "사랑"
                }
            }
        },
        {
            "id": 77,
            "answer_idx": null,
            "content": null,
            "created_at": "2021-01-02T12:33:15.000Z",
            "answer_date": null,
            "Question": {
                "id": 7,
                "title": "올해 가장 행운이라 생각하는 일은 무엇인가요? 그 이유는요?",
                "Category": {
                    "id": 1,
                    "name": "일상"
                }
            }
        }
    ]
}
```