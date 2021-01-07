
# 최근 활동 가져오기
```
    GET /users/activities
```

<img src="https://images.velog.io/images/jujube0/post/650222ef-29c1-48ad-a970-2c6c02f1d50c/image.png" height="500px">

## Request Header 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|token | String | 토큰 | O |


## Request Query 
|name | type | description | required |
|:---:|:---:|:---:|:---:|
|page | Int | 페이지 (default-1) | X |


## Response
|name | type | description |
|:---:|:---:|:--:|
|status|Int||
|success|Boolean||
|message|String||
|data | Data |  |

### Data
|name | type | description |
|:---:|:---:|:--:|
|page_len| Int | 페이지 총 수 |
|activities | Array | Activity, 활동들 리스트 |

### Activity
|name | type | description |
|:---:|:---:|:--:|
|type | String | comment - 댓글, cocomment-대댓글, follow-팔로우|
|user_id | Int | | 
|question_title| String |연관된 질문 내용, follow 타입일 경우 null|
|user_nickname | String||
|profile_img | String ||
|createdAt | String |생성 시기|


### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "최근 활동 가져오기 성공",
    "data": {
        "page_len": 1,
        "activities": [
            {
                "type": "cocomment",
                "user_id": 16,
                "question_title": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "user_nickname": "망바",
                "profile_img": null,
                "createdAt": "2021-01-06T10:04:52.000Z"
            },
            {
                "type": "cocomment",
                "user_id": 16,
                "question_title": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "user_nickname": "망바",
                "profile_img": null,
                "createdAt": "2021-01-06T10:04:52.000Z"
            },
            {
                "type": "comment",
                "user_id": 16,
                "question_title": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "user_nickname": "망바",
                "profile_img": null,
                "createdAt": "2021-01-06T07:18:39.000Z"
            },
            {
                "type": "follow",
                "user_id": 3,
                "user_nickname": "neity16",
                "profile_img": null,
                "question_title": null,
                "createdAt": "2021-01-04T13:39:25.000Z"
            },
            {
                "type": "comment",
                "user_id": 1,
                "question_title": "최근 꾼 꿈 중에 기억에 남는 것은 무엇인가요?",
                "user_nickname": "wlgus3",
                "profile_img": null,
                "createdAt": "2021-01-03T16:42:05.000Z"
            }
        ]
    }
}
```