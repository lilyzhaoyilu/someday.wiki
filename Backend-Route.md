# HTML
* GET / StaticPagesController#root

# API Endpoints
## `users`
* `PATCH /api/user/:id` - update user profile,
* `POST /api/register` - sign up
* `Get /api/user/:id` - look up other users profile
* `Get /api/user` - list other users
## `session`
* `POST /api/login` - log in
* `DELETE /api/logout` - log out
## `todolists`
* `PATCH /api/todolist/:id` - update todo-list(add or delete movie),
* `POST /api/todolist` - create todo-list
* `DELETE /api/todolist/:id` - delete the todolist
* `Get /api/user/:id/todolist` - display user todolists
* `Get /api/user/:id/todolist/:id` - display user todolist
## `watchedlists`
* `PATCH /api/watchedlist/:id` - update watchedlist(add or delete movie),
* `POST /api/watchedlist` - create watchedlist
* `DELETE /api/watchedlist/:id` - delete the watchedlist
* `Get /api/users/:id/watchedlist/` - display all user watchedlists
* `Get /api/users/:id/watchedlist/:id` - display user watchedlist
## `tags`
* `Get /api/tags` - display all tags,(only need this one)
## `comments`
* `Get /api/comments/:id` - display all comments,
* `DELETE /api/comment/:id` - delete user comments,
* `POST /api/comment` - add user comment,
## `Movie`
* `Get /api/movie/:id` - display movie,
* `Get /api/movie` - display all movie,
* `post /api/movie` - create movie,
