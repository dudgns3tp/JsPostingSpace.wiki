### 

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
|POST    | /place/post| image array test|
|ex|13.125.22.166:3000/place/post/|요청예시|


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/x-www-form-urlencoded"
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
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593161199797.png",
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593161199798.png"
        ],
        "createdDateTime": "2020-06-26T08:46:27.629Z",
        "tagList": [
            "맛있는",
            "저렴한"
        ],
        "see": 0,
        "likePlace": 0,
        "bookMark": 0,
        "comments": [],
        "_id": "5ef5b5ef5613732408ac1890",
        "stations": [
            {
                "_id": "5ef5b5ef5613732408ac1891",
                "lineNumber": "1",
                "stationName": "서동탄역"
            },
            {
                "_id": "5ef5b5ef5613732408ac1892",
                "lineNumber": "1",
                "stationName": "병점역"
            }
        ],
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

