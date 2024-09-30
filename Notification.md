### Get all notification
Get all notification of the user

#### URL
`GET /noti/getAllNotifications`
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
         "is_read": false,
         "noti_type": "ingredient"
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

### Create a new notification
Create a new notification

#### URL
`POST /noti/createNotification`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| title | string | Title of the notification |
| message | string | Message that shows content of the notification |
| created_at | dateTime | TimeStamp when the notification is created |
| is_read | boolean | Status to show whether the notification is read or not |
| noti_type | enum | notification type |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "title": "Expiration date approaching",
   "message": "Your flour batch F1 will expire in 2 days!",
   "created_at": "2024-04-16T01:34:00.000Z",
   "is_read": false,
   "noti_type": "ingredient"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | String| Message that shows the result of the request |


EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully add a new notification."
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
    "message": "Cannot add a new notification."
}
```

***

### Delete a notification
Delete an existing notification

#### URL
`DELETE /noti/deleteNotification`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| noti_id | string | Notification id |

EXAMPLE
```json
{
   "noti_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | String| Message that shows the result of the request |


EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully delete a notification."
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
    "message": "Cannot delete a notification."
}
```

***

### Read a notification
Read a notification message

#### URL
`PUT /noti/readNotification`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| noti_id | string | Notification id |

EXAMPLE
```json
{
   "noti_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | String| Message that shows the result of the request |


EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully update the read status of the notification."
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
    "message": "Cannot update the read status of the notification."
}
```

***

### Read all notifications
Read all notification messages

#### URL
`PUT /noti/readAllNotification`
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
| message | String| Message that shows the result of the request |


EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully update the read status of all the notifications."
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
    "message": "Cannot update the read status of all the notifications."
}
```