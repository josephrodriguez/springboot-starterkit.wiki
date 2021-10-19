The application uses an embedded Tomcat server running on Docker container. The default port is 8080.

## GET - Search

**Request:**
```
GET http://localhost:8080/api/documents/271636001
```

**Response:**
```
{
    "code": "271636001",
    "codeListCode": "ZIB001",
    "source": "ZIB",
    "displayValue": "Polsslag regelmatig",
    "longDescription": "The long description is necessary",
    "fromDate": "2019-01-01",
    "toDate": null,
    "sortingPriority": 1
}
```

> ## GET - All

**Request:**
```
GET http://localhost:8080/api/documents
```

**Response:**
```
[
    {
        "code": "271636001",
        "codeListCode": "ZIB001",
        "source": "ZIB",
        "displayValue": "Polsslag regelmatig",
        "longDescription": "The long description is necessary",
        "fromDate": "2019-01-01",
        "toDate": null,
        "sortingPriority": 1
    }
]

> ## POST

**Request:**
```
POST http://localhost:8080/api/documents/
Content-Type: application/json

{
  "code": "415945006",
  "codeListCode": "ZIB003",
  "source": "ZIB",
  "displayValue": "Orale temperatuur (onder de tong)",
  "longDescription": "",
  "fromDate": "2019-01-01",
  "toDate": null,
  "sortingPriority": 2
}

```

**Response:**
```
{
  "code": "415945006",
  "codeListCode": "ZIB003",
  "source": "ZIB",
  "displayValue": "Orale temperatuur (onder de tong)",
  "longDescription": "",
  "fromDate": "2019-01-01",
  "toDate": null,
  "sortingPriority": 2
}
```