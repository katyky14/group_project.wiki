# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays twenty products and their price, as well as a navigation bar with login/signup or logout buttons.

* `GET /`

## `/products`

This page displays a form with which a logged in user can craft a new product listing, as well as a navigation bar with login/signup or logout buttons.

* `POST /products/new-product`

## `/products/:productId`

This page displays individual products with associated Reviews/Comments, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Product, this page also displays an update and delete button.  Logged in users can add the Product to their Shopping Cart on this page, and can post Reviews/Comments.  The logged in owners of those Reviews/Comments can update or delete them.

* `GET /products/:productid`