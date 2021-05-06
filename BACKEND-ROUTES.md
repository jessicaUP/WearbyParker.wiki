***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***
# BACKEND ROUTES

## HTML
* `GET /StaticPageController#root`

***


##### API ENDPOINTS
## USERS
#### SESSION
* `POST /api/session`  =  Login user 
* `DELETE /api/session`  =  Logout user 

#### USERS INFORMATION
* `GET /api/users`  =  Returns the user information 
   * (filtered by data/params)* 
* `POST /api/users`  =  Sign up user 
* `PATCH /api/users/:id` = Updates user information

> #### ADDRESSES
> * `GET /api/addresses`  =  Returns the user's addresses 
>   * (filtered by data/params)* 
> * `POST /api/addresses`  =  Creates new address 
> * `PATCH /api/addresses/:id` = Updates address
> * `DELETE /api/addresses/:id`  =  Remove address 


***

## PRODUCTS
* `GET /api/products/:id`  =  Returns selected product
> (Note to Paloma-- They only ever show products based off gender, so am I good to leave off the `GET /api/products`?)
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
>    * (filtered by data/params)
* `GET /api/cart`  =  Returns user's cart 
* `POST /api/cart` = Adds product to cart
* `PATCH /api/cart/:product_id` = Updates the product quantity
* `DELETE /api/cart/:product_id` = Remove product



