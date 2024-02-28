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
GET /api/stocks?page=1&limit=10&isKospi200=true?name={name}
```

* Response
```json
SUCCESS 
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

### 3. 개별 종목 수익률 추이
```http
POST /api/stocks/return-trend
```

* Request
```json
{
    "stockItems": [
        {"_id": "65dd38510807af6ff77cabf7"},
        {"_id": "65dd38510807af6ff77cac0f"},
        {"_id": "65dd38510807af6ff77cac05"},
        {"_id": "65dd38510807af6ff77cabf9"},
        {"_id": "65dd38510807af6ff77cac1b"},
        {"_id": "65dd38510807af6ff77cac1d"},
        {"_id": "65dd38510807af6ff77cac19"},
        {"_id": "65dd38510807af6ff77cac25"},
        {"_id": "65dd38510807af6ff77cac53"},
        {"_id": "65dd38510807af6ff77cac39"}
    ],
    "duration": {
        "startDate": "2022-01-01",
        "endDate": "2023-02-01"
    }
}
```

* Response
```json
SUCCESS 
[
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cabf7",
            "code": "282330",
            "name": "BGF리테일"
        },
        "endPrice": 185100,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": -0.08366336633663367
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.008719346049046322
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.06379310344827586
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": 0.1425925925925926
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac0f",
            "code": "097950",
            "name": "CJ제일제당"
        },
        "endPrice": 344000,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": -0.08632138114209828
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": -0.19437939110070257
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": -0.11568123393316196
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": -0.005780346820809248
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac05",
            "code": "000120",
            "name": "CJ대한통운"
        },
        "endPrice": 90100,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": -0.00989010989010989
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.06
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": -0.2131004366812227
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": -0.22327586206896552
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cabf9",
            "code": "138930",
            "name": "BNK금융지주"
        },
        "endPrice": 7080,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": 0.12380952380952381
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.10452418096723869
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.042709867452135494
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": -0.11940298507462686
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac1b",
            "code": "000990",
            "name": "DB하이텍"
        },
        "endPrice": 44950,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": 0.22814207650273224
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.04534883720930233
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.016968325791855202
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": -0.393387314439946
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac1d",
            "code": "139130",
            "name": "DGB금융지주"
        },
        "endPrice": 7790,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": 0.15407407407407409
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.16095380029806258
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.02906208718626156
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": -0.1560130010834236
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac19",
            "code": "005830",
            "name": "DB손해보험"
        },
        "endPrice": 67200,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": 0.05993690851735016
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.1936056838365897
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.04024767801857585
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": 0.11627906976744186
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac25",
            "code": "001040",
            "name": "CJ"
        },
        "endPrice": 82900,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": -0.021251475796930343
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.1418732782369146
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.04408060453400504
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": 0.04408060453400504
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac53",
            "code": "267250",
            "name": "HD현대"
        },
        "endPrice": 61300,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": 0.08687943262411348
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": -0.0016286644951140066
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.08495575221238938
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": 0.28108672936259144
            }
        ]
    },
    {
        "stockItem": {
            "_id": "65dd38510807af6ff77cac39",
            "code": "114090",
            "name": "GKL"
        },
        "endPrice": 20300,
        "returnTrend": [
            {
                "date": "2023-01-02T00:00:00.000Z",
                "rate": 0.08266666666666667
            },
            {
                "date": "2022-11-03T00:00:00.000Z",
                "rate": 0.3951890034364261
            },
            {
                "date": "2022-08-05T00:00:00.000Z",
                "rate": 0.3904109589041096
            },
            {
                "date": "2022-01-28T00:00:00.000Z",
                "rate": 0.5320754716981132
            }
        ]
    }
]
```

