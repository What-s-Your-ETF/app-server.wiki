## Portfolio API
> 해당 API는 토큰 기반 인증 필요 (아래 참고)
* Request Header
```header
Authorization: Bearer <authToken> (주의: Bearer 입력 후 공백을 반드시 입력할 것)
or
Cookie: <cookie>
```

### 1. 포트폴리오 생성
```http
POST /api/portfolios
```

* Request
```json
{
    "name": "My Portfolio",
    "duration": {
        "startDate": "2022-01-01",
        "endDate": "2022-12-31"
    },
    "investAmounts": 1000000,
    "itemCodes": ["000080", "000100", "000120"],
    "weights": [0.3, 0.3, 0.4]
}
```

* Response
```json
SUCCESS 
{
    _id: "65d80657b4b09c5c00e690b4",
    name: "My Portfolio",
    stockItems: [
        {
            item: "65d4857362d0c49dc9cd20d9",
            name: "하이트진로",
            weight: {
                "$numberDecimal": "0.3",
            },
            _id: ~
        },
        ...
    ],
    returnRates: [
        {
            date: "2022-01-01",
            rate: {
            "$numberDecimal": "0.0",
            },
        },
        ...
    ],
    evaluationAmount: {
        "$numberDecimal": "1000000",
    }
    duration: {
        startDate: "2022-01-01",
        endDate: "2022-12-31"
    },
    createdAt: "2022-01-01T00:00:00.000Z",
    updatedAt: "2022-01-01T00:00:00.000Z",
}
```

### 2. 유저의 모든 포트폴리오 조회
```http
GET /api/portfolios
```

* Response
```json
SUCCESS 
[{
    _id: "65d80657b4b09c5c00e690b4",
    name: "My Portfolio",
    stockItems: [
        {
            item: "65d4857362d0c49dc9cd20d9",
            name: "하이트진로",
            weight: {
                "$numberDecimal": "0.3",
            },
            _id: ~
        },
        ...
    ],
    returnRates: [
        {
            date: "2022-01-01",
            rate: {
            "$numberDecimal": "0.0",
            },
        },
        ...
    ],
    evaluationAmount: {
        "$numberDecimal": "1000000",
    }
    duration: {
        startDate: "2022-01-01",
        endDate: "2022-12-31"
    },
    createdAt: "2022-01-01T00:00:00.000Z",
    updatedAt: "2022-01-01T00:00:00.000Z",
}, ...
]
```

### 3. 유저의 포트폴리오 조회 (by portfolidId)
```http
GET /api/portfolios/{porfolioId}
```

* Response
```json
SUCCESS 
{
    _id: "65d80657b4b09c5c00e690b4",
    name: "My Portfolio",
    stockItems: [
        {
            item: "65d4857362d0c49dc9cd20d9",
            weight: {
                "$numberDecimal": "0.3",
            },
            _id: ~
        },
        ...
    ],
    returnRates: [
        {
            date: "2022-01-01",
            rate: {
            "$numberDecimal": "0.0",
            },
        },
        ...
    ],
    evaluationAmount: {
        "$numberDecimal": "1000000",
    }
    duration: {
        startDate: "2022-01-01",
        endDate: "2022-12-31"
    },
    createdAt: "2022-01-01T00:00:00.000Z",
    updatedAt: "2022-01-01T00:00:00.000Z",
}
```

