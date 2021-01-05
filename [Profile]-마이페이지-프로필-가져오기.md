
# 내 프로필 가져오기
```
    GET /profiles
```

<img src="https://images.velog.io/images/jujube0/post/39caee56-9d0d-4bf2-8f0c-784909a92289/image.png" height="500px">


## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

### Sample

`/profiles`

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
|answer_count| Int | 답한 질문 개수 |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "내 프로필 정보 가져오기 성공",
    "data": {
        "id": 2,
        "nickname": "jujube0",
        "email": "jujube0@gmail.com",
        "profile_img": null,
        "continued_visit": 2,
        "answer_count": 4
    }
}
```