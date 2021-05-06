***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***
# FRONTEND ROUTES

## FRONTEND COMPONENTS
* `Root`
  * `App`
    * `Announcement`
    * `NavBar`
      * `Search` (Bonus Feature)
      * `NavLinks`
   * [MAIN COMPONENT]
   * `Footer`

***

Routes defined below will determine the MAIN COMPONENT. All pages/information can be accessed without login, except for user-specific pages (account, addresses).

***

### MAIN CONTENT
* ` / ` 
  * `SplashContent`

#### USER
* `/login`
  * `LoginForm`
      * email_address
      * password
* `/signup`
  * `SessionForm`
      * first_last_name
      * email_address
      * password
* `/account`
   * profile
   * addresses
* `/addresses`
    * `AddressIndex`
* `/addresses/:id`
    * `AddressShow`
* `/addresses/new`
    * `AddressCreate`

#### PRODUCTS
* `/products`
  * `ProductsIndex`
* `/products/:id`
   * `ProductDetail`
      * name
      * colorName
      * colorOptions
      * price
    * `ProductDescription`

### CART
* `/cart`
  * `PurchaseItems`
     * totalCost
     * `ProductSummary`
  * `TryonItems`
     * `ProductSummary`

### MODALS
* productSelection - After add to cart, pops up for additional choices (while on `/products`)
* search 