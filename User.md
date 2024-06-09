This path goes under `/user/***`
# Profile page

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
    "user_id": "asdaercaqwvefwq123",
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
| production_queue | Object[] | Preorder queue of customer |

EXAMPLE
```json
{
    "first_name": "John",
    "last_name": "Doe",
    "tel": "0123456789",
     "email": "nao.ddd@gmail.com",
    "store_name": "CS Bakery"
    "production_queue": [
       {
         "order_index": 1,
         "name":"strawberry_shortcake",
         "quantity": 10,
         "pick_up_date": "12/06/2024"
       }
    ]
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

