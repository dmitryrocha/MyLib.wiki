# API

### Configurações Gerais[](https://docs.isitsafe.com.br/docs/desenvolvimento/mobile/api/#configura%C3%A7%C3%B5es-gerais)

**Host-Local:** [http://localhost:8080](http://localhost:8080/)

**Repositório**: [https://github.com/dmitryrocha/MyLib](https://github.com/dmitryrocha/MyLib)

## Auth

### Auth Reader

| Endpoint | /reader/auth |
| --- | --- |
| HTTP | POST |
| Authorization | Basic Auth |

**Request**

```json
{
	"username": "john.doe"
	"password": "**********"
}
```

### Auth Employee

| Endpoint | /employee/auth |
| --- | --- |
| HTTP | POST |
| Authorization | Basic Auth |

**Request**

```json
{
	"username": "john.doe"
	"password": "**********"
}
```

## Person

### Find All

| Endpoint | /person |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Find by Id

| Endpoint | /person/{{id}} |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Create

| Endpoint | /person/save |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

### Update

| Endpoint | /person/{{id}} |
| --- | --- |
| HTTP | UPDATE |
| Authorization | Barear Token |

### Delete

| Endpoint | /person/{{id}} |
| --- | --- |
| HTTP | DELETE |
| Authorization | Barear Token |

## Reader

### Get Reader Wishlist

| Endpoint | /reader/wishlist/{{id}} |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Get Reader Rentedlist

| Endpoint | /reader/rented/{{id}} |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Add Book To Wishlist

| Endpoint | /reader/wishlist/ |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

**Request**

```json
{
	"userId": 1
	"bookId": 2
}
```

### Remove Book From Wishlist

| Endpoint | /reader/wishlist/ |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

**Request**

```json
{
	"userId": 1
	"bookId": 2
}
```

## Employee

### Get Employee

| Endpoint | /employee/{{id}} |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

## Book

### Find All

| Endpoint | /book |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Find by Id

| Endpoint | /book/{{id}} |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Create

| Endpoint | /book/save |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

### Update

| Endpoint | /book/{{id}} |
| --- | --- |
| HTTP | UPDATE |
| Authorization | Barear Token |

### Delete

| Endpoint | /book/{{id}} |
| --- | --- |
| HTTP | DELETE |
| Authorization | Barear Token |

### Rent Book

| Endpoint | /book/rent/ |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

**Request**

```json
{
	"userId": 1
	"bookId": 2
}
```

### Return Book

| Endpoint | /book/return/ |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

**Request**

```json
{
	"userId": 1
	"bookId": 2
}
```

## Publishing

### Find All

| Endpoint | /publishing |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Find by Id

| Endpoint | /publishing/{{id}} |
| --- | --- |
| HTTP | GET |
| Authorization | Barear Token |

### Create

| Endpoint | /publishing/save |
| --- | --- |
| HTTP | POST |
| Authorization | Barear Token |

### Update

| Endpoint | /publishing/{{id}} |
| --- | --- |
| HTTP | UPDATE |
| Authorization | Barear Token |

### Delete

| Endpoint | /publishing/{{id}} |
| --- | --- |
| HTTP | DELETE |
| Authorization | Barear Token |