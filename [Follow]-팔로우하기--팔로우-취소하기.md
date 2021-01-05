
# 팔로우하기
```
    PUT /follow
```

<img src="https://images.velog.io/images/jujube0/post/32c5f426-df37-4fcf-b6c1-19cd6542e18f/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/534bc542-ef24-467b-8961-309fc2a3fb24/image.png" height="500px">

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