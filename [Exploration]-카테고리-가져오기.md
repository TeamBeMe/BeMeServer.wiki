
# 카테고리 가져오기
```
    GET /exploration/category
```
<img src="https://images.velog.io/images/jujube0/post/a1338e34-bd5f-4fa6-a80f-583795a06e51/image.png" height="500px">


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
|data | List | Category |

### Category
|name | type | description |
|:---:|:---:|:--:|
|id | Int | 카테고리 id|
|name | String | 카테고리 이름|



### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "카테고리 가져오기 성공",
    "data": [
        {
            "id": 1,
            "name": "일상"
        },
        {
            "id": 2,
            "name": "가치관"
        },
        {
            "id": 3,
            "name": "이야기"
        },
        {
            "id": 4,
            "name": "사랑"
        }
    ]
}
```