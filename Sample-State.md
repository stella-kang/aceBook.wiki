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
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    session: ["Login credentials invalid, please try again."],
    postForm: ["Post is empty"],
    commentForm: ["Comment is empty"],
    signUpForm: ["The fields in red are invalid"]
  },
  session: { currentUserID: 1 }
}
```