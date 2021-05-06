***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***
# FRONTEND ROUTES

## FRONTEND COMPONENTS
* `Root`
  * `App`
    * `Announcement`
    * `TopNavBar`
      * `Search` (Bonus Feature)
      * Account
      * Cart
    * `NavBar`
      * HomeTryOn 
      * Eyeglasses
      * Sunglasses
   * [MAIN COMPONENT]
   * `Footer`

***

Routes defined below will determine the MAIN COMPONENT. All pages/information can be accessed without login, except for user-specific pages (account, addresses).

***

### MAIN COMPONENT
* ` / ` 
  * `SplashContent`

#### USER
* `/login`
  * `LoginForm`
      * email_address
      * password
* `/signup`
  * `SignupForm`
      * first_last_name
      * email_address
      * password
* `/account`
   * profile
   * addresses
* `/addresses`
    * add
    * `AddressIndex`
       * `AddressShow`
       * edit
       * delete
* `/addresses/new`
    * `AddressCreate`
       * first_name
       * last_name
       * street_address
       * apt_suite
       * company
       * city
       * state
       * zip_code
       * phone
* `/addresses/:address_id`
    * `AddressEdit` - same as above

#### PRODUCTS
* `/products`
  * `TryonToggle`
  * `ProductsIndex`
      * `TryonFeatures` (if the Tryon is activated)
         * Add
         * Message that it was added
      * name
      * `colorOptions`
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
   * `SearchBar`
   * `ResultsIndex`
      * name
      * colorName

