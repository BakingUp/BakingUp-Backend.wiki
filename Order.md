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
| orders | Object[] | orders data |


EXAMPLE
```json
{
   "orders": [
      {
         "order_id": "xafqwtafasfdaf32514asd2",
         "order_index": 1,
         "order_platform": "DELIVERY",
         "is_pre_order": false,
         "total": 150,
         "order_date": "16/04/2024 01:34 AM",
         "order_status": "Success",
      },
      {
         "order_id": "xafqwtafasfdaf32514asd3",
         "order_index": 2,
         "order_platform": "DELIVERY",
         "is_pre_order": false,
         "total": 150,
         "order_date": "16/04/2024 01:34 AM",
         "order_status": "Success",
      },
      {
         "order_id": "xafqwtafasfdaf32514asd4",
         "order_index": 3,
         "order_platform": "DELIVERY",
         "is_pre_order": true,
         "total": 150,
         "order_date": "16/04/2024 01:34 AM",
         "pick_up_date": "16/04/2024 01:34 AM",
         "order_status": "Success",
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

### Get an order detail
Get an order detail of the specified order 

#### URL
`GET /order/getOrderDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| order_id | string | User id |

EXAMPLE
```json
{
   "order_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success in-store order
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| order_index | int | Order index |
| order_status | enum | Order status |
| order_platform | enum | Order platform |
| order_date | string | Order date |
| order_time | string | Order time |
| order_type | enum | Order type |
| order_taken_by | string | The name of someone who takes the order |
| order_stocks | Object[] | Stocks of a order|
| total | double | Total price|
| profit | double | Order profit |
| order_note_text | string | Note data |
| order_note_create_at | string | Note date |


EXAMPLE
```json
{
   "order_index": 1,
   "order_status": "Success",
   "order_platform": "Store",
   "order_date": "11/02/2024",
   "order_time": "11:00 AM"
   "order_type": "Personal",
   "order_taken_by": "Orathai",
   "order_stocks": [
      {
         "name": "Butter Cookies",
         "quantity": 2,
         "stock_price": 125
      }
   ],
   "total": 250,
   "profit": 75,
   "order_note_text": "Used 300 g for personal use",
   "order_note_create_at": "11/02/2024",
}
```

#### Success pre-order
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| order_index | int | Order index |
| customer_name | string | Customer name |
| phone_number | string | Customer phone number |
| order_status | enum | Order status |
| order_platform | string | Order platform |
| order_date | string | Order date |
| order_time | string | Order time |
| order_type | enum | Type of order |
| pick_up_date | string | Pick-up Date |
| pick_up_time | string | Pick-up Time |
| pick_up_method | enum | Pick-up method
| order_taken_by | string | The name of someone who takes the order |
| order_stocks | Object[] | Stocks data
| total | double | Total price |
| profit | double | Order profit |
| order_note_text | string | Note data |
| order_note_create_at | string | note date |

EXAMPLE
```json
{
   "order_index": 1,
   "customer_name": "Alice M",
   "phone_number": "0812348392",
   "order_status": "In progress",
   "order_platform": "Facebook page",
   "order_date": "16/04/2024",
   "order_time": "01:34 AM",
   "order_type": "Personal",
   "pick_up_date": "16/04/2024",
   "pick_up_time": "01:45 AM",
   "pick_up_method": "IN-STORE",
   "order_taken_by": "Orathia J",
   "order_stocks": [
      {
         "name": "Butter Cookies",
         "quantity": 2,
         "stock_price": 125
      }
   ],
   "total": 250,
   "profit": 75,
   "order_note_text": "Used 300 g for personal use",
   "order_note_create_at": "11/02/2024",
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
    "message": "Cannot get an order."
}
```

***

### Add an order detail
Add a new order 

#### URL
`POST /order/addInStoreOrder`
#### REQUEST BODY in-store

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| order_status | enum | Order status |
| order_platform | enum | Order platform |
| order_date | string | Order date |
| order_type | enum | Order type |
| order_customer_name | string | Order’s customer name|
| order_stocks | Object[] | Stocks of a order|
| total | double | Total price|
| profit | double | Order profit|
| note | string | Order note |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "order_id": "xafqwtafasfdaf32514asd2"
   "order_status": "Success",
   "order_platform": "Store",
   "order_date": "2024-04-16T01:34:00.000Z",
   "order_type": "Personal",
   "order_customer_name": "Orathai",
   "order_stocks": [
      {
         "name": "Butter Cookies",
         "quantity": 2,
         "stock_price": 125
      }
   ],
   "total":250,
   "profit":75,
   "note": "this order is from Khun Jim"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 200,
    "message": "Successfully add an in-store order."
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
    "message": "Cannot add an in-store order."
}
```

***

#### URL
`POST /order/addPreOrder`
#### REQUEST BODY pre-order

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| customer_name | string | Customer name |
| phone_number | string | Customer phone number |
| order_platform | string | Order platform |
| order_date | DateTime | Order date |
| order_type | enum | Type of order |
| pick_up_date_time | DateTime | Pick-up Date and Time |
| pick_up_method | enum | Pick-up method
| order_taken_by | string | The name of someone who takes the order |
| order_stocks | Object[] | Stocks data
| total | double | Total price |
| profit | double | Order profit |


EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "customer_name": "Alice M",
   "phone_number": "0812348392",
   "order_platform": "Facebook page",
   "order_date": "2024-04-16T01:34:00.000Z",
   "order_type": "Personal",
   "pick_up_date_time": "2024-04-19T01:34:00.000Z",
   "pick_up_method": "Personal",
   "order_taken_by": "Orathia J",
   "order_stocks": [
      {
         "name": "Butter Cookies",
         "quantity": 2,
         "stock_price": 125
      }
   ],
   "total": 250,
   "profit": 75

}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 200,
    "message": "Successfully add a pre-order order."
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
    "message": "Cannot add a pre-order order."
}
```

***

### Edit an order detail
Edit an order detail of the specified order 

#### URL
`PUT /order/editOrderDetail`
#### REQUEST BODY in-store

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| order_id | string | Order id |
| order_status | enum | Order status |
| order_platform | enum | Order platform |
| order_date | string | Order date |
| order_type | enum | Order type |
| order_customer_name | string | Order’s customer name|
| order_taken_by | string | The name of someone who takes the order |
| order_stocks | Object[] | Stocks of a order|
| total | double | Total price|
| profit | double | Order profit|
| notes | Object[] | Notes data |

EXAMPLE
```json
{
   "order_id": "xafqwtafasfdaf32514asd2"
   "order_status": "Success",
   "order_platform": "Store",
   "order_date": "2024-04-16T01:34:00.000Z",
   "order_type": "Personal",
   "order_customer_name": "Orathai",
   "order_taken_by": "Somsri",
   "order_stocks": [
      {
         "name": "Butter Cookies",
         "quantity": 2,
         "stock_price": 125
      }
   ],
   "total": 250,
   "profit": 75,
   "notes": [
      {

         "ingredient_note": "Used 300 g for personal use",
         "note_created_at": "29/03/2024",
      },
      {
         "ingredient_note": "Used 300 g for personal use",
         "note_created_at": "28/03/2024",
      }
   ]
}
```

#### REQUEST BODY pre-order

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| order_id | string | Order id |
| customer_name | string | Customer name |
| phone_number | string | Customer phone number |
| order_platform | string | Order platform |
| order_date | DateTime | Order date |
| order_type | enum | Type of order |
| pick_up_date_time | DateTime | Pick-up Date and Time |
| pick_up_method | enum | Pick-up method
| order_taken_by | string | The name of someone who takes the order |
| order_stocks | Object[] | Stocks data
| total | double | Total price |
| profit | double | Order profit |
| notes | Object[] | Notes data |

EXAMPLE
```json
{
   "order_id": "xafqwtafasfdaf32514asd2"
   "customer_name": "Alice M",
   "phone_number": "0812348392",
   "order_platform": "Facebook page",
   "order_date": "2024-04-16T01:34:00.000Z",
   "order_type": "Personal",
   "pick_up_date_time": "2024-04-19T01:34:00.000Z",
   "pick_up_method": "Personal",
   "order_taken_by": "Orathia J",
   "order_stocks": [
      {
         "name": "Butter Cookies",
         "quantity": 2,
         "stock_price": 125
      }
   ],
   "total": 250,
   "profit": 75,
   "notes": [
      {

         "ingredient_note": "Used 300 g for personal use",
         "note_created_at": "29/03/2024",
      },
      {
         "ingredient_note": "Used 300 g for personal use",
         "note_created_at": "28/03/2024",
      }
   ]
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |

EXAMPLE
```json
{
    "status": 200,
    "message": "Successfully edit an order detail."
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
    "message": "Cannot edit an order detail."
}
```

***

### Delete an order
Delete an existing order

#### URL
`DELETE /order/deleteOrder`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| order_id | string | Order id |

EXAMPLE
```json
{
    "order_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |


EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully delete an order."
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
    "message": "Cannot delete an order."
}
```

***