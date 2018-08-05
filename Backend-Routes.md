# **Backend Routes**

### HTML
- `GET /` `StaticPagesController#root`

### API Endpoints
#### `users`
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit a user

#### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

#### `servers`
- `GET /api/servers` - return servers that the current user belongs to
- `POST /api/servers` - create a server
- `PATCH /api/servers/:id` - edit a server
- `DELETE /api/servers/:id` - delete a server

#### `channels`
- `GET /api/servers/:id/channels` - return channels from a specific server
- `POST /api/channels` - create a channel
- `PATCH /api/channels/:id` - edit a channel
- `DELETE /api/channels/:id` - delete a channel

#### `messages`
- `GET /api/channels/:id/messages` - return messages from a specific channel
- `POST /api/messages` - create a message
- `PATCH /api/messages/:id` - edit a message
- `DELETE /api/messages/:id` - delete a message

#### `usersServers`
- `GET /api/servers/:id` - return members of the specific server
