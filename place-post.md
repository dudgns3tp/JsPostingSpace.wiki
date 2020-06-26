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
            "맛집"
        ],
        "imageUrl": [
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1593196179280.png"
        ],
        "createdDateTime": "2020/06/27 03:26:17",
        "stations": [
            "동대문역"
        ],
        "tagList": [
            "맛있는",
            "저렴한"
        ],
        "see": 0,
        "likePlace": 0,
        "bookMark": 0,
        "comments": [],
        "_id": "5ef63e93f4a8c02aace6eb79",
        "placeName": "엽기떡볶이",
        "description": "맛집이에요~",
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

