
# 팔로이/팔로워 공개 답변 가져오기
```
    DELETE /follow/:user_id
```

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