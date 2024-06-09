This path goes under `/settings/***`
# Settings page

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
