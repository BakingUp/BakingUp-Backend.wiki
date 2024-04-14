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
    "status": 400
    "message": "Cannot get all ingredients"
}
```

***
