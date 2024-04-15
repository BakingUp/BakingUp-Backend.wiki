This path goes under `/recipe/***`
# Recipe page

### Get all recipes
Get all existing recipes of the bakery store

#### URL
`GET /recipe/getAllRecipes`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | Ingredient’s Id |
EXAMPLE
```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
}
```
#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| recipes | Object[] | Recipe data |

EXAMPLE
```json
{
   "recipes": [
      {
         "recipe_name": "Butter Cookies",
         "recipe_img": "Butter-Cookies.jpeg",
         "total_time": "1 hr 40 mins",
         "servings": 36,
         "stars": 4,
         "num_of_order": 10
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
    "message": "Cannot get all recipes"
}
```

***