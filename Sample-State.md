```
{ 
  entities: {
    users: {
      1: {
        id: 1,
        username: "example",
        email: "example@email.com",
        profile_posts: [1],
        friends: [2]
      }
      2: {
        id: 2,
        username: "another-example",
        email: "example2@email.com"
        profile_posts: [],
        friends: [1]
      }
    }
    posts: {
      1: {
        id: 1,
        author_id: 1,
        content: "example post",
        profile_id: 0,
        created_at: 2021-10-21 23:56:25 -0400,
        comments: [1]
      }
    }
    comments: {
      1: {
        id: 1,
        author_id: 1,
        content: "example comment",
        created_at: 2021-10-21 23:56:25 -0400,
        post_id: 1
      }
    }
    friends: {
      1: { 
        id: 1,
        user_id: 1,
        friend_id: 2,
        status: true
      }
      2: { 
        id: 1,
        user_id: 2,
        friend_id: 1,
        status: true
      }
    }
    messages: {
      1: { 
        id: 1,
        author_id: 1,
        chat_id: 2,
        body: "..."
      }
    }
    chats: {
      1: { 
        id: 1,
        user1_id: 1,
        user2_id: 2,
      }
    }
    likes: {
      1: { 
        id: 1,
        author_id: 1,
        likeable_id: 1,
        likeable_type: Post
      }
    }
  },
  ui: {
    modal: true/false
  },
  errors: {
    session: ["Login credentials invalid, please try again."],
  },
  session: { currentUserId: 1 }
}
```