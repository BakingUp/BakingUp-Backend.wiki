This path goes under `/settings/***`
# Settings page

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