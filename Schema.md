## `users`

| column name      | data type | details                               |
|------------------|-----------|---------------------------------------|
| `id`             | uuid     | not null, unique, indexed, primary key|
| `username`       | string    | not null, unique, indexed             |
| `email`          | string    | not null, unique, indexed             |
| `password_digest`| string    | not null                              |
| `session_token`  | string    | not null, unique, index               |
| `created_at`     | datetime  | not null                              |
| `updated_at`     | datetime  | not null                              |

- Each `user` has many `comments`
- `users` have many `workspaces` through `memberships`

## `workspaces`

| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | uuid      | not null, unique, indexed, primary key |
| `type`       | string    | not null                               |
| `domain`     | string    | not null, unique, indexed              |
| `name`       | string    | not null                               |
| `icon`       | string    |                                        |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

- `workspaces` have many `users` through `memberships`
- Each `workspace` has many `blocks`

## `memberships`

| column name    | data type | details                                |
|----------------|-----------|----------------------------------------|
| `id`           | uuid      | not null, unique, indexed, primary key |
| `workspace_id` | uuid      | not null, foreign key                  |
| `user_id`      | uuid      | not null, foreign key                  |
| `role`         | string    | not null                               |
| `created_at`   | datetime  | not null                               |
| `updated_at`   | datetime  | not null                               |

## `permissions`

| column name    | data type | details                                |
|----------------|-----------|----------------------------------------|
| `id`           | uuid      | not null, unique, indexed, primary key |
| `block_id`     | uuid      | not null, foreign key                  |
| `user_id`      | uuid      | not null, foreign key                  |
| `access_level` | string    | not null                               |
| `created_at`   | datetime  | not null                               |
| `updated_at`   | datetime  | not null                               |

## `blocks`

| column name   | data type | details                               |
|---------------|-----------|---------------------------------------|
| `id`          | uuid      | not null, unique, indexed, primary key|
| `workspace_id`| uuid      | not null, unique, indexed, foreign key|
| `block_ type` | string    | not null                              |
| `properties`  | string    | not null                              |
| `format`      | string    | not null                              |
| `content`     | json      | not null, indexed                     |
| `parent`      | uuid.     | not null, indexed, foreign key        |
| `created_at`  | datetime  | not null                              |
| `updated_at`  | datetime  | not null                              |

- Each `block` belongs to a `workspace`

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

- Each `image` belongs to a `user`

## `comments`

| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | uuid      | not null, unique, indexed, primary key |
| `type`       | string    | not null                               |
| `block_id`   | uuid      | not null                               |
| `body`       | text      | not null                               |
| `status`     | string    | not null, indexed                      |
| `content`    | array     | not null, indexed                      |
| `parent`     | uuid      | not null, indexed                      |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

- Each `comment` belongs to a `user`