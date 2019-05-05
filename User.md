# User

## 회원가입 

| 메소드 | 경로       | 설명     |
| ------ | ---------- | -------- |
| POST   | /user/join | 회원가입 |



### 요청헤더

```http
Content-Type : application/json
```



### 요청 바디 

```json
{
    "email": "test12@naver.com",
    "password": "123",
    "nickname": "song12",
    "sex": 1
}      
```



### 응답 바디

#### 회원 가입 성공

```json
{
    "status": 201,
    "message": "회원 가입 성공",
    "data": null
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



## 로그인

| 메소드 | 경로        | 설명   |
| ------ | ----------- | ------ |
| POST   | /user/login | 로그인 |



### 요청헤더

```http
Content-Type : application/json
```



### 요청 바디 

```json
{
    "email": "test1212@naver.com",
    "password": "123123112"
}     
```



### 응답 바디

#### 로그인 성공

```json
{
    "status": 200,
    "message": "로그인 성공",
    "data": 9
}
```

#### 

## 포인트 조회

| 메소드 | 경로                  | 설명        |
| ------ | --------------------- | ----------- |
| GET    | /user/point/{userIdx} | 포인트 조회 |



### 요청헤더

```http
Content-Type : application/json
```



### 응답 바디

#### 조회 성공

```json
{
    "status": 200,
    "message": "포인트 조회 성공",
    "data": 5
}
```

