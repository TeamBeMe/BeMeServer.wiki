
# 회원가입하기
```
    GET /user/signup
```

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

### Sample


```
```


## Response
|name | type | description |
|:---:|:---:|:--:|
|users|Object|바디 데이터 담는 객체|

#### users
|name | type | description |
|:---:|:---:|:--:|
|name|String|이름|



### Sample

```javascript
{
    "users": [
      {
         "name" : "김가영"   
      },
      {
         "name" : "김지현" 
      }
     ]
}
```