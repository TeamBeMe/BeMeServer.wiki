
# 닉네임 중복 검사
```
    GET /users
```
<img src="https://images.velog.io/images/jujube0/post/f12cbf11-3de4-4124-877b-da43926f6347/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/aeaf60b2-6180-4646-a0b8-376bd5efb262/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Query
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|nickname | String | 중복확인하고자 하는 닉네임 | O |



## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data| Data |  |

## Data
|name | type | description | required |
|:---:|:---:|:---:|:---:|
| nicknameExist | Boolean | 닉네임 존재하면 true, 존재하지 않으면 false | 



### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "존재하지 않는 닉네임 입니다",
    "data": {
        "nicknameExist": false
    }
}
```
```
{
    "status": 200,
    "success": true,
    "message": "이미 존재하는 닉네임입니다",
    "data": {
        "nicknameExist": true
    }
}
```