## Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - Gets the users username and profile
* `POST /api/users` - for signing up 
### `session`
* `GET /api/session` - login
* `DELETE /api/session` - logout
### `server`
* `GET /api/servers` - Retrieves all servers associated with the user
* `POST /api/servers` - Creates a new server for the user 
* `PATCH /api/servers/:id` - Updates a current server only if the server leader id matches the user's id
* `DELETE /api/servers/:id` - Deletes a server only if the server leader id matches the user's id
### `channels`
* `GET /api/channels` - Retrieves all channels for that server
* `POST /api/channels` - Creates a new channel
* `DELETE` /api/channels/:id` - Deletes a channel
### `messages` 
* `GET /api/channels/:id/messages` - Retrieves all the messages for that server's channel
* `POST /api/channels/:id/messages` - Creates a message
* `PATCH /api/channels/:id/messages/:id` - Edits a message
* `DELETE /api/channels/:id/messages/:d` - Delete a message