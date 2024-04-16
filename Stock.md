This path goes under `/stock/***`
# Stock page

### Get all stocks
Get all existing stock that make from recipe

#### URL
`GET /stock/getAllStocks`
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
| stocks | Object[] | Stocks data |


EXAMPLE
```json
{
   "status": 200,
   "stocks": [
      {
         "stock_name": "Butter cookies",
         "stock_url": "1.1.1.1/img/123456.jpg",
         "quantity": 30,
         "LST": 3,
         "selling_price": 50,
         "sell_by_date": "2024-04-16T01:34:00.000Z"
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
    "message": "Cannot get all stocks."
}
```
