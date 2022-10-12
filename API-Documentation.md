# Api Routes

## User

### Get current user and log in
 * URL: /api/session

### Products
#### Get all products
* URL: /api/products
* Methods: GET
* Request Body: 
* Response Body: { products: name, price, description, images}

#### Get product by id
* URL: /api/products/:id
* Methods: GET
* Request Body: 
* Response Body: { products: name, price, description, images}  

#### Get product by the current owner
* URL: /api/products/owner
* Methods: GET
* Request Body: 
* Response Body: { products: name, price, description, images} 
  
#### Add a product
* URL: /api/products
* Methods: POST
* Request Body: { name, price, description, image, quantity }
* Response Body: { "201", name, price, description, image, quantity }

#### Edit a product listing
##### Request
* URL: /api/products/:id
* Methods: PUT
* Body: { name, price, description, image, quantity }
##### Response
* Body: { "201", name, price, description, image, quantity }

#### Delete a product
* URL: /api/products/:id
* Methods: DELETE
* Request Body: 
* Response Body: {"Successfully Deleted"}

## Shopping Cart
#### Get 


