## 1. Auth API
### 1.1. 가입
```http
POST user/signup
```

* Request
```json
{
"email" : "aaa111@naver.com",
"password" : "bbbb2222",       // 8자리 이상
"name" : "홍길동",
"nickname" : "홍길동짱짱맨"
}
```

* Response
```json
SUCCESS { "code" : 201, 
        {"_id": "65d5a600a9060b15bfb9dacf",
         "email": "wwy00@naver.com",
         "name": "홍길동",
         "nickname": "홍길동짱짱맨",
         "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NWQ1YTYwMGE5MDYwYjE1YmZiOWRhY2YiLCJlbWFpbCI6Ind3eTAwQG5hdmVyLmNvbSIsIm5hbWUiOiLsi6DsnZjsp4QiLCJuaWNrbmFtZSI6InRvbWtpZCIsImlhdCI6MTcwODUwMDYwNSwiZXhwIjoxNzA4NzU5ODA1fQ.2VMMUiw7cW_L0ZyLjqxecXZ1f2317F4caBGpnqpiXMk"} }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 1.2. 로그인
```http
POST api/users/login
```

* Request
```json
{
"id" : "abc",
"password" : " "
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```


