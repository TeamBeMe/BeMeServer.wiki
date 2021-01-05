
# 회원가입
```
    POST /users/signup
```
<img src = "https://images.velog.io/images/jujube0/post/a3d19667-4bd9-4d5b-bc5f-6483d4cd00a7/image.png" height = "500px">
<img src = "https://images.velog.io/images/jujube0/post/9908eeb5-ea8a-4208-aba9-cf8b7bdb5e9d/image.png" height = "500px">

## Request Body (form-data)
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|email | String | | O |
|nickname| String |  | O |
|password| String |  | O |
|image| File | 유저 프로필 이미지 파일 | X |




## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data|User|생성된 유저 정보|

### User
|name | type | description |
|:---:|:---:|:--:|
|id|Int| 유저 아이디 |
|email|String||
|nickname|String||
|profile_img|String| 유저 프로필 이미지 주소, 프로필 이미지 없을 경우 null |

### Sample

```javascript
{
    "status": 201,
    "success": true,
    "message": "회원 가입 성공.",
    "data": {
        "id": 11,
        "email": "jujube0@naver.com",
        "nickname": "jujube0",
        "profile_img": null
    }
}
```