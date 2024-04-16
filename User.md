This path goes under `/user/***`
# Profile page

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