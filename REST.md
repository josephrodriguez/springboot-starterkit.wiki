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

> ## GET - Query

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