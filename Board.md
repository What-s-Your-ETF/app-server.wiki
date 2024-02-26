## 1. User API  
### 1.1. 게시판 리스트
```http
GET api/board
```

* Request


* Response
```json
SUCCESS { "title" : "제목입니다",
          "content" : "내용이에요~",
          "nickname" : "승준짱짱맨",
          "createdAt" : "2024.01.22 ....." },      // 보드 리스트
                .
                .
                .
```
```json
FAIL { error }
```

### 1.2. 상세페이지
```http
GET api/board/:id
```

* Request


* Response
```json
SUCCESS { "title" : "제목입니다",
          "content" : "내용이에요~",
          "nickname" : "승준짱짱맨",
          "createdAt" : "2024.01.22 ....." },      // 상세페이지 데이터
```
```json
FAIL { "code" : 400, "message" : "Fail" }
```

### 1.3. 게시글 등록
```http
POST api/board
```

* Request
```json
        { "title" : "입력 할 제목",
          "content" : "입력 할 내용",
          "nickname" : "승준짱짱맨" }
```

* Response
```json
SUCCESS { "title" : "입력 할 제목",
          "content" : "입력 할 내용",
          "nickname" : "승준짱짱맨" ,
          "createdAt" : "2024.01.22 ...."}
```
```json
FAIL { error }
```


### 1.4. 게시글 수정
```http
PUT api/board/:boardid
```

* Request
```json
        { "title" : "수정 할 제목",
          "content" : "수정 할 내용",
          "nickname" : "승준짱짱맨" , }
```

* Response
```json
SUCCESS 
         { "title" : "수정 할 제목",
          "content" : "수정 할 내용",
          "nickname" : "승준짱짱맨" , 
          "createdAt" : "2024.01.22 ....."}
```
```json
   
FAIL      

```json
        { error }
```

### 1.5. 게시글 삭제
```http
DELETE api/board/:boardid
```

* Request
```json

```

* Response
```json

SUCCESS 

```
```json
   
FAIL      

```json
        { error }
```
