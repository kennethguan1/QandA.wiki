## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET / api/users/:id` - returns the user information of the displayed questions
* `POST / api/users` - signup

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `questions`
* `GET /api/questions` - returns questions
* `GET /api/questions/:id` - returns question
* `POST /api/questions` - creates a question
* `PATCH /api/questions/:id` - edit a question
* `DELETE /api/questions/:id` - remove a question

### `answers`
* `POST /api/answers` - creates an answer
* `PATCH /api/answers/:id` - edits an answer
* `DELETE /api/answers/:id` - deletes an answer

### `comments`
* `POST /api/:answer_id/comments` - creates a comment
* `PATCH /api/:answer_id/comments` - edits a comment
* `DELETE /api/:answer_id/comments` - deletes a comment