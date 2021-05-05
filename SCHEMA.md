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
| `color_name` | STRING | not null |
| `details` | TEXT | not null |
| `price` | FLOAT | not null, index |
* HAS_AND_BELONGS_TO_MANY: carts
* HAS_AND_BELONGS_TO_MANY: gender 
* HAS_AND_BELONGS_TO_MANY: shape
* HAS_AND_BELONGS_TO_MANY: color 
* HAS_AND_BELONGS_TO_MANY: material 
* HAS_AND_BELONGS_TO_MANY: nose_bridge 

## FILTER OPTIONS
### GENDER
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `gender` | STRING | not null |
* GENDER - men, women
##### GENDER // PRODUCTS JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `product_id` | INTEGER | not null |
| `gender_id` | INTEGER | not null |


### FRAME WIDTH
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `frame_width` | STRING | not null |
* FRAME WIDTH - extra narrow, narrow, medium, wide, extra wide
##### FRAME WIDTH // PRODUCTS JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `product_id` | INTEGER | not null |
| `size_id` | INTEGER | not null |

### SHAPE
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `shape` | STRING | not null |
* SHAPE - rectangle, square, round, cat-eye, aviator
##### SHAPE // PRODUCTS JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `product_id` | INTEGER | not null |
| `shape_id` | INTEGER | not null |

### COLOR
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `color` | STRING | not null |
* COLOR CATEGORY - black, tortoise, two-tone, crystal, grey, brown, silver, gold, blue , pink, green, red
##### COLOR // PRODUCTS JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `product_id` | INTEGER | not null |
| `color_id` | INTEGER | not null |

### MATERIAL
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `material` | STRING | not null |
* MATERIAL - acetate, metal, mixed
##### MATERIAL // PRODUCTS JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `product_id` | INTEGER | not null |
| `material_id` | INTEGER | not null |

## NOSE BRIDGE
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `nose` | STRING | not null |
* NOSE BRIDGE - standard, low-bridge fit
#### NOSE BRIDGE // PRODUCTS JOINS
| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| `id` | INTEGER | not null, primary key, unique |
| `product_id` | INTEGER | not null |
| `nose_id` | INTEGER | not null |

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
| `frame_width_id` | INTEGER | not null |
| `prescription_type` | STRING | not null | 
| `prescription_method` | STRING | not null | 
| `lens_type` | STRING | not null |
| `lens_material` | STRING | not null |
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |
##### CATEGORY OPTIONS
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
| `frame_width_id` | INTEGER | not null |
| `created_at` | DATETIME | not null |
| `updated_at` | DATETIME | not null |
* LIMIT: 5/cart_id
* BELONGS_TO: tryon_cart
##### CATEGORY OPTIONS