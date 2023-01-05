
## Users Table

| column name     | type     | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| first_name      | string   | not null                  |
| last_name       | string   | not null                  |
| email           | string   | not null, indexed, unique |
| session_token   | string   | not null                  |
| password_digest | string   | not null                  |
| phone_number    | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

## Restaurants

| column name | type     | details                        |
|-------------|----------|--------------------------------|
| id          | bigint   | not null, primary key          |
| name        | string   | not null                       |
| address     | string   | not null, unique               |
| state_code  | string   | not null,                      |
| city        | string   | not null,                      |
| longitude   | float    | null, false                    |
| latitude    | float    | null, false                    |
| rating      | float    |                                |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |


## Menu

| column name   | type     | details                                |
|---------------|----------|----------------------------------------|
| id            | bigint   | not null, primary key                  |
| restaurant_id | bigint   | not null, indexed, foreign key         |=
| created_at    | datetime | not null                               |
| updated_at    | datetime | not_null                               |


## Menu Items

| column name | type     | details                      |
|-------------|----------|------------------------------|
| id          | bigint   | not null, primary key        |
| item_name   | string   | not null                     |
| menu_id     | bigint   | not null, index, foreign key |
| item_price  | float    | not null                     |
| created_at  | datetime | not null                     |
| updated_at  | datetime | not null                     |

## Transactions

| column name     | type     | details                      |
|-----------------|----------|------------------------------|
| id              | bigint   | not null, primary key        |
| restaurant_id   | bigint   | not null, index, foreign key |
| user_id         | bigint   | not null, index, foreign key |
| transaction_sum | float    | not null                     |
| created_at      | datetime | not null                     |
| updated_at      | datetime | not null                     |

## Cart Items

| column name | type     | details                      |
|-------------|----------|------------------------------|
| id          | bigint   | not null, primary key        |
| menu_item_id| bigint   | not null, index, foreign key |
| user_id     | bigint   | not null, index, foreign key |
| quantity    | integer  | not null                     |
| created_at  | datetime | not null                     |
| updated_at  | datetime | not null                     |


## Reviews

| column name   | type     | details                        |
|---------------|----------|--------------------------------|
| id            | bigint   | not null, primary key          |
| user_id       | bigint   | not null, index, foreign key   |
| restaurant_id | bigint   | not null, indexed, foreign key |
| rating        | float    | not null                       |
| review        | text     | not null                       |
| created_at    | datetime | not null                       |
| updated_at    | datetime | not null                       |
