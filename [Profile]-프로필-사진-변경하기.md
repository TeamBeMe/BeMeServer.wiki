
# 프로필 사진 변경하기
```
    PUT /profiles
```



## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|profile_img|file|    |X|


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
    "message": "내 프로필 사진 변경 성공"
}
```