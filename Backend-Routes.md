## HTML
* `GET /` - StaticPagesController#FrontendIndex

## API Endpoints

### `users`

* `GET /api/users/:id` - Show user's profile page
* `POST /api/users` - Create a new user

### `session`

* `GET /api/session` - Responds with current user info if signed in
* `POST /api/session` - Logs in a user
* `DELETE /api/session` - Logs out a user

### `posts`

* `GET /api/posts` - Shows posts
* `POST /api/posts` - Creates post
* `PATCH /api/posts/:id` - Edits post
* `DELETE /api/posts/:id` - Destroys post

### `comments`

* `GET /api/comments` - Shows comments
* `POST /api/comments` - Creates comment
* `PATCH /api/comments/:id` - Edits comment
* `DELETE /api/comments/:id` - Destroys comment

### `likes`

* `POST /api/likes` - Creates like
* `DELETE /api/likes/:id` - Destroys like

### `friends`

* `GET /api/friends` - Shows friends
* `POST /api/friends` - Creates (Adds) friend
* `DELETE /api/friends/:id` - Destroys (removes) friend