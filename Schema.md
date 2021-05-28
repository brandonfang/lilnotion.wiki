## `users`

| column name      | data type | details                               |
|------------------|-----------|---------------------------------------|
| `id`             | integer   | not null, unique, indexed             |
| `username`       | string    | not null, primary key, unique, indexed|
| `email`          | string    | not null, unique, indexed             |
| `password_digest`| string    | not null                              |
| `session_token`  | string    | not null, unique, index               |
| `created_at`     | datetime  | not null                              |
| `updated_at`     | datetime  | not null                              |

Each `user` has many `blocks`, `images`, and `comments`

## `blocks`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | string    | not null, unique, indexed |
| `type`       | string    | not null                  |
| `properties` | string    | not null                  |
| `format`     | string    | not null                  |
| `content`    | array     | not null, indexed         |
| `parent`     | string    | not null, indexed         |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

Each `block` belongs to a `user`

## `images`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | string    | not null, unique, indexed |
| `type`       | string    | not null                  |
| `properties` | string    | not null                  |
| `format`     | string    | not null                  |
| `content`    | array     | not null, indexed         |
| `parent`     | string    | not null, indexed         |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

Each `image` belongs to a `user`

## `comments`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | string    | not null, unique, indexed |
| `type`       | string    | not null                  |
| `block_id`   | string    | not null                  |
| `body`       | text      | not null                  |
| `status`     | string    | not null, indexed         |
| `content`    | array     | not null, indexed         |
| `parent`     | string    | not null, indexed         |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

Each `comment` belongs to a `user`