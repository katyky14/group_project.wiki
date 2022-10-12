# Api Routes

## User

### Get current user and log in
 * URL: /api/session

## Products
#### Get all products
##### Request
* URL: /api/products
* Methods: GET
* Body: 
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body: 
```
{ 
  "Products": [ 
    {
      name, 
      price, 
      description, 
      images
    }
  ]
}
```

#### Get product by id
##### Request
* URL: /api/products/:id
* Methods: GET
* Body: 
##### Successful Response
* Header: 
  * Content-Type: application/json
* Body: 
```
{ 
  name, 
  price, 
  description, 
  images
}  
```

#### Get product by the current owner
##### Request
* URL: /api/products/owner
* Methods: GET
* Body: 
##### Successful Response
* Header: 
  * Content-Type: application/json
* Body: 
```
{ 
  "Products": [ 
    {
      name, 
      price, 
      description, 
      images
    }
  ]
}
``` 

#### Add a product
##### Request
* URL: /api/products
* Methods: POST
* Header: 
  * Content-Type: application/json
* Body: 
```
{ 
  name, 
  price, 
  description, 
  image, 
  quantity 
}
```

##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 201
* Body: 
```
{  
  name, 
  price, 
  description, 
  image, 
  quantity 
}
```

#### Edit a product listing
##### Request
* URL: /api/products/:id
* Methods: PUT
* Header: 
  * Content-Type: application/json
* Body: 
```
{ 
  name, 
  price, 
  description, 
  image, 
  quantity 
}
```

##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body: 
```
{ 
  name, 
  price, 
  description, 
  image, 
  quantity 
}
```

#### Delete a product
##### Request
* URL: /api/products/:id
* Methods: DELETE
* Body: 
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body: 
```
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

## Shopping Cart
#### Get All Carted Items
##### Request
* URL: /api/cart
* Methods: GET
* Body: 
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body: 
```
{ Shopping Cart: 
  {
  user_id,
  total,
  carted_item: [
    {
      session_id,
      product_id,
      quantity
    }
  ],
  Products: [
    { 
      name,
      quantity,
      price
    }            
  ]
 }
}
```

#### Add Item to cart
##### Request
* Require Authentication: True
* URL: /api/cart/:cart_itemid
* Methods: POST
* Body: 
```
{ 
  user_id,
  product_id, 
  quantity
}
```
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 201
* Body;
```
{ 
  "message": "This product has been added to cart"
  user_id,
  product_id, 
  quantity
}
```

#### Edit Items in cart
##### Request
* Require Authentication: True
* URL: /api/cart/:cart_itemid
* Methods: PUT
* Body: 
```
{ 
  user_id,
  product_id, 
  quantity
}
```
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 201
* Body;
```
{ 
  "message": "The cart has been updated"
  user_id,
  product_id, 
  quantity
}
```

#### Delete item in cart
##### Request
* Require Authentication: True
* URL: /api/cart/:cart_itemid
* Methods: DELETE
* Body: None
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body:
```
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

## Comments/Reviews
#### Get comments for users
##### Request
* Require Authentication: True
* URL /api/reviews/user
* Methods: Get
* Body: None
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body:
```
{
  Reviews: [
    {
       product_id,
       comment,
       rating,
       createdAt,
       updatedAt
    }
  ]
}
```

#### Get comments for product
##### Request
* Require Authentication: False
* URL /api/products/:product_id/reviews
* Methods: Get
* Body: None
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body:
```
{
  Reviews: [
    {
       user_id,
       comment,
       rating,
       createdAt,
       updatedAt
    }
  ]
}
```
#### Add comment for product
##### Request
* Require Authentication: True
* URL /api/reviews
* Methods: POST
* Body: 
```
{
  product_id,
  user_id,
  comment,
  rating
}
```
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 201
* Body:
```
{
  product_id,
  user_id,
  comment,
  rating
}
```

#### Edit comment for product
##### Request
* Require Authentication: True
* URL /api/reviews/:review_id
* Methods: PUT
* Body: 
```
{
  product_id,
  user_id,
  comment,
  rating
}
```
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 201
* Body:
```
{
  product_id,
  user_id,
  comment,
  rating
}
```


#### Delete a comment 
##### Request
* Require Authentication: True
* URL /api/reviews/:review_id
* Methods: DELETE
* Body: None
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body:
```
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

#### Add Query filters to GET ALL PRODUCTS 
##### Request
* URL: /api/products
* Query Parameters: 
  * name in search bar
* Methods: GET
* Body: 
##### Successful Response
* Header: 
  * Content-Type: application/json
* Status Code: 200
* Body: 
```
{ 
  "Products": [ 
    {
      name, 
      price, 
      description, 
      images
    }
  ]
}
```
