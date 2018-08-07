# **Sample State**

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "username1",
        email: "email1@email.com",
        imgUrl: "img_url1"
      },
      2: {
        id: 2,
        username: "username2",
        email: "email2@email.com",
        imgUrl: "img_url2"
      }
    },
    servers: {
      1: {
        id: 1,
        name: "name1",
        imgUrl: "img_url1",
        ownerId: 1
      },
      2: {
        id: 2,
        name: "name2",
        imgUrl: "img_url2",
        ownerId: 1
      }
    },
    channels: {
      1: {
        id: 1,
        name: "name1",
        serverId: 1,
        type: "TEXT"
      },
      2: {
        id: 2,
        name: "name2",
        serverId: 1,
        type: "TEXT"
      }
    },
    messages: {
      1: {
        id: 1,
        content: "content1",
        authorId: 1,
        channelId: 2,
        createdAt: 2018-08-07 22:17:21.264413,
        updatedAt: 2018-08-07 22:17:21.264413
      },
      2: {
        id: 2,
        content: "content2",
        author_id: 2,
        channel_id: 1,
        createdAt: 2018-08-07 22:17:21.264413,
        updatedAt: 2018-08-07 22:17:21.264413
      }
    },
    serverMemberships: {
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
    id: 1
  }
}
```