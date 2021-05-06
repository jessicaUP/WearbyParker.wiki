***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***
# BACKEND ROUTES

## HTML
* `GET /StaticPageController#root`

##### API ENDPOINTS

## SESSION
* `POST /api/session`  =  Login user 
* `DELETE /api/session`  =  Logout user 

## USERS
* `GET /api/users`  =  Returns the user's information 
* `POST /api/users`  =  Sign up user 

> #### ADDRESSES
> * `GET /api/addresses`  =  Returns the user's addresses 
>   * (filtered by data/params)* 
> * `POST /api/addresses/:id`  =  Creates new address 
> * `DELETE /api/addresses/:id`  =  Remove address 


***

## PRODUCTS
* `GET /api/products/:id`  =  Returns selected product
> (Note to Paloma-- They only ever show products based off gender, so am I good to leave off the `GET /api/products`? )
> #### GENDER
> * `GET /api/gender/:id`  =  Returns product list of selected gender
> #### FRAME WIDTH
> * `GET /api/frameWidth/:id`  =  Returns product list of selected frame width
> #### SHAPE
> * `GET /api/shape/:id`  =  Returns product list of selected shape
> #### COLOR
> * `GET /api/color/:id`  =  Returns product list of selected color
> #### MATERIAL
> * `GET /api/material/:id`  =  Returns product list of selected material
> #### NOSE BRIDGE
> * `GET /api/noseBridge/:id`  =  Returns product list of selected nose bridge

***

## CART
* `GET /api/cart`  =  Returns user's cart 
>    * (filtered by data/params)
* `GET /api/cart/:id`  =  Returns selected product
* `POST /api/cart` = Adds product to cart
>    * (filtered by data/params)
* `PATCH /api/cart/:id` = Updates the product quantity
* `DELETE /api/cart/:id` = Remove product



