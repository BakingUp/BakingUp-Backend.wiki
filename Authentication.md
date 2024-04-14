This path goes under `/auth/***`
# Register page

### Register a user account

#### URL
`POST /auth/register`
#### REQUEST BODY

| Parameter | Type | Description |
|---------|:-----:|:------------------------------------:
| user_id | string | User id
| first_name | string | First name of the user |
| last_name |  string | Last name of the user |
| tel |  string | Telephone number of the user |
| store_name |  string | Store name |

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
`201` (Created)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 201
    "message": "Successfully create a new user."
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
    "message": "Cannot create a new user."
}
```
***
# Profile page

### Edit user info
Edit the authenticated user's information

#### URL
`PUT /auth/editUserInfo`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| first_name | string | User’s first name |
| last_name | string | User’s last name |
| tel | string | User’s telephone number |
| store_name | string | Store name |

EXAMPLE
```json
{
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