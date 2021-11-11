## Organization of Frontend Components
* Root
  * App
    * NavHeader
      * Search
      * Middle Icons
      * Nav Links
    * [Main Component]

The following routes will be defined in the App component, and will render the components in the [Main Component]

## If not logged in:
* `/`
  * `Splash`
    * `SessionForm`

## If logged in:
* `/`
  * redirect to `/newsfeed`
* `/newsfeed`
  * `NewsfeedContainer`
    * `PostForm`
    * `Contact List`
    * `Navigation Links`
    * `PostItem`
       * `CommentItem`
       * `CommentForm`
* `/search`
  * `Search`
    * `SearchFriendItem`
      * `FriendRequestButton`
      * `MessageButton`
* `/user/:id`
  * `ProfileComponent`
  * `FriendRequestButton`
  * `PostForm`
  * `PostIndexItem`
     * `CommentItem`
     * `CommentForm`

## Modals
* edit post
* edit comment
* signup as new user