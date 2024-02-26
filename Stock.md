## Stock API

### 1. 테마별 시세 상위/하위 10개 종목 조회
```http
GET /api/stocks/themes/rank?ordering={ordering}
{ordering}: desc(상위), asc(하위)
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

