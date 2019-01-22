# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed hungrs
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `hungrs`
+ `GET /api/hungrs` - returns relevant hungrs (filtered by `data`/`params`)
+ `GET /api/hungrs/:id` - returns hungr
+ `POST /api/hungrs` - creates a hungr
+ `PATCH /api/hungrs/:id` - edit a hungr
+ `DELETE /api/hungrs/:id` - remove a hungr

### `comments`
+ `GET /api/comments` - returns relevant hungr comments (filtered by `data`/`params`)
+ `POST /api/comments` - creates comment
+ `PATCH /api/hungrs/:id` - edit a hungr
+ `DELETE /api/hungrs/:id` - remove a hungr

### `likes`
+ `POST /api/hungrs/:hungr_id/likes` - like a hungr
+ `DELETE /api/hungrs/:hungr_id/likes` - unlike a hungr

### `follows?`

