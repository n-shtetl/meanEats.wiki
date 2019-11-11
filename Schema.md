### `Users` 
| Column name   | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `email`         | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* index on `id, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `Comments`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `post_id`    | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* `user_id` references `users`
* `post_id` references `posts`

### `Posts`

| column      | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null              |
| `body`      | string    | not null              |
| `author_id` | integer   | not null, foreign key |

* `author_id` references `authors`

### `Tags`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `tag`       | string    | not null, indexed     |

### `PostToTags`


| column name | data type | details               |
|-------------|-----------|-----------------------|
| `post_id`   | integer   | not null, foreign_key |
| `tag_id`    | integer   | not null, foreign_key |

* `post_id` references `posts`
* `tag_id` references `tags`

### Authors

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `name`      | string    | not null              |

ToDo's: Add more columns to post
