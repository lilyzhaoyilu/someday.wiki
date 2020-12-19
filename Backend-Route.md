# HTML
* GET / StaticPagesController#root

# API Endpoints
## `users`
* `PATCH /api/users/:id` - update user profile,
* `POST /api/users` - sign up
* `Get /api/user/:id` - look up other users profile
* `Get /api/users` - list other users
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `todolists`
* `PATCH /api/todolist/:id` - update todo-list(add or delete movie),
* `POST /api/todolist` - create todo-list
* `DELETE /api/todolist/:id` - delete the todolist
* `Get /api/users/:id/todolist` - display user todolists
## `watchedlists`
* `PATCH /api/watchedlist/:id` - update watchedlist(add or delete movie),
* `POST /api/watchedlist` - create watchedlist
* `DELETE /api/watchedlist/:id` - delete the watchedlist
* `Get /api/users/:id/watchedlist/` - display all user watchedlists
## `tags`
* `Get /api/users/:id/tags` - display users tags,
* `Get /api/tags` - display all tags,(only need this one)
* `DELETE /api/tag/:id` - delete user tags,
* `POST /api/user/:id/tags` - add user tag,
## `comments`
* `Get /api/users/:id/comments` - display users comments,
* `Get /api/comments` - display all comments,
* `DELETE /api/comment/:id` - delete user comments,
* `POST /api/comment` - add user comment,
##MoviePages
* `Get /api/MoviePages/:id` - display movie page,
