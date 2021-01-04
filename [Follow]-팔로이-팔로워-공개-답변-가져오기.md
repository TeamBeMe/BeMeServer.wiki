
# 팔로이/팔로워 공개 답변 가져오기
```
    GET /follow/answers
```

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Query 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|page | Int | 원하는 페이지 (default : 1) | X |
|category | String | `followee`: 팔로이 공개 답변 가져오기/ `follower`: 팔로워 공개 답변 가져오기 | O |

## Sample
`/follow/answers?page=2&category=followee`


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | Data  | 답변 내용 |

### Data
|name | type | description |
|:---:|:---:|:--:|
|page_len | Int | 페이지 총 수 |
|answers | Answer | 답변 |

### Answer
|name | type | description |
|:---:|:---:|:--:|
|id | Int | 답변의 id |
|comment_blocked_flag | Boolean | 답글 허용 여부 (댓글을 막았으면 true) |
|content| String | 답변 내용 |
|public_flag | Boolean | 답변 공개 여부 (공개했으면 true) |
|answer_date| String | 답변 작성 날짜 |
|answer_idx | Int | 카테고리에 대한 몇번째 질문인지 |
|question_id | Int | 답변과 연관된 질문의 id |
|user_id | Int | 답변을 기록한 user의 id |
|is_author| Boolean | 유저가 작성한 게시글이면 true |
|is_answered | Boolean | 유저가 이미 대답한 질문이면 true 아니면 false |
|user_profile| String | 글을 작성한 유저의 프로필 이미지, 없으면 null |
|user_nickname | String | 글을 작성한 유저의 닉네임 |
| question | String | 글 질문 |
| category | String | 글 카테고리 |
| caregory_id | Int | 글 카테고리 id |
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
    "message": "팔로워, 팔로이 게시글 가져오기 성공",
    "data": {
        "page_len": 1,
        "answers": [
            {
                "id": 1,
                "comment_blocked_flag": false,
                "content": "dd",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 1,
                "question_id": 1,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": [
                    {
                        "id": 1,
                        "content": "새로운 댓글입니다",
                        "public_flag": true,
                        "user_id": 2,
                        "answer_id": 1,
                        "createdAt": "1시간 전",
                        "updatedAt": "1시간 전",
                        "Children": [
                            {
                                "id": 2,
                                "content": "저도요~",
                                "public_flag": true,
                                "user_id": 2,
                                "answer_id": 1,
                                "createdAt": "1시간 전",
                                "updatedAt": "32분 전",
                                "parent_id": 1,
                                "is_author": true
                            },
                            {
                                "id": 3,
                                "content": "새로운 댓글입니다",
                                "public_flag": true,
                                "user_id": 2,
                                "answer_id": 1,
                                "createdAt": "1시간 전",
                                "updatedAt": "1시간 전",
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
                "comment_blocked_flag": false,
                "content": "dd",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 2,
                "question_id": 2,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 4,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 1,
                "question_id": 3,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 5,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 3,
                "question_id": 4,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 6,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 4,
                "question_id": 5,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 7,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 5,
                "question_id": 6,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 8,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 6,
                "question_id": 7,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 9,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 2,
                "question_id": 8,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 10,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "4시간 전",
                "answer_idx": 3,
                "question_id": 9,
                "user_id": 1,
                "is_author": false,
                "is_answered": false,
                "Comment": []
            }
        ]
    }
}
```