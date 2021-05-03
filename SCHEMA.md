***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***

# USERS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `first_last_name` | STRING | not null, index |
| `email` | STRING | not null, unique, index |
| `password_digest` | STRING | not null |
| `session_token` | STRING | not null, unique, index |
| `receive_emails` | BOOLEAN | default true |
| `receive_texts` | BOOLEAN | default false
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |

* HAS_MANY: addresses
* HAS_ONE: cart
* HAS_MANY: cart_items THROUGH: CART
* HAS_MANY: tryon_items THROUGH: CART


### ADDRESSES
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `user_id` | INTEGER | not null |
| `first_name` | STRING | not null | 
| `last_name` | STRING | not null |
| `street_address` | STRING | not null |
| `apt_suite` | STRING | |
| `company` | STRING | |
| `state` | STRING | not null |
| `zip_code` | INTEGER | not null |
| `country` | STRING | not null |
| `phone_number` | INTEGER | not null | 
* BELONGS_TO: user


***
# PRODUCTS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `name` | STRING | not null, index |
| `details` | TEXT | not null |
| `price` | INTEGER | not null, index |
| `gender` | STRING | not null, index |
| `size` | STRING | not null |
| `shape` | STRING | not null |
| `color_name` | STRING | not null |
| `color_category` | STRING | not null |
| `material` | STRING | not null |
| `nose_bridge` | STRING | not null |
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |
* HAS_AND_BELONGS_TO_MANY: carts 
##### CATEGORY OPTIONS
* GENDER - men, women
* SIZE - extra narrow, narrow, medium, wide, extra wide
* SHAPE - rectangle, square, round, cat-eye, aviator
* COLOR CATEGORY - black, tortoise, two-tone, crystal, grey, brown, silver, gold, blue , pink, green, red
* MATERIAL - acetate, metal, mixed
* NOSE BRIDGE - standard, low-bridge fit


***
# CART
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `user_id` | INTEGER | not null, index | 
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |

* BELONGS_TO: user
* HAS_MANY: products
* HAS_MANY: tryon_products

#### PRODUCT // CART JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `cart_id` | INTEGER | not null, unique, index |
| `product_id` | INTEGER | not null, index |
| `quantity` | INTEGER | not null |
| `frame_width` | STRING | not null |
| `perscription_type` | STRING | not null | 
| `lense_type` | STRING | not null |
| `lens_material` | STRING | not null |
| `perscription_method` | STRING | not null | 
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |
##### CATEGORY OPTIONS
* FRAME WIDTH - extra narrow, narrow, medium, wide, extra wide
* PRESCRIPTION TYPE - single-vision, progressives, non-prescription, readers
* LENS TYPE - classic, blue-light-filtering, light-responsive
* LENS MATERIAL - polycarbonate, 1.67 high-index
* PRESCRIPTION METHOD - upload, email, doctor


#### PRODUCT (TRY-ON) // CART JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `cart_id` | INTEGER | not null, unique, index |
| `product_id` | INTEGER | not null, index |
| `frame_width` | STRING | not null |
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |
* LIMIT: 5/cart_id
* BELONGS_TO: tryon_cart
##### CATEGORY OPTIONS
* FRAME WIDTH - extra narrow, narrow, medium, wide, extra wide
