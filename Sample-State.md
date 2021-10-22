# Sample State

```
{ 
  entities: {
    users: {
      1: {
        id: 1,
        username: "example",
        email: "example@email.com",
        password_digest: "12345abcde",
        session_token: "12345abcde",
        created_at: "2021-10-21 23:56:25 -0400",
        updated_at: "2021-10-21 23:56:25 -0400"
      }
      2: {
        id: 2,
        username: "another-example",
        email: "example2@email.com",
        password_digest: "678910fghij",
        session_token: "678910fghij",
        created_at: "2021-10-21 23:58:25 -0400",
        updated_at: "2021-10-21 23:58:25 -0400"
      }
    }
    posts: {
      1: {
        id: 1,
        author_id: 1,
        content: "example post",
        profile_id: 0,
        created_at: "2021-10-21 23:56:25 -0400",
        updated_at: "2021-10-21 23:56:25 -0400"
      }
    }
    comments: {
      1: {
        id: 1,
        author_id: 1,
        content: "example comment",
        profile_id: 1,
        created_at: "2021-10-21 23:56:25 -0400",
        updated_at: "2021-10-21 23:56:25 -0400"
      }
    }
    friends: {
      1: { 
        id: 1,
        user_id: 1,
        friend_id: 2,
        status: true,
        created_at: "2021-10-21 23:59:25 -0400",
        updated_at: "2021-10-21 23:59:25 -0400"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Login credentials invalid, please try again."],
    postForm: ["Post is empty"],
    commentForm: ["Comment is empty"],
    signUpForm: ["The fields in red are invalid"]
  },
  session: { currentUserID: 1 }
}
```