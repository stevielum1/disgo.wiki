# **Sample State**

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "username1",
        salt: "5160",
        email: "email1@email.com",
        imgUrl: "img_url1"
      },
      2: {
        id: 2,
        username: "username2",
        salt: "1521",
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
        type: "TEXT",
        destructible: false
      },
      2: {
        id: 2,
        name: "name2",
        serverId: 1,
        type: "TEXT",
        destructible: true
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
        authorId: 2,
        channelId: 1,
        createdAt: 2018-08-07 22:17:21.264413,
        updatedAt: 2018-08-07 22:17:21.264413
      }
    },
    serverMemberships: {
      1: {
        id: 1,
        userId: 1,
        serverId: 2
      },
      2: {
        id: 2,
        userId: 2,
        serverId: 2
      }
    }
  },
  ui: {
    loading: true/false,
    modal: "createServer"
  },
  errors: {
    userErrors: ["Email is already taken"],
    serverErrors: ["Server name cannot be blank"],
    channelErrors: ["Channel name cannot be blank"],
    messageErrors: ["Message content cannot be blank"],
    sessionErrors: ["Incorrect login credentials"],
    membershipErrors: ["You are already in this server"]
  },
  session: {
    id: 1
  }
}
```