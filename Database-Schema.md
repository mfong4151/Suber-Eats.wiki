## Users Table

| column name      | type   | details                                               |
|------------------|--------|-------------------------------------------------------|
| email            | string | not null, indexed, unique                             |
| password_digest  | string | not null                                              |
| name             | string | not null                                              |
| phone_number     | string | not null                                              |
| session_token    | string | not null, indexed, unique                             |
| created_at       | datetime| not null                                              |
| updated_at       | datetime| not null                                              |
| latitude         | float  | not null                                              |
| longitude        | float  | not null                                              |


## CartItems Table

| column name  | type   | details                                               |
|--------------|--------|-------------------------------------------------------|
| menu_item_id | bigint | not null                                              |
| cart_id      | bigint | not null                                              |
| quantity     | integer| not null                                              |
| created_at   | datetime| not null                                              |
| updated_at   | datetime| not null                                              |

## Carts Table

| column name    | type   | details                                                |
|----------------|--------|--------------------------------------------------------|
| user_id        | bigint | not null                                               |
| restaurant_id  | bigint | not null                                               |
| created_at     | datetime | not null                                               |
| updated_at     | datetime | not null                                               |

## MenuItems Table

| column name   | type   | details                                                |
|---------------|--------|--------------------------------------------------------|
| item_name     | string | not null                                               |
| price         | float  | not null                                               |
| menu_id       | bigint | not null                                               |
| created_at    | datetime| not null                                               |
| updated_at    | datetime| not null                                               |
| description   | string |                                                       |
| header        | string |                                                       |

## Menus Table

| column name     | type   | details                                              |
|-----------------|--------|------------------------------------------------------|
| restaurant_id   | bigint | not null                                             |
| created_at      | datetime| not null                                             |
| updated_at      | datetime| not null                                             |

## Restaurants Table

| column name    | type   | details                                               |
|----------------|--------|-------------------------------------------------------|
| name           | string | not null                                              |
| address        | string | not null                                              |
| state_code     | string | not null                                              |
| city           | string | not null                                              |
| rating         | float  | not null                                              |
| longitude      | float  | not null                                              |
| latitude       | float  | not null                                              |
| created_at     | datetime | not null                                             |
| updated_at     | datetime | not null                                             |
| cuisine_type   | string |                                                       |
| avg_price      | integer|                                                       |

## Reviews Table

| column name    | type   | details                                                |
|----------------|--------|--------------------------------------------------------|
| body           | text   | not null                                               |
| restaurant_id  | bigint | not null                                               |
| user_id        | bigint | not null                                               |
| created_at     | datetime | not null                                               |
| updated_at     | datetime | not null                                               |

## Transactions Table

| column name     | type   | details                                                |
|-----------------|--------|--------------------------------------------------------|
| user_id         | bigint | not null                                               |
| restaurant_id   | bigint | not null                                               |
| transaction_sum | float  | not null                                               |
| created_at      | datetime | not null                                               |
| updated_at      | datetime | not null                                               |
| review_left     | boolean|                                                       |

