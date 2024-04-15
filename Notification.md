### Get all notification
Get all notification of the user

#### URL
`GET /noti/getAllNoti`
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
| notis | Object[] | Notification data |


EXAMPLE
```json
{
   "status": 200,
   "notis": [
      {
         "title": "Expiration date approaching",
         "message": "Your flour batch F1 will expire in 2 days!",
         "created_at": "2024-04-16T01:34:00.000Z",
         "is_read": false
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
    "status": 400,
    "message": "Cannot get all notifications of the user."
}
```

***