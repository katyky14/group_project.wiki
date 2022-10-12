## Product Listings
#### Create
* As a user I would like to be able to list a product I made by hand for sale on the site.
    * When I am on `/new-product`:
        * I can click 'Create Listing' to create a new listing of a product I'm selling.

#### Read
* As a user I would like to be able to see potential products that I am interested in buying.
    * When I am on a `/products/:productId` or `/products` page:
        * I should be able to see an image of the product and be given it's details.

#### Update
* As a user I would like to be able to make changes to my prior item listings. 
    * When I am on a `/products/:productId` page:
        * I should be able to edit details and sales pitch of a product I'm selling.
        * I should be able to edit the quantity in stock, or post 'out of stock'.
        * I should be able to change or add new images of a product I'm selling.

#### Delete
* As a user I would like to be able to remove prior item listings that I no longer make.
    * When I am on a `/products/:productId` page:
        * I can click "Remove listing" to permanently delete the listing of a product I'm no longer selling.

## Shopping Cart
#### Create
* As a user I want to add multiple items I want to buy into one transaction.
    * When I am on a `/products/:productId` page:
        * I want to be able to add a product I'm interested in to my shopping cart.

#### Read
* As a user I want to have a list of items I want to buy.
    * When I'm on any page:
        * I want to be able to see what products I've added to my shopping cart.

#### Update
* As a user I want to be able to modify the quantity of items in my list of items that I want to buy.
    * When I'm on any page:
        * I can click on an up or down arrow to change the quantity of the products in my shopping cart.

#### Delete
* As a user I want to be able to remove items from my list of items I want to buy.
    * When I'm on any page:
        * I can click on an X to remove the product in my shopping cart.

## Comments/Reviews
#### Create
* As a user I want to be able to give my opinion/review on products.
    * When I am on a `/products/:productId` page:
        * I should be able to write and submit a review of that product.
            * So I can share my thoughts on the quality of the product and the customer service provided by the seller.

#### Read
* As a user I want to be able to see others' opinions/reviews on products I am interested in.
    * When I am on a `/products/:productId` page:
        * I should be able to see all the reviews of that particular product left by other buyers.
            * So I can learn more about the quality of the product.
            * So I can learn more about the quality of the customer service provided by that seller.

#### Update
* As a user I want to be able to edit my review to better reflect my opinion. 
    * When I'm on the `/products/:productId`, or `/user/:userId/reviews` pages:
        * I can click "Edit" to make changes to the reviews I have posted.
            * So I can fix any typos I made in my review.

#### Delete
* As a user I want to be able to delete my prior reviews.
    * When I'm on the `/products/:productId`, or `/user/:userId/reviews` pages:
        * I can click "Delete" to permanently delete a review I have posted.
            * So that I can retract any incorrect or poorly worded reviews I made.

## Search
#### Create
* As a user I want to be able to search the site for something special I want.
    * When I'm on any page:
        * I want to type into a search bar the name of the product I'm interested in.

#### Read
* As a user I want the site to display the special items I searched for.
    * After I've submitted a search, I want to be redirected to a page displaying my search results.
