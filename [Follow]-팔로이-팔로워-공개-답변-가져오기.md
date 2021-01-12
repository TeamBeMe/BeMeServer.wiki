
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

## Sample
`/follow/answers?page=2`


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
| user_nickname | String | 본인 닉네임 |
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

```javascript
{
    "status": 200,
    "success": true,
    "message": "팔로워, 팔로이 게시글 가져오기 성공",
    "data": {
        "user_nickname": "new",
        "page_len": 3,
        "answers": [
            {
                "id": 25,
                "comment_blocked_flag": false,
                "content": "재용아 진짜 짜증나게 하지마라",
                "public_flag": true,
                "answer_date": "1월 10일",
                "answer_idx": 3,
                "question_id": 29,
                "user_id": 2,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610099337705.jpeg",
                "user_nickname": "iOS1",
                "question": "2020년을 끝마친 내게 주고 싶은 선물은 무엇인가요?",
                "category": "가치관",
                "category_id": 1,
                "is_answered": false
            },
            {
                "id": 8,
                "comment_blocked_flag": true,
                "content": "아무 생각도 들지 않아요!",
                "public_flag": true,
                "answer_date": "1월 9일",
                "answer_idx": 4,
                "question_id": 5,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "요즘 나를 웃게 만든 사람은 누구인가요?",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            },
            {
                "id": 6,
                "comment_blocked_flag": false,
                "content": "단호... 🤔\n성격이 단호한 편이 아니라서 단호하게 거절한 일은 잘 기억이 안나네..\n거절 잘 못 하는 편🤦🏻‍♂️",
                "public_flag": true,
                "answer_date": "1월 8일",
                "answer_idx": 2,
                "question_id": 3,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "최근에 가장 단호하게 거절했던 일은 무엇인가요? 그 이유는 무엇이었나요?",
                "category": "관계",
                "category_id": 2,
                "is_answered": false
            },
            {
                "id": 7,
                "comment_blocked_flag": true,
                "content": "ㅁ",
                "public_flag": true,
                "answer_date": "1월 8일",
                "answer_idx": 3,
                "question_id": 4,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "category": "일상",
                "category_id": 4,
                "is_answered": false
            },
            {
                "id": 5,
                "comment_blocked_flag": false,
                "content": "\"꼭이루고싶은 세가지\n1.GA 자격증따고 공부하기(업무)\n2.신규로 들어가는 광고제안서 기획잘짜고 pt잘하기 (업무)\n3.역류성후두염 나아지기 (식습관개선)\"",
                "public_flag": true,
                "answer_date": "1월 8일",
                "answer_idx": 1,
                "question_id": 2,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "올해가 끝나기 전 꼭 이루고 싶은 것은 무엇이 있나요? 그것을 왜 이루고 싶나요?",
                "category": "가치관",
                "category_id": 1,
                "is_answered": false
            },
            {
                "id": 58,
                "comment_blocked_flag": false,
                "content": "내게 큰 영향을 준건, 좋아하는 영화는 라라랜드이고\n호불호가 강한 영화이지만, 결말까지 너무 좋아해서\n볼때마다 울기도 하는 인생영화에요 :)\n사랑하는 사람과, 서로의 꿈을 응원하는 것에대해 생각하게 해줬어요",
                "public_flag": true,
                "answer_date": "12월 10일",
                "answer_idx": 2,
                "question_id": 20,
                "user_id": 2,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610099337705.jpeg",
                "user_nickname": "iOS1",
                "question": "내게 가장 큰 영향을 준 영화는 무엇인가요? 어떤 영향을 주었나요?",
                "category": "이야기",
                "category_id": 6,
                "is_answered": false
            },
            {
                "id": 48,
                "comment_blocked_flag": true,
                "content": "올해 가장 행운이라고 생각하는 일은\n올해 초 유럽여행을 다녀왔다는 사실입니다\n코로나가 이렇게 심각해질 줄 몰랐고 그때까지만해도 이런게 유행할거라고 생각도 못했는데..!\n일년을 가게될 줄도 몰랐어요\n\n제 버킷리스트는 2021년을 아주 화려하게 맞이하는 일이었는데, 시기상 안맞아서 2020년을 아주 화려하게 맞이하자로 대신했었거든요. 그때다녀오길 잘 한 것 같아요. 지금은 유럽여행은 꿈도 못꾸니까\n코로나 시대가 얼른 종식됐으면 좋겠어요",
                "public_flag": true,
                "answer_date": "12월 10일",
                "answer_idx": 3,
                "question_id": 10,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "올해 가장 행운이라 생각하는 일은 무엇인가요? 그 이유는요?",
                "category": "가치관",
                "category_id": 1,
                "is_answered": false
            },
            {
                "id": 47,
                "comment_blocked_flag": false,
                "content": "최근에 나를 가장 당황하게 한 건 나 자신입니다\n요즘들어 모르는 내 모습을 많이 마주쳐요\n혼자 생각하고 혼자 판단하고 혼자오해하고 혼자 마음껏 상상의 나래를 펼치는 내 모습에 당황합니다\n\n그러다 갑자기 왈칵 눈물이 쏟아질 때 당황했고,\n그러다 혼자 기뻤을때 당황했습니다",
                "public_flag": true,
                "answer_date": "12월 9일",
                "answer_idx": 2,
                "question_id": 9,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "최근에 가장 나를 당황하게 만든 사건은 무엇인가요?",
                "category": "일상",
                "category_id": 4,
                "is_answered": false
            },
            {
                "id": 57,
                "comment_blocked_flag": true,
                "content": "나를 더 사랑하기!aaa",
                "public_flag": true,
                "answer_date": "12월 9일",
                "answer_idx": 2,
                "question_id": 19,
                "user_id": 2,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610099337705.jpeg",
                "user_nickname": "iOS1",
                "question": "나에게 주는 최고의 포상은 무엇인가요?",
                "category": "가치관",
                "category_id": 1,
                "is_answered": false
            },
            {
                "id": 46,
                "comment_blocked_flag": false,
                "content": "과거요!",
                "public_flag": true,
                "answer_date": "12월 8일",
                "answer_idx": 2,
                "question_id": 8,
                "user_id": 1,
                "is_author": false,
                "is_scrapped": false,
                "user_profile": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610466822323.jpg",
                "user_nickname": "jujube0",
                "question": "과거, 미래 둘 중 하나로 시간 여행을 할 수 있다면 무엇을 선택할 것인가요? 그 이유는요?",
                "category": "가치관",
                "category_id": 1,
                "is_answered": false
            }
        ]
    }
}
```