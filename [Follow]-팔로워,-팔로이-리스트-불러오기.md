
# 팔로워, 팔로이 리스트 불러오기
```
    GET /follow
```

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | followers, followees|팔로잉 정보|

`followers` : 나를 팔로잉한 사람들 리스트

`followees` : 내가 팔로우한 사람들 리스트

### followers, followees
|name | type | description |
|:---:|:---:|:--:|
|id | Int | user id|
|nickname | String | | 
|profile_img| String | |


### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "팔로워, 팔로이 가져오기 성공",
    "data": {
        "followers": [
            {
                "id": 3,
                "nickname": "neity16",
                "profile_img": null
            }
        ],
        "followees": [
            {
                "id": 1,
                "nickname": "wlgus3",
                "profile_img": null
            }
        ]
    }
}
```