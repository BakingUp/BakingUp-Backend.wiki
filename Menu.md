This path goes under `/menu/***`
# Menu page

### Get menu info
Get a menu info

#### URL
`GET /menu/info`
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
| status | int | Response status code |
| first_name | string | First name of the user |
| last_name | string | Last name of the user |

EXAMPLE
```json
{
    "status": 200,
    "first_name": "Orathai"
    "last_name": "Pornipha"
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
    "message": "Cannot get the menu bar information."
}
```

***
