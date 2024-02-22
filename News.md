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
    "sk": [
        {
            "press": "지디넷코리아언론사",                                            // 언론사
            "title": "\"뇌졸중 진단 시간 줄어들까\"…식약처도 인정한 SK C&C AI 솔루션은?",    // 제목
            "url": "https://zdnet.co.kr/view/?no=20240222154513",                // url 링크
            "dsc": "SK C&C가 식품의약품안전처로부터 뇌경색 진단 AI솔루션으로 기술력을 인정 받으며 디지털 헬스케어 솔루션 시장에서 두각을 나타내고 있다. SK C&C는 최근 '메디컬인사이트플러스 뇌경색(Medical Insight+ Brain Infarct)'이 식약처로부터 3등급 의료기기 품목 허가를 받았다고 22일 밝혔다. 이는 지난 2021년 SK...",     // 본문 요약
            "imgUrl": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F092%2F2024%2F02%2F22%2F2322216.jpg&type=f200_200&expire=2&refresh=true"
        },  .....  // 총 10개

     "삼성전자": [
        {
            "press": "한국경제언론사",
            "title": "\"세탁·건조 한 번에\" LG '꿈의 가전' 내놓는다…삼성도 '맞불'",
            "url": "https://www.hankyung.com/article/2024022233911",
            "dsc": "LG전자가 이날 첫선을 보인 데 이어 삼성전자도 곧 내놓기로 한 만큼 의류관리기와 무선청소기에 이은 ‘혁신가전 전쟁 3라운드’가 펼쳐지게 됐다. ○가사 노동 줄여주는 혁신제품 LG전자는 ‘LG 시그니처 세탁건조기’를 22일부터 판매한다고 발표했다. 지난해 9월 독일에서 열린 ‘IFA 2023’에서 처음...",
            "imgUrl": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F015%2F2024%2F02%2F22%2F4951763.jpg&type=f200_200&expire=2&refresh=true"
        },   ......

     "LG": [
        {
            "press": "데일리안언론사",
            "title": "“세탁 끝나면 알아서 건조”…‘LG 시그니처 세탁건조기’ 판매 시작",
            "url": "https://www.dailian.co.kr/news/view/1331099/?sc=Naver",
            "dsc": "LG전자는 세탁부터 건조까지 한 번에 끝내는 ‘꿈의 가전’ LG 시그니처(LG SIGNATURE) 세탁건조기를 22일부터 판매한다고 밝혔다. 신제품은 시작 버튼 하나로 세탁 후 세탁물을 꺼내지 않고 건조까지 마치는 국내 최초 히트펌프 방식 올인원 세탁건조기다. 세탁 및 건조 용량은 각각 25kg, 13kg이다. 제품 하단에는...",
            "imgUrl": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F119%2F2024%2F02%2F22%2F2802207.jpg&type=f200_200&expire=2&refresh=true"
        },   .......
}

```
```json
FAIL { "code" : 400, "message" : "Fail" }
```



