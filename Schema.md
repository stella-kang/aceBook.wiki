# PostgreSQL Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| Updated_at      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| content     | text      | not null                       |
| profile_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `author_id`, which references `users`
* index on  `profile_id`, which references `users`

## `comments`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| content     | text      | not null                       |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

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
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| author_id     | integer   | not null, indexed, foreign key |
| likeable_type | string    | not null, indexed              |
| likeable_id   | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `likable_type` will have a value of `post` or `comment` because this table will have a polymorphic association - making both comments and posts likable
* index on `likable_type`
* index on `likeable_id`, which references either `comments` or `posts
* index on `authors_id`, which references `users`

## `notifications`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| body            | text      | not null                       |
| notifiable_type | string    | not null, indexed              |
| notifiable_id   | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* `notifiable_type` will have a value of `post` or `comment` because this table will have a polymorphic association - comments, posts, messages, and likes are able to trigger a notification
* index on `notifiable_type`
* index on `notifiable_id`, which references either `users`, `comments`, `messages`, or `likes`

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
| user_id       | integer   | not null, indexed, foreign key |
| user_nickname | string    |                                |
| title         | string    |                                |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on `user_id`, which references `users`

## `photos`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| image       | string    | not null                       |
| caption     | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `author_id`, which references `users`

## `albums`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| photo_id    | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `author_id`, which references `users`
* index on `photo_id`, which references `photos`
