
# 팔로우 삭제하기
```
    DELETE /follow/:user_id
```
<img src="https://images.velog.io/images/jujube0/post/01000825-fc97-4349-aad6-b2febe9bb138/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Path Parameters 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|user_id | Int | 삭제를 원하는 팔로워 id | O |

## Sample
`/follow/1`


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
    "message": "팔로우 삭제 성공"
}
```