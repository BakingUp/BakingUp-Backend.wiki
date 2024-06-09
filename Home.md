This path goes under `/home/***`
# Home page

### Get unread notification amount

Get unread notification amount of user

#### URL
`GET /home/getUnreadNoti`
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
| unread_noti_amount|int | Unread notification amount|


EXAMPLE
```json
{
   "status": 200,
   "notis": [
      {
         "status": 200,
         "unread_noti_amount": 20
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
    "message": "Cannot get unread notification amount."
}
```

***
