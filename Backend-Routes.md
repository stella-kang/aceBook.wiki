## HTML
* `GET /` `StaticPagesController#Root`

## API Endpoints
### `users`
* `GET /api/users/:id` - fetch information of a particular user
* `GET /api/users/:id` - fetch information of a particular user
* `POST /api/users` - user sign up
* `PATCH /api/users/:id` - edit a user's profile and account details

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `newsfeed`
* `GET api/users/:user_id/profile` - returns all posts for newsfeed feature

### `profile`
* `GET /api/profile` - returns all posts for the wall feature

### `posts`
* `POST /api/posts` - add a post to a user's profile or the news feed
* `PATCH /api/posts` - edit a post
* `DELETE /api/posts` - delete a post

### `comments`
* `POST /api/posts/:post_id/comments` - add a comment to a post
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `friends`
* `GET /api/users/:user_id/friends` - send a friend request
* `POST /api/friends` - send a friend request
* `POST /api/friends/:id` - update a friend request by approving
* `DELETE /api/friends:/id` - remove a friend

