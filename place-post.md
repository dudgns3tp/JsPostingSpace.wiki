### 

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
|POST    | /place/post| image array test|
|ex|13.125.22.166:3000/place/post/|요청예시|


### ㅤ
## Request Header

```json
{
    "Content-Type": "multipart/form-data"
}
```

### ㅤ
## Request Body
```json
{
   image:"개수제한 없는데 너무 많이 넣지 맙시다"
}
```


--- 

#### ㅤ
## Response

### < Success > statusCode 200
```json
{
    "message": "플레이스 업로드 완료",
    "result": {
        "location": {
            "latitude": "63.23562123",
            "longitude": "12.2346641"
        },
        "category": [
            "cafe",
            "PCRoom"
        ],
        "imageUrl": [
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592809261033.png",
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592809261034.png",
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1592809261069.png"
        ],
        "createdDateTime": "2020-06-22T07:00:30.099Z",
        "stations": [
            "서동탄역",
            "병점역",
            "동탄역"
        ],
        "tagList": [
            "맛있는",
            "저렴한"
        ],
        "see": 0,
        "likePlace": 0,
        "commentsCount": 0,
        "comments": [],
        "_id": "5ef0572e0121c0644d43cb57",
        "placeName": "우리집",
        "description": "테스트",
        "upLoader": "최영훈",
        "_somethingElse": 0
    }
}
```




### < Fail > statusCode 400
```json
{
    "message": "이미지를 첨부해주세요"
}
```

