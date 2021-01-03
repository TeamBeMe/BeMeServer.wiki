
# 팔로우하기
```
    POST /friends
```

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|user_id | Int | 팔로우하려는 user의 id | O |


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
|data | Follow|팔로잉 정보|

### Follow
|name | type | description |
|:---:|:---:|:--:|
|follower_id | Int | 팔로워 id (자기 자신)|
|followed_id | Int | 팔로우받은 user 의 id | 



### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "팔로우 성공",
    "data": {
        "follower_id": 3,
        "followed_id": 2
    }
}
```