# Heart

## 좋아요 표현

| 메소드 | 경로                          | 설명        |
| ------ | ----------------------------- | ----------- |
| POST   | /heart/{userIdx}/{contentIdx} | 좋아요 표현 |



### 요청헤더

```http
Content-Type : application/json
```



### 응답 바디

#### 좋아요 성공

```json
{
    "status": 200,
    "message": "좋아요 성공",
    "data": null
}
```

