## `users`

**column name**     | **data type** | **details**
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

 * index on `username, unique: true`
 * index on `email, unique: true`
 * index on `session_token, unique: true`

## `questions`

**column name**     | **data type** | **details**
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title`           | string   | not null
`body  `          | string    | not null
`author_id`       | integer    | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

 * author_id references `users`
 * index on `author_id`

## `answers`

**column name**     | **data type** | **details**
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`body  `      | string    | not null
`question_id  `      | integer    | not null, indexed, foreign key
`answerer_id`           | integer    | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

 * answerer_id references `users`
 * index on `[:question_id, :answerer_id], unique: true`

## `comments`

**column name**     | **data type** | **details**
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`body  `      | string    | not null
`answer_id`           | integer    | not null, indexed, foreign key
`commenter_id`           | integer    | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

 * commenter_id references `users`
 * index on `[:commenter_id, :answer_id], unique: true`

## `topics`

**column name**     | **data type** | **details**
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `             | string   | not null
`question_id  `      | integer    | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

 * question_id references `questions`
 * index on `question_id, unique: true`