## PostgreSQL

### `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `gender`          | string    | not null                  |
| `birthdate`       | date      | not null                  |
| `bio`             | text      |                           |
| `password_digest` | string    | not null, unique          |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* has_many `:posts`
* has_many `:comments`
* has_many `:likes`
* has_many `:friends` through `:friend` source `user_id` association in `:friends` table
* has_one `:feed`

### `posts`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, foreign key, indexed |
| `feed_id`    | bigint    | not null, foreign key, indexed |
| `body`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* belongs_to `:user`
    * `user_id` references `:users`
* belongs_to `:feed`
    * `feed_id` references `:feeds`
* has_many `:likes`
* has_many `:comments`

### `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, foreign key, indexed |
| `post_id`    | bigint    | not null, foreign key, indexed |
| `body`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* belongs to `user`
    * `user_id` references `:users`
* belongs to `post`
    * `post_id` references `:posts`


### `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, foreign key, indexed |
| `post_id`    | bigint    | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* belongs to `user`
    * `user_id` references `:users`
* belongs to `post`
    * `post_id` references `:posts`

### `friends`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, foreign key, indexed |
| `friend_id`  | bigint    | not null, foreign key, indexed |
| `status`     | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* belongs_to `:user`
    * `user_id` references `:users`
* belongs_to `:friend`
    * `friend_id` references `:users`

### `feeds`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* belongs_to `:user`
    * `user_id` references `:users`
* has_many `:posts`