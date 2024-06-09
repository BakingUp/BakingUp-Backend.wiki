This path goes under `/settings/***`
# Settings page

### Get user info
Get the authenticated user's information

#### URL
`GET /user/getUserInfo`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User’s Id |

EXAMPLE
```json
{
    "user_id": "asdaercaqwvefwq123"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|---------|:-------:|:----------------------------------------------------------:|
| first_name | string | User’s first name |
| last_name | string | User’s last name |
| email | string | User’s email |
| tel | string | User’s telephone number |
| store_name | string | Store name |

EXAMPLE
```json
{
    "first_name": "John",
    "last_name": "Doe",
    "tel": "0123456789",
    "email": "nao.ddd@gmail.com",
    "store_name": "CS Bakery"
}

```

#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400
    "message": "Cannot get the user information."
}
```

***

### Edit user info
Edit the authenticated user's information

#### URL
`PUT /user/editUserInfo`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| first_name | string | User’s first name |
| last_name | string | User’s last name |
| tel | string | User’s telephone number |
| store_name | string | Store name |

EXAMPLE
```json
{
    "user_id": "xafqwtafasfdaf32514asd2",
    "first_name": "John",
    "last_name": "Doe",
    "tel": "0123456789",
    "store_name": "CS Bakery"
  }
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|---------|:-------:|:----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |


EXAMPLE
```json
{
    "status": 200
    "message": "Successfully edit the user information."
}
```

#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400
    "message": "Cannot edit the user information."
}
```

***

### Delete an account
Delete an account 

#### URL
`DELETE /settings/deleteAccount`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully delete an account"
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot delete an account"
}
```

***

### Get language
Get the application language

#### URL
`GET /settings/getLanguage`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| language | string | Language |

EXAMPLE
```json
{
   "status": 200,
   "language": "English"
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot get the language"
}
```

***

### Change language
Change the application language

#### URL
`PUT /settings/changeLanguage`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| language | string | Language |
EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "language": "English"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully change the language"
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot change the language"
}
```

***

### Get fix-cost
Get the fix-cost

#### URL
`GET /settings/getFixCost`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
}
```

#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| rent | double | Rent cost |
| salaries | double | Salaries |
| insurance | double | Insurance cost |
| subscriptions | double | Subscription cost |
| advertising | double | Advertisement cost |
| electricity | double | Electricity cost |
| water | double | Water cost |
| gas | double | Gas cost |
| other | double | Other fix cost |
| note | string | Fix-cost note |

EXAMPLE
```json
{
   "status": 200,
   "rent": 50.2,
   "salaries": 50.2,
   "insurance": 50.2,
   "subscriptions": 50.2,
   "advertising": 50.2,
   "electricity": 50.2,
   "water": 50.2,
   "gas": 50.2,
   "other": 50.2,
   "note": "For Alice",
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot get the fix cost"
}
```

***

### Change fix-cost
Change the fix-cost

#### URL
`PUT /settings/changeFixCost`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| rent | double | Rent cost |
| salaries | double | Salaries |
| insurance | double | Insurance cost |
| subscriptions | double | Subscription cost |
| advertising | double | Advertisement cost |
| electricity | double | Electricity cost |
| water | double | Water cost |
| gas | double | Gas cost |
| other | double | Other fix cost |
| note | string | Fix-cost note |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "rent": 50.2,
   "salaries": 50.2,
   "insurance": 50.2,
   "subscriptions": 50.2,
   "advertising": 50.2,
   "electricity": 50.2,
   "water": 50.2,
   "gas": 50.2,
   "other": 50.2,
   "note": "For Alice",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully change the fix cost"
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot change the fix cost"
}
```

***


### Get color expired icon
Get the color of expired icon

#### URL
`GET /settings/getColorExpired`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| black_expiration_date | int | Black expiration date icon |
| red_expiration_date | int | Red expiration date icon |
| yellow_expiration_date | int | Yellow expiration date icon |

EXAMPLE
```json
{
   "status": 200,
   "black_expiration_date": 4,
   "red_expiration_date": 6,
   "yellow_expiration_date": 8
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot get the color of expiration icon"
}
```

***

### Change color expired icon
Change the color of expired icon

#### URL
`PUT /settings/changeColorExpired`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| black_expiration_date | int | Black expiration date icon |
| red_expiration_date | int | Red expiration date icon |
| yellow_expiration_date | int | Yellow expiration date icon |
EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "black_expiration_date": 4,
   "red_expiration_date": 6,
   "yellow_expiration_date": 8
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully change the color of expiration icon"
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 400,
    "message": "Cannot change the color of expiration icon"
}
```

***
