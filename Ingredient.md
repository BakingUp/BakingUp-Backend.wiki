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
         "ingredient_name": "All-purpose flour",
         "quantity": "1.4 kg",
         "stock": 2,
         "ingredient_url": "1.1.1.1/img/123456.jpg",
         "expiration_status": "red"
      },
      {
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

EXAMPLE
```json
{
    "ingredient_id": "xafqwtafasfdaf32514asd2"
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status |
| ingredient_name | string | Ingredient name |
| ingredient_quantity | string | Ingredient quantity |
| stock_amount | int | Stock amount |
| ingredient_url | string | Ingredient image url |
| stocks | Object[] | Stocks data |

EXAMPLE
```json
{
   "status": 200,
   "ingredient_name": "All-purpose flour",
   "ingredient_quantity": "1.4 kg",
   "stock_amount": 2,
   "ingredient_url": "1.1.1.1/img/123456.jpg",
   "stocks": [
      {
         "stock_name": "F1",
         "price": "37/kg",
         "quantity": "1 kg",
         "expiration_date": "29/03/2024",
         "expiration_status": "red"
      },
      {
         "stock_name": "F2",
         "price": "33/kg",
         "quantity": "1.9 kg",
         "expiration_date": "29/03/2024"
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
    "message": "Cannot get ingredient detail"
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
         "name": "Dragon Fruit",
         "price": "3.99",
         "quantity": "1"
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
| ingredients | Object[] | Ingredients data |

EXAMPLE
```json
{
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
| batch_name | string | Stock name of the ingredient |
| price | double | Price of the ingredient stock |
| quantity | double | Quantity of the ingredient stock |
| expiration_date | DateTime | Expiration date of the ingredient stock

EXAMPLE
```json
{
   "batch_name": "F1",
   "price": 50,
   "quantity": 1,
   "expiration_date": "2024-04-14T14:34:51.043Z",
   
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
| name | string | Ingredient name |
| unit | string | Measure unit of ingredient |
| img | image | Ingredient image|
| days_before_expiration | DateTime | Number of day before expiration date

EXAMPLE
```json
{
   "ingredient_id": "xafqwtafasfdaf32514asd2",
   "name": "Dragon fruit",
   "unit": "kg",
   "img": "dragon_fruit.jpg" 
   "days_before_expiration": "2024-04-14T14:34:51.043Z",   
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
| ingredient_id | string | Ingredient Id |
| batch_name| string | Batch name |

EXAMPLE
```json
{
   "ingredient_id": "xafqwtafasfdaf32514asd2",
   "batch_name": "F1",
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

### Edit recipe detail
Edit existing recipe detail

#### URL
`PUT /recipe/editRecipeDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| recipe_name | string | Recipe name |
| recipe_img | image | Recipe image |
| total_time | time | Total time for process the bakery follow by recipe |
| serving | int | Recipe’s serving number |

EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2",
   "recipe_name": "Butter Chocolate cookies",
   "recipe_img": "image.jpg",
   "total_time": "2000-01-01T01:34:00.000Z",
   "serving": 40,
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
    "message": "Successfully edit the recipe detail"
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
    "message": "Cannot edit the recipe detail"
}
```

***