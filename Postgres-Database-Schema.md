<div align="center"><img src="https://i.insider.com/5fdbbdffd366e60018098bdc?width=1000&format=jpeg&auto=webp" width="380"></div>

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `name`            | string        | not null, indexed         |
| `email`           | string        | not null, indexed, unique |
| `buying_power`    | integer       | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

- index on `name`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `stocks`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed         |
| `ticker`        | string        | not null, indexed, unique |
| `price`         | integer       | not null                  |
| `description`   | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- index on `name`
- index on `ticker, unique: true`

## `cryptocurrency`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed         |
| `ticker`        | string        | not null, indexed, unique |
| `price`         | integer       | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- index on `name`
- index on `ticker, unique: true`

## `assets`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `owner_id`      | integer       | not null, indexed, foreign key |
| `stock_id`      | integer       | not null indexed, foreign key  |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `owner_id` references `users`
- `stock_id` references `stocks`
- index on `[:owner_id, :stock_id], unique: true`

## `watchlist`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `watcher_id`    | integer       | not null, indexed, foreign key |
| `stock_id`      | integer       | not null indexed, foreign key  |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `watcher_id` references `users`
- `stock_id` references `stocks`
- index on `[:watcher_id, :stock_id], unique: true`
