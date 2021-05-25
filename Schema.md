## `users`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key, indexed |
| `username`       | string    | not null, unique, indexed      |
| `email`          | string    | not null, unique, indexed      |
| `password_digest`| string    | not null                       |
| `session_token`  | string    | not null, unique, index        |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |


## `blocks`




## `images`




## `comments`