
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
            "content": "댓글 많음",
            "public_flag": 1,
            "answer_date": "3시간 전",
            "answer_idx": null,
            "question_id": 1,
            "user_id": 1,
            "is_author": true,
            "Comment": [
                {
                    "id": 1,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 1,
                    "createdAt": "3시간 전",
                    "updatedAt": "3시간 전",
                    "Children": [
                        {
                            "id": 9,
                            "content": "comment to 1",
                            "public_flag": true,
                            "user_id": 1,
                            "answer_id": 3,
                            "createdAt": "2시간 전",
                            "updatedAt": "2시간 전",
                            "parent_id": 1,
                            "is_author": true
                        },
                        {
                            "id": 10,
                            "content": "새로운 댓글입니다",
                            "public_flag": true,
                            "user_id": 1,
                            "answer_id": 3,
                            "createdAt": "47분 전",
                            "updatedAt": "47분 전",
                            "parent_id": 1,
                            "is_author": true
                        }
                    ],
                    "is_author": true
                },
                {
                    "id": 2,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 1,
                    "createdAt": "3시간 전",
                    "updatedAt": "3시간 전",
                    "Children": [],
                    "is_author": true
                },
                {
                    "id": 3,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 1,
                    "createdAt": "3시간 전",
                    "updatedAt": "3시간 전",
                    "Children": [],
                    "is_author": true
                },
                {
                    "id": 4,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 1,
                    "createdAt": "3시간 전",
                    "updatedAt": "3시간 전",
                    "Children": [],
                    "is_author": true
                },
                {
                    "id": 5,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 1,
                    "createdAt": "3시간 전",
                    "updatedAt": "3시간 전",
                    "Children": [],
                    "is_author": true
                }
            ]
        },
        {
            "id": 3,
            "comment_blocked_flag": 0,
            "content": "댓글 없음",
            "public_flag": 1,
            "answer_date": "3시간 전",
            "answer_idx": null,
            "question_id": 1,
            "user_id": 1,
            "is_author": true,
            "Comment": [
                {
                    "id": 7,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 3,
                    "createdAt": "2시간 전",
                    "updatedAt": "2시간 전",
                    "Children": [],
                    "is_author": true
                },
                {
                    "id": 8,
                    "content": "comment to 1",
                    "public_flag": true,
                    "user_id": 1,
                    "answer_id": 3,
                    "createdAt": "2시간 전",
                    "updatedAt": "2시간 전",
                    "Children": [],
                    "is_author": true
                }
            ]
        }
    ]
}
```