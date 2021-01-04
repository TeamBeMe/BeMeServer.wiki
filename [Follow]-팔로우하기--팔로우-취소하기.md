
# 팔로우하기
```
    PUT /follow
```

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|user_id | Int | 팔로우하려는/취소하려는 user의 id | O |


### Sample


```js
{
    "user_id":3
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
    "message": "팔로우 취소 성공"
}
```

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "팔로우 성공"
}
```