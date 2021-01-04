
# 내가 쓴 게시글 가져오기
```
    GET /answers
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
|data | Array(Answer) | 답변 내용 |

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
|is_answered | Boolean | 유저가 이미 대답한 질문이면 true 아니면 false |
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
|is_author| Boolean | 유저가 작성한 게시글이면 true |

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
|is_author| Boolean | 유저가 작성한 게시글이면 true |


### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "답변 불러오기 성공",
    "data": [
        {
            "id": 1,
            "comment_blocked_flag": 0,
            "content": "dd",
            "public_flag": 0,
            "answer_date": "3시간 전",
            "answer_idx": 1,
            "question_id": 1,
            "user_id": 2,
            "is_author": true,
            "is_answered": false,
            "Comment": [
                {
                    "id": 1,
                    "content": "새로운 댓글입니다",
                    "public_flag": true,
                    "user_id": 2,
                    "answer_id": 1,
                    "createdAt": "17분 전",
                    "updatedAt": "17분 전",
                    "Children": [
                        {
                            "id": 2,
                            "content": "새로운 댓글입니다",
                            "public_flag": true,
                            "user_id": 2,
                            "answer_id": 1,
                            "createdAt": "17분 전",
                            "updatedAt": "17분 전",
                            "parent_id": 1,
                            "is_author": true
                        },
                        {
                            "id": 3,
                            "content": "새로운 댓글입니다",
                            "public_flag": true,
                            "user_id": 2,
                            "answer_id": 1,
                            "createdAt": "3분 전",
                            "updatedAt": "3분 전",
                            "parent_id": 1,
                            "is_author": true
                        }
                    ],
                    "is_author": true
                }
            ]
        },
        {
            "id": 2,
            "comment_blocked_flag": 0,
            "content": "dd",
            "public_flag": 0,
            "answer_date": "3시간 전",
            "answer_idx": 2,
            "question_id": 2,
            "user_id": 2,
            "is_author": true,
            "is_answered": false,
            "Comment": []
        }
    ]
}
```