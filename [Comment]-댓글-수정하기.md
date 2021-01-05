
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
|is_public| Boolean | 공개된 답변이면 true, 아니면 false | O |

### Sample


```js
{
    "comment_id" : 4,
    "content": "저도요~",
    "is_public" : true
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
    "message": "댓글 수정하기 성공"
}
```