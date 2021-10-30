## HTML
* `GET /` `StaticPagesController#Root`

## API Endpoints
### `users`
* `GET /api/users` - returns information on all users for the friend search feature
* `POST /api/users` - users sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `newsfeed`
* `GET /api/newsfeed` - returns all posts for newsfeed feature

### `profile`
* `GET /api/profile` - returns all posts for the profile feature

### `posts`
* `GET /api/posts/:id` - returns details for a specific post
* `POST /api/posts` - add a post to a user's profile or the news feed
* `PATCH /api/posts` - edit a post
* `DELETE /api/posts` - delete a post

### `comments`
* `POST /api/posts/:id/comments` - add a comment to a post
* `PATCH /api/:id/comments` - edit a comment
* `DELETE /api/:id/comments` - delete a comment

### `friends`
* `POST /api/friends` - send a friend request
* `DELETE /api/posts` - remove a friend

