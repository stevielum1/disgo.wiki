# **Sample State**

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "username1",
        email: "email1@email.com",
        img_url: "img_url1"
      },
      2: {
        id: 2,
        username: "username2",
        email: "email2@email.com",
        img_url: "img_url2"
      }
    },
    servers: {
      1: {
        id: 1,
        name: "name1",
        img_url: "img_url1",
        owner_id: 1
      },
      2: {
        id: 2,
        name: "name2",
        img_url: "img_url2",
        owner_id: 1
      }
    },
    channels: {
      1: {
        id: 1,
        name: "name1",
        server_id: 2,
        type: 0
      },
      2: {
        id: 2,
        name: "name2",
        server_id: 1,
        type: 1
      }
    },
    messages: {
      1: {
        id: 1,
        content: "content1",
        author_id: 1,
        channel_id: 2,
        created_at:
      },
      2: {
        id: 2,
        content: "content2",
        author_id: 2,
        channel_id: 1,
        created_at:
      }
    },
    usersServers: {
      1: {
        id: 1,
        user_id: 1,
        server_id: 2
      },
      2: {
        id: 2,
        user_id: 2,
        server_id: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    userErrors: ["Email is already taken"],
    serverErrors: ["Server name cannot be blank"],
    channelErrors: ["Channel name cannot be blank"],
    messageErrors: ["Message content cannot be blank"],
    sessionErrors: ["Incorrect login credentials"]
  },
  session: {
    currentUser: 1
  }
}
```
