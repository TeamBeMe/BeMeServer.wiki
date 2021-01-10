
# 댓글 수정하기
```
    PUT /answers/comments
```
<img src="https://images.velog.io/images/jujube0/post/f7972989-89d3-45b3-ba75-efaa21bdaaec/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|comment_id | Int | 수정하고자 하는 댓글 id | O |
|content| String | 답변 내용 | O |

### Sample


```js
{
    "comment_id" : 4,
    "content": "저도요~"
}
```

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
| parent_id | Int or null | 대댓글을 단 댓글의 id | 
|is_author| Boolean | 유저가 작성한 댓글이면 true |
|is_visible | Boolean | 유저에게 공개된 댓글이면 true 아니면 false |
|user_nickname|String| 댓글 쓴 글쓴이 닉네임|
|profile_img| String or null | 댓글 쓴 사람 프로필 이미지|


### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "댓글 수정하기 성공",
    "data": {
        "id": 23,
        "content": "저도요~",
        "public_flag": false,
        "user_id": 2,
        "answer_id": 1,
        "createdAt": "4분 전",
        "updatedAt": "0분 전",
        "parent_id": 1,
        "user_nickname": "iOS1",
        "profile_img": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610099337705.jpeg",
        "is_author": true,
        "is_visible": true
    }
}
```