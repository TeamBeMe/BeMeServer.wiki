
# 로그인
```
    POST /users/signin
```
<img src="https://images.velog.io/images/jujube0/post/b41f9581-f991-42b2-b993-de50009412c2/image.png" height="500px">

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|nickname| String |  | O |
|password| String |  | O |

### Sample
```javascript
{
    "nickname":"alsl2436",
    "password": "1234"
}
```



## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data|Data||

### Data
|name | type | description |
|:---:|:---:|:--:|
|token|String| 토큰 |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "로그인 성공.",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MTMsImlhdCI6MTYwOTQyNTEyOCwiZXhwIjoxNjA5NDUwMzI4LCJpc3MiOiJiZW1lIn0.6HA_WS98eqWsAfmS0cKckC6kM6bc_2EBrPP0o8eDJiE"
    }
}
```
```
{
    "status": 400,
    "success": false,
    "message": "존재하지않는 유저 id 입니다.",
    "data": {
        "token": null
    }
}
```