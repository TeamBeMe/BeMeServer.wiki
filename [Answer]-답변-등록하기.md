
# 답변 등록하기
```
    POST /answers
```
<img src="https://images.velog.io/images/jujube0/post/c09de930-1529-4b2f-a836-21b09c45d976/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/3da3191d-7166-411a-88fe-2a7d1faca1b5/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|answer_id | Int | 답변의 id | O |
|content| String | 답변 내용 | O |
|is_comment_blocked | Boolean | 댓글 기능 해제했다면 true, 아니면 false (default-false) | X |
|is_public| Boolean | 공개된 답변이면 true, 아니면 false | O |

### Sample


```js
{
    "answer_id":2,
    "content":"저는 몇일 전 퇴사를 했어요. 수많은 고민 끝에 결국 저질렀습니다. 몇 년간 원해 왔던 일이라 꿈만 같아요. 제가 스스로의 힘으로 하고 싶은 걸 해볼 수있는 시간적 여유를 가지게 된게 정말 만족스러워요. 저는 몇일 전 퇴사를 했어요. 수많은 고민 끝에 결국 저질렀습니다. 몇 년간 원해 왔던 일이라 꿈만 같아요. 제가 스스로의 힘으로 하고 싶은 걸 해볼 수있는 시간적 여유를 가지게 된게 정말 만족스러워요. 저는 몇일 전 퇴사를 했어요. 수많은 고민 끝에 결국 저질렀습니다. 몇 년간 원해 왔던 일이라 꿈만 같아요. 제가 스스로의 힘으로 하고 싶은 걸 해볼 수있는 시간적 여유를 가지게 된게 정말 만족스러워요.",
    "is_comment_blocked": true,
    "is_public": false
}
```


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||



### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "답변 등록 성공"
}
```