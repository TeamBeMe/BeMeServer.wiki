
# 댓글 등록하기
```
    POST /answers/comments
```

<img src="https://images.velog.io/images/jujube0/post/a5a9f1e7-ca7f-49f5-a2ba-38b4cf853179/image.png" height="500px">


## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|answer_id | Int | 댓글을 등록하고자 하는 답변의 id | O |
|content| String | 답변 내용 | O |
|parent_id | Int | 댓글일땐 null/ 대댓글일 땐 댓글의 id | X |
|is_public| Boolean | 공개된 답변이면 true, 아니면 false | O |

### Sample


```js
{
    "answer_id" : 1,
    "content": "저도 너무 재미있게 읽었습니다~",
    "is_public" : true,
    "parent_id" : 2
}
```


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
| data | Comment | 생성된 댓글 |

### Comment
|name | type | description |
|:---:|:---:|:--:|
|id|Int||
|answer_id|Int||
|content|String||
|public_flag|String||
|parent_id | Int | 대댓글에게만 존재, 대댓글을 단 댓글의 id|
| user_id | Int | 댓글을 생성한 유저 id |
| createdAt | String | 댓글 생성된 날짜 |
| createdAt | String | 댓글 수정된 날짜 |

### Sample

```javascript
{
    "status": 201,
    "success": true,
    "message": "댓글 생성하기 성공",
    "data": {
        "id": 9,
        "answer_id": 1,
        "content": "저도 너무 재미있게 읽었습니다~",
        "public_flag": true,
        "parent_id": 2,
        "user_id": 2,
        "updatedAt": "2021-01-01T05:47:51.995Z",
        "createdAt": "2021-01-01T05:47:51.995Z"
    }
}
```