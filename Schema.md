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
* `has_many` `servers` via `leader_id`
* `has_many` `server_memberships` via `user_id`
* `has_many` `messages` via `author_id`
* `has_many` `dm_messages` via `user1_id` and `user2_id`


## `servers`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |   integer  | not null, primary key          |
| `name`             |   string   | not null, indexed, unique      |
| `leader_id`        |   integer  | not null, indexed, foreign key |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `belongs_to` `users` via `leader_id`
* `has_many` `channels` via `server_id`

## `server_members`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |   integer  | not null, primary key          |
| `server_id`        |   integer  | not null, indexed, foreign key |
| `user_id`          |   integer  | not null, indexed, foreign key |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `belongs_to` `server` via `server_id` 
* `belongs_to` `users` via `user_id`

## `channels`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |   integer  | not null, primary key          |
| `name`             |   string   | not null, indexed              |
| `server_id`        |   integer  | not null, indexed, foreign key |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `belongs_to` `servers` via `server_id`
* `has_many` `messages` via `channel_id`

## `messages`
|     Column Name    | Data Type  |           Details              |
|--------------------|------------|--------------------------------|
| `id`               |  integer   | not null, primary key          |
| `body`             |  string    | not null                       |
| `author_id`        |  integer   | not null, indexed foreign key  | 
| `channel_id`       |  integer   | not null, indexed foreign key  |
| `created_at`       |  datetime  | not null                       |
| `updated_at`       |  datetime  | not null                       |
* `belongs_to` `users` via `author_id`
* `belongs_to` `channel` via `channel_id`

## `dm_memberships`
|     Column Name    | Data Type  |           Details               |
|--------------------|------------|---------------------------------|
| `id`               |  integer   | not null, primary key           |
| `user1_id`         |  integer   | not null, indexed, foreign key  |
| `user2_id`         |  integer   | not null, indexed, foreign key  |
| `server_id`        |  integer   | not null, indexed, foreign key  |
| `created_at`       |  datetime  | not null                        |
| `updated_at`       |  datetime  | not null                        |
* `belongs_to` `users` via `user1_id` and `user2_id` 
* `belongs_to` `server` via `server_id`