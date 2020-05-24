# Postgres Database Schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `first_name` | string | not null |
| `shop_name` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username`, unique:true 
* index on `email, unique:true`
* index on `session_token, unique: true`

## `products`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, foreign key |
| `description` | string | not null | 
| `category` | string | not null |
| `price` | float | not null |
| `seller_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `seller_id`


## `carts`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `item_count` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id`
* index on `product_id`

## `cart_items`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `cart_id` | string | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `cart_id`
* index on `product_id`


## `reviews`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `body` | text | not null, indexed, foreign key |
| `author_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `author_id`
* index on `product_id`







