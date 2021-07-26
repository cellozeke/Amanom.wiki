# Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* indices on `username, email, session_token, unique: true`

***

## `snacks`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null                  |
| `description` | string    | not null                  |
| `price`       | integer   | not null                  |
| `rating`      | integer   |                           |

***

## `orders`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `completed`   | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`

* index on `user_id`

***

## `order_items`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `order_id`    | integer   | not null, indexed, foreign key |
| `snack_id`    | integer   | not null, indexed, foreign key |
| `quantity`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `order_id` references `orders`

* `snack_id` references `snacks`

* index on `[order_id, snack_id], unique: true`

***

## `reviews`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `reviewer_id` | integer   | not null, indexed, foreign key |
| `snack_id`    | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `body`        | string    | not null                       |
| `stars`       | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `reviewer_id` references `users`

* `snack_id` references `snacks`

* index on `[reviewer_id, snack_id], unique: true`