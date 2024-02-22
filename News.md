## 1. News API
### 1.1. 기사 가져오기
```http
POST api/news/getnews
```

* Request
```json
{
"keyword" : ["삼성전자", "LG", "SK"],          // 검색어 키워드. Ex) 기업명. 시간남으면 관련 키워드까지
"day" : "2024.01.01",         //  검색할 날짜. Ex) YYYY.MM.DD 형식.
}
```

* Response
```json
SUCCESS {
        "press": "한국경제언론사",                                       // 언론사
        "title": "[단독] 中에 반도체 기술유출…삼성전자 전 직원 구속기소",        // 제목
        "url": "https://www.hankyung.com/article/202401030021i",     // url 링크
        "dsc": "중국 경쟁사에 반도체 핵심 기술을 무단으로 넘긴 전직 삼성전자 직원과 삼성전자 협력사 팀장이 재판에 넘겨졌다. 3일 법조계에 따르면 서울중앙지검 정보기술범죄수사부(부장검사 이춘)는 국가핵심기술인 18나노급 D램 반도체 공정 정보를 중국의 최대 D램 제조기업인 창신메모리(CXMT)에 무단으로 넘긴...",     // 내용
        "imgUrl": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F015%2F2024%2F01%2F03%2F4932594.jpg&type=f200_200&expire=2&refresh=true"
    }
```
```json
FAIL { "code" : 400, "message" : "Fail" }
```



