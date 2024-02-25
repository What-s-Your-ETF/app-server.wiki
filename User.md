## 1. User API  (기존 회원)
### 1.1. 가입
```http
POST api/user/signup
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
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 400, "message" : "Fail" }
```

### 1.2. 로그인
```http
POST api/user/login
```

* Request
```json
{
"email" : "aaa111@naver.com",
"password" : "bbbb2222"         //8자리이상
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
FAIL { "code" : 400, "message" : "Fail" }
```

### 1.3. 로그아웃
```http
POST api/user/logout
```

* Request

* Response
```json
SUCCESS { "code" : 200, 
        {"message" : "success"} }
```
```json
FAIL { "code" : 400, "message" : "fail" }
```



## 2. User API  (카카오 회원)
### 2.1. 가입 & 회원가입
```http
GET api/kakao
```

* Request
```json

```

* Response
```json
SUCCESS 
{ "message" : "success",
  "email":"wwy00@naver.com",
  "name":"신의진",
  "nickname":"신의진", 
  "authToken" : {kakao token 값}
  "redirect_url": "http://localhost:3001/admin/dashboard"}    
```
```json
   
FAIL      // 서버에서 적접 브라우저 컨트롤. 
  alert("서버 에러 입니다. 문의 부탁드립니다.");        // 에러상황.
  alert("다른 방식으로 가입하셨습니다. 로그인을 확인해주세요.");       // 카카오 외의 가입회원(페이지로 직접 회원 가입한 경우) 일때
