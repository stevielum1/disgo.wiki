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
- `POST /api/channels` - create a channel
- `PATCH /api/channels/:id` - edit a channel
- `DELETE /api/channels/:id` - delete a channel

#### `messages`
- `POST /api/messages` - create a message
- `PATCH /api/messages/:id` - edit a message
- `DELETE /api/messages/:id` - delete a message

#### `serverMemberships`
- `POST /api/memberships/:id` - add currentUser to a specific server
- `DELETE /api/memberships/:id` - remove currentUser from a specific server