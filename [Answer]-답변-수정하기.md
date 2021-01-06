
# 답변 수정하기
```
    PUT /answers
```

<img src="https://images.velog.io/images/jujube0/post/d17d040d-c702-4c77-968f-3b15cac057a4/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/97d324bf-de40-4535-8ba4-0af5df86c68c/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|answer_id | Int | 수정하고자 하는 답변의 id | O |
|content| String | 수정하고자 하는 답변의 내용 | O |
|is_comment_blocked | Boolean | 댓글 기능 해제했다면 true, 아니면 false | X |
|is_public| Boolean | 공개된 답변이면 true, 아니면 false | X |

### Sample


```js
{
    "answer_id" : 2,
    "content": "저는 몇일 전 퇴사를 했어요. 수많은 고민 끝에 결국 저질렀습니다. 몇 년간 원해 왔던 일이라 꿈만 같아요. 제가 스스로의 힘으로 하고 싶은 걸 해볼 수있는 시간적 여유를 가지게 된게 정말 만족스러워요. 저는 몇일 전 퇴사를 했어요. 수많은 고민 끝에 결국 저질렀습니다. 몇 년간 원해 왔던 일이라 꿈만 같아요. 제가 스스로의 힘으로 하고 싶은 걸 해볼 수있는 시간적 여유를 가지게 된게 정말 만족스러워요. 저는 몇일 전 퇴사를 했어요. 수많은 고민 끝에 결국 저질렀습니다. 몇 년간 원해 왔던 일이라 꿈만 같아요. 제가 스스로의 힘으로 하고 싶은 걸 해볼 수있는 시간적 여유를 가지게 된게 정말 만족스러워요."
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
    "message": "답변 수정 성공"
}
```