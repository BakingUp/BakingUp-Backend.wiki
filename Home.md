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

### Get top products
Get top products to display in the intelligent dashboard

#### URL
`GET /home/getTopProducts`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| chart_type | string | Chart type |
| sales_channel | string | Sales channel |
| order_types | string | Order types |

EXAMPLE
```json
{
  "user_id": "xafqwtafasfdaf32514asd2",
  "chart_type": "Best-Selling",
  "sales_channel": "Pre-Order",
  "order_types": "Bulk Order",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| products | Object[] | Product objects |


EXAMPLE
```json
{
   "status": 200,
   "products": [
      {
         "name": "Expiration date approaching",
         "url": "1.1.1.1/img/123456.jpg",
         "items_sold": 200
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

### Get dashboard chart data

Get data of each chart on dashboard

#### URL
`GET /home/getDashboardChartData`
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
| cost_revenue|Object[] | Cost & Revenue chart data|
| revenue_by_month|Object[] | Revenue by month chart data|
| net_profit|Object[] | Net profit chart data|
| profit_threshold|Object[] | Profit threshold chart data|

EXAMPLE
```json
{
   "status": 200,
   "notis": [
      {
         "status": 200,
         "cost_revenue": [
      	{
               "month": 1,
	   "revenue": 5000,
	   "cost": 3000,
	   "net_profit": 2000
}
         ],
        "revenue_by_month": [
 	{
	   "month": 1,
	   "revenue": 5000
}
        ],
         "net_profit": [
 	{
	   "month": 1,
	   "profit": 2000
}
        ],
	"profit_threshold": [
	{
	  "name": "Butter Cookies",
	  "threshold": 30
}
       ]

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
    "message": "Cannot get data for all charts."
}
```

***
