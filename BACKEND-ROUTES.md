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

* `GET /api/gender/:id`  =  Returns gender's product list. 
     - Only one gender is requested at a time
     - additional filtering handled by query string
           - size, shape, color, material, nose_bridge


***

## CART
>    * (filtered by data/params)
* `GET /api/cart`  =  Returns user's cart 
* `POST /api/cart` = Adds product to cart
* `PATCH /api/cart/:product_id` = Updates the product quantity
* `DELETE /api/cart/:product_id` = Remove product



