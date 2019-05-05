# 추억팔이_URI



## User

| 메소드 | 경로        | 설명        |
| ------ | ----------- | ----------- |
| POST   | /user/login | 로그인      |
| POST   | /user/join  | 회원가입    |
| GET    | /user/point | 포인트 조회 |



## Content

| 메소드 | 경로                  | 설명                      |
| ------ | --------------------- | ------------------------- |
| GET    | /content/keyword      | 키워드 조회               |
| GET    | /content/{keywordIdx} | 키워드별 게시글 목록 조회 |
| GET    | /content/{contentIdx} | 게시글 상세 조회          |
| POST   | /content              | 게시글 작성               |



## Comment

| 메소드 | 경로     | 설명      |
| ------ | -------- | --------- |
| GET    | /comment | 댓글 조회 |
| POST   | /comment | 댓글 작성 |



## Heart

| 메소드 | 경로                | 설명        |
| ------ | ------------------- | ----------- |
| POST   | /heart/{contentIdx} | 좋아요 표현 |
| DELETE | /heart/{contentIdx} | 좋아요 취소 |
