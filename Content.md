# Content

## 키워드 조회 

| 메소드 | 경로             | 설명        |
| ------ | ---------------- | ----------- |
| GET    | /content/keyword | 키워드 조회 |



### 요청헤더

```http
Content-Type : application/json
```



### 응답 바디

#### 조회 성공

```json
{
    "status": 200,
    "message": "키워드 조회 성공",
    "data": [
        {
            "keywordIdx": 1,
            "content": "MP3",
            "endDate": null
        },
        {
            "keywordIdx": 2,
            "content": "불량식품",
            "endDate": null
        },
        {
            "keywordIdx": 3,
            "content": "체육대회",
            "endDate": null
        },
        {
            "keywordIdx": 4,
            "content": "야자",
            "endDate": null
        }
    ]
}
```



## 키워드별 게시글 목록 조회

| 메소드 | 경로                          | 설명                      |
| ------ | ----------------------------- | ------------------------- |
| GET    | /content/keyword/{keywordIdx} | 키워드별 게시글 목록 조회 |



### 요청헤더

```http
Content-Type : application/json
```



### 응답 바디

#### 조회 성공

```json
{
    "status": 200,
    "message": "게시글 목록 조회 성공",
    "data": [
        {
            "contentIdx": 1,
            "userIdx": 6,
            "keywordIdx": 1,
            "createdAt": "2019-05-06T04:04:50",
            "name": "test",
            "content": "test입니당",
            "heartCount": 0,
            "commentCount": 0
        }
    ]
}
```

#### 



## 게시글 상세 조회

| 메소드 | 경로                  | 설명             |
| ------ | --------------------- | ---------------- |
| GET    | /content/{contentIdx} | 게시글 상세 조회 |



### 요청헤더

```http
Content-Type : application/json
```



### 응답 바디

#### 조회 성공

```json
{
    "status": 200,
    "message": "게시글 조회 성공",
    "data": {
        "contentIdx": 1,
        "userIdx": 6,
        "keywordIdx": 1,
        "createdAt": "2019-05-06T04:04:50",
        "name": "test",
        "content": "test입니당",
        "heartCount": 0,
        "commentCount": 0
    }
}
```

#### 



## 게시글 작성

| 메소드 | 경로     | 설명        |
| ------ | -------- | ----------- |
| POST   | /content | 게시글 작성 |



### 요청헤더

```http
Content-Type : application/json
```



### 요청 바디

```json
{
    "userIdx": 6,
    "keywordIdx": 1,
    "name": "test",
    "content": "test입니당"
}
```

#### 

### 응답 바디

#### 작성 성공

```json
{
    "status": 200,
    "message": "게시글 추가 성공",
    "data": null
}
```

#### 