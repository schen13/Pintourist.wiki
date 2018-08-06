# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns user information, including user's boards and pins
* `POST /api/users` - sign up a new user
* `PATCH /api/users/:id` - edit user profile

### `session`
* `POST /api/session` - log in a user
* `DELETE /api/session` - log out current user

### `boards`
* `GET /api/boards` - displays a user's boards
* `POST /api/boards` - create a new board

* `GET /api/boards/:id` - show a specific board
* `PATCH /api/boards/:id` - edit a specific board
* `DELETE /api/boards/:id` - delete a specific board

### `pins`
* `GET /api/pins` - displays a user's pins
* `POST /api/pins` - create a new pin

* `GET /api/pins/:id` - show a specific pin
* `PATCH /api/pins/:id` - edit a specific pin
* `DELETE /api/pins/:id` - delete a specific pin

### `follows`
* `POST /api/users/:user_id/follows` - follow a user
* `DELETE /api/users/:user_id/follows` - unfollow a user
