# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed posts
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns posts
+ `POST /api/posts` - creates a posts
+ `PATCH /api/posts/:id` - edit a posts
+ `DELETE /api/posts/:id` - remove a posts

### `comments`
+ `GET /api/comments` - returns relevant posts comments (filtered by `data`/`params`)
+ `POST /api/comments` - creates comment
+ `PATCH /api/posts/:id` - edit a posts
+ `DELETE /api/posts/:id` - remove a posts

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post

### `follows?`

