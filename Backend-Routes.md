## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET / api/users/:id` - returns the user information of the displayed questions
* `POST / api/users` - signup

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### questions
* `GET /api/questions - returns stories`
* `GET /api/questions/:id - returns question`
* `POST /api/questions - creates a question`
* `PATCH /api/questions/:id - edit a question`
* `DELETE /api/questions/:id - remove a question`

### comments
* `POST /api/questions/:question_id/comments` - creates a comment
* `PATCH /api/questions/:question_id/comments` - edits a comment
* `DELETE /api/questions/:question_id/comments` - deletes a comment

### topics
* `GET /api/topic - returns topic`
* `GET /api/topic/:id - returns topic`
* `POST /api/topic - creates a topic`
* `DELETE /api/topic/:id - remove a topic`