## HTML
* `GET /` `StaticPagesController#Root`

## API Endpoints
### `users`
* `GET /api/users/` - fetch all users
* `GET /api/users/:id` - fetch a particular user
* `POST /api/users` - user sign up
* `PATCH /api/users/:id` - edit a user's profile and account details

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `newsfeed`
* `GET api/users/:user_id/profile` - fetch all posts for newsfeed feature

### `profile`
* `GET /api/users/:user_id/profile` - fetch all posts for a particular user's wall feature

### `posts`
* `POST /api/posts` - add a post to a user's profile or the news feed
* `PATCH /api/posts` - edit a post
* `DELETE /api/posts` - delete a post

### `comments`
* `POST /api/comments` - add a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `friends`
* `GET /api/users/:user_id/friends` - fetch friends for a particular user
* `POST /api/friends` - send a friend request
* `PATCH /api/friends/:id` - update a friend request by approving
* `DELETE /api/friends/:id` - remove a friend

### `likes`
* `GET /api/likes` - get likes for the displayed content
* `POST /api/likes` - like a post or comment
* `DELETE /api/likes/:id` - remove a like

### `chats`
* `GET /api/chats` - get all chats that the current user is in
* `POST /api/chats` - create a chat

### `messages`
* `GET /api/chats/:chat_id/messages` - get all messages for a particular chat
