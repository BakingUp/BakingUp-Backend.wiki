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

***

### Add a stock
Add a new stock that was made from a recipe

#### URL
`POST /stock/addNewStock`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| stock_name | string | Stock name |
| stock_img | image | Stock image |
| quantity | int | Stock quantity |
| LST | int | Low stock threshold of a stock |
| selling_price | ing | Selling price of a stock |
| sell_by_date | Datetime | A stock can be sold until a specified date. |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2"
   "stock_name": "Butter cookies",
   "stock_img": "image",
   "quantity": 30,
   "LST": 3,
   "selling_price": 50,
   "sell_by_date": "2024-04-16T01:34:00.000Z"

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
   "message": "Successfully add a new stock."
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
    "message": "Cannot add a new stock."
}
```

***

### Edit a stock
Edit an existing stock 

#### URL
`PUT /stock/editStock`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| stock_name | string | Stock name |
| stock_img | image | Stock image |
| quantity | int | Stock quantity |
| LST | int | Low stock threshold of a stock |
| selling_price | ing | Selling price of a stock |
| sell_by_date | Datetime | A stock can be sold until a specified date. |

EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2"
   "stock_name": "Butter cookies",
   "stock_img": "image",
   "quantity": 30,
   "LST": 3,
   "selling_price": 50,
   "sell_by_date": "2024-04-16T01:34:00.000Z"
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
   "message": "Successfully edit a stock."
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
    "message": "Cannot edit a stock."
}
```
***

### Delete a stock
Delete an existing stock 

#### URL
`DELETE /stock/deleteStock`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |

EXAMPLE
```json
{
    "recipe_id": "xafqwtafasfdaf32514asd2"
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
   "message": "Successfully delete a stock."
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
    "message": "Cannot delete a stock."
}
```

***