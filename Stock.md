## Stock API

### 1. 테마별 시세 상위/하위 10개 종목 조회
```http
GET /api/stocks/themes/rank?ordering={ordering}
(ordering: desc(상위), asc(하위))
```

* Response
```json
SUCCESS 
[
    {
        "name": "뉴로모픽 반도체",
        "volatility": 6.84,
        "lead1": "앤씨앤",
        "lead2": "에이직랜드"
    },
    {
        "name": "모더나(MODERNA)",
        "volatility": 3.85,
        "lead1": "엔투텍",
        "lead2": "에스티팜"
    },
    {
        "name": "K-뉴딜지수(바이오)",
        "volatility": 3.21,
        "lead1": "알테오젠",
        "lead2": "셀트리온제약"
    },
    {
        "name": "손해보험",
        "volatility": 2.89,
        "lead1": "한화손해보험",
        "lead2": "흥국화재"
    },
    {
        "name": "영화",
        "volatility": 2.62,
        "lead1": "아센디오",
        "lead2": "쇼박스"
    },
    {
        "name": "마리화나(대마)",
        "volatility": 2.5,
        "lead1": "EDGC",
        "lead2": "한국비엔씨"
    },
    {
        "name": "코로나19(렘데시비르)",
        "volatility": 2.38,
        "lead1": "에스티팜",
        "lead2": "비씨월드제약"
    },
    {
        "name": "비만치료제",
        "volatility": 2.13,
        "lead1": "펩트론",
        "lead2": "올릭스"
    },
    {
        "name": "코로나19(나파모스타트)",
        "volatility": 2.06,
        "lead1": "펩트론",
        "lead2": "종근당바이오"
    },
    {
        "name": "바이오시밀러(복제 바이오의약품)",
        "volatility": 1.85,
        "lead1": "알테오젠",
        "lead2": "삼천당제약"
    }
]
```

### 2. 종목 조회
```http
GET /api/stocks?page=1&limit=10&isKospi200=true
```

* Response
```json
SUCCESS 
```
{
    "docs": [
        {
            "_id": "65dd38510807af6ff77cac45",
            "code": "006360",
            "name": "GS건설",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac3b",
            "code": "383220",
            "name": "F&F",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac41",
            "code": "078930",
            "name": "GS",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac47",
            "code": "007070",
            "name": "GS리테일",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac6b",
            "code": "011200",
            "name": "HMM",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38520807af6ff77cac8f",
            "code": "003620",
            "name": "KG모빌리티",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac73",
            "code": "175330",
            "name": "JB금융지주",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38520807af6ff77cac89",
            "code": "105560",
            "name": "KB금융",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac5f",
            "code": "329180",
            "name": "HD현대중공업",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        },
        {
            "_id": "65dd38510807af6ff77cac5d",
            "code": "267260",
            "name": "HD현대일렉트릭",
            "market": "kospi",
            "isKospi200": true,
            "__v": 0
        }
    ],
    "totalDocs": 200,
    "limit": 10,
    "totalPages": 20,
    "page": 2,
    "pagingCounter": 11,
    "hasPrevPage": true,
    "hasNextPage": true,
    "prevPage": 1,
    "nextPage": 3
}
```

