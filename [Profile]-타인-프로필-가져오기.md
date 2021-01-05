
# 타인 프로필 가져오기
```
    GET /profiles/:user_id
```

<img src="https://images.velog.io/images/jujube0/post/7b4f1b9b-017e-41c3-8af1-a78125ab62f0/image.png" height="500px">


## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Path
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|user_id | Int | 타인 user id | O |


### Sample

`/profiles/:user_id`

## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | User | 유저 정보|

### User
|name | type | description |
|:---:|:---:|:--:|
|id | Int | user id|
|nickname| String ||
|email| String ||
|profile_img | String | 없을 경우 null |
|continued_visit | Int | 연속 방문 날짜 |
|is_followed| Boolean | 나의 팔로잉 여부: 팔로잉됐으면 -true |
|answer_count| Int | 답한 질문 개수 |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "다른 사람 프로필 정보 가져오기 성공",
    "data": {
        "id": 2,
        "nickname": "jujube0",
        "email": "jujube0@gmail.com",
        "profile_img": null,
        "continued_visit": 2,
        "is_followed": false,
        "answer_count": 4
    }
}
```