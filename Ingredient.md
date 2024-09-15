This path goes under `/ingredient/***`
# Ingredient page
### Get all ingredients
Retrieve all ingredient data

#### URL
`GET /ingredient/getAllIngredients`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | Id of the specific user to retrieve information |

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
| status | int | Response status |
| ingredients | Object[] | Ingredients data |

EXAMPLE
```json
{
   "status": 200,
   "ingredients": [
      {
         "ingredient_id" : "xafqwtafasfdaf32514asd2",
         "ingredient_name": "All-purpose flour",
         "quantity": "1.4 kg",
         "stock": 2,
         "ingredient_url": "1.1.1.1/img/123456.jpg",
         "expiration_status": "red"
      },
      {
         "ingredient_id" : "xafqwtafasfdaf32514asd3",
         "ingredient_name": "Sugar",
         "quantity": "1 kg",
         "stock": 1,
         "ingredient_url": "1.1.1.1/img/123457.jpg",
         "expiration_status": "green"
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
    "message": "Cannot get all ingredients"
}
```

***

### Get ingredient detail
Retrieve ingredient detail data

#### URL
`GET /ingredient/getIngredientDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_id | string | Id of the specific ingredient to retrieve information |

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string | Message that shows the result of the request |
| ingredient_name | string | Ingredient name |
| ingredient_quantity | string | Ingredient quantity |
| stock_amount | int | Stock amount |
| ingredient_url | string | Ingredient image url |
| ingredient_less_than | int | If the ingredient amount less than specified, system will notify to the user |
| stocks | Object[] | Stocks data |

EXAMPLE
```json
{
    "status": 200,
    "message": "Success",
    "data": {
        "ingredient_name": "Test Ingredient",
        "ingredient_quantity": "12.8 g",
        "stock_amount": 2,
        "ingredient_url": [
            "https://i.imgur.com/RLsjqFm.png",
            "https://i.imgur.com/RLsjqFm.png"
        ],
        "ingredient_less_than": 1,
        "stocks": [
            {
                "stock_id": "1",
                "stock_url": "https://i.imgur.com/RLsjqFm.png",
                "price": "13.2/g",
                "quantity": "1.4 g",
                "expiration_date": "24/08/2026",
                "expiration_status": "green"
            },
            {
                "stock_id": "2",
                "stock_url": "https://i.imgur.com/RLsjqFm.png",
                "price": "133.2/g",
                "quantity": "11.4 g",
                "expiration_date": "25/08/2026",
                "expiration_status": "green"
            }
        ]
    }
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |
| error | string | Error message |

EXAMPLE
```json
{
  "status": 400,
  "message": "Cannot get ingredient detail",
  "error": "ErrNotFound"
}
```

***

### Get ingredient stock detail
Retrieve ingredient stock detail data

#### URL
`GET /ingredient/getIngredientStockDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_stock_id | string | Id of the specific ingredient to retrieve information |

EXAMPLE
```json
{
    "ingredient_stock_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string | Message that shows the result of the request |
| ingredient_eng_name | string | Ingredient English name |
| ingredient_thai_name | string | Ingredient Thai name |
| ingredient_quantity | string | Ingredient quantity |
| ingredient_price | string | Ingredient price |
| ingredient_brand | string | Ingredient brand |
| ingredient_supplier | string | Ingredient supplier |
| price | double | Price |
| ingredient_stock_url | string | Ingredient stock image url |
| day_before_expire | string | Number of days before expiration date reminder |
| notes | Object[] | Notes data |

EXAMPLE
```json
{
  "status": 200,
  "message": "Success",
  "data": {
    "ingredient_eng_name": "Test Ingredient",
    "ingredient_thai_name": "วัตถุดิบ ทดสอบ",
    "ingredient_quantity": "1.4 g",
    "ingredient_price": "13.2",
    "ingredient_brand": "Test Brand",
    "ingredient_supplier": "Test Supplier",
    "ingredient_stock_url": "https://i.imgur.com/RLsjqFm.png",
    "day_before_expire": "31/08/2024",
    "notes": [
      {
        "ingredient_note": "This is a test note",
        "note_created_at": "14/09/2024"
      }
    ]
  }
}
```
#### Fail
`400` (Bad request)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| message | string | Message that shows the result of the request |
| error | string | Error message |

EXAMPLE
```json
{
  "status": 400,
  "message": "Cannot get ingredient stock detail",
  "error": "ErrNotFound"
}
```

***

### Get ingredient detail from a receipt
Retrieve ingredient detail data from a receipt by using Gemini AI

#### URL
`GET /ingredient/getIngredientDetailByReceipt`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| receipt_img | Image | Use receipt image to retrieve data by using Gemini AI |

EXAMPLE

![Receipt](https://github.com/BakingUp/BakingUp-Backend/assets/82791342/3af02e34-920c-4da9-9e73-4a1aab58b9c5)


#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| ingredients | Object[] | Ingredient data |

EXAMPLE
```json
{
   "status": 200,
   "ingredients": [
      {
         "eng_name": "Dragon Fruit",
         "thai_name": "แก้วมังกร",
         "price": "3.99",
         "quantity": "1",
         "exist_ingredient": false,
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
    "message": "Cannot get ingredient detail from a receipt"
}
```

***

### Add new ingredients
Add a new ingredient or many new ingredients

#### URL
`POST /ingredient/addIngredients`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User id |
| ingredients | Object[] | Ingredients data |

EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "ingredients": [
      {
         "ingredient_name": "Dragon Fruit",
         "img": "dragon_fruit.jpg",
         "brand": "",
         "quantity": 1,
         "unit": "kg",
         "price": 50,
         "supplier": "",
         "expiration_date": "2024-04-14T14:34:51.043Z",
         "day_before_expire": "2024-04-09T00:00:00.000Z",
         "note": "",
      },
   ]
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully create new ingredients"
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
    "message": "Cannot create new ingredients"
}
```

***

### Add a new ingredient batch
Add a new ingredient batch inside the ingredient

#### URL
`POST /ingredient/addIngredientBatch`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_id | string | Ingredient ID |
| price | double | Price of the ingredient stock |
| quantity | double | Quantity of the ingredient stock |
| expiration_date | DateTime | Expiration date of the ingredient stock |
| brand | string | Brand of a ingredient batch |
| supplier | string | Supplier of a ingredient batch |
| note | string | Note |

EXAMPLE
```json
{
   "ingredient_id": "xafqwtafasfdaf32514asd2",
   "price": 50,
   "quantity": 1,
   "expiration_date": "2024-04-14T14:34:51.043Z",
   "brand": "abc",
   "supplier": "macxo",
   "note": "",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully create a new ingredient batch",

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
    "message": "Cannot create a new ingredient batch"
}
```

***

### Edit an ingredient detail
Edit ingredient detail of an existing ingredient

#### URL
`PUT /ingredient/editIngredientDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_id | string | Ingredient Id |
| ingredient_eng_name | string | Ingredient English name |
| ingredient_thai_name | string | Ingredient Thai name |
| unit | string | Measure unit of ingredient |
| img | image | Ingredient image |
| days_before_expiration | DateTime | Number of day before expiration date
| ingredient_less_than | double | If the ingredient amount less than specified, system will notify to the user

EXAMPLE
```json
{
   "ingredient_id": "xafqwtafasfdaf32514asd2",
   "ingredient_eng_name": "All-purpose flour",
   "ingredient_thai_name": "แป้งอเนกประสงค์",
   "unit": "kg",
   "img": "flour.jpg", 
   "days_before_expiration": "2024-04-14T14:34:51.043Z",
   "ingredient_less_than": 3.2,   
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully edit an ingredient detail"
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
    "message": "Cannot edit an ingredient detail"
}
```

***

### Edit an ingredient batch
Edit an ingredient detail batch of an existing ingredient batch

#### URL
`PUT /ingredient/editIngredientBatch`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_id | string | Ingredient Id |
| brand | string | Ingredient’s brand |
| quantity | double | Ingredient’s quantity |
| price | double | Ingredient’s price|
| supplier | string | Supplier from whom the user purchased ingredients.|
| expiration_date | DateTime | Ingredient’s expiration date|

EXAMPLE
```json
{
   "ingredient_id": "xafqwtafasfdaf32514asd2",
   "brand": "Lotus",
   "quantity": 2.1,
   "price": 50.2, 
   "supplier": "",   
   "expiration_date": "2024-04-14T14:34:51.043Z"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully edit an ingredient batch"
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
    "message": "Cannot edit an ingredient batch"
}
```

***

### Delete an ingredient
Delete existing ingredient 

#### URL
`DELETE /ingredient/deleteIngredient`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_id | string | Ingredient’s Id |

EXAMPLE
```json
{
   "ingredient_id": "xafqwtafasfdaf32514asd2",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully delete an ingredient"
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
    "message": "Cannot delete an ingredient"
}
```

***

### Delete an ingredient batch
Delete existing ingredient batch of the ingredient

#### URL
`DELETE /ingredient/deleteIngredientBatch`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| ingredient_stock_id | string | Ingredient stock Id |

EXAMPLE
```json
{
   "ingredient_stock_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully delete an ingredient batch"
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
    "message": "Cannot delete an ingredient batch"
}
```

***


### Delete a batch note
Delete a specific note for the ingredient batch.

#### URL
`DELETE /ingredient/deleteIngredientBatchNote`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| stock_id | string | Stock Id |
| note_create_at | string | When note is created at |

EXAMPLE
```json
{
   "stock_id": "xafqwtafasfdaf32514asd2",
   "note_create_at": "2024-06-08T07:21:27.860Z"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| message | string| Message that shows the result of the request |

EXAMPLE
```json
{
   "status": 200,
   "message": "Successfully delete an ingredient batch note"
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
    "message": "Cannot delete an ingredient batch note"
}
```

***
