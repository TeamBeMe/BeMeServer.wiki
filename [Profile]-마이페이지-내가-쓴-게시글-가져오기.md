
# 마이페이지 내가 쓴 게시글 가져오기
```
    GET /profiles/answers
```
<img src="https://images.velog.io/images/jujube0/post/2b552f43-cd70-43c9-b142-30b4f29c77a5/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/1dd1dd4d-3a93-4a5a-8343-fc19536af0c7/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Query
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|public | String | 공개 여부: 'public'-공개 / 'unpublic'-비공개 / 'all'- 모두 (default) | X |
|category | Int | 유저가 선택한 category_id/ null 이면 모두 가져오기 (default) | X |
|query | String | 검색 쿼리: null(default)일 경우 모든 글 가져오기 | X |
|page| Int | 페이지 수 : default-1 | X |

## Sample
`/profiles/answers?public=public&category=2&query=당황`

## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | Data ||

### Data
|name | type | description |
|:---:|:---:|:--:|
|page_len | Int | 페이지 총 수 |
|answers | Array | Answer, 답변 |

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
|is_scrapped | Boolean | 유저가 스크랩한 게시글이면 true 아니면 false|
|user_profile| String | 글을 작성한 유저의 프로필 이미지, 없으면 null |
|user_nickname | String | 글을 작성한 유저의 닉네임 |
| question | String | 글 질문 |
| category | String | 글 카테고리 |
| caregory_id | Int | 글 카테고리 id |
|is_answered | Boolean | 유저가 이미 대답한 질문이면 true 아니면 false |

### Sample
```
{
    "status": 200,
    "success": true,
    "message": "마이페이지 게시글 가져오기 성공",
    "data": {
        "page_len": 1,
        "answers": [
            {
                "id": 1,
                "comment_blocked_flag": false,
                "content": "dd",
                "public_flag": true,
                "answer_date": "1월 4일",
                "answer_idx": 1,
                "question_id": 1,
                "user_id": 2,
                "is_author": true,
                "is_scrapped": true,
                "user_profile": null,
                "user_nickname": "jujube0",
                "question": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "category": "일상",
                "category_id": 1,
                "is_answered": true
            },
            {
                "id": 6,
                "comment_blocked_flag": false,
                "content": "최근에 가장 나를 당황하게 만든 사건은 무엇인가요",
                "public_flag": true,
                "answer_date": "1월 4일",
                "answer_idx": 4,
                "question_id": 5,
                "user_id": 2,
                "is_author": true,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "jujube0",
                "question": "과거, 미래 둘 중 하나로 시간 여행을 할 수 있다면 무엇을 선택할 것인가요? 그 이유는요?",
                "category": "가치관",
                "category_id": 2,
                "is_answered": true
            },
            {
                "id": 7,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": true,
                "answer_date": "1월 4일",
                "answer_idx": 5,
                "question_id": 6,
                "user_id": 2,
                "is_author": true,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "jujube0",
                "question": "최근에 가장 나를 당황하게 만든 사건은 무엇인가요?",
                "category": "이야기",
                "category_id": 3,
                "is_answered": true
            },
            {
                "id": 9,
                "comment_blocked_flag": false,
                "content": "aa",
                "public_flag": false,
                "answer_date": "1월 4일",
                "answer_idx": 2,
                "question_id": 8,
                "user_id": 2,
                "is_author": true,
                "is_scrapped": false,
                "user_profile": null,
                "user_nickname": "jujube0",
                "question": "나는 요즘 무엇을 사랑하고 있나요?",
                "category": "사랑",
                "category_id": 4,
                "is_answered": true
            }
        ]
    }
}
```