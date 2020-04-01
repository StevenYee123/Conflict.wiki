# Schema
## `users`
|     Column Name    | Data Type  |         Details          |
|--------------------|------------|--------------------------|
| `id`               |   integer  | not null, primary key    |
| `username`         |   string   | not null, indexed, unique|
| `email`            |   string   | not null, indexed, unique|
| `password_digest`  |   string   | not null                 |
| `session_token`    |   string   | not null, indexed, unique|
| `created_at`       |  datetime  | not null                 |
| `updated_at`       |  datetime  | not null                 |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `servers`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |   integer  | not null, primary key          |
| `name`             |   string   | not null, indexed, unique      |
| `leader_id`        |   integer  | not null, indexed, foreign key |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `leader_id` references `users`
* index on `name, unique: true`
* index on `leader_id`

## `server_members`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |   integer  | not null, primary key          |
| `server_id`        |   integer  | not null, indexed, foreign key |
| `user_id`          |   integer  | not null, indexed, foreign key |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `server_id` references `servers`
* `user_id` references `users`
* index on `server_id`
* index on `user_id`

## `channels`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |   integer  | not null, primary key          |
| `name`             |   string   | not null, indexed              |
| `server_id`        |   integer  | not null, indexed, foreign key |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `server_id` references `servers`
* index on `name`
* index on `server_id`

## `messages`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |  integer   | not null, primary key          |
| `body`             |  string    | not null                       |
| `author_id`        |  integer   | not null, indexed foreign key  | 
| `channel_id`       |  integer   | not null, indexed foreign key  |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`

## `dm_memberships`
|     Column Name    | Data Type  |           Details               |
|--------------------|------------|---------------------------------|
| `id`               |  integer   | not null, primary key           |
| `user1_id`         |  integer   | not null, indexed, foreign key  |
| `user2_id`         |  integer   | not null, indexed, foreign key  |
| `server_id`        |  integer   | not null, indexed, foreign key  |
| `created_at`       |  datetime  | not null                        |
| `updated_at`       |  datetime  | not null                        |
* `user1_id` and `user2_id` references `users`
* `server_id` references `server`
* index on `user1_id`
* index on `user2_id`
* index on `server_id`