# Routes

## API Endpoints

### Lists   

* `GET /api/lists` - returns all lists for that user 
* `GET /api/lists/:id` - returns list
* `POST /api/lists` - creates a list
* `PATCH /api/lists/:id` - edit a list
* `DELETE /api/lists/:id` - remove a list


### Tasks
* `Get /api/tasks` - returns all tasks for that user
* `Get /api/tasks/:id` - returns task
* `POST /api/tasks` - creates a task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks/:id` - remove a task

### Notes
* `Get /api/tasks/:task_id/notes` - returns all notes for that task
* `POST /api/notes` - creates a note
* `PATCH /api/notes/:id` - edit a note
* `DELETE /api/notes/:id` - remove a note

### Users

* `GET /api/users/:id` - return user info 
* `POST /api/users` - sign up

### Sessions 
* `POST /api/session/` - login 
* `DELETE /api/session/` - logout

## Frontend Routes

* `/` - homescreen
* `/login`
* `/signup`
* `/list/all` - all task
* `/list/today` - task due today
* `/list/tommorrow` - task due tommorrow
* `/list/this-week` - task due this week
* `/list/trash` - task in trash
* `/list/:id/completed` - task completed in that list
* `/list/:id` - custom list