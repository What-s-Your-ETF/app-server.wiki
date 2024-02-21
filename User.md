## 1. Auth API
### 1.1. 가입
```http
POST api/users
```

* Request
```json
{
"id" : "abc",
"password" : "123123",
"email" : "example@gmail.com",
"name" : "홍길동",
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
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


