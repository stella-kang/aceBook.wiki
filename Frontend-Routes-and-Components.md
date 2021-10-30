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
    * `SessionForm`
* `/signup`
  * `NewUserForm`

## If logged in:
* `/`
  * redirect to `/newsfeed`
* `/newsfeed`
  * `PostForm`
  * `NewsfeedContainer`
    * `PostItem`
       * `CommentForm`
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
       * `CommentForm`
* `/posts/:id`
  * `PostShow`
     * `CommentForm`

## Modals
* edit post
* edit comment
* errors