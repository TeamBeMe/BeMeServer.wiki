
# 댓글 삭제하기
```
    DELETE /answers/comments/:comment_id
```
<img src="https://images.velog.io/images/jujube0/post/f7972989-89d3-45b3-ba75-efaa21bdaaec/image.png" height="500px">
## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Parameters
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|comment_id | Int | 삭제하고자 하는 댓글 id | O |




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
    "message": "댓글 삭제하기 성공"
}
```