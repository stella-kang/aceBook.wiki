aceBook, a Facebook clone, is a social media application that allows users to build a unique profile through which they can connect and interact with other users and their profiles, as well as post and view text content on a newsfeed.

### 1. Hosting Heroku (0.5 days)
### 2. Account Creation, Demo Login, and User Authentication (2 days)
* Create a landing page navigating from the root route that will differentiate between logged in and logged out users
* Prompt logged out users to create a new account, log in to an existing, or access the app via a demo login
* When logging in, users will asked to input information that will be used to compile their profile (name and profile picture), which can be edited at a later time
* Error messages will be raised if an invalid input is received at any point during the account creation process
* aceBook functionality will not be available to logged out users
### 3. Posts (1 Day)
* Logged in users will be able to post to the new feed, as well as post on their friends' walls
* Post visibility will be limited to posts on the user's wall, their friend's walls, and their newsfeed
* Logged in users will be able to delete or edit their posts
### 4. Comments (1 Day)
* Logged in users will have the ability to comment on any post that is visible to them (i.e. their posts or their friends' posts)
* Comment visibility will be limited to their corresponding post visibility
* Logged in users will be able to delete or edit their comments
### 5. Profiles (2 Days)
* Profiles will display the user's name and profile picture
* Profiles will allow friends of that particular user to post directly to their profile (on their wall)
### 6. Friends (1 Days)
* Logged in users will have the ability to add friends by sending a friend request
* Friend requests can only be sent by navigating to the respective user's profile, which can be found by searching their name via the search tool
### 7. Newsfeed (2 Days)
* The newsfeed will host an infinite scroll that populate with activity from the friends of the logged in user
* This includes content that was posted by their friends, as well as content that their friends have interacted with (i.e. commented on)
* Profiles will also host an infinite scroll of all of the users posts to the newsfeed, along with posts that friends have made on their wall
### 8. Production README (0.5 days)

## Bonus

### Notifications
* The logged in user will receive a notification once a user has posted on their wall or interacted with one of their posts
* Clicking on the notification will direct them to the post that triggered the notification
* If the user does not click on the notification right away or if the user receives a notification while they are logged out, the notification will be stored in a notifications section in the app
* The notifications section will also store a history of all notification, even after they have been viewed
### Likes
* Users will have the ability to interact with posts by liking them
* Similarly to comments, this will trigger a notification
* Users will also receive post that their friends have liked on their newsfeed
* Comments will also be likeable
### Instant Messaging
* Users will be able to instant message their friends in the aceBook app
* If a friend is not online eat the moment, the message will be saved for them to review later
### Pictures/Albums
* Users will be able to post multimedia content on aceBook, along with simple text
* Users can post any amount of photos, and organize them in albums in the app
* A preview of photos and albums posted by a user will be available on their profile -- clicking the preview will redirect the user to their photos page
* The photos page will display the photos in their respective albums, and allow users to view individual photos
* Photos that friends have posted or interacted wih will also be displayed in the newsfeed