This path goes under `/order/***`
# Order page

### Get all orders
Get all existing orders 

#### URL
`GET /order/getAllOrders`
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
| orders | Object[] | orders data |


EXAMPLE
```json
{
   "status": 200,
   "orders": [
      {
         "order_id": "xafqwtafasfdaf32514asd2",
         "total": 150,
         "order_date": "2024-04-16T01:34:00.000Z",
         "pick_up_date": "2024-04-16T01:34:00.000Z",
         "order_status": "Success",
         "is_preorder": true,
       },
   {
         "order_id": "xafqwtafasfdaf32514asd2",
         "total": 150,
         "date": "2024-04-16T01:34:00.000Z",
         "order_status": "Process",
         "is_preorder": false,
       },
   {
         "order_id": "xafqwtafasfdaf32514asd2",
         "total": 150,
         "date": "2024-04-16T01:34:00.000Z",
         "order_status": "Canceled",
         "is_preorder": false,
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
    "message": "Cannot get all orders."
}
```

***
