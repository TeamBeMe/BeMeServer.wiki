
# 팔로이/팔로워 공개 답변 가져오기
```
    GET /follow/answers
```
<img src="https://images.velog.io/images/jujube0/post/7046e5c7-7bf8-40ad-a287-644de02a7c12/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/9eafa3af-982e-4283-883d-5bdc46ffc018/image.png" height="500px">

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
|is_scrapped | Boolean | 유저가 스크랩한 게시글이면 true 아니면 false|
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
        "page_len": 2,
        "answers": [
            {
                "id": 1,
                "comment_blocked_flag": false,
                "content": "dd",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 1,
                "question_id": 1,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": true,
                "user_profile": null,
                "user_nickname": "wlgus3",
                "question": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "category": "일상",
                "category_id": 1,
                "is_answered": false,
                "Comment": [
                    {
                        "id": 1,
                        "content": "새로운 댓글입니다",
                        "public_flag": true,
                        "user_id": 2,
                        "answer_id": 1,
                        "createdAt": "18시간 전",
                        "updatedAt": "18시간 전",
                        "Children": [
                            {
                                "id": 2,
                                "content": "저도요~",
                                "public_flag": true,
                                "user_id": 2,
                                "answer_id": 1,
                                "createdAt": "18시간 전",
                                "updatedAt": "17시간 전",
                                "parent_id": 1,
                                "is_author": true
                            }
                        ],
                        "is_author": true
                    }
                ]
            },
            {
                "id": 4,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 1,
                "question_id": 3,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "wlgus3",
                "question": "두려움을 극복해본 경험이 있나요? 어떤 상황이었나요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 5,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 3,
                "question_id": 4,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "wlgus3",
                "question": "나를 주제로 한 영화를 만든다면, 어떤 노래를 주제곡으로 하고 싶나요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 10,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 3,
                "question_id": 9,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "wlgus3",
                "question": "올해 1월과 가장 달라진 점은 무엇인가요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 16,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 3,
                "question_id": 7,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "wlgus3",
                "question": "올해 가장 행운이라 생각하는 일은 무엇인가요? 그 이유는요?",
                "category": "일상",
                "category_id": 1,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 3,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 2,
                "question_id": 3,
                "user_id": 3,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "neity16",
                "question": "두려움을 극복해본 경험이 있나요? 어떤 상황이었나요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 12,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 5,
                "question_id": 2,
                "user_id": 3,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "neity16",
                "question": "요즘 나를 웃게 만든 사람은 누구인가요?",
                "category": "가치관",
                "category_id": 2,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 13,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 1,
                "question_id": 4,
                "user_id": 3,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "neity16",
                "question": "나를 주제로 한 영화를 만든다면, 어떤 노래를 주제곡으로 하고 싶나요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 14,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 6,
                "question_id": 5,
                "user_id": 3,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "neity16",
                "question": "과거, 미래 둘 중 하나로 시간 여행을 할 수 있다면 무엇을 선택할 것인가요? 그 이유는요?",
                "category": "가치관",
                "category_id": 2,
                "is_answered": false,
                "Comment": []
            },
            {
                "id": 17,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "21시간 전",
                "answer_idx": 8,
                "question_id": 8,
                "user_id": 3,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "neity16",
                "question": "나는 요즘 무엇을 사랑하고 있나요?",
                "category": "사랑",
                "category_id": 4,
                "is_answered": false,
                "Comment": []
            }
        ]
    }
}
```