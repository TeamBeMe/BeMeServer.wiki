#  아이디 검색
```
    GET /users/search/?query&range
```
<img width="279" alt="스크린샷 2021-01-07 오후 11 01 27" src="https://user-images.githubusercontent.com/59338503/103901363-6471cf80-513c-11eb-938a-7d322966042a.png" style="zoom:90%;" > <img width="248" alt="스크린샷 2021-01-07 오후 11 01 43" src="https://user-images.githubusercontent.com/59338503/103901368-66d42980-513c-11eb-9ddf-d22dbb86cbc9.png">


팔로잉&팔로워	/	전체	=> 	온전한 아이디를 검색해야 함

## Request Header 
| name  |  type  | description | required |
| :---: | :----: | :---------: | :------: |
| token | String |    토큰     |    O     |

## Request Query 
| name  |  type  |          description          | required |
| :---: | :----: | :---------------------------: | :------: |
| query | String |         검색할 닉네임         |    O     |
| range | String | all-전체(default)/ follower-내 팔로워 중 검색 / followee- 내가 팔로우 한 사람들 중 검색 |    X     |

## Sample
`/users/search?query=iOS1&range=follower`


## Response
|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |
|  data   |  User   |  검색 결과  |

### User
|    name     |  type   |            description             |
| :---------: | :-----: | :--------------------------------: |
|     id      |   Int   |            사용자의 id             |
|  nickname   | String  |       검색한 사용자의 닉네임       |
| profile_img |  String   |    검색한 사용자의 프로필 사진     |
| is_followed | boolean | 검색한 사용자를 팔로우 하고 있으면 true |



### Sample

```javascript
// 검색결과 없을 때
{
    "status": 200,
    "success": true,
    "message": "아이디 검색 성공",
    "data": null
}

// 검색 결과 있을 때
{
    "status": 200,
    "success": true,
    "message": "아이디 검색 성공",
    "data": {
        "id": 2,
        "nickname": "iOS1",
        "profile_img": "https://2020-sopt-27.s3.ap-northeast-2.amazonaws.com/images/origin/1610099337705.jpeg",
        "is_followed": false
    }
}
```