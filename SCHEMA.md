***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***

# USERS

| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| ID | INTEGER | not null, primary key, unique |
| FIRST & LAST NAME | STRING | not null, index |
| EMAIL | STRING | not null, unique, index |
| PASSWORD DIGEST | STRING | not null |
| SESSION TOKEN | STRING | not null, unique, index |
| CREATED_AT | DATETIME | not null |
| UPDATED_AT | DATETIME | not null |

***


# PRODUCTS

| COLUMN NAME | DATA TYPE | DETAILS |
| ----------- | ----------- | ----------- |
| ID | INTEGER | not null, primary key, unique |
| NAME | STRING | not null, unique, index |
| DETAILS | TEXT | not null |
| PRICE | INTEGER | not null, index |
| SIZE | STRING | not null, { extra narrow, narrow, medium, wide, extra wide } |
| SHAPE | STRING | not null, { rectangle, square, round, cat-eye, aviator } |
| COLOR NAME | STRING | not null |
| COLOR CATEGORY | STRING | not null, { black, tortoise, two-tone, crystal, grey, brown, silver, gold, blue , pink, green, red } |
| MATERIAL | STRING | not null, { acetate, metal, mixed } |
| NOSE BRIDGE | STRING | not null, { standard, low-bridge fit } |


