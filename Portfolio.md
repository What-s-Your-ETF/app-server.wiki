## 1. Portfolio API
### 1.1. 포트폴리오 생성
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

### 1.1. 포트폴리오 조회
```http
GET /api/portfolios
```

* Request
```header
Authorization: Bearer <authToken>
or
Cookie: <cookie>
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