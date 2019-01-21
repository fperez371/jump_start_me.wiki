## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information for specific user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
+ `GET /api/projects/:id` - returns project and all rewards associated with project
+ `POST /api/projects` - create a project
+ `PATCH /api/projects/:id` - update a project
+ `DELETE /api/projects/:id` - remove a project

### `rewards`
+ `POST /api/rewards` - creates a reward
+ `DELETE /api/rewards` - deletes a reward

