# HTML

* `GET`
  * `/ StaticPagesController#root`

# API Endpoints

### * `users`
* `GET /api/users/` - get all user information
* `GET /api/users/:id` - get specific user information
* `POST /api/users/` - create a new user
* `PATCH /api/users/:id` - edit user information (must be logged-in)

### * `session`
* `POST /api/session/` - login
* `DELETE /api/session/` - logout

### * `conversations`
* `GET /api/conversations/` - get all convos
* `GET /api/conversations/:id` - get specific convo
* `POST /api/conversation` - create convo

### * `servers`
* `GET /api/servers/` - get all servers
* `GET /api/servers/:id` - get specific server
* `POST /api/servers` - create server
* `DELETE /api/servers/:id` - delete server
* `PATCH /api/servers/:id` - update server

### * `joined_servers`
* `GET /api/servers/` - get server presence
* `POST /api/servers` - put user in server
* `DELETE /api/servers/:id` - delete server

### * `channels`
* `GET /api/channels/` - get all channels
* `GET /api/channels/:id` - get specific channel
* `POST /api/channels` - create channel
* `DELETE /api/channels/:id` - delete channel
* `PATCH /api/channels/:id` - update channel

### * `messages`
* `POST /api/messages` - create message
* `DELETE /api/messages/:id` - delete message
* `PATCH /api/messages/:id` - update message


Reactions if get there

