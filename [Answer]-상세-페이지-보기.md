
# 상세 페이지 보기
```
    GET /answers/detail/:answer_id
```

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Parameter
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|answer_id | Int | 답변의 id | O |


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | Answer | 답변 내용 |

### Answer
|name | type | description |
|:---:|:---:|:--:|
|id | Int | 답변의 id |
|content| String | 답변 내용 |
|public_flag | Boolean | 답변 공개 여부 (공개했으면 true) |
|answer_idx | Int | 카테고리에 대한 몇번째 질문인지 |
|question_id | Int | 답변과 연관된 질문의 id |
|user_id | Int | 답변을 기록한 user의 id |
|is_author| Boolean | 유저가 작성한 게시글이면 true |
|Comment | Array | 댓글 |

### Comment 
|name | type | description |
|:---:|:---:|:--:|
| id | Int | 댓글 id |
| content | String | 댓글 내용 |
| public_flag | Boolean | 댓글 공개 여부 |
| user_id | Int | 댓글 작성한 유저 id |
| answer_id | Int | 댓글을 작성한 질문의 id |
| createdAt | String | 댓글 작성 시간 |
| updatedAt | String | 댓글 수정 시간 |
| Children | Array | 대댓글 |

### Children
|name | type | description |
|:---:|:---:|:--:|
| id | Int | 댓글 id |
| content | String | 댓글 내용 |
| public_flag | Boolean | 댓글 공개 여부 |
| user_id | Int | 댓글 작성한 유저 id |
| answer_id | Int | 댓글을 작성한 질문의 id |
| createdAt | String | 댓글 작성 시간 |
| updatedAt | String | 댓글 수정 시간 |
| parent_id | Int | 대댓글을 단 댓글의 id | 


### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "상세페이지 가져오기 성공",
    "data": {
        "id": 1,
        "comment_blocked_flag": 0,
        "content": "댓글 많음",
        "public_flag": 1,
        "answer_date": "1시간 전",
        "answer_idx": 1,
        "question_id": 1,
        "user_id": 1,
        "Comment": [
            {
                "id": 1,
                "content": "comment to 1",
                "public_flag": true,
                "user_id": 1,
                "answer_id": 1,
                "createdAt": "1시간 전",
                "updatedAt": "1시간 전",
                "Children": [
                    {
                        "id": 9,
                        "content": "comment to 1",
                        "public_flag": true,
                        "user_id": 1,
                        "answer_id": 3,
                        "createdAt": "51분 전",
                        "updatedAt": "51분 전",
                        "parent_id": 1
                    }
                ]
            },
            {
                "id": 2,
                "content": "comment to 1",
                "public_flag": true,
                "user_id": 1,
                "answer_id": 1,
                "createdAt": "1시간 전",
                "updatedAt": "1시간 전",
                "Children": []
            },
            {
                "id": 3,
                "content": "comment to 1",
                "public_flag": true,
                "user_id": 1,
                "answer_id": 1,
                "createdAt": "1시간 전",
                "updatedAt": "1시간 전",
                "Children": []
            },
            {
                "id": 4,
                "content": "comment to 1",
                "public_flag": true,
                "user_id": 1,
                "answer_id": 1,
                "createdAt": "1시간 전",
                "updatedAt": "1시간 전",
                "Children": []
            },
            {
                "id": 5,
                "content": "comment to 1",
                "public_flag": true,
                "user_id": 1,
                "answer_id": 1,
                "createdAt": "1시간 전",
                "updatedAt": "1시간 전",
                "Children": []
            }
        ]
    }
}
```