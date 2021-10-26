## Organization of Frontend Components
* Root
  * App
    * NavHeader
      * Search
      * Nav Links
    * [Main Component]

The following routes will be defined in the App component, and will render the components in the [Main Component]

## If not logged in:
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `NewUserForm`

## If logged in:
* `/`
  * redirect to `/newsfeed`
* `/newsfeed`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
* `/search`
  * `FriendIndex`
    * `FriendIndexItem`
      * `FriendRequestButton`
* `/user/:id`
  * `ProfileComponent`
  * `FriendRequestButton`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
* `/posts/:id`
  * `PostShow`
* `/posts/:id/edit`
  * `PostForm`

## Modals
* create post
* error