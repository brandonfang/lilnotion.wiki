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