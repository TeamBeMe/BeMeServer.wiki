
# 유저 파이어베이스 토큰 등록하기
```
    POST /users/fb-token
```


## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|fb_token | String | 등록하고자 하는 파이어베이스 토큰| O |

### Sample


```js
{
    "fb_token" : "helloim"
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
    "message": "토큰 등록하기 성공"
}
```