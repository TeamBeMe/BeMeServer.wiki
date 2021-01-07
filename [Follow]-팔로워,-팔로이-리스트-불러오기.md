
# 팔로워, 팔로이 리스트 불러오기
```
    GET /follow
```

<img src="https://images.velog.io/images/jujube0/post/7046e5c7-7bf8-40ad-a287-644de02a7c12/image.png" height="500px">
<img src="https://images.velog.io/images/jujube0/post/de9befbd-195b-47ef-a5ec-7d2d8315f484/image.png" height="500px">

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
|data |Data|팔로잉 정보|

`followers` : 나를 팔로잉한 사람들 리스트

`followees` : 내가 팔로우한 사람들 리스트


### Data
|name | type | description |
|:---:|:---:|:--:|
| followers | Array | user |
| followees | Array | user | 

### user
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