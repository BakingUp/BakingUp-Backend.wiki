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

### Get stock detail
Get detail of a stock

#### URL
`GET /stock/getStockDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |

EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| recipe_name | String | Recipe name |
| created_at | dateTime | Time the stock was created |
| LST | int | Low stock threshold of a stock |
| ingredient_less_than	 | int | If the ingredient amount less than specified, system will notify to the user |
| selling_price | double | Selling price |
| stock_details | Object[] | Stock detail objects |


EXAMPLE
```json
{
   "status": 200,
   "recipe_name": "Butter cookies",
   "created_at": "2024-04-16T01:34:00.000",
   "lst": 3,
   "ingredient_less_than": 2,
   "selling_price": 30.2
   "stock_details": [
      {
         "quantity": 10,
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
    "message": "Cannot get stock detail."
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
| LST | int | Low stock threshold of a stock |
| sell_by_date | Datetime | A stock can be sold until a specified date. |
| stock_less_than | int | If the stock amount less than specified, system will notify to the user |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "LST": 3,
   "sell_by_date": "2024-04-16T01:34:00.000Z",
   "stock_less_than": 3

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
| LST | int | Low stock threshold of a stock |
| sell_by_date | Datetime | A stock can be sold until a specified date. |
| stock_less_than | int | If the stock amount less than specified, system will notify to the user |

EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2",
   "LST": 3,
   "sell_by_date": "2024-04-16T01:34:00.000Z",
   "stock_less_than": 3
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

### Create stock batch
Create a new stock batch

#### URL
`POST /stock/createStockBatch`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_name | string | Recipe name |
| sell_by_date | DateTime | A stock can be sold until a specified date. |
| cooking_time | string | Total time of cooking |
| quantity | int | Required stock batch amount |

EXAMPLE
```json
{
   "recipe_name": "Butter Cookies",
   "sell_by_date": "2024-04-16T01:34:00.000",
   "cooking_time": "2024-04-16T01:34:00.000",
   "quantity": 30,
   "note": "note"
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
    "message": "Successfully create stock batch."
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
    "message": "Cannot create stock batch."
}
```

***

### Edit stock batch
Create a new stock batch

#### URL
`PUT /stock/editStockBatch`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_name | string | Recipe name |
| sell_by_date | DateTime | A stock can be sold until a specified date. |
| cooking_time | string | Total time of cooking |
| quantity | int | Required stock batch amount |

EXAMPLE
```json
{
   "recipe_name": "Butter Cookies",
   "sell_by_date": "2024-04-16T01:34:00.000",
   "cooking_time": "2024-04-16T01:34:00.000",
   "quantity": 30,
   "note": "note"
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
    "message": "Successfully edit stock batch."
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
    "message": "Cannot edit stock batch."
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

### Delete a stock batch
Delete an existing stock batch

#### URL
`DELETE /stock/deleteStockBatch`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| batch_created_at | string | when stock batch is created at |

EXAMPLE
```json
{
    "recipe_id": "xafqwtafasfdaf32514asd2",
    "batch_created_at": "2024-06-08T07:21:27.860Z"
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
   "message": "Successfully delete a stock batch."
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
    "message": "Cannot delete a stock batch."
}
```

***