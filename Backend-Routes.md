## HTML
* `GET \` `StaticPagesController#Root`

## API Endpoints
### `users`
* `GET /api/users` - returns information on all users for the friend search feature
* `POST /api/users` - users sign up

### `session`
* `GET /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/users/:id/posts` - returns all posts from a users wall
* `GET /api/posts` - returns all posts for the news feed feature
* `POST /api/posts` - add a post to a user's profile or the news feed
* `PATCH /api/posts` - edit a post
* `DELETE /api/posts` - delete a post

### `comments`
* `GET /api/posts/:id/comments` - returns all comments on a post
* `POST /api/posts/:id/comments` - add a comment to a post
* `PATCH /api/posts/:id/comments` - edit a comment
* `DELETE /api/posts/:id/comments` - delete a comment

### `friends`
* `GET /api/users/:id/friends` - returns all friends
* `POST /api/friends` - send a friend request
* `DELETE /api/posts` - remove a friend

