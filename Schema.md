# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| content     | text      | not null                       |
| profile_id  | integer   | optional, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `author_id`, which references `users`
* index on  `profile_id`, which references `users` and will be optional

## `comments`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| id                  | integer   | not null, primary key          |
| author_id           | integer   | not null, indexed, foreign key |
| content             | text      | not null                       |
| post_id             | integer   | not null, indexed, foreign key |
| created_at          | datetime  | not null                       |
| updated_at          | datetime  | not null                       |

* index on `authors id`, which references `users`
* index on `post_id`, which references `posts`

## `friends`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| friend_id   | integer   | not null, indexed, foreign key |
| status      | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `user_id`, which references `users`
* index on `friend_id`, which references `users`
* index on `[user_id, friend_id] unique: true`

# Bonus

## `likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| likeable    | reference | polymorphic: true              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `likable` will have a value of `post` or `comment` and point to a specific `post` or `comment` because this table will have a polymorphic association - making both comments and posts can be associated with likes
* index on `authors_id`, which references `users`

## `messages`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| author_id    | integer   | not null, indexed, foreign key |
| chat_id      | integer   | not null, indexed, foreign key |
| body         | text      | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* index on `author_id`, which references `users`
* index on `chat_id`, which references `chats`

## `chats`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user1_id      | integer   | not null, indexed, foreign key |\
| user2_id      | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on `user1_id`, which references `users`
* index on `user2_id`, which references `users`