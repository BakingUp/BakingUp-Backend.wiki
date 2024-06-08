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
| device_token | string | device token used to specify that the user uses which device |

EXAMPLE
```json
{
    "user_id": "xafqwtafasfdaf32514asd2",
    "first_name": "John",
    "last_name": "Doe",
    "tel": "0123456789",
    "store_name": "CS Bakery",
    "device_token": "xafqwtafasfdaf32514sde"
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

### add a device token

#### URL
`POST /auth/addDeviceToken`
#### REQUEST BODY

| Parameter | Type | Description |
|---------|:-----:|:------------------------------------:
| user_id | string | User id |
| device_token | string | device token of user device |

EXAMPLE
```json
{
    "user_id": "xafqwtafasfdaf32514asd2",
    "device_token": "xafqwtafasfdaf32514asc3",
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
    "message": "Successfully add a device token."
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
    "message": "Cannot add a device token."
}
```
***

### delete a device token

#### URL
`DELELE /auth/deleteDeviceToken`
#### REQUEST BODY

| Parameter | Type | Description |
|---------|:-----:|:------------------------------------:
| user_id | string | User id |
| device_token | string | device token of user device |

EXAMPLE
```json
{
    "user_id": "xafqwtafasfdaf32514asd2",
    "device_token": "xafqwtafasfdaf32514asc3",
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
    "message": "Successfully delete a device token."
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
    "message": "Cannot delete a device token."
}
```
***

### delete all except a specific device token.

#### URL
`DELELE /auth/deleteAllExceptDeviceToken`
#### REQUEST BODY

| Parameter | Type | Description |
|---------|:-----:|:------------------------------------:
| user_id | string | User id |
| device_token | string | device token of user device |

EXAMPLE
```json
{
    "user_id": "xafqwtafasfdaf32514asd2",
    "device_token": "xafqwtafasfdaf32514asc3",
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
    "message": "Successfully delete all except this device token."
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
    "message": "Cannot delete all except this device token.”
}
```
***

