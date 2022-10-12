# Api Routes

## User

### Get current user and log in
 * URL: /api/session

### Products
#### Get all products
##### Request
* URL: /api/products
* Methods: GET
* Body: 
##### Response
* Body: { products: name, price, description, images}

#### Get product by id
##### Request
* URL: /api/products/:id
* Methods: GET
* Body: 
##### Response
* Body: { products: name, price, description, images}  

#### Get product by the current owner
##### Request
* URL: /api/products/owner
* Methods: GET
* Body: 
##### Response
* Body: { products: name, price, description, images} 
  
#### Add a product
##### Request
* URL: /api/products
* Methods: POST
* Body: { name, price, description, image, quantity }
##### Response
* Body: { "201", name, price, description, image, quantity }

#### Edit a product listing
##### Request
* URL: /api/products/:id
* Methods: PUT
* Body: { name, price, description, image, quantity }
##### Response
* Body: { "201", name, price, description, image, quantity }

#### Delete a product
##### Request
* URL: /api/products/:id
* Methods: DELETE
* Body: 
##### Response
* Body: {"Successfully Deleted"}

## Shopping Cart
#### Get 


