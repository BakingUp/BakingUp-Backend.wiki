This path goes under `/recipe/***`
# Recipe page

### Get all recipes
Get all existing recipes of the bakery store

#### URL
`GET /recipe/getAllRecipes`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | Ingredient Id |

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

### Get recipe detail
Get specific existing recipe detail
#### URL
`GET /recipe/getRecipeDetail`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id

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
| status | int | Response status code|
| recipe_name | string | Recipe name |
| recipe_url | string | Recipe image url |
| total_time | string | Recipe total time |
| servings | int | Recipe servings |
| stars | int | Recipe stars |
| num_of_order | int | Recipe number of orders |
| recipe_ingredients | Object[] | Recipe ingredient data |
| instruction_url | string | Instruction image url |
| instruction_steps | String[] | Instruction steps |
| hidden_cost | double | Hidden cost percentage |
| labor_cost | double | labor cost in baht per hour |
| profit_margin | double | Profit margin percentage |

EXAMPLE
```json
{
   "status": 200,
   "recipe_name": "Butter Cookies",
   "recipe_url": "1.1.1.1/img/123456.jpg",
   "total_time": "1 hr 40 mins",
   "servings": 36,
   "stars": 4,
   "num_of_order": 10,
   "recipe_ingredients": [
      {
         "ingredient": "butter",
         "ingredient_url": "1.1.1.1/img/butter.jpeg",
         "ingredient_quantity": "227 g",
         "ingredient_price": 80
      }
   ],
   "instruction_url": "1.1.1.1/img/123457.jpg",
   "instruction_steps": [
      "Preheat oven to 350°F. Line a large baking sheet with parchment paper.",
      "In a large bowl using a hand mixer on medium speed, cream together the butter and sugar until light and fluffy.",
      "Add the egg yolks and vanilla. Mix until combined.",
      "In a separate bowl whisk together the flour and salt.",
      "Slowly add the flour mixture to the butter mixture. Mix on low until combined, scraping down the sides of the bowl as needed."
   ],
   "hidden_cost": 10,
   "labor_cost": 150,
   "profit_margin": 30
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
    "message": "Cannot get recipe detail"
}
```

***

### Add new recipe
Add a new recipe of bakery store
#### URL
`POST /recipe/addNewRecipe`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| user_id | string | User ID |
| recipe_eng_name | string | Recipe English name |
| recipe_thai_img | Image | Recipe Thai image |
| total_time | string | Recipe total time |
| servings | int | Recipe servings |
| recipe_ingredients | Object[] | Recipe ingredient data |
| instruction_img | image[] | Instruction image |
| eng_instruction_steps | String[] | Instruction steps |
| thai_instruction_steps | String[] | Instruction steps |

EXAMPLE

```json
{
   "user_id": "xafqwtafasfdaf32514asd2",
   "recipe_eng_name": "Butter Cookies",
   "recipe_thai_name": "คุกกี้เนย",
   "recipe_img": "image",
   "total_time": "1 hr 40 mins",
   "servings": 36,
    "recipe_ingredients": [
      {
         "ingredient": "butter",
         "ingredient_img": "image",
         "ingredient_quantity": "227 g",
         "ingredient_price": 80
      }
   ],
   "instruction_img": [
      "image1",
      "image2",
   ],
   "eng_instruction_steps": [
      "Preheat oven to 350°F. Line a large baking sheet with parchment paper.",
      "In a large bowl using a hand mixer on medium speed, cream together the butter and sugar until light and fluffy.",
      "Add the egg yolks and vanilla. Mix until combined.",
      "In a separate bowl whisk together the flour and salt.",
      "Slowly add the flour mixture to the butter mixture. Mix on low until combined, scraping down the sides of the bowl as needed."
   ],
   "thai_instruction_steps": [
      "ใส่เนยลงอ่างผสม ตีเนยประมาณ 3-4 นาที จนขึ้นฟู",
      "ใส่น้ำตาลไอซิ่ง ตีผสมประมาณ 2 นาที ใส่ไข่ลงไป ตีผสมประมาณ 2 นาที พักไว้",
      "ผสมแป้งกับนมผง ร่อนแป้งลงในชาม แบ่งแป้งลงผสมในส่วนผสมเนย ประมาณ 2-3 ครั้ง แบ่งแป้งออกมาแล้วผสมสีตามชอบเพื่อบีบเป็นเกสรดอกไม้",
      "บีบคุกกี้เป็นรูปดอกไม้ บีบเกสรลงตรงกลางคุกกี้ดอกไม้ให้สวยงาม นำเข้าอบที่อุณหภูมิ 160 องศาเซลเซียส ประมาณ 15 นาที ใช้ไฟบน-ล่าง ถ้าอยากให้คุกกี้กรอบมากขึ้นและเก็บได้นานให้นำอบครั้งที่ 2 เพื่อไล่ความชื้น อบที่อุณหภูมิ 80 องศาเซลเซียส ประมาณ 10 นาที"
   ],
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
    "message": "Successfully add a new recipe"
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
    "message": "Cannot add a new recipe"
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
| recipe_eng_name | string | Recipe English name |
| recipe_thai_name | string | Recipe Thai name |
| recipe_img | image | Recipe image |
| total_time | time | Total time for process the bakery follow by recipe |
| serving | int | Recipe’s serving number |

EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2",
   "recipe_eng_name": "Butter Chocolate cookies",
   "recipe_thai_name": "คุกกี้ช็อคโกแลตเนย",
   "recipe_img": "image.jpg",
   "total_time": "2000-01-01T01:34:00.000Z",
   "serving": 40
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

### Edit recipe ingredients
Edit the existing ingredients used to make the bakery according to the recipe.

#### URL
`PUT /recipe/editRecipeIngredients`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| recipe_ingredients | Object[] | Recipe ingredients |


EXAMPLE
```json
{
   "recipe_id":"xafqwtafasfdaf32514asd2",
   "recipe_ingredients":[
      {
         "ingredient_thai":"เนย",
         "ingredient_eng":"butter",
         "ingredient_img":"image",
         "ingredient_quantity":"227 g"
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
    "message": "Successfully edit the recipe ingredients"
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
    "message": "Cannot edit the recipe ingredients"
}
```

***

### Edit recipe instructions
Edit the existing recipe instructions.

#### URL
`PUT /recipe/editRecipeInstructions`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| instruction_img | image[] | Recipe instruction image |
| recipe_instructions_eng | String[] | English recipe instructions  |
| recipe_instructions_thai | String[] | Thai recipe instructions |



EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2",
   "instruction_img": ["image01.jpg","image02.jpg"],
   "recipe_instructions_eng": [
      "Preheat oven to 350°F. Line a large baking sheet with parchment paper.",
      "In a large bowl using a hand mixer on medium speed, cream together the butter and sugar until light and fluffy.",
      "Add the egg yolks and vanilla. Mix until combined.",
      "In a separate bowl whisk together the flour and salt.",
      "Slowly add the flour mixture to the butter mixture. Mix on low until combined, scraping down the sides of the bowl as needed."
   ],
   "recipe_instructions_thai": [
     "เปิดเตาอบที่ 350°F วางถาดอบขนาดใหญ่ด้วยกระดาษ parchment",
     "ในชามใบใหญ่โดยใช้เครื่องตีแบบมือถือด้วยความเร็วปานกลาง ตีเนยและน้ำตาลให้เข้ากันจนสีอ่อนและฟู",
     "ใส่ไข่แดงและวานิลลา ผสมจนเข้ากัน",
     "ในชามอีกใบ ผสมแป้งและเกลือเข้าด้วยกัน",
     "ค่อยๆ ใส่ส่วนผสมแป้งลงในส่วนผสมเนย ผสมด้วยความเร็วต่ำจนเข้ากัน โดยขูดด้านข้างของชามตามต้องการ"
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
    "message": "Successfully edit the recipe instructions"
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
    "message": "Cannot edit the recipe instructions"
}
```

***

### Edit recipe cost and price
Edit cost and price of the existing recipe.

#### URL
`PUT /recipe/editRecipeCostPrice`
#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| hidden_cost | double | Hidden cost percentage |
| labor_cost | double | labor cost in baht per hour |
| profit_margin | double | Profit margin percentage |


EXAMPLE
```json
{
   "recipe_id": "xafqwtafasfdaf32514asd2",
   "hidden_cost": 10,
   "labor_cost": 150,
   "profit_margin": 30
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
    "message": "Successfully edit the recipe cost and price"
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
    "message": "Cannot edit the recipe cost and price"
}
```

***

### Delete recipe
Delete the existing recipe

#### URL
`DELETE /recipe/deleteRecipe`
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
    "message": "Successfully deleted a recipe"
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
    "message": "Cannot delete a recipe"
}
```

***

### Scale recipe
Scale the serving amount of the recipe

#### URL
`GET /recipe/scaleRecipe`

#### REQUEST BODY

| Parameter | Type | Description |
|-----------|:-------:|:--------------------------------------------------:|
| recipe_id | string | Recipe id |
| servings | int | Serving amount of the recipe |

EXAMPLE
```json
{
    "recipe_id": "xafqwtafasfdaf32514asd2",
    "servings": 72
}
```

#### Success
`200` (OK)

RESPONSE
| Parameter | Type | Description |
|-----------|:-------:|:-----------------------------------------------------------:|
| status | int | Response status code |
| recipe_name | string | Recipe name |
| recipe_img | image | Recipe image |
| total_time | string | Recipe total time |
| servings | int | Recipe servings |
| recipe_ingredients | Object[] | Recipe ingredient data |
| instruction_img | image | Instruction image url |
| instruction_steps | String[] | Instruction steps |
| hidden_cost | double | Hidden cost percentage |
| labor_cost | double | labor cost in baht per hour |
| profit_margin | double | Profit margin percentage |


EXAMPLE
```json
{
   "status": 200,
   "recipe_name": "Butter Cookies",
   "recipe_url": "1.1.1.1/img/123456.jpg",
   "total_time": "3 hr 20 mins",
   "servings": 72,
   "stars": 4,
   "num_of_order": 10,
   "recipe_ingredients": [
      {
         "ingredient": "butter",
         "ingredient_url": "1.1.1.1/img/butter.jpeg",
         "ingredient_quantity": "454 g",
         "ingredient_price": 160
      }
   ],
   "instruction_url": "1.1.1.1/img/123457.jpg",
   "instruction_steps": [
      "Preheat oven to 350°F. Line a large baking sheet with parchment paper.",
      "In a large bowl using a hand mixer on medium speed, cream together the butter and sugar until light and fluffy.",
      "Add the egg yolks and vanilla. Mix until combined.",
      "In a separate bowl whisk together the flour and salt.",
      "Slowly add the flour mixture to the butter mixture. Mix on low until combined, scraping down the sides of the bowl as needed."
   ],
   "hidden_cost": 10,
   "labor_cost": 150,
   "profit_margin": 30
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
    "message": "Scaling the recipe failed due to an unexpected issue."
}
```

***