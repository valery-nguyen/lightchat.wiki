# Backend Routes

## HTML
* `GET /` (index.js)

## API Endpoints

### `users`
* `GET /api/users/:user_id` - returns an individual user
* `POST /api/users/register` - registers a new user
* `POST /api/users/login` - logs in the user

### `channels`
* `GET /api/channels` - returns all channels 
* `GET /api/channels/:channel_id` - returns an individual channel
* `POST /api/channels` - create a new channel
* `PATCH /api/channels/:channel_id` - update an individual channel

### `messages`
* `GET /api/channels/:channel_id/messages` - returns messages for a channel
* `POST /api/messages` - creates a new message
* `DELETE /api/messages/:message_id` - delete a new message
* `PATCH /api/messages/:message_id` - update a message