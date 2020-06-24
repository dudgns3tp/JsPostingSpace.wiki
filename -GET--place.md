### 

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
|GET    | /place| 그냥 테스트|
|ex|13.125.22.166/place|요청예시|


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body
```json
<empty>
```


--- 

#### ㅤ
## Response

### < Success > statusCode 200
```json
{
    "message": "전체 장소 조회 성공",
    "data": {
        "place": [
            {
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592827690706.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592827690708.png"
                ],
                "tagList": [
                    "맛있는",
                    "저렴한"
                ],
                "placeName": "우리집"
            },
            {
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592827740559.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592827740560.png"
                ],
                "tagList": [
                    "맛있는",
                    "저렴한"
                ],
                "placeName": "우리집"
            },
            {
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592843633933.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592843633938.png"
                ],
                "tagList": [
                    "맛있는",
                    "저렴한"
                ],
                "placeName": "우리집"
            },
            {
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592908921888.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592908921890.png"
                ],
                "tagList": [
                    "맛있는",
                    "저렴한"
                ],
                "placeName": "우리집"
            },
            {
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592912951291.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592912951292.png"
                ],
                "tagList": [
                    "맛있는",
                    "저렴한"
                ],
                "placeName": "우리집"
            },
            {
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593001289096.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593001289097.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593001289118.png",
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593001289131.png"
                ],
                "tagList": [
                    "맛있는",
                    "저렴한"
                ],
                "placeName": "우리집"
            }
        ]
    }
}
```




### < Fail > statusCode 500
```json
{
    "message": "서버에러"
}
```

