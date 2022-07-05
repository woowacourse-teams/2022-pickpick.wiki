# 메시지 목록 조회

### HTTP request

- GET {host}/api/messages?page={}&size={} HTTP/1.1

- Accept: application/json

- Host: localhost:8080

<br><br>

### HTTP response

```json
HTTP/1.1 200 OK
{
    "messages": [
        {
            "id": 1, // 줍줍 DB 식별자
            "userId": 1, // 줍줍 DB 식별자
            "username": "rich",
            "userThumbnail": "https://~~~",
            "text": "test message",
            "postedDate": "2022-07-04T14:56:58.972493",
            "modifiedDate": "2022-07-04T14:56:58.972493"
        },
        {
         ...
        }
    ]
}
```